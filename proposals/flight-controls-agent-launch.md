# Flight controls agent launch packet

Use this packet to launch implementation agents for F-35B handling, the flight-control and aircraft labs, and civilian ArduPlane SITL. Each prompt names a deliverable, an exclusive write area, and the evidence required at review. Give each session the relevant design and any named fixture it cannot read locally. [Flight control and aircraft lab design](flight-controls-and-aircraft-lab.md) · [ArduPilot SITL specification](https://github.com/0SFS/autopilot/blob/main/docs/proposals/ardupilot-sitl.md)

## Dispatch and model selection

Start **R1, P1, H1, and A1** if you have four slots. R1 owns reproduction only. P1 can build its controller and compatibility fixture while H1 defines the host seam and A1 brings up the independent SITL reference. If you have a fifth slot, start **B1**. The model IDs below are the names available to the orchestrator. In a client with different labels, use its strongest coding model for Astra assignments and its fast coding model for Sol assignments.

| Prompt | Model | Launch condition | First handoff |
| --- | --- | --- | --- |
| R1 · Roll reproduction | `gpt-6.2-sol` high | Now | Neutral and injected-bias traces, plus the smallest verified reproduction or a browser capture procedure |
| P1 · G-command pitch | `gpt-6.2-astra` high | Now | Legacy trace and tested standalone pitch law |
| H1 · Fixed-step host | `gpt-6.2-astra` xhigh | Now | Shared step contract, fixtures and fake-host verification |
| A1 · ArduPlane reference | `gpt-6.2-sol` high | Now | Pinned simulator build, first packet and stationary estimator evidence |
| B1 · Aircraft builder | `gpt-6.2-sol` high | Independent | A civilian template clone that survives a real import/export/flight cycle |
| R2 · Bank hold and trim | `gpt-6.2-astra` high | R1 publishes the clean and disturbance fixtures | Tested bank capture and trim controller behind a narrow interface |
| L1 · Controller language | `gpt-6.2-astra` high | Start from the fixture below | Parser, graph, evaluator and shared edit/replay fixtures |
| L2 · Blocks and Source | `gpt-6.2-sol` high | L1 publishes its first fixture | Two-view editor against a mock host |
| L3 · C172P lesson | `gpt-6.2-sol` medium | H1 and L1 publish their fixtures | Repeatable A/B traces with one changed controller parameter |
| A2 · Bridge and transport | `gpt-6.2-sol` high | Start against wire fixture below, then qualify against A1 | Tested fake-peer bridge and browser transport |
| A3 · SITL authority | `gpt-6.2-astra` high | Start pure arbiter and UI work against fakes once H1 and A2 publish fixtures | Latched mode/authority tests and existing Autopilot tab changes |
| I1 · Integration and review | `gpt-6.2-astra` xhigh | H1 is ready and at least one independent slice is ready | Integrated slices and an evidence-based release decision for each |
| W1 · Rust/WASM SDK | `gpt-6.2-astra` high | Lab v1 round-trip and host authority tests pass | One equivalent Rust controller plus fault-containment and timing evidence |

Each gate applies to its own slice. R2 and P1 can build code in parallel, then hand off their separate patches so I1 can serialize edits to the two F-35B model files and shared app glue. SITL can start with fake peers immediately and reach closed loop before any lab UI lands. Keep A1 on protocol and reference-build evidence until the integrated browser is ready, then have A1 own the tuning flights. Expert WASM follows a working lab rather than blocking it.

## Workspace and reporting

These plans were reviewed on `fly` `bf39df7`, `F-35B` `1339baa`, `controls` `72fc160`, and `autopilot` `67f27d7`. Record your actual base and checkout paths. The current `fly` checkout has substantial in-progress edits, including `createFlightSimApp.ts`, configuration, and dependencies. The `aircraft` checkout also has local work. Use isolated branches/worktrees and keep the original workspace available to the maintainer. For app checks, preserve the `0sfs/<repo>` sibling layout and the parent-level `foss-earth`, `g-ai`, and `Felipegalind0` dependencies used by `file:` references. Install dependencies in the isolated workspace. After pack linking, resolve the loaded F-35B XML and affected `node_modules/@0sfs/*` package paths to confirm they point at the intended checkouts. I1 reconciles the actual integration baseline with the maintainer’s in-progress work.

For an external agent, attach or paste the relevant local plan and input fixture. A committed source URL can convey code context. The current spec edits and the scratch probe exist locally and may be absent from a fresh clone. The prompt and starter fixtures below support initial work without the scratch probe. Keep logs and capture artifacts in the owning repo’s ignored `build/` directory and name the files in the handoff. Published regressions eventually need checked-in small synthetic fixtures or equivalent reproducible tests.

Copy the common preamble, then one task prompt into each session.

```text
Implement the assigned 0SFS slice only. Read .github/AGENTS.md and the owning repositories' AGENTS.md before edits. Record your actual base SHA, repo paths, and local changes. Work on an isolated branch/worktree, preserving all existing user edits. Keep local file: dependencies pointed at the intended workspace. Run focused checks before any broader run. Get exact code and test results first, then report changed paths, the candidate branch or patch, commands and pass/fail counts, evidence paths, known gaps, and the next agent who can use the result. Leave publication, deployment, unrelated formatting, and shared app/pack wiring to the integration owner. Send contract changes to that owner before changing a shared fixture. Stop local servers and SITL processes that you started. Return an honest non-reproduction or blocked gate when the evidence calls for it.
```

## Shared decisions and starter fixtures

### Physics and controller boundary

- The simulator remains the authority for physics. A single call to the shared step returns `advanced`, `held`, or `discontinuity` with a cause. An advanced step includes the accepted step index and a coherent post-step snapshot. A rejected physics fault follows the discontinuity path and keeps the last valid display snapshot. The local render accumulator and external driver share the function and only one driver can advance the plant.
- The versioned local controller contract uses `generation`, `step`, `simTimeSec`, and `dtSec`. The pre-step sample has declared capabilities and typed signals. Program evaluation returns candidate outputs and next state without mutating prior state. Commit them only for the matching accepted physics step. Update the controller generation on reset, model change, or authority replacement. A stale reply cannot affect commands or state. Treat a missing required property differently from a valid zero.
- For the first lab fixture, use `pilot.roll` normalized positive right, `attitude.bankRad` positive right, and `body.rollRateRadS` positive right. The single output is `actuator.aileron`, normalized positive right on the validated C172P linkage. Use named signals and capabilities, with optional values represented by absence. For a right-bank displacement with centered input and near-zero rate, the wing-level fixture requests left aileron. A reset starts at its declared initial state. The lesson uses the normal 60 Hz profile initially. Existing ground gates, throttle, yaw, gear, brakes, and flaps remain under their normal owners.
- F-35B mode and familiar input handling stay separate from the lab. The integration patch chooses one explicit adapter per axis and preserves native Manual and conversion paths. The existing in-sim autopilot retains its established controls and override policy. In conventional pilot-owned FBW, the roll auto-trim toggle gates learning of the persistent bias. Bank capture and damping remain part of FBW in either toggle state. Transfer or slew the learned contribution on toggle/authority changes so actuator commands remain continuous. Migrate an old saved FBW rate-offset trim to neutral in the new bias path, using explicit versioning and retaining direct-mode trim semantics. For older flight snapshots that lack the new state, initialize the bias and reference from the documented mode-entry policy.

### SITL v1 handoff

- C172P only. Use the specified 16-channel UDP protocol and a distinct local MAVLink command/status link. A1 tests the initial 120 Hz pairing and records the exact Plane revision, launch arguments, origin, calibration, readiness flags, and supported local browser setup. Ship one qualified pairing. No mid-flight rate changes.
- Browser `hello` carries `version: 1`, token, profile ID, origin and configured physics rate. Bridge returns `welcome` and a fresh `sessionId`, or a setup error. Session messages use `version`, `sessionId`, and `kind`. Bridge `actuator` carries `frame`, `rateHz` and `pwmUs[16]`. Browser `truth` carries the same `frame` and the SI state payload. Browser hold/resume events explain intentional timing gaps and do not advance the plant. Commands carry a `requestId`; status carries mode validity, armed/readiness and command outcome. Keep readiness/deadline checks on a monotonic wall clock and plant time on accepted fixed steps. The bridge/client owner checks in exact schemas and fixtures before fake-peer integration.
- Minimal UDP request fixture is a 40-byte little-endian record with magic `18458`, rate `120`, counter `0`, and sixteen PWM values. For fake peers, use `[1500,1500,1000,1500]` followed by twelve `1500` values. Initial truth is `\n{"timestamp":0,"imu":{"gyro":[0,0,0],"accel_body":[0,0,-9.81]},"position":[0,0,0],"velocity":[0,0,0],"attitude":[0,0,0],"airspeed":0}\n`, with the delimiters encoded as actual LF bytes. The fixture tests framing. A1 supplies the real startup packet and aligned truth before the bridge is qualified. Cache the WebSocket transaction, coalesce pending UDP retries, and invalidate on ambiguous post-reply retries as specified.

## Copy-ready task prompts

### R1 · Roll reproduction

```text
Reproduce the F-35B neutral-stick roll report at high speed/high throttle. Own narrow diagnostics and test fixtures only. Use fly/src/flight/jsbsim/f35b.integration.test.ts and f35bEngineModels.integration.test.ts as starting points. The local JSBSim smoke probe is fly/build/f35b-roll-review/probe.mjs with results.json. If these files are absent, use the real installed WASM SDK with clean, centered, calm cases at 10,000 ft, 60 Hz, and matched entry speed. The reference at 650 KCAS/full throttle ran 15 s and stayed within about 0.006° of level in both variants. Injected 1% stick and trim produced about 16° and 3.2° bank for the coupled variant. Reproduce the evidence or report why the results differ.

Run paired speed and throttle comparisons, both model variants, and a matched browser-vs-headless case. Measure decoded and post-arbiter stick/trim, controller mode, Mach and dynamic pressure, thrust, sideslip/body rates, bank, actual surfaces, and model roll-moment components. Record the first divergence. Provide a small clean and disturbed fixture for R2, plus a failing regression if the reported drift reproduces. If the clean model cannot reproduce the user’s flight, give a bounded browser capture procedure and exact signals/settings to capture. Keep injected bias and an observed user fault distinct. A targeted model-fix patch can follow once you can demonstrate the cause and its regression test. Leave generic trim/controller changes to R2. Run the focused F-35B WASM test and record the exact command and baseline.
```

### P1 · G-command pitch

```text
Implement an isolated F-35B conventional pitch controller and tests. First record Legacy replay traces from both native variants, with the existing keyboard shaping and trim behavior. Then implement the axis-to-load mapping with exactly +1 g at effective stick center, verified positive-up CG accelerations/Nz, a bounded AoA target, and pitch-rate damping. One component owns pitch trim in G command. Cover output limits, low dynamic pressure, saturation, and reset or handoff. Start with a standalone controls module or the owning model's isolated harness. Hand I1 a narrow adapter proposal and patches for each model variant. Do not edit the two shared F-35B FCS XML files or fly app composition while other writers own them.

Provide real-WASM or isolated model-in-loop traces of push, pull, hold, release, and an unreachable target. Start with ±0.1 g from neutral within 3 s in settled, upright, feasible cases. Test multiple speeds and weights, banked release, keyboard and spring-centered axes, and ownership transitions. Record requested/limited/measured G, commanded/actual AoA and surfaces. Verify Legacy and direct/manual behavior and require STOVL tests before integration. No wing-level or altitude capture is implicit in this pitch mode.
```

### H1 · Fixed-step host

```text
Extract the reusable accepted-step operation in fly/src/flight/physics/ and simulator sampling support in fly/src/flight/jsbsim/. Own the single-step API, step tokens, reset/discontinuity reporting, and fixture for controller sample plus candidate result. Keep the normal render accumulator using the same operation. Preserve contact gating, fault rollback, G/replay accounting, and space paths. Snapshot UI state separately. Start with a fake step consumer, then implement C172P truth sampling with required-property validation and SI NED/FRD units for A1/A2. Leave createFlightSimApp.ts and final control ownership to I1. Do not advance an evaluator from UI or render refresh.

Test identical command sequences under different render schedules; verify hold and reset, generation changes, and accepted-step callback exactly once. Prove authoritative time/dt, geodetic origin, acceleration and gyro signs, north/east/down displacement, and airspeed units with real WASM. Include ground/contact and unusual step outcomes where applicable. Give I1 a minimal application integration diff or note and give L1/A2 a small versioned fixture. Start with fixedStepLoop.test.ts and physicsRate.integration.test.ts.
```

### A1 · ArduPlane reference

```text
Establish the civilian C172P SITL reference profile. Own autopilot/config/ardupilot/ and an opt-in reference harness. Pin a stock ArduPlane build by SHA and start one local JSON SITL instance with isolated state. Record the exact launch command, dependencies, local addresses, startup origin/pose, expected actuator rate, timestamp behavior and normal arming/estimator checks. Capture the actual first binary actuator exchange, LF-framed truth, step/counter trace and stationary GPS/estimator readiness. Test the 120 Hz pairing first and record what the build emits. Use the synthetic peer until H1's WASM sampler is ready. Return the reproducible command and fixtures to A2/H1.

Record C172P channel functions and calibrated fixed linkages separately, including polarity and trim baseline. After integration qualify single-axis pulses, FBWA corrective response and the specified 10-minute calm and 10 kt wind LOITER flights. Publish actual orbit, altitude and speed errors, saturation, estimator faults, latency and takeover evidence. Use a suitable test runner for the longer qualification. A successful synthetic handshake is an interim result. If the build/rate fails, provide the trace and the smallest demonstrated correction.
```

### R2 · Bank hold and trim

```text
Implement an isolated conventional-airborne roll law using R1's fixture, with intentional stick deflection commanding roll rate and a one-time bank capture after arrest on release. Give one bounded downstream bias ownership of persistent disturbance compensation and expose the correction, target, saturation and actual surface. Keep manual trim as a bias in the new mode. Generic direct-control auto-trim stays on its existing direct path. Include correct initial and transition behavior, anti-windup, bank-angle capability limits, and explicit handoff to Manual, STOVL and the in-sim autopilot. Hand I1 the adapter and narrow patches; avoid competing edits to the shared F-35B XML files and fly app.

Test centered/no disturbance, commanded roll and release at moderate bank, transient gust, persistent positive and negative moments, high dynamic pressure, saturation and recovery, and both F-35B variants. Qualify at 60 and 120 Hz and check the user-selectable 30 Hz profile for instability. Plot bank error, rate, bias and surface. Use the design's initial feasible-case targets of 2° after 5 s and residual drift below 0.2°/s over the following 5 s. Check apparent neutral with the calibrated dead zone and preserve intentional bank. Verify the auto-trim toggle affects bias learning with a continuous transfer. Treat any R1 model fix separately in the evidence.
```

### L1 · Controller language and evaluator

```text
Implement the v1 typed control-program format in an isolated fly/src/flight/controlLab/language/ module. Own the versioned graph/schema, small text parser/printer, diagnostics, pure evaluator, and fixtures. Start from the C172P port fixture in this packet. Support signals, constants and gains, arithmetic, comparisons/select, clamp, filter, explicit initialized delay and integration, and trace taps. Validate ports and units, reject instantaneous cycles and nonfinite results, and enforce operation/state bounds. Use explicit prior state and return a candidate for the host to commit. Keep source comments, stable node IDs and source error spans. Publish the shared fixture and callable interface first.

Prove semantic equivalence and equal output traces from graph/source in both directions, including save/reload, valid edits and reset. Test invalid or missing required values separate from a valid zero, incompatible units, feedback without delay, invalid arithmetic, resource bounds, and repeatability when a candidate tick is discarded. Keep UI, aircraft authoring, arbitrary guest code and SITL outside this package.
```

### L2 · Blocks and Source editor

```text
Build the Flight Controls tab module under fly/src/flight/controlLab/ui/ using the shared graph and evaluator contract. Start with a fixture and mock host. Keep one valid project revision projected to Blocks and editable Source. Test a candidate UI library against keyboard navigation and programmatic edits before committing it. Preserve visual layout, stable IDs, comments, invalid drafts and diagnostics. Applying a valid candidate and granting live authority are explicit. Expose measured and target bank, command versus actual surface, saturation and current owner when the lesson trace is connected. Use existing tab and accessibility conventions. I1 owns root app/tab wiring.

In browser tests, change a gain in Source and see the block update, rewire Blocks and see equivalent source update, save/reopen, introduce invalid text, verify the last valid revision remains available and active, repair and apply at the next allowed boundary, then restore the preset. Verify keyboards and visible units. Report the UI fixture and any exact host/tab requirements to I1 and L3.
```

### L3 · First C172P lesson

```text
Build a repeatable civilian C172P wing-level experiment under fly/src/flight/controlLab/lessons/ using the accepted step and program fixtures. Start from the existing C172 roll and benchmark-route headless patterns. Pin airframe, initial pose, controller revision, input trace, disturbance and dt. A student predicts a gain change, compares the same disturbance in two independent runs, and restores the baseline. Expose target and measured bank, command, actual surface, saturation and owner against simulation time. Reuse existing recorder conventions and show how to rerun the physics from the saved project/fixture.

Show repeated baseline runs agreeing within a declared tolerance and one changed gain producing a measurable response difference. Provide traces for L2 early. Require the end-to-end Blocks↔Source edit before accepting the lesson, with no build tools for the student. Aircraft Builder and ArduPilot are independent.
```

### B1 · Aircraft authoring

```text
Build an isolated civilian aircraft-authoring prototype on the existing aircraft mod schema and loader. Use a clone of an existing licensed training template with a new aircraft ID. Own the builder module, validation and import/export fixtures. Preserve source files and provenance. Expose unit-tagged mass/CG, reference geometry, aerodynamic data and actuator linkage. Keep geometry preview and authored aerodynamic data separate. Reuse mod-template-aircraft and the existing JSBSim asset hydration path. Coordinate any required manifest extension with I1 before editing shared files.

Acceptance is clone, change one mass or CG setting, validate, export, load into a clean session, and run a repeatable flight smoke test. Verify the intended FDM property actually changed. Reopening the export must preserve authored inputs and assets. Reject missing assets, invalid inertia, inconsistent units and duplicate identifiers with useful errors. Keep the original aircraft, controller and lesson independently versioned. Return a manifest-validator result and an actual loader/flight check with the exact bundle and procedure.
```

### A2 · Bridge and transport

```text
Implement the loopback Python asyncio, WebSocket, UDP, and MAVLink bridge in autopilot/tools/ardupilot_bridge/ and its TypeScript transport client under autopilot/src/. Own the exact v1 envelope schema and byte fixtures. Use the starter fixture, then verify against the pinned A1 capture. Bind loopback, validate the allowed browser origin and per-launch token, allow one browser and one Plane process per epoch, and keep telemetry from blocking physics. Use finite inputs and a monotonic wall-time watchdog. Implement one transaction in flight, idempotent WebSocket state, and abort/reinit for an ambiguous UDP retry after reply. Reinitialize the reference process before opening a new flight session.

Test fake browser and Plane peers with initial truth, duplicates during and after reply, delayed frames, gaps, loss, wrap and restart, malformed/wrong-peer/session traffic, hold and timeout, and reordered MAVLink ACK/heartbeat. Publish exact fixtures, pinned dependencies and test commands. Keep surfaces mapping in the C172P profile and authority/application wiring with A3/I1.
```

### A3 · SITL control authority and panel

```text
Implement ArduPilot authority/status and existing Autopilot tab behavior in autopilot/src/. Start with mocked transport and accepted-step results. Plane controls roll, pitch, yaw and throttle together only with a confirmed fresh, armed, ready LOITER session and valid actuator data. Explicitly apply profile trim, flaps and brakes during transfer. Take control immediately and atomically, stay in local control after stick release, and resume locally if a hold made readiness stale. Handle unexpected mode changes, lost readiness, and discontinuities as specified. Preserve built-in autopilot's per-axis behavior. I1 owns createFlightSimApp.ts, real driver handoff, and HUD wiring.

Prove a late LOITER ACK/heartbeat cannot undo takeover, stale UDP or mode changes cannot continue using actuators, and paused/hidden/terrain holds have a tested recovery path. Mock and test readiness, engage, operator takeover, disconnection, fault, resets, and re-engagement. Give I1 a wiring patch or clear entry points and have A1 run the final live C172P gates.
```

### I1 · Integration and release review

```text
Own fly/src/flight/createFlightSimApp.ts, root tab/settings/HUD wiring, coordinated package adoption, and the final F-35B model adapter merge. Establish an isolated integration baseline and reconcile existing in-progress user changes without copying them into unrelated patches. Integrate only reviewed slices. Keep telemetry/model diagnosis, bank hold, and G pitch in separate diffs. Use one control writer with explicit local setpoint vs actuator paths, one physics driver, and one generation per active authority. Preserve manual flight, built-in autopilot, STOVL, save/reload and normal route cleanup. Integrate SITL and the lab one at a time, then test mode transitions and both paths in one build.

Review the highest-risk integration assumptions: rates/radians and signs, stale output after reset, double steps during duplicate events, AP and trim double-writing, unexpected stored trim during migration, input dead zone, UI updates that evaluate twice, and false SITL engagement. Recheck existing F-35B WASM, powered-lift, fixed-step and app autopilot tests. Require R1's evidence before claiming the reported roll fixed. Require Legacy and new pitch/roll traces, genuine two-way editor changes with repeated A/B runs, builder import+flight, and the live pinned SITL acceptance suite independently for each completed slice. Record measured acceptance and blockers. No open-ended rewrite or release/publish operation is part of this prompt.
```

### W1 · Expert Rust/WASM SDK

```text
Build a versioned Rust-to-WASM template and isolated controller execution module after lab v1 passes. Reuse the host's typed inputs, outputs, revision, accepted-tick and reset/authority rules. Expose modules in the editor with typed ports and source/reference editable in the expert workflow. Audit the current synchronous mod runner's timing checks before reuse. Choose terminable isolated execution or deterministic instruction metering with memory bounds and measured deadline behavior. Keep evaluation out of the UI/physics thread and tag results so stale replies have no authority. Preserve the core evaluator/host interface.

Demonstrate equivalent visual and Rust controllers with a replay trace and declared numerical tolerances. Exercise trap, non-terminating guest, invalid ABI, oversized memory, missing capabilities, nonfinite commands and late replies. The simulator follows its known recovery path with no stale command or state commit. Record end-to-end sample-to-result latency and deadline misses at the supported control rate. Scope the work to the simulator SDK.
```

## Review checkpoints

1. **Contracts.** H1 sample and step fixture, L1 graph/source fixture, A2 wire schema, and A1 captured startup match where they meet. I1 resolves issues at those boundaries and records ownership before merging.
2. **Handling.** Keep raw roll reproduction evidence, the independent disturbance regression, paired Legacy/G-command traces and protection tests for Manual/STOVL. Classify any browser report without a reproducer as open.
3. **Lab.** Verify a student can use both edit directions and compare traces. Verify the exported civilian aircraft flies through the normal loader. These are separate acceptance decisions.
4. **SITL.** Require real C172P ground initialization, FBWA response, two LOITER runs, and takeover/recovery with a dropped or stale link. Record the actual profile and test host with the results.

## Pitch follow-up after the first playtest

P1 produced a standalone body-normal controller and local adapter patches for later integration. The reviewed app still takes its legacy path. The playtest calls for earth-relative vertical acceleration and a verified push response. Use the follow-up design and prompts below in place of P1’s original body-normal target. The first two prompts can run in parallel. Give the integration owner exclusive ownership of shared app and aircraft XML edits. [Revised pitch design](flight-controls-and-aircraft-lab.md#earth-relative-pitch-and-acceleration-display)

### Reproduce nose-down loss · Gemini Neon

```text
Investigate the 0SFS F-35B report that push input cannot pitch down. Own a focused browser/real-WASM reproduction, trace, and a regression fixture. Establish the actual build/checkout, variant, physics rate, selected law, AP/STOVL state, controller which owns pitch, and settings. On the reviewed checkout the new prototype is standalone and the app still routes Legacy plus the generic pitch trim. Verify what the user's build runs. Test keyboard and spring-centered gamepad, push directly from neutral and immediately after a held pull, with trim enabled and disabled. Start with the reproduced 60 Hz Legacy case at 650 KCAS and 10,000 ft, full throttle, two seconds of pull, one second of release, then half push. Log raw/effective pitch axis, pilot or AP ownership, pitch limiter and trim, final elevator command/actual motion, body pitch rate, body-normal Nz and local-vertical acceleration. Exercise the actual browser input path. Report the first point where the push disappears or becomes limited. If it reproduces, leave a failing regression and propose the narrow fix. Make no competing app or XML edits.
```

### Local acceleration sampler and display · Gemini Neon

```text
Implement a pure CG local-acceleration sampler and a read-only row in the existing G-forces tab for signed Vertical acceleration and Horizontal magnitude. Use the revised pitch spec. Read JSBSim Nx, Ny, Nz and orientation together at a physics boundary. Rotate FRD [Nx, Ny, -Nz] to local NED, then account for local gravity for net acceleration. Cross-check against local velocity change. Keep the Pilot G HUD indicator and its vision/passout behavior on the existing seat signal. Include requested, feasible and measured vertical acceleration in the controller telemetry contract. Test level steady flight (0 vertical, 0 horizontal), upward/downward acceleration, a coordinated 60-degree bank at about 2 g normal (near 0 vertical, about 1.73 g horizontal), and missing data distinct from zero. Give the integration owner the view and sampler ports. Leave app composition to that owner.
```

### Revise and integrate the F-35B pitch law · Astra high or the strongest coding model available

```text
Take the standalone P1 controller and both XML adapter proposals, the nose-down trace, and the local acceleration sampler. Change the conventional default to earth-relative vertical acceleration command. Center is zero net vertical acceleration, pull positive, push negative. Keep the measured body-normal and AoA envelopes on the inner controller. Bound banking compensation and handle near-zero or reversed vertical authority with explicit fallback and anti-windup. Integrate through the normal browser input and single control-writer path with exclusive pitch-trim ownership. Keep Legacy selectable. Verify the coordinated 60-degree bank case, feasible pull/push/release and pull-to-push, low authority, profile rates, both aircraft variants, and Manual/AP/STOVL handoffs. Prove requested sign, actual elevator response, and measured vertical response in the labeled browser test build. Record a reproducible test route and exact fixture results.
```

Existing focused checks from the review checkout are below. These checks predate the proposed implementation. Rerun the relevant checks on each agent’s actual baseline.

```sh
# In 0sfs/fly. Existing F-35B flight model and app autopilot. 76 tests passed.
./node_modules/.bin/vitest run --configLoader native --maxWorkers=2 src/flight/jsbsim/f35b.integration.test.ts src/flight/createFlightSimApp.autopilot.test.ts

# In 0sfs/fly. Existing control and recorder behavior. 34 tests passed.
npm test -- ../controls/tests/autoTrim.test.ts ../controls/tests/applyFlightControls.test.ts ../logging/tests/flightRecorder.test.ts

# In 0sfs/F-35B. Existing aircraft manifest validation passed.
npm run validate
```
