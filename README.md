# Custom 8-bit Microprocessor (Intel 8085-inspired)

A complete 8-bit microprocessor designed from scratch in **Logisim** — ALU, register file, control unit, RAM, and an LED-matrix display — inspired by the classic Intel 8085.

**Status:** Working educational build (2025)

## Highlights

- Full datapath + control unit implemented visually in Logisim
- Executes a custom instruction set: ARITHMETIC, LOGIC, DATA-MOVEMENT, and CONTROL/INTERRUPT instructions
- Demonstrates instruction fetch → decode → execute on real hardware-style peripherals (RAM + LED matrix)
- Peripheral interfacing and interrupt handling shown end-to-end

## Why build a CPU from scratch?

The fastest way to actually understand how a computer works is to build one. This project turns the theory of the 8085 (registers, buses, ALU, control signals, timings, interrupts) into a running circuit you can watch:

1. **Fetch** — PC addresses RAM; instruction entered on the data bus.
2. **Decode** — Control unit sets the right control-word lines.
3. **Execute** — ALU/registers operate; result written back.

## Architecture

```
        ┌─────────────── RAM (addressable) ───────────────┐
        │                                                │
  PC ───▶ Address bus                    Data bus ◀───▶ IR
        │        ┌──────────────────┐                   │
        │        │  CONTROL UNIT    │ ◀── opcode decode  │
        │        └──────────────────┘                   │
        │                                                │
  REGS ◀──▶ ALU ───▶ ACC                             LED MATRIX (output)
```

See `docs/architecture.md` for signals, modules, and the clocking scheme.

## Repository layout

```
├── docs/
│   ├── architecture.md   # Datapath, control unit, clocking
│   └── instruction-set.md # ISA + register/flag conventions
├── design/                # Logisim (.circ) sources
└── README.md
```

## Instruction set (subset)

| Mnemonic | Description |
|----------|-------------|
| `MOV A,B` | Register copy |
| `ADD B`   | Add register to accumulator |
| `SUB B`   | Subtract register from accumulator |
| `AND B`   | Logical AND into accumulator |
| `ORA B`   | Logical OR into accumulator |
| `LDA addr`| Load accumulator from memory |
| `STA addr`| Store accumulator to memory |
| `HLT`     | Halt |

Full encoding tables in `docs/instruction-set.md`.

## Demos you can watch

- **Instruction execution** — single-step clock: watch PC→fetch→decode→execute light up.
- **Peripheral interfacing** — write results out to the LED matrix.
- **Interrupt handling** — assert an interrupt line and observe the control unit vector to the handler.

## Roadmap

- [x] ALU + register file + control unit in Logisim
- [x] RAM, LED-matrix peripheral, interrupt handling
- [x] Working program execution
- [ ] Assembler for the custom ISA (Python)
- [ ] Timing/cycle-accurate documentation
- [ ] Test programs (fibonacci, counter)

## License

MIT — see `LICENSE`.