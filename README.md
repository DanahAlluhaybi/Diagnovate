# Diagnovate

**AI clinical decision support for thyroid nodule assessment.**
Graduation project, B.Sc. Computer Science (AI & Software Engineering), King Abdulaziz University, in collaboration with a cancer center AI research group.

Diagnovate helps physicians assess thyroid nodules by combining **ultrasound images** with **clinical and laboratory data** and turning several models' outputs into one **1–10 malignancy risk score**, with an AI-generated report the doctor can review.

> This repository contains the **web application** (Next.js). The machine learning models are served by a separate backend API.

## The problem

Thyroid nodules are common, and deciding which ones need a biopsy relies on reading ultrasound images and lab results together. Diagnovate gives physicians a second, consistent opinion that looks at both kinds of evidence at once.

## How it works

1. **Ultrasound analysis:** deep learning models (DenseNet-121, EfficientNet-B4, Swin Transformer) classify the nodule image.
2. **Clinical and lab analysis:** gradient-boosted models (CatBoost, XGBoost, Random Forest) score clinical and laboratory values such as TSH.
3. **Fusion:** confidence-based routing and weighted ensemble voting combine the results into a single 1–10 risk score with a recommended action.
4. **Report:** the doctor gets an AI-generated diagnostic report saved to the patient's record.

## Results

- **100% recall** with DenseNet-121 on ultrasound images (no malignant case missed on the test set)
- **97% accuracy** with CatBoost on laboratory data

## Features

- **AI diagnosis:** image-only, lab-only, or combined automatic mode
- **Image enhancement** for ultrasound scans before analysis
- **Patient management** and case history per patient
- **Reports:** generate, search, and review diagnostic reports
- **Security:** role-based access control (doctor / admin), admin approval for new accounts, email and phone verification, two-factor authentication, and automatic logout after inactivity

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Material UI, Tailwind CSS |
| ML models | PyTorch (DenseNet-121, EfficientNet-B4, Swin Transformer), CatBoost, XGBoost, Random Forest |
| Backend & data | REST API, Supabase |
| Deployment | Vercel (frontend), Railway (backend) |

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## My role

I was the **project leader**: I coordinated the team's tasks and milestones, led technical decisions on the model and system design, and owned delivery of the final platform.

## Disclaimer

Diagnovate is an academic research project and is **not** a certified medical device. It is meant to support, not replace, a physician's judgment.
