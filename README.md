# FinShield - UPI Fraud Detector 🛡️💳
### An AI-Powered UPI Fraud Detection System

> **Detect Fraud. Protect Money. Secure Digital India.**

FinShield is a Machine Learning based system that detects fraudulent UPI transactions in real-time and protects users from online scams, fake payments, and financial fraud.

**Academic Project | B.Tech CSE (AI & ML)**
**Session 2026 - 2027**

---

## 📖 Abstract

UPI has made digital payments in India very fast and easy, but with this growth, UPI frauds like fake QR codes, fake customer care calls, phishing links, and fake payment screenshots are also increasing daily. Many users, especially in small cities and rural areas, lose their money because they cannot identify fraud in time.

FinShield is an AI-powered UPI fraud detection system designed to analyze UPI transactions and identify suspicious patterns before money is lost. It uses Machine Learning to check transaction amount, frequency, location, device, and user behavior to predict whether a transaction is Safe or Fraud.

The system provides a real-time fraud risk score, instant alerts, and a clean dashboard to help users make safe payments.

---

## 🚨 Problem Statement

- UPI frauds are increasing rapidly in India - fake QR, fake links, fake calls, fake offers
- Users cannot differentiate between a real and a fake transaction
- Traditional banking systems detect fraud very late, after money is already lost
- No simple tool for common users to check if a UPI transaction is safe or risky
- Lack of awareness about fraud patterns among students, shopkeepers, and rural users

> Every day, thousands of people lose money due to UPI scams because there is no early warning system.

---

## 💡 Solution

FinShield is a smart fraud detection system that works as a shield between user and fraudster.

1. User enters transaction details
2. AI Model analyzes transaction pattern
3. System gives Fraud Risk Score (Low / Medium / High)
4. If transaction is suspicious, system gives instant alert
5. User can decide to Proceed or Block the transaction

It focuses on **Prevention, not just Detection** - stopping fraud before money is lost.

---

## 🎯 Objectives

1. **Fraud Detection:** Detect fraudulent UPI transactions using Machine Learning
2. **Real-Time Prediction:** Give instant Safe / Fraud result
3. **Risk Scoring:** Provide Fraud Risk Score (0-100) for every transaction
4. **User Awareness:** Educate users about fraud patterns
5. **Data Analysis:** Analyze transaction patterns, amount, time, and frequency
6. **Secure Payments:** Help users make safe and confident UPI payments
7. **Fraud Prevention:** Alert user before fraud happens

---

## ✨ Key Features

### 1. AI Fraud Prediction Engine
- Machine Learning model trained on UPI transaction data
- Predicts Safe or Fraud with high accuracy

### 2. Fraud Risk Score
- Every transaction gets a score from 0 to 100
- **0-30:** Safe (Green)
- **31-70:** Suspicious (Yellow)
- **71-100:** High Risk Fraud (Red)

### 3. Real-Time Dashboard
- Total Transactions, Fraud Detected, Safe Transactions
- Live fraud alerts and transaction history
- Graphical visualization of fraud patterns

### 4. Fraud Pattern Detection
- Detects unusual high amount transactions
- Detects multiple transactions in short time
- Detects unknown device / new location transactions
- Detects late-night suspicious activity

### 5. User-Friendly Interface
- Simple and clean UI, anyone can use
- Enter details and get result in seconds
- Works for students, shopkeepers, and common users

### 6. Transaction History & Reports
- Save all checked transactions
- View past fraud cases and download report

---

## 🔄 Methodology / How It Works

1. **Data Collection:** Collect UPI transaction data - amount, time, sender, receiver, location, device, transaction type
2. **Data Preprocessing:** Clean data, handle missing values, convert categorical data to numerical
3. **Feature Engineering:** Create important features like transaction frequency, amount deviation, time gap, location change
4. **Model Training:** Train Machine Learning models like Logistic Regression, Random Forest, XGBoost
5. **Model Evaluation:** Evaluate using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix
6. **Prediction:** New transaction -> Model predicts -> Risk Score -> Safe / Fraud Result
7. **Alert System:** If fraud, show Red Alert with reason

### System Flow:
