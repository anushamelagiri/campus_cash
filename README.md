# CampusCash — Student Expense Tracker

**CampusCash** is a mobile-first personal finance and expense tracking application designed specifically for college and university students. Built to simplify budgeting around monthly allowances, pocket money, and recurring campus expenses, it helps students log, categorize, and analyze daily spending in Indian Rupees (₹) from a clean, distraction-free interface.

The UI and product concept are prototyped in [Figma](https://www.figma.com/design/QKtTj3h55OKq9DzShx3Csx/Anusha-Melgiri-s-team-library?node-id=0-1&p=f&t=LvRcCizxELJ3LjWE-0) using **iPhone 13 & 14** frames, pairing a navy and royal blue palette with structured typography and starter web/landing-page explorations.

## Key Features

- **Budget Overview:** Displays monthly budget targets (e.g., ₹15,000), total spent, remaining balance, and daily spending guidance for the active billing cycle.
- **Visual Analytics:** Includes pie/category breakdowns and recent spending trend charts (such as 7-day activity) to highlight where money goes fastest.
- **Quick Expense Entry:** Lets students log items with a description, amount in ₹, category, and date—covering everyday entries like canteen lunches, printouts, textbooks, bus passes, and hostel rent.
- **Category Filtering:** Filter expenses across **ALL**, **Food**, **Transport**, **Fun**, and **Other** to audit specific habits at a glance.
- **Onboarding & Access:** Conceptually supports welcome/start screens, sign-in options (Google, Facebook, Email, or direct login), and multi-device readiness.

## Design System & Assets

| Token / Element | Details |
| --- | --- |
| **Target Frames** | iPhone 13 & 14 mobile layouts + responsive landing/start page concepts |
| **Typography Styles** | Header 1 (`34/Auto`), Header 2 (`20/Auto`), Body (`13/Auto`) |
| **Accent Color Styles** | Fuschia, Iris (paired with navy/royal blue surfaces and clean white cards) |
| **Starter Web Files** | Single-file HTML/CSS landing and starting page prototypes (`index.html`) |

## Repository Contents

- `index.html` — Starter front/starting page prototype for CampusCash (if included in your local workspace).
- Design references & UI mockups — Welcome screen concepts, mobile framing, and expense dashboard layouts.

## Getting Started (Web Preview)

1. Clone or download the repository to your machine.
2. Open `index.html` directly in any modern browser (or serve it with a local static server such as `python3 -m http.server`).

## Roadmap & Future Enhancements

- State management and local/cloud persistence (`localStorage`, SQLite, or backend API).
- UPI/SMS/bank statement import and receipt scanning.
- Shared hostel/roommate expense splitting and monthly exportable reports.
