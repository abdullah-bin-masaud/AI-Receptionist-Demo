# Product walkthrough

The product has three sides: the **customer** chats, the **business** works in its dashboard, and the **platform admin** manages all businesses. The two businesses shown here are fictional and use sample data. Phone numbers and visitor IDs are blurred.

## 1. Customer side

### Clinic

A greeting opens with the two main choices: a doctor or a blood test. Buttons make common choices quick, and patients can also type their question at any time.

| Doctor consultation | Blood test | Asking for a person |
|:---:|:---:|:---:|
| <img src="../assets/screenshots/chat-clinic-doctor.png" width="270" alt="Doctor booking chat"> | <img src="../assets/screenshots/chat-clinic-blood-test.png" width="270" alt="Blood test booking chat"> | <img src="../assets/screenshots/chat-clinic-handoff.png" width="270" alt="Patient asks for a person"> |
| Choose a specialist, a day and a time | Price, available days, then booking | The chat is passed to staff |

One patient can book both in the same conversation. Here the blood test is placed after the consultation, and each booking gets its own reference.

<img src="../assets/screenshots/chat-clinic-two-bookings.png" width="300" alt="Two bookings in one Roman Urdu chat">

The same clinic on Telegram:

<img src="../assets/screenshots/telegram-clinic.png" width="420" alt="Shifa Clinic on Telegram, with fee and free times of the heart specialist">

### Restaurant

| Menu | Deal and order | Status updates |
|:---:|:---:|:---:|
| <img src="../assets/screenshots/chat-restaurant-menu.png" width="270" alt="Menu sections and pizza prices"> | <img src="../assets/screenshots/chat-restaurant-order.png" width="270" alt="Deal ordered for delivery"> | <img src="../assets/screenshots/chat-restaurant-updates.png" width="270" alt="Order confirmed, out for delivery and delivered"> |
| Sections, sizes and prices | Read back, confirmed, saved | Confirmed, on the way, delivered |

## 2. Business side

Every business has its own dashboard. The pages change with the type of business: a clinic sees bookings, doctors and tests; a restaurant sees orders and menu.

### Clinic dashboard

**Overview.** Conversations, bookings, chats resolved without staff, and reply time.

![Clinic overview](../assets/screenshots/clinic-overview.png)

**Chats.** Every conversation in one inbox. Labels show who is answering: the AI or staff.

![Clinic chats](../assets/screenshots/clinic-chats.png)

**Staff takeover.** Staff can reply in any chat. The AI stays silent until the chat is given back.

![Staff replying in a chat](../assets/screenshots/clinic-chat-staff.png)

**"Why?" view.** Shows the tools, the model and the time behind each AI reply. In this example two models from the chain worked on the same booking.

![Tools, model and time of a reply](../assets/screenshots/clinic-chat-trace.png)

**Bookings.** A weekly calendar of bookings made in chat. Staff add phone and walk-in bookings on the same page.

![Booking calendar](../assets/screenshots/clinic-bookings.png)

**Doctors.** Specialities and the problems each doctor treats. The receptionist uses these profiles to suggest the right doctor.

![Doctors](../assets/screenshots/clinic-doctors.png)

**Tests.** Prices and preparation notes.

![Blood tests](../assets/screenshots/clinic-tests.png)

**Knowledge.** The business uploads its FAQs and policies, and can test what the AI finds for a question.

![Knowledge files](../assets/screenshots/clinic-knowledge.png)

### Restaurant dashboard

**Overview.** The same summary for a restaurant, with orders in place of bookings.

![Restaurant overview](../assets/screenshots/restaurant-overview.png)

**Orders.** Items, total and address of each order. One button moves the order to its next status and informs the customer.

![Order board](../assets/screenshots/restaurant-orders.png)

**Chats.** The complete conversation behind each order.

![Restaurant chats](../assets/screenshots/restaurant-chats.png)

**Menu.** Prices, sizes and deals. Items can be edited one by one or imported from a CSV file.

![Menu](../assets/screenshots/restaurant-menu.png)

## 3. Admin side

**Businesses.** Plan, usage, model cost and delivery errors of every business. Accounts can be opened or suspended here.

![Admin console](../assets/screenshots/admin-businesses.png)

**New business.** Choosing a type sets up the matching pages and tools: health, education, food or shop.

![Create a business](../assets/screenshots/admin-new.png)

---

Next: [Architecture](architecture.md) · [Problems and solutions](problems-and-solutions.md) · [Home](../README.md)
