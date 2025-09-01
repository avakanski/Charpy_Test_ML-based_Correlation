# Machine Learning-based Correlation of Charpy Impact Properties Between Sub-sized and Standard-sized Specimens for Nuclear Structural Materials

**Authors: Yugandhar Kasala Sreenivasulu, Isshu Lee, John W. Merickel, Yalei Tang, Rongjie Song, Joshua E. Rittenhouse, Aleksandar Vakanski, Fei Xu**

Reliable correlation of Charpy impact test results between sub-sized and full-sized specimens is essential for structural integrity assessments, particularly in nuclear applications where spatial constraints and limited material volume restrict specimen size. Although standards such as ASTM A370 and BS 7910 provide guidance on conversion methodologies, as well as numerous analytical correlation methods have been proposed in prior works, these approaches generally have limited accuracy and their applicability is often constrained to specific materials, treatment conditions, and specimen geometries. In this study, a Machine Learning (ML)-based framework is proposed for correlating Charpy impact properties across specimen sizes. The proposed approach maps absorbed energy values across the full ductile-to-brittle transition region by applying a temperature shift combined with scaled residual projection to align sub-sized test data with full-sized response. From the resulting temperature-energy profiles, the correlated values for upper shelf energy (USE) and ductile-to-brittle transition temperature (DBTT) are extracted via fitting a hyperbolic tangent model. The framework is validated using a dataset comprising 389 matched sub-sized and full-sized Charpy impact tests for SA533B steel. The ML-based approach demonstrates improved correlation performance relative to conventional analytical methods, achieving R² values of 0.948 for USE and 0.871 for DBTT. The trained ML models do not require access to full-sized Charpy data during inference, making this approach suitable for material surveillance programs, accelerated irradiation testing, and other applications involving size-constrained Charpy impact testing.

## 📂 Repository Organization
- [**Machine Learning Models**](FML_Models/): This directory contains notebooks for training machine learning models for correlating sub-sized to full-sized Charpy impact properties. The models include Random Forest, Gaussian Process Regression (GPR), Neural Networks (NN), Gradient Boosting, Extreme Gradient Boosting (XGBoost), Categorical Boosting (CatBoost), and Light Gradient Boosting Machine (LightGBM).
- [**Data Preprocessing**](Data_Preprocessing/): Contains notebooks for projecting sub-sized temperature and absorbed energy data into corresponding full-sized temperature and absorbed energy, and for cleaning the dataset and converting categorical data into numerical values. The preprocessed and transformed data are saved into Excel files that are used for model training.
- [**Analytical Correlation Methods**](Analytical_Correlation_Methods/): The directory has notebooks for implementing analytical methods for correlating sub-sized and full-sized USE and DBTT Charpy properties. 
- [**SHAP Analysis**](SHAP_analysis/): Notebooks for performing feature importance analysis using the SHAP method. 
- [**Uncertainty Quantification**](Uncertainty_Quantification/): Notebooks for the uncertainty quantification analysis in Section 4.4. 
- [**Figures**](Figures/): This directory contains code for reproducing the figures in the article. <br>


## 📊 Data
- [**Dataset**](Charpy_Impact_Test_Dataset.xlsx): The dataset was collected by our team and it is described at [link1](https://www.nature.com/articles/s41597-025-04823-1) and [link2](https://doi.org/10.24435/materialscloud:p6-5y).

## 🔨 Requirements

keras  2.6.0  
tensorflow 2.6.0  
pyro-ppl 1.8.5  
torchbnn 1.2  
torch 2.0.1  
pandas 1.5.3  
numpy 1.23.5  
scikit-learn 1.2.2  

## ▶️ Use
The codes are provided as Jupyter Notebook files. To reproduce the results, run the .ipynb files. 

## 🚩 License
<a href="LICENSE.txt">MIT License</a>

## 👏 Acknowledgments
This work was supported through the INL Laboratory Directed Research & Development (LDRD) Program under DOE Idaho Operations Office Contract DE-AC07-05ID14517 (project tracking number 24A1081-149). Accordingly, the publisher, by accepting the article for publication, acknowledges that the U.S. Government retains a nonexclusive, paid-up, irrevocable, worldwide license to publish or reproduce the published form of this manuscript or allow others to do so, for U.S. Government purposes.

## ✉️ Contact or Questions
<a href="https://www.webpages.uidaho.edu/vakanski/">A. Vakanski</a>, e-mail: vakanski at uidaho.edu
