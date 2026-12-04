# ModelOps — Personal Modeling & Financial Bento ERP

**Live Demo:** [yaroslavabranytska-cmyk.github.io/modelops](https://yaroslavabranytska-cmyk.github.io/modelops/)

ModelOps is a custom, cloud-synchronized Enterprise Resource Planning (ERP) web application designed specifically for freelance fashion models. Built with a modular **Japanese Bento Grid** architecture, it consolidates booking schedules, multi-currency financial tracking, agency representation, deliverables management, and portfolio curation into a single responsive dashboard.

---

## Key Features & Capabilities

* **Multi-Currency Financial Ledger:** Tracks booking fees across **EUR (€)**, **USD ($)**, and **UAH (₴)**, automatically calculating net payouts after agency commissions (`20%–30%`) and converting totals into a unified base currency KPI overview (*Pending, Invoiced, Processing, Paid, Overdue*).
* **Real-Time Multi-Device Sync:** Powered by **Google Firebase Firestore**, allowing seamless, instant synchronization between desktop (MacBook) and mobile (iPhone) workflows.
* **Privacy-First Architecture & Public Showcase Mode:** Hosted publicly on GitHub Pages while keeping personal financial data strictly private. Unauthenticated visitors see an anonymized placeholder showcase (`Your Name`, `Your Location`, `Agency Name`, `Brand Name`), while real personal records are gated behind **Firebase Google OAuth** and **Firestore Security Rules** restricted exclusively to the owner's authorized email accounts.
* **Deliverables & Portfolio Management:** Integrated photo delivery pipeline (*Waiting for Previews, Selection, Retouching, Delivered*) with cloud link storage, alongside a filterable portfolio gallery supporting *Editorial, Runway, Commercial, Beauty,* and *TFP* categories.
* **Operational Automation:** One-click **Apple Calendar (`.ics`)** schedule export, instant **PDF Invoice** generation with IBAN requisites, one-tap Comp Card spec copying, JSON backup/restore, and an optional toggleable **Schengen Zone 90/180-Day** travel compliance tracker.

---

## Development Process & Architecture

1. **Product Scoping & UX Design:** Identified key administrative friction points in international freelance modeling (fragmented agency communications, multi-currency commission math, and deliverable tracking) and designed a high-contrast Bento Grid interface combining *Obsidian*, *Oxblood/Burgundy*, and *Pastel Sky* visual accents.
2. **Frontend Engineering:** Built as a lightweight, zero-build single-page application using **HTML5**, **Tailwind CSS**, **Lucide Icons**, and modular **Vanilla JavaScript (ES6+)** with client-side image compression (`HTML5 Canvas`) for fast storage.
3. **Cloud Database & Synchronization:** Migrated from local browser storage (`localStorage`) to **Firebase Cloud Firestore** (`onSnapshot` real-time listeners) to achieve instant cross-device state parity.
4. **Access Control & Security Hardening:** Implemented **Firebase Authentication (Google Sign-In)** paired with server-side **Firestore Security Rules** and sanitized default state templates so the repository can remain open-source and publicly hosted without exposing sensitive financial or legal records.
5. **Deployment:** Configured continuous static hosting via **GitHub Pages** directly from the `main` branch.

---

## Tech Stack

* **Frontend:** HTML5, Tailwind CSS, JavaScript (ES Modules), Lucide Icons
* **Backend & Auth:** Google Firebase (Cloud Firestore, Firebase Authentication)
* **Hosting & Version Control:** GitHub & GitHub Pages
