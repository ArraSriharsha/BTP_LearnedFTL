# LearnedFTL — BTP 22CS01043 | Arra Sriharsha

**Bachelor's Thesis Project** — Design and Evaluation of a Learning-Augmented Flash Translation Layer

This repository contains the report, presentation, and benchmark results comparing four Flash Translation Layer (FTL) implementations evaluated inside the [FEMU](https://github.com/vtess/FEMU) NVMe SSD emulator:

| FTL | Description |
|---|---|
| **DFTL** | Demand-based FTL — baseline page-level mapping with on-demand translation page caching |
| **TPFTL** | Two-Phase FTL — reduces GC overhead using a two-phase cleaning strategy |
| **LEAFTL** | Learned FTL — uses ML-based access pattern prediction for smarter mapping |
| **LD-TPFTL** | Learned Data TPFTL — combines learned prediction with the two-phase strategy (this work) |

---

## Repository Contents

```
├── BTP-Report_22CS01043_ARRA_SRIHARSHA.pdf       # Full thesis report
├── BTP-Presentation_22CS01043_ARRA_SRIHARSHA.pptx # Defense presentation
├── FTL_Benchmarks_Combined.csv                    # FIO + RocksDB + microbench results
└── results_summary_cleaned.csv                    # SYSTOR trace replay results
```

---

## Running the FTLs (FEMU on Lab Server)

The FEMU-based simulation environment lives on the lab server. All steps below assume you have access to it.

### Step 1 — Connect to the lab server

```bash
ssh dps@10.10.37.11
cd LearnedFTL
```

### Step 2 — Select the FTL to build

There are three files to edit. Open each with `nano` and make the changes described.

#### 2a. `hw/femu/meson.build` — select the FTL source file

```bash
cd hw/femu
nano meson.build
```

Uncomment the desired FTL source and comment out the rest. Example (choosing TPFTL):

```meson
# 'bbssd/dftl.c',
  'bbssd/tpftl.c',
# 'bbssd/leaftl.c',
# 'bbssd/ld_tpftl.c',
```

#### 2b. `hw/femu/bbssd/meson.build` — mirror the selection

```bash
cd bbssd
nano meson.build
```

Same pattern — comment out all FTL entries except the one you want to build.

#### 2c. `hw/femu/bbssd/bb.c` — update the header include

```bash
nano bb.c
```

Change the `#include` at the top to match your chosen FTL. Examples:

```c
#include "dftl.h"      // for DFTL
#include "tpftl.h"     // for TPFTL
#include "leaftl.h"    // for LEAFTL
#include "ld_tpftl.h"  // for LD-TPFTL
```

### Step 3 — Rebuild FEMU

```bash
cd ~/LearnedFTL/build-femu
make clean
make -j$(nproc)
```

### Step 4 — Launch the QEMU VM (Terminal 1)

Run this from `~/LearnedFTL`:

```bash
cd ~/LearnedFTL

/scratch/dps/LearnedFTL/build-femu/qemu-system-x86_64 \
  -machine accel=tcg \
  -drive file=/scratch/dps/images/u20s.qcow2,if=virtio,format=qcow2 \
  -blockdev driver=raw,node-name=myssd,file.driver=file,file.filename=/scratch/dps/images/femu-disk.raw \
  -device femu,femu_mode=1,serial=deadbeef \
  -m 4G -smp 4 \
  -cpu qemu64 \
  -boot c \
  -vnc :2,password=off \
  -net user,hostfwd=tcp::7000-:22 -net nic
```

Wait for the VM to finish booting before proceeding.

### Step 5 — Create an SSH tunnel to the VM (Terminal 2)

Open a **new terminal on your local machine** and forward port 7000:

```bash
ssh -L 7000:localhost:7000 dps@10.10.37.11
```

Keep this terminal open — closing it breaks the tunnel.

### Step 6 — SSH into the VM (Terminal 3)

Open another **new terminal on your local machine**:

```bash
ssh ubuntu@localhost -p 7000
```

You are now inside the emulated Ubuntu VM backed by the FEMU SSD. Run your benchmarks (FIO, RocksDB, etc.) here.

---

## Benchmark Results Summary

### FIO + RocksDB + Microbenchmarks (`FTL_Benchmarks_Combined.csv`)

| FTL | Seq Read BW (MB/s) | Seq Write BW (MB/s) | Rand Read BW (MB/s) | Rand Write BW (MB/s) | RocksDB fillrandom (ops/s) |
|---|---|---|---|---|---|
| LEAFTL | 53 | 53 | 58 | 45 | 21,873 |
| DFTL | 79 | 10 | 61 | 12 | 21,756 |
| TPFTL | 68 | 13 | 57 | 12 | 22,604 |
| **LD-TPFTL** | **93** | 12 | **62** | 12 | 22,073 |

### SYSTOR Trace Replay (`results_summary_cleaned.csv`)

Key workloads (P99 read latency in µs):

| FTL | SYSTOR_BALANCED | SYSTOR_HIGH_QD | SYSTOR_MULTI_JOB |
|---|---|---|---|
| LEAFTL | 807 | 3,458 | 4,228 |
| DFTL | 1,385 | 1,647 | 2,180 |
| TPFTL | 306 | 988 | 660 |
| **LD-TPFTL** | **251** | **824** | **725** |

---

## Citation / Contact

**Author:** Arra Sriharsha (22CS01043)  
**Institution:** IIT Bhubaneswar  
**Supervisor:** Asst. Prof Dr.Debiprasanna Sahoo
