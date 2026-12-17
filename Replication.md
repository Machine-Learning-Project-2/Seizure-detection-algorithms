# How To Run the Models on RCP

## Model 1: Brain Inspired Computing

### Docker images

| Purpose | Image |
|---|---|
| Training | `registry.rcp.epfl.ch/course-cs-433-group01/brain-inspired-computing:v0.3` |
| Inference | `registry.rcp.epfl.ch/course-cs-433-group01/brain-inspired-inference:v0.2` |

### Train the model

In a pod using the training image, with the annotated CHB-MIT BIDS dataset mounted at `/shared-ro` and writable scratch at `/scratch`, run:

```bash
export DATA_ROOT=/shared-ro/szcore/bids/chbmit
export PROCESSED_DIR=/scratch/brain-v02/processed_chbmit

mkdir -p "$PROCESSED_DIR"
python -u /opt/app/final.py
```

The checkpoint will be saved as:

```text
/scratch/brain-v02/processed_chbmit/seizure_cnn_model.pth
```
This step has for output a csv file named `quantization_results` with the metrics. The one we obtained is in the folder `training_results_brain_inspired_computing`.
### Run inference

In a separate pod using the inference image, mount the target BIDS dataset at `/shared-ro` and the same scratch storage at `/scratch`.

#### FP32 baseline

To generate predictions for the FP32 baseline:

```bash
export DATA=/shared-ro/szcore/bids/dianalund
export MODEL=/scratch/brain-v02/processed_chbmit/seizure_cnn_model.pth
export OUT=/scratch/brain-v02/predictions/dianalund-fp32

python -u /opt/inference/predict_bids.py \
  --data-root "$DATA" \
  --model "$MODEL" \
  --output-root "$OUT" \
  --threshold 0.5 \
  --device cuda
```

#### All saved non-baseline models

To generate predictions for all saved non-baseline models:

```bash
export DATA=/shared-ro/szcore/bids/dianalund
export MODELS=/scratch/brain-v02/processed_chbmit
export OUT=/scratch/brain-v02/predictions/dianalund-all-models

python -u /opt/inference/predict_bids_all.py \
  --data-root "$DATA" \
  --model-dir "$MODELS" \
  --output-root "$OUT" \
  --models all \
  --threshold 0.5 \
  --device cuda
```

Use `--resume` only when continuing an interrupted run with the same dataset, model files, threshold, and output directory.


---

## Model 2: GenEEG

### Docker image

```text
registry.rcp.epfl.ch/course-cs-433-group01/geneeg:v0.3
```

### Train the model

Inside RCP, train the model on the Siena dataset:

```bash
cd /opt/GenEEG

python -u run_resumable_model_export.py \
  --dataset-name siena \
  --dataset-root /shared-ro/szcore/bids/siena \
  --output-dir /scratch/geneeg-final-siena-resumable \
  --device cuda
```

### Run inference

To generate inference results that will be evaluated:

```bash
cd /opt/GenEEG

python -u -m inference.run_bids_inference \
  --bundle /scratch/geneeg-final-siena-resumable/model_bundle.pt \
  --input-root /shared-ro/szcore/bids/dianalund \
  --output-dir /scratch/geneeg-inference-results \
  --device cuda
```

---

## Model 3: UniversalEEG

### Docker image

```text
registry.rcp.epfl.ch/course-cs-433-group01/universaleeg:v0.3
```

### RCP setup


```bash
cd /opt/bf-eml
set -euo pipefail

RUN_DIR=/scratch/bfeml/repro-run-20261216
UNSEEN_BIDS=/shared-ro/szcore/bids/dianalund

SIENA_PATIENTS=(0 1 3 5 6 7 9 10 11 12 13 14 16 17)
CHBMIT_PATIENTS=(1 2 3 4 5 7 8 9 10 11 12 13 14 15 16 17 18 19 20 22 23 24)

mkdir -p "$RUN_DIR/features/siena" "$RUN_DIR/features/chbmit" \
  "$RUN_DIR/models" "$RUN_DIR/checkpoints" "$RUN_DIR/logs"
```

### Siena preprocessing

```bash
python -u scripts/preprocess_rcp.py \
  --dataset siena \
  --root /shared-ro/szcore/bids/siena \
  --out "$RUN_DIR/features/siena" \
  --workers 1 \
  --patients "${SIENA_PATIENTS[@]}"
```

### Siena training

```bash
nohup python -u scripts/train_final_resumable.py \
  --dataset siena \
  --features "$RUN_DIR/features/siena" \
  --out "$RUN_DIR/models/siena_final.pt" \
  --checkpoint "$RUN_DIR/checkpoints/siena_training.pt" \
  --patients "${SIENA_PATIENTS[@]}"
```
### Siena inference

```bash
nohup python -u scripts/infer_bids.py \
  --input-bids "$UNSEEN_BIDS" \
  --siena-model "$RUN_DIR/models/siena_final.pt" \
  --output-root "$RUN_DIR/inference" \
  --device auto \
  >> "$RUN_DIR/logs/infer_siena.log" 2>&1 < /dev/null &
```

### CHB-MIT preprocessing

```bash
python -u scripts/preprocess_rcp.py \
  --dataset chbmit \
  --root /shared-ro/szcore/bids/chbmit \
  --out "$RUN_DIR/features/chbmit" \
  --workers 1 \
  --patients "${CHBMIT_PATIENTS[@]}"
```

### CHB-MIT training

```bash
nohup python -u scripts/train_final_resumable.py \
  --dataset chbmit \
  --features "$RUN_DIR/features/chbmit" \
  --out "$RUN_DIR/models/chbmit_final.pt" \
  --checkpoint "$RUN_DIR/checkpoints/chbmit_training.pt" \
  --patients "${CHBMIT_PATIENTS[@]}" \
  --device cuda \
  >> "$RUN_DIR/logs/train_chbmit.log" 2>&1 < /dev/null &

echo $! > "$RUN_DIR/logs/train_chbmit.pid"
tail -f "$RUN_DIR/logs/train_chbmit.log"
```


### CHB-MIT inference

```bash
nohup python -u scripts/infer_bids.py \
  --input-bids "$UNSEEN_BIDS" \
  --chbmit-model "$RUN_DIR/models/chbmit_final.pt" \
  --output-root "$RUN_DIR/inference" \
  --device auto \
  >> "$RUN_DIR/logs/infer_chbmit.log" 2>&1 < /dev/null &
```

---

# How to Do the Evaluation

All of our predicted annotations files are in the folder `Inference On Dianalund`

## Evaluate the TSV files

1. Go into the directory where the evaluation script is located:

   ```text
   ...\szscore_evaluation_git\szcore-evaluation
   ```

2. Find the path of the reference TSV files and the path of the hypothesis TSV files.

3. Create the folder where you want to save the results of the evaluation.

4. Run the following command in the terminal:

   ```powershell
   python -c "from pathlib import Path; from szcore_evaluation.evaluate import evaluate_dataset; evaluate_dataset(reference=Path(r'C:\...\dianalund_annotations_files\dianalund_tsv\dianalund_tsv'), hypothesis=Path(r'C:\...\model_universaleeg_siena\model_siena_inference\model_siena'), outFile=Path(r'C:\...\results_evaluation_universaleeg_siena\results_universaleeg_siena.json'))"
   ```

   - `first_path=reference`: here it is the Dianalund dataset
   - `hypothesis_path`: the path of the model we want to evaluate
   - `output_path`: where we want the program to write the result of the evaluation

5. The file has been created at the location of the output path.


You can find the results of the evaluation for all models in the `results evaluation` folder.
