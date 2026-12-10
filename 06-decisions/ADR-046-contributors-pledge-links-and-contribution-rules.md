# ADR-046 — Contributors, Pledge Links and Contribution Rules

**Status:** Accepted

**Date:** 2026-12-10

**Domain(s):** Finance (owner: contributors, pledges, contributions, contribution rules); reads People (committee members)

**Amends:** Finance PRD §3, §4 (Contributor, Pledge, Contribution), §6 FR-003 and FR-004, §9, §11; Domain Model §5 Finance (what the domain owns)

**Builds on:** ADR-004 (ledger-first), ADR-006 (domains talk through events and read services), ADR-015 (default deny), ADR-027 (manual recording), ADR-028 §7 (contribution tiers match by phone), ADR-039 (Swahili and English), ADR-041 (sent from the organiser's own WhatsApp), ADR-044 (committee members by phone)

---

# Context

Tanzanian occasions are funded by *michango*. The committee members pledge (*ahadi*), and so do many others who never attend a meeting. Pledging usually runs for about a week. After that, money keeps coming in until a deadline, and sometimes after it. Some people never pledge at all and simply contribute what they can. A committee usually sets a minimum per person, but never a maximum.

The walkthrough of Finance → Contributions (2026-12-10) found that Pamora supports none of this:

1. **Every pledge and contribution is typed by hand.** The person's name is retyped each time and the phone is optional, so the same person appears under several spellings. Contribution tiers (ADR-028 §7), reminders and thank-yous all match by phone, so these records slip through.
2. **The committee is not connected to Finance.** Members invited by phone (ADR-044) must be typed in again, and nobody can see who has not pledged yet.
3. **Only the committee can record a pledge.** A contributor cannot state their own pledge, so the Treasurer collects them by phone call and types each one in.
4. **There are no contribution rules.** Pamora has no minimum, no date when pledging closes, no deadline, and no place to say how to pay.

---

# Decision

## 1. Finance keeps a list of contributors (wachangiaji)

A **Contributor** is a person expected to contribute to one occasion: a name and, usually, a phone number. Finance owns the list. A phone number appears at most once per occasion.

* **Committee members are on the list automatically.** When someone joins the committee, Finance adds them with the name and phone they were invited on. It reacts to People's membership events and reads members through a People read service; it never writes People data. Members without a phone (such as a host who registered by email) are added by name.
* **Others are added by the committee:** one at a time, or from an Excel file or pasted lines (the same reading rules as the committee import, People PRD FR-001b). Being on the list gives **no access** to the occasion.
* **A member who leaves the committee** stays on the list if they have pledged or contributed. Otherwise they are taken off.
* A contributor with no pledges or contributions can be removed. One with records cannot, so the ledger keeps its history.

## 2. Pledges and contributions belong to a contributor

Recording a pledge or contribution starts by choosing a contributor; their name and phone are filled in. Typing a new name adds that person to the list. If the phone matches someone already there, that contributor is used instead.

On migration, existing pledges and contributions are linked to contributors by phone number, or by name when they have no phone.

The name and phone on each pledge and contribution are kept as recorded. Contribution tiers (ADR-028 §7) and reminders keep matching by phone.

## 3. A contributor may be marked "Not contributing" (Hachangii)

The committee can mark someone who has said they will not contribute. They are then left out of pledge requests and reminders. The mark is cleared automatically when they pledge or contribute.

## 4. Contributors can pledge for themselves through a personal link

Each contributor has a **personal pledge link** with an unguessable token. The committee sends it from their own WhatsApp, the same way as cards and invitations (ADR-041, ADR-044 §2); Pamora records when it was shared.

The link opens a page that needs no account. It shows only:

* the occasion's title and date;
* the contributor's own name, their own pledges, and what they have paid;
* the contribution rules (§5) and how to pay.

It never shows anyone else's name or amount, or the occasion's totals. The page is rate-limited.

On that page the contributor enters an amount:

* **The pledge is Pending.** It is marked as made by the contributor, and does not count towards funding progress until confirmed (Finance PRD §7).
* **Confirming is done by those who may record pledges**, today the Host and the Treasurer (`finance.record_pledge`).
* **The contributor may change their pending pledge** through the same link. Once it is confirmed, only the committee can change it.

Committee members signed in to Pamora pledge for themselves from the Finance page ("My pledge"), under the same rules, with no link.

**One shared link for a whole WhatsApp group is not offered.** Anyone could type any name, and fake or duplicate pledges would be easy. Personal links tie each pledge to a known person.

## 5. Each occasion sets its contribution rules

All rules are optional, and are set by those who may edit the budget (`finance.edit_budget`).

* **Minimum per person.** A contributor's pledge through the link must be at least the minimum. A pledge the committee records may be lower, and is shown as below the minimum. There is **never a maximum**. Contributions are often paid in several parts, so the minimum applies to a person's total, not to each payment.
* **Pledging closes on a date.** After that date, the personal link no longer accepts or changes pledges. It shows instead how to contribute, the minimum, the deadline, and what the person has paid. The committee can still record a late pledge.
* **Contribution deadline.** It is shown on the list and on the link page. **It never stops anyone from contributing**: contributions are recorded after it exactly as before.
* **How to pay.** A short text, for example *"M-Pesa 0712 345 678 (Asha), Lipa Namba 123456, CRDB 0150…"*. It is shown on the link page. When payment collection is switched on (ADR-047), this stays as the manual alternative.

People who never pledge are normal: their contributions simply have no pledge.

## 6. What the committee sees

The contributor list shows, for each person:

* their name and phone;
* what they pledged, what they have paid, and what they still owe;
* their status: *Not pledged yet*, *Pledged*, *Paid part*, *Paid in full*, or *Not contributing*;
* whether they are on the committee, whether their total is below the minimum, and when their link was last shared.

Like contributions and pledges today, the list is visible to every committee member (Product Philosophy Principle 6). Only those who may record pledges can add or remove contributors, mark them, or share links.

## 7. Events

Finance emits:

* `ContributorAdded`, `ContributorRemoved` and `ContributorUpdated` (including the Not contributing mark);
* `PledgeLinkShared`;
* `ContributionRulesUpdated`;
* `PledgeChanged`, when a contributor changes their own pending pledge.

`PledgeRecorded` now says whether the committee or the contributor made the pledge. All of these are in the activity log.

---

# Consequences

* The same person is one contributor everywhere, so tiers, thank-yous and reminders reach them, and the committee sees who has not pledged.
* The Treasurer no longer collects every pledge by phone. Contributors state their own, and the Treasurer confirms them.
* The pledge link is a bearer credential. It only creates or changes that one person's pending pledge, and shows nothing else about the occasion. This is the same exposure as a guest's card link (ADR-028 §3).
* No new permissions are needed: the list and links use `finance.record_pledge`, and the rules use `finance.edit_budget`.
* Pledges remain promises and contributions remain manually recorded (ADR-027) until ADR-047's payment collection is switched on.

---

# Deferred

* Contributors reporting their own payment ("I've paid", with an M-Pesa reference) for the Treasurer to confirm.
* Adding guests from the card list as contributors.
* Contribution request cards (*Mchango wa Harusi*, ADR-042 §5).
* Sending pledge requests through the guided WhatsApp queue (ADR-041 §8) instead of one person at a time.
