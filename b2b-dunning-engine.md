# B2B Dunning Engine

![B2B Dunning Engine](b2b-dunning-engine.jpg)

When a subscription payment fails, someone has to chase it. This back-end service opens a case for each unpaid invoice, sends timed reminders and gives the customer a secure link to update their payment details.

**AU$4,500 (about US$2,950), or make an offer.** Sold once, to one buyer, with the full source code and a signed sale agreement.

[Product page](https://keepingupwiththejsons.online/b2b-dunning-engine) | [Demo video](https://keepingupwiththejsons.online/videos/B2B_Dunning_Engine_Demo.mp4) | [Test report](https://keepingupwiththejsons.online/proofs/U05_Proof_of_Testing.pdf) | [Spec sheet](https://keepingupwiththejsons.online/docs/b2b-dunning-engine-spec-sheet.pdf) | [Sale agreement terms](https://keepingupwiththejsons.online/docs/b2b-dunning-engine-sale-agreement-terms.pdf)

## What you get

- Takes payment events from Stripe, or other billing systems by webhook
- Reminders by email, SMS and WhatsApp, up to six rounds
- Signed payment-update page with your own branding, valid 72 hours
- Stops for review if a send result is unclear, so customers aren't messaged twice
- Recovery analytics and separate API keys per tenant
- 44 automated tests and full documentation

Built with Python 3.12, FastAPI, PostgreSQL and Redis.

## Proof you can check before you pay

- Demo video (1 min 58 sec) recorded from the exact zip you'd receive
- 44 automated tests passed, 0 failed, 1 skipped
- 24 of 24 recorded steps passed
- 12 screenshots and a full test report
- The zip's fingerprint is in the corner of every video frame, so you can confirm you got the same files

Tested with [SoftProof](https://github.com/withtheJSONs/softproof), a tool I made myself, not an outside certifier.

## Limits

API only, with no dashboard. It sends reminders and doesn't retry the card itself. One Stripe account per installation. The demo used Stripe test mode and a stand-in for email. Real email, SMS, WhatsApp and Stripe's Customer Portal page weren't shown.

This is new software with no customers or revenue yet. You're buying the finished code.

## How the sale works

1. **Check it before you pay.** Watch the demo video and read the [spec sheet](https://keepingupwiththejsons.online/docs/b2b-dunning-engine-spec-sheet.pdf), [test report](https://keepingupwiththejsons.online/b2b-dunning-engine/report) and [sale agreement terms](https://keepingupwiththejsons.online/docs/b2b-dunning-engine-sale-agreement-terms.pdf). The code itself is never sent before payment.
2. **We both sign.** I fill in the sale agreement with your details and the price. It lists exactly what the product does, what it doesn't do and the fingerprint of your zip.
3. **You pay once.** One bank transfer, straight to me. No escrow, no middleman and no recurring fees.
4. **You get the files.** Once your payment clears, I send the exact tested zip with the full source code, setup scripts and documentation.
5. **You check it.** You have 10 business days. If a feature the agreement guarantees is missing or doesn't work, tell me, and I have 14 business days to put it right. If I can't, you can have your money back. Changing your mind isn't a reason for a refund.

This is a short summary. The signed sale agreement is what counts, and nothing here takes away rights the law says can't be taken away.

## Ask about it or make an offer

- [Open an issue here](https://github.com/withtheJSONs/products/issues/new?title=B2B%20Dunning%20Engine) (public)
- [Send a private message](https://keepingupwiththejsons.online/#form)
- Message [@withtheJSONs on X](https://x.com/withtheJSONs)

[See all 15 products](README.md)

The source code isn't public. © 2026 keeping up with the JSONs. All rights reserved.
