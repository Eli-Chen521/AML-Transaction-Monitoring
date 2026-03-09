# AML Transaction Monitoring Analysis

## Overview

This project simulates a basic Anti-Money Laundering (AML) transaction monitoring process using transaction data.

The analysis demonstrates how suspicious transaction patterns can be identified and how rule-based monitoring logic can flag potentially risky transactions.

## Objectives

- Explore transaction data characteristics
- Identify potential risk indicators
- Implement rule-based suspicious transaction flagging
- Build a simple risk scoring system

## Dataset

The dataset contains credit card transaction records with fraud labels.

Key variables include:

- Transaction amount
- Transaction time
- Fraud indicator

Note: The dataset focuses on fraud detection rather than full AML case management but can still illustrate core transaction monitoring concepts.

## Methodology

The analysis includes:

1. Data exploration
2. Fraud class imbalance analysis
3. Transaction amount distribution analysis
4. Risk indicator detection
5. Suspicious transaction flagging
6. Rule-based risk scoring

## Key Findings

- Fraudulent transactions represent a very small portion of the dataset.
- Transaction amounts are highly skewed toward smaller values.
- High-value transactions may serve as potential risk indicators.
- A rule-based risk scoring system can help identify transactions requiring further review.

## Tools

Python  
Pandas  
Seaborn  
Matplotlib  

## Project Structure

```
AML-Transaction-Monitoring
│
├ aml_analysis.ipynb
├ README.md
└ dataset link
```