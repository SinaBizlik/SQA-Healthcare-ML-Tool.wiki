# 🏥 Domain Coverage Plan

This document outlines the 20 medical specialties and their corresponding datasets from Kaggle. All datasets are selected to demonstrate high-impact clinical predictions within our 7-step ML journey.

---

## 📊 Full Clinical Dataset Matrix

| # | Domain (Medical Field) | What AI Predicts | Dataset Link (Kaggle) | Target Variable |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Cardiology** | Heart Attack Risk | [Link](https://www.kaggle.com/datasets/iamsouravbanerjee/heart-attack-prediction-dataset) | Heart Attack Risk (0/1) |
| 2 | **Oncology** | Diagnosis: Malignant/Benign | [Link](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data) | Diagnosis (M/B) |
| 3 | **Neurology (Parkinson)** | Disease Presence | [Link](https://www.kaggle.com/datasets/vikasukani/parkinsons-disease-data-set) | Status (0/1) |
| 4 | **Urology (Prostate)** | Tumor Result | [Link](https://www.kaggle.com/datasets/sajidsaifi/prostate-cancer) | Diagnosis_result (M/B) |
| 5 | **Endocrinology** | Thyroid Classification | [Link](https://www.kaggle.com/datasets/emmanuelfwerr/thyroid-disease-data) | Recourse (0/1/2) |
| 6 | **Radiology** | Pollution-Link Cancer | [Link](https://www.kaggle.com/datasets/thedevastator/cancer-patients-and-air-pollution-a-new-link) | Level (Low/Med/High) |
| 7 | **Psychiatry** | Depression Symptoms | [Link](https://www.kaggle.com/datasets/ikynahidwin/depression-professional-dataset) | Depression (0/1) |
| 8 | **Cardiology (HF)** | Heart Failure Outcome | [Link](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) | HeartDisease (0/1) |
| 9 | **Ophthalmology** | Diabetic Retinopathy | [Link](https://www.kaggle.com/datasets/namigabbasov/diabetic-retinopathy-debrecen) | Class (0/1) |
| 10 | **Orthopedics** | Back Pain Symptoms | [Link](https://www.kaggle.com/datasets/sammy123/lower-back-pain-symptoms-dataset) | Class_att (Normal/Abn) |
| 11 | **Gastroenterology** | Hepatitis C Category | [Link](https://www.kaggle.com/datasets/fedesoriano/hepatitis-c-dataset) | Category (0-3) |
| 12 | **Nephrology** | Chronic Kidney Disease | [Link](https://www.kaggle.com/datasets/mansoordaku/ckdisease) | Classification (0/1) |
| 13 | **Hematology** | Anemia Type | [Link](https://www.kaggle.com/datasets/saurabhshahane/anemia-diagnosis-dataset) | Result (0/1) |
| 14 | **Pulmonology** | COPD vs. Asthma | [Link](https://www.kaggle.com/datasets/jatinthakur706/copd-asthma-patient-dataset) | Disease (0/1/2) |
| 15 | **Urology (Kidney)** | Kidney Stone Presence | [Link](https://www.kaggle.com/datasets/vuppalaadityasairam/kidney-stone-prediction-based-on-urine-analysis) | Target (0/1) |
| 16 | **Gynecology (CC)** | Cervical Cancer Risk | [Link](https://www.kaggle.com/datasets/loveall/cervical-cancer-risk-classification) | Biopsy (0/1) |
| 17 | **Neurology (Stroke)** | Stroke Risk | [Link](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) | Stroke (0/1) |
| 18 | **Gynecology (PCOS)** | PCOS Diagnosis | [Link](https://www.kaggle.com/datasets/samikshadalvi/pcos-diagnosis-dataset) | PCOS_Diagnosis (0/1) |
| 19 | **Infectious Disease** | AIDS Infection | [Link](https://www.kaggle.com/datasets/aadarshvelu/aids-virus-infection-prediction) | Infected (0/1) |
| 20 | **Endocrinology (Dia)** | Diabetes Onset | [Link](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) | Outcome (0/1) |

---

## 🛠️ Data Integration Strategy
* **Standardization**: All datasets are pre-screened to ensure clinical features align with our **Column Mapper** (Step 2) requirements.
* **Stateless Processing**: Datasets are loaded into temporary in-memory session storage only, ensuring no persistent database usage for GDPR compliance.
* **Dynamic Controller**: Selecting a specialty in Step 1 triggers the **Domain Controller** to suggest these specific Kaggle sources for testing.