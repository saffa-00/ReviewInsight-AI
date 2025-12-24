# ReviewInsight AI

AI-powered restaurant review analysis platform that transforms customer feedback into actionable insights.

## Project Overview

**Team**: Saffa, Abraham  
**Institution**: Beaconhouse International College  
**Duration**: November 2025 - March 2026  
**Course**: Year 1 AI Team Project

## Problem Statement

Restaurant owners receive hundreds of reviews across multiple platforms but lack the time to analyze them effectively.

## Features

- **Sentiment Analysis** – AI-powered sentiment detection using VADER
- **Aspect Extraction** – Identifies food, service, ambiance, price, wait time
- **KPI Calculations** – Quantitative performance metrics
- **Intensity Classifications** – Critical/Moderate/Low impact categorization
- **Visual Dashboards** – Professional charts and graphs
- **Actionable Recommendations** – Specific improvement suggestions

## Technology Stack

- **Language**: Python 3.9+
- **ML/NLP**: VADER Sentiment Analysis
- **Web Framework**: Flask
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib
- **Database**: PostgreSQL (or CSV for MVP)

## Installation

\\\ash
# Clone repository
git clone https://github.com/saffa-00/ReviewInsight-AI.git
cd ReviewInsight-AI

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # For Windows

# Install dependencies
pip install -r requirements.txt
\\\

## Quick Start

1. Run the application:
   \\\ash
   python app.py
   \\\

2. Open browser to: \http://127.0.0.1:5000\

3. Upload a CSV file with restaurant reviews.

4. View instant analysis results!

## Sample Output

\\\
=== REVIEWINSIGHT AI - KPI REPORT ===
Total Reviews: 1,247
Average Sentiment: 0.62 (Positive)

Aspect Analysis:
- Food Quality: 0.78 (Strength)
- Service: -0.42 (CRITICAL)
- Ambiance: 0.66 (Strength)
- Price/Value: 0.32 (Acceptable)

Critical Issues:
- Service Quality – Immediate action required
\\\

## Development Guide

### Team

| Member   | Role                          | Responsibilities                     |
|----------|-------------------------------|--------------------------------------|
| Abraham  | NLP Specialist & Visualization | VADER sentiment analysis, charts, dashboard |
| Saffa    | Backend & Aspect Extraction   | Flask app, database, aspect extraction, documentation |

### Project Timeline

- **Sprint 1–2**: Foundation & Core NLP (Nov–Dec 2025)
- **Sprint 3–4**: KPI & Recommendations (Dec–Jan)
- **Sprint 5–6**: Web App Development (Jan–Feb 2026)
- **Sprint 7–8**: Testing & Presentation (Feb–Mar 2026)

## Contributing

This is an academic project for Year 1 AI students. For major changes, please open an issue first.

## License

MIT License – See \LICENSE\ file for details.

## Acknowledgments

- **Institution**: Beaconhouse International College
- **Course**: Year 1 AI Team Project Challenge
- **Data Sources**: Kaggle restaurant review datasets

## Contact

- **Email**: team@reviewinsight.ai
- **GitHub**: @saffa-00

*If you find this project helpful, please give it a star!*
