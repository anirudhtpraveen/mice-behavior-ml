
# Mice Behavioral Analysis with Machine Learning

This project demonstrates a pipeline for analyzing rodent behavioral data from DeepLabCut (DLC) pose estimation outputs using machine learning.

## Features
- Parses DLC CSV outputs
- Extracts smoothed positional and speed features
- Trains a RandomForest classifier to detect behavioral states
- Includes dummy data generator for testing

## Installation
```bash
pip install -r requirements.txt
```

## Usage
1. Generate dummy data:
   ```bash
   python src/dlc_behavior/generate_dummy.py
   ```

2. Preprocess features:
   ```bash
   python src/dlc_behavior/preprocess.py --config src/dlc_behavior/config.yaml
   ```

3. Train model:
   ```bash
   python src/dlc_behavior/train.py --config src/dlc_behavior/config.yaml
   ```

4. Predict:
   ```bash
   python src/dlc_behavior/predict.py --config src/dlc_behavior/config.yaml --csv data/raw/session3.csv
   ```

Replace dummy data with your own DLC CSV outputs for real experiments.
