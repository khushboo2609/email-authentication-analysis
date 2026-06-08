# Email Authentication Analysis Using Network Traffic

## Overview

This project analyzes email authentication traffic from PCAP (Packet Capture) files and extracts authentication-related information from email protocols such as SMTP, POP3, and IMAP. The system processes captured network packets, identifies authentication mechanisms, extracts credentials and protocol features, and prepares data for machine learning based security analysis.

The project demonstrates concepts of network security, email authentication, packet analysis, feature engineering, and cybersecurity monitoring.

---

## Features

- PCAP file analysis using Scapy
- SMTP, POP3, and IMAP protocol detection
- Email address extraction
- Authentication data extraction
- Base64 credential decoding
- Session reconstruction
- Feature engineering for machine learning
- Excel report generation
- Network traffic analysis
- Security monitoring and authentication analysis

---

## Technologies Used

- Python
- Scapy
- Pandas
- NumPy
- Scikit-learn
- TensorFlow
- OpenPyXL
- Network Security
- Machine Learning

---

## Supported Protocols

- SMTP
- SMTPS
- POP3
- POP3S
- IMAP
- IMAPS

---

## Project Workflow

1. Load PCAP file
2. Extract email traffic packets
3. Identify email protocols
4. Reconstruct communication sessions
5. Extract authentication information
6. Decode encoded credentials
7. Generate structured dataset
8. Perform feature engineering
9. Prepare data for machine learning analysis
10. Export results to Excel

---

## Key Features Extracted

- Source IP Address
- Destination IP Address
- Protocol Type
- Email Address
- Username
- Authentication Method
- Session Information
- Password Characteristics
- Network Behavior Features

---

## Project Structure

```text
Email-Authentication-Analysis/
│
├── email_authentication.py
├── README.md
├── requirements.txt
├── sample_pcap/
├── output/
└── screenshots/
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/email-authentication-analysis.git
```

### Navigate to Project Directory

```bash
cd email-authentication-analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Project

```bash
python email_authentication.py
```

---

## Applications

- Email Security Analysis
- Network Traffic Monitoring
- Authentication Monitoring
- Cybersecurity Research
- Intrusion Detection Systems
- Security Auditing
- Packet Analysis

---

## Results

- Successfully extracts authentication-related data from email traffic.
- Detects email communication protocols.
- Generates structured datasets for security analysis.
- Supports machine learning based feature preparation.
- Provides insights into authentication mechanisms.

---

## Future Enhancements

- Real-time packet monitoring
- Phishing detection module
- Email anomaly detection
- Deep Learning based threat analysis
- Dashboard for visualization
- Automated threat reporting

---

Note: Large dataset and trained model files were excluded due to GitHub size limitations.

## Author

Khushboo Kumari

B.Tech CSE | M.tech AI & DS with Cyber security
