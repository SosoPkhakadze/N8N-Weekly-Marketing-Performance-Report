# N8N---Weekly-Marketing-Performance-Report

# AI-Powered Marketing Performance Automator

![n8n](https://img.shields.io/badge/n8n-1A1A1A?logo=n8n.io&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=google-sheets&logoColor=white)
![Google Docs](https://img.shields.io/badge/Google_Docs-4285F4?logo=google-docs&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?logo=slack&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

An automated n8n workflow designed to streamline weekly marketing reporting. This system fetches campaign data from Google Sheets, uses the OpenAI API for intelligent analysis and summarization, and distributes comprehensive reports to Google Docs and Slack.

This project demonstrates a practical, end-to-end business automation solution, showcasing skills in data integration, AI-powered analysis, prompt engineering, and multi-channel communication.

---

## ✨ Key Features

*   **🗓️ Automated Weekly Execution:** The workflow runs on a set schedule (e.g., every Monday at 9 AM), ensuring timely and consistent reporting without manual intervention.
*   **🤖 AI-Powered Analysis:** Leverages GPT-4 to generate a human-like summary, identify key trends, and provide actionable recommendations based on performance data (CTR, CPA, etc.).
*   **📄 Multi-Channel Reporting:**
    *   **Google Docs:** Creates a detailed, well-formatted document with a full data table, AI summary, and recommendations.
    *   **Slack:** Sends a concise, scannable summary with key metrics and a link to the full report, perfect for team updates.
*   **⚙️ Rule-Based Data Processing:** Uses custom JavaScript to calculate totals, identify the top-performing campaign, and flag underperforming campaigns based on predefined thresholds.
*   **🚨 Robust Error Handling:** Includes a check to verify if data was successfully fetched from Google Sheets. If not, it sends a failure notification to Slack instead of proceeding.

---

##  Workflow Visualization

Below is a high-level overview of the n8n workflow structure.

<img width="919" height="275" alt="Automated Weekly Marketing Performance Report" src="https://github.com/user-attachments/assets/1f0e0419-c422-45ad-8b9a-d2f7e5e7042b" />

---

## 🚀 How It Works: The Workflow Explained

1.  **Schedule Trigger:** Kicks off the entire workflow once a week.
2.  **Fetch Data (Google Sheets):** Retrieves the raw campaign performance data from a specified Google Sheet.
3.  **Data Validation (If Node):** Checks if any data was returned from the Sheet. If the sheet is empty, the workflow branches to the error path.
4.  **Process & Analyze (Code Node):**
    *   Calculates aggregate metrics (total clicks, conversions, cost).
    *   Identifies the top-performing campaign based on conversions.
    *   Flags underperforming campaigns based on CTR (<1%) and CPA (>$50) thresholds.
    *   Assigns a "Performance Status" to each campaign.
5.  **Build AI Prompt (Code Node):** Dynamically constructs a detailed, structured prompt for the OpenAI API, including all the processed data and instructions for a JSON output.
6.  **Generate Insights (OpenAI Node):** Sends the prompt to GPT-4 Turbo, which returns a JSON object containing a detailed summary, actionable recommendations, and a brief Slack message.
7.  **Parse AI Output (Code Node):** Safely parses the JSON response from OpenAI, extracting the different text components for the next steps.
8.  **Create Report (Google Docs):**
    *   Creates a new Google Doc with a title for the current week.
    *   A subsequent Code node formats all the data into a tab-separated string, which Google Docs automatically converts into a table.
    *   The final Google Docs node updates the document with the formatted table and the AI-generated summary and recommendations.
9.  **Notify Team (Slack):**
    *   **Success Path:** Sends a formatted message to a Slack channel with the brief AI summary, key stats, and a link to the full Google Doc report.
    *   **Failure Path:** If the initial data fetch failed, it sends a simple error alert to the same Slack channel.

---

## 🛠️ Tech Stack & APIs

*   **Automation Platform:** n8n
*   **AI & Language Model:** OpenAI API (GPT-4 Turbo)
*   **Data Source:** Google Sheets API
*   **Reporting:** Google Docs API
*   **Notifications:** Slack API
*   **Custom Logic:** JavaScript (within n8n Code nodes)

---

## 🔧 Setup & Usage

To use this workflow in your own n8n instance:

1.  **Prerequisites:**
    *   An active n8n instance (cloud or self-hosted).
    *   API access and credentials for Google (Sheets & Docs), OpenAI, and Slack.

2.  **Import Workflow:**
    *   Download the `workflow.json` file from this repository.
    *   In your n8n canvas, choose "Import from File" and select the JSON file.

3.  **Configure Credentials:**
    *   Create new credentials in n8n for:
        *   Google (OAuth2)
        *   OpenAI
        *   Slack
    *   Assign these credentials to the corresponding nodes in the workflow (Google Sheets, Google Docs, OpenAI, Slack).

4.  **Configure Nodes:**
    *   **Google Sheets Node:** Update the *Sheet ID* and *Sheet Name* to point to your data source.
    *   **Slack Nodes:** Update the *Channel ID* to your desired Slack channel.

5.  **Activate Workflow:**
    *   Save and activate the workflow. It will now run automatically based on the schedule defined in the "Schedule Trigger" node.

### Required Google Sheet Data Structure

The workflow expects the Google Sheet to have the following columns:

| Column Header   | Data Type | Example     |
| --------------- | --------- | ----------- |
| `campaign_name` | String    | "Summer Sale 2024" |
| `clicks`        | Number    | 1250        |
| `impressions`   | Number    | 85000       |
| `conversions`   | Number    | 55          |
| `cost`          | Number    | 2100.50     |
| `ctr_%`         | Number    | 1.47        |
| `cpa_$`         | Number    | 38.19       |


---

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for more details.
