<img width="739" height="1020" alt="architecture" src="https://github.com/user-attachments/assets/cf0d0b42-9ccd-4a45-82c0-4ed64ccb027f" />
System Architecture Overview
# The HEALTH-AI platform utilizes a modular, three-tier architecture designed to provide a stateless and privacy-first experience for healthcare professionals. The system is built to handle end-to-end Machine Learning workflows, from clinical context selection to ethical auditing.
A. Frontend Layer (React 18 + Vite)
# 7-Step Navigation: A structured journey guiding users through Clinical Context, Data Exploration, Preparation, Model Selection, Training, Validation, and Deployment.
# Dynamic Domain Pill Bar: Supports 20 medical specialties to tailor the clinical context.
# Privacy-First UI: Includes a persistent privacy notice on all screens to ensure users that data is processed locally.
B. Backend Layer (FastAPI)
# Stateless REST API: Communicates via JSON over HTTPS, ensuring no persistent storage of sensitive patient data.
# Validation Service: Enforces strict file size and row constraints during the data upload phase.
# Session Manager: Handles temporary in-memory session storage only, ensuring GDPR compliance.
C. Machine Learning Layer (scikit-learn)
# ML Pipeline Execution: Manages the automated flow of preprocess, train, evaluate, and explain.
# Supported Models: Includes KNN, SVM, Decision Tree, Random Forest, Logistic Regression, and Naive Bayes.
# Clinical Evaluation: Provides medical-grade metrics such as Sensitivity, Specificity, and Confusion Matrix data.