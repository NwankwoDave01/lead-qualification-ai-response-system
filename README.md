# AI Lead Qualification System

An n8n workflow that receives a lead from a form, checks if it is a good fit, and uses Gemini to write the reply.

**Demo page:** https://nwankwodave01.github.io/lead-qualification-ai-response-system/

## How it works

1. A form sends the lead to an n8n webhook.
2. The workflow cleans the data, including the monthly revenue.
3. The lead must pass two rules: monthly revenue of at least 10,000, and a challenge description longer than 50 characters.
4. Gemini 2.5 Flash writes a personal reply for a qualified lead.
5. If the AI returns nothing, a fallback message is used so the lead still gets an answer.

![Workflow](-%20%E2%96%B6%EF%B8%8F%20Automation%20workflow%20%20-%20n8n.png)

## Run it

1. In n8n, import `Lead-Qualification-AI-System.json.json`.
2. Add your own Gemini credential.
3. Activate the workflow and copy the webhook URL.
4. Send a test lead:

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada","business_type":"Retail","monthly_revenue":"$15,000","biggest_challenge":"We get many enquiries every day but we reply too late and lose the sale."}'
```

## Limits and next steps

- Qualification uses two fixed rules. The AI writes the reply, it does not score the lead yet.
- Next: AI scoring with a reason, saving leads to a database, and a test set of 30 leads to measure accuracy.
