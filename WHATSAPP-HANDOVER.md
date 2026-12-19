# WhatsApp handover messages

Copy-paste ready. Send in order. Nothing here contains a password or a key —
see "Before you send" for how those go across.

---

## Before you send anything (your side)

1. **Decide the five past dates.** 31 Oct, 8 Nov, 21 Nov, 5 Dec and 13 Dec are
   still bookable on the live site. Someone can pay today for a day that has
   gone. Either remove them or replace them with new-year dates before you hand
   over — don't make this their first job.
2. **Make them a GitHub co-owner** (you've done this) and **transfer the repo
   to their account**, not just add them. Settings → General → Transfer
   ownership. Until that happens it's still your repo.
3. **Add them to the Google Sheet and the Apps Script project as an Editor**,
   then make them the **owner** of both (Sheets: Share → their name → Make
   owner).
4. **Add them to Stripe** as an Administrator, and to Hostinger.
5. **Create a restricted Stripe key** (`rk_live_`, scoped to *Checkout
   Sessions: write* only) and put the old one out of use once theirs works.
6. **Send every password and key through a password manager's expiring share**
   — Bitwarden Send, 1Password, or Proton Pass. Never over WhatsApp, email or
   SMS, even "just this once". The Stripe key is the one that can charge cards.
7. Tell them to **change all passwords and turn on 2FA** once they're in.

---

## Message 1 — the handover

Salaam, here's everything for the Ummatically website so it's fully yours.

There are *six* accounts behind it, and all six need to end up in your name or
it stays dependent on me:

1. *Domain* ummatically.co.uk — registered at Hostinger. Renews yearly. If it
   lapses the site goes dark.
2. *Hosting* — Netlify, project "ummatically". Serves the site and handles the
   HTTPS certificate.
3. *Code* — GitHub repo sha1sheikh/ummatically. Netlify republishes the site
   automatically every time anything is saved there.
4. *Bookings spreadsheet* — Google Sheets. Every booking, payment and
   attendee, including emergency contacts and health info.
5. *Booking system* — Google Apps Script, project "Ummatically Bookings". This
   is the thing that takes bookings, writes them to the sheet, emails
   confirmations and talks to Stripe.
6. *Payments* — Stripe, account "Muslims of Ihsan".

I'll send invites to all six. Accept them, then tell me and I'll make you the
owner of each one and step back.

*One thing to do straight away:* five taster dates that have already passed are
still on sale on the site (31 Oct, 8 Nov, 21 Nov, 5 Dec, 13 Dec). Someone can
pay today for a day that's gone. [Delete this line if you've already fixed it.]

*How the booking flow works,* so nothing looks like a black box:

Someone fills the form on the site → it goes straight to the Google Sheet →
they're sent to Stripe to pay → when the payment lands, the sheet marks them
paid and emails them the confirmation with the waiver attached. There's a job
that runs every 5 minutes checking Stripe for payments, and a summary email at
7am each day. You *don't* get an email for every single booking — that was
deliberate, it buried the ones that actually need a person. Everything is in
the sheet the instant it happens.

*To change anything on the site* — prices, dates, text, photos — you edit one
file, index.html, in the GitHub repo. You can do it in the browser: open the
file on github.com, click the pencil, make the change, click Commit. The site
updates itself within a minute or two. You don't need to install anything.

If you want help making changes, claude.ai/code runs in a browser — you point
it at the repo and ask in plain English. Nothing to install, no terminal.
That's how the site has been maintained.

*The money side:* Stripe has a secret key that lets the booking system charge
cards. It lives in one place only — the Apps Script project's Script
Properties. It is not in the code and never has been. I'll send you a fresh
one through a secure link, not over WhatsApp.

*Data protection:* the booking form collects names, phone numbers, emergency
contacts and health information. That's personal data under UK GDPR, so the
spreadsheet needs to stay locked down — don't share it more widely than
necessary and don't download copies onto shared machines.

Two docs in the repo explain everything in detail: HANDOVER.md (the full
checklist, in order) and SETUP.md (how the booking system works). Read
HANDOVER.md first.

---

## Message 2 — what you need back from them

A few things I need from you to finish this off:

1. Accept the six invites (GitHub, Netlify, Google Sheet, Apps Script,
   Hostinger, Stripe) and let me know when they're all in.
2. *Stripe needs your details* — bank account, business info and ID
   verification, done in the Stripe dashboard. Payouts go to whoever's bank
   account is on the account, so this is the one that genuinely matters.
3. Change every password once you're in, and turn on two-factor
   authentication on GitHub, Google and Stripe especially.
4. Tell me if you want to keep Netlify for hosting or move it. I'm on the free
   plan and it *can't add a second person* — so the cleanest options are
   either you make your own Netlify account and I point the domain at it, or we
   move hosting to GitHub Pages, which is free, has no seat limit and would be
   the same repo you already own. Happy to do either.
5. Once you're happy, I'll remove my own access and it's entirely yours.

I'll send the Stripe key and any passwords through a secure expiring link —
if you get anything like that over plain WhatsApp or email, it didn't come from
me.
