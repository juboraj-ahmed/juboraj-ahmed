# Hi, I'm Juboraj Ahmed 👋

I’m a Computer Science graduate from **BRAC University** interested in trustworthy AI, multimodal learning, and healthcare applications. My research asks how AI systems behave when evidence is incomplete, conflicting, or misleading and how to evaluate those failures before they affect decisions.

## Research interests

- Trustworthy and interpretable AI
- Medical vision-language models
- LLM security and prompt injection
- Federated and privacy-preserving learning
- Model robustness, uncertainty, and evaluation

## Current research

### Trustworthy vision-language models for medical image understanding

I’m studying how medical vision-language models respond when accompanying text contradicts evidence in an image. By holding the image and question fixed while changing the text, I aim to distinguish existing visual errors from errors introduced by misleading claims.

I’m also interested in whether evidence of disagreement can help identify answers that should be referred for human review. This work involves controlled evaluation, visual grounding, failure analysis, and methods for improving reliability at inference time.

### Intra-Module Subspace Coherence

*Ongoing research on a geometric defense against composite prompt poisoning in federated LoRA.*

This project examines how combined poisoning strategies affect federated parameter-efficient fine-tuning and how their effects might be detected or reduced.

## Previous research

### JASAL — Federated learning for remote patient monitoring

My undergraduate thesis explored privacy-preserving anomaly detection across distributed healthcare settings. We evaluated the system using **32,796 synthetic patient records generated with Synthea and distributed across 10 simulated hospital sites**.

The work combined federated learning, an autoencoder, differential privacy, secure aggregation, uncertainty estimation, and adaptive alert thresholds. I focused in part on making alerts more interpretable by identifying which physiological measurements contributed to an anomaly.

[Read the thesis](https://dspace.bracu.ac.bd/items/46a93453-3ae0-4d88-911d-53d23720cee6)

### Patient-specific alert thresholds for early sepsis monitoring

In a retrospective study of **40,336 intensive care patients**, I helped evaluate an empirical Bayes approach to patient-specific alert thresholds. We held the prediction model fixed to study how changing the alert rule affected detected cases, false positives, and overall utility.

The manuscript has been **submitted to the *Journal of Medical Systems***.

## Selected projects

### 🛡️ PromptPoisonLab

An experimental framework for studying prompt-poisoning attacks and robustness in language-model systems. It includes attack generation, prompt mutation, semantic deduplication, and evaluation workflows.

### 🔐 Prompt Injection Playground

A testbed for examining prompt-injection vulnerabilities in LLM applications through automated evaluation and analysis of failure cases.

### 🏥 MediTrack

A Django-based healthcare risk assessment application that integrates a machine-learning model with a user-facing platform.

## Technical toolkit

**Languages:** Python · C++ · Java · JavaScript · SQL  
**Machine learning:** PyTorch · TensorFlow · scikit-learn · NumPy · pandas  
**Tools and development:** Git · Docker · Linux · Jupyter · Django · Flask

## What I’m working toward

I want to develop reproducible evaluations that show **when an AI system changes its answer, what evidence drove that change, and when a person should review the result**. Medical AI is my current focus, and I’m interested in the same questions wherever systems must reconcile competing sources of evidence.

I’m open to research collaborations in trustworthy AI, medical AI, multimodal evaluation, federated learning, and LLM security.
