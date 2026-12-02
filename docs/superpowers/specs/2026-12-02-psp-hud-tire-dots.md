PSP Native HUD: Four Tire-Temperature Dots

1. Goal

Add four small, live tire-temperature indicators to the original Gran Turismo PSP in-race HUD.

The four dots must be drawn immediately to the left of the existing "PRIZE" HUD element, using the game's native PSP HUD/GE rendering path.

This is a native game HUD modification — not a desktop overlay, PPSSPP plugin, CWCheat overlay, or host-side "gt_play" renderer.

2. Target

- Game: Gran Turismo PSP Europe v2.00
- Disc ID: "UCES01245"
- Emulator target: PPSSPP Android
- Runtime base: "0x08804000"
- Module: "PDIAPP"

3. Confirmed Research

Tire-temperature data has already been located.

Expected temperature offsets:

Tire| Offset
Front Left (FL)| "+0x98"
Front Right (FR)| "+0x9C"
Rear Left (RL)| "+0xA0"
Rear Right (RR)| "+0xA4"

Related functions:

- "0x08954FF8" — temperature update/change
- "0x089567C0" — data copy
- "0x08955140" — read/interpolation

Candidate native sprite functions:

- "0x08A50CF4"
- "0x08A50EA8" — possible wrapper

Their exact ABI, arguments, and relationship to the HUD caller still need verification.

4. Implementation Plan

1. Trace the existing "PRIZE" HUD draw call.
2. Verify the sprite function's calling convention, arguments, coordinate system, alpha behavior, and draw order.
3. Trace the live tire-state pointer and confirm the four temperature values at the expected offsets.
4. Measure actual temperature ranges before choosing color thresholds.
5. Draw four compact native GE dots immediately left of "PRIZE".
6. Use the order FL, FR, RL, RR.
7. Reuse an existing native 2D primitive or sprite path. Avoid per-frame texture uploads.
8. Keep the patch minimal and reversible.
9. Establish a valid patched-EBOOT workflow for PPSSPP Android before claiming an installable build.
10. Test race entry/exit, HUD visibility, live temperature changes, multiple cars and tracks, and frame-time impact.

5. Technical Constraints

- Work only on branch "psp-hud-tire-dots".
- Do not modify "main".
- Do not guess function signatures, offsets, coordinates, units, or color thresholds.
- Do not commit copyrighted EBOOT, ISO, decrypted ELF, memory dumps, or game assets.
- Do not substitute a desktop overlay or host-side renderer for the native PSP HUD.
- Preserve the original HUD and avoid measurable performance regression.

6. Acceptance Criteria

- Four indicators appear in the original in-race HUD.
- Each indicator corresponds to the correct tire.
- Indicator colors respond to live tire-temperature values.
- Indicators appear only when the race HUD is active.
- The patch is minimal and reversible.
- The result is tested in PPSSPP Android.
- No copyrighted game binaries or assets are committed to the repository.

7. Current Status

Research and planning only. No EBOOT patch has been applied yet.

Tire-temperature data has already been found. The next implementation task is tracing the "PRIZE" HUD draw path and connecting the four live values to native HUD dots.

The decrypted ELF is for analysis only. "tools/pspdecrypt" can decrypt the EBOOT, but a verified encryption/repacking workflow has not yet been established.
