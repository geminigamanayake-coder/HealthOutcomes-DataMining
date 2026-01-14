# Health Outcomes Data Mining

## Overview
This project explores how **demographic and behavioral factors influence health outcomes** among Australian secondary school students using data mining techniques in R. The analysis identifies patterns, predicts health outcomes, and segments students into meaningful groups to support evidence‑based public health insights and early intervention strategies.

A video explaining the project process and results can be viewed here:  
https://drive.google.com/file/d/1og9iMc-v6OEpNL_vIw78D6FN_EvhQvVD/view?usp=drive_link

---

## Dataset
The dataset is sourced from the **Australian Secondary School Students Alcohol and Drug (ASSAD) Survey Dashboard**, capturing health behaviors and outcomes.

- **Source:** ASSAD Survey Dashboard, Australia  
- **Format:** CSV  
- **Records:** ~16,525  
- **Variables:** 13 features related to demographic, behavioral, and health outcome measures

### Key Variables
**Independent (Predictors)**
- Age, Gender  
- Dietary Habits  
- Exercise Frequency  
- Substance Use  
- Screen Time  
- Sleep Duration  
- Self‑Perceived Health  
- Socioeconomic Status (SES)

**Dependent (Health Outcomes)**
- BMI Category  
- Physical Health Conditions  
- Mental Health Indicators  
- Academic Performance

---

## Project Components

### 1. Data Preprocessing
- Handle missing values and invalid entries  
- Convert categorical variables to factors  
- Scale and normalize numerical features  
- Split data into training and testing sets

### 2. Classification Models
Models used to predict health outcomes:
- **Decision Tree**  
- **Random Forest**  
- **Naïve Bayes**  
- **Neural Networks**

Evaluation metrics included accuracy, precision, recall, and F1‑score.

---

### 3. Clustering Models
Unsupervised techniques to find hidden patterns:
- **K‑Means Clustering** (optimal clusters determined via Elbow Method)  
- **DBSCAN** for anomaly detection and noise identification

Cluster results reveal groupings representing differing behavior and health profiles.

---

### 4. Results Visualization
- Confusion matrices and feature importance plots  
- 2D scatter plots for K‑Means clusters  
- DBSCAN density plots for anomaly detection  
- Comparative model performance analysis

---

## Key Findings
- **Random Forest** performed best for classification accuracy  
- Clusters revealed distinct behavioral and outcome patterns  
- Age, sex, diet, exercise level, and health perceptions were key predictors  
- Poor diet and low exercise were linked to adverse health conditions  
- Clustering provided useful segmentation for targeted interventions

---

## Recommendations
- Improve data quality with advanced preprocessing and imputation  
- Address class imbalance (e.g., using SMOTE)  
- Explore ensemble and deep learning models for performance gains  
- Use clustering insights for personalized health programs  
- Collaborate with public health professionals to build targeted interventions

---

## Challenges
- Handling missing and imbalanced data  
- High dimensionality due to categorical encoding  
- Tuning hyperparameters for complex models  
- Model interpretability vs predictive accuracy trade‑offs  
- Choosing optimal clusters due to parameter sensitivity

---

## Conclusion
This project demonstrates the **power of combining classification and clustering techniques** to uncover health patterns and predict outcomes based on demographic and behavioral features. The integrated approach enhances understanding of adolescent health trends and provides insights relevant for research, public health policy, and targeted interventions.

---

## Author
**Gemini Gamanayake**  
BSc in Applied Data Science & Communication (UG)  
📧 geminigamanayake@gmail.com

---

## License
This project is for **educational purposes only**.
