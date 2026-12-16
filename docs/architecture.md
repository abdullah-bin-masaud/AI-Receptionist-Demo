# Architecture

## 1. End-to-end architecture

![End-to-end architecture](../assets/diagrams/system-architecture.svg)

| Part | Responsibility |
|---|---|
| **Channels** | Each chat platform has a small adapter that turns its messages into one common format. The rest of the system does not depend on the platform. |
| **API layer** | Accepts messages, checks where they came from, drops duplicates and answers immediately. It also serves the dashboard. |
| **Queue** | Redis holds the work, so a busy moment makes replies slower instead of losing messages. |
| **Workers** | Run the AI agent, save the reply, then send it. One customer's messages are handled in order. |
| **AI models** | If a model is slow, unavailable or at its limit, the next one in the chain answers. |
| **Data** | PostgreSQL keeps all business records. pgvector finds the right FAQ by meaning, not only by matching words. |
| **Automation** | n8n runs scheduled jobs, such as reminders and daily summaries, through the API. |

## 2. AI agent architecture

![AI agent architecture](../assets/diagrams/ai-agent.svg)

The language model understands the customer and decides the next step. It has no direct access to the database.

1. **Prepare.** Detect the language, load the conversation and the business's services.
2. **Decide.** The model answers or asks for a tool, such as checking free times.
3. **Act.** The tool checks the request, reads or changes the data, and returns the result.
4. **Check.** Prices, dates, times and booking references in the reply are compared with the sources. A reply that fails is written again. If it fails again, staff are asked to help.
5. **Send.** The reply is saved and then delivered.

**Rules that matter are in code, not in the prompt:** totals, double bookings, order confirmation and access between businesses.

## 3. Booking and order workflow

![Booking and order workflow](../assets/diagrams/workflow.svg)

Nothing is recorded as an order until the customer has seen the details and confirmed them. The reference in the chat is the same one staff see in the dashboard.

## 4. Security and privacy

- Each business can read only its own data.
- Login uses hashed passwords, signed tokens and two-factor authentication.
- Channel access tokens are encrypted in the database.
- Customers see a privacy notice in the first reply and can ask for their data to be deleted.
- Important admin actions are kept in an audit log.

---

Next: [Problems and solutions](problems-and-solutions.md) · [Product walkthrough](product-walkthrough.md) · [Home](../README.md)
