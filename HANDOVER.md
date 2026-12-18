# Handover

Everything the Ummatically website runs on, and how to pass it to the client.

Work through it in order. Steps 4–7 must happen in sequence — each depends on
the one before. Budget an hour, plus waiting time on the domain transfer.

*Last checked against the live site and backend on 18 December 2026.*

---

## 1. What exists

Six separate accounts keep this site running. All six have to end up in the
client's hands, or the site stays dependent on you forever.

| What | Where it lives | Why it matters |
|---|---|---|
| Domain `ummatically.co.uk` | Hostinger | The address. Renews yearly — if it lapses, the site goes dark |
| Hosting | Netlify, project `ummatically` | Serves the site, issues the HTTPS certificate |
| Source code | GitHub `sha1sheikh/ummatically` | Netlify rebuilds automatically on every push here |
| Bookings spreadsheet | Google Sheets | Every booking, payment and attendee |
| Booking backend | Google Apps Script, *Ummatically Bookings* | Takes bookings, sends emails, talks to Stripe |
| Payments | Stripe, *Muslims of Ihsan* | Takes the money |

**Nameservers are at Netlify** (`dns1–4.p05.nsone.net`), so DNS is managed in
Netlify, not Hostinger. Hostinger only holds the registration now.

---

## 2. Deal with these first

### 2a. Five dates on sale have already passed — live problem

As of 18 December the site offers seven taster dates, and only **26 and 27
December** are still ahead. These five are in the past and can still be booked:

| Date | Places taken |
|---|---|
| Sat 31 Oct | 6 |
| Sun 8 Nov | 0 |
| Sat 21 Nov | 0 |
| Sat 5 Dec | 2 |
| Sun 13 Dec | 0 |

Somebody can pay today for a day that has gone. Decide whether to replace them
with new-year dates or simply remove them, then edit `data-event-sessions` on
the Book Now button in `index.html` (§10 explains how).

Leave their rows in the spreadsheet. 31 Oct and 5 Dec hold real attendees.

### 2b. Confirm `SITE_URL` points at the live domain

The backend builds Stripe's return links and the links inside booking emails
from a script property called `SITE_URL`, and fetches `waiver.pdf` from it to
attach to every confirmation. Get it wrong and payers land on the wrong
address and the waiver stops attaching. It was first set before the domain
existed. It looks right — the nightly sync has been reading the live site
successfully — but the old Netlify address serves the same page, so that is not
proof. **Check it by eye:**

1. Apps Script → **⚙ Project Settings** → **Script Properties**
2. `SITE_URL` must read exactly `https://ummatically.co.uk/`, trailing slash and all
3. If you change it: **Deploy → Manage deployments → ✏️ edit → Version: New
   version → Deploy**. Changing the property alone does nothing until you redeploy.

### 2c. One customer may still be unresolved

`UMM-2609-PP2P` — joseph abdel-salam, `info@bueninternational.co.uk`, £75,
booked 10 September against the old July event, Stripe session expired. Check
whether this was ever settled. Either take payment or refund and cancel, so you
do not hand over a live problem.

### 2d. Re-run `setUp`

The spreadsheet was last built by version `2026-10-05.24`; the deployed code is
`2026-10-12.27`. Open the Apps Script project, pick `setUp` from the function
dropdown and **Run**. It is safe — it never deletes bookings, and it repairs the
Summary tab's formulas.

### Already done — no action needed

- ✅ **Stripe is in live mode.** `?action=ping` reports `"stripe":"live"`
- ✅ **Capacity is set** — 15 on every taster date
- ✅ **The old July events** are off the Events tab

---

## 3. Stripe

Money first. Everything else is recoverable; a payment account in the wrong
name is a mess.

1. Log in and confirm the **Muslims of Ihsan** account is registered to the
   client's business details and **the client's bank account** — not yours
2. If it is in your name, the client must open their own. Stripe cannot
   transfer an account between owners: a new account means a new secret key,
   which then has to go into the script's `STRIPE_SECRET_KEY` property
3. Add the client as an **Administrator**: **Settings → Team → Add member**
4. Once they have accepted and can log in, remove yourself

> ⚠️ **Never send the Stripe secret key by email or WhatsApp.** It can charge
> cards and issue refunds. See §9 for handing credentials over safely.

---

## 4. The spreadsheet

1. Open the bookings spreadsheet → **Share**
2. Dropdown next to the client's address → **Transfer ownership**
3. They accept by email
4. Keep yourself on as **Editor** for now — you need access for §5

---

## 5. The booking backend — the important one

**Read this section before starting it.** It is the step most often missed, and
the consequences are invisible until something breaks.

The Apps Script project sits in **your** Google Drive and runs as **your**
Google account. That means:

- Booking confirmations reach customers **from your personal Gmail address**,
  against **your** daily sending limit
- Four background jobs run under **your** account: the payment sweep every 5
  minutes, the directory rebuild hourly, the website sync at 4am, the digest at 7am
- If you ever lose that account, **the entire booking system stops**

**Moving the file is not enough, and this is the trap.** A deployment keeps
running as whoever *deployed* it, and triggers belong to whoever *installed*
them. Transfer the file and the emails still come from you. The client has to
create their own copy.

**In the client's Google account:**

1. [script.google.com](https://script.google.com) → **New project**, named
   **Ummatically Bookings**
2. Paste in the whole of `apps-script/Code.gs` from the repository
3. **⚙ Project Settings** → tick **Show "appsscript.json" manifest file**, then
   replace that file with `apps-script/appsscript.json` from the repository
4. **Script Properties** — add:
   - `SITE_URL` = `https://ummatically.co.uk/`
   - `STRIPE_SECRET_KEY` = the live key from Stripe
   - `SPREADSHEET_ID` = the id of the transferred spreadsheet, if it differs
     from the one in the code
   - `NOTIFY_EMAIL` = the client's address — **see §9**, or the 7am digest keeps
     coming to you forever
5. Run `setUp`, accepting the permission prompts. Google warns that it is an
   unverified app; that is normal for your own script — **Advanced → Go to
   Ummatically Bookings**
6. Run `installTriggers`
7. **Deploy → New deployment → Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
8. Copy the `/exec` URL — **this is new and different from the old one**

**Then, in your Google account:** open the old project, **Deploy → Manage
deployments → Archive**, and delete its triggers (⏰ **Triggers** in the left
sidebar). Skip this and both copies keep running: customers get everything twice.

---

## 6. Point the site at the new backend

1. In `index.html`, find `window.UMMATICALLY_BOOKING` — **line 2106**
2. Replace the `endpoint:` value with the new `/exec` URL from §5
3. Commit and push — Netlify redeploys within about a minute

**Test it end to end before going further:**

- Open `https://ummatically.co.uk`, click **Book Now**, submit a real booking
- A row appears on **Pending payment** in the spreadsheet
- Pay through Stripe
- The booking moves to that date's own tab, marked **Paid**
- The confirmation email arrives **from the client's address**, not yours
- Delete the test row afterwards, and refund the test payment in Stripe

Do not continue until this passes. Everything after here is harder to undo.

---

## 7. Code, hosting and domain

### GitHub

**Settings → General → Danger Zone → Transfer ownership.** The client needs a
free GitHub account first. Netlify's connection survives the transfer, but
re-check it afterwards.

### Netlify

Netlify cannot transfer a site between personal accounts directly. Either:

- **Simplest:** the client makes a Netlify account, you add them to the team
  (**Team settings → Members**), then remove yourself; or
- **Cleanest:** the client creates their own Netlify site from the transferred
  GitHub repo, then you move the domain across and delete your old site

Whichever you pick, **Netlify holds the DNS**, so move the domain within Netlify
at the same time — otherwise the site goes down.

### Domain

Hostinger: **Domains → ummatically.co.uk → Transfer**. You will need the
auth/EPP code from the domain's settings. `.uk` transfers usually complete
within a day. **Do not touch the nameservers** — they must stay on
`dns1–4.p05.nsone.net` throughout, or the site goes offline.

Alternatively leave the domain where it is and transfer the Hostinger login.
Less tidy, zero risk of downtime. Either way, make sure the client knows the
renewal date and that auto-renew is on.

---

## 8. Who maintains it afterwards

The honest answer, so the client is not surprised.

**Most of what changes is events** — dates, prices, places. Today each of those
is an edit to `index.html`. Roughly a third of all the changes this site has
ever had were exactly that. It is the one thing that will keep pulling someone
technical back in.

Three ways to handle it, best first:

1. **Move events into the spreadsheet.** The site already asks the sheet how
   many places are left on every page load; extending that to carry the title,
   date, price and poster means the client adds a row and the website updates
   itself. About a day's work. After it, code changes are only for design.
2. **Claude Code on the web — [claude.ai/code](https://claude.ai/code).**
   Nothing to install; it connects to the GitHub repo and takes plain English.
   If someone tried the terminal version and gave up, this is the one to try.
3. **A visual editor on the existing site** (Decap CMS). Free, keeps everything
   else as it is. More moving parts than option 1.

**WordPress is not recommended.** The booking system — form, Stripe checkout,
capacity limits, confirmation emails, spreadsheet — is custom and does not come
across. It would have to be rebuilt with paid plugins, cost money monthly, and
need security updates forever. A static site has nothing to hack.

---

## 9. Handing over the credentials

Don't send passwords or the Stripe key over email, WhatsApp or a text file.

Use a password manager's secure share (Bitwarden Send, 1Password and Proton
Pass all do this free) set to expire after viewing. Or sit with the client while
they type in their own new passwords.

Have the client **change every password and turn on two-factor authentication**
on all six accounts once they are in. That is the real handover — not the
sharing, the changing.

---

## 10. What the client needs to know

Give them this alongside `SETUP.md`, which covers day-to-day running in detail.

**The website.** One page. To change wording, prices, dates or photos, edit
`index.html` in GitHub and it is live in about a minute. No build step, nothing
to install.

**Bookings.** Someone fills the form → they go **straight to Stripe** → they pay
→ the booking lands on that date's own tab marked **Paid** and the confirmation
email sends. Between the form and the payment the booking waits on **Pending
payment**, and **that place is held** — it counts against capacity so nobody
takes the same last seat twice. A hold nobody pays is marked **Expired** after
two days and the place returns to the pool.

**Emails.** The person booking gets exactly one, after they pay. **The
organisers get no email per booking** — it is all in the spreadsheet as it
happens. Two things still email them: the 7am digest, and an `[ACTION NEEDED]`
alert when money arrives that cannot be matched to a booking. Setting
`OWNER_ALERTS` to `all` turns per-booking emails back on.

**Adding or changing an event.** Edit the event's card in `index.html` and push.
The 4am sync picks it up, or run `syncEventsFromSite` by hand to do it now. For
a series of dates, edit `data-event-sessions` on the Book Now button —
`SETUP.md` has the format.

**Removing an event.** Take it off the website first; that alone makes it
unbookable. To take it out of the spreadsheet too, set a `RETIRE_EVENT_ID`
script property to the event id and run `retireEvent`. **It refuses if anybody
has booked** — a past event with attendees stays, because that is the record of
who was there and what they paid.

**Capacity** is set on the website, with `data-event-capacity` on the Book Now
button, and the sync copies it into the Events tab. A full event's button
becomes an inert "Fully booked".

**What it costs.** Netlify and Google are free at this size. Hostinger charges
yearly for the domain. Stripe takes a cut per transaction.

**The waiver.** `waiver.html` and `waiver.pdf` must stay identical. The PDF is
generated from the HTML and attached to every booking email. Change the wording
and both need regenerating.

**Personal data.** The form collects names, phone numbers, emergency contacts
and health information. That is UK GDPR territory: keep the spreadsheet
restricted to people who need it, don't copy it around, and keep
`privacy.html` accurate.

---

## 11. Cleaning up

Once the §6 test passes and the client confirms they are in:

- [ ] Remove yourself from Stripe
- [ ] Archive your old Apps Script deployment and delete its triggers
- [ ] Remove yourself from the spreadsheet, or stay as Viewer if they want support
- [ ] Remove yourself from Netlify and GitHub
- [ ] **Take your address out of the alert list.** `DEFAULT_OWNERS` in `Code.gs`
      still reads `abuobaydahalyafawe@gmail.com, shawon.sheikh247@gmail.com`.
      Either edit that line and push, or set a `NOTIFY_EMAIL` script property to
      the client's address, which overrides it without a code change
- [ ] Confirm the old GitHub Pages copy at `sha1sheikh.github.io/ummatically` is
      retired, so there is no stale duplicate of the site

---

## 12. Still open

- **Five past dates still on sale** (§2a) — the one live problem
- **`UMM-2609-PP2P`** may still be unresolved (§2c)
- **`setUp` not re-run** since the last code changes (§2d)
- **The Winter Special poster** prints "18TH OCT – 27TH DEC", but the 18 October
  date was dropped. The card's own text is right; the artwork is not. It needs
  re-exporting from Canva
- **Three leftover rows** in the Events tab, none bookable and none harmful:
  `womens-taster-day-2026-09-20` and `womens-taster-day-2026-10-03` (no capacity,
  nothing booked) and `womens-taster-day-jul-2026` (test data). `retireEvent`
  clears them
- **`uk-retreat-oct-2026`** stays in the sheet deliberately — 17 people paid for it
