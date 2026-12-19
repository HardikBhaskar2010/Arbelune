# ARBELUNE Tor Mode: Technical Architecture & Implementation Roadmap

Architecture proposal · Windows first · Tauri + Rust + native CEF · Tor network integration

The right approach is to build ARBELUNE Tor Mode as a separately governed network and browser-session mode, not simply a proxy toggle in the existing browser.

ARBELUNE will continue using its existing Rust host, Tauri/React interface, native CEF integration, ToolBus, policy enforcement, audit system, verification, STOP, and human-takeover mechanisms. Tor becomes a managed networking subsystem with its own lifecycle, profile isolation, and security acceptance tests.

The most important architectural rule is:

> A Tor session must never silently become a normal internet session. If its required privacy guarantees cannot be maintained, ARBELUNE must block navigation and fail closed.

One distinction matters throughout this design: routing traffic through Tor does not automatically provide the same fingerprinting resistance, application isolation, or privacy properties as Tor Browser. ARBELUNE should describe exactly which protections it implements and tests, rather than promising absolute anonymity.

## 1. Architecture at a glance

## ARBELUNE Desktop

Tauri + React · Tor Mode controls · Session status

### Rust Browser Host

Session manager · Policy enforcement · Navigation admission · Lifecycle supervision

Profile Manager

Isolated Tor storage and session identity

Network Guard

Proxy enforcement and fail-closed checks

Native CEF Runtime

Dedicated request context · Proxy configuration · Browser lifecycle

### Managed Tor Process

Local SOCKS proxy · Bootstrap monitoring · Controlled shutdown

Tor relay network

Guard → middle relay → exit relay → destination

The diagram shows the intended logical flow, not proof that every Chromium request automatically traverses Tor. DNS, WebRTC, service workers, downloads, background requests, and host-side network calls require separate validation.

## 2. First, define the privacy guarantee honestly

The Tor Project explicitly warns that routing other browsers through Tor can expose users to deanonymization and information leaks because Tor Browser includes additional protections against fingerprinting and tracking.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://support.torproject.org\&sz=32)

Tor Browser — Tor

+1



That means ARBELUNE needs two separate goals:

- Network routing guarantee: eligible Tor Mode browser traffic cannot fall back to a direct internet connection.
- Browser privacy guarantee: the browser minimizes identifying information exposed by websites and prevents state from leaking across sessions.

The first is a concrete engineering acceptance target. The second requires a broader, continuously maintained privacy program.

For the first release, market the feature as Tor-routed browsing with tested isolation controls, not as equivalent to Tor Browser or guaranteed anonymity.

## 3. Proposed Windows architecture

Keep the current application architecture, but add a Tor subsystem with explicit ownership of networking and session state.

| Component              | Responsibility                                                             |
| ---------------------- | -------------------------------------------------------------------------- |
| React UI               | Start/stop Tor Mode, display connection state, privacy warnings            |
| Tauri commands         | Typed, validated requests from UI to Rust                                  |
| `TorSessionManager`    | Owns the Tor lifecycle and session state machine                           |
| `TorProcessSupervisor` | Launches, monitors, and terminates the Tor process                         |
| `TorBootstrapMonitor`  | Reads bootstrap status and detects failures                                |
| `TorProfileManager`    | Creates and destroys isolated browser storage                              |
| `CefNetworkPolicy`     | Applies and verifies proxy settings for the correct CEF context            |
| `TorEgressGuard`       | Enforces the no-direct-network policy                                      |
| `TorAudit`             | Records privacy-relevant transitions without browsing secrets              |
| Existing ToolBus       | Enforces the same governance rules for AI-initiated navigation and actions |

### Proposed module layout

This is a suggested layout, not a claim that these modules already exist in the repository.

```
src-tauri/
  src/
    tor/
      mod.rs
      session_manager.rs
      process_supervisor.rs
      bootstrap_monitor.rs
      profile_manager.rs
      network_policy.rs
      egress_guard.rs
      audit.rs
      types.rs

    browser/
      cef_context.rs
      navigation_policy.rs

    commands/
      tor_commands.rs
```

The native CEF host remains the authority over browser creation, request-context assignment, and network policy. React must never configure CEF or launch Tor directly.

### Critical CEF design decision

CEF supports proxy configuration through Chromium command-line settings and exposes independent `CefRequestContext` objects with their own storage and preferences. However, a separate request context does not, by itself, guarantee a separate network route.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub

+1



Before implementing the full feature, run a small architecture spike against your exact pinned CEF version:

1. Create one normal request context and one Tor request context.
2. Configure the Tor context to use a loopback SOCKS proxy.
3. Verify ordinary tabs remain direct while Tor tabs use the proxy.
4. Test pop-ups, new windows, redirects, downloads, subframes, service workers, and browser-created requests.
5. Verify a failed proxy configuration cannot cause Tor tabs to make direct connections.

If the pinned CEF build cannot reliably enforce per-context proxy behavior, use a separate Tor-mode CEF runtime/process boundary rather than relying on a cosmetic UI toggle. CEF's proxy APIs and process model must be tested in the actual packaged configuration, not inferred from a generic Chromium example.

## 4. Tor process and configuration

Use the official Tor Expert Bundle as the starting point for Windows. It includes the Tor daemon and supporting files intended for applications that need to run Tor without bundling Tor Browser's UI. Verify package signatures and the provenance of the binaries you distribute.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://download.torproject.org\&sz=32)

Tor

+1



### Process lifecycle

1. Resolve the bundled Tor binary from a trusted, fixed installation path.
2. Validate the binary and configuration before launching it.
3. Start Tor with an isolated data directory and loopback-only SOCKS/control listeners.
4. Authenticate to the control interface using an appropriate protected mechanism, then monitor bootstrap status.
5. Configure the designated CEF context only after Tor is ready and the egress guard is active.
6. Permit navigation only after all required checks pass.
7. On shutdown, block new requests, close the Tor context, terminate Tor gracefully, and clean up temporary session data.

### Configuration rules

- Do not assume port `9050` is free. Allocate a suitable loopback port and validate the listener.

- Do not expose Tor's control port to the LAN or webpage JavaScript.

- Do not allow webpages to configure proxy settings or control Tor.

- Use Tor's `TestSocks` and `SafeSocks` options during development and acceptance testing to detect unsafe SOCKS usage and DNS leaks.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://support.torproject.org\&sz=32)

  Tor — Tor

- Avoid a permissive proxy configuration containing a `DIRECT` fallback.

- Pin supported Tor versions and update through a controlled release process.

- Do not silently inherit a user's unrelated Tor configuration or an arbitrary system proxy.

The exact Tor configuration should be reviewed against the Tor version you package. Avoid copying a random `torrc` from a tutorial into a release build.

## 5. Fail-closed networking

This is the most important and difficult part of the implementation.

Blocking navigation in React or a CEF request callback is not sufficient to prove there are no direct network leaks. Browser traffic may include requests that your primary navigation handler does not observe, and the Rust host may itself make network requests.

The proposed design uses multiple enforcement layers:

Layer 1: Navigation admission

Every user-initiated or AI-initiated navigation is checked against the active session's policy before dispatch. Tor mode cannot be enabled until its network configuration is verified.

Layer 2: CEF proxy enforcement

The Tor request context uses the intended proxy configuration. Configuration errors, missing listeners, and unsupported network paths cause the session to enter a blocked state.

Layer 3: OS-level egress enforcement

Evaluate a Windows Firewall or Windows Filtering Platform policy that blocks direct internet egress from the dedicated Tor-mode browser process while permitting the Tor daemon's required network connections.

The policy must distinguish the browser's network-capable processes from Tor itself. A broad rule on the shared ARBELUNE executable could break normal browsing or host functionality, so a dedicated process boundary may be required.

Layer 4: Runtime supervision

If Tor exits, bootstrap fails, the proxy listener disappears, or the enforcement policy is lost, immediately block new Tor-mode dispatches and transition the session to `BLOCKED`.

A browser-level proxy rule is a configuration mechanism; an OS-level egress restriction provides a stronger independent control. The implementation must prove which process boundaries are actually covered. If the Windows enforcement layer is not implemented and tested, the product must not claim a hard guarantee against direct fallback.

### Required state machine

DISABLED

STARTING

Process + listener + egress policy

BOOTSTRAPPING

Await Tor bootstrap completion

READY

All mandatory checks pass; Tor navigation allowed

Any critical failure or lost guarantee

### BLOCKED

No new dispatch · No direct fallback · Recovery required

Recovery returns to STARTING or DISABLED only after explicit revalidation.

Preserve ARBELUNE's existing STOP semantics: STOP prevents new dispatch admissions after its defined linearization point, but does not imply that an already in-flight network request can be rolled back. Tor shutdown and privacy containment need their own explicitly defined behavior.

## 6. Profile isolation and session identity

A Tor session must not reuse the ordinary browser profile.

CEF's request-context documentation supports distinct contexts and separate storage configuration, which gives us a foundation for this separation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://cef-builds.spotifycdn.com\&sz=32)

cef-builds.spotifycdn.com

+1



Use an explicit session identity model:

```
struct TorSessionId(String);
struct ProfileId(String);
struct BrowserId(String);

enum TorSessionState {
    Disabled,
    Starting,
    Bootstrapping,
    Ready,
    Blocked,
    Stopping,
}
```

The actual types should integrate with ARBELUNE's existing `TabId`, `ProfileId`, and browser identifiers rather than creating competing identity systems.

### Storage layout

```
profiles/
  normal/
    ... existing browser data ...

  tor/
    session-<opaque-id>/
      cef-cache/
      cookies-and-storage/
      temporary-downloads/
```

This is a conceptual layout; the final paths must match how the current CEF host manages its profile directories.

Recommended rules:

- Create a fresh Tor session profile rather than cloning normal-profile cookies.
- Do not share the same CEF cache path between normal and Tor contexts.
- Never import normal browsing history, authentication cookies, or saved credentials into Tor Mode.
- Prevent pop-ups and newly created tabs from silently switching to the normal context.
- Clean up session-specific data after shutdown, including temporary downloads where possible.
- Make persistence behavior explicit. A crash must not silently turn a supposedly temporary session into a persistent one.
- Keep existing normal profiles and audit databases intact when upgrading ARBELUNE.

### What should “New Identity” mean?

For the initial release, distinguish these actions:

1. New tab: same Tor session and profile.
2. New identity: create a new isolated browser session and storage context, and use Tor's supported identity/circuit-control mechanisms where appropriate.
3. End session: close the Tor profile, stop the session's network activity, and remove eligible temporary data.

Do not label a button “New Identity” if it merely deletes cookies. Tor's stream-isolation mechanisms have defined behavior and trade-offs, and circuit separation should be verified rather than assumed.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://spec.torproject.org\&sz=32)

Tor Specifications

+1



## 7. DNS, WebRTC, and browser fingerprinting

These are separate threats and need separate acceptance tests.

DNS leaks

Ensure hostname resolution for proxied requests occurs through the intended Tor path. Use Tor's `SafeSocks` checks, controlled DNS logging, and external leak-test infrastructure. Test hostnames, redirects, subresources, failed requests, and unusual URL schemes.

WebRTC and UDP

Inventory the WebRTC APIs and network paths supported by your exact CEF build. Test ICE candidates and attempted UDP connectivity while Tor Mode is active. Disable or restrict capabilities where required, then verify the restrictions actually hold.

Do not assume SOCKS proxying automatically carries every WebRTC path through Tor.

Fingerprinting

Test exposed user-agent details, screen dimensions, language, time zone, fonts, canvas, WebGL, audio APIs, and other high-entropy browser attributes. Tor Browser uses coordinated defenses such as letterboxing, first-party isolation, and fingerprinting mitigations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://support.torproject.org\&sz=32)

Tor Browser — Tor



Don't try to reproduce those protections with a few JavaScript overrides. Inconsistent spoofing can make a browser easier to identify.

AI and host-side leakage

ARBELUNE's AI features, telemetry, update checks, extension requests, and Rust-side HTTP clients can generate traffic independently of the CEF page. Decide explicitly which are disabled, which are allowed, and which must be routed through Tor.

By default, don't send private-session page content, URLs, or credentials to external model APIs. A Tor-routed page does not make a third-party AI provider part of the same anonymous session.

## 8. Security acceptance criteria

Treat these as release gates, not aspirations. The exact implementation and test harness will need to be added to the repository.

| Test                                 | Required result                                                        |
| ------------------------------------ | ---------------------------------------------------------------------- |
| Tor startup failure                  | No Tor-mode navigation; normal browsing remains unaffected             |
| Bootstrap incomplete                 | Tor-mode browsing remains blocked                                      |
| Tor process killed during navigation | No new dispatches; no direct fallback                                  |
| SOCKS listener unavailable           | Tor mode fails closed                                                  |
| Proxy misconfiguration               | Session cannot enter `READY`                                           |
| DNS leak test                        | No local DNS query for monitored proxied destination hostnames         |
| WebRTC test                          | No prohibited direct interface/IP exposure or direct UDP egress        |
| New tab / pop-up                     | Correct Tor context inherited or operation blocked                     |
| Downloads                            | Network uses Tor policy; temporary files follow session policy         |
| Browser restart                      | Tor session is not silently restored as a live authenticated session   |
| Normal-profile isolation             | Normal cookies and storage are not visible to Tor session              |
| Tor-profile isolation                | Tor cookies and storage are not visible to normal session              |
| AI navigation                        | All browser mutations still pass through ToolBus and policy governance |
| Host-side traffic                    | No unapproved direct requests carrying private-session data            |
| Egress enforcement removed           | Tor session blocks rather than continuing unprotected                  |
| STOP                                 | Zero new dispatch admissions after STOP linearization                  |
| Model B package                      | Same security gates pass in the actual packaged CEF configuration      |

### How to test the network boundary

Use a controlled test server and a machine or network interface where you can capture outbound traffic. Record:

- Direct TCP connections from the browser processes.
- DNS queries leaving the machine.
- Tor daemon connections to the Tor network.
- Proxy connections from the CEF process.
- Any connections from other ARBELUNE components that occur while Tor Mode is active.

A page displaying a Tor exit IP is useful as a smoke test, but it is not sufficient evidence that all traffic is routed through Tor.

For DNS, enable `TestSocks` during acceptance runs and verify that the Tor logs report no unsafe SOCKS requests. Use `SafeSocks` to reject unsafe requests where appropriate.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://support.torproject.org\&sz=32)

Tor — Tor



Keep deterministic networking and privacy acceptance tests separate from real-LLM tests. LLM behavior must not be part of the proof that the network boundary is enforced.

## 9. Implementation roadmap

I'd deliver this in six milestones, with a security gate before exposing the feature to users.

## M0

Spike

### Prove CEF can support the intended isolation

Blocker

- Pin the CEF version and document the available proxy/context APIs.
- Prototype normal and Tor contexts.
- Validate proxy behavior for navigation, subresources, pop-ups, and downloads.
- Design the Windows egress restriction and process boundary.
- Confirm how Tor binaries will be packaged, updated, and verified.

Exit criteria: documented proof that the selected architecture can enforce the required routing boundary. Otherwise, revise the process architecture before proceeding.

## M1

Runtime

### Build the Rust Tor supervisor

Implement process launch, lifecycle management, bootstrap monitoring, listener validation, authenticated control access, and deterministic cleanup.

Exit criteria: Tor can start, reach ready state, recover from startup failures, and shut down without orphaned processes. No browser traffic is enabled yet.

## M2

Isolation

### Integrate the dedicated CEF context

Add profile isolation, proxy configuration, navigation admission, pop-up inheritance, download handling, and egress enforcement.

Exit criteria: normal browsing continues to work, Tor browsing uses the designated network path, and simulated failures block Tor navigation without silently switching routes.

## M3

Privacy

### Close and measure the privacy gaps

Run DNS, WebRTC, UDP, fingerprinting, storage-isolation, host-side request, and AI data-flow tests. Add only those mitigations whose behavior can be verified.

Exit criteria: all defined privacy tests pass, remaining limitations are documented, and the UI does not overstate the guarantees.

## M4

UX

### Add Tor Mode to the ARBELUNE interface

Add a clear mode indicator, startup and connection states, a fail-closed warning, session termination, and a distinct identity-reset workflow. Keep Tor mode visually distinct from ordinary browsing.

Exit criteria: users can tell whether Tor is disabled, connecting, ready, or blocked, and cannot mistake a failed connection for protected browsing.

## M5

Release

### Qualify the packaged Windows application

Run the entire suite against the actual Model B release package, including its bootstrap, CEF client DLL, subprocess behavior, sandbox configuration, and Tor binary resolution.

Exit criteria: package-level security gates pass, profile continuity is verified, shutdown is clean, and the release evidence is recorded.

## 10. How this fits the existing ARBELUNE architecture

The integration must preserve the existing security invariants rather than introduce a parallel browser-control path.

| Existing invariant                       | Tor integration requirement                                                      |
| ---------------------------------------- | -------------------------------------------------------------------------------- |
| AI never directly accesses CEF           | AI requests pass through Rust and the existing ToolBus                           |
| Browser mutations are governed           | Tor-mode navigation and identity changes require policy checks                   |
| Web content is untrusted                 | A webpage cannot change Tor configuration or access the control interface        |
| Privileged mutations are audited         | Session and policy changes retain the existing audit guarantees                  |
| Results require verification             | Tor readiness and network-policy state are verified, not inferred from UI status |
| STOP blocks new dispatch                 | STOP behavior remains consistent during Tor sessions                             |
| Browser identity is explicit             | Tabs, profiles, CEF contexts, and Tor sessions have explicit associations        |
| Renderer and engine failures fail closed | CEF crashes and Tor process failures cannot silently resume direct browsing      |

Keep the existing development and release qualification distinction as well. Model A can accelerate development, but a successful development launch does not prove that Model B's packaged sandbox and network controls are correct.

The existing contract verification script, `python scripts/verify_contracts.py`, should continue to run. Add Tor-specific checks to the relevant test suite, but don't mistake a contract check for evidence that real network isolation works.

## 11. Suggested initial API surface

Keep the UI API small and typed. These are proposed command names, not existing commands.

```
tor_get_status()
tor_start_session()
tor_stop_session()
tor_create_new_identity()
tor_get_privacy_diagnostics()
```

The UI should receive a sanitized status object:

```
{
  "state": "ready",
  "networkPolicy": "enforced",
  "profileIsolation": "verified",
  "bootstrapProgress": 100,
  "canNavigate": true
}
```

The example describes the intended contract only. `verified` and `enforced` must be derived from actual checks, never hardcoded. Don't expose control-port credentials, sensitive paths, browsing history, or raw Tor control commands to React.

## 12. Final architecture decision

## Recommended decision

- Keep Tauri, Rust, React, and native CEF.
- Integrate the official Tor daemon rather than implementing Tor's cryptographic network protocol.
- Use a dedicated Tor profile and explicitly associated CEF context.
- Make the browser-to-Tor network boundary fail closed.
- Require an independently verified Windows egress control before claiming no-direct-fallback protection.
- Treat fingerprinting resistance as a separate security workstream.
- Qualify the actual packaged Model B release before calling Tor Mode production-ready.

### Primary technical references

- Tor Project: [Tor Expert Bundle](https://download.torproject.org/tor/) ·&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://download.torproject.org\&sz=32)

  Tor

- [Tor Browser privacy and fingerprinting protections](https://support.torproject.org/tor-browser/features/fingerprinting-protections/) ·&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://support.torproject.org\&sz=32)

  Tor Browser — Tor

- [Tor SOCKS and DNS leak testing](https://support.torproject.org/little-t-tor/troubleshooting/check-for-leaks/) ·&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://support.torproject.org\&sz=32)

  Tor — Tor

- [CEF general usage and proxy configuration](https://github.com/chromiumembedded/cef/blob/master/docs/general_usage.md) ·&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

  GitHub

- [CEF request-context API](https://cef-builds.spotifycdn.com/docs/152.0/classCefRequestContext.html) ·&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://cef-builds.spotifycdn.com\&sz=32)

  cef-builds.spotifycdn.com

- [Tor stream isolation specification](https://spec.torproject.org/path-spec/stream-isolation.html) ·&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://spec.torproject.org\&sz=32)

  Tor Specifications



The very first implementation task should be M0: prove per-context proxy isolation and a viable Windows egress-enforcement boundary against your exact CEF build. That decision determines whether Tor Mode can safely live alongside normal browsing in the current process architecture or needs a dedicated Tor-mode CEF process.