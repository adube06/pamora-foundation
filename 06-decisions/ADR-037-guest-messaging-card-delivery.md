# ADR-037 — Guest Messaging: Card Delivery, Thank-Yous and Pledge Reminders

**Status:** Accepted

**Date:** 2026-11-03

**Domain(s):** Communication (owner); People, Finance and Integrations through events and contracts

**Amends:** ADR-028 §5 (delivery) and §6 (what a card's price covers)

**Depends on:** ADR-038 (every number below is a Business Console setting; the values here are its defaults)

**Amended by:** ADR-041 (guided WhatsApp sending from the committee's own phones is the first channel, before Release A and B)

---

# Context

In Tanzania a *kamati* (committee) lives in its guest list for months: it records *ahadi* (pledges) and *michango* (contributions), thanks every contributor, reminds those who pledged, and sends each guest their *kadi* (card) on WhatsApp or SMS. Pamora records all of this (ADR-027, ADR-028) but sends none of it: ADR-028 §5 delivers cards through the host's own phone, one guest at a time, and nothing thanks or reminds anyone.

Competitors charge for exactly this. Harusi Online (reviewed 2026-11-03) sells e-cards at about TZS 950 per guest and messages pay-as-you-go — SMS TZS 25 per credit with 3 credits per message (≈ TZS 75), WhatsApp TZS 75 per message — with automatic thank-yous and pledge reminders using name placeholders, single/double cards earned by pledge amount, sent/unsent tracking and paid resends. Digikadi, Fika and others offer the same core. A committee chooses its app by this daily work; Pamora's vendor marketplace (ADR-029 to ADR-036) only matters to committees that are already here.

What is missing:

* sending a guest's card to their phone without the host doing it by hand;
* thanking a contributor automatically, and reminding those who pledged, politely and not too often;
* knowing, per guest, whether their card and messages arrived;
* a rule for who pays for messages, which cost Pamora real money per SMS or WhatsApp — consistent with the revenue model (hosts are not the primary revenue source, except for invitation cards) and with ADR-027 (no money moved through Pamora yet).

The SMS gateway exists (ADR-034, `SmsProvider`); WhatsApp does not.

---

# Decision

## 1. Communication sends; the other domains only say what happened

Communication owns guest messaging. People and Finance publish what already happens — `GuestCardIssued`, `GuestCardUpgraded`, `ContributionReceived`, `PledgeRecorded` — and Communication decides, from the occasion's messaging settings, whether and what to send (ADR-006). No other domain sends a message or calls a provider. Channels are reached only through Integrations contracts: `SmsProvider` (exists) and a new `WhatsAppProvider` (§3).

## 2. What can be sent

| Message | Sent when | Default |
|---|---|---|
| **Card** | A card is issued — by hand ("send now") or by a contribution tier (ADR-028 §7) | Tier cards: on. Hand-issued: the host chooses per batch |
| **Card upgrade** | A tier upgrades a guest's card | On |
| **Thank-you** | A contribution is received from a guest with a phone number | Off until the host switches it on |
| **Pledge reminder** | On a schedule the host sets for unpaid pledges | Off until the host sets a schedule |
| **Event reminder** | The day before the occasion, to guests with cards | Off |

Nothing else is sent to guests. Pamora never sends marketing to guests.

Pledge reminders follow the host's schedule (for example "every 7 days" or on chosen dates), go only to pledges not fully paid, and stop by themselves when the pledge is paid. Admins set the cap per pledge and the minimum spacing in the Business Console (defaults: **5 per pledge**, **3 days** apart), within ADR-038's floors. Which message types exist per occasion type, and their defaults, are console settings too.

## 3. SMS first; WhatsApp when it is ready, with SMS as fallback

* **Release A — SMS.** Every message goes by SMS through the configured gateway. A card arrives as a short message with the guest's personal link and short card code (ADR-028 §3), which works on any phone, including at the gate without data.
* **Release B — WhatsApp.** A `WhatsAppProvider` contract is added to Integrations and configured like any channel (ADR-034), using Meta's WhatsApp Business Platform directly or through a Tanzanian business solution provider. WhatsApp messages use pre-approved templates and carry the card image. When an occasion uses WhatsApp, Pamora tries WhatsApp first; if the provider reports the number is not on WhatsApp, or delivery is not confirmed within **10 minutes**, the same message is sent by SMS. A guest is never charged twice: only the channel that delivered counts (§7).

Email remains available for guests who gave an email address.

## 4. Templates the committee can read and change

Each message type has a default text in Swahili and English per occasion type (a funeral is never "celebrated"). **Admins write and version these defaults in the Business Console** (ADR-038 §3); Pamora ships starting texts only so a new installation works. A committee may edit the text per occasion with placeholders — `{jina}` (guest name), `{shughuli}` (occasion), `{kiasi}` (amount), `{ahadi}` (pledge balance), `{kadi}` (card code), `{kiungo}` (card link), `{tarehe}`, `{mahali}` — and sees a live preview with a real guest, the number of SMS parts it will use, and a warning when characters (such as emoji) would make an SMS cost more. Every message names the occasion and ends with the sender's name ("— Kamati ya Harusi ya Abdul & Sophia"), so a guest always knows who wrote.

## 5. Guests are respected

* **Permission.** Before the first automatic send, the host confirms that the guests on their list know them and expect to hear from them. The confirmation is recorded.
* **Opting out.** Every guest card page has "Don't send me reminders", and an SMS reply of `STOP` is honoured where the gateway supports it. An opted-out guest still receives their card and nothing else from that occasion.
* **Quiet hours.** Nothing automatic is sent during quiet hours (East Africa Time); it waits for the morning. Default **21:00–08:00**, set in the console, never less than ADR-038's floor of 21:00–07:00. Funerals send no reminders of any kind unless the family switches them on explicitly.
* **No surprises.** A guest receives at most **one automatic message a day** from an occasion, besides their card (an ADR-038 floor).

## 6. Every message is tracked

Each send is a **Delivery Log** entry (Communication PRD §4): recipient, channel, message type, status (*queued → sent → delivered*, or *failed* with the reason), the provider's id, and the units it cost. The committee sees, per guest, whether their card and messages arrived, and can **send unsent** cards in bulk or **resend failed** ones. Provider delivery reports update the log; a message is never marked delivered without one.

## 7. Who pays

The revenue model's exception holds: a host may pay for invitation cards (ADR-028 §6). Messaging is priced so that **a host who buys cards does not think about messages**, and so that Pamora is never sending at a loss without knowing it:

* **A card's price includes delivering it** — its first send, resends after a failure, and its upgrade notice. Card delivery never needs credits.
* **Each card issued also adds message credits** to the occasion, for thank-yous and reminders, and every occasion starts with **free credits**, so a committee can thank its first contributors before buying anything. Defaults: **3 per card**, **20 per occasion**; admins change both in the console.
* **Beyond that, the committee buys message packs.** An SMS uses credits by its number of parts; a WhatsApp message uses one credit.
* **Sending stops when credits run out** — unlike cards (ADR-028 §6), because every message is paid to a provider at once. The committee sees its balance, what the next run will use, and an estimate before it sends.
* Prices — card (per card type, optionally per occasion type), credit, packs — and offers are **Business Console settings** (ADR-038), changed by super admins with a reason and an impact preview, snapshotted per purchase, and shown on Pamora's public pricing page and calculator from the same settings, never typed twice.
* **Until a payments ADR exists (ADR-027, ADR-034 §8), a pack is paid outside Pamora and recorded by a Platform Administrator**, exactly as card payments are today; the credits appear when the payment is recorded. Self-service payment by mobile money is decided in that later ADR.
* Guests never pay for anything.

## 8. Permissions

Sending cards uses `people.manage_cards` (ADR-028). Turning on thank-yous, setting a reminder schedule and editing templates uses `communication.schedule_reminder`. Seeing the delivery log requires either. Buying credits is recorded by a Platform Administrator (§7); asking for a pack is open to the occasion's host.

## 9. AI may draft, never send

The AI workstream may later suggest message wording. It never sends, schedules or changes who receives what (ADR-023, ADR-025). Everything above works with AI switched off.

---

# Consequences

* Committees can do their daily work — cards, thanks, reminders — from Pamora, which is what they choose an app for; Pamora competes with Harusi Online and Digikadi on their own ground, and keeps its vendor marketplace as the difference.
* Pamora starts paying providers per message. Credits, the stop-at-zero rule and the delivery log keep that cost visible and covered.
* Communication gains outbound guest messaging, a Delivery Log, templates per occasion and a credit balance; Integrations gains `WhatsAppProvider` (Release B) and delivery-report webhooks for both channels.
* WhatsApp templates need Meta approval and a verified business; Release B depends on that paperwork, not only on code.
* Card pricing in ADR-028 §6 now includes delivery; existing occasions keep their snapshotted card price.
* The public website gains a card template gallery and a pricing page with a calculator, both reading the same platform settings.
* Message volume makes quiet hours, opt-outs and the daily cap essential; they are part of the first release, not later hardening.

---

# Launch defaults (changeable in the Business Console)

| Setting | Default |
|---|---|
| Message credit | TZS 60 (market ≈ TZS 75), packs of 100, 500 and 2,000 |
| Credits per card issued | 3 |
| Free credits per occasion | 20 |
| Pledge reminders | at most 5 per pledge, 3 days apart |
| Quiet hours | 21:00–08:00 |
| WhatsApp (automatic, Release B) | off until Release B is approved by Meta |
| WhatsApp (guided, ADR-041) | on for every occasion; uses no credits |
| Event reminder the day before | off; available to switch on per occasion type |

---

# Related Documents

* [ADR-006 — Event-Driven Communication](ADR-006-event-driven-communication.md)
* [ADR-023 — AI Assists, Architecture Leads](ADR-023-ai-assists-architecture-leads.md)
* [ADR-025 — AI Is a Team Member, Not the Architect](ADR-025-ai-team-member-not-architect.md)
* [ADR-027 — Manual Financial Recording During MVP](ADR-027-manual-financial-recording-during-mvp.md)
* [ADR-028 — Guest Cards and Entry Check-In](ADR-028-guest-cards-and-entry-check-in.md)
* [ADR-034 — Integration Settings Managed by Super Admins](ADR-034-integration-settings.md)
* [ADR-038 — The Business Console](ADR-038-business-console.md)
* [Communication PRD](../02-product/prd/06-communication.md)
* [Revenue Model](../01-business/06-revenue-model.md)
* [Permission Catalog](../02-product/09-permission-catalog.md)
