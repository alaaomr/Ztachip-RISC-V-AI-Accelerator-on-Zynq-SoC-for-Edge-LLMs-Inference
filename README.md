# Running a Small Language Model on a Low-Cost FPGA

We moved the open-source [Ztachip](https://github.com/ztachip/ztachip) RISC-V AI accelerator to a Xilinx Zynq-7000 board (ZC702) and used it to run SmolLM2, a small language model. You type a question, and the FPGA writes the answer.

This is **Phase 1** of our graduation project at E-JUST. It became a paper at JAC-ECC 2026: **[Mapping the Ztachip RISC-V AI Accelerator to a Zynq SoC for Edge LLM Inference](https://drive.google.com/file/d/1DuezWEE6lw9mWYS2A7queuNNptwg6l3x/view?usp=sharing)**

**[Watch the demo](demo/LLM%20demo.mp4)**

## Results

Each model answered the same 30 questions on the board, with the accelerator running at 93.75 MHz.

| Model | Tokens per second | Read from memory per token | Time waiting for memory |
|---|---|---|---|
| SmolLM2-135M, 4-bit | **4.13** | 103 MB | 42% |
| SmolLM2-135M, 8-bit | 3.34 | 156 MB | 30% |
| SmolLM2-360M, 4-bit | 1.90 | 248 MB | 36% |

For comparison, an NVIDIA Jetson TX1 ran the 4-bit 135M model at 14.92 tokens per second, with a clock about 10 times faster.

**What limits the speed? Memory.** The 4-bit and 8-bit versions do the same calculations. The only difference is how much data they read, and the 8-bit one is 19% slower. So the accelerator isn't short of computing power. It's waiting for the weights to arrive.

**Is the hardware correct?** We compared 11 of its operations with a reference version in C, on the board itself. All 11 matched.

## How it works

```
   PC  <--- JTAG --->  DDR memory (model, firmware, chat messages)
                            |
                         AXI bus
                            |
          +-----------------+------------------+
          |   FPGA side of the Zynq            |
          |                                    |
          |   VexRiscv CPU  --->  Ztachip      |
          |   runs the C++        does the     |
          |   program             matrix math  |
          +------------------------------------+
```

The board's ARM processor only sets up the memory and the clocks. The language model itself runs on the RISC-V CPU and Ztachip, inside the FPGA.

## The problems we had to solve

- **A crash with no error message.** The program found the model and then froze. The RISC-V CPU can't read a 32-bit word from an unaligned address, and the C library's `strcmp` was doing exactly that. We replaced it with a comparison that goes byte by byte.
- **Timing.** Ztachip needs a second clock at exactly twice the main one. We used 93.75 and 187.5 MHz, both from one clock generator, so the design meets timing.
- **A gap in the memory map.** Part of the Zynq's low memory can't be written during loading, so we split the firmware into two pieces around it.
- **No network and no serial port.** We load the model over JTAG and chat with it through a small mailbox in memory.
- **Counters that always read zero.** We fixed the bug and added our own performance counters. That's how we could measure the waiting time.

## What's in this repository

| Folder | What it is |
|---|---|
| [`ztachip/HW/examples/ZC702`](ztachip/HW/examples/ZC702) | our port: top-level design, constraints, build and board scripts |
| [`ztachip/HW/examples/ZC702/bench`](ztachip/HW/examples/ZC702/bench) | benchmark questions and raw results |
| [`ztachip/SW/apps/llm`](ztachip/SW/apps/llm) | the language model software |
| [`ztachip`](ztachip) | the full Ztachip source with our changes |
| [`phase1_golden_snapshot_2026-06-20`](phase1_golden_snapshot_2026-06-20) | the working bitstream and firmware |
| [`demo`](demo) | demo video |

More detail: [full project reference](ztachip/PROJECT_REFERENCE.md), which explains the memory map, the build steps and every measurement.

## Run it on a ZC702

You need Vivado 2025.2, a JTAG cable and a SmolLM2 model converted to Ztachip's `.ZUF` format. The model isn't included because of its size.

1. Put the model at `ztachip/models/SMOLLM2.ZUF`. The project reference explains how to convert it.
2. Copy the working firmware into place:
   ```bash
   mkdir -p ztachip/SW/build
   cp phase1_golden_snapshot_2026-06-20/firmware/*.bin ztachip/SW/build/
   ```
3. The scripts still use the folder paths of our lab computer. Change them to yours.
4. Build the FPGA project with `create_project_zc702.tcl`, or use the ready bitstream from the snapshot folder. [Its notes](phase1_golden_snapshot_2026-06-20/RESTORE_README.md) say where to put it.
5. Turn on the board and run:
   ```bash
   bash ztachip/HW/examples/ZC702/run_board_day.sh
   ```

Loading the model over JTAG takes about 40 minutes. After that, wait for the `>` and ask a short question.

## Phase 2

We are now moving the design to a larger board, the VCU118, with a wider path to memory.

## Team

Hagar Emadeldin Emara, Mahmoud Samy Mostafa, Omar Gamal Ali, Eslam Elsayed Elwehedy and Alaa Mohamed

Paper co-authors and supervision: Hossam Hassan and Prof. Mohammed S. Sayed

## Credits

Ztachip was created by the [ztachip project](https://github.com/ztachip/ztachip) and is under the [MIT License](ztachip/LICENSE.md).
