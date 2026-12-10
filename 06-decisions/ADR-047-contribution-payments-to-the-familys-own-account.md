# ADR-047 — Contribution Payments Go to the Family's Own Account

**Status:** Accepted

**Date:** 2026-12-10

**Domain(s):** Finance (contributions); Integrations (payment providers)

**Amends:** ADR-034 §8 (this is the separate payments decision it asks for); Finance PRD §3 and §14

**Builds on:** ADR-004 (ledger-first), ADR-027 (manual recording), ADR-034 (integration settings), ADR-046 (contributors and how to pay)

---

# Context

Contributors pay by M-Pesa, Tigo Pesa, Airtel Money, bank transfer or cash. The Treasurer then types each payment into Pamora (ADR-027). A payment gateway would let a contributor pay from the pledge page, and Pamora would record the payment by itself.

ADR-034 §8 keeps the Payments channel switched off until a separate decision settles who holds the money, licensing, reconciliation and refunds. In Tanzania, holding or moving other people's money is a regulated payment service under the Bank of Tanzania.

The payment provider has not been chosen yet.

---

# Decision

## 1. Money goes straight to the family

When a contributor pays through Pamora, the money goes **directly from the payer to the occasion's own collection account** at the provider. That might be the family's merchant number, till or business account.

Pamora **never holds, pools, moves or pays out** contribution money. It has no wallet and no settlement account for contributions.

## 2. Pamora only records what the provider confirms

When the provider confirms a payment, Finance records it as a Contribution:

* the payer's name, phone and amount, and the provider's reference;
* it is marked as recorded by the gateway, not by a person;
* it is matched to a contributor by phone (ADR-046 §2).

A payment that is not confirmed records nothing.

If the provider reports a reversal, a reversing entry is recorded. Entries are never edited or deleted (ADR-004).

Manual recording stays for cash and for payments made outside Pamora (ADR-027).

## 3. Provider-neutral

Finance depends on a `PaymentProvider` contract owned by the Integrations domain. Each provider gets its own adapter.

**The provider is chosen later**, by its own decision. Tanzanian aggregators such as Selcom, AzamPay and ClickPesa are candidates. That decision must confirm that the provider can settle each payment directly into the family's account.

## 4. Configuration

* **Platform settings** hold Pamora's own account with the provider: the provider, sandbox or live mode, credentials, and the webhook secret. They use the ADR-034 Payments channel. Environment variables (`PAYMENTS_*`) override the admin page, as for SMS and email.
* **Occasion settings** hold the family's collection account at the provider. Only those who may edit the budget (`finance.edit_budget`) can enter it.

## 5. Refunds and disputes

Refunds and disputes are between the payer and the family, through the provider. Pamora does not refund, because it never held the money.

## 6. Switching it on

The Payments channel stays off until all of these hold:

1. a provider is chosen;
2. its adapter is built and passes in sandbox;
3. its terms confirm that it settles directly to the family.

Until then, contributors pay by the "How to pay" details (ADR-046 §5), and the Treasurer records each payment.

This ADR adds only the configuration keys. It adds no adapter and no payment screens.

---

# Consequences

* Pamora stays outside payment-service licensing, because it never holds funds. This must still be checked against the chosen provider's terms and with the Bank of Tanzania before launch.
* Each family needs a collection account at the provider. Families without one keep paying and recording manually.
* Recorded contributions become trustworthy without the Treasurer typing them, for payments made through Pamora.
* ADR-034 §8 now points here. The Payments channel can be configured but not switched on.
