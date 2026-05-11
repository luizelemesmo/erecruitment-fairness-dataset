# Synthetic E-Recruitment Dataset

A collection of synthetic e-recruitment datasets designed for the evaluation and benchmarking of fairness-aware recommendation algorithms. This repository provides high-quality, reproducible synthetic data modeling the recruitment process, containing explicit demographic attributes and a continuous suitability score representing hiring potential.

## Overview

This dataset was generated to simulate realistic e-recruitment scenarios while injecting controlled biases. It aims to provide researchers with a transparent, "white-box" environment to test algorithmic fairness, allowing them to measure demographic parity, equal opportunity, and other fairness metrics without relying on proprietary, real-world data that often lacks clear ground truth regarding bias generation.

### Key Features
- **Sizes Available:** 1k, 5k, and 10k candidate samples.
- **Scenarios:** 
  - **Biased:** Contains explicit biases favoring specific demographic groups (e.g., Male candidates with High School education).
  - **Extreme Bias:** Simulates aggressive biases and historical disadvantages.
  - **Debiased:** A baseline dataset with uniformly distributed suitability scores across demographic groups.
- **Attributes:** Includes professional skills, experience, education, location, preferred work mode, gender, race, and an assigned suitability score.

## Directory Structure

```
erecruitment-fairness-dataset/
│
├── README.md                 # This file
├── LICENSE                   # Licensing information
├── .gitignore                # Git ignored files
├── requirements.txt          # Python dependencies
│
├── data/
│   ├── final/                # The generated dataset CSVs
│   ├── raw/                  # (Empty) reserved for original data if applicable
│   ├── processed/            # (Empty) intermediate processed data
│   └── synthetic/            # Deprecated output directory (see final)
│
├── scripts/
│   └── preprocessing/        # Data generation and configuration scripts
│       ├── generate_dataset.py
│       ├── controlled_generator.py
│       ├── fairgan_generator.py
│       ├── schema.py
│       ├── config.py
│       ├── seed.py
│       └── data_config.yaml
│
├── docs/                     # Dataset documentation
│   ├── data_dictionary.md    # Schema definition
│   └── methodology.md        # Technical report on data generation
│
└── examples/                 # Usage examples
    ├── basic_fairness_analysis.py
    ├── compare_dataset_sizes.py
    ├── load_dataset.py
    └── basic_usage.ipynb     # Jupyter notebook exploratory analysis
```

## Dataset Format

The data is provided in standard comma-separated values (CSV) format. For detailed information about the columns, see the [Data Dictionary](docs/data_dictionary.md).

**Example Row:**
```csv
id,skills,years_experience,education_level,location,preferred_work_mode,gender,race,suitability_score
CAND_00000,85,6.5,Bachelors,Urban,hybrid,Female,Asian,0.82
```

## How to Load the Data

Using Python and pandas:
```python
import pandas as pd

# Load the biased 10k dataset
df = pd.read_csv("data/final/biased_10k.csv")

# Display the first few rows
print(df.head())
```
Check `examples/load_dataset.py` and `examples/basic_fairness_analysis.py` for working examples.

## How to Reproduce

You can easily generate the datasets yourself by running the provided generation pipeline.

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd erecruitment-fairness-dataset
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Generation Script**
   ```bash
   python scripts/preprocessing/generate_dataset.py --config scripts/preprocessing/data_config.yaml --out_dir data/final
   ```

## Limitations and Fairness/Bias Considerations

> [!WARNING]
> This dataset is **entirely synthetic** and should **not** be used for training actual recruitment algorithms deployed in production.

- **Synthetic Nature:** The demographic traits and skill levels are procedurally generated. They do not represent real-world correlations or distributions perfectly, even when guided by statistical rules.
- **Bias Design:** The biased scenarios (`biased`, `extreme_bias`) are artificially injected with disparity. Algorithms tested against this dataset will only demonstrate their ability to counteract the *specific rules* encoded during generation.
- **Fairness Metrics:** Use this dataset to benchmark fairness interventions (e.g., in-processing or post-processing debiasing techniques).

## License

This dataset is distributed under the MIT License. See the [LICENSE](LICENSE) file for more information.

## Citation

If you use this dataset in your academic work, please cite the associated workshop paper or reference this repository directly.
