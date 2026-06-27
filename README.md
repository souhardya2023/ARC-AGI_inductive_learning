# ARC-AGI-1 Open Architecture Design Challenge
### Deep Learning CS60010 — Spring 2026

---

## 1. Environment Setup

### Platform
Run on **Kaggle** (preferred) or **Google Colab**, with a **T4 GPU** (16 GB VRAM).

### Required Libraries
All standard libraries are pre-installed on Kaggle/Colab. The only additional dependency is `numba`, which Cell 1 installs automatically.

---

## 2. Dataset Setup

### On Kaggle (Recommended)
1. Add the dataset `damiyagondha/dataset` to your notebook via **Add Data**.
2. Verify the paths match in `Config` (Cell 3):
   ```python
   train_data_dir: str = "/kaggle/input/datasets/damiyagondha/dataset/data/training" # here keep the username as per kaggle username
   eval_data_dir:  str = "/kaggle/input/datasets/damiyagondha/dataset/data/evaluation" # keep the username as per kaggle username
   ```

### On Google Colab
1. Download the ARC-AGI dataset and create a `data.zip` containing `data/training/` and `data/evaluation/`.
2. Uncomment and run the dataset upload block in the combined training cell.
3. Update `Config` paths in Cell 3:
   ```python
   train_data_dir: str = "data/training"
   eval_data_dir:  str = "data/evaluation"
   ```

---

## 3. How to Run — Step by Step

> Run all cells **in order from top to bottom**. Do not skip cells or re-run individual cells out of sequence.

1. **Configure Dataset Paths**: Update `train_data_dir` and `eval_data_dir` in Cell 3.
2. **Setup**: Run Cells 1–24 to define all functions and classes.
3. **Train**: Run the large Combined Training Cell to execute the full training loop. Checkpoints are automatically saved.
4. **Analyze**: Run the Training Curves Cell to generate `training_curves.png`.
5. **Validate**: Run the Validation Cell to evaluate on the test pairs of the training tasks.
6. **Evaluate & Submit**: Run the Final Evaluation Cell to generate the `submission.json` file.

---

## 4. Troubleshooting

- **GPU Out-of-Memory (OOM)**: Reduce `CFG.batch_size` to `2` or `CFG.inference_batch_size` to `4` in Cell 3.
- **NorMuon Optimizer Instability**: Switch to `optimizer: str = "adamw"` in Cell 3.
- **Dataset Path Not Found**: Ensure the paths point directly to the directories containing the `.json` files.
