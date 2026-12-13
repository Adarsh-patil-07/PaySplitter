<div align="center">
  <img src="./assets/icon-publish.png" width="112" alt="PaySplitter Logo" />

  <h1>PaySplitter</h1>

  <p>
    <strong>Group Expense Splitting, Trip Route Tracking &amp; Verified UPI Settlements</strong><br />
    A private, ad-free app built to track shared budgets, map every stop, and close group balances with two-way payment proof.
  </p>

  <p>
    <a href="https://play.google.com/store/apps/details?id=com.adarsh.paysplitter">
      <img src="https://img.shields.io/badge/Google_Play-Android-0F9D58?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" />
    </a>
    <a href="https://paysplitter-ai.netlify.app/">
      <img src="https://img.shields.io/badge/Open_Web_App-iPhone_%26_Desktop-111827?style=for-the-badge&logo=apple&logoColor=white" alt="Open Web App for iPhone" />
    </a>
  </p>
</div>

<p align="center">
  <img src="./assets/Pay-Splitter-Banner.PNG" alt="PaySplitter App Preview" width="100%" />
</p>

---

## About PaySplitter

**PaySplitter** is a group expense management and settlement app designed for trips, treks, roommates, and shared events. Instead of juggling chat messages, spreadsheets, and payment apps, every member logs expenses in one shared workspace while PaySplitter handles the math, tracks trip spending in real time, and guides the group through verified UPI payouts.

PaySplitter is **proprietary software** (not open source). This repository hosts the official product overview and documentation.

---

## Why PaySplitter?

Splitting money with a group usually breaks down in the same few places. PaySplitter solves each one directly:

| Common Problem | How PaySplitter Solves It |
| :--- | :--- |
| **Messy back-and-forth math** | Automatically simplifies debts so everyone settles up in the fewest possible payments. |
| **"I already sent it" confusion** | Uses a two-way verification handshake — balances only close after the receiver confirms receipt. |
| **Delayed or disputed transfers** | A built-in **Not Received** flag highlights unconfirmed payments without altering group totals. |
| **Scattered trip plans &amp; budgets** | Combines a shared **Digital Pot**, category analytics, and an interactive **Route Map** inside each trip. |
| **No signal while travelling** | Works completely offline; all expenses and settlements sync automatically when connectivity returns. |
| **Cluttered, ad-heavy trackers** | Clean, distraction-free experience with zero third-party ads or tracking scripts. |

---

## Who It Is For

* **Group Trips &amp; Road Trips** — Manage shared fuel, stays, food, trekking gear, and route stops together.
* **Roommates &amp; Flatmates** — Track monthly rent, utilities, groceries, and recurring household bills.
* **Friends &amp; Events** — Split dinners, parties, outings, and weekend plans without awkward follow-ups.
* **Shared Pool Budgets** — Collect contributions upfront into a **Digital Pot** and track every rupee spent from it.

---

## How It Works

1. **Create or Join a Group** — Start a trip or shared group, then invite members using a shareable link, 6-digit group code, or email.
2. **Log Expenses** — Add bills with categories, payer, date, and split rules (equal, exact amount, percentage, custom shares, or member exclusions). You can also pay directly from the group's **Digital Pot**.
3. **Track Balances, Analytics &amp; Route** — View who owes whom, individual contributions, personal spending breakdowns, and live route stops with distances and ETAs.
4. **Settle via Verified UPI** —
   * **Pay:** Tap **Pay Now** to open Google Pay, PhonePe, Paytm, or BHIM with the recipient's UPI ID, amount, and note pre-filled — or generate a scannable UPI QR code.
   * **Mark as Paid:** The sender notifies the group that the payment has been sent.
   * **Confirm or Dispute:** The receiver checks their bank account and taps **Confirm Received** to permanently close the debt, or **Not Received** to flag it for mutual review.
5. **Audit &amp; Export** — Check completed transactions anytime in **Paid Status**, or export a formatted PDF report offline.

---

## Key Features

### Splitting &amp; Balances
* **Smart Debt Simplification** — Minimizes the total number of transfers needed to settle a group.
* **Flexible Split Modes** — Split equally, by exact amounts, by percentages, by custom shares, or exclude specific members from any bill.
* **Digital Pot** — Track pooled upfront contributions alongside expenses funded from the pot.
* **Categories, Search &amp; Filters** — Tag expenses (*Food, Travel, Stay, Shopping, Fuel, Entertainment*) and filter history by date or member.
* **Custom Member Profiles** — Configure names, avatars, and default UPI IDs for each member.

### Verified UPI Settlements &amp; Records
* **1-Tap Direct UPI** — Launches Google Pay, PhonePe, Paytm, or BHIM with payment details pre-filled.
* **Dynamic UPI QR Vouchers** — Generate high-resolution QR codes for in-person scanning or save them to your gallery.
* **Two-Way Dual Verification** — Prevents false closures by requiring recipient confirmation before settling a balance.
* **Dispute Safeguard** — Flags unreceived or delayed payments in red without corrupting the group ledger.
* **Permanent Settlement Ledger** — Full audit trail in **Paid Status** with payment IDs (`Pay #1`, `Pay #2`), timestamps, members, and amounts.

### Trip Planning, Insights &amp; Sync
* **Interactive Route Map** — Add stops, view total distance and estimated travel time, reverse routes, and track live journeys.
* **Spend Analytics** — Personal spending breakdown, top spender, top category, largest expense, and category split visualization.
* **Real-Time Cloud Sync** — Powered by Google Sign-In and Firebase so updates appear across devices immediately.
* **1-Link &amp; Code Group Sharing** — Invite friends via share link, 6-digit code, or email.
* **Actionable Push Notifications** — Instant in-app alerts for new expenses, sent payments, verification reminders, and confirmations.
* **Offline Mode** — Add expenses, view balances, and export PDFs without internet; syncs automatically when reconnected.
* **Multi-Currency Support** — Switch between currencies (`INR ₹`, `USD $`, `EUR €`, `GBP £`, `AED د.إ`, `JPY ¥`, and more) directly from the dashboard.
* **1-Click Offline PDF Reports** — Generate printable trip statements containing totals, member shares, itemized bills, and verified receipts.

---

## Privacy &amp; Data Security

* **Private Group Data:** Expense records and settlement statuses are strictly scoped to each group's members.
* **Authenticated Access:** Secured with Google Sign-In and Firebase Authentication.
* **Zero Ads &amp; Zero Trackers:** No third-party ad networks, popups, or invasive analytics scripts.
* **Client-Side Exports:** PDF reports and UPI QR codes are generated directly on your device.

---

## Availability

| Platform | Access | Notes |
| :--- | :--- | :--- |
| **Android** | [Download on Google Play](https://play.google.com/store/apps/details?id=com.adarsh.paysplitter) | Native Android app |
| **iPhone &amp; Web** | [Open Web App](https://paysplitter-ai.netlify.app/) | Runs in Safari / desktop browsers; on iPhone, tap **Share → Add to Home Screen** for an app-like experience |

---

## Technology Overview

* **Application Layer:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Mobile Packaging:** Capacitor (Android release builds)
* **Cloud &amp; Identity:** Firebase Authentication (Google Sign-In) &amp; Cloud Database
* **Maps, Charts &amp; Exports:** Interactive mapping, client-side PDF synthesis, and vector QR generation

---

<p align="center">
  <strong>Designed &amp; Built by Adarsh Patil</strong><br />
  <sub>© PaySplitter. All rights reserved. Proprietary software — not licensed for redistribution or modification.</sub>
</p>
