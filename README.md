# Microbiome-Neuro-Predictor
**A Multi-Tier Clinical Inference Engine for Gut-Brain Axis Analysis**

## Overview
This repository contains a two-tier diagnostic pipeline designed to infer neurodegenerative risk profiles from gut microbiome sequencing data. The system bridges deterministic machine learning with generative clinical reasoning to provide actionable dietary interventions.

## Technical Architecture

### Tier 1: Inference Layer (Scikit-Learn)
* **Engine:** Random Forest Ensemble Classifier.
* **Data Strategy:** Gaussian Distribution Synthesis. Developed a synthetic cohort of 5,000 records to model bacterial variance based on established clinical markers for Parkinson’s, Alzheimer’s, and MS.
* **Logic:** The model interprets 6 specific bacterial phyla/genera counts to generate a "Confidiome Score" (probability) and calculates Biological vs. Microbiome age divergence.

### Tier 2: Interpretation Layer (Gemini 2.5 Flash)
* **Protocol:** Grounded RAG (Retrieval-Augmented Generation).
* **Workflow:** Structured JSON outputs from the Tier 1 model are piped into a grounded LLM instance. This ensures the output is strictly bounded by the ML findings, preventing hallucinations in clinical suggestions.
* **Output:** Generates a targeted 3-part dietary protocol and evaluates the necessity of specific psychobiotic strains (e.g., PS128).

## Deployment & Files
* `clinicalClassifier.ipynb`: The end-to-end pipeline (Data synthesis, model training, and diagnostic terminal).
* `student_brain.pkl`: Serialized Random Forest model weights.
* `model_metadata.pkl`: Pickled dictionary containing feature indices and versioning.
* `clinical_knowledge.csv`: The underlying rule-set grounding the inference logic.

## Environment & Security
* **Key Management:** Utilizes `google.colab.userdata` for API authentication.
* **Prerequisites:** 1. Store your API key in the Colab Secret vault as `Advisor_API_Key`.
    2. Ensure `clinical_knowledge.csv` is present in the working directory before initializing the `Prediction Engine`.

## Implementation Example
The `GLOBAL NEURO-GUT DIAGNOSTIC TERMINAL` at the bottom of the notebook acts as the primary entry point for patient analysis. 

| Feature | Specification |
| :--- | :--- |
| **Primary Detection** | Parkinson's Disease |
| **Confidence Level** | 82.0% |
| **Protocol** | High-Fiber / Polyphenol-Rich / PS128 Optimized |

---
*Status: MVP / Hackathon Release. Logic benchmarked against HMP & MicrobiomeHD reference sets.*
