# Machine Learning-based Correlation of Charpy Impact Properties Between Sub-sized and Standard-sized Specimens for Nuclear Structural Materials

[![Scientific Reports](https://img.shields.io/badge/Scientific_Reports-10.1038/s41598--026--47605--4-blue.svg)](https://doi.org/10.1038/s41598-026-47605-4)

**Authors: Yugandhar Kasala Sreenivasulu, Isshu Lee, John W. Merickel, Yalei Tang, Rongjie Song, Joshua E. Rittenhouse, Aleksandar Vakanski, Fei Xu**

Reliable correlation of Charpy impact test results between sub-sized and full-sized specimens is essential for structural integrity assessments, particularly in nuclear applications where spatial constraints and limited material volume restrict specimen size. Although standards such as ASTM A370 and BS 7910 provide guidance on conversion methodologies, as well as numerous analytical correlation methods have been proposed in prior works, these approaches generally have limited accuracy and their applicability is often constrained to specific materials, treatment conditions, and specimen geometries. 

In this study, a Machine Learning (ML)-based framework is proposed for correlating Charpy impact properties across specimen sizes. The proposed approach maps absorbed energy values across the full ductile-to-brittle transition region by applying a temperature shift combined with scaled residual projection to align sub-sized test data with full-sized response. From the resulting temperature-energy profiles, the correlated values for upper shelf energy (USE) and ductile-to-brittle transition temperature (DBTT) are extracted via fitting a hyperbolic tangent model. 

The framework is validated using a dataset comprising 389 matched sub-sized and full-sized Charpy impact tests for SA533B steel. The ML-based approach demonstrates improved correlation performance relative to conventional analytical methods, achieving R² values of 0.948 for USE and 0.871 for DBTT. The trained ML models do not require access to full-sized Charpy data during inference, making this approach suitable for material surveillance programs, accelerated irradiation testing, and other applications involving size-constrained Charpy impact testing.

## 📂 Repository Organization
- [**Machine Learning Models**](ML_Models/): Contains notebooks for training ML models to correlate sub-sized to full-sized Charpy impact properties. Models include Random Forest, Gaussian Process Regression (GPR), Neural Networks (NN), Gradient Boosting, Extreme Gradient Boosting (XGBoost), Categorical Boosting (CatBoost), and Light Gradient Boosting Machine (LightGBM).
- [**Data Preprocessing**](Data_Preprocessing/): Contains notebooks for projecting sub-sized temperature and absorbed energy data into corresponding full-sized values, and for cleaning the dataset and converting categorical data into numerical values. The preprocessed and transformed data are saved into Excel files used for model training.
- [**Analytical Correlation Methods**](Analytical_Correlation_Models/): Notebooks implementing analytical methods for correlating sub-sized and full-sized USE and DBTT Charpy properties. 
- [**SHAP Analysis**](SHAP_Analysis/): Notebooks for performing feature importance analysis using the SHAP method. 
- [**Uncertainty Quantification**](Uncertainty_Quantification/): Notebooks for uncertainty quantification analysis presented in Section 4.4. 
- [**Figures**](Figures/): Contains code for reproducing the figures in the article. <br>


## 📊 Data
- [**Dataset**](Charpy_Impact_Test_Dataset.xlsx): The dataset of Charpy impact properties was collected by our team and it is described at [link1](https://www.nature.com/articles/s41597-025-04823-1) and [link2](https://doi.org/10.24435/materialscloud:p6-5y).

## 🔨 Requirements
pandas 1.5.3  
numpy 1.23.5  
scikit-learn 1.2.2  
tensorflow 2.6.0  
torch 2.0.1 

## ▶️ Use
The codes are provided as Jupyter Notebook files. To reproduce the results, run the .ipynb files. 

## 📖 Citation
If you use the codes or the methods in your work, please cite the following <a href="https://doi.org/10.1038/s41598-026-47605-4">article</a>:

    @ARTICLE{KasalaSreenivasulu2026,
    TITLE={Machine learning-based correlation of Charpy impact properties between sub-sized and standard-sized specimens for nuclear structural materials},
    AUTHOR={Kasala Sreenivasulu, Yugandhar and Lee, Isshu and Merickel, John W. and Tang, Yalei and Song, Rongjie and Rittenhouse, Joshua E. and Vakanski, Aleksandar and Xu, Fei},
    JOURNAL = {Scientific Reports},
    YEAR = {2026},
    VOLUME = {16},
    ARTICLE NUMBER = {16202},
    URL = {https://doi.org/10.1038/s41598-026-47605-4},
    DOI = {10.1038/s41598-026-47605-4}
    }

## 🚩 License
<a href="LICENSE.txt">MIT License</a>

## 👏 Acknowledgments
This work was supported through the INL Laboratory Directed Research & Development (LDRD) Program under DOE Idaho Operations Office Contract DE-AC07-05ID14517 (project tracking number 24A1081-149). Accordingly, the publisher, by accepting the article for publication, acknowledges that the U.S. Government retains a nonexclusive, paid-up, irrevocable, worldwide license to publish or reproduce the published form of this manuscript or allow others to do so, for U.S. Government purposes.

## ✉️ Contact or Questions
<a href="https://www.webpages.uidaho.edu/vakanski/">A. Vakanski</a>, e-mail: vakanski at uidaho.edu<br>
F. Xu</a>, e-mail: Fei.Xu at inl.gov
