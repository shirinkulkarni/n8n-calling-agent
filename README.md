# AI Calling Agent using n8n + Exotel 

An automated voice calling workflow that calls leads, detects interest, and sends a meeting link via SMS — fully built using n8n and Exotel APIs.

This project simulates a real AI cold-calling agent used for lead outreach and appointment booking.

---

##  Overview

Manual cold calling is time-consuming and inconsistent.  
This workflow automates the entire process:

1. Automatically places a call to a lead  
2. Detects whether the lead is interested  
3. Sends a meeting booking link via SMS  
4. Responds with voice messages dynamically  

Built as part of an AI automation portfolio project.

---

##  Workflow Features

- Automated outbound calling via Exotel API
- Voice response handling using webhooks
- Keyword-based intent detection ("yes", "interested", etc.)
- Dynamic voice response using TwiML
- Automatic SMS follow-up with scheduling link
- Fully automated lead outreach flow

---

##  How the Workflow Works

### Step 1 — Trigger
Manual trigger starts the workflow.

### Step 2 — Place Call
Exotel API places an outbound call to a lead.

### Step 3 — Receive Speech Response
Exotel sends speech input to an n8n webhook.

### Step 4 — Detect Interest
Switch node checks for keywords:
- yes
- interested
- ok

### Step 5 — If Interested
• AI voice message confirms interest  
• Meeting link sent via SMS  

### Step 6 — If Not Interested
• Friendly closing voice response  

### Step 7 — Return Voice XML
Webhook returns TwiML response back to Exotel.

---

##  Tech Stack

- n8n (Workflow Automation)
- Exotel Voice API
- Exotel SMS API
- Webhooks
- TwiML Voice Responses

---

## 📂 Workflow Architecture
