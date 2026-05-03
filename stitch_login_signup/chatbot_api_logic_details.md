# Chatbot API Specification: BANTCinfirm Platform

## 1. Overview
The BANTCinfirm Chatbot engine is a stateful orchestration layer that sits between the WhatsApp Meta API and the tenant's knowledge base. It uses a combination of structured flow logic (for compliance and routing) and LLM-driven intent recognition.

---

## 2. Core API Endpoints

### `POST /api/v1/chatbot/webhook`
**Purpose:** Entry point for all incoming WhatsApp messages via Meta Webhooks.
**Logic:**
1. **Verification:** Validate the `X-Hub-Signature` to ensure the request is from Meta.
2. **Tenant Resolution:** Map the `waba_id` (WhatsApp Business Account ID) to an `org_id` in the Supabase `organizations` table.
3. **Session Management:** Check for an active session in the `sessions` table for the incoming `sender_id`.
    - If no session exists, initialize a new state.
    - If a session exists, retrieve the current `node_id` in the flow.

### `POST /api/v1/chatbot/process-intent`
**Purpose:** Internal service to classify user input.
**Logic:**
1. **Sanitization:** Strip PII (Personally Identifiable Information) according to the BANTC compliance engine.
2. **Classification:** Route the message to an LLM provider (e.g., OpenAI/Anthropic) to determine `intent_tag` (e.g., `#billing_query`, `#support_request`, `#opt_out`).
3. **Confidence Scoring:** If `confidence_score < 0.85`, the system triggers the "Fallback Node" or escalates to a live agent.

---

## 3. Data Schema: Chatbot Logic

### `chatbot_flows`
- `id`: uuid
- `org_id`: uuid
- `name`: text
- `is_active`: boolean
- `nodes`: jsonb (Stores the visual graph: triggers, messages, and branching logic)

### `chatbot_sessions`
- `id`: uuid
- `contact_id`: uuid
- `current_node`: text
- `context_variables`: jsonb (Stores user data like name, order ID, or preferences gathered during the chat)
- `last_activity`: timestamp

---

## 4. AI Deflection & Human-in-the-Loop (HITL)

### Deflection Logic
- If `intent == #human_agent`, the API calls `PUT /api/v1/messages/{id}/status` with `assignment = "agent_pending"`.
- This triggers a real-time notification to the **Agent Console** ({{DATA:SCREEN:SCREEN_10}}).

### Sentiment Analysis
- Every message processed by the Chatbot API is passed through a sentiment scoring middleware.
- **Scores:** 0.0 (Negative) to 1.0 (Positive).
- **Threshold:** If sentiment drops below 0.3 across 3 consecutive messages, the bot automatically initiates a "Warm Handoff" to a Senior Support Lead.

---

## 5. Compliance Guard Integration
Before sending any automated response, the API verifies:
1. **Opt-in Status:** The recipient must have a `true` value for `marketing_opt_in` in the `contacts` table.
2. **24-Hour Window:** Checks if the last user message was within 24 hours (Meta's Standard Messaging Window).
3. **Template Validation:** For outbound notifications, the `template_id` must have a `status == "APPROVED"` in the `meta_templates` table.

---

## 6. Webhook Response Payload (Example)
```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{contact_phone}}",
  "type": "template",
  "template": {
    "name": "issue_resolved_survey",
    "language": { "code": "en_US" },
    "components": [
      {
        "type": "body",
        "parameters": [ { "type": "text", "text": "{{agent_name}}" } ]
      }
    ]
  }
}
```