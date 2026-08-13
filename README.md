# Insider Threat Detection System

A machine learning-based system for detecting insider threats using the CMU CERT R6.2 dataset.

## Project Structure

```
INSIDER-THREAT-DETECTION/
│
├── DATA/
│   ├── raw/                    # Original CMU CERT R6.2 dataset
│   ├── processed/              # Cleaned and transformed data
│   ├── features/               # Engineered features
│   └── threat_detection.db     # SQLite database
│
├── NOTEBOOKS/                  # Jupyter notebooks for exploration
│
├── SRC/
│   ├── preprocessing/          # Data loading and cleaning
│   ├── feature_engineering/    # Feature creation and selection
│   ├── models/                 # ML model implementations
│   ├── evaluation/             # Model evaluation metrics
│   ├── dashboard/              # Visualization and reporting
│   └── utils/                  # Shared utilities
│
├── MODELS/                     # Saved model artifacts
│
├── OUTPUT/
│   ├── reports/                # Generated reports
│   ├── graphs/                 # Visualization plots
│   └── predictions/            # Model predictions
│
├── LOGS/                       # Application logs
│
├── DOCS/                       # Project documentation
│
├── tests/                      # Unit and integration tests
│
├── app.py                      # Main application entry point
├── train.py                    # Model training script
├── requirements.txt            # Python dependencies
├── README.md                   # This file
└── .gitignore                  # Git ignore rules
```

## Dataset

- **Source**: CMU CERT R6.2
- **Size**: ~93.3 GB
- **Users**: 4,000 employees
- **Time Period**: Dec 2009 - May 2011
- **Data Sources**: Logon, File, Email, HTTP, Device, LDAP, Psychometric

## Features

- 39 behavioral features per user
- Temporal patterns (off-hours, weekend, midnight)
- Cross-source correlations
- Anomaly detection and risk scoring

## Installation

```bash
# Clone the repository
git clone <repository-url>
cd insider-threat-detection

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt
```

## Usage

```bash
# Train models
python train.py

# Run detection pipeline
python app.py
```

## Documentation

See `DOCS/` folder for:
- `project_design.md` - System architecture
- `my.md` - Project memory
- `history.md` - Development history

## License

[Specify license here]
