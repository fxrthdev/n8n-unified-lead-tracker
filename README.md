# Unified Lead Intake & Tracker

An **n8n** workflow that receives leads from web forms and social DMs/emails, normalizes the data, validates emails, keeps one row per email in **Google Sheets**, and sends alerts to **Discord** (easily swappable for **Slack** or another webhook destination).

## How It Works
1. **Webhook Triggers:** Receives incoming JSON payloads via `POST /webhook/lead-intake` or `POST /webhook/lead-social`.
2. **Normalize Lead:** Maps different field names (`name` / `full_name`, `email` / `sender_email`, `message` / `body`, etc.) into one consistent format, trims whitespace, lowercases emails, and adds an ISO timestamp.
3. **Email Validation:** Checks if the email is valid. Invalid emails immediately return `400 Bad Request`.
4. **Save or Merge Returning Leads (`Google Sheets`):**
   - **New email:** Adds a new row with `status: New` and `lead_count: 1`.
   - **Existing email:** Updates the matching row instead of creating a duplicate, bumping `lead_count`, setting `status: Returning`, updating `last_seen_at`, and appending a timestamped line to `notes`.
5. **Discord Alert & Response:** Sends a Discord embed notification (or swap the **`Send Discord Alert`** node for a **Slack** node/webhook) and returns `200 OK` JSON.

## Google Sheets Setup
Create a sheet tab named **`Leads`** with these headers in Row 1:

`full_name` | `email` | `phone` | `source` | `status` | `lead_count` | `first_seen_at` | `last_seen_at` | `notes`

## Setup
1. **Open n8n:**
   - **n8n Cloud:** Log in to your workspace URL (e.g., `https://<your-workspace>.app.n8n.cloud`).
   - **Self-Hosted (Docker):** Run n8n with persistent storage and open `http://localhost:5678`:
     ```bash
     docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
     ```
2. Import **`Unified Lead Intake & Tracker.json`**.
3. Connect your **Google Sheets OAuth2** credential, select your spreadsheet in the **Google Sheets** nodes, and add your **Discord webhook URL** in **Send Discord Alert** (or swap it for Slack).
4. Save and activate the workflow.

## Example Test Request
Replace `<your-n8n-url>` with your n8n Cloud URL or `http://localhost:5678`:
```bash
curl -X POST <your-n8n-url>/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "phone": "+15550192834",
    "source": "web_form",
    "message": "Initial website inquiry"
  }'
```
## Swapping Discord for Another Notification App
The rest of the workflow stays unchanged: only replace the **`Send Discord Alert`** node:
1. Delete the **`Send Discord Alert`** node.
2. Add your preferred notification node (e.g., **Slack**, **Telegram**, **Gmail/SMTP**, **Microsoft Teams**, or an **HTTP Request** node with an incoming webhook URL) in its place.
3. Connect the **`Create New Lead`** and **`Update Returning Lead`** outputs into your new node, and connect its output to **`Respond 200 OK`**.
4. Map the normalized fields (`full_name`, `email`, `status`, `lead_count`, `source`, `notes`) into your message template.
   
## Connecting Real Lead Sources (Production)
Because `localhost:5678` is only reachable on your machine, expose n8n publicly before connecting live tools:
- **Testing / Demos:** Use a tunnel like **ngrok** or **Cloudflare Tunnel** to get a temporary HTTPS URL.
- **Production:** Host n8n on **n8n Cloud** or a VPS with HTTPS, then replace `http://localhost:5678` with your live domain.

Once live, paste the webhook URLs into your tools:
- **Web Forms (Tally, Typeform, Webflow, Calendly, etc.):** Send a `POST` request to `https://<your-n8n-domain>/webhook/lead-intake`.
- **Social DMs / Email Parsers (ManyChat, Meta Webhooks, etc.):** Send a `POST` request to `https://<your-n8n-domain>/webhook/lead-social`.

## Screenshots

### Workflow Canvas
![Workflow Canvas](assets/workflow-canvas.png)

### Google Sheets Output
![Google Sheets Output](assets/google-sheets-output.png)

### Discord Notification
![Discord Notification](assets/discord-alert.png)
