
# AML Monitoring System

A Python script to flag suspicious financial transactions for Anti-Money Laundering (AML) compliance.

### Features
- **Amount-based flags**: HIGH_VALUE (≥ $10,000), SUSPICIOUS_AMOUNT (≥ $50,000)
- **Velocity check**: HIGH_VELOCITY (≥ 5 transactions in 24h)
- **Country risk analysis**: Flags transactions involving high-risk countries (FATF watchlist, sanctions)
- **Suspicious corridors**: Detects high-risk country pairs (e.g., SY→CA, IR→US)
- **Risk scoring**: Outputs LOW / MEDIUM / HIGH / CRITICAL risk levels
- **Safe CSV handling**: Handles None/empty values gracefully

### How to run
1. Make sure Python 3 is installed
2. Place your `transactions.csv` in the same folder
3. Run:
4. 
