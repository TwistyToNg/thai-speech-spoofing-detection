# Thai Speech Spoofing Detection leveraging Deep Feature Analysis

This repository contains the Research and Implementation for my Independent Study (IS) on detecting synthesized or recorded speech (spoofing) specifically for the Thai language.

## 🎙️ Project Overview
Voice authentication systems are vulnerable to spoofing attacks. This project investigates how Thai-specific tonal features and linguistic nuances affect the performance of audio spoofing detection systems. By leveraging Deep Feature Analysis (DFA), we achieved high-accuracy detection capable of distinguishing human speech from various spoofing attacks.

## 📊 Key Findings
- **High Detection Accuracy:** Achieved **99%+ accuracy** in controlled environments.
- **Low Equal Error Rate (EER):** Reduced EER to **< 2%** by optimizing feature extraction for Thai tones.
- **Robustness:** Tested against Replay attacks and Text-to-Speech (TTS) synthesized voices.

## 📁 Repository Structure
- `/docs`: Contains the full research report and defense presentation slides.
- `/notebooks`: Jupyter notebooks covering data preprocessing, model training (using PyCaret), and statistical evaluation.
- `/models`: Pre-trained models and saved weights.

## 🛠️ Tech Stack
- **Languages:** Python
- **Libraries:** PyCaret, TensorFlow/Keras, Librosa (Audio analysis), Matplotlib/Seaborn.
- **Statistical Tools:** DFA (Deep Feature Analysis), EER Calculation.

## 🎓 Academic Context
This project was part of my Master's Degree (DADS) research. 
- **Full Report:** [docs/Thai_Speech_Spoofing_Full_Report.pdf](./docs/Thai_Speech_Spoofing_Full_Report.pdf)
- **Presentation:** [docs/Project_Presentation.pdf](./docs/Project_Presentation.pdf)

---
*Note: This project is strictly for educational and research purposes.*
