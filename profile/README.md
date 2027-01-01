# Kola

**Kola is an AI voice agent for Nigerian customer service.** It calls customers and answers their calls in
Nigerian English, Pidgin, Yoruba, Igbo and Hausa: order updates, payment follow-ups, appointment reminders,
bank safety checks and everyday questions. Businesses choose their outbound calling days and times
within 8am to 8pm Lagos time.

Built by **KOLAPPTECH LTD** (RC 9945011), Nigeria.

| Product | For | Website |
|---|---|---|
| **Kola for Banks** | A sandbox where banks and fintechs can try customer calls and staff handovers | [kolapp.tech](https://kolapp.tech) |
| **Kola for Business** | Shops, schools and services: orders, payments, bookings and customer care, set up without code | [business.kolapp.tech](https://business.kolapp.tech) |
| **Kola Voices** | Developers: our own Nigerian voices and speech recognition, by API | [voices.kolapp.tech](https://voices.kolapp.tech) |

All three share one Kola account and one voice engine. The business or bank supplies the order status or balance.
If details are missing, the assistant should refer the question to staff.

## How it works

```mermaid
flowchart LR
  business[A business or bank] -->|sets what Kola may say| kola[Kola]
  kola <-->|calls and answers| customer([Customer])
  kola -->|call outcome and next step| business
```

1. A business sets up what Kola is for, what it knows and when it may call.
2. Kola calls a customer, or answers their call, in the language they speak.
3. It uses the information the business approved and flags requests that need a person.
4. The business sees the outcome and can review any available transcript and follow-up.

Our code is private. To work with us, start at [kolapp.tech](https://kolapp.tech).
