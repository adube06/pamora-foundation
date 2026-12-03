# ADR-042 — Cards as Tanzanian Cards Are Made

**Status:** Accepted

**Date:** 2026-12-03

**Domain(s):** People (cards, guest list import); Occasion (event parts on the card)

**Amends:** ADR-040 §1 (which per-guest details a card carries), §2 (the guest's name is optional), §5 (time style on cards); ADR-039 §7 (Swahili time, on cards only)

---

# Context

The product owner shared four real cards from the Tanzanian market (2026-12-03): a church wedding with a reception, a send-off, a wedding with two venues, and a contribution request ("Mchango wa Harusi"). They show how cards are actually made and read, and they differ from ADR-040's assumptions in five ways:

1. **Most cards do not print the guest's name.** What changes from guest to guest is the **QR code**, the **card type** (*SINGLE*, *DOUBLE*) and a **card number** (*14A*, *17 A*), printed together near the QR or in a corner.
2. **The wording is in the designer's picture.** Inviting family, honoured names, invitation line, date, places, times, colours and contacts are designed in Canva or by a designer, in fonts and layouts chosen for that occasion. Pamora must not retype them; it adds the per-guest details on top.
3. **Swahili cards use Swahili time**: *Kuanzia saa 12:00 jioni*, *saa 8:00 mchana*. ADR-039 §7 ruled Swahili time out everywhere. On a printed invitation it is what guests expect, and the period word (*mchana*, *jioni*) removes the ambiguity ADR-039 feared.
4. **One card can carry several event parts**: the church service and the reception, each with its own place and time.
5. **Contribution request cards** are a different product: they ask for *michango* before the occasion and carry no entrance QR.

Committees also keep their guest lists in **Excel**, and should not have to copy them into Pamora by hand.

The product owner's decisions (2026-12-03): Swahili time is **the host's choice**; contribution cards come **later**; build the import, the per-guest details on uploaded designs, and full Pamora templates.

---

# Decision

## 1. Per-guest details are separate, movable elements

Each guest's card carries up to four details of its own. On an uploaded design each is placed, sized, coloured and given its font (ADR-040 §6) separately:

| Detail | From | Default on a new uploaded design |
|---|---|---|
| **QR code** with its white panel (ADR-040 §7) | The card | Shown; it cannot be hidden |
| **Card type**, e.g. *DOUBLE* | The card's type | Shown |
| **Card number**, e.g. *17 A* | The guest list's number/table column | Shown when the guest has one |
| **Guest's name** | The guest list | Shown (amended by §7); the host may hide it |

The **card type's wording** is set per occasion. It defaults to *SINGLE · DOUBLE · FAMILY · VIP*, as the market prints it even on Swahili cards, and the host may change it (e.g. *WAWILI*). Card type and number may be placed as one line (*DOUBLE 17 A*) or apart.

Designs uploaded before this ADR keep what they have: the guest's name stays shown where it was placed.

## 2. An uploaded design keeps its own words

When the host uploads a finished design, Pamora adds **only** the per-guest details of §1 by default. The occasion elements of ADR-040 §1 (venue, date, time, dress code, location link, own text) remain available, switched off, for designs that leave space for them. Pamora never covers a design with text the host did not ask for.

## 3. Pamora templates have the fields real cards have

For hosts without a designer, a Pamora template is filled in, not drawn. It has these fields, all optional except the honoured names:

* **Inviting family**: "Familia ya Bw & Bi Donald Daniel wa Kibada, Kigamboni wanayofuraha kukualika";
* **Invitation line**: "kwenye harusi ya vijana wao wapendwa";
* **Honoured names**: one or two names (joined with "&"), set large in a script or display font;
* **Event parts**: up to three, each a name (*Ibada*, *Sherehe*), a place and a time, e.g. *KKKT Mjini Kati · saa 8:00 mchana*;
* **Date**;
* **Dress code colours** (ADR-040 §1);
* **Contacts**: up to three phone numbers with a heading (*Mawasiliano*, *RSVP*);
* **Closing line**: "Karibu sana".

Each template arranges these fields in its own style, with its own background and fonts, and places the per-guest details of §1. Templates are chosen per occasion type, so a funeral never gets a wedding's flowers.

## 4. Time on a card: the host's choice

On a **Swahili** card the host chooses how times are written:

* **Swahili time**: *saa 12:00 jioni*, *saa 8:30 mchana*. The period word is always printed: *asubuhi* (06:00–11:59), *mchana* (12:00–15:59), *jioni* (16:00–18:59), *usiku* (19:00–05:59);
* **Standard clock**: *18:00*.

An English card uses the standard clock (*6:00 PM*). This amends ADR-039 §7 **for cards only**: screens, messages and data keep the standard clock, and times are stored in the standard clock, so the choice changes only how a card prints them.

## 5. Guest lists come straight from Excel

The guest list import accepts an **Excel (.xlsx) or CSV file** as well as pasted lines. Pamora recognises columns by their heading in Swahili or English: *Jina/Name*, *Simu/Phone*, *Aina/Type*, *Namba/Number/Table*, *Idadi/People*. Before issuing, the host sees a **preview** of every row: what was understood, and every row with a problem, such as a phone number WhatsApp cannot use (ADR-041 §9), an unknown card type or a missing name. Nothing is issued until the host confirms.

## 6. Contribution request cards are a separate decision

Cards that ask for contributions (*Mchango wa Harusi*) are out of scope here. They connect to Finance (pledges, deadlines, contribution numbers) and need their own ADR when they are taken up.

## 7. Amendment (2026-12-03): the guest's name is shown by default

In use, hosts expected the guest's name on their uploaded design, and a hidden default read as "the name is missing". A **new uploaded design shows the guest's name** (script font), with the card type and number by the QR. The host hides it when the design has no place for a name. The editor shows each detail's *show on every card* switch in plain view, above the design, on the website and in the app alike. Its preview draws the occasion's **longest** real name and card type, so a place that fits them fits every card.

## 8. Amendment (2026-12-03): several cards for one guest, guests without a name, one message per number

Hosts send several cards to one person, for example five *DOUBLE* cards to one family elder's WhatsApp, often without naming each guest.

* **Several cards at once.** Adding a guest or importing a list may ask for a **number of cards** (1–50 per line; at most 1,000 cards per import). The Excel column is *Idadi ya kadi / Cards*. Each card is a separate, billable card (ADR-028 §6) with its own QR code and code.
* **Guests without a name** are issued as **MGENI 1, MGENI 2…**, numbered per phone number, carrying on from that number's earlier cards. A list row is left out only when it has neither a name nor a phone.
* **One WhatsApp message per number** (ADR-041). When the send queue is prepared, all of a number's cards travel in **one message**: the greeting to the first guest with a name (or *MGENI*), then each card's name and link on its own line, and every card code. Each card keeps its own Delivery Log entry, so its status is still known card by card. The member's answer (sent, skipped, not on WhatsApp) applies to all of them. A card issued later for a number already waiting joins that number's message. Automatic SMS keeps one message per card.

---

# Consequences

* Uploaded designs look exactly as the designer made them, with Pamora adding only the guest's QR, card type, card number and, if wanted, name.
* The card settings gain per-element placement and style for the four per-guest details, the card type wording, the template fields and the time style.
* Pamora templates need real design work: backgrounds, font pairings and layouts per occasion type, checked against the market's standard. They are released as each meets that standard, not all at once.
* The import gains file parsing and a preview step.
* ADR-039 §7 keeps the standard clock everywhere except a Swahili card whose host chooses Swahili time.
* §7–§8: the mobile app gains the same per-detail editor as the website, so either one can be used to place the details without undoing the other's work.

---

# Related Documents

* [ADR-028 — Guest Cards and Entry Check-In](ADR-028-guest-cards-and-entry-check-in.md)
* [ADR-039 — Swahili and English](ADR-039-swahili-and-english.md) — §7 amended for cards
* [ADR-040 — Card Layout Elements](ADR-040-card-layout-elements.md) — §1, §2, §5 amended
* [ADR-041 — Guided WhatsApp Delivery](ADR-041-guided-whatsapp-delivery.md) — §9 phone numbers
