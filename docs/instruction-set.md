# Instruction Set

8-bit, single-accumulator machine. **ACC (A)** is the implicit destination for arithmetic/logic.

## Format

| Bits 7–4 | Bits 3–0 |
|----------|----------|
| opcode   | operand / register code |

## Instruction encoding

| Mnemonic | Opcode (hex) | Description | T-cycles |
|----------|-------------|-------------|----------|
| `MOV A, B` | `0x10` | Copy B into A | 3 |
| `ADD B`    | `0x20` | A ← A + B (sets C, Z) | 3 |
| `SUB B`    | `0x30` | A ← A − B (sets C, Z) | 3 |
| `AND B`    | `0x40` | A ← A ∧ B | 3 |
| `ORA B`    | `0x50` | A ← A ∨ B | 3 |
| `LDA addr` | `0x60` | A ← RAM[addr] | 5 |
| `STA addr` | `0x70` | RAM[addr] ← A | 5 |
| `HLT`      | `0x00` | Halt | 1 |

Flags: **Z** (zero), **C** (carry/borrow).

## Example program — count to 4 on the LED matrix

| Address | Opcode | Meaning |
|---------|--------|---------|
| `0x00` | `0x60` | LDA |
| `0x01` | `0x0F` | ..from addr 0x0F |
| `0x02` | `0x70` | STA |
| `0x03` | `0x0E` | ..to addr 0x0E (LED matrix port) |
| `0x04` | `0x20` | ADD B (increment via B = 1) |
| `0x05` | `0x00` | HLT |
| `0x0E` | `0x00` | output port |
| `0x0F` | `0x01` | initial value |

Load this into RAM in Logisim, switch on the clock, and watch the LED matrix update.

> **TODO:** replace this table with your actual opcode map and add a real program you ran.