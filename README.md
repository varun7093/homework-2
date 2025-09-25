# Homework 2 – Natural Language Processing (CS5760)

## 👤 Student Info
- **Name:** *[varun Chandra nancharla - 700766839]*  
- **Course:** CS5760 – Natural Language Processing  
- **Semester:** Fall 2025  


## 📌 Overview
This repository contains solutions and code for **Homework 2** in CS5760: Natural Language Processing (Fall 2025).  
It covers Naïve Bayes classification, smoothing, harms of classification, evaluation metrics, bigram language models, and backoff.

---

## 📝 Questions Covered
1. **Bayes Rule Applied to Text**  
   - Explanation of P(c), P(d|c), P(c|d).  
   - Why P(d) can be ignored in classification.  

2. **Add-1 Smoothing**  
   - Denominator calculation.  
   - Word probability for seen and unseen words.  

3. **Document Classification Example**  
   - Compute probability scores for *“predictable no fun”*.  
   - Decide class assignment.  

4. **Harms of Classification**  
   - Representational harm (Kiritchenko & Mohammad, 2018).  
   - Risk of censorship (Dixon et al., 2018; Oliva et al., 2021).  
   - Why classifiers perform worse on AAE/Indian English.  

5. **Evaluation Metrics from a Confusion Matrix**  
   - Per-class precision & recall.  
   - Macro vs Micro-averaging.  
   - Python implementation to compute results.  

6. **Bigram Probabilities & Zero-Probability Problem**  
   - Sentence probabilities with MLE.  
   - Handling unseen words with Laplace smoothing.  

7. **Backoff Model**  
   - Trigram → bigram backoff computation.  
   - Explanation of necessity.  

8. **Programming: Bigram Language Model**  
   - Python program to:  
     - Compute unigram & bigram counts.  
     - Estimate bigram probabilities (MLE).  
     - Calculate sentence probabilities.  
     - Compare *“I love NLP”* vs *“I love deep learning”*.  
Outputs:
- Unigram & bigram counts  
- Bigram probabilities  
- Sentence probability & perplexity for both test sentences  
- Which sentence is preferred  

### 2. Evaluation Metrics (Q5)
```bash
python metrics_confusion_matrix.py
```
Outputs:
- Precision & recall per class (Cat, Dog, Rabbit)  
- Macro & micro averaged precision/recall  

---

## ✅ Notes
- Code is **commented** for clarity.  
- Add-1 smoothing is implemented where required.  
- All probabilities and metrics are shown step by step.  

---
