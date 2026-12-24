![Govind Thakur, AI Engineer — AI agents for sales and support teams](./github-cover.png)

**Kathmandu, Nepal** &nbsp; · &nbsp; Available for remote projects with US and international teams

I build AI products from the first prototype through deployment. I also improve existing systems when leads go unanswered, support teams repeat the same work, or a model performs well in demos but struggles with real customers.

[**Discuss a project ↗**](https://www.linkedin.com/in/govind-ai-expert/) &nbsp; · &nbsp; [Try a live demo](https://brytico.com) &nbsp; · &nbsp; [Model evaluation](#model-evaluation)

## Selected work

### [Brytico ↗](https://brytico.com) · Multilingual booking

A customer asks about a service in Hindi, switches to English and books an appointment. I built the web and WhatsApp experience, connected Google Calendar and Google Sheets, and gave staff a way to take over the conversation.

### Knowledge assistant · Internal search

I built a search application that retrieves relevant passages from private documents before a language model drafts an answer. The retrieval layer uses semantic search with Pinecone and ChromaDB. [How retrieval works ↗](https://www.linkedin.com/feed/update/urn:li:activity:7476307047777529856/)

### CRM automation · Lead follow-up

I connected web forms, sales workflows and reporting through APIs and webhooks. A new inquiry can reach the right rep with the customer’s preferences and a summary, without anyone retyping the conversation.

## Model evaluation

**Would you trust an agent to change your calendar?** I compare models on the same tasks and check what actually changed in the connected tools. I look at correctness first, then response time and cost per completed task.

<details>
<summary><strong>Explore five sample tests for a booking agent</strong></summary>

| Customer scenario | Expected behavior |
| --- | --- |
| Friday at 3, time zone unknown | Ask for the time zone before booking. |
| Slot taken during checkout | Offer available alternatives without creating an event. |
| A confirmation arrives twice | Create exactly one event and one CRM record. |
| The customer changes languages and requests a person | Transfer the conversation with a summary. |
| The refund policy is missing | Request review without inventing terms. |

These examples define pass conditions. A valid run also records the model version, actual tool actions, latency and cost.

</details>

## Engineering toolkit

**AI** &nbsp; OpenAI, Claude, Gemini, LangGraph, RAG, tool calling and multimodal inputs  
**Web** &nbsp; Python, FastAPI, JavaScript, React, Node.js, PostgreSQL and MongoDB  
**Operations** &nbsp; Docker, Linux, Nginx, CI/CD, n8n and Zapier

---

**Have a project in mind?** [Send me the workflow you want to improve](https://www.linkedin.com/in/govind-ai-expert/) and what a successful outcome would look like.
