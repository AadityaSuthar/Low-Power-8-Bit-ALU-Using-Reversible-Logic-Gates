# Low-Power 8-Bit ALU Using Reversible Logic Gates

**A transistor-level VLSI design study of reversible arithmetic, from individual logic gates to an 8-bit arithmetic datapath in Cadence Virtuoso.**

![Design environment: Cadence Virtuoso](https://img.shields.io/badge/Design-Cadence_Virtuoso-B71C1C?style=flat-square)
![Datapath: 8 bit](https://img.shields.io/badge/Datapath-8_bit-1565C0?style=flat-square)
![Approach: Reversible logic](https://img.shields.io/badge/Approach-Reversible_Logic-00695C?style=flat-square)

This project explores the design of an **8-bit Arithmetic Logic Unit (ALU)** using reversible logic gates and transmission-gate-based circuit structures. It connects gate-level design choices with a modular arithmetic architecture, examining how information preservation, carry propagation, and circuit complexity influence low-power VLSI design.

The repository currently presents the gate library, 1-bit arithmetic blocks, and 8-bit adder/subtractor schematics. The broader ALU architecture and design rationale provide the context for extending these blocks into a complete operation-selectable ALU.

[Architecture](#architecture) · [Schematics](#schematic-gallery) · [Gate library](#reversible-gate-library) · [Repository guide](#repository-guide) · [Evaluation](#evaluation-and-current-status)

## Project at a glance

| Aspect | Description |
| --- | --- |
| Design objective | Explore reversible logic for low-power 8-bit arithmetic and ALU construction |
| Design environment | Cadence Virtuoso |
| Circuit approach | Transistor-level, transmission-gate-based logic |
| Arithmetic structure | Eight cascaded 1-bit stages |
| Documented arithmetic | Addition and subtraction |
| Gate exploration | Feynman, Toffoli, Fredkin, Peres, DKG, and BJN |
| Published material | Design notes and schematic images |
| Next evaluation step | Publish reproducible functional, power, and timing results |

## Motivation and design approach

Reversible logic preserves enough information to recover the inputs from the complete output vector. For arithmetic circuits, this means considering the entire gate network—including constant inputs and auxiliary outputs—rather than only the useful sum or difference.

This project studies three connected design questions:

- **Gate selection:** Which reversible structures are suitable for arithmetic and controlled data movement?
- **Circuit implementation:** How can these structures be realized using transmission gates in Cadence Virtuoso?
- **Datapath scaling:** How can 1-bit arithmetic blocks be cascaded into an 8-bit design?

The low-power objective is an evaluation target. Logical reversibility alone does not establish reduced power in a CMOS implementation; that requires measurements under defined operating conditions and comparison with a suitable baseline.

Read more in the [design rationale](docs/design_rationale.md) and [reversible logic notes](docs/theory_reversible_logic.md).

## Architecture

The intended ALU uses eight 1-bit slices with arithmetic propagation from the least significant bit to the most significant bit. The uploaded arithmetic documentation describes addition and subtraction, while the architecture notes outline operation selection for the wider ALU.

```mermaid
flowchart TD
    A["8-bit operand A"] --> D["Eight cascaded 1-bit slices"]
    B["8-bit operand B"] --> D
    C["Operation control"] --> D
    D --> R["8-bit arithmetic result"]
    D --> F["Final carry or borrow"]
    D --> G["Preserved and auxiliary outputs"]
```

*Conceptual architecture. The full reversible interface must account for all preserved signals, constant inputs, and auxiliary outputs.*

### Arithmetic building blocks

| Block | Purpose | Available documentation |
| --- | --- | --- |
| 1-bit full adder | Generate sum and carry from two operand bits and carry-in | [DKG adder notes](cadence/1_bit_ALU%20/1_bit_DKG_adder) |
| 1-bit subtractor | Generate difference and borrow | [DKG subtractor notes](cadence/1_bit_ALU/1-bit%20reversible%20subtractor%20using%20the%20DKG%20gate) |
| 8-bit arithmetic datapath | Cascade eight stages for word-level addition and subtraction | [Adder/subtractor overview](cadence/8_bit_ALU/8_bit_adder_subtractor) |

The design rationale identifies **Peres-based full adders** as the primary arithmetic approach. DKG and BJN structures are also documented as alternatives for comparison. The uploaded 1-bit arithmetic examples focus on DKG-based designs.

See the [ALU architecture overview](architecture/alu_overview.md) for the high-level slice organization.

## Schematic gallery

### 8-bit adder

![Cadence schematic of the 8-bit adder](cadence/8_bit_ALU/8_bit_adder.png)

### 8-bit subtractor

![Cadence schematic of the 8-bit subtractor](cadence/8_bit_ALU/8_bit_subtractor.png)

<details>
<summary><strong>Explore the 1-bit arithmetic building blocks</strong></summary>

#### DKG-based 1-bit adder

![Cadence schematic of the DKG-based 1-bit adder](cadence/1_bit_ALU%20/1_bit_DKG_adder.png)

#### DKG-based 1-bit subtractor

![Cadence schematic of the DKG-based 1-bit subtractor](cadence/1_bit_ALU/1_bit_DKG_subtractor.png)

</details>

## Reversible gate library

The repository documents both arithmetic-oriented gates and supporting structures for copying, control, and data routing.

| Gate or circuit | Function explored | Documentation |
| --- | --- | --- |
| Transmission gate | Complementary NMOS/PMOS switching structure used in circuit implementation | [Design notes](cadence/basic_gates/transmission_gate.md) |
| Feynman | Controlled XOR; signal copying with a constant input | [Design notes](cadence/basic_gates/feynman_gate.md) |
| Toffoli | Controlled-controlled inversion and AND-related logic | [Design notes](cadence/basic_gates/toffoli_gate.md) |
| Fredkin | Controlled swapping and data routing | [Design notes](cadence/basic_gates/fredkin_gate) |
| Peres | Combined XOR and controlled-product functionality for arithmetic | [Design notes](cadence/basic_gates/peres_gate.md) |
| DKG | Alternative full-adder structure | [Design notes](cadence/basic_gates/DKG_gate) |
| BJN | Alternative arithmetic structure | [Design notes](cadence/basic_gates/BJN_gate) |

Gate schematic images are available in [`cadence/basic_gates/`](cadence/basic_gates).

## Repository guide

| Location | Contents |
| --- | --- |
| [`architecture/`](architecture) | Conceptual 8-bit ALU architecture |
| [`cadence/basic_gates/`](cadence/basic_gates) | Gate descriptions and schematic images |
| [`cadence/1_bit_ALU /`](cadence/1_bit_ALU%20) | DKG-based 1-bit adder notes and schematic |
| [`cadence/1_bit_ALU/`](cadence/1_bit_ALU) | DKG-based 1-bit subtractor notes and schematic |
| [`cadence/8_bit_ALU/`](cadence/8_bit_ALU) | 8-bit arithmetic notes and schematics |
| [`docs/`](docs) | Theory and gate-selection rationale |
| [`simulations/`](simulations) | Reserved for simulation artifacts |
| [`Results/`](Results) | Reserved for measurement and comparison reports |

**Path note:** `cadence/1_bit_ALU /` contains a trailing space and is distinct from `cadence/1_bit_ALU/`. The links above preserve the current repository paths. The uppercase `Architecture/` and `Docs/` directories currently contain placeholders; substantive notes are in their lowercase counterparts.

## Exploring the project

Start with the [design rationale](docs/design_rationale.md), then review the [gate library](cadence/basic_gates) and [8-bit arithmetic design](cadence/8_bit_ALU/8_bit_adder_subtractor). The schematic gallery above provides a direct view of the uploaded circuit structures.

To obtain a local copy:

```bash
git clone https://github.com/AadityaSuthar/Low-Power-8-Bit-ALU-Using-Reversible-Logic-Gates.git
cd Low-Power-8-Bit-ALU-Using-Reversible-Logic-Gates
```

The current public snapshot contains documentation and schematic images. Re-running the Cadence design will require the native design libraries or netlists, compatible device models/PDK, testbenches, and simulation settings; these are not included in this snapshot.

## Evaluation and current status

| Deliverable | Evidence available in this repository |
| --- | --- |
| Gate-level circuit exploration | Gate descriptions and schematic images |
| 1-bit arithmetic design | DKG adder/subtractor notes and images |
| 8-bit arithmetic design | Adder/subtractor notes and images |
| Complete operation-selectable ALU | Conceptual architecture; integration artifacts not yet published |
| Functional simulation | Arithmetic notes describe validation; waveforms and testbenches not yet published |
| Power, delay, and area comparison | Quantitative reports not yet published |
| Physical verification | Layout, DRC, and LVS reports not yet published |

### Planned characterization

A useful comparison should hold the technology, supply voltage, input activity, load, and simulation conditions consistent across designs.

| Metric | Intended assessment |
| --- | --- |
| Functional correctness | Truth-table checks, arithmetic reference comparisons, and carry/borrow corner cases |
| Reversibility | Unique mapping across the complete input/output interface |
| Average power | Supply-current measurement over a defined stimulus interval |
| Propagation delay | Worst-case relevant input-to-output transition |
| Power–delay product | Combined power and delay comparison |
| Circuit complexity | Transistor count, gate count, constant inputs, and auxiliary outputs |

## Roadmap

- [x] Publish reversible-gate descriptions and schematic images.
- [x] Document 1-bit arithmetic blocks and 8-bit cascading.
- [x] Record the architectural direction and gate-selection rationale.
- [ ] Publish native design files, testbenches, and simulation conditions.
- [ ] Add functional waveforms and reproducible verification results.
- [ ] Integrate and document full ALU operation selection.
- [ ] Compare candidate arithmetic structures against a conventional baseline.
- [ ] Publish power, timing, and physical-verification reports.

---

**Author:** [Aaditya Suthar](https://github.com/AadityaSuthar)  
**Focus:** Low-power VLSI · Reversible logic · Transistor-level arithmetic design
