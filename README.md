# 👁️ VisionCare Clinical (VCC)

## Clinical Ophthalmology Screening & Triage Platform

VisionCare Clinical (VCC) is a lightweight, clinically grounded ophthalmology decision-support system designed to assist in **screening, triage, and referral of common eye conditions**.

The platform translates standard ophthalmic examination workflows into a digital tool that can be used by:

* Healthcare workers
* Optometrists
* NGOs
* Primary care settings

> ⚠️ This tool is intended for screening and triage only. It does not provide medical diagnosis.

---

## 🌍 Problem Statement

Avoidable blindness remains a major public health challenge, especially in low-resource settings.

Key issues include:

* Late detection of cataract, glaucoma, and diabetic retinopathy
* Limited access to ophthalmologists
* Lack of structured screening tools at primary care level
* Poor continuity of eye health records

---

## 💡 Solution

VisionCare Clinical provides a **structured, rule-based clinical workflow** that:

* Captures basic ophthalmic findings
* Applies clinical logic based on standard guidelines
* Generates risk scores and referral recommendations
* Stores patient screening data (Vision Passport concept)

---

## 🧩 Core Features

### 👁️ Structured Eye Examination

* Visual acuity (distance/near)
* Pinhole assessment
* Symptom capture (blur, glare, pain)
* Basic history (age, diabetes, family history)

---

### 🧠 Clinical Decision Support Engine

Implements rule-based logic derived from ophthalmology guidelines.

Examples:

* Visual acuity ↓ + pinhole improvement → refractive error
* Visual acuity ↓ + no improvement → cataract / retinal issue
* Diabetes → diabetic retinopathy screening needed

---

### 📊 Risk Scoring System

Each case is assigned a clinical risk score (0–10):

* 0–3 → Low Risk
* 4–6 → Moderate Risk
* 7–10 → High Risk

---

### 📋 Disease Screening Modules

* Cataract
* Glaucoma (risk-based)
* Diabetic Retinopathy (screening eligibility)
* Refractive Error
* Pediatric Vision / Amblyopia

---

### 🧾 Clinical Report Generation

Outputs:

* Probable condition
* Risk level
* Referral urgency (Routine / Early / Urgent)

---

### 🔗 Vision Passport (Basic EMR)

* Stores patient records
* Tracks screening history
* Enables continuity of care

---

## 🛠️ Tech Stack

* Python
* Streamlit
* SQLite

Optional (future scope):

* TensorFlow / PyTorch (AI integration)
* Firebase / Cloud deployment

---

## ⚙️ System Architecture

User Input → Clinical Logic Engine → Risk Scoring → Output & Report

---

## 📂 Project Structure

```
visioncare-clinical/
│
├── app.py
├── modules/
│   ├── refractive.py
│   ├── cataract.py
│   ├── glaucoma.py
│   ├── dr.py
│   ├── pediatric.py
│
├── engine/
│   ├── decision_engine.py
│   ├── risk_scoring.py
│
├── database/
│   └── patients.db
│
├── reports/
│   └── generator.py
│
├── docs/
│   └── clinical_model.md
│
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```
git clone https://github.com/your-username/visioncare-clinical.git
cd visioncare-clinical
```

### 2. Install dependencies

```
pip install -r requirements.txt
```

### 3. Run the application

```
streamlit run app.py
```

---

## 📊 Sample Use Case

A 62-year-old patient presents with:

* Visual acuity: 6/60
* No improvement with pinhole
* Complaints of glare

Output:

* Cataract Likely
* Risk Score: 8/10
* Recommendation: Surgical referral

---

## 📚 Clinical References

This project is informed by:

* World Health Organization (WHO) – Eye Care Guidelines
* National Programme for Control of Blindness and Visual Impairment (India)
* American Academy of Ophthalmology (AAO)
* Kanski's Clinical Ophthalmology
* Parson's Diseases of the Eye

---

## ⚠️ Disclaimer

This system is a **screening and triage support tool** and should not be used as a substitute for professional medical diagnosis or treatment.

---

## 🔮 Future Scope

* AI-based fundus image analysis
* Integration with hospital systems
* Mobile application deployment
* Public health dashboard integration

---

## 🤝 Contributions

Contributions are welcome. Please open an issue or submit a pull request for improvements.

---

## 📬 Contact

For collaborations or queries, please connect via GitHub.

---
