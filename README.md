# golf-swing-phase-classification

# Automated Golf Swing Phase Classification Using Deep Transfer Learning

PyTorch implementation comparing a frozen ResNet-50 baseline (**30.64%** test accuracy) against top-layer (`layer4`) fine-tuning (**72.52%** test accuracy) on the GolfDB key-frame dataset across 8 biomechanical swing phases.

## Repository Contents
- `golf_swing_classification.ipynb` — Complete data preprocessing, model training, evaluation, and plotting notebook (with saved outputs and figures).
- `requirements.txt` — Python package dependencies.

## Dataset Description & Access
Per project guidelines, the raw dataset is not included in this repository.
- **Direct Download (OneDrive):** 
- **Original Public Source (Kaggle):** `https://www.kaggle.com/datasets/marcmarais/golfdb-entire-image`
- **Dataset Details:** Pre-extracted GolfDB key-frame dataset (derived from McNally et al., *"GolfDB: A Video Database for Golf Swing Sequencing,"* CVPR Workshops, 2019). Contains 11,198 labeled RGB images stored as NumPy arrays of shape `(11198, 30, 30, 3)` evenly balanced across 8 swing phases:
  - `0`: Toe-up
  - `1`: Impact
  - `2`: Top
  - `3`: Mid-Downswing
  - `4`: Finish
  - `5`: Mid-Backswing
  - `6`: Address
  - `7`: Mid-Follow-Through

## Setup & Execution Instructions
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/bmantini/golf-swing-phase-classification.git](https://github.com/bmantini/golf-swing-phase-classification.git)
   cd golf-swing-phase-classification
