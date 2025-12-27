# TEAM GOLDENROD
## Winning Model for DS-GA 3001 Fall 2025 Horserace 

##  Overview
This project provides a Python-based **inference harness** for producing probability-of-default predictions from raw financial statement data. It performs:

1. **Ratio Construction**
2. **Winsorization using precomputed bounds**
3. **Median imputation**
4. **LOWESS Transformation using stored metadata**
5. **Prediction using a pre-trained GAM model**
6. **Calibration to final PD values**

The system consists of:
- `harness.py` → Coordinates the full scoring pipeline. Loads data, runs preprocessing, applies the estimator, and generates PD predictions. 
- `predictor.py` →  Generates and exports model predictions. Computes PD values for each firm and saves the output in a clean CSV format.
- `estimator.py` →  Training code for Lowess transformation, Calibration and probability computation. 
- `preprocessor.py` → Cleans and transforms raw financial statements into model-ready ratios. Includes feature selection, winsorization and hierarchical median imputation.

---

##  Project Structure
```
project/
│
├── harness.py                  
├── estimator.py     
├── predictor.py  
├── preprocessor.py   
├── meta_data_for_lowess_final.pkl      
├── median_imputer_by_legal_struct_ateco_sector.pkl      
├── full_gam_model.pkl  
├── requirements.txt     
├── calibration_metadata.pkl         
└── README.md 
```
Install the requirements using:
```
pip install -r requirements.txt
```
To execute the harness:
```
python3 harness.py --input_csv <input_name> --output_csv <output_name>
```
Include the input file in <input_name> and desired output file name in <output_name>
```
GOLDENROD - Pitch Deck.pdf 
```
is the pitch deck and 
```
Golderrod_final_presentation.key
```
is the final presentation