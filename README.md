
# Bajanbot: Conversational AI Order Automation Engine

Bajanbot is an enterprise-grade, stateful AI automation backend designed to streamline customer order management for high-volume retail and food service environments in the Caribbean. 

Unlike rigid, flowchart-based chatbots, Bajanbot utilizes an Advanced Large Language Model (LLM) processing layer that understands local Caribbean dialects, handles fluid, multi-turn conversational patterns, and dynamically extracts unstructured data into structural payloads. Once complete, data is injected directly into a centralized Google Sheets database with zero human intervention.

## Core Features

* **Dialect-Aware NLU:** Natively interprets local Bajan and Caribbean colloquialisms, slang, and formatting (e.g., automatically recognizing "drop it by me" as a delivery request).
* **Stateful Memory Management:** Utilizes a continuous multi-turn chat session history to naturally track and extract data fields out of sequence without breaking context.
* **Opportunistic Data Extraction:** Monitors the stream and locks down order validation through an internal tag-trigger framework only when all mandatory variables are confirmed.
* **Direct Cloud Integration:** Built-in server-to-sheet data streaming via the Google Sheets API using secure, encrypted machine credentials.

---

## Technical Prerequisites

Before deploying the engine, ensure your local development environment has Python 3.10+ installed along with the required core libraries:

```bash
pip install google-genai gspread google-auth

```
## Setup & Deployment Guide
To get this engine running properly on your machine, follow this three-step pipeline:
### 1. Configure the Google Cloud Service Account
To allow the script to write data directly to your spreadsheet securely without using a standard browser login, you must provision an API passport:
 1. Go to the Google Cloud Console.
 2. Create a new project named Bajanbot-Engine.
 3. Navigate to the **API Library** and enable both the **Google Sheets API** and the **Google Drive API**.
 4. Go to **APIs & Services > Credentials** and select **Create Credentials > Service Account**.
 5. Once created, click on the service account email, navigate to the **Keys** tab, select **Add Key > Create New Key**, and choose **JSON**.
 6. Download the key file, rename it to exactly credentials.json, and move it directly into your root project directory.
### 2. Secure and Authorize Your Spreadsheet
 1. Open your target Google Sheet in your browser.
 2. Open your downloaded credentials.json file, look for the field named "client_email", and copy that value.
 3. Click the blue **Share** button on your Google Sheet, paste that service account email, set its access role to **Editor**, and save.
### 3. Initialize the Project Code
 1. Open bajanbot.py and modify the spreadsheet connection line to match the exact name of your spreadsheet:
   ```python
   sheet = client.open("Your Exact Spreadsheet Name Here").sheet1
   
   ```
 2. Ensure you have your Gemini API key exposed in your system environment variables:
   ```bash
   export GEMINI_API_KEY="your-api-key-here"
   
   ```
 3. Boot up the engine directly through your terminal:
   ```bash
   python bajanbot.py
   
   ```
## Security Warning
> [!WARNING]
> **CRITICAL: NEVER upload your credentials.json file to GitHub.**
> This file contains a private, cryptographic key to your Google Cloud infrastructure. If a malicious bot scrapes this key, they can exploit your Google Cloud account, access private data, or corrupt your cloud databases.
> Always ensure your .gitignore file includes a rule explicitly blocking credentials.json from ever entering your public repository.
> 
```

```
