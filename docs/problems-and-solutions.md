# Problems and solutions

A language model can hold a conversation. A receptionist must also be correct: a wrong price, a double booking or a lost order costs the business a customer. These are the main problems met while building the product, and the solution used for each.

| # | Problem | Solution in one line |
|---|---|---|
| 1 | [Invented prices and times](#1-invented-prices-and-times) | Check prices, dates and times against the business's data before sending |
| 2 | [Confirmations without a record](#2-confirmations-without-a-record) | A reference must exist in the database |
| 3 | [Services the AI did not know it had](#3-services-the-ai-did-not-know-it-had) | Give it the full service list on every turn |
| 4 | [Double and overlapping bookings](#4-double-and-overlapping-bookings) | Let the database reject clashes |
| 5 | [Orders placed too early or with wrong details](#5-orders-placed-too-early-or-with-wrong-details) | Read back, confirm, then save |
| 6 | [Mixed languages](#6-mixed-languages) | Detect the language in code and check the reply |
| 7 | [Model limits and outages](#7-model-limits-and-outages) | Use a chain of models |
| 8 | [Duplicate and lost messages](#8-duplicate-and-lost-messages) | Remove duplicates, queue the work, save before sending |
| 9 | [Knowing when to call a person](#9-knowing-when-to-call-a-person) | Clear handoff rules and staff takeover |
| 10 | [Many businesses on one platform](#10-many-businesses-on-one-platform) | Separate every business's data |

## 1. Invented prices and times

**Problem.** A model can write a believable price or time that the business never gave.

**Solution.** Prices, dates and times in a reply are compared with the business's data and the tool results of that conversation. If one has no source, the reply is rejected and written again.

## 2. Confirmations without a record

**Problem.** A model can say "your order is placed" and even make up an order number when nothing was saved.

**Solution.** References are created only by the booking and order tools. A reply that contains a reference without a matching record is blocked, so the customer and the business see the same one.

## 3. Services the AI did not know it had

**Problem.** When the model relied on search alone, it could miss a doctor and tell the patient that the clinic had no such specialist.

**Solution.** The list of doctors, services and menu sections is part of the agent's context on every turn. Search is used for details such as policies and FAQs.

## 4. Double and overlapping bookings

**Problem.** Two patients can ask for the same time at the same moment. One patient can also ask for a consultation and a blood test at the same hour.

**Solution.** A database constraint rejects a second booking for a time that is already full, even when both requests arrive together. A separate check stops one person's bookings from overlapping, and the receptionist offers another time.

## 5. Orders placed too early or with wrong details

**Problem.** Models sometimes save an order before the customer agrees, add up a total incorrectly, or fill in an address the customer did not give.

**Solution.** The order tool calculates the total from the menu. The first call only returns a summary, and the order is saved after the customer confirms in a later message. The delivery address is compared with what the customer typed, and the receptionist asks again if it does not match.

## 6. Mixed languages

**Problem.** Customers move between English, Urdu and Roman Urdu, often in one sentence. Replies could come back in the wrong language or script.

**Solution.** The customer's language is detected in code and given to the model as an instruction. The script of the reply is checked before sending. Short answers such as "ji" or "ok" do not change the language of the chat.

## 7. Model limits and outages

**Problem.** AI providers have request limits and can be slow or unavailable, but customers still expect a reply.

**Solution.** Requests go through a chain of models. When one fails, it rests for a while and the next one answers. Greetings and menu buttons are answered without a model, which makes them fast and saves requests.

## 8. Duplicate and lost messages

**Problem.** Chat platforms can deliver the same message more than once, and a server can stop in the middle of a reply.

**Solution.** Each message has a unique ID, so a repeated delivery is ignored. Work stays in the queue until it is finished. Replies are saved before they are sent, and failed sends are tried again.

## 9. Knowing when to call a person

**Problem.** Complaints, emergencies and unusual requests should not be handled by an AI alone.

**Solution.** These cases open a handoff to staff, and so does any direct request for a person. The chat is marked in the dashboard, staff take over with one click, and the AI stays silent until it is given back.

## 10. Many businesses on one platform

**Problem.** A clinic's patients must never be visible to another business on the same platform.

**Solution.** Every record belongs to one business, and every request is limited to the business of the logged-in user. Automated tests check this separation across the platform.

---

[Product walkthrough](product-walkthrough.md) · [Architecture](architecture.md) · [Home](../README.md)
