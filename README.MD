# 🧠 Reinforcement Learning: Ads Optimization

This repository contains implementations of two **Reinforcement Learning algorithms** — **Upper Confidence Bound (UCB)** and **Thompson Sampling** — applied to a dataset of **car advertisements**.  
The objective is to maximize the total reward (clicks on ads) by selecting the most effective ad based on user interactions.

---

## 🎯 Project Overview

Imagine showing different car ads to users and wanting to **learn over time** which ad performs best — without testing them all equally.  
This problem is known as the **Multi-Armed Bandit problem**, where each “arm” (ad) has an unknown probability of reward (click).

In this project, we compare two classic exploration-exploitation strategies:

1. **UCB (Upper Confidence Bound)**  
2. **Thompson Sampling**

---

## 📊 Dataset

The dataset (`Ads_CTR_Optimisation.csv`) contains simulated ad performance data.  
Each column corresponds to an ad, and each row represents a user click (1) or no click (0).

Example:

| Ad 1 | Ad 2 | Ad 3 | Ad 4 | Ad 5 |
|------|------|------|------|------|
| 1 | 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 1 | 0 |
| ... | ... | ... | ... | ... |

---

## 🔹 1. Upper Confidence Bound (UCB)

The **UCB algorithm** balances exploration and exploitation by selecting ads based on a confidence interval around their average reward.

### 📘 Algorithm Steps
![UCB Algorithm Steps](Images/UCB_Algorithm_Slide.png)

### 🧩 Implementation
Notebook: [`notebooks/UCB_Car_Ads.ipynb`](notebooks/ucb.ipynb)

### 📈 Example Result
![UCB Rewards](results/output0.png)

---

## 🔹 2. Thompson Sampling

The **Thompson Sampling algorithm** uses a **Bayesian approach** to sample probabilities from the posterior distribution of rewards.

### 📘 Algorithm Steps
![Thompson Sampling Algorithm Steps](images/Thompson_Sampling_Slide.png)

### 🧩 Implementation
Notebook: [`notebooks/Thompson_Sampling_Car_Ads.ipynb`](notebooks/thompson-sampling.ipynb)

### 📈 Example Result
![Thompson Sampling Rewards](results/output1.png)

---

## ⚙️ Requirements

Install dependencies with:
```bash
pip install -r requirements.txt
