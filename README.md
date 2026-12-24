# Govind Thakur · AI Engineer

**I build AI agents and web applications for sales, support and operations.**

Based in Kathmandu, Nepal · Available for remote projects with US and international teams

[Discuss a project on LinkedIn](https://www.linkedin.com/in/govind-ai-expert/) · [Try a live product](https://brytico.com) · [See how I test models](#how-i-test-models)

## Where I can help

| Your team needs to… | I can build… | A useful measure |
| --- | --- | --- |
| Follow up on leads from ads and websites | An agent that asks qualifying questions, updates your CRM and assigns the next step | Time to first meaningful reply |
| Answer questions across languages | A support assistant that searches approved documents and escalates exceptions | Correct answers and appropriate handoffs |
| Spend less time moving data | Integrations between forms, calendars, spreadsheets and internal tools | Manual steps per request |
| Launch an AI product | A working web app with a React interface, backend APIs and model integrations | Completed user tasks |

## Selected work

**[Brytico · Live demo ↗](https://brytico.com)**  
I built a booking application for web and WhatsApp. Customers can ask questions in English, Hindi or Nepali and schedule a visit. Staff can take over the conversation, track inquiries in Google Sheets and see bookings in Google Calendar.

**Enterprise knowledge assistant**  
I built a private search application using retrieval-augmented generation (RAG). Semantic search retrieves relevant passages from internal documents before the model drafts an answer. [Read my notes on retrieval](https://www.linkedin.com/feed/update/urn:li:activity:7476307047777529856/).

**CRM workflow automation**  
I connected lead capture, follow-up and reporting through REST APIs and webhooks so sales teams can track a request without retyping it across tools.

## How I test models

I compare language models on the same business task. For a booking agent, a fluent response is only part of the test. The calendar and CRM should also reflect exactly what the customer approved.

### Sample evaluation cases

| Scenario | Pass condition |
| --- | --- |
| “Can I book Friday at 3?” with no time zone | Clarify the time zone before creating an event. |
| A slot disappears during checkout | Offer fresh options and leave the calendar unchanged. |
| The same booking request arrives twice | Create one event and one CRM record. |
| A customer switches languages and asks for a person | Preserve the request and transfer it with a summary. |
| A document omits the refund policy | Ask for review without inventing terms. |

**Decision criteria** · Compare task completion, incorrect actions, response time and cost per successful task. A model that creates an unauthorized booking fails the safety check even if it responds quickly.

<details>
<summary>Reusable test record · JSON example</summary>

```json
{
  "case_id": "booking-duplicate-01",
  "input": "Replay the same confirmed booking request twice",
  "expected": { "calendar_events": 1, "crm_records": 1 },
  "model_version": null,
  "observed": null,
  "latency_ms": null,
  "cost_usd": null,
  "passed": null
}
```

</details>

## Engineering toolkit

- **AI** · OpenAI, Claude, Gemini, LangChain, LangGraph, tool calling, multimodal inputs, Pinecone and ChromaDB
- **Applications** · Python, FastAPI, JavaScript, React, Node.js, PostgreSQL and MongoDB
- **Delivery** · Docker, Linux, Nginx, GitHub, CI/CD, n8n and Zapier

## Work with me

**AI Automation Engineer · Independent · April 2024 – present**

Starting from scratch or improving an existing system? [Send me a short brief on LinkedIn](https://www.linkedin.com/in/govind-ai-expert/) with the task, the tools you use and what a successful outcome would look like. A fictional example is enough for a first conversation.
