# Assassin's Creed Freedom Cry 240FPS Patcher

This script patches the selected Assassin's Creed Freedom Cry game executable (`ACFC.exe`) in order to bump the maximum frame rate from 60FPS to 240FPS.

The script creates a backup of the original .exe file in the same directory in which the user selected `ACFC.exe`, named `ACFC.exe.bak`.
Thus, you can revert the patch by deleting `ACFC.exe` and then renaming `ACFC.exe.bak` to `ACFC.exe`.

---

# **How and Why the Patcher Works**

This document explains the theory behind the executable patching (why overwriting those particular bytes raises the frame cap from 60 to 240 FPS without making the game run at super speed).

## 1. What the patcher is

A small Swift command-line executable that **directly rewrites bytes inside the `ACFC.exe` game binary on disk**. It does not attach to a running process, inject a DLL, or hook any API. It performs a static, surgical byte-patch at three fixed file offsets, then leaves.

It is a **port** of an existing patch: the [already-patched Assassin's Creed IV: Black Flag executable (NexusMods)](https://www.nexusmods.com/assassinscreedivblackflag/mods/453) was reverse-engineered by locating the equivalent timing code in the standalone *Freedom Cry* executable, and translating the same edits to Freedom Cry's own file offsets. That porting step is why the offsets and bytes are hard-coded constants rather than computed at runtime.

Two distinct edits are applied, and they are conceptually inseparable — one raises the frame rate, the other keeps the game speed correct:

| Patch function | What it edits | Net effect |
| :--- | :--- | :--- |
| `patchFrameTimer` | The frame limiter's tick-count logic | Frame cap 60 → 240 FPS |
| `patchDeltaTimeCalc` | The denominator of the delta-time calc | Game logic stays locked to real-world time |

---

## 2. Patch A — `patchFrameTimer` (raising the cap)

`addressOffset = 0x622A90` is a **raw offset in the on-disk executable file**, not a runtime virtual address. The patcher writes a **28-byte block that is exactly as long as the region it overwrites**, so no following instruction is shifted and no section header is disturbed. The whole block, verbatim:

```
0x622A90: 59 8B 46 78 2B 45 F4 8B 4E 7C 1B 4D F8 03 F8 B8 00 00 00 00 13 D9 B9 C4 09 00 00 90
```

Most of the block re-emits the original instruction bytes of the limiter loop (the head `59 8B 46 78 …` is the loop body: a `POP`, `MOV EAX,[ESI+0x78]`, `SUB EAX,[EBP-0xC]`, `MOV ECX,[ESI+0x7C]`, `SBB ECX,[EBP-8]` — together forming the 64-bit "elapsed = now − start" pair held in EAX/ECX). What actually raises the cap is the **tail**, which the code comment documents as three operations:

| Bytes | Disassembly | Role |
| :--- | :--- | :--- |
| `B8 00 00 00 00` | `MOV EAX, 0x00000000` | zero the **high 32 bits** of the 64-bit target; without this the signed 64-bit compare against `EBX:EDI` reads stale upper-half garbage and the loop mis-fires |
| `B9 C4 09 00 00` | `MOV ECX, 0x000009C4` | load the **low 32 bits** of the new target = 2,500 (little-endian `C4 09 00 00`) |
| `90` | `NOP` | fill the one slack byte so length/alignment is preserved |

So the patched limiter, each frame, does roughly: read elapsed ticks (`QueryPerformanceCounter` − start, 64-bit) → compare that elapsed value against the **now-constant** 2,500 → if it is smaller, spin/sleep and re-check until it reaches it → then present the frame. Before the patch, the 2,500 came from a **variable** the game set to match its FPS option (≈ 600000/60 = 10,000 ticks ≈ 16.67 ms); the patch replaces that variable read with an immediate 2,500.

**Where 2,500 comes from:** at the reference TSC rate of 600,000 ticks/second, a 1/240-second frame is `600,000 / 240 = 2,500` ticks (`0x9C4`). 60 FPS would have been `600,000 / 60 = 10,000`.

**It is a ceiling, not a fixed rate.** 2,500 is a *minimum*: the limiter guarantees a frame is never shown faster than every 1/240 s, but a frame that legitimately takes longer (5,000 ticks ≈ 120 FPS under heavy GPU load) passes the check late and simply renders. That is precisely what makes variable frame rates work — it never forces 240, it only allows up to 240.

---

## 3. Patch B — `patchDeltaTimeCalc` (keeping game speed correct)

Two edits, each 5–6 bytes:

| Offset | Bytes | Disassembly | Redirects |
| :--- | :--- | :--- | :--- |
| `0x622AEA` | `8B 15 F0 7E DF 04` | `MOV EDX, [0x04DF7EF0]` | low 32-bit pointer |
| `0x622B09` | `A1 F4 7E DF 04` | `MOV EAX, [0x04DF7EF4]` | high 32-bit pointer |

### What is being redirected

The game computes a per-frame **delta time** (`Δt`) and multiplies movement/physics/animation by it. That `Δt` is produced by an x87 FPU sequence in the timing routine (the log pins it to virtual `0x00A236FE`–`0x00A2374B`):

```
00a236fe  DF 6D F4           FILD  qword [EBP-0xC]      ; ElapsedTicks (64-bit, EBX:EDI) → ST(1)
00a2372d  DF 6D F4           FILD  qword [EBP-0xC]      ; Frequency          (64-bit)    → ST(0)
00a23743  DE F9              FDIVP                      ; ST(1)/ST(0) = Elapsed/Freq, pop
00a23745  D8 0D 58 00 E5 01  FMUL  float [0x01E50058]   ; × internal scale factor
00a2374b  D9 5D FC           FSTP  float [EBP-0x4]      ; store Δt, pop
```

Reading the x87 stack order: `FILD` pushes the 64-bit elapsed-tick integer first (becomes ST(1)), then the 64-bit frequency (becomes ST(0)); `FDIVP` computes ST(1)÷ST(0) = elapsed ÷ frequency. So:

```
Δt = (Elapsed Ticks / Frequency) × Scale
```

- **Numerator** (`Elapsed Ticks`): the *measured* hardware time of the current frame — `QueryPerformanceCounter` − start, 64-bit. This is what makes the result frame-rate independent.
- **Denominator** (`Frequency`): the divisor that turns ticks into seconds. **This is the value the two edits redirect.**
- **Scale** (`0x01E50058`): a fixed unit-conversion constant; unchanged by the patch.

### The pointer redirect, encoded

The frequency is a **64-bit** global. Because the binary is 32-bit, the engine reads its two halves with **two separate loads**, and the patch rewrites the address operand of each (the opcode and destination register stay identical — a clean pointer swap, not a logic rewrite):

| Bytes (patched) | Decoding | Loads |
| :--- | :--- | :--- |
| `8B 15 F0 7E DF 04` | `8B /15 disp32` → Mod/Reg/RM `00 010 101` = `MOV EDX, [disp32]`; address operand `F0 7E DF 04` (LE) = `0x04DF7EF0` | low DWORD |
| `A1 F4 7E DF 04` | `A1 disp32` = `MOV EAX, moffs32`; address operand `F4 7E DF 04` (LE) = `0x04DF7EF4` | high DWORD |

Both pointers shift by `0x18` (24) bytes: `0x04DF7F08/0x04DF7F0C` → `0x04DF7EF0/0x04DF7EF4`. The source of each pair's meaning:

- **Old** (`0x04DF7F08/0C`): a game-managed tick-rate variable sized for the configured FPS (the 60 FPS pacing).
- **New** (`0x04DF7EF0/04`): the global the engine fills once at launch with the **hardware frequency from `QueryPerformanceFrequency`** (the invariant TSC rate, e.g. 600,000).

So after the patch, `Δt` is divided by real hardware time rather than by the game's own FPS-sized tick constant — which is what keeps game logic at 1.0× speed instead of running in fast-forward.

Because the binary is 32-bit, a 64-bit value is read as two 32-bit halves through **two separate pointers**. Both pointers are **shifted by 0x18 (24 bytes)**:

- `0x04DF7F08` → `0x04DF7EF0` (low DWORD)
- `0x04DF7F0C` → `0x04DF7EF4` (high DWORD)

*Original*: a **game-managed tick-rate variable** tied to the FPS setting (sized for 60 FPS).
*Patched*: the address that holds the **CPU Invariant TSC / `QueryPerformanceFrequency` base frequency**, which the engine caches into that global at launch.

> Terminology note (from the log): we are shifting the *two pointers that read the low and high 32 bits of the 64-bit frequency variable*, not "halves of a pointer." In a 32-bit exe every address is itself 32-bit; it's the *data* they point to that is 64-bit.

### Why both halves must move together

The frequency is a 64-bit integer. Patching only the low half leaves the high 32 bits pointing at the old variable, so the FPU reads a corrupted 64-bit denominator → near-zero or huge `Δt` → crashes, freezes, or objects launched across the map. That is why the patch writes *both* pointers.

---

## 4. Why the two patches are needed together

The frame limiter (Patch A) and the delta-time denominator (Patch B) are two different jobs in the timing loop. Applying only one breaks the game:

- **Patch A alone** → **4× fast-forward.** The engine renders 240 frames/sec, but each frame still computes `Δt` against the *old 60-FPS denominator*, so every frame advances logic by ~1/60 s. 240 × 0.0166 ≈ 4 seconds of game logic per real second — a 4× speed-up. This is exactly what the project would do wrong if it omitted `patchDeltaTimeCalc`.
- **Patch B alone** → wrong tick target → clock drift, mis-timed frames, or crashes.
- **Both** → 240 FPS presentation while physics/animation stay at **1.0× real-time**.

### Why it also survives variable frame rates

`Δt` is recomputed from the *actual measured* elapsed ticks each frame, and the denominator is now the fixed hardware frequency, so:

| Realized FPS | Measured ticks | `Δt` (freq 600k) | Game speed |
| :--- | :--- | :--- | :--- |
| 240 (capped) | 2,500 | ≈0.00416 s | 1.0× |
| 120 (dip) | 5,000 | ≈0.00833 s | 1.0× |
| 60 (heavy load) | 10,000 | ≈0.01666 s | 1.0× |

A longer-rendering frame advances proportionally further, keeping total game time glued to real-world time regardless of dips. The FPU reads the **measured register value** (e.g. EBX:EDI), not a constant — 2,500 is only the limiter's *minimum*, never the value fed into the division.

### Why the "CPU frequency" never drifts

"CPU frequency" here means the **invariant hardware timer (TSC)**, not the dynamic core clock. Modern x86 exposes an Invariant TSC that increments at a fixed rate set at boot, immune to Turbo Boost, C-states, and thermal throttling. Windows' `QueryPerformanceFrequency` returns that fixed rate (e.g. 600 kHz), cached at `0x04DF7EF0`. Dividing measured ticks by that constant always yields exact real-world seconds, no matter how the cores speed up or throttle.

---

## 5. Summary model

The patch re-anchors one quantity — the denominator of the frame-time equation — from a software frame-cap setting to the invariant hardware clock, and separately lowers the limiter's tick target to 2,500:

```
Frame cap  : present a frame only after ≥ 2,500 ticks          (60 → 240 FPS)
Δt formula : (Actual measured ticks / TSC frequency) × scale   (real-world seconds)
```

That pairing is the whole mechanism: raising the cap raises render rate; re-anchoring `Δt` keeps simulated time equal to real time, so the game runs genuinely faster in *frames*, unchanged in *speed*.

---

# Credits

[This patch was created by reverse engineering the patched Assassin's Creed IV: Black Flag executable](https://www.nexusmods.com/assassinscreedivblackflag/mods/453), created by [kamzik123](https://www.nexusmods.com/profile/kamzik123).

Without his original work, this patch would not be possible.

This project also uses the [tinyfiledialogs](https://sourceforge.net/projects/tinyfiledialogs/) C/C++ library, by [Guillaume Vareille](https://sourceforge.net/u/vareille/profile/)
