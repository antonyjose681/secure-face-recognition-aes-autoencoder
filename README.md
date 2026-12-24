# Privacy-Preserving Face Recognition with Convolutional Autoencoder & AES

**Author:** Antony Jose ([github.com/antonyjose681](https://github.com/antonyjose681) · [Portfolio](https://antonyjose681.github.io))  
**Target Platform:** Python Dual-Framework Pipeline (PyTorch + TensorFlow/Keras + Cryptography)  
**Presentation Theme:** Cryptographic Midnight Indigo & Violet *(12-Slide Technical Architecture & Evaluation Case Study)*

> Zero-raw-image biometric prototype combining PyTorch MTCNN alignment, a 167K-parameter Keras Convolutional Autoencoder, dual-factor ID check, and Fernet AES-128 + HMAC-SHA256 encrypted storage.

---

## View Technical Presentation (12 Slides)

- **[Open 12-Slide Technical Case Study Directly in Browser (PDF)](https://github.com/antonyjose681/secure-face-recognition-aes-autoencoder/blob/main/ANTONY_Secure_Face_Recognition_AES_Portfolio.pdf)** *(Recommended for instant recruiter & interviewer review)*
- **[Download Editable PowerPoint Presentation (PPTX)](https://github.com/antonyjose681/secure-face-recognition-aes-autoencoder/raw/main/ANTONY_Secure_Face_Recognition_AES_Portfolio.pptx)** *(Includes timed speaking notes & technical interview Q&A on every slide)*

*Note: This repository publishes the technical case-study presentation deck only (no source code or raw datasets are hosted here).*

---

## Key Verified Project Highlights

| Metric / Outcome | Verified Technical Scope |
|---|---|
| **167,041** | Autoencoder Params (2.0 MB FP32) |
| **AES-128 + HMAC** | Authenticated Fernet Encryption |
| **0 Raw Photos** | Only Encrypted Loss Stored on Disk |
| **2-Factor Gate** | Biometric Loss + User ID Match |

### Architectural Decision Summary
> Honest Engineering Insight: Our prototype validates authenticated AES-128 + HMAC template encryption with zero raw photo storage, while candidly identifying scalar-MSE collision limits and the clear upgrade to encrypted 512-D embeddings.

---

## Hardware & Software Components

### Hardware & Edge Compute
- **Development Hardware:** CUDA-enabled GPU workstation / Google Colab (`~10–25 ms` expected) + CPU fallback.
- **Target Edge Form Factor:** Raspberry Pi / embedded Linux SBC for low-cost encrypted door terminals.
- **Storage Footprint:** Compact `2.0 MB` FP32 Autoencoder (`167,041` params) + 44-byte `secret.key`.
- **Input Modality:** Uploaded or camera-captured RGB images cropped to `128×128×1` grayscale faces.

### Software Frameworks, SDKs & Protocols
- **Detection & Vision:** Python 3 (`Untitled3.ipynb`, 289 LOC), PyTorch `facenet-pytorch` (MTCNN), OpenCV, NumPy.
- **Deep Autoencoder:** TensorFlow / Keras (`Conv2D`, `MaxPool2D`, `UpSampling2D`, `Sigmoid`, Adam + MSE).
- **Applied Cryptography:** Python `cryptography.fernet` (**AES-128-CBC + HMAC-SHA256**), Base64, JSON.
- **Data Lifecycle:** Dual-factor verification (`|ΔL| < 1e-6` + User ID) + interactive encrypted CRUD suite.

---

## ATS Technical Skills & Keywords

`Privacy-Preserving AI` · `Biometric Security` · `Applied Cryptography` · `AES-128-CBC / Fernet` · `HMAC-SHA256` · `Convolutional Autoencoder` · `MTCNN Face Detection` · `PyTorch` · `TensorFlow / Keras` · `OpenCV` · `Encrypted Database CRUD` · `Dual-Factor Authentication` · `GDPR Data Minimization` · `Code Debugging & Audit` · `Python` · `Edge Security Prototype`

---

### Presentation Contents (12 Slides)
1. Executive Project Overview & Key Metrics
2. Problem Statement & Engineering Motivation
3. Project Objectives, Outputs & Industry Applications
4. Dataset Architecture & Preprocessing Pipeline
5. Proposed End-to-End System Architecture & Data Flow
6. Model Architecture & Algorithmic Working Principle
7. Explainable Architectural & Baseline Comparison Matrix
8. Hardware Components, Software Stack & ATS Skills Matrix
9. Implementation, Hyperparameters & Deployment Methodology
10. Experimental Results & Empirical Performance Evaluation
11. Engineering Challenges, Solutions & Antony's Individual Contributions
12. Conclusion, Production Roadmap & Q&A
