# AI Receptionist

**An AI receptionist that answers customers, books appointments and takes orders, in English, Urdu and Roman Urdu.**

Customers write or send a voice note in the chat app they already use. The receptionist answers from the business's own data, completes the booking or order in the chat, and passes the conversation to staff when a person is needed. The business runs everything from one web dashboard.

| Clinic: booking a doctor | Clinic: doctor and blood test in one chat | Restaurant: ordering a deal |
|:---:|:---:|:---:|
| <img src="assets/screenshots/chat-clinic-doctor.png" width="270" alt="A patient books a skin specialist"> | <img src="assets/screenshots/chat-clinic-two-bookings.png" width="270" alt="A patient books a heart specialist and a CBC test in Roman Urdu"> | <img src="assets/screenshots/chat-restaurant-order.png" width="270" alt="A customer orders a deal for delivery"> |

> Shifa Clinic and Flame & Crust are fictional businesses created for this demo. All names, orders and bookings are sample data.

## Contents

| Page | What it covers |
|---|---|
| [Product walkthrough](docs/product-walkthrough.md) | The customer, business and admin sides, screen by screen |
| [Architecture](docs/architecture.md) | How the system, the AI agent and the workflow are built |
| [Problems and solutions](docs/problems-and-solutions.md) | The engineering problems behind a reliable AI receptionist, and how each one is solved |

## What it does

| For customers | For the business |
|---|---|
| Answers about prices, timings, doctors, tests and menu | All conversations in one inbox |
| Books, moves and cancels appointments | Weekly booking calendar |
| Takes delivery and pickup orders | Order board with status buttons |
| Understands text and voice notes | Takes over any chat with one click |
| Replies in the customer's language | Edits menu, services, doctors and FAQs without code |
| Sends order updates in the same chat | Sees which tools and model produced each AI reply |

## One order, from chat to kitchen

1. The customer picks a deal in the chat and types the address.
2. The receptionist reads back the items, the address and the total, and asks for confirmation.
3. After "yes", the order is saved with a reference, here `JNUUGA`.
4. The order appears on the restaurant's board. Each status change is sent back to the customer.

![Order board of the restaurant](assets/screenshots/restaurant-orders.png)

## Architecture

![End-to-end architecture](assets/diagrams/system-architecture.svg)

A message is accepted quickly, placed in a queue and handled by a worker. The AI agent reads and changes business data only through defined tools, and its reply is checked before it is sent. Details are in [Architecture](docs/architecture.md).

The demo runs on Telegram and website chat. WhatsApp, Instagram and Messenger connectors use the same channel layer.

## Technology

| Layer | Tools |
|---|---|
| AI agent | LangGraph, tool calling |
| Models | Groq and Gemini with automatic fallback, Whisper for voice notes |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Data | PostgreSQL, pgvector |
| Queue and live events | Redis, Taskiq |
| Dashboard | Next.js, TypeScript |
| Automation | n8n |
| Delivery | Docker Compose, Caddy, GitHub Actions |

---

This repository presents the product. The source code is private, and the text, diagrams and screenshots are shared for viewing only.
