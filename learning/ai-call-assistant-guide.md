# Production Architecture: AI Call Receptionist (Vapi + n8n)

This document contains the production-grade **n8n workflow** and credential setups for an automated AI call handling and booking system.

---

## 1. System Architecture

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Vapi as Vapi (Voice AI)
    participant n8n as n8n (Local Docker)
    participant DB as Supabase (CRM / Bookings)
    participant WhatsApp as Twilio/WABA (SMS/WhatsApp)
    participant Email as Gmail / SMTP

    Customer->>Vapi: Inbound Call / Outbound Trigger
    Vapi->>Customer: Conversational AI Greeting
    
    Note over Customer, Vapi: During Call (Function Calling)
    Customer->>Vapi: "Do you have any openings this Friday?"
    Vapi->>n8n: HTTP POST (Webhook: check_availability)
    n8n->>DB: Query open slots
    DB-->>n8n: Available slots list
    n8n-->>Vapi: Return slots as JSON
    Vapi->>Customer: "Yes, we have 2:00 PM and 4:00 PM open."

    Customer->>Vapi: "Let's book 2:00 PM. My name is Alex."
    Vapi->>n8n: HTTP POST (Webhook: create_booking)
    n8n->>DB: Insert booking & customer record
    DB-->>n8n: Success Response
    n8n-->>Vapi: Confirm booking success
    Vapi->>Customer: "Perfect, Alex! You are booked for 2:00 PM."

    Note over Customer, Vapi: Post-Call Actions (Async)
    Customer->>Vapi: Call Ends
    Vapi->>n8n: HTTP POST (Webhook: call_ended with Transcript & Summary)
    n8n->>DB: Update CRM Lead Status & log transcript
    n8n->>WhatsApp: Send booking confirmation & calendar link
    n8n->>Email: Notify Business Owner of new booking + summary
```

---

## 2. Step-by-Step Credential Configuration

To run this automation, you must configure credentials for **four key systems** in n8n.

### A. Supabase Credentials (CRM & Booking Database)
Used to fetch open slots, insert bookings, and log caller details.

1. **In Supabase:**
   * Go to **Project Settings** > **API**.
   * Copy the **Project URL**.
   * Copy the **service_role** API key (needed for secure backend-only operations) or **anon** key.
2. **In n8n:**
   * Go to **Credentials** > **Add Credential** > search **Supabase**.
   * Select **Supabase API**.
   * Paste the **Host** (your Project URL, e.g., `https://xxxx.supabase.co`).
   * Paste the **API Key** (the service_role key).
   * Save and label it `Supabase - Production`.

---

### B. Vapi Webhook Verification (Security)
To ensure only your Vapi account can call your local n8n webhooks.

1. **In Vapi:**
   * Go to **Dashboard** > **Account** > **Webhooks**.
   * Notice your **Secret Token** (or set a custom random string).
2. **In n8n:**
   * When setting up the incoming Webhook nodes, we will use a **Header Auth** or simple **Query Parameter** check using this secret to block unauthorized requests.

---

### C. Twilio Credentials (WhatsApp / SMS Follow-up)
Used to send a booking confirmation WhatsApp/SMS to the customer after the call ends.

1. **In Twilio:**
   * Go to your **Twilio Console Dashboard**.
   * Copy your **Account SID** and **Auth Token**.
   * Ensure you have a WhatsApp-enabled sender (or a regular SMS phone number).
2. **In n8n:**
   * Go to **Credentials** > **Add Credential** > search **Twilio**.
   * Paste the **Account SID** and **Auth Token**.
   * Save and label it `Twilio - WhatsApp`.

---

### D. SMTP / Gmail Credentials (Owner Notifications)
Used to email the business owner a summary and transcript of the call.

1. **In Google Account (for Gmail):**
   * If using OAuth2, search for **Gmail** in n8n credentials and follow the OAuth screen consent.
   * *Alternative (Recommended for fast local testing)*: Set up **SMTP** using standard email provider details:
     * **Host**: `smtp.gmail.com`
     * **Port**: `465` (SSL) or `587` (TLS)
     * **User**: Your email address.
     * **Password**: A generated **App Password** from your Google Account settings (do NOT use your main password).
2. **In n8n:**
   * Go to **Credentials** > **Add Credential** > search **SMTP**.
   * Input the Host, Port, Email, and App Password.
   * Save and label it `SMTP - Gmail`.

---

## 3. The n8n Workflow JSON

Copy the entire JSON block below, go to your **n8n canvas**, press `Ctrl + V` (or `Cmd + V`), and paste it directly. It will auto-generate all the nodes and routing!

```json
{
  "name": "Framework AI - AI Call Assistant (Vapi + Supabase + Twilio)",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "vapi-call-ended",
        "options": {}
      },
      "id": "e4f8d55a-e7c6-4e5a-8b8b-cc7e4367c0f1",
      "name": "Vapi - Call Ended Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1.1,
      "position": [
        380,
        420
      ],
      "webhookId": "vapi-call-ended"
    },
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "vapi-tool-call",
        "options": {}
      },
      "id": "f516a5d4-4bb5-4a6c-9c3f-ee72f77e6822",
      "name": "Vapi - Tool Call Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1.1,
      "position": [
        380,
        140
      ],
      "webhookId": "vapi-tool-call"
    },
    {
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{$json.body.message.toolCalls[0].function.name}}",
              "value2": "check_availability"
            }
          ]
        }
      },
      "id": "90da0a47-c0e8-4663-8a06-b5eb48842e2b",
      "name": "Route Tool Call",
      "type": "n8n-nodes-base.if",
      "typeVersion": 1,
      "position": [
        600,
        140
      ]
    },
    {
      "parameters": {
        "operation": "getAll",
        "table": "bookings_availability",
        "limit": 5,
        "filters": {
          "conditions": [
            {
              "key": "is_booked",
              "operator": "equal",
              "value": "false"
            }
          ]
        }
      },
      "id": "6701bb1b-cb18-47ad-9d26-613d9a0d8a55",
      "name": "Supabase - Check Slots",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        840,
        80
      ],
      "credentials": {
        "supabaseApi": {
          "id": "<credential-id>",
          "field": "supabaseApi"
        }
      }
    },
    {
      "parameters": {
        "table": "bookings",
        "dataToSend": "defineBelow",
        "fieldsToSend": {
          "properties": [
            {
              "column": "customer_name",
              "value": "={{$json.body.message.toolCalls[0].function.arguments.name}}"
            },
            {
              "column": "customer_phone",
              "value": "={{$json.body.message.customer.number}}"
            },
            {
              "column": "booking_time",
              "value": "={{$json.body.message.toolCalls[0].function.arguments.dateTime}}"
            }
          ]
        }
      },
      "id": "595fbb5c-1c2a-43de-9d11-c91823db2e81",
      "name": "Supabase - Create Booking",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        840,
        220
      ],
      "credentials": {
        "supabaseApi": {
          "id": "<credential-id>",
          "field": "supabaseApi"
        }
      }
    },
    {
      "parameters": {
        "options": {
          "responseCode": 200
        },
        "responseBody": "={\n  \"results\": [\n    {\n      \"toolCallId\": \"{{$node[\"Vapi - Tool Call Webhook\"].json.body.message.toolCalls[0].id}}\",\n      \"result\": \"Available slots: \" + $json.map(item => item.slot_time).join(', ')\n    }\n  ]\n}"
      },
      "id": "224ad0c1-db9b-4e14-ad2f-d89759c23577",
      "name": "Respond - Availability",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [
        1100,
        80
      ]
    },
    {
      "parameters": {
        "options": {
          "responseCode": 200
        },
        "responseBody": "={\n  \"results\": [\n    {\n      \"toolCallId\": \"{{$node[\"Vapi - Tool Call Webhook\"].json.body.message.toolCalls[0].id}}\",\n      \"result\": \"Booking confirmed successfully!\"\n    }\n  ]\n}"
      },
      "id": "fb58aa7b-bb66-41e9-9ef9-73e4b77f2878",
      "name": "Respond - Confirm Booking",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [
        1100,
        220
      ]
    },
    {
      "parameters": {
        "table": "call_logs",
        "dataToSend": "defineBelow",
        "fieldsToSend": {
          "properties": [
            {
              "column": "call_id",
              "value": "={{$json.body.message.call.id}}"
            },
            {
              "column": "summary",
              "value": "={{$json.body.message.analysis.summary}}"
            },
            {
              "column": "transcript",
              "value": "={{$json.body.message.transcript}}"
            },
            {
              "column": "duration",
              "value": "={{$json.body.message.duration}}"
            },
            {
              "column": "recording_url",
              "value": "={{$json.body.message.recordingUrl}}"
            }
          ]
        }
      },
      "id": "d741cb3a-531e-450f-a7e8-bb6b55e8c105",
      "name": "Supabase - Log Call",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [
        600,
        420
      ],
      "credentials": {
        "supabaseApi": {
          "id": "<credential-id>",
          "field": "supabaseApi"
        }
      }
    },
    {
      "parameters": {
        "sendTo": "={{$node[\"Vapi - Call Ended Webhook\"].json.body.message.customer.number}}",
        "message": "=Hi {{$node[\"Vapi - Call Ended Webhook\"].json.body.message.analysis.structuredData.name || 'there'}}, thank you for speaking with our AI assistant today! \n\nHere is your call summary: \n\"{{$node[\"Vapi - Call Ended Webhook\"].json.body.message.analysis.summary}}\"\n\nIf you booked an appointment, we look forward to seeing you. If you have any further questions, just reply to this message!"
      },
      "id": "ca1d0d97-de9e-4db9-8b09-cf8a4c1483ee",
      "name": "Twilio - WhatsApp Follow-up",
      "type": "n8n-nodes-base.twilio",
      "typeVersion": 1,
      "position": [
        840,
        420
      ],
      "credentials": {
        "twilioApi": {
          "id": "<credential-id>",
          "field": "twilioApi"
        }
      }
    },
    {
      "parameters": {
        "fromEmail": "agency-alerts@frameworkai.co",
        "toEmail": "owner@frameworkai.co",
        "subject": "=New AI Call Log - {{$node[\"Vapi - Call Ended Webhook\"].json.body.message.customer.number}}",
        "html": "=<h3>Call Summary</h3>\n<p><strong>Caller:</strong> {{$node[\"Vapi - Call Ended Webhook\"].json.body.message.customer.number}}</p>\n<p><strong>Duration:</strong> {{$node[\"Vapi - Call Ended Webhook\"].json.body.message.duration}} seconds</p>\n<p><strong>Summary:</strong> {{$node[\"Vapi - Call Ended Webhook\"].json.body.message.analysis.summary}}</p>\n<br/>\n<h3>Full Transcript</h3>\n<blockquote style=\"background: #f9f9f9; padding: 10px; border-left: 5px solid #ccc;\">\n  {{$node[\"Vapi - Call Ended Webhook\"].json.body.message.transcript.replace(/\\n/g, '<br/>')}}\n</blockquote>\n<br/>\n<p><a href=\"{{$node[\"Vapi - Call Ended Webhook\"].json.body.message.recordingUrl}}\">Listen to Recording</a></p>"
      },
      "id": "b3e34b9d-4be9-4b68-80f3-a1c1d8fb45a3",
      "name": "SMTP - Notify Owner",
      "type": "n8n-nodes-base.email",
      "typeVersion": 1,
      "position": [
        1070,
        420
      ],
      "credentials": {
        "smtp": {
          "id": "<credential-id>",
          "field": "smtp"
        }
      }
    }
  ],
  "connections": {
    "Vapi - Tool Call Webhook": {
      "main": [
        [
          {
            "node": "Route Tool Call",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Route Tool Call": {
      "main": [
        [
          {
            "node": "Supabase - Check Slots",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Supabase - Create Booking",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase - Check Slots": {
      "main": [
        [
          {
            "node": "Respond - Availability",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase - Create Booking": {
      "main": [
        [
          {
            "node": "Respond - Confirm Booking",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Vapi - Call Ended Webhook": {
      "main": [
        [
          {
            "node": "Supabase - Log Call",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Supabase - Log Call": {
      "main": [
        [
          {
            "node": "Twilio - WhatsApp Follow-up",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Twilio - WhatsApp Follow-up": {
      "main": [
        [
          {
            "node": "SMTP - Notify Owner",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {},
  "versionId": "f901a1c9-7ef6-4f4d-ad5a-8b8b0934098b",
  "meta": {
    "templateCreds": {
      "supabaseApi": "Supabase - Production",
      "twilioApi": "Twilio - WhatsApp",
      "smtp": "SMTP - Gmail"
    }
  }
}
```

---

## 4. How to Bind Vapi to your Local n8n Webhook

Because your n8n runs locally, Vapi (in the cloud) cannot access `http://localhost:5678` directly. You need a tunnel (e.g., **ngrok** or **Cloudflare Tunnels**) to expose your local instance to the web.

### Step 1: Tunnel Local n8n
If you do not have a tunnel running, you can expose your local port `5678` using `ngrok`:
```bash
ngrok http 5678
```
This gives you a public URL like `https://abcdef123.ngrok-free.app`.

### Step 2: Configure n8n Webhook URLs
In n8n, click on the **Vapi - Tool Call Webhook** node. You will see:
* **Production URL**: `https://abcdef123.ngrok-free.app/webhook/vapi-tool-call`
* **Test URL**: `https://abcdef123.ngrok-free.app/webhook-test/vapi-tool-call`

### Step 3: Register Functions in Vapi
In the **Vapi Dashboard** > **Assistants** > **Functions**, define the two tools so the LLM knows how to trigger them:

#### 1. `check_availability` Tool Schema
* **Name**: `check_availability`
* **Description**: Checks for available open appointment slots.
* **Server URL**: `https://abcdef123.ngrok-free.app/webhook/vapi-tool-call` (or your test URL when designing)

#### 2. `create_booking` Tool Schema
* **Name**: `create_booking`
* **Description**: Books a specific date and time for the user.
* **Server URL**: `https://abcdef123.ngrok-free.app/webhook/vapi-tool-call`
* **Parameters** (JSON Schema):
  ```json
  {
    "type": "object",
    "properties": {
      "name": { "type": "string", "description": "The customer's full name" },
      "dateTime": { "type": "string", "description": "The ISO timestamp representing the desired booking time" }
    },
    "required": ["name", "dateTime"]
  }
  ```

### Step 4: Register Post-Call Webhook
In the **Vapi Dashboard** > **Account** > **Webhooks**:
* Add your call-ended webhook URL: `https://abcdef123.ngrok-free.app/webhook/vapi-call-ended`.
* This will automatically send a full log of every call (recording, transcript, duration, summary) the moment the user hangs up!
