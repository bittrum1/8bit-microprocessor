# Architecture

## Overview

An 8-bit processor organized as a classic Von-Neumann machine:

- **Single shared bus** for address and data
- **Fetch–decode–execute** control sequence driven by a control unit
- Harvard-style external view kept simple: RAM for program+data, LED matrix as output peripheral

```
         ADDRESS BUS (8 bit)
  ┌──────────────────────────────┐
  │                              │
  PC ─┐                          ▼
  AR ─┴──▶ RAM ──── data bus ──▶ IR ──▶ CONTROL UNIT ──▶ control lines
                                  │                       │         │
                             ACC ◀──▶ ALU ◀──▶ REGS       │        LED MATRIX
                                                │         ▼
                                              FLAGS    DISPLAY
```

## Modules

| Module | Function |
|--------|----------|
| **Program Counter (PC)** | Holds address of next instruction; increments after fetch |
| **Address Register (AR)** | Latches operand addresses for `LDA`/`STA` |
| **Instruction Register (IR)** | Holds opcode during decode |
| **Registers (A, B, C...)** | General-purpose 8-bit registers |
| **ALU** | ADD, SUB, AND, OR, NOT; sets FLAGS (zero/carry) |
| **Control Unit** | Decodes opcode → asserts control lines per micro-step |
| **RAM** | 8-bit addressable memory (program + data) |
| **LED Matrix** | Output peripheral for demonstrating writes |

## Control sequencing (micro-steps)

Each instruction runs through the same skeleton (8085-style T-states):

1. **T0 — Fetch:** PC → address bus → RAM → data bus → IR. PC++.
2. **T1 — Decode:** Control unit translates opcode into control-word lines.
3. **T2 — Execute:** ALU/register/memory operates per opcode (may take extra cycles, e.g., `LDA` does an extra memory read).
4. **T3 — Write-back / peripheral update.**

> A **single-step clock** (toggle a manual clock pin) is built in to let you advance T-state by T-state.

## Interrupt handling

- An interrupt line (INT) can be asserted externally.
- Control unit samples INT at instruction boundaries.
- On accept: PC is saved, control jumps to the handler address, and a return clears the in-service flag.

## How to open

1. Install [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) (or classic Logisim).
2. Open `design/main.circ`.
3. Enable the clock / use single-step to run program in RAM (see `docs/instruction-set.md` example).

## Verification

Manual testing with LED-matrix output:
- Load a program that computes something observable (e.g., a counter marching across the LED columns).
- Single-step and confirm each state matches the documented micro-steps.