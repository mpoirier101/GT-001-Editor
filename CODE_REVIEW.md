# GT-001 Editor — Code Performance and Best Practices Review

**Revision reviewed:** `84602ab` (`v1.0.0`, `main`)
**Review date:** 2026-12-16
**Release snapshot:** This report describes v1.0.0 at `84602ab`. Version 1.0.1 applies the follow-up UI fixes and aligns CI with .NET 10; the remaining app-level findings below stay open unless a later release says otherwise.
**Vendor-document follow-up:** The local vendor references `reference/GT-001 MIDI Implementation.pdf` and `reference/GT-001 User Manual.pdf` were extracted and used to verify parameter offsets, option ranges, patch footprint, and port references. The affected findings below were revised after that check.
**Scope:** All tracked C# and XAML source, project files, CI workflow, installer, documentation, and the local `reference/` material used only to check parameter metadata.
**Not performed:** hardware-in-the-loop testing, real-time UI profiling, or a WRITE against a GT-001. Findings that depend on device or driver behavior are identified as such.

## 1. Executive summary

This is a useful and reasonably organised WPF utility, not a throwaway prototype. The protocol layer is isolated, MIDI transport is behind an interface, the project uses nullable reference types, and the protocol tests pass. The main concerns are not raw CPU speed: they are a nonfunctional WRITE chooser, inconsistent FX parameter metadata, unsafe WinMM buffer/thread lifetime handling, a cancellable-sync race, and avoidable work on the WPF UI thread.

### What I ran

| Check | Result |
|---|---|
| Release build of the full solution on .NET 10 | Succeeded: 0 errors, 0 warnings with default analyzer settings |
| Protocol test suite | Passed: 19/19 tests in about 1.4 s |
| Rebuild with `AnalysisLevel=latest-recommended` | 42 analyzer diagnostics; the most relevant are nine unchecked WinMM return values and one undisposed-owner warning |
| Release-mode parameter/state probe | 594 parameter definitions, 33 duplicated addresses, 1,041-byte modeled request, 1,329-byte regular patch, and roughly 2.96 MB allocated by 594 `PatchState` updates |
| Vendor MIDI implementation cross-check | 38 FX definitions use addresses the manual assigns to other parameters; the documented PATCH footprint extends to 2,107 bytes rather than 1,329; several enum tables omit or mislabel documented values |
| Git working tree | Clean on `main` at tag `v1.0.0` before this report was added |

### Overall assessment

| Area | Assessment |
|---|---|
| Protocol encoding and decoding | **Good foundation, inaccurate catalog in places.** Clear types, checksum tests, range validation, and no runtime MIDI library dependency. The FX offset and enum metadata need correction against the vendor manual. |
| Hardware/MIDI reliability | **Needs work before relying on WRITE.** Native-buffer lifetime, partial open cleanup, channel selection, and write verification all need attention. |
| UI responsiveness | **Acceptable on the happy path; fragile under delay or load.** Several synchronous transport calls and file writes happen on the UI thread. |
| Data/UI performance | **Scalable only by accident.** A complete sync performs hundreds of whole-state copies and causes full UI rebuilds. |
| Architecture and testability | **Early-stage.** A 2,867-line code-behind class holds UI, orchestration, formatting, logging, and domain logic; only the protocol project has tests. |
| Build and release hygiene | **Mismatched.** CI installs .NET 8 and contributor docs say .NET 8, while every project targets .NET 10. |

## 2. Priority findings

| ID | Priority | Finding | Primary impact |
|---|---|---|---|
| H1 | High | The WRITE target chooser creates editable controls but never displays them | Users cannot choose the destination or name; the wrong User patch can be overwritten |
| H2 | High | The special FX parameter block uses ASSIGN TARGET codes as patch addresses; 33 addresses collide | FX parameter reads/writes target unrelated parameters or wrong memory |
| H3 | High | WinMM SysEx timeout/close path can free buffers still owned by the driver; partial opens leak ports | Native crash/corruption risk and blocked MIDI ports after a failed open |
| H4 | High | A cancelled sync task can clear the completion sources of the newer sync | Rapid patch changes can make sync fail with a null reference or timeout |
| H5 | High | CI requests .NET 8 while projects target .NET 10 | CI is not reproducible; a runner with only the requested SDK fails with an unsupported-target error |
| H6 | High | Patch selection uses a one-shot output port per MIDI message and code/docs disagree on the port name | Bank Select/Program Change may be unreliable or sent on the wrong port; the manual confirms CTRL/DAW CTRL modes but not the exact WinMM names |
| H7 | High | WRITE reads and writes only 1,329 bytes, while the manual's PATCH table extends to at least 2,107 bytes | Quick-setting names and the real special-FX fields (AC SIM, ROTARY 2, TERA ECHO, OVERTONE) are omitted from the copy |
| M1 | Medium | Synchronous MIDI waits and `Thread.Sleep` run on the UI thread | Visible freezes, worst case tens of seconds |
| M2 | Medium | Full sync performs O(n²) state copying, repeated full UI rebuilds, and synchronous log writes | Avoidable allocation, GC pressure, and UI stalls |
| M3 | Medium | Several enum tables omit CUSTOM entries or use the wrong SUB OD/DS value map and range | Valid patch types cannot be labeled, selected, or decoded correctly |
| M4 | Medium | An invalid FX-chain response is still treated as a completed sync | Editor can report success while retaining a stale chain |
| M5 | Medium | Fixed delays, no reconnect/port refresh, no request throttling or retry | Slow or hot-plugged hardware requires restarting the app; fragile timing |
| M6 | Medium | WRITE is reported complete without device confirmation, and the status text is permanently collapsed | Misleading success feedback; users cannot see sync/write state |
| M7 | Medium | UI/orchestration logic is untestable code-behind; transport, state, storage, and UI have no tests | High regression risk and slow future changes |

## 3. High-priority findings

### H1. The WRITE chooser does not let the user choose anything

**Evidence:** In [MainWindow.xaml.cs:635–668](src/GT001.Editor.App/MainWindow.xaml.cs#L635-L668), `ShowWriteTargetDialogAsync` creates a destination `ComboBox` and a name `TextBox`, but then shows only a standard `MessageBox` whose text contains a snapshot of the name. The controls are never placed in a window and the returned target always uses the precomputed `selectedSlot` and `nameBox.Text`. The method is also marked `async` without awaiting anything.

The default target is the currently selected User patch, or U001 if a Factory patch is selected. Consequently a user cannot select another slot or edit the name, despite the [README](README.md#L47) promising both. If the selected slot has no cached name, the saved name becomes `UNTITLED`.

**Impact:** The most safety-sensitive workflow always targets an implicit slot, with no usable confirmation of the actual destination. This is the first thing to fix before another WRITE is offered to users.

**Recommended fix:** Replace this with a real modal window or an inline confirmation panel containing the destination list and editable name, and await `ShowDialog()` through a small helper. Return `null` on Cancel. Keep the existing `NormalizePatchName`/`EncodePatchName` helpers, but test them separately. Removing `async` from the method is fine if the dialog remains synchronous.

### H2. Special FX parameters use ASSIGN TARGET codes as patch addresses

**Evidence:** [TemporaryPatchParameters.cs:261–308](src/GT001.Editor.Protocol/TemporaryPatchParameters.cs#L261-L308) builds the standard FX1/FX2 ranges, then appends "special" parameters at `60 00 05 04` through `60 00 05 29`. Cross-checking against the vendor MIDI implementation explains the mistake:

- The manual's PATCH parameter map (MIDI Implementation PDF pp. 25–27) assigns `00 00 05 04` to **FX2: PHASER: MANUAL**, `05 05` to PHASER: RESO, `05 06` to PHASER: STEP RATE, and so on through the other FX2 standard effects. These are real patch fields already modeled by the shifted standard FX2 templates.
- The real special parameters are at `00 00 10 10`–`00 00 10 3A` (MIDI Implementation PDF pp. 32–33).
- The values `05 04`–`05 29` used in the app's `special` array appear in the manual's **Table 'ASSIGN TARGET'** (PDF p. 47), where they are target identifiers for footswitch/expression assignments, not Data Set addresses.

A Release-mode probe and an effect-group comparison against the parsed PATCH table found **38 app definitions** whose address is not documented for their own effect group: 18 ROTARY 2, 8 AC SIM, 7 TERA ECHO, and 5 OVERTONE fields. The mistake produces **33 duplicated patch addresses**, each shared by two definitions. Examples:

- `fx1.acSim.body` and `fx2.phaser.manual` both map to `60 00 05 04`.
- `fx2.teraEcho.hold` and `fx2.pan.type` both map to `60 00 05 24`.
- `fx2.acSim.high` and `fx2.tremolo.waveShape` both map to `60 00 05 13`.

[DecodeFromDataSet](src/GT001.Editor.Protocol/TemporaryPatchParameters.cs#L532-L561) tests every definition independently, so one incoming byte is emitted as values for both definitions. The documented field sets also differ: the manual lists TOP, BODY, LOW, and LEVEL for AC SIM (the app uses BODY, LOW, HIGH, LEVEL), and MODE, TIME, FEEDBACK, TONE, EFFECT LEVEL, and HOLD for TERA ECHO (the app has seven fields, renaming TIME as Spread Time and adding an undocumented Direct Mix).

The manual supplies these replacement offsets (bytes after the temporary-patch base `60 00 00 00`):

| Region | Documented offsets | Fields |
|---|---|---|
| FX1 AC SIM | `10 10`–`10 14` | TOP `10 10`, BODY `10 11`, LOW `10 12`, LEVEL `10 14` |
| FX1 ROTARY 2 | `10 16`–`10 1E` | BALANCE `10 16`, SPEED_SEL `10 17`, RATE_SLOW `10 18`, RATE_FAST `10 19`, RISETIME `10 1A`, FALLTIME `10 1B`, DEPTH `10 1C`, LEVEL `10 1D`, DIRECT_MIX `10 1E` |
| FX2 AC SIM | `10 1F`–`10 23` | TOP `10 1F`, BODY `10 20`, LOW `10 21`, LEVEL `10 23` |
| FX2 ROTARY 2 | `10 25`–`10 2D` | BALANCE `10 25`, SPEED_SEL `10 26`, RATE_SLOW `10 27`, RATE_FAST `10 28`, RISETIME `10 29`, FALLTIME `10 2A`, DEPTH `10 2B`, LEVEL `10 2C`, DIRECT_MIX `10 2D` |
| FX2 TERA ECHO | `10 2F`–`10 34` | MODE `10 2F`, TIME `10 30`, FEEDBACK `10 31`, TONE `10 32`, EFFECT_LEVEL `10 33`, HOLD `10 34` |
| FX2 OVERTONE | `10 36`–`10 3A` | DETUNE `10 36`, TONE `10 37`, UPPER_LEVEL `10 38`, LOWER_LEVEL `10 39`, DIRECT_LEVEL `10 3A` |

**Impact:** This is a confirmed catalog error, not an intentional alias. Depending on which effect type is active, editing a special FX control can change a standard FX2 parameter, and normal FX2 edits can alter bytes the app labels as a special effect. The real special-effect values are not read or edited at all, and the wrong addresses collide with valid standard FX2 parameters. This is independent of the current parameter UI hiding inactive effect types: all definitions are decoded on every response and all definitions are valid write routes.

**Recommended fix:** Replace the `special` offsets and field sets above from the manual, adjust the `fx1.type`/`fx2.type` support mapping if required, and expand the modeled read range so it includes offsets `10 10`–`10 3A`. Add a test built from the manual's PATCH table: for each effect group, every definition must point to a documented address for that group. Remove the collisions rather than allow-listing them. Round-trip tests should cover AC SIM, ROTARY 2, TERA ECHO, OVERTONE, and the FX2 standard fields they currently shadow.

### H3. WinMM buffer lifetime and partial-open handling are unsafe

**Evidence:** In [WinMmMidiTransport.cs:228–256](src/GT001.Editor.Midi/WinMmMidiTransport.cs#L228-L256), `SendSysEx` waits at most five seconds for completion. On timeout it only logs a message, then calls `midiOutUnprepareHeader` without checking its return value and finally frees the header and data pointers. Microsoft's documentation says the application must wait until the driver is finished before calling `midiOutUnprepareHeader`, must call it before freeing the buffer, and that the call returns `MIDIERR_STILLPLAYING` if the buffer is still queued ([midiOutUnprepareHeader](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/nf-mmeapi-midioutunprepareheader)).

Related issues in the same file:

- `Close` calls `ManualResetEventSlim.Set()` on pending completion objects at [lines 119–122](src/GT001.Editor.Midi/WinMmMidiTransport.cs#L119-L122), while `SendSysEx` removes and disposes the same object at [lines 251–253](src/GT001.Editor.Midi/WinMmMidiTransport.cs#L251-L253). A concurrent close can therefore set a disposed event or release a buffer too early.
- `Open` ([lines 71–92](src/GT001.Editor.Midi/WinMmMidiTransport.cs#L71-L92)) has no rollback after the input opens. If buffer preparation, `midiInStart`, or output open fails, the input port and already-prepared buffers remain allocated/open.
- Nine WinMM return values are ignored, including `midiInStop`, resets, closes, unprepares, and the Close-path unprepare at line 247. The recommended-analyzer build reported CA1806 for each one.

**Impact:** Under a driver stall, device reset, or port unplug, this is native memory corruption/crash territory rather than a managed exception. Even without a crash, a failed connection attempt can leave the device in use until the process exits.

**Recommended fix:** Make ownership explicit. Never free a MIDI header/data block unless it was prepared and then successfully unprepared. On completion timeout, stop the output, wait for a bounded drain callback, and only free after a successful unprepare; if the driver never releases the buffer, intentionally keep it alive and fail the connection rather than freeing it. Coordinate `Close` with an output-send gate/generation rather than signalling users' events from another thread. Perform each open step inside a rollback scope that un-prepares, releases, and closes everything already acquired on failure. Check and surface every WinMM return value.

### H4. A cancelled sync can corrupt the state of the next sync

**Evidence:** `BeginPatchSync` cancels the previous run and replaces the shared `TaskCompletionSource` fields and chunk set ([MainWindow.xaml.cs:949–963](src/GT001.Editor.App/MainWindow.xaml.cs#L949-L963)). The previous `RunPatchSyncAsync` catches cancellation and unconditionally executes its `finally` block ([lines 1019–1024](src/GT001.Editor.App/MainWindow.xaml.cs#L1019-L1024)), which nulls those fields and clears the shared set.

**Failure sequence:** The user selects patch B while patch A is waiting for its Program Change echo. A's cancellation continuation runs and clears the completion sources that B just installed. When B resumes after its echo wait, it reads `_temporaryPatchSyncCompletion` again, gets `null`, and throws a `NullReferenceException` or waits on the wrong run. `_patchSelectionCompletion` has a similar "clear after await" pattern at [lines 1073–1074](src/GT001.Editor.App/MainWindow.xaml.cs#L1073-L1074).

**Impact:** This is a realistic race under normal UI interaction (fast patch changes or a device-originated patch change during sync); it does not require hardware failure.

**Recommended fix:** Put per-run state in a `PatchSyncRun` object containing its own CTS, completion sources, chunk set, selected slot, and a generation number. `BeginPatchSync` cancels and replaces one `_activeSync` reference. The run's `finally` should clean up only if `ReferenceEquals(_activeSync, run)`. Create completion sources with `TaskCreationOptions.RunContinuationsAsynchronously`. Debounce patch selection briefly if rapid requests are a real use case, and add a mock-transport test that starts A, cancels it, starts B, and verifies only B updates the UI.

### H5. CI and contributor documentation target the wrong .NET version

**Evidence:** The workflow installs `dotnet-version: 8.0.x` in [.github/workflows/build.yml:17–20](.github/workflows/build.yml#L17-L20). The app targets `net10.0-windows10.0.19041.0` in [GT001.Editor.App.csproj:13](src/GT001.Editor.App/GT001.Editor.App.csproj#L13), and every library targets `net10.0`. [CONTRIBUTING.md:7](CONTRIBUTING.md#L7) says .NET 8, while [README.md:33](README.md#L33) correctly says .NET 10.

**Impact:** On a runner that has only the SDK installed by the workflow, restore/build fails with NETSDK1045 ("current .NET SDK does not support targeting .NET 10"). CI may accidentally work today if the image also happens to include a newer SDK, but the workflow does not guarantee it. Local success on this machine is due to installed .NET 10 SDKs, not the workflow.

**Recommended fix:** Change the workflow to `10.0.x`, update [CONTRIBUTING.md](CONTRIBUTING.md#L7), and add a `global.json` pin (for example `10.0.100` with an appropriate `rollForward`) so developer and CI behavior agree. The local checks in the [README](README.md#L51-L59) remain valid once CI matches.

### H6. Control-port patch selection is fragile, and the exact Windows port name is unresolved

**Evidence:** [MainWindow.xaml.cs:16–17](src/GT001.Editor.App/MainWindow.xaml.cs#L16-L17) looks for `GT-001 Ver1-1 CTRL`; [README.md:40–41](README.md#L40-L41) documents `GT-001 Ver1-1 DAW CTRL`. Only one can match the installed driver. The User Manual (PDF p. 71) confirms that device-selection modes named `GT-001`, `GT-001 CTRL`, and `GT-001 DAW CTRL` exist (the last is noted as Windows-only), but it does not document the exact WinMM port strings or the `Ver1-1` suffix. The code and README therefore still disagree, and the manual alone cannot settle which spelling the Windows MIDI driver exposes. If the code constant does not match, selection silently falls back to the main output after the initial port list is captured at [lines 1058–1071](src/GT001.Editor.App/MainWindow.xaml.cs#L1058-L1071).

When a control output is found, `SendPatchChangeToOutputPort` sends Bank Select MSB, Bank Select LSB, and Program Change as three separate `SendToOutputPort` calls ([Gt001MidiService.cs:74–79](src/GT001.Editor.Midi/Gt001MidiService.cs#L74-L79)). Each call opens the port, sends one short message, calls `midiOutReset`, and closes the port ([WinMmMidiTransport.cs:137–151](src/GT001.Editor.Midi/WinMmMidiTransport.cs#L137-L151)). `midiOutShortMsg` is allowed to queue a message rather than return only after transmission, and `midiOutReset` terminates pending output ([midiOutShortMsg](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/nf-mmeapi-midioutshortmsg), [midiOutReset](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/nf-mmeapi-midioutreset)). The reset/close return values are also ignored.

**Impact:** Depending on the driver, the bank-select bytes may be lost before Program Change arrives, leaving patch selection on the wrong bank. Opening and closing three times is also unnecessarily slow. The name mismatch can disable the dedicated port entirely. This needs verification against the actual driver port list before choosing which spelling is correct.

**Recommended fix:** Keep the dedicated control output open for the session and send the three short messages in order on that handle. Match the real discovered port name, or prefer an explicit user-selectable port with sensible defaults. Add diagnostics showing which output was chosen. Do not immediately reset a shared output after queued short messages unless the Windows driver contract is proven to require it.

### H7. WRITE copies only 1,329 bytes of a patch that extends to at least 2,107 bytes

**Evidence:** The vendor PATCH parameter map (MIDI Implementation PDF pp. 17–39) is the data layout for USER patches and the TEMPORARY PATCH. It includes:

- Quick-setting names at offsets `00 00 0A 40`–`00 00 0F 47`.
- The actual FX special parameters at `00 00 10 10`–`00 00 10 3A` (see H2).
- The highest documented patch field at offset `00 00 10 3A`, giving a footprint of **2,107 bytes** (offsets 0–2,106; size encoded as `00 00 10 3B`).

The app instead defines `RegularPatchDataSize` as `new(0x00, 0x00, 0x0A, 0x31)`, which linearizes to **1,329 bytes** ([PatchMemory.cs:9](src/GT001.Editor.Protocol/PatchMemory.cs#L9)). `RequestTemporaryPatchForWrite` requests exactly that range ([Gt001MidiService.cs:99–100](src/GT001.Editor.Midi/Gt001MidiService.cs#L99-L100)), the window allocates a 1,329-byte destination buffer ([MainWindow.xaml.cs:616–619](src/GT001.Editor.App/MainWindow.xaml.cs#L616-L619)), and `WriteUserPatch` truncates and writes only the first 1,329 bytes ([Gt001MidiService.cs:111–139](src/GT001.Editor.Midi/Gt001MidiService.cs#L111-L139)). The existing test named `BuildsRegularPatchWriteDataSet` builds its payload from that same constant ([Gt001ProtocolTests.cs:191–202](tests/GT001.Editor.Protocol.Tests/Gt001ProtocolTests.cs#L191-L202)), so it cannot catch this mismatch.

**Impact:** A WRITE copies only the first 1,329 bytes from the temporary patch. The destination slot's quick-setting names and every real special-FX parameter at `10 10`–`10 3A` are not copied; those destination bytes can remain from the previously stored patch. The result can be a hybrid patch and is not a faithful save of the current TEMP sound, even though the app reports success. The impact is currently masked because H2 maps the FX special controls outside the modeled/requested range as well.

**Recommended fix:** Treat the full documented patch footprint (at least 2,107 bytes through offset `10 3A`) as the transfer unit. Confirm with the GT-001 whether the device expects exactly the documented last field or the entire padded slot; do not invent padding without checking. Change `RequestTemporaryPatchForWrite`, `_pendingWriteData`, and `WriteUserPatch` together, then read the full written region back and compare it before reporting success. Update the chunk math: 2,107 bytes is nine 241-byte chunks, not six. Add a test asserting that the write range covers the highest documented PATCH offset (`10 3A`) and all quick-setting-name bytes.

## 4. Medium-priority findings

### M1. Blocking MIDI operations run on the WPF UI thread

**Evidence:**

- `CompletePendingWrite` is invoked from the UI dispatcher and calls `_midi.WriteUserPatch` synchronously at [MainWindow.xaml.cs:716–739](src/GT001.Editor.App/MainWindow.xaml.cs#L716-L739). `WriteUserPatch` sends the current 1,329-byte patch image as six 241-byte SysEx chunks and calls `Thread.Sleep(20)` after every chunk ([Gt001MidiService.cs:111–139](src/GT001.Editor.Midi/Gt001MidiService.cs#L111-L139)). That is at least 120 ms of deliberate UI blocking. The manual-corrected 2,107-byte footprint (H7) would be nine chunks and at least 180 ms of sleeps.
- Each of those chunks and every FX-chain/parameter send waits synchronously in `SendSysEx` for up to five seconds on the calling thread ([WinMmMidiTransport.cs:242–245](src/GT001.Editor.Midi/WinMmMidiTransport.cs#L242-L245)). A stalled write can therefore freeze the current six-chunk window for roughly 30 seconds, or roughly 45 seconds after extending it to nine chunks.
- The patch-name loader sends up to 200 individual requests from a 75 ms UI `DispatcherTimer` ([MainWindow.xaml.cs:462–516](src/GT001.Editor.App/MainWindow.xaml.cs#L462-L516)), so name discovery takes at least about 15 seconds and each send can block the UI on failure. A single parameter edit also waits synchronously at [line 2587](src/GT001.Editor.App/MainWindow.xaml.cs#L2587).

**Impact:** The happy path may be fast enough to hide this, but any slow USB transfer, driver stall, unplugged device, or antivirus-delayed I/O turns into a frozen window. The busy overlay cannot animate while the UI thread is blocked.

**Recommended fix:** Put all transport I/O behind one dedicated worker loop with an async outbound queue. Expose `Send...Async` methods and run chunk pacing, waits, and timeouts on that worker. The UI should only enqueue commands and apply results posted back at a controlled cadence. Do not use `Thread.Sleep` in transport or UI code; use cancellable asynchronous delays or completion signals.

### M2. A full patch sync does quadratic state work, repeated UI rebuilds, and hundreds of synchronous log writes

**Evidence:**

- The modeled catalog has **594** definitions. A full modeled read is 1,041 bytes, delivered in five 241-byte messages in the current flow.
- `PatchState.WithParameterValue` performs a linear scan and allocates a new 594-element array on every update ([PatchModels.cs:30–41](src/GT001.Editor.Core/PatchModels.cs#L30-L41)). The received batch calls it once per incoming value ([MainWindow.xaml.cs:395–420](src/GT001.Editor.App/MainWindow.xaml.cs#L395-L420)). A Release probe applying all 594 values allocated **2,960,496 bytes** in the immutable state objects alone; the actual number applied in a sync can be lower when pending confirmations cause stale messages to be ignored.
- `UpdatePatchStatusText` counts the full list four more times per update ([MainWindow.xaml.cs:2767–2770](src/GT001.Editor.App/MainWindow.xaml.cs#L2767-L2770)). Ring dragging calls `PreviewParameter`, which reaches this path on every changed value, so cursor movement can cause list copying and repeated scans even before anything is sent to MIDI.
- After every received parameter batch, the app rebuilds the whole effect chain and the whole parameter panel ([MainWindow.xaml.cs:416–419](src/GT001.Editor.App/MainWindow.xaml.cs#L416-L419)). A five-chunk sync therefore performs five full layout/control rebuilds rather than one diff.
- Every applied value calls `AddLog` ([line 408](src/GT001.Editor.App/MainWindow.xaml.cs#L408)). `AddLog` uses `File.AppendAllText` synchronously ([lines 2673–2690](src/GT001.Editor.App/MainWindow.xaml.cs#L2673-L2690)), so a successful sync can mean roughly 600 open/write/close cycles on the UI thread, in addition to raw-byte formatting and chunk logs.
- `DecodeFromDataSet` scans all 594 definitions for every message and allocates `Skip().Take().ToArray()` per matching parameter ([TemporaryPatchParameters.cs:532–561](src/GT001.Editor.Protocol/TemporaryPatchParameters.cs#L532-L561)). A synthetic probe of five decodes of the full 1,041-byte payload allocated about 566 KB; this work runs on the WinMM callback thread.

These measurements describe the current v1.0.0 catalog and transfer sizes. After correcting H2/H7, the complete modeled read spans 2,107 bytes, or nine 241-byte chunks; the per-chunk full UI rebuild and logging counts would increase unless the architecture is changed at the same time.

**Impact:** This is the main scalability issue. The protocol itself is tiny, but state management and rendering amplify each sync into thousands of list references, hundreds of file operations, and repeated WPF control construction. It will get worse as the full manual-corrected parameter map is modeled.

**Recommended fix:** Keep a single indexed, mutable working model (`Dictionary<string, ParameterState>` or array slots) with no full-list copy per edit. Add a `ApplyReceivedBatch` that updates indices in place, returns changed IDs, and recomputes status once. Coalesce received chunks for a short interval (for example 16–50 ms on the dispatcher) and refresh the visible controls once; update existing controls or bind to view models instead of clearing and rebuilding the entire panel. Cache model addresses and sorted option lists. Decode through an address-range index and read bytes directly from the payload instead of materializing one array per parameter. Move logging to a bounded asynchronous writer with rolling files, and make raw MIDI hex dumps an opt-in diagnostic mode.

### M3. Several enum tables omit or mislabel values documented in the MIDI implementation

**Evidence:** The manual's option tables and the app's enum definitions disagree in several confirmed places. The app's `ParameterDefinition.Encode` and `Decode` reject anything above `RawMaximum` ([ParameterDefinition.cs:26–61](src/GT001.Editor.Protocol/ParameterDefinition.cs#L26-L61)), so the range errors turn directly into skipped device values or failed sends.

| Parameter | App definition | Vendor MIDI implementation |
|---|---|---|
| `odds.type` | Maximum `0x16`; option list has 22 entries, omitting `0x15` | OD/DS TYPE table (PDF p. 40): `0x15` = CUSTOM, `0x16` = A-DIST |
| `preampA.type`, `preampB.type` | Maximum `0x1B`; options omit `0x19` | PREAMP TYPE table (p. 41): `0x19` = CUSTOM |
| `preampA.speakerType`, `preampB.speakerType` | Maximum `0x09`; options stop at `0x08` | SP TYPE table (p. 41): `0x09` = CUSTOM |
| `fx1.subOdDs.type` | Maximum `0x14`, but reuses the 22-entry OD/DS list containing `0x15`/`0x16` | PATCH map (p. 19): FX1 range `0x00`–`0x14`; SUB OD/DS TYPE table (p. 41) has no CUSTOM and reserves A-DIST at `0x15` for FX2 |
| `fx2.subOdDs.type` | Maximum `0x14`, same reused list | PATCH map (p. 19): FX2 range `0x00`–`0x15`; SUB OD/DS TYPE table: `0x15` = A-DIST (FX2 only) |
| `exp.function` | Maximum `0x05`; options only `0,1,3,5` | CTL/EXP: EXP: FUNC (p. 30): table lists `0` OFF, `1` FOOT VOLUME, `2` PEDAL BEND, `3` WAH, `4` PB/FV, `5` WAH/FV, `6` PATCH LEVEL; the printed range says `00–05`, so `0x06` needs hardware confirmation |

For `subOdDs.type`, the app's reused list labels `0x15` as CUSTOM and `0x16` as A-DIST. The manual instead defines **A-DIST at `0x15` for FX2 SUB OD/DS** and does not offer CUSTOM for SUB OD/DS. All 22 reused options therefore both include unavailable entries and omit documented range coverage. The local `reference/GT-001 Parameter Guide.json` (line 36) independently notes that A-DIST is available for SUB OD/DS only in FX2.

**Impact:** `odds.type` 0x15 and the CUSTOM preamp/speaker options cannot be selected or displayed correctly because no option carries the label, and the raw-max gaps are unexplained. `subOdDs.type` is more serious: on FX2 the documented A-DIST value `0x15` is labeled CUSTOM and blocked by the `0x14` maximum, while the app offers a non-existent SUB OD/DS CUSTOM at `0x15` and an A-DIST entry at `0x16`. `exp.function` values 2 and 4 have no labels, and 6 is rejected. This is a metadata/data-integrity bug, not just a display issue.

**Recommended fix:** Do not reuse one option table across different parameters without filtering. Define separate `OdDsTypeOptions` and `SubOdDsTypeOptions` (FX1 range `0x00`–`0x14`; FX2 adds `0x15` A-DIST), add the missing CUSTOM entries where documented, and use a distinct EXP function option table after confirming the `0x06` discrepancy. Generate option tests from the manual tables and assert that every option is within the raw range, every range value is covered or explicitly documented as reserved, and every decoded device value has a label.

### M4. Invalid FX-chain data still marks the sync complete

**Evidence:** The FX-chain event handler calls `ApplyFxChainPositions(positions)` and then unconditionally calls `MarkFxChainSynced()` ([MainWindow.xaml.cs:276–285](src/GT001.Editor.App/MainWindow.xaml.cs#L276-L285)). `ApplyFxChainPositions` can reject duplicates or an invalid DIV/split/MIX order ([lines 1800–1816](src/GT001.Editor.App/MainWindow.xaml.cs#L1800-L1816)) but returns `void`, so the completion source is signalled either way.

**Impact:** Sync can show "GT-001 synced" while the editor is still displaying its old or default effect chain. Subsequent edits may then be sent against a layout that does not match the device.

**Recommended fix:** Have `ApplyFxChainPositions` return `bool` (or a result enum). Complete the sync only on success; on invalid data, log, retry, or surface a clear sync error. Validate duplicate values in the protocol layer as well as the UI.

### M5. Timing is largely hard-coded, and recovery/hot-plug behavior is missing

**Evidence:** The flow is built around fixed delays and timeouts: 500 ms before startup/identity, 100 ms between identity requests, 250 ms before initial selection, 4 s identity timeout, 750 ms optional Program Change echo, 10 s patch/FX timeouts, 3 s write-data timeout, and 75 ms between name requests ([MainWindow.xaml.cs:26–30](src/GT001.Editor.App/MainWindow.xaml.cs#L26-L30), [lines 835–882](src/GT001.Editor.App/MainWindow.xaml.cs#L835-L882), [line 672](src/GT001.Editor.App/MainWindow.xaml.cs#L672)).

Connection is attempted once when the window loads. If the GT-001 is missing, unplugged, or enumerated later, there is no periodic rescan, no manual Connect/Retry control, and no reconnect path. The write timeout is not extended when progress is being received. `WaitForResponseAsync` creates a `Task.Delay(timeout, token)` whose timer is not cancelled when the response wins ([lines 1083–1108](src/GT001.Editor.App/MainWindow.xaml.cs#L1083-L1108)).

There is also a state-flag ambiguity: `_acceptTemporaryData` is set during every sync but is reset only on failures and close, not on success. After the first successful sync, unsolicited temporary-patch messages continue to pass `ShouldAcceptTemporaryData` ([lines 441–455](src/GT001.Editor.App/MainWindow.xaml.cs#L441-L455)). If live mirroring of hardware edits is intentional, it should be documented and made safe for dirty local edits; otherwise the flag should be reset when a sync completes.

**Impact:** Users must restart after plugging in the device or changing port names. Fixed timings can fail on a slow-starting device and slow every startup. In-flight delays accumulate needlessly, and stale acceptance policy can overwrite or rebuild UI from unrelated traffic.

**Recommended fix:** Model connection and sync as an explicit state machine with retries/backoff, progress-aware timeouts, and cancellation scopes. Add hot-plug/port rescan and a visible Connect/Retry action. Use `Task.WaitAsync(timeout, cancellationToken)` or a linked CTS cancelled when a response arrives, and clear per-run flags in a single `finally` path guarded by the run identity. Make temporary-data acceptance rules explicit.

### M6. WRITE success is optimistic, and status feedback is hidden

**Evidence:** `CompletePendingWrite` sets "Written" and renames the slot immediately after `_midi.WriteUserPatch` returns ([MainWindow.xaml.cs:723–739](src/GT001.Editor.App/MainWindow.xaml.cs#L723-L739)). In the WinMM transport, "return" means the driver finished with the outbound buffer, not that the GT-001 accepted and stored every chunk. There is no device acknowledgment, read-back, checksum comparison, retry, or handling for a partial write. If a later chunk fails, earlier chunks have already been sent and there is no user-visible recovery path beyond an error log.

The `PatchStatusText` element is declared with `Visibility="Collapsed"` in [MainWindow.xaml:171–177](src/GT001.Editor.App/MainWindow.xaml#L171-L177), so "Syncing...", "Written", dirty counts, and sync errors in that element are never shown.

**Impact:** The user cannot distinguish "bytes handed to Windows" from "patch safely stored in the GT-001". Because WRITE overwrites a User patch, optimistic feedback is a safety and trust problem. A failed multi-chunk write can leave a partially updated slot.

**Recommended fix:** Separate `Sending`, `Sent`, and `Verified` states. After the final chunk, request the written region (or enough of it) and compare it with the expected bytes and name before showing success. Expose partial-write failures and offer a retry/read-back. Keep status visible in the main UI and use the existing overlay only for genuinely blocking states. Consider a pre-write backup/export workflow as a future safety net.

### M7. Architecture and test coverage concentrate risk in `MainWindow`

**Evidence:** [MainWindow.xaml.cs](src/GT001.Editor.App/MainWindow.xaml.cs) is 2,867 lines and combines WPF controls, connection/sync state, MIDI sequencing, parameter rendering, drag/drop, logging, and patch-name formatting. [TemporaryPatchParameters.cs](src/GT001.Editor.Protocol/TemporaryPatchParameters.cs) is a 562-line static catalog. The only test project has 19 protocol facts; `Gt001MidiService`, `WinMmMidiTransport`, `PatchState`, `EditorState`, `PatchFileService`, WPF behavior, and installer scripts have no tests. `PatchFileService` is compiled but unused, as is `EditorState.AddLog`; the behavior of those future-facing components is unverified.

The recommended-analyzer build produced 42 warnings. Most are style/performance suggestions (culture-specific formatting, static-member suggestions, concrete collection return types), but some point to real upkeep issues: nine ignored WinMM results, `MainWindow` owning disposable resources without implementing disposal (CA1001), and input/lifecycle cleanup that is handled manually in several event callbacks.

**Impact:** The bugs in H1, H4, H6, M3, and M4 are hard to catch because the logic cannot be exercised without a WPF window and real MIDI ports. Every feature change increases the chance of a regression in sync state, which is already the most fragile part of the app.

**Recommended fix:** Extract a `PatchSession`/`MidiCoordinator` that has no WPF dependency and communicates through an injectable `IMidiTransport` and a `TimeProvider`; keep the window as a thin view with a small view model. Extract the parameter catalog into an indexed domain object and put it behind validation tests. Add tests with a fake transport for request/response completion, cancellation/races, timeouts, chunk reassembly, hot-plug retries, and write flow. Add round-trip/corruption tests for patch files when import/export is implemented. Turn on a focused analyzer set in CI once the high-value diagnostics are fixed.

## 5. Performance profile

The table below summarizes the avoidable work in the current design. "Measured" rows come from the local Release probe; the others are direct source-path counts.

| Scenario | Work performed by current design | Better design |
|---|---|---|
| Initial modeled sync (v1.0.0: 1,041 bytes / 5 chunks; manual-corrected: 2,107 bytes / 9 chunks) | Current code: 594 decoder matches, 594 immutable state updates (measured ~2.96 MB), about 594 synchronous log appends, and 5 full effect-chain/parameter-panel rebuilds. Correcting H2/H7 raises the chunk count to nine | Indexed mutable model; one batched UI refresh; bounded async log queue |
| Ring drag value change | Whole 594-item array copied, linear ID search, four full status-count scans, logging and confirmations on release | Update one slot; coalesce visual binds; compute status incrementally |
| Parameter send | UI thread enters WinMM and can wait up to 5 s per SysEx | Enqueue on MIDI worker; UI returns immediately |
| WRITE (v1.0.0: 1,329 bytes / 6 chunks; manual-corrected: 2,107 bytes / 9 chunks) | Current code: six blocking sends on the UI thread plus six 20 ms sleeps, up to 6 × 5 s waits, and no read-back. The corrected nine-chunk transfer would make those costs worse | Async worker; no sleeps; progress-aware timeout; explicit verification |
| Patch-name discovery (200 slots) | 200 requests timed at 75 ms intervals on the UI dispatcher; at least ~15 s of introduced delay; pending labels keyed only by address | Worker-driven bounded queue, retry only missing names, cancel on sync/tab change |
| Protocol decode of large response | Scans all 594 definitions per message and allocates a temporary array per match | Address index + slices over payload |

The catalog checks are cheap individually; the problem is repeated full-list work during every interaction and during every received chunk. Fixing state shape and batching will give a larger and more reliable improvement than micro-optimizing the checksum loop.

## 6. What is already done well

- **Clear project boundaries.** `Protocol`, `Core`, `Midi`, `Storage`, and `App` are separate projects with sensible dependency direction. The protocol has no dependency on WPF or Windows MIDI.
- **Testable seams exist.** `IMidiTransport` and the injected `Gt001Protocol` make `Gt001MidiService` feasible to test with a fake transport.
- **Protocol tests assert observed bytes.** Checksums, request/response framing, duplicate terminators, identity reply, bank addresses, and FX-chain requests have focused regression examples. The duplicate-terminator test is especially valuable hardware knowledge.
- **Thread handoff is deliberate.** WinMM callbacks do not directly touch WPF controls; handlers use `InvokeOnUi` with `Dispatcher.CheckAccess`/`InvokeAsync`, which avoids most cross-thread exceptions. The remaining problem is buffer ownership in the callback, not UI-thread affinity.
- **Input is defensive in places.** SysEx payload bytes are constrained to seven bits for Data Set messages, parameter values are range checked, patch write is restricted to User slots, and input callbacks catch exceptions and report diagnostics.
- **Dependencies are simple.** The installed app has no third-party runtime MIDI dependency and uses framework-provided WPF/WinMM, which keeps deployment small.
- **Documentation covers user and release basics.** Safety notes, build commands, installer steps, and release checklist are present; they mainly need to be brought back in sync with the code.

## 7. Recommended enhancement roadmap

### Phase 1 — before the next hardware WRITE (small, high value)

1. Replace the broken WRITE chooser with a real destination/name dialog; cancel cleanly and test 16-character/name normalization.
2. Replace the special FX addresses and field sets using the MIDI Implementation's PATCH map (pp. 32–33), removing the ASSIGN TARGET values (`05 04`–`05 29`) from the parameter table. Add a manual-derived uniqueness test.
3. Extend the WRITE transfer to cover the complete documented patch footprint (at least `10 3A` / 2,107 bytes), updating the request, destination buffer, chunking, and name handling together. Keep the WRITE chooser's name at offset zero; read back the full written region.
4. Rebuild the affected enum tables from the MIDI Implementation: separate SUB OD/DS types, add the documented CUSTOM values, and resolve the EXP `0x06` range discrepancy against hardware.
5. Fix WinMM completion/disposal rules and connection rollback. Make `Close` idempotent and safe from callbacks.
6. Switch CI to .NET 10 and align [CONTRIBUTING.md](CONTRIBUTING.md); add `global.json`.

### Phase 2 — reliability and responsiveness (one focused refactor)

1. Introduce one background MIDI worker with an outbound queue and cancellable request/response correlation.
2. Put each sync in its own run context, remove shared TCS/flag cleanup races, and make timeout/retry policy progress-aware.
3. Fix the control output: choose the real port name, keep it open across the three messages, or document why one-shot ports are required by the driver.
4. Make `FxChain` application return success/failure and only complete sync after an accepted chain.
5. Add read-back verification and a clear result for WRITE.

### Phase 3 — performance and architecture

1. Replace immutable whole-list copies with an indexed mutable state store and batch updates.
2. Coalesce incoming chunks and update only visible controls; move to data binding or a virtualized list if the panel grows.
3. Replace synchronous file logging with a bounded async logger (rolling files, optional raw-midi tracing).
4. Extract the sync state machine and parameter catalog from `MainWindow`; add fake-transport, state, storage, and WPF smoke tests.
5. Add periodic port discovery/reconnect, a manual Retry action, and a user-visible connection/monitor status.

### Phase 4 — useful product enhancements

- A real pair of MIDI port selectors with automatic GT-001 defaults and a reconnect button.
- Pre-write backup of the target slot (read it first and save an editable snapshot) and a diff/preview before overwriting.
- Undo/redo and A/B comparison for edited parameters, built on the same indexed state store.
- Import/export using the existing `PatchFileService` once it has schema-version validation, atomic saves, duplicate-ID handling, and tests.
- An optional "follow hardware edits" mode with an explicit policy for dirty local edits, instead of implicit sticky acceptance.
- A diagnostics panel showing port choice, round-trip latency, dropped/timeout counts, last request, and a "save captured MIDI trace" action.

## 8. Suggested regression tests to add first

1. Every modeled parameter matches the vendor PATCH table for its offset, size, and effect group; IDs and addresses are unique (the current manual-verified data has no legitimate FX address aliases).
2. For every `ParameterDefinition`, every option value encodes and decodes; expected vendor values are covered, explicit reserved gaps are documented, and malformed payloads are rejected consistently.
3. For each FX type, decode a representative full temporary-patch payload (covering at least through offset `10 3A`) and verify only parameters for the active types and slot are accepted.
4. Sync generation test: start A, cancel A, start B; assert B's completion sources, chunk set, and UI status are never cleared by A.
5. Timeout test: A request times out, then a late response arrives; it must not complete a newer request or alter a newer patch selection.
6. Write-flow test with a fake transport: nine-chunk coverage through quick-setting names and offset `10 3A`, name encoding at offset zero, read-back comparison, and partial-send failure handling.
7. `Gt001MidiService` tests with a fake transport for request labels, duplicate labels, malformed SysEx, identity replies, and parameter/decode events.
8. `WinMmMidiTransport` lifecycle tests around open failure, close during send, and send timeout using an injectable WinMM wrapper; these are hard to test directly while P/Invokes are embedded in the transport.
9. `PatchState`/state-store benchmarks or allocation guards for a 594-parameter batch; enforce no full-list copy per parameter.
10. Storage round-trip, missing/invalid fields, unsupported version, duplicate parameter IDs, and atomic overwrite tests before enabling import/export.

## 9. Suggested code-level shapes for the highest-leverage fixes

These are illustrative, not changes made in the repository:

```csharp
// One active run owns its own state; cleanup can never clear a newer run.
private PatchSyncRun? _activeSync;

private PatchSyncRun BeginPatchSync(PatchSlot slot)
{
    var previous = _activeSync;
    var run = new PatchSyncRun(slot, new CancellationTokenSource());
    _activeSync = run;
    previous?.Cancel();
    return run;
}

private void CompleteSync(PatchSyncRun run)
{
    if (!ReferenceEquals(_activeSync, run)) return;
    // update UI/state here
    _activeSync = null;
    run.Dispose();
}
```

```text
WinMM output ownership rule
---------------------------
prepare header
queue header
wait for completion callback OR timeout
if completion:
    unprepare (must succeed) -> free header/data
if timeout:
    reset output, wait for drain/callback
    only unprepare+free after driver signals done
    otherwise keep buffers alive and report a fatal port error
```

For the UI hot path, the key change is to stop representing an edit as "copy the entire patch list and rebuild every control". A normal received chunk should mutate indexed state, collect changed IDs, and schedule one refresh. A normal ring movement should update one row and one status summary; it should not open a log file or scan the catalog.

## 10. Review limitations

- I did not connect to a GT-001 or issue any WRITE; hardware storage behavior, actual driver port names, and timing under USB load still need verification.
- The special-FX offset errors are confirmed against the vendor MIDI Implementation: its PATCH map assigns the real parameters to `00 00 10 10`–`00 00 10 3A`, while the app used identifiers from the separate ASSIGN TARGET table. Hardware confirmation is still needed for exact padding/transfer length beyond the documented last field and for the manual's own EXP `0x06` range inconsistency.
- The allocation figures are single-thread Release probe measurements, not long-running benchmark statistics. They are intended to show growth behavior and relative cost.
- The recommended-analyzer run is stricter than the repository's default build. Not every diagnostic is worth turning into an error immediately, but unchecked WinMM calls and lifecycle warnings are worth prioritizing.

## 11. References

- [MainWindow.xaml.cs](src/GT001.Editor.App/MainWindow.xaml.cs) — UI, connection/sync orchestration, WRITE flow, logging.
- [MainWindow.xaml](src/GT001.Editor.App/MainWindow.xaml) — window layout and collapsed status element.
- [TemporaryPatchParameters.cs](src/GT001.Editor.Protocol/TemporaryPatchParameters.cs) — 594-entry parameter catalog and decoder.
- [Gt001MidiService.cs](src/GT001.Editor.Midi/Gt001MidiService.cs) — MIDI request/send orchestration.
- [WinMmMidiTransport.cs](src/GT001.Editor.Midi/WinMmMidiTransport.cs) — WinMM P/Invoke, callbacks, and buffer lifetime.
- [PatchModels.cs](src/GT001.Editor.Core/PatchModels.cs) — immutable `PatchState` update behavior.
- [GT001.Editor.App.csproj](src/GT001.Editor.App/GT001.Editor.App.csproj), [.github/workflows/build.yml](.github/workflows/build.yml), [CONTRIBUTING.md](CONTRIBUTING.md), and [README.md](README.md) — target-framework and documentation drift.
- [Gt001ProtocolTests.cs](tests/GT001.Editor.Protocol.Tests/Gt001ProtocolTests.cs) — the 19 existing protocol regression tests.
- `reference/GT-001 MIDI Implementation.pdf` (local vendor reference, not redistributed) — PATCH map (pp. 17–39), PS/SUB type tables (pp. 40–41), ASSIGN TARGET table (p. 47); used as the metadata source of truth.
- `reference/GT-001 User Manual.pdf` (local vendor reference, not redistributed) — device-selection modes and DAW CTRL note (p. 71).
- `reference/GT-001 Parameter Guide.json` (local reference, not redistributed) — parameter descriptions, including the FX2-only A-DIST note.
- Microsoft Learn: [midiOutUnprepareHeader](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/nf-mmeapi-midioutunprepareheader), [midiOutReset](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/nf-mmeapi-midioutreset), and [midiOutShortMsg](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/nf-mmeapi-midioutshortmsg).
