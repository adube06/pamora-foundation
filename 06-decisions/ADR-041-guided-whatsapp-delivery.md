# ADR-041 — Guided WhatsApp Delivery from the Committee's Own Phones

**Status:** Accepted

**Date:** 2026-12-03

**Domain(s):** Communication (owner: send queues, delivery log); People (cards, guests' phone numbers); Identity (committee members who send)

**Amends:** ADR-037 §3 (channels and their order), §5 (quiet hours for sends made by hand), §6 (what "sent" means for a hand send), §7 (cost of hand sends)

**Amended by:** ADR-058 (§2: "Send to all" works through the queue with one tap per guest, an opt-in Keep going in the app, and short breaks; the queue is in the app)

**Builds on:** ADR-028 §5 (cards sent from the host's own device), ADR-039 (each guest's language), ADR-040 (the card image)

---

# Context

ADR-037 planned guest messaging in two releases: **SMS first** (Release A), then **WhatsApp through Meta's Business Platform** (Release B), with SMS as the fallback. Both depend on outside approval: an SMS sender name registered with the regulator, and a verified Meta business with approved message templates. Neither is available yet.

The product owner's direction (2026-12-03): **committees cannot use SMS for now, only WhatsApp**, and they need to send hundreds of cards at once — load the guest list, prepare each card, then send them all.

Today each card has a WhatsApp button that opens the host's WhatsApp with the guest's message (ADR-028 §5). It works, but for 300 guests the committee must find each guest, tap, send, come back and remember who is done. Nobody can share the work, the guest sees only a plain link, and Pamora does not know who has been sent their card.

Three ways exist to send many WhatsApp messages:

1. **The committee sends from its own phones, guided by Pamora**: one tap per guest, everything prepared. Allowed, free and available now.
2. **Meta's WhatsApp Business Platform**: fully automatic, from an official number, paid per message, after business verification and template approval. This is ADR-037 Release B.
3. **Unofficial "bulk WhatsApp sender" tools** that drive WhatsApp Web or the app automatically. They break WhatsApp's terms, and the sending number is routinely banned, sometimes halfway through a guest list.

---

# Decision

## 1. Guided WhatsApp sending is a channel of its own, available now

Alongside SMS (Release A) and WhatsApp Business (Release B), Communication offers **guided WhatsApp**: Pamora prepares every message, and a committee member sends each one from their own WhatsApp with one tap. It needs no provider, approval or credits, so **it is the first channel every occasion has**. It stays available after Release A and B ship, for committees that prefer to send from a number their guests know.

**Pamora never automates WhatsApp.** It does not drive WhatsApp Web or the app, does not use unofficial sending tools, and does not ask for anyone's WhatsApp login. Each message is opened, checked and sent by a person, which is ordinary use of their own WhatsApp.

## 2. A send queue, worked through one tap at a time

The committee builds a **send queue**: every card not yet sent, chosen guests, a table or card type, or those marked as failed. The queue shows how many guests it holds and how many have no usable phone number. Those guests are listed apart and never block the rest.

**Send next** opens WhatsApp **on that guest's chat**, with their message already typed: the occasion's template (ADR-037 §4) in the guest's language (ADR-039 §5), with their name and personal card link. The member sends it in WhatsApp and comes back to Pamora, which asks one question and moves on:

* **Sent**: the guest is marked as sent by that member, with the time.
* **Skip**: the guest stays in the queue for later.
* **Not on WhatsApp / wrong number**: the guest leaves the queue and is flagged for the committee to fix the number or send another way.

The same flow works on a phone (the WhatsApp app) and on a computer (WhatsApp Desktop or Web), on the web and in the Pamora app. The queue survives closing the browser: whoever returns continues where they stopped.

## 3. The work can be shared

A large queue can be **split among committee members** who hold `people.manage_cards`: for example the chairperson takes guests 1–150 and the secretary 151–300. Each member sees only their share. A guest is held by one member at a time, so two members never send the same guest a card. Anyone with the permission can take back an unfinished share, for example when a member is unavailable.

## 4. The card arrives as a picture

When a card link is shared on WhatsApp, the guest should see **their card**, not a bare address. Each guest's card page therefore names its card image as the link's preview: the finished card with the guest's name (ADR-040), the occasion's title, and "Tap to open your card". The preview shows nothing that the card page itself does not.

WhatsApp's own servers fetch that preview. **A preview fetch is not the guest opening their card**: it is not recorded as "opened" (ADR-028), and it is not counted against the card page's limits for real visitors.

## 5. What "sent" means

For a guided send, Pamora knows only that a committee member **says they sent it**. The Delivery Log (ADR-037 §6) records it as **"sent by hand"**, with the member and the time. It is never marked *delivered*, because no provider has confirmed it. The committee's view keeps the three states apart: *sent by hand*, *sent by Pamora*, *delivered*.

A guest's card is never sent twice by mistake. A guest already sent their card through any channel is left out of later "not yet sent" queues unless the committee chooses to resend.

## 6. Guests are still respected (ADR-037 §5)

* **Opting out** applies to guided sends exactly as to automatic ones. A guest who opted out appears in thank-you and reminder queues only to be skipped.
* **One message a day**: a guest who already received a non-card message from the occasion today is held until tomorrow, whichever channel was used.
* **Quiet hours** are a rule for *automatic* sending. A guided send is a person choosing to send from their own phone, so during quiet hours Pamora **warns** ("It's 22:30 — your guests may be asleep") instead of blocking.
* Funerals: thank-you and reminder queues are offered only when the family has switched those messages on (ADR-037 §5).

## 7. What it costs

A guided send costs Pamora nothing, so it **uses no message credits**. A card's price (ADR-028 §6) is unchanged. Thank-yous and pledge reminders sent by hand are free as well, which gives committees the full ADR-037 workflow before any provider is connected.

## 8. Thank-yous and reminders use the same queue

The send queue is not only for cards. Thank-yous to contributors and pledge reminders (ADR-037 §2) can be **prepared as a queue** instead of sent automatically: Pamora fills in each guest's message (`{jina}`, `{kiasi}`, `{ahadi}`…), and the committee sends them the same way. When an automatic channel is connected later, the committee chooses per message type whether Pamora sends it or prepares it for them to send.

## 9. Phone numbers that WhatsApp can open

WhatsApp needs numbers in international form. Pamora already stores guest phone numbers normalised to international form (`0712 345 678` → `255712345678`). The guest list import (ADR-028) **must report** every number it cannot read, guest by guest, so they are fixed before sending, not discovered in the middle of it.

## 10. ADR-037 Release B is unchanged and should start now

Guided sending makes WhatsApp *usable* today; it does not make it automatic. Meta business verification, a dedicated Pamora number and template approval (ADR-037 §3, Release B) take days to weeks and **should be started in parallel**. When they are approved, an occasion can choose fully automatic WhatsApp, and guided sending remains available beside it.

---

# Consequences

* Committees can send every card, thank-you and reminder over WhatsApp now, without SMS or any approval, shared among members, with Pamora tracking who has been sent what.
* The guest receives their card as a picture with their name, from a number they recognise, which is likely to be trusted and opened more than a message from an unknown business number.
* Sending is not automatic: about 5–10 seconds per guest per member. 300 guests split between two members takes about 15–25 minutes each. Release B remains the answer for large occasions that want no effort at all.
* "Sent by hand" is a claim, not a confirmation. The committee should expect that a few guests need their card again; the card page and the gate (card code, ADR-028) cover a guest who never received it.
* Communication gains send queues with shares per member, a "sent by hand" status in the Delivery Log, and preview metadata on the card page. The card page must recognise link-preview fetchers so that they are not counted as guests opening their cards.
* Pamora takes on no risk to its own WhatsApp number, because it has none yet, and puts no committee member's number at risk, because every message is sent by that person, one at a time.

---

# Related Documents

* [ADR-028 — Guest Cards and Entry Check-In](ADR-028-guest-cards-and-entry-check-in.md) — §5 delivery from the host's device
* [ADR-034 — Integration Settings Managed by Super Admins](ADR-034-integration-settings.md)
* [ADR-037 — Guest Messaging](ADR-037-guest-messaging-card-delivery.md) — §3, §5, §6, §7 amended
* [ADR-038 — The Business Console](ADR-038-business-console.md)
* [ADR-039 — Swahili and English](ADR-039-swahili-and-english.md) — the guest's language
* [ADR-040 — Card Layout Elements](ADR-040-card-layout-elements.md) — the card image
* [Communication PRD](../02-product/prd/06-communication.md) — Delivery Log
