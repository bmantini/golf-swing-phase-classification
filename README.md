# golf-swing-phase-classification

# Automated Golf Swing Phase Classification Using Deep Transfer Learning

PyTorch implementation comparing a frozen ResNet-50 baseline (**30.64%** test accuracy) against top-layer (`layer4`) fine-tuning (**72.52%** test accuracy) on the GolfDB key-frame dataset across 8 biomechanical swing phases.

## Repository Contents
- `golf_swing_classification.ipynb` — Complete data preprocessing, model training, evaluation, and plotting notebook (with saved outputs and figures).
- `requirements.txt` — Python package dependencies.
- `README.md` — Dataset details and step-by-step execution instructions.

## Dataset Description & Access
Per project guidelines, the raw dataset is not included in this repository.
- **Direct Download (OneDrive):** `https://myerauedu-my.sharepoint.com/:f:/g/personal/mantinib_my_erau_edu/IgCcjiCsVbR9TYyJGMXBlcuSAawfudKRxcD30V05Qa0_0as?e=JNHRZ8'
- **Original Public Source (Kaggle):** `[https://www.kaggle.com/datasets/marcmarais/golfdb-entire-image](https://www.kaggle.com/datasets/marcmarais/golfdb-entire-image)`
- **Dataset Details:** Pre-extracted GolfDB key-frame dataset (derived from McNally et al., *"GolfDB: A Video Database for Golf Swing Sequencing,"* CVPR Workshops, 2019). Contains 11,198 labeled RGB images stored as NumPy arrays of shape `(11198, 30, 30, 3)` evenly balanced across 8 swing phases:
  - `0`: Toe-up
  - `1`: Impact
  - `2`: Top
  - `3`: Mid-Downswing
  - `4`: Finish
  - `5`: Mid-Backswing
  - `6`: Address
  - `7`: Mid-Follow-Through

## Step-by-Step Setup & Execution Instructions

Follow these five steps to download the dataset, install dependencies, and reproduce all results from scratch:

### Step 1: Download the Repository
Open a terminal (Command Prompt, PowerShell, or Terminal) and clone this repository to your computer:
```bash
git clone https://github.com/bmantini/golf-swing-phase-classification.git
cd golf-swing-phase-classification
```
*(Alternatively, click the green **<> Code** button at the top of this page, select **Download ZIP**, and extract the folder.)*

### Step 2: Download & Extract the Dataset
1. Click the OneDrive link above to download **`golfdb_keyframes.zip`** (or download the archive from the Kaggle link).
2. Create a new folder named **`data`** inside the `golf-swing-phase-classification` project folder.
3. Extract all `.npy` dataset files directly into that `./data/` folder so the folder structure looks like this:
```text
golf-swing-phase-classification/
├── golf_swing_classification.ipynb
├── requirements.txt
├── README.md
└── data/
    └── [extracted .npy files]
```

### Step 3: Install Required Python Packages
Make sure Python 3.8+ is installed, then run the following command inside the project folder to install the 7 required packages listed in `requirements.txt`:
```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook
Start Jupyter Notebook from the same terminal window:
```bash
jupyter notebook golf_swing_classification.ipynb
```
Your default web browser will open the notebook automatically.

### Step 5: Verify Data Path & Run All Cells
1. In **Cell 2**, confirm that the `data_dir` path matches your local `./data/` folder (e.g., `data_dir = "./data/"`).
2. In the top menu bar, click **Kernel > Restart & Run All** (and confirm **Restart and Run All Cells**).
3. **Expected Outputs:**
   - **Data Loading & Split:** Prints dataset tensor shape `(11198, 30, 30, 3)` and creates the 70/15/15 train/validation/test split (`seed = 42`).
   - **Model Training:** Trains the frozen ResNet-50 baseline (`~30.64%` test accuracy) followed by the fine-tuned `layer4` ResNet-50 (`~72.52%` test accuracy) across 5 epochs (~2–4 minutes on GPU; ~10–15 minutes on CPU).
   - **Evaluation & Plots:** Prints full per-class precision/recall/$F_1$ tables and renders the loss curve, accuracy curve, and $8 \times 8$ test set confusion matrix.
