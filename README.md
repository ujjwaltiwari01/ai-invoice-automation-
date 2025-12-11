# 🤖 AI Invoice Extraction Agent

<div align="center">

![Banner](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=250&section=header&text=AI%20Invoice%20Agent&fontSize=80&animation=fadeIn&fontAlignY=35&desc=Automate%20Your%20Financial%20Workflow%20with%20n8n&descAlignY=55&descAlign=50)

> **Turn your messy invoice images into structured data and organized files automatically!** 🚀

<p align="center">
  <a href="#-features">
    <img src="https://img.shields.io/badge/Features-6-blue?style=for-the-badge&logo=star" alt="Features">
  </a>
  <a href="#%EF%B8%8F-installation--setup">
    <img src="https://img.shields.io/badge/Setup-Guide-green?style=for-the-badge&logo=book" alt="Setup">
  </a>
  <a href="#-troubleshooting">
    <img src="https://img.shields.io/badge/Support-Active-orange?style=for-the-badge&logo=help" alt="Support">
  </a>
</p>

![n8n](https://img.shields.io/badge/n8n-workflow-ff6c37?style=for-the-badge&logo=n8n)
![Telegram](https://img.shields.io/badge/Telegram-Bot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-Storage-4285F4?style=for-the-badge&logo=google-drive&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Intelligence-412991?style=for-the-badge&logo=openai&logoColor=white)
![OCR.space](https://img.shields.io/badge/OCR.space-Text%20Extraction-orange?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [🌟 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🛠️ Architecture & Workflow](#%EF%B8%8F-architecture--workflow)
- [📋 Prerequisites](#-prerequisites)
- [⚙️ Installation & Setup](#%EF%B8%8F-installation--setup)
  - [1. Telegram Bot Setup](#1-telegram-bot-setup)
  - [2. Google Cloud Setup](#2-google-cloud-setup)
  - [3. OCR.space Setup](#3-ocrspace-setup)
  - [4. OpenAI Setup](#4-openai-setup)
  - [5. n8n Configuration](#5-n8n-configuration)
- [🚀 Usage Guide](#-usage-guide)
- [💾 Data Structure & Customization](#-data-structure--customization)
- [🔧 Troubleshooting & FAQ](#-troubleshooting--faq)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🌟 Overview

The **AI Invoice Extraction Agent** is a state-of-the-art, no-code automation workflow built on **n8n**. It acts as your personal finance assistant, living right inside your Telegram messenger. 

Imagine this: You're at a lunch meeting, you pay the bill, and instead of stuffing the receipt in your wallet to be forgotten, you simply snap a photo and send it to your Telegram bot. **Done.**

This workflow kicks into gear, automatically extracting all the crucial details (Invoice Number, Date, Amount, etc.), saving the data to a Google Sheet, archiving the original file to Google Drive, and even replying with a friendly, AI-generated summary.

**Say goodbye to manual data entry and lost receipts!** 👋

---

## ✨ Key Features

<div align="center">

| Feature | Description | Tech Stack |
| :--- | :--- | :--- |
| **📸 Instant OCR** | Instantly converts images into machine-readable text using advanced optical character recognition. | `OCR.space API` |
| **🧠 Intelligent Parsing** | Uses regex and logic to identify specific fields like `Total Amount`, `Due Date`, and `Billing Address` with high precision. | `Javascript` |
| **🗄️ Auto-Database** | Automatically appends structured data to **Google Sheets** for easy tracking, accounting, and visualization. | `Google Sheets` |
| **☁️ Cloud Archiving** | Uploads the original image file to a designated **Google Drive** folder for audit trails and safekeeping. | `Google Drive` |
| **💬 AI Assistant** | Powered by **OpenAI**, the bot understands context and replies with a natural language summary, making interactions feel human. | `OpenAI GPT-4` |
| **📱 Mobile First** | Works entirely within **Telegram**, making it accessible from anywhere, anytime—no new apps to install. | `Telegram API` |

</div>

---

## 🛠️ Architecture & Workflow

Here is a visual deep-dive into how the automation flows from start to finish:

```mermaid
graph TD
    %% Nodes
    Trigger[("📱 Telegram Trigger<br/>(Receive Image)")]
    Download["⬇️ Download File"]
    OCR["🔍 Analyze Image<br/>(OCR.space API)"]
    Parse["💻 Parse Text<br/>(Javascript/Regex)"]
    Sheets[("📊 Update Database<br/>(Google Sheets)")]
    GetFile["🔄 Get File Info"]
    Drive[("☁️ Upload to Drive<br/>(Google Drive)")]
    SetContext["📝 Set Context"]
    Agent["🤖 Invoice Agent<br/>(OpenAI + LangChain)"]
    Reply["💬 Reply to User"]

    %% Connections
    Trigger -->|Image Received| Download
    Download -->|Binary Data| OCR
    OCR -->|Raw Text JSON| Parse
    Parse -->|Structured JSON| Sheets
    Sheets -->|Success| GetFile
    GetFile -->|File Metadata| Drive
    Drive -->|File Link| SetContext
    SetContext -->|Context + Data| Agent
    Agent -->|Generated Summary| Reply

    %% Styling
    style Trigger fill:#2CA5E0,stroke:#fff,stroke-width:2px,color:white
    style Sheets fill:#34A853,stroke:#fff,stroke-width:2px,color:white
    style Drive fill:#4285F4,stroke:#fff,stroke-width:2px,color:white
    style Agent fill:#412991,stroke:#fff,stroke-width:2px,color:white
    style OCR fill:#ff9f43,stroke:#fff,stroke-width:2px,color:white
```

### Step-by-Step Process

1.  **Trigger**: You send an image (invoice) to your Telegram Bot.
2.  **Download**: The workflow downloads the image file from Telegram's servers to the n8n instance.
3.  **OCR Analysis**: The image is sent to the OCR.space API, which returns the raw text found in the document.
4.  **Data Extraction**: A custom code node parses the raw text to find key information (Invoice #, Date, Amount, etc.).
5.  **Database Update**: The extracted data is added as a new row in your Google Sheet.
6.  **File Storage**: The original image is uploaded to a specific folder in your Google Drive.
7.  **AI Processing**: An AI Agent (LangChain) reviews the extracted info and constructs a helpful response.
8.  **Response**: The bot replies to you on Telegram with a summary and a link to the database.

---

## 📋 Prerequisites

Before you begin, ensure you have the following:

-   **n8n Instance**: You need n8n installed and running (Self-hosted or Cloud).
-   **Telegram Account**: To create a bot.
-   **Google Account**: For Sheets and Drive access.
-   **OCR.space API Key**: Free key available [here](https://ocr.space/ocrapi).
-   **OpenAI API Key**: For the AI agent functionality.

---

## ⚙️ Installation & Setup

Follow these detailed steps to get your agent up and running.

### 1. Telegram Bot Setup
1.  Open Telegram and search for **@BotFather**.
2.  Send the command `/newbot`.
3.  Follow the prompts to name your bot and get your **HTTP API Token**.
4.  Save this token; you will need it for n8n credentials.

### 2. Google Cloud Setup
1.  **Google Cloud Console**: Create a new project and enable **Google Sheets API** and **Google Drive API**.
2.  **Credentials**: Create OAuth2 credentials (Client ID and Secret).
    *   *Note: For n8n, you'll need to set the redirect URI to your n8n instance's callback URL.*
3.  **Google Sheet**: Create a new Google Sheet.
    *   Name the first sheet `Sheet1`.
    *   Create the following headers in the first row:
        *   `Invoice Number`
        *   `Date`
        *   `Total Amount ($)`
        *   `Billing Address`
        *   `Due Date`
        *   `Notes`
4.  **Google Drive**: Create a folder named `Invoices` (or whatever you prefer) to store the images.

### 3. OCR.space Setup
1.  Visit [OCR.space](https://ocr.space/ocrapi).
2.  Register for a free API key.
3.  You will receive the key via email.

### 4. OpenAI Setup
1.  Go to [platform.openai.com](https://platform.openai.com/).
2.  Generate a new **API Key**.
3.  Ensure you have credits/billing set up.

### 5. n8n Configuration
1.  **Import Workflow**:
    *   Copy the JSON content of the workflow file.
    *   In n8n, go to **Workflows** > **Import from JSON** and paste the code.
2.  **Configure Credentials**:
    *   **Telegram Trigger**: Create new credentials using your Bot Token.
    *   **Google Sheets**: Connect your Google account using OAuth2.
    *   **Google Drive**: Connect the same Google account.
    *   **OpenAI**: Add your OpenAI API Key.
3.  **Update Node Settings**:
    *   **Update Database Node**: Select your specific Google Sheet and Sheet Name.
    *   **Add Invoice Image to Drive Node**: Select your specific Google Drive folder.
    *   **Analyze Image Node**: In the `Header Parameters`, replace `YOUR API KEY HERE` with your actual OCR.space API key.
4.  **Activate**: Toggle the workflow to **Active**.

---

## 🚀 Usage Guide

Using the agent is incredibly simple:

1.  Open your Telegram app.
2.  Navigate to your new bot.
3.  **Upload a photo** of an invoice or **forward a file** (PDF/Image) to the bot.
4.  Wait a few seconds... ⏳
5.  **Ding!** 🔔 You will receive a reply confirming the data extraction, along with a link to your dashboard.

> **Tip**: Ensure the image is clear and the text is legible for the best OCR results.

---

## 💾 Data Structure & Customization

The system is designed to extract the following fields. You can modify the **Parse Text** node (Javascript) to add more fields if needed.

| Field | Regex Logic | Description |
| :--- | :--- | :--- |
| `Invoice Number` | `Invoice Number:\s*(\S+)` | Captures the ID of the invoice. |
| `Date` | `Date:\s*(\S+)` | Captures the invoice date. |
| `Total Amount` | `Total Amount:\s*([\d,.]+)` | Captures the final total. |
| `Billing Address` | `Billing Address:\s*(.+)` | Captures the address line. |
| `Due Date` | `Due Date:\s*(\S+)` | Captures when payment is due. |
| `Notes` | `Notes:\s*([\s\S]*)` | Captures any additional text/notes. |

### Adding New Fields
To add a new field (e.g., "Tax Amount"):
1.  Open the **Parse Text** node in n8n.
2.  Add a new line to the `parsedData` object:
    ```javascript
    taxAmount: text.match(/Tax:\s*([\d,.]+)/)?.[1],
    ```
3.  Add a new column to your Google Sheet.
4.  Update the **Update Database** node to map the new field.

---

## 🔧 Troubleshooting & FAQ

<details>
<summary><strong>❌ The bot isn't responding!</strong></summary>

*   Check if the workflow is **Active** in n8n.
*   Verify your Telegram credentials are correct.
*   Check the n8n **Executions** tab for any error logs.
</details>

<details>
<summary><strong>❌ OCR is missing data!</strong></summary>

*   The image might be blurry. Try a higher quality image.
*   The regex patterns in the "Parse Text" node might need adjustment to match your specific invoice format.
</details>

<details>
<summary><strong>❌ Google Drive/Sheets errors!</strong></summary>

*   Ensure your OAuth2 credentials haven't expired.
*   Verify that the specific Sheet ID and Folder ID in the nodes match your actual files.
</details>

<details>
<summary><strong>❓ Can I use a different OCR provider?</strong></summary>

*   Yes! You can replace the OCR.space node with Google Cloud Vision, AWS Textract, or any other OCR service supported by n8n.
</details>

---

## 🤝 Contributing

Contributions are welcome! If you have ideas for improvements, feel free to fork this repository and submit a pull request.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
  <p>Made with ❤️ by the <strong>Ai agent bros team</strong></p>
  <p>
    <a href="#">Website</a> •
    <a href="#">Documentation</a> •
    <a href="#">Support</a>
  </p>
</div>
