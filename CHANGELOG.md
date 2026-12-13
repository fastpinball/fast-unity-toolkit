# Changelog
All notable changes to this package will be documented in this file. The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)


## [0.7.3] - 2026-12-13

### Changed

-  `StandardPixelPalette` is John's 2026-09-18 design again (16 rows x 14 columns, 224 entries). Row 0: true black,
   8 greys 16-216, then white 224. Rows 1-15 (the same 15 hues): 8 shades 16-216, the full 255 colour, then 5
   desaturation levels at full brightness (saturation 0.86 down to 0.30, never white). Before, every row was one
   brightness ramp (floor -> 224) with no pale colours, so a pale colour showed as its full-saturation hue.
   `GetIndex` still finds the row in O(1) from the hue, then picks the column nearest the colour's brightness and
   saturation (14 compares). Entries are uploaded as (n + 0.5) / 255 so the colour-table send's truncation gives the
   exact design byte. (F42)


## [0.7.2] - 2026-12-07

### Changed

-  `ConfigureFlipper_Dual` with no EOS switch (-1): the hard winding now uses driver mode `18` (Pulse + Hold, hold power 0)
   instead of `10` (Pulse). Releasing the flipper button now cuts the power pulse short, so a quick tap gives a short,
   weak flip (a tap pass) instead of always the full pulse. A held button still gets the whole pulse. (F41)


## [0.7.1] - 2026-12-01

### Fixed

-  `ConfigureFlipper_Dual` with no EOS switch (-1, the default) no longer fires the hard winding when it is configured.
   The hard winding's trigger was `89` (one shot: fire on receipt); it is now `81`, so it fires only from the flipper switch. (F40)


## [0.7.0] - 2026-11-17

Everything since 0.6.7, in one release (replaces the 0.6.8 - 0.6.23 test builds).

### Added

-  **FP-EXP-1313 shaker board.** New `eExpansionBoards.FP_EXP1313` (= 5; appended, so existing values don't change).
   Up to 4 boards at EXP addresses 30-33, checked at startup like the other expansion boards. `ShakerIndex` counts the
   1313 boards in `ExpansionOrder` order, starting at 0.
   -  `FAST.Shaker_Pulse(ShakerIndex, PowerPercent, OnTimeSeconds)`: one power (0.0-1.0) for a time; the board stops it.
   -  `FAST.Shaker_PlayCurve(ShakerIndex, PowerCurve, DurationSeconds)`: the power follows a curve (`AnimationCurve` /
      Godot `Curve`, X 0-1 across the duration), played in software, then stops.
   -  `FAST.Shaker_Stop(ShakerIndex)`. Any new pulse or curve replaces what's running.
   -  `FAST.Shaker_IsActive(ShakerIndex)`: true while a pulse's time or a curve hasn't run out (worked out from the
      requested times; the board doesn't report it).
   -  Commands are sent at once, each in its own write; if several are queued for one board in a frame, only the newest
      goes out (a quick start + stop sends just the stop).
   -  GDScript: `GdShakerPulse` / `GdShakerPlayCurve` / `GdShakerStop` / `GdShakerIsActive`.
   -  Requires 1313 firmware 0.67 or later when pixels use palette mode (0.48's motor stops under `RC@` traffic).
-  **Cabinet I/O board drivers by name.** `FAST.CabIoControlToDriver(eCabinetIoControlLines)` converts one of the
   FP-I/O-0024's labeled outputs (`L0`-`L5` low-current, `D1` the 48V driver) into the global driver index the driver
   calls take, based on the cabinet board's place in `NodeOrder` (-1, which every driver call ignores, if there is none).
   GDScript: `GdCabIoControlToDriver(int)`.
-  **Board versions and firmware updates, run while FAST is closed.** Each refuses to run once `FAST.Startup` has been
   called; they open and close the serial ports themselves and run off the main thread.
   -  `Task<List<KeyValuePair<string, System.Version>>> FAST.GetHardwareVersions(List<eExpansionBoards> ExpansionOrder = null)`:
      (product, version) for the NET, each I/O node and each EXP board. Empty if no FAST hardware; null if refused.
   -  `bool FAST.CompareHardwareVersions(Found, Required, out Missing, out TooOld)`: a required name matches products that
      start with it; every required board must be present; unlisted boards are ignored.
   -  `bool FAST.HasFirmwareFile(Folder, Product, AtLeast)`.
   -  `Task<bool> FAST.UpdateHardwareFirmware(Folder, Required, ExpansionOrder = null, LineDelayMs = 200, List<string> ReinstallProducts = null)`:
      brings every too-old board up to the newest file for it (EXP boards one at a time; the NET, Neuron only, then the
      I/O boards via `BN:AA55`), then resets the EXP boards and closes the ports. Never downgrades and never sends a file
      for another product. A plan that can't be completed sends nothing; the first board that fails its check (no
      bootloader, or the wrong version read back after its restart) stops the run, and the results end with
      `STOPPED: ...`. `ReinstallProducts` re-installs the current version on matching boards.
   -  Progress: `GetFirmwareUpdateProgress()`, `GetFirmwareUpdateBoardProgress()`, `GetFirmwareUpdateStatus()`,
      `GetFirmwareUpdateResults()`, `IsFirmwareUpdating()`. `DEFAULT_FIRMWARE_SUBFOLDER` = "FastFirmware" (StreamingAssets).
   -  File names: the product comes from the file header, the version from its name (`firmware-0.67.42565`, `_v_0_48`,
      `_1_05_firmware`).
-  **EXP pixel byte budget.** `FAST.SetExpansionPixelByteBudget(int BytesPerSecond)` / `GetExpansionPixelByteBudget()`
   cap pixel data on the EXP bus (0 = no cap, the default). A frame over budget is held; each pixel keeps only its latest
   colour. A once-a-second log line reports `EXP <n> B/s, pixel frames sent <a> skipped <b>, budget <c>`.
-  **`FAST.Shutdown()` works.** It was an empty stub. It now stops every core's reader thread, stops the port writer
   threads, closes the serial ports and destroys the FAST object; with the NET watchdog no longer fed, every driver turns
   off. Call it before quitting. A later `Startup()` starts FAST fresh (full startup, board resets included).
   Note: a game that called `Shutdown()` on every scene switch (harmless while it did nothing) now restarts FAST each time.
-  Low-level `FastSerialCommunicator` helpers: `_ReadExisting(int)`, `_GetBytesQueued(int)`, `_IsPortWriteIdle(int)`.

### Changed

-  **Serial ports no longer use `System.IO.Ports.SerialPort`.** The new `FastNativeSerialPort` talks to the OS directly
   (libc on Linux, kernel32 with overlapped I/O on Windows, libSystem on macOS), in C# with no native plugin, under Mono,
   IL2CPP and the editor alike. It behaves like `SerialPort` for everything FAST uses (921600 8N1, DTR/RTS on, 250 ms
   timeouts, `ReadTo` keeps a timed-out partial line).
-  **Startup identifies each EXP board individually and resets it.** Every declared board is asked with `EA:<addr>` +
   `ID:` and keeps its own reply, then gets `BR@<addr>:` (LEDs off, servos home), so a boot starts from the same state
   with or without a power cycle. Log: `EXP boards at startup (EA: + ID:, then a BR@ reset): <replies>`.
-  Each core's serial reader thread is a background thread.
-  `FastSerialCommunicator._Shutdown()` leaves an empty port list (was null), so ports can be opened again.

### Fixed

-  **IL2CPP builds found no FAST hardware.** Under IL2CPP, `SerialPort.Open()` is a stub that throws
   `NotSupportedException`, so every port failed to open. Fixed by the native serial port above.
-  **Quitting could stall for many seconds or hang.** The reader threads were foreground threads that nothing stopped,
   and closing a port with unsent output waited for it to drain (up to 30 s on Linux). Fixed by `Shutdown()`, background
   reader threads, and dropping unsent output on close.
-  **Pixel boards could take another board's firmware version and go dark.** A bare `ID:` only reaches every board while
   no `EA:` has been sent since power-on; with one left over, a single board answered and the others took its version
   (wrong colour-table command, dark strips). It also made the startup board check report working FP-EXP-0081s as
   missing. Fixed by the per-board `EA:` + `ID:`.
-  **The Neuron and the FP-EXP-1313 shared a product ID**, so the Neuron could take the 1313's firmware version. The
   Neuron is now `FP-EXP-2000`.
-  **`SetPixelColours` could throw `IndexOutOfRangeException`** when a pixel changed several times before the next send.
   A pixel that changes again is now updated in place, so a module's change list never exceeds 128 entries.
-  **A quick shake-and-stop could leave the shaker running**: the start and the stop went out together. Only the newest
   command per board is sent.


## [0.6.7] - 2026-10-23

### Added

-  **The watchdog timeout can be set.** `FAST.SetWatchdogTimeout(int Milliseconds)` sets the
   timeout sent with every frame's `WD:` feed; `FAST.GetWatchdogTimeout()` reads it back, and
   `FAST.DEFAULT_WATCHDOG_TIMEOUT_MS` (255, `WD:FF`) is the default. Any value of 1 ms or more
   is accepted and used from the next frame. 0 or less is rejected with a warning (the current
   value is kept), because `WD:0` turns the watchdog off. It can be set before or after
   `Startup`, and goes back to the default when the runtime shuts down.
-  Why: the feed is sent once per frame, so one frame longer than 255 ms (a scene load, a GC
   pause) let the watchdog expire and drop every driver until the next frame. A game can now
   raise the timeout around known long frames, such as its boot, and lower it again after.
   Games that never call it behave exactly as before.


## [0.6.6] - 2026-10-21

### Fixed

-  **`FailureOnBadHardware` works again.** A leftover 0.6.2 hotfix in `StartupProcess` forced
   it to false, so a mismatch was logged but never failed startup, whatever the game passed.
   It is now honoured as documented under 0.6.3: `true` fails startup on any mismatch (ports
   closed, stub mode, callback gets the first mismatch's code); `false` (the default) logs the
   mismatches and carries on with `SUCCESS`. Games that don't pass the argument, or pass
   `false`, behave exactly as before.

### Changed

-  **The cabinet I/O board is now `FP_IO0024`.** FP-CAB-0001 was the prototype name of the
   board; production boards are FP-I/O-0024 and report that name in the NET's `CN:` node
   report. New node class `FP_IO_0024`; `FP_CAB_0001` is now an empty subclass of it.
-  The startup hardware check treats the two names as the same board: declaring `FP_IO0024`
   or `FP_CAB0001` in `NodeOrder` matches a board that reports either FP-I/O-0024 or
   FP-CAB-0001. Before this, a production cabinet board declared as `FP_CAB0001` was reported
   as `NODE_BOARD_MISMATCH`.
-  The Neuron sample, examples and docs now declare `FP_IO0024`.

### Deprecated

-  `eNodeBoards.FP_CAB0001` (and the internal `FP_CAB_0001` class) are marked `[Obsolete]`
   (warning only). Use `eNodeBoards.FP_IO0024`. Its value (0) is unchanged, so existing code
   and saved values keep working.


## [0.6.5] - 2026-10-20

### Changed

-  Release build. No code changes since 0.6.4. This is the first package to include the
   0.6.4 fixes; the 0.6.3 test package predates both of them.


## [0.6.4] - 2026-10-17

### Fixed

-  **`SetPixelColours` no longer throws when the colours run out partway through a board.**
   On a board with two 128-pixel ports (FP-EXP-0081), an array that ended inside the first
   port made the second port read past the end of the array (`IndexOutOfRangeException`).
   Nothing caught it, so the rest of the caller's frame was skipped: any lighting call made
   after it never ran, and the exception repeated every frame. The per-port walk now maps
   each pixel to its colour directly (`StartIndex` stays the pixel that `NewColours[0]` lands
   on) and stops at the end of the port or of the array, whichever comes first.
-  **`SetPixelColours` with a non-zero `StartIndex` now writes every colour.** It used to lose
   colours: on the Neuron, `StartIndex=10` with 20 colours wrote only 10 of them, and across
   ports or boards everything after the first port was dropped (e.g. `StartIndex=10` with 256
   colours on two 0081s wrote 118 pixels instead of 256). A negative `StartIndex` or a null
   array is ignored, as before.
-  Output for arrays that start at 0 and cover whole boards is unchanged, and the call is the
   same speed or slightly faster. The `FAST.SetPixelColours` signature is unchanged.

-  **Dropped pixel updates are now resent.** `BreakoutModule_128_Pixel` sends are delta-only:
   a pixel is recorded as sent the moment its `RC:`/`RD:` payload is queued. But the pixel write
   queue evicts the oldest payload when it is full (`PIXEL_WRITE_QUEUE_CAPACITY`, 16), on the
   assumption that pixel sends are full state. So under a busy light show an evicted payload's
   pixels were lost for good, and those LEDs stayed on their old colour until they next changed.
   It showed as some LEDs of a chase/spin never lighting, and blank steps in fast sequences.
   `PendingWrite` now carries an optional `OnEvicted` callback (`_FastHardwareSend(...,
   OnEvicted)`), invoked on the main thread before the buffer is recycled. The breakout module
   uses it to forget the recorded value of every pixel in the evicted payload (palette index
   -1 / RGB `-1`), so the next `SetPixelColour(s)` resends their **current** colour. There is no
   extra traffic unless something was actually dropped. Other `_FastHardwareSend` callers are
   unchanged (the parameter defaults to null).


## [0.6.3] - 2026-10-12

### Added

-  Startup now checks the attached hardware against the declared board lists. NodeOrder is
   compared position by position with the NET's own node report (`CN:`, Modern/Neuron
   platform only -- Retro controllers have no I/O chain), and every board in ExpansionOrder
   is asked to identify itself at its own EXP address (`ID@<addr>:`). Differences are always
   logged (player builds too, via `LogInfo`) and returned by the new
   `FAST.GetHardwareMismatches()` as `HardwareMismatch` entries (code, position in the
   declared list, description). Expansion boards attached but not declared are not
   detected. The NEURON entry only checks that something answers at address 48, which
   only the Neuron has. Its product ID isn't checked.
-  `FAST.Startup(..., bool FailureOnBadHardware = false)`. When true, any mismatch fails
   startup: all FAST ports are closed (the NET watchdog then turns every driver off), the
   runtime runs in stub mode, and the callback gets the first mismatch's code. When false
   (the default), startup carries on as before and the callback gets `SUCCESS`. Godot's
   `GdStartup` takes the same optional argument.
-  New `eResult` configuration-error codes, all carrying the `FAST_CONFIG_ERROR` bit
   (0x1000) so `(Result & eResult.FAST_CONFIG_ERROR) != 0` tests the whole group:
   `NODE_REPORT_MISSING`, `NODE_BOARD_MISSING`, `NODE_BOARD_UNEXPECTED`,
   `NODE_BOARD_MISMATCH`, `EXPANSION_BUS_MISSING`, `EXPANSION_BOARD_MISSING`,
   `EXPANSION_BOARD_MISMATCH`, `EXPANSION_BOARD_LIMIT` (0x1001-0x1008). Existing codes keep
   their values.
-  Every `eResult` code and `HardwareMismatch` now has an XML doc comment, so they show up
   in IntelliSense and the exported XML. Codes nothing returns any more are marked "Not
   currently returned".


## [0.6.2] - 2026-9-19

### Added

-  `FAST.ConfigurePixelPortLength(bankIndex, port, startIndex, count, type, dest)` sends
   the EXP bus's `ER:` command, reassigning how many of a 128-pixel bank's LED indices are
   routed to one physical LED output port (and where in the bank that run starts) --
   overriding a board's default fixed split (e.g. 4 ports of 32). `bankIndex` is 0-based
   across every 128-pixel bank registered for `dest`, in the same order boards were listed
   in `ExpansionOrder` at startup (a two-bank board, e.g. FP-EXP-0081, counts as two
   consecutive indices, each with its own EXP address and its own local 0-F port
   numbering). Needed to turn e.g. a two-bank board's two halves into two full 128-LED
   runs (port 0 on each bank) instead of the default four 32-LED ports per bank.


## [0.6.1] - 2026-9-19

### Added

-  Colour-table programming is now firmware-version aware. Boards on EXP firmware 0.48 or
   earlier keep using the single-entry binary `RT:` command; boards on firmware newer than
   0.48 use the new count-prefixed `RU:` command instead, which is what that firmware
   replaces `RT:` with.
-  Each board's OWN firmware version is now used for that gate, not one shared bus-level
   guess. The EXP bus's "ID:" handshake is a broadcast -- every attached board (and the
   Neuron itself) replies with its own "ID:EXP <ProductID> <Firmware>" line, so boards can
   genuinely run different firmware from each other. `FAST.StartupProcess` now drains all
   of those replies instead of just the first, and matches each one to the board being
   constructed by its ProductID (`FP-EXP-0061/0071/0081/0091`, `FP-EXP-1313` for the
   Neuron) in reply order.
-  `FAST.SetPaletteEntries(indices, colours, dest)` programs several palette entries in
   one call. On firmware newer than 0.48 this batches them into as few `RU:` messages as
   possible (chunked to the protocol's 127-entry count-byte limit, same as `RD:`/`RC:`);
   on 0.48 and earlier -- where batching does not work in firmware -- it falls back
   automatically to one `RT:` message per entry, same as calling `SetPaletteEntry` in a
   loop.


## [0.6.0] - 2026-9-22

### Added

-  Optional pixel **palette mode**, off by default. `FAST.SetPixelPaletteMode(true)`
   switches `SetPixelColour`/`SetPixelColours` over to the binary `RC:` wire command
   (index + 1-byte palette entry, 2 bytes/pixel) instead of `RD:` (index + R,G,B, 4
   bytes/pixel). `FAST.SetPaletteEntry(index, colour, dest)` programs one of 256 shared
   table entries via the binary `RT:` command and registers it for colour-to-index
   matching. Matching is always nearest-match, not exact -- incoming colours are
   continuous (fades, blends) and will essentially never hit a table entry exactly.
-  `FAST.StandardPixelPalette` -- a built-in default 224-entry palette (Grey + 15 hues
   around the HSV wheel, each a linear brightness ramp, floor -> 224). 14 of the hues are
   evenly spaced every 360/14 degrees; the 15th is an extra "amber" anchor at the midpoint
   between orange and yellow, where the even spacing otherwise left a noticeably more
   abrupt step than the rest of the wheel -- hue matching doesn't require even spacing.
   `StandardPixelPalette.Setup(dest)` programs it and switches palette mode on in one
   call, installing an O(1) analytical hue-row/shade search as the default converter --
   the hue row is computed directly from a closed-form HSV hue angle (`GetHueAngle`) and
   mapped to a row with pure arithmetic (`GetHueRow`, a round + one small special-cased
   branch for the amber anchor), no table scan of any kind. `PixelPalette.GetNearestIndex`
   (a generic O(256) linear scan) remains available as a fallback for a genuinely custom,
   non-standard palette. `Setup` takes a `UseFastMath` parameter (default true) to select
   between the two.
-  `PendingWrite.Critical` (`FastHardwareSerialPort.cs`): discrete must-deliver commands
   (`RT:`, `RA@`, `RF@`, and switch/solenoid/servo/stepper commands via `SendString`)
   are exempt from the write queue's evict-oldest policy, so they can never be silently
   dropped under pixel-traffic queue pressure.
-  Per-port write-queue capacity is now set per device type once `FAST.StartupProcess`'s
   "ID:" handshake classifies the port: `PIXEL_WRITE_QUEUE_CAPACITY` (16) for the pixel/
   lighting Expansion bus, where staleness is safe to discard, and
   `COMMAND_WRITE_QUEUE_CAPACITY` (512) for switches/solenoids/servos/steppers/displays,
   where every message must be delivered. `FastSerialCommunicator.SetPortWriteCapacity
   (FastDevIndex, Capacity)` is the entry point that applies this.

### Fixed

-  `RT:` is a binary command (one raw index byte followed by raw R,G,B bytes), not ASCII
   text -- `QueueColorTableEntry` builds the correct binary payload and queues it
   (`PendingColorTableEntries`) for `SendSerialCommand` to send once a port index is
   available. Sent one entry per command; multi-entry batching does not currently work
   in firmware.
-  `ExpansionBase.QueueColorTableEntry` now programs every attached pixel breakout board
   -- each board has its own onboard colour-table memory, so the table has to be written
   to each one individually, not just the first.
-  `RC:`/`RD:` sends are chunked to <=127 LEDs per message, matching the protocol's
   count-byte limit (`0x00`-`0x7F`) -- a full 128-pixel update could otherwise produce an
   out-of-spec count byte.
-  `StandardPixelPalette.GetIndex`'s hue-row match now uses cosine similarity
   (`dot(C, RowHue)/|RowHue|`) instead of a direction normalised by `1/(maxC-minC)`,
   which was numerically unstable for dim, pastel, or fading-toward-black colours.
-  `StandardPixelPalette.GetIndex`'s shade/column stage is now derived directly from a
   colour's brightness (`maxC`) instead of a 3D distance search against the matched
   row's entries, which was contaminated by hue mismatch between the incoming colour and
   the row's anchor.
-  The Grey-or-colour classification now uses relative saturation (`(max-min)/max`)
   instead of an absolute channel spread, so a dim but fully-saturated colour no longer
   misclassifies as Grey.
-  The default palette's 14 hues are generated from the HSV hue-wheel formula (one hue
   every 360/14 degrees at S=1,V=1) instead of hand-picked approximations, giving true
   blue/magenta and even spacing.
-  `BreakoutModule_128_Pixel.SendSerialCommand` caps how much of `SpecialSerialMessages`
   it flushes per call (`MAX_SPECIAL_MESSAGE_FLUSH_BYTES`, 256), cutting only at a
   complete command boundary, so a large backlog (e.g. a full palette upload) drains
   over several frames instead of landing as one uninterrupted burst.
-  0.5.1's evict-oldest write queue used one capacity (16) for every port, including the
   I/O Loop port carrying switch/solenoid traffic, which needs a much larger burst
   allowance since every command there must eventually be delivered (see the per-device
   capacities and `Critical` flag above).


## [0.5.1] - 2026-9-21

### Fixed

-  The per-port write queue introduced in 0.5.0 rejected new sends once full (dropping the
   NEWEST payload) and only evicted a `WRITE_QUEUE_CAPACITY` of 128 stale entries slowly,
   so a burst of full-state updates (e.g. a lightshow driving many pixels every frame)
   could starve out the most recent state for a noticeable number of frames, and its
   backlog of already-superseded frames could delay -- or under sustained load, cause a
   dropped -- final "reset to default" update after the burst ended, leaving some lamps
   visibly stuck mid-show.
-  `_FastHardwareSend` now evicts the OLDEST queued payload to make room for a new one
   instead of rejecting the new one, via `EnqueueWithEviction`. Since sends represent the
   current full state of a target (not independent one-off events), the newest payload
   should always win under backpressure rather than being starved behind stale history.
-  `WRITE_QUEUE_CAPACITY` reduced from 128 to 16 per port, tightening the worst-case
   display lag bound under sustained bandwidth overload from ~2.3s to a small fraction of
   a second.


## [0.5.0] - 2026-9-18

### Changed

-  All outgoing serial writes (pixels, solenoids, switches, servos, steppers -- everything
   that funnels through `FastSerialCommunicator._FastHardwareSend`) are now handed off to a
   dedicated background writer thread per physical port instead of blocking the calling
   thread with a direct `SerialPort.Write(...)`. Previously, sending a large burst of
   changes in one frame (e.g. many pixels changing at once) could stall the main/game
   thread for several milliseconds while the OS serial buffer drained.
-  Outgoing write buffers are now pooled per-port instead of allocated fresh on every send,
   removing steady-state per-frame GC allocation on the write path. Pools are strictly
   per-port (never shared across devices/cores), and every queued payload carries its own
   explicit length alongside its buffer so a pooled buffer's stale trailing bytes from a
   previous, larger send can never be read or transmitted.

### Added

-  `SerialPort.WriteTimeout` (250ms) is now set when a port is opened, bounding how long
   the background writer thread's `Write()` can block if a port stalls or is unplugged,
   so a dead port can no longer hang that thread indefinitely.


## [0.4.9] - 2026-7-17

### Added

-  void PulseDriver(..) overload with shaped two-stage output (pwm1 time/power, pwm2 time/power, rest time) for fine sub-millisecond effective flip power

### Fixed

-  PulseDriver(..) now rejects out-of-range pulse times (> 255ms) instead of emitting a malformed DL: command


## [0.4.8] - 2025-8-20

### Adjusted

-  void ConfigureFlipper_DualEx now has a hold PWM (or defaults to 100%)


## [0.4.7] - 2024-9-23

### Added

-  void ConfigureFlipper_SingleEx for more finite control of single-driver flippers


## [0.4.6] - 2024-9-23

### Added

- Neuron now supports 120 switches

### FIXED

- Neuron Switch out of range exceptions


## [0.4.5] - 2024-2-25

### Added

- Servo callbacks
- Servo_SetEstimatedTravelTime(..) for approximate position querying and callback responses
- STUB loop/net core for proper spoof switch & solenoid timings

### Fixed

- Stepper_Initialize(..) no longer incorrectly returns false on success
- Spoof switches when no hardware is detected
- Cleaner serial thread disposing


## [0.4.4] - 2024-2-16

### Fixed
- Stepper_Initialize(..) expansion index calculation
- Stepper_RunMs(..) millisecond time queue while motor is running

### Adjusted
- Expansion module core refactor


## [0.4.3] - 2024-2-15

### Added

- Intellisense documentation for functions


## [0.4.2] - 2024-2-14

### Added Stepper Functions
- Stepper_Initialize
- Stepper_SetStepsPerSecond
- Stepper_SetSpeedPercent
- Stepper_EnableMotorRamping
- Stepper_RunMs
- Stepper_Stop

*NOTE* Run-timing callbacks are not used fully

### Fixed
- ConfigureAutoFireDriver(..) PulesMS is now used properly

### Adjusted
- Expansion module core refactor


## [0.3.7] - 2023-12-18

### Adjusted
- ConfigureFlipper_Dual(..) now allows you to specify the strong coil pulse MS


## [0.3.6] - 2023-10-26

### Added Servo Functions
- Servo_SetConfig
- Servo_SetHomeRotation
- Servo_SendHome
- Servo_RotateTo
- Servo_GetRotation


## [0.3.5] - 2023-10-25

### Adjusted
- ConfigureFlipper_Dual(..) now allows you to specify a normally open or normally closed EOS switch

### Fixed
- ConfigureFlipper_Dual(..) config and EOS now works as expected

## [0.3.3] - 2023-10-14

### Added
- Switch config commands

### Adjusted
- ConfigureFlipper_Dual(..) configs

## [0.3.2] - 2023-10-5

### Fixed
- Assembly naming issues with DLLs

## [0.3.1] - 2023-10-4

### Changed
- A prefab is no longer needed. The call to FAST_Pinball.FAST.Startup(...) will automatically create a game object and initialize it
- The example scene has been updated to reflect the prefab requirement change

### Fixed
- Multi platform exporting

### Added
- GI commands

## [0.3.0] - 2023-09-26
*First real release*

### Fixed
- Package manager layouts

### Changed
- Git repository format so it works with package manager and the UPM Git Extention

### Added
- More Documentation
- Example scene and code
