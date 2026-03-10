# � FinSight AI: Automated Compliance & Due Diligence

**Next-Generation Covenant Monitoring & Financial Document Extraction**

FinSight AI is an advanced algorithmic agent designed to autonomously monitor financial covenants, extract critical data points from complex financial documents, and provide real-time alerts for compliance breaches.

## 🚀 Overview

Tracking covenant compliance across dynamic data rooms is traditionally a manual, error-prone, and time-consuming process. FinSight AI automates this workflow by seamlessly integrating with your data room, processing documents on the fly, and keeping you informed of any potential risks.

### ✨ Key Capabilities

*   **Intelligent Extraction:** Leverages state-of-the-art vision models (LandingAI DPT-2) to accurately pull covenant terms and unstructured data from PDFs, scanned images, and financial tables.
*   **Real-Time Monitoring:** Utilizes the Pathway framework to continuously watch for new or modified files in your data room, ensuring instant data processing.
*   **Automated Breach Detection:** Calculates leverage ratios, interest coverage, and liquidity metrics on-the-fly, immediately identifying and flagging compliance breaches.
*   **Dynamic Reporting:** Auto-generates living memos (in Markdown and HTML) and dispatches automated email alerts when critical thresholds are crossed.
*   **Conversational Insights:** Features a natural language chatbot interface, allowing users to query covenant status and financial metrics conversationally.

## �️ System Architecture

FinSight AI employs an event-driven, real-time architecture:

1.  **Data Ingestion:** Continuously monitors the target data room (PDFs, JSON, CSVs, Images).
2.  **Vision & Extraction Engine:** Processes incoming documents using LandingAI to extract text, tables, and specific financial clauses.
3.  **Compliance Engine:** Cross-references extracted financial metrics against covenant limits.
4.  **Output & Alerting Layer:** Generates memos, updates the Q&A knowledge base, and sends breach notifications.

## 💻 Tech Stack

*   **Core Systems:** Python, Pathway (Live Data Monitoring), LandingAI ADE DPT-2 (Vision & Extraction)
*   **Document Processing:** PyPDF2, pdf2image, Pillow
*   **Infrastructure & API:** FastAPI, Uvicorn, Watchdog

## ⚙️ Getting Started

### Prerequisites

*   Python 3.10 or higher
*   LandingAI API Key

### Installation

1.  **Clone the repository and set up a virtual environment:**
    ```bash
    git clone https://github.com/your-username/FinSight_Copilot.git
    cd FinSight_Copilot
    python3 -m venv venv
    source venv/bin/activate
    ```

2.  **Install the required dependencies:**
    ```bash
    pip install pandas beautifulsoup4 lxml requests PyPDF2 pillow pdf2image watchdog python-dotenv landingai_ade fastapi uvicorn
    ```

3.  **Configure your environment variables:**
    Create a `.env` file in the root directory:
    ```env
    LANDING_AI_API_KEY=your_landingai_api_key
    LOCAL_DATA_PATH=./covenant-copilot/data
    
    # Optional: Email Alert Configuration
    SMTP_SERVER=smtp.gmail.com
    SMTP_PORT=587
    EMAIL_FROM=alerts@yourdomain.com
    EMAIL_PASSWORD=your_smtp_password
    ALERT_RECIPIENTS=team@yourdomain.com
    ```

## � Usage Guide

### Full Pipeline Execution

To run the complete extraction, compliance check, and report generation pipeline:
```bash
python hackathon_copilot.py
```

### Continuous File Monitoring

To start the Pathway real-time monitor that listens for file changes in the data room:
```bash
python pathway_monitor.py
```

### Start API Server

To launch the FastAPI backend for programmatic access:
```bash
cd covenant-copilot/apps/api
uvicorn main:app --reload --port 8000
```

## � License

This project is licensed under the MIT License.
