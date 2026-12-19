# ADR-058 — Sending the WhatsApp Queue in One Go: One Tap per Guest, Short Breaks, and the Queue in the App

**Status:** Accepted

**Date:** 2026-12-19

**Domain(s):** Communication (owner: the guided send queue); People (cards and their WhatsApp buttons); Integrations (Business Console settings)

**Amends:** ADR-041 §2 (how a member moves from one guest to the next); ADR-028 §5 (a card's own WhatsApp button)

**Builds on:** ADR-041 (guided WhatsApp from the committee's own phones), ADR-037 (guest messaging; Release B), ADR-038 (the Business Console)

---

# Context

ADR-041 gave committees a **send queue** for WhatsApp: Pamora prepares each guest's message, a member opens WhatsApp on that guest's chat, sends it, comes back and says how it went. The queue is built on the web. In use, three problems remain:

1. **Too many taps per guest.** For each guest the member taps *Open WhatsApp*, taps *Send* in WhatsApp, comes back, taps *Sent*, and waits for the next guest to load before tapping *Open WhatsApp* again: four taps and a wait, 300 times.
2. **The Pamora app has no queue.** ADR-041 §2 promised the same flow "on the web and in the Pamora app", but the app only has a WhatsApp button on each card. Most committees send from their phones, so in practice they send **one card at a time, by hand**, finding each guest themselves and remembering who is done.
3. **A card's own WhatsApp button works outside the queue.** It sends a fixed wording rather than the occasion's template (ADR-037 §4) and records nothing, so the queue can later offer the same guest their card again.

The product owner asked (2026-12-19) for "a button that sends the WhatsApp messages in a queue, one after another, a few minutes apart", and stated that **bulk WhatsApp sending is not acceptable**.

A server cannot send from a person's own WhatsApp. The only tools that do drive WhatsApp Web or the app without a person. ADR-041 §1 already rules them out because they break WhatsApp's terms and get numbers banned. Spacing messages minutes apart does not change that: it is the automation itself that is detected. A **fully automatic** queue with a gap between messages is possible only through Meta's WhatsApp Business Platform, which is ADR-037 Release B.

What *can* be done now is to make the person's part as small as WhatsApp allows: the member taps **Send** in WhatsApp, and Pamora does the rest.

---

# Decision

## 1. "Send to all": one button starts the run

The queue has one button, **Send to all (N waiting)**. It starts a **run**. Pamora opens WhatsApp on the first guest's chat with their message typed in, and the member taps Send.

When the member comes back to Pamora, the screen already shows the next step. **Sent · next guest** is one tap: it records the guest as sent by hand (ADR-041 §5) **and opens WhatsApp on the next guest straight away**. *Skip for now* and *Not on WhatsApp* stay one tap away, as in ADR-041 §2, and also move on to the next guest.

Per guest the member taps **Send** in WhatsApp and **Sent · next guest** in Pamora: two taps, with no searching, no waiting and no losing count. The run shows its progress ("37 of 120 sent") and can be **paused** at any time. The queue keeps its place, so the member, or another member, carries on later where it stopped.

## 2. "Keep going": the app can continue on its own (opt-in)

In the Pamora app, the member may switch on **Keep going**. When they return from WhatsApp, Pamora shows the guest's name with a **3-second countdown**: "Sent to Amina — next: Juma". When the countdown ends, Amina is recorded as sent and WhatsApp opens on Juma. **Stop** ends the countdown and shows *Sent*, *Skip*, *Not on WhatsApp* and *Pause*.

With Keep going the member's only tap is **Send** in WhatsApp. It is still a person sending every message, so it remains within ADR-041 §1. Keep going is **off by default**. Coming back from WhatsApp does not prove the message went, and the member must see the countdown to correct it. It is offered only in the app: web browsers block opening WhatsApp without a tap, so the web always uses the one-tap step in §1.

## 3. Short breaks during long runs

WhatsApp may limit, for a while, a number that sends many similar messages quickly, especially to people who have not saved that number. The run therefore **pauses itself** after a set number of sends in a row and shows a countdown: "Short break — 3:00. WhatsApp may limit numbers that send many messages quickly." When the countdown ends the member taps **Continue**. An urgent member may continue early, after a warning.

The Business Console (ADR-038) sets the pace for the platform:

* `messaging.guided_break_after`: sends in a row before a break (default **50**; `0` turns breaks off).
* `messaging.guided_break_minutes`: the length of the break (default **3**).

There is **no gap between each message**. A person sends every message, so a gap of minutes per guest would only make 300 guests take a whole day, without making anything safer. Breaks reduce the risk of a limit; they cannot remove it, because WhatsApp does not publish its limits. The safest advice stays as ADR-041 §3 gives it: **share a long list between members**, so no one number sends hundreds of messages.

## 4. The queue in the Pamora app

The app gets the full ADR-041 queue. On the occasion's **Cards** tab, a **Send by WhatsApp** panel shows what waits for the member, and its button opens a queue screen that does the following:

* prepares cards, thank-yous and pledge reminders (ADR-041 §2, §8), showing who has no usable number;
* shows the member's share and the shared list, and splits the list between members (ADR-041 §3);
* runs *Send to all*, with *Keep going* and breaks (§1–§3);
* warns during quiet hours (ADR-041 §6).

The API serves the same actions as the web (prepare, share, clear, the next guest, hold, record) under the same permissions. Both use the same service, so a run started on the web can be finished in the app, and the reverse.

## 5. A card's own WhatsApp button goes through the queue

The WhatsApp button on a single card, on the web and in the app, keeps working for sending one card. It now behaves like one step of the queue:

* the message is the **occasion's card template** in the guest's language (ADR-037 §4, ADR-039 §5), the same wording the queue sends, instead of a fixed text;
* the guest is **held** while the member sends (ADR-041 §3), and a member who finds someone else sending to that guest is told so;
* on return Pamora asks **Did it go?** (*Sent* / *Not now* / *Not on WhatsApp*), and *Sent* records the card as sent by hand.

So a card sent from its own button is never offered again by *Send to all*, and the Delivery Log shows every card sent, however it was sent. *Copy message* and SMS from the phone stay as they are.

## 6. What does not change

* **Pamora never sends WhatsApp itself** (ADR-041 §1). No run, countdown or break sends a message without a person tapping Send.
* **The card already arrives as a picture.** The guest's link shows their card image as its preview (ADR-041 §4). Attaching the card image itself to the message is not possible through a WhatsApp link, which carries text only; that belongs to Release B.
* Opt-outs, one message a day, quiet-hour warnings and the funeral rules (ADR-041 §6) apply to every step of a run.
* **A truly automatic queue** that sends one message after another, minutes apart, with no one at the phone, remains **ADR-037 Release B**. It needs Meta business verification, a dedicated number, approved templates and payment per message. When it is available, a committee chooses per message type whether Pamora sends or the committee sends (ADR-041 §8).

---

# Consequences

* Sending becomes two taps per guest (one with Keep going), on the web and in the app. At 4–6 seconds per guest, 300 guests take one member about 35–45 minutes including five breaks, or about 20 minutes each when two members share the list.
* Committees can send from their phones through the queue instead of card by card, which is where most of them send today.
* Every card sent from any WhatsApp button is recorded, so no guest is offered their card twice by mistake.
* "Sent by hand" stays a claim (ADR-041 §5). With Keep going it is a claim the member did not object to, which is why it is opt-in and shows a countdown.
* Breaks cost a few minutes on long runs and lower, but do not remove, the chance that WhatsApp limits a member's number.
* Communication gains API endpoints for the queue, a run (progress, pause, break) on the web and in the app, and two Business Console settings. People's card WhatsApp button uses the occasion's template and records its result.
* The automatic sending the product owner asked about is not delivered by this ADR. It stays with ADR-037 Release B, which should be started in parallel, as ADR-041 §10 already advises.

---

# Related Documents

* [ADR-028 — Guest Cards and Entry Check-In](ADR-028-guest-cards-and-entry-check-in.md) — §5 amended
* [ADR-037 — Guest Messaging](ADR-037-guest-messaging-card-delivery.md) — Release B, automatic WhatsApp
* [ADR-038 — The Business Console](ADR-038-business-console.md)
* [ADR-039 — Swahili and English](ADR-039-swahili-and-english.md)
* [ADR-041 — Guided WhatsApp Delivery](ADR-041-guided-whatsapp-delivery.md) — §2 amended
* [Communication PRD](../02-product/prd/06-communication.md) — FR-006
