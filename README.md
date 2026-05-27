# 🤖 AI-Powered Order Operations (AOO) Engine

An intelligent, fully automated backend workflow built with **n8n** that acts as a 24/7 digital operations assistant for e-commerce brands. This system intercepts incoming customer messages, uses **Google Gemini API** to analyze natural language intent, and dynamically updates a live CRM/Database (Google Sheets) without any human intervention.

## 🚀 The Core Problem Solved
Managing customer support and order modifications manually is incredibly time-consuming and prone to human error. This automation completely eliminates the need for manual data entry by extracting specific customer requests (e.g., "Cancel my order") and updating the exact order status in the backend instantly.

## 🛠️ Tech Stack
* **Workflow Automation:** n8n (Self-hosted)
* **AI & NLP:** Google Gemini Chat Model (via API)
* **Database/CRM:** Google Sheets API
* **Trigger:** Webhook (REST API)

<img width="1909" height="861" alt="perfectProj1" src="https://github.com/user-attachments/assets/6e1a385d-1997-4e6c-bd5f-0ebbf7695abd" />
<img width="1919" height="820" alt="noorzaahGIT" src="https://github.com/user-attachments/assets/e52e73a1-60b5-4eaf-a053-e4326b42dcfa" />



## ⚙️ How It Works
1. **Webhook Trigger:** Listens for incoming HTTP POST requests containing a customer payload (Name, Email, Order ID, Message).
2. **AI Intent Analysis:** The payload is sent to a strictly prompted Google Gemini AI Agent. The AI analyzes the unstructured text, determines the exact intent (e.g., Cancellation, Return, General Query), extracts the reasoning, and outputs a formatted JSON object.
3. **Logic Routing:** A Switch Node acts as a logic gate, routing the data flow based on the exact intent recognized by the AI.
4. **Database Execution:** If routed to a "Cancel" flow, the system pings the Google Sheets API, finds the matching Order ID row, and automatically updates the status to "Cancelled" while logging the AI's parsed notes.

## 📥 How to Use / Installation
1. Download the `AI_Order_Operations_Engine.json` file from this repository.
2. Open your n8n workspace and click **Import from File**.
3. Reconnect your API Credentials:
   * Add your Google Cloud (OAuth2) credentials to the Google Sheets node.
   * Add your Gemini API key to the AI Model node.
4. Replace the placeholder `YOUR_GOOGLE_SHEET_ID_HERE` with your actual Google Sheet Document ID.
5. Activate the workflow and point your frontend forms or server-side tracking directly to the generated Webhook URL!

## 💡 Future Implementations
* Connecting the Webhook directly to live Shopify and WordPress/WooCommerce server-side tracking pipelines.
* Expanding the Switch Node logic to handle Return/Refund requests dynamically.
* Containerizing the n8n environment using Docker for scalable production deployment.
