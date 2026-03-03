1. Design Philosophy
The HEALTH-AI user interface is designed specifically for healthcare professionals. Our primary goal is to minimize cognitive load while maintaining full transparency of the Machine Learning pipeline. The design follows a 7-Step Guided Journey, ensuring that complex AI concepts are broken down into digestible, clinical stages.

Accessibility: High-contrast elements and clear typography for medical environments.

Transparency: Real-time feedback and privacy notices on every screen.

Validation: Strict UI constraints to prevent data mapping errors (Sprint 2 focus).

2. Interactive Prototype
You can access the full high-fidelity interactive prototype via the link below:

👉https://www.figma.com/proto/K7sliw55NE5jPQohvG1Ff7/Untitled?node-id=2-2&starting-point-node-id=2%3A2&t=KYZpSjZYOvvvWpv6-1

3. Key Journey Screens
Step 1: Clinical Context & Specialty Selection
In this initial stage, the user selects their medical domain (e.g., Cardiology, Oncology) via a dynamic Domain Pill Bar. This selection updates the entire application's context, including clinical scenarios and sample datasets.

<img width="1086" height="1394" alt="image" src="https://github.com/user-attachments/assets/2402fac5-73b2-4fdb-ab51-e6ed6cf69972" />

Step 2: Data Upload & Column Mapper (Technical Core)
This is the most critical technical step. Users upload their CSV files and map their data columns to our internal clinical features.

Safety Feature: If mapping is incorrect or missing, the system displays a Red Warning Banner and prevents progression to Step 3.

<img width="1089" height="1403" alt="image" src="https://github.com/user-attachments/assets/07d333c1-dd21-44ad-8af2-1505a2c302db" />

Steps 3 - 7: Processing to Deployment
The subsequent steps cover data preparation (normalization, split), model selection, performance evaluation (Confusion Matrix), and the final ethical audit/certification.

4. UI/UX Toolchain
Design Tool: Figma (High-fidelity wireframes and prototyping).

Design System: Custom Medical-AI Component Library.

Feedback Loop: Weekly design reviews with the Lead Developer and Product Owner to ensure technical feasibility.