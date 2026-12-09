# ADR-040 — Card Layout Elements: Every Card Built from Placeable Parts

**Status:** Accepted

**Date:** 2026-12-02

**Domain(s):** People (owns cards and their design); Occasion (event time and venue); Communication (sending the location link); Shared presentation (fonts, card rendering)

**Amends:** ADR-028 §8 (card designs)

**Amended by:** ADR-042 (per-guest details: QR, card type, card number, optional name; template fields; Swahili time as the host's choice); ADR-043 (§4: the venue becomes a Tanzanian address — region, district, ward, street — with a map point taken by phone)

**Builds on:** ADR-039 (cards are written in Swahili or English), ADR-038 (card prices stay Business Console settings)

---

# Context

ADR-028 §8 gives a card one of two looks: a Pamora template or the host's uploaded artwork. In practice the two behave very differently:

* **Templates** print the occasion's date, free-text location and dress code in fixed places, in one font, with no event time.
* **Uploaded artwork** knows only two things — the guest's name and the QR code — which the host drags into place. Venue, date, time and dress code cannot be added at all.
* The guest's name has one font, no line to sit on, and **runs off the card** when it is long; it never shrinks or wraps.
* **An Occasion has no event time**: only a date and a free-text location. No card can show a time until the occasion holds one.
* Cards are a 1080-pixel phone image only; hosts who print cards have nothing print-ready.

The product owner's direction (2026-12-02): cards must be **professional and dynamic** —

* the name's font, size and position are the host's choice, with an optional writing line (`____` or `.....`) that moves with the name, as the QR code moves;
* venue, date, time and dress code appear on the card;
* an uploaded custom card can carry all of the above;
* the host chooses a start time alone or a start and end time; whether to send the location link, print it on the card, or both; and whether cards are digital, printed, or both.

---

# Decision

## 1. A card is a set of elements

Every card — uploaded artwork or Pamora template — is drawn from the same list of **elements**. Each element has a position, a size, a style and an on/off switch:

| Element | Content comes from | The host controls |
|---|---|---|
| **Guest name** | Each guest card | Position, font, size, colour, alignment, name line (§2) |
| **QR code + card code** | Each guest card (always Pamora's) | Position, size — never below the scanning minimum (§7) |
| **Venue** | The occasion (§4) | Position, font, size, colour, alignment; show/hide |
| **Date** | The occasion | Same, plus date style (§5) |
| **Time** | The occasion (§3) | Same, plus start only or start–end |
| **Dress code** | Card settings | Same, plus up to four colour swatches (e.g. ● Gold ● Navy) |
| **Location link** | The occasion's map link (§4) | Same, plus printed as a short link or as a labelled location QR |
| **Guest details** | Each guest card | Admits, table and card type (e.g. VIP), each shown or hidden |
| **Own text** | Typed by the host | Up to three free text elements (e.g. "RSVP by 10 December") |

**A Pamora template is a ready-made arrangement of these elements** on Pamora's background, not a separate drawing path. A host may start from a template and move any element, or upload artwork and start from a sensible default arrangement. There is one card engine, so a fix or a new element reaches both.

Positions and sizes are stored as **percentages of the card**, so the same design renders identically on the web editor, the mobile editor, the phone image and the printed PDF.

## 2. The guest's name is set like a printed invitation

* **Fonts**: the host chooses from Pamora's card fonts (§6).
* **Name line**: none, solid (`______`), dotted (`.......`) or dashed (`- - - -`), with its length, thickness and colour set by the host. **The line and the name are one element** — dragging one moves both — and the name always sits centred on the line.
* **Always fits**: a long name shrinks to fit the line (never below a readable minimum), then wraps to a second line; it never runs off the card or over another element.
* **Preview with real names**: the editor previews the card with any guest from the list, and has a *"Longest name"* button that shows the worst case before cards are sent.

## 3. The event time is the host's choice

An occasion gains a **start time** and an optional **end time** (East Africa Time unless the occasion's time zone says otherwise). On each card design the host chooses to show **start only** (*Saa 16:00*) or **start and end** (*16:00 – 22:00*). The time element is hidden automatically if the occasion has no time.

## 4. Venue and location link

An occasion's free-text location becomes a **venue**: venue name, area or address, and an optional **map link** (Google Maps or similar). Existing locations become the venue name, so nothing is lost.

The host chooses where the location goes — **any, all or none** of:

* **On the card**, as the Location link element (§1): a short printed link, or a small location QR clearly labelled *"Ramani / Location"*, kept visually distinct from the entry QR;
* **On the guest's digital card page**, as a *"Get directions"* button;
* **In the card delivery message**, as a link (ADR-037 messages gain a `{ramani}` placeholder).

The gate scanner recognises a location QR and says *"This is the location code — scan the entry code"*, so a guest showing the wrong code is never turned away by mistake.

## 5. Words and formats follow the card's language

Each occasion chooses its **card language**, Swahili by default (ADR-039). Dates, times and labels follow it: *Jumamosi, 19 Desemba 2026 · Saa 16:00 · Mavazi: Rasmi* or *Saturday, 19 December 2026 · 4:00 PM · Dress code: Formal*. The standard clock is used, never Swahili time (ADR-039 §7). What the host types (venue name, dress code, own text) is printed as written.

## 6. Pamora's card fonts

Hosts choose from eight fonts, all open-licensed for print and digital use and embedded by Pamora, so the editor and the finished card always match. Hosts cannot upload fonts (licensing and security).

| Font | Character | Suited to |
|---|---|---|
| **Great Vibes** | Flowing formal script | Weddings, names |
| **Dancing Script** | Relaxed handwritten script | Kitchen parties, birthdays, send-offs |
| **Playfair Display** | High-contrast elegant serif | Weddings, galas, titles |
| **Cormorant Garamond** | Classic refined serif | Funerals, memorials, religious occasions |
| **Cinzel** | Engraved capitals | Formal headings, memorials |
| **Montserrat** | Modern geometric sans | Graduations, corporate, community |
| **Outfit** | Pamora's own sans | Any; Pamora templates' default |
| **Inter** | Plain, highly legible sans | Details: venue, time, dress code |

Each template pairs one name font with one details font; the host may change either. Admins may add or retire fonts later through the Business Console (ADR-038), from open-licensed fonts only; a retired font keeps working on designs that already use it.

## 7. The QR code stays verifiable on every design

Whatever the design: the entry QR is always Pamora's, always on its white panel with the card code under it, never rotated, never smaller than the scanning minimum (on screen and in print), and never covered by another element. The editor refuses a placement that breaks this, and warns when any text's colour is too faint against the artwork beneath it.

## 8. Digital, printed or both

The host chooses per occasion:

* **Digital**: the guest's card image (phone-sized) on their card page and in delivery messages, as today.
* **Printed**: a **print-ready PDF** at 300 dpi in a size the host picks (A6, A5 or square 15 × 15 cm), with 3 mm bleed and optional crop marks. A single guest's card, or **all cards in one PDF** for the printer, each with that guest's name and QR.

The host prints the cards themselves or through their printer; Pamora does not print. A printed card's QR checks in at the gate exactly like a digital one, and the duplicate-scan rules of ADR-028 apply to both. The card price (ADR-038) is per card issued, whether it is printed, sent digitally or both.

**Artwork for print**: the editor shows the chosen print size's frame and safe area over the artwork, and warns when the artwork is too small to print sharply at that size (below about 1,750 px wide for A5) or its shape does not match the paper. The minimum upload for digital cards rises from 600 to 1,080 px wide.

## 9. Changing a design after cards are sent

Cards are drawn when they are opened, so a design change reaches cards already sent. Before saving, the editor says so: *"142 cards already sent will show the new design."* PDFs already downloaded for printing are not changed; the host downloads them again.

## 10. Both editors, one result

The web and mobile card editors offer the same elements, fonts and controls, and show exactly what the finished card and PDF will look like. Dragging snaps to the card's centre lines and to other elements; arrow keys nudge an element precisely; a safe-area border shows where print may trim.

---

# Consequences

* Hosts can design a professional card from their designer's artwork or from a Pamora template, with every detail placed where they want it, in fonts suited to the occasion.
* The two card drawing paths become one element engine; templates become stored arrangements. Existing designs are converted: a template keeps its look, uploaded artwork keeps its name and QR positions, and the new elements start hidden on uploaded artwork so no existing card changes unexpectedly.
* Occasions gain a start and end time and a structured venue with a map link; the Occasion PRD, the web and mobile occasion forms and the API change accordingly.
* Pamora embeds eight fonts for rendering and editing (a few megabytes), and produces PDFs as well as images; producing all of an occasion's cards as one PDF runs as a background job.
* A second, location QR may appear on cards; the gate scanner must recognise it, and the editor keeps it visually distinct from the entry QR.
* ADR-037's delivery messages gain a location placeholder.
* Card rendering gains tests for the cases that matter at the gate and at the printer (ADR-014): the QR's minimum size and clear space, long names fitting, both languages, and a printed card checking in like a digital one.

---

# Related Documents

* [ADR-014 — Test the Business](ADR-014-test-the-business.md)
* [ADR-028 — Guest Cards and Entry Check-In](ADR-028-guest-cards-and-entry-check-in.md) — §8 amended
* [ADR-037 — Guest Messaging](ADR-037-guest-messaging-card-delivery.md) — location placeholder
* [ADR-038 — The Business Console](ADR-038-business-console.md) — card prices and fonts
* [ADR-039 — Swahili and English](ADR-039-swahili-and-english.md) — card language and formats
* [Occasion PRD](../02-product/prd/01-occasion.md) — time and venue
* [People PRD](../02-product/prd/02-people.md) — guest cards
* [Brand Guidelines](../03-design/09-brand-guidelines.md)
