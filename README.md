# Aksat

**Installment sales for shops, from the storefront to the last payment.**

Many shops sell appliances and phones in monthly installments, and follow them on paper. Aksat gives them a store where every price reads by the month, and a back office that works out the schedules, records the payments and shows who is late.

![The Aksat store](screenshots/store.jpg)

This repository presents the project. The source code is private; I'm happy to walk through it on a call.

**[Live store](https://aksat.netlify.app)** · [Project page](https://amarselmani.github.io/work/aksat/) · [Contact me](https://amarselmani.github.io/#contact)

## What it does

| The store (French and Arabic) | The back office (French) |
|---|---|
| Catalogue priced by the month or in total | Requests as they arrive |
| Simulator for the term and the down payment | Contracts, schedules, receipts, daily cash report |
| Request in a few taps, no account | Late payments and WhatsApp reminders |
| Tracking with a code and a phone number | Dashboard for any period, journal of who did what |

![The dashboard, on example data](screenshots/dashboard.jpg)

![A contract and its schedule, on example data](screenshots/contract.jpg)

<p>
  <img src="screenshots/phone.jpg" width="24%" alt="The store on a phone">
  <img src="screenshots/simulator.jpg" width="24%" alt="The monthly payment simulator">
  <img src="screenshots/tracking.jpg" width="24%" alt="Tracking a request">
  <img src="screenshots/arabic.jpg" width="24%" alt="The store in Arabic">
</p>

## The hard part: money that always adds up

- **Exact to the cent.** Amounts are stored as whole cents. The last month absorbs the rounding, so a schedule always equals the financed amount.
- **Nothing is erased.** A returned check is reversed with its reason. Contract, payment and price changes go to a journal.
- **The oldest month is paid first,** recomputed from the payments that stand.
- **Prices are read again on the server.** What the browser sends is never trusted.
- **Four roles** (owner, manager, sales, cashier), enforced by the database itself through row level security. The interface only hides the buttons.

31 automated tests check these rules on a real PostgreSQL engine at every change.

## Built with

Next.js · React · TypeScript · Supabase (PostgreSQL, Auth, Storage, Realtime) · Netlify

## Known limits

- It runs on an example shop in Messina, Italy, with prices in euros and example data. No shop uses it in production yet.
- No online payment yet.
- The back office is in French only.

---

Designed and built by [Mohamed Amar Selmani](https://amarselmani.github.io). © 2026, all rights reserved.
