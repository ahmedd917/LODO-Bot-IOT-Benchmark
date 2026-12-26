# LODO-Bot-IOT-Benchmark

Experimental code and evaluation pipelines for cross-device and unseen-attack IoT botnet detection on the N-BaIoT dataset (Improv_O6E4uD.ipynb).
This repository investigates Leave-One-Device-Out (LODO) generalization across nine heterogeneous IoT devices, evaluating scaler leakage effects, benign-calibrated ensembles, pooled multi-device training, device-type clustering, meta-stacking, knowledge distillation, and hybrid supervised/autoencoder detection under unseen malware families.

Dataset Setup

This project uses the N-BaIoT dataset (Detection of IoT Botnet Attacks N-BaIoT), which contains 115 network traffic statistics across 9 IoT devices (D1–D9):

ID	Device Name	Traffic Classes
D1
	Danmini_Doorbell	Benign, Gafgyt (5 attacks), Mirai (5 attacks)
D2
	Ennio_Doorbell	Benign, Gafgyt (5 attacks)
D3
	Ecobee_Thermostat	Benign, Gafgyt (5 attacks), Mirai (5 attacks)
D4
	Philips_B120N10_Baby_Monitor	Benign, Gafgyt (5 attacks), Mirai (5 attacks)
D5
	Provision_PT_737E_Security_Camera	Benign, Gafgyt (5 attacks), Mirai (5 attacks)
D6
	Provision_PT_838_Security_Camera	Benign, Gafgyt (5 attacks), Mirai (5 attacks)
D7
	SimpleHome_XCS7_1002_WHT_Security_Camera	Benign, Gafgyt (5 attacks), Mirai (5 attacks)
D8
	SimpleHome_XCS7_1003_WHT_Security_Camera	Benign, Gafgyt (5 attacks), Mirai (5 attacks)
D9
	Samsung_SNH_1011_N_Webcam	Benign, Gafgyt (5 attacks)

Dataset SetupExport to Sheets

Directory Structure

Extract the raw N-BaIoT folders so they match the expected layout:
Show Code
Download diagram SVG
Update ROOT and OUT / PROC at the top of Improv_O6E4uD.ipynb to point to your local raw and processed directories before running the cells.

Environment & Installation

Tested with Python 3.12.8 (on native Windows, TensorFlow >= 2.11 executes on CPU; use WSL2 for GPU acceleration).
1. Clone the repository:
git clone https://github.com/ahmedd917/LODO-Bot-IOT-Benchmark
cd LODO-Bot-IOT-Benchmark
2. Create and activate a virtual environment:
python -m venv .venv
3. Install pinned dependencies:
pip install -r requirements.txt

Experiment Overview(Improv.ipynb)

The notebook is organized into self-contained experiment blocks that save intermediate .csv summaries and figures into the processed/ folder:
1. Data Ingestion & Preprocessing: Validates raw CSV files against expected benign counts and 115 features, assigns temporal indices (t), and exports per-device .parquet files (D1.parquet–D9.parquet).
2. Scaler & Metric Audit: Compares test-set-fitted scaling (paper mode) against training-fitted scaling (fixed mode) and evaluates macro precision/recall across devices lacking Mirai traffic (D2, D9).
3. Leave-One-Device-Out (LODO) & Benign Calibration: Evaluates unseen-device generalization using equal-weight ensembles, class-aware averaging, top-k selection, and benign-only probability calibration (calib weighted) across calibration sizes (10 to 2000) and chronological splits (first100 vs. spread100).
4. Pooled Training, Device Clustering, Stacking & Distillation: Compares multi-device pooled MLP training (with deduplication and sample-cap sweeps), device-type cluster ensembles, learned stacking weights, and teacher-student knowledge distillation across 10 random seeds.
5. Unseen Attack Holdout & Hybrid Detection: Evaluates chronological within-device generalization, single-attack and full-family holdouts (gafgyt vs. mirai), deep autoencoder reconstruction thresholds, rolling-window smoothing (w = 1, 5, 20, 60), and a robust-scaled hybrid classifier + autoencoder detector.
6. Runtime & Vectorized Inference Benchmarks: Measures per-device training overhead and compares Keras sequential loop inference against NumPy-vectorized multi-member forward passes.

Generated Outputs

Running the notebook produces the following artifacts in processed/:
• D1.parquet – D9.parquet: Preprocessed per-device feature tables with Label, attack, device, and t metadata.
• results.csv, lodo_results.csv, calib_results.csv: Single-seed baseline and calibration benchmarks.
• multiseed_*.csv: 10-seed evaluation tables for scaler comparison, LODO pooled vs. ensemble methods, chronological splits, device clusters, stacking weights, knowledge distillation, and hybrid detection.
• complexity_measured.png & vectorised_timing_repeats.csv: Training and inference scaling measurements.
