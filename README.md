# Non-Invasive Fetal ECG Extraction & Arrhythmia Detection

Hybrid signal-processing and ML pipeline for extracting fetal ECG from abdominal maternal recordings, detecting R-peaks, and classifying arrhythmia risk — with a hardware-accelerated variant deployed on a PYNQ-Z2 FPGA.

Research submitted to JEET (Springer).

## Overview

Fetal ECG signals are buried under maternal ECG, muscle noise, and motion artifact when recorded non-invasively from the abdomen. This project builds a full pipeline to separate, detect, and classify fetal cardiac signals without invasive scalp electrodes, and explores whether the extraction stage can be meaningfully accelerated in hardware.

## Pipeline

1. **Source separation** — FastICA + LMS adaptive filtering to strip maternal ECG and noise from abdominal recordings (NIFEADB, ADFECGDB)
2. **R-peak detection** — Pan-Tompkins algorithm on the extracted fetal signal
3. **Feature extraction** — 9 HRV (heart rate variability) features per subject
4. **Classification** — three-track weighted voting ensemble (rule-based, SVM, Patch Transformer), evaluated with Leave-One-Subject-Out cross-validation (LOSO-CV)
5. **Hardware acceleration** — Vivado block design on PYNQ-Z2 (Zynq-7000 PS + AXI DMA + FIR Compiler, Q15 fixed-point) for the extraction stage

## Results

- Se = 0.833 on 20 subjects from NIFEADB
- FPGA implementation showed a speedup over the software baseline for the extraction stage on-device

These numbers reflect a research prototype, not a validated clinical tool — see Limitations below.

## Known Limitations

Documenting these because they're real and unresolved, not because the pipeline is "done":

- **NR_07 / NR_14 (NIFEADB):** produce byte-identical extracted features — almost certainly an extraction-loop bug, not a real signal property. Effective n for that subset may be 19, not 20.
- **Generalization failure on CinC 2013:** performance drops significantly off-dataset, traced to HRV distribution shift between NIFEADB/ADFECGDB and CinC 2013.
- **SVM instability:** the SVM track shows run-to-run variance despite a fixed `random_state=42` — not yet root-caused.
- **ADFECGDB HRV aggregates:** omitted from final results — computed values were physiologically implausible, likely a preprocessing issue on that dataset specifically.

## Repo Structure

```
├── extraction/          # FastICA + LMS source separation
├── detection/           # Pan-Tompkins R-peak detection
├── features/            # HRV feature extraction (9 features)
├── classification/      # rule-based / SVM / Patch Transformer + voting ensemble
├── fpga/                # Vivado project, HLS/FIR Compiler config, PYNQ driver code
├── notebooks/           # experiments, LOSO-CV evaluation
└── results/             # metrics, plots
```

## Datasets

- NIFEADB (Non-Invasive Fetal ECG Database)
- ADFECGDB (Abdominal and Direct Fetal ECG Database)
- CinC 2013 (used for generalization testing only)

Datasets are not redistributed here — see PhysioNet for access.

## Requirements

```
numpy
scipy
scikit-learn
torch
wfdb
```

(Pin exact versions in `requirements.txt`.)

## Hardware

- PYNQ-Z2 (Zynq-7000 SoC)
- Vivado block design: PS + AXI DMA + FIR Compiler IP, Q15 fixed-point arithmetic

## Citation

If referencing this work, cite the JEET (Springer) submission (add full citation once published/accepted).

## License

MIT (or specify)
