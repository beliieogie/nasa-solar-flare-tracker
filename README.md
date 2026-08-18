# ☀️ NASA DONKI Solar Flare Tracker & Routing Automation

An automated data pipeline built in **n8n** that monitors real-time space weather data from NASA's Space Weather Database (**DONKI**). The system analyzes solar activity metrics and dynamically routes notifications based on intensity: high-priority **X-Class flares** are dispatched immediately to your email inbox via **Gmail SMTP**, while minor flare classifications are logged to a **Google Sheet** for historical archiving.

---

## 🚀 Features

* ⏱️ **Automated Querying:** Polls the NASA DONKI API every 30 minutes for space weather entries from the trailing 7 days.
* 🧠 **Conditional Logic Filtering:** Parses incoming scientific string properties (`classType`) to dynamically filter impact levels.
* 📧 **Urgent Alerting (True Branch):** Instantly triggers an email alert using standard secure SMTP channels if an extreme solar storm is flagged.
* 📊 **Silent Data Archiving (False Branch):** Strips complex, deeply nested JSON blocks into clean standardized tracking fields (`ID`, `Class`, `Start time`) and logs them quietly into a Google Spreadsheet layout.

---

## 🏗️ Workflow Architecture

The workflow layout follows a sequential node routing structure:

1. **Schedule Trigger** (Interval set to 30-minute sweeps)
2. **NASA Node** (`donkiSolarFlare` API resource endpoint query)
3. **If Node** (Condition check string operator: `classType` contains `X`)
   * **True Output:** ➔ **Send an Email Node** (Gmail secure SMTP node)
   * **False Output:** ➔ **Edit Fields Node** (Data cleaner) ➔ **Append Row in Sheet Node** (Google Sheets API insertion)

---

## 🛠️ Deployment Instructions

### Prerequisites
To deploy this blueprint on your own automation server instance, ensure you have active credentials for the following services:

1. **NASA API Key:** Sign up for a free developer token [here](https://nasa.gov).
2. **Gmail Secure Connection:** A Google account with **2-Step Verification** activated and a unique 16-character **App Password** mapped for Mail.
3. **Google Developer Workspace:** A Google Cloud Console project configured with the **Google Drive API** and the **Google Sheets API** toggled **ON**, along with configured web client OAuth redirect values.

### Installation
1. Copy the raw layout code inside the `solar-flare-tracker.json` file from this repository.
2. Open your local **n8n** platform automation board canvas workspace.
3. Use your workspace window keyboard commands **`Ctrl + V`** (Windows/Linux) or **`Cmd + V`** (macOS) to cleanly paste the template block elements into your system canvas interface.

---

## ⚙️ Required Node Adjustments

After deploying the node graph blocks on your canvas, adjust these settings before hitting **Publish**:

### 1. Gmail SMTP Authentication Node
* **Host / Server:** `://gmail.com`
* **Port / SSL:** Use port `465` with the SSL/TLS toggle **ON** (or port `587` with the toggle **OFF** for STARTTLS).
* **Credentials:** Insert your full standard email account string and paste your secure Google App Password code string.

### 2. Google Sheets Output Node
* Change the dropdown connection format structure parameter from **From List** to **By ID**.
* Paste your target web browser spreadsheet address identifier string into the **Document ID** parameter data box field space.
* Set the target worksheet tab location selection to **By Name** and input `Sheet1` (or your modified custom tab string, e.g., `solarflaretracker`). Ensure your destination table contains these exact column text headings in Row 1: `ID`, `Class`, and `Start time`.

---

## 📄 License

This open-source automation blueprint template project architecture is licensed under the MIT License. Feel free to fork, expand, or adjust tracking data fields for alternative monitoring frameworks.
