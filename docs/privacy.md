# Privacy and consent

Tableback collects personal data for marketing. If you self-host it, **you are the data controller**: you decide what is collected and you are responsible for following the law where your customers live (for example Malaysia's PDPA 2010, or the GDPR for customers in the EU or UK). This page is an engineering checklist, not legal advice.

## What the software does

| Requirement       | How Tableback handles it                                                                                                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Explicit opt-in   | The consent checkbox is never pre-ticked. The API rejects a signup unless `marketingConsent` is `true`.                                                                                                              |
| Proof of consent  | Each customer stores `consent_at`, `consent_text_version` and `consent_source`. Bump `CONSENT_TEXT_VERSION` in `packages/contract` whenever the wording changes.                                                     |
| Easy opt-out      | Every marketing message carries an unsubscribe link, and email adds `List-Unsubscribe` and one-click headers. The link works without login or JavaScript.                                                            |
| Honour opt-out    | Broadcasts and automations skip customers with `unsubscribed_at` set or no consent.                                                                                                                                  |
| Data minimisation | Only name and email are required. Phone and birthday are optional, and birthday is month and day only.                                                                                                               |
| Review requests   | Sent to every customer after a visit. Tableback never hides the review link from unhappy customers, because Google's policy prohibits review gating. Low ratings can additionally be offered a private feedback box. |
| Deletion          | Planned: an owner action to delete a customer and their messages ([`data.md` D-3](../maintainer/phases/data.md)).                                                                                                    |

## What you must do as the operator

- Show a short privacy notice on the signup form saying who you are, what you collect, why, and how long you keep it.
- Keep your own Cloudflare and email-provider accounts secure (two-factor on both).
- Answer access and deletion requests from your customers.
- WhatsApp is an optional marketing channel on top of email. Operators who enable it must obtain Meta Cloud API approval, use approved templates, and record consent per channel. Unsubscribe links and `unsubscribed_at` checks apply to every channel, not just email. Email remains the default and only required channel.
