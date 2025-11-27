# Industrial ML Bearing Project

A Machine learning project for bearing analysis and predictive maintenance.

## Setup Instructions

### Prerequisites
- Python 3.9 or higher
- Git

### Installation

1. **Clone the repository**


2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   ```

3. **Activate the virtual environment**
   
   **Windows PowerShell:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
   
   **Windows Command Prompt:**
   ```cmd
   .venv\Scripts\activate.bat
   ```
   
   **macOS/Linux:**
   ```bash
   source .venv/bin/activate
   ```

4. **Upgrade pip**
   ```bash
   python -m pip install --upgrade pip
   ```

5. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

6. **Download the dataset**
   
   This project uses the NASA IMS Bearing Dataset:
   - Download from: [NASA PCoE Datasets](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)
   - Extract the files to `data/raw/nasa_ims/IMS/`
   - The directory should contain: `1st_test/`, `2nd_test/`, `3rd_test/` folders

## Troubleshooting

### PowerShell Execution Policy Error
If you encounter a script execution error on Windows, you can either:

**Option 1:** Use Python directly without activating:
```powershell
& .\.venv\Scripts\python.exe your_script.py
```

**Option 2:** Change execution policy (requires admin rights):
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Project Structure

```
industrial-ml-bearing/
├── data/
│   ├── raw/                # Original, immutable data
│   └── processed/          # Cleaned and transformed data
├── notebooks/              # Jupyter notebooks for exploration and analysis
├── src/                    # Source code for the project
│   ├── data/              # Data loading and processing scripts
│   ├── features/          # Feature engineering code
│   ├── models/            # Model training and prediction code
│   └── utils/             # Utility functions and helpers
├── models/                 # Trained model files (.pkl, .h5, etc.)
├── outputs/                # Model outputs, predictions, reports
├── tests/                  # Unit tests
├── .venv/                  # Virtual environment (not tracked in git)
├── .gitignore             # Git ignore file
├── requirements.txt       # Python dependencies
└── README.md              # This file
```

### Directory Purposes

- **data/raw/**: Original datasets here.
- **data/processed/**: Store cleaned, transformed datasets ready for modeling.
- **notebooks/**: Jupyter notebooks for EDA, experimentation, and visualization.
- **src/**: Reusable Python modules and scripts organized by functionality.
- **models/**: Saved trained models
- **outputs/**: Generated figures, reports, predictions, logs.
- **tests/**: Unit tests

## Usage


 