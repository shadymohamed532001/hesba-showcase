<div align="center">

<img src="images/icon.png" width="110" alt="Hesba app icon" />

# Hesba | حِسبة

**One system for shops that handle cash collection, e-wallets and bill payments in Egypt.**

Desktop, Android and iOS from a single Flutter codebase, backed by NestJS and PostgreSQL.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

</div>

> **This is a showcase repository.** Hesba is a commercial product running in production, so its source code is private. This page shows what the system does and how it is built.

<img src="images/cover.png" alt="Hesba dashboard on desktop and mobile" />

## The problem

A payment shop moves money through many places at once: a cash drawer, Fawry and company accounts, several e-wallets, InstaPay, card machines and collection agents. When each one is tracked in a separate notebook, a missing amount is hard to find.

Hesba records every movement once, links it to the account it came from, and updates the rest of the system automatically.

## A look inside

*These images are designed from the real interface and use demo data.*

### Dashboard
<img src="images/dashboard.png" alt="Dashboard with cash balance, pending amounts, available balance, commissions and latest movements" />

### Automatic wallet sync
<img src="images/auto-sync.png" alt="A transfer SMS is read, reviewed with a countdown, then recorded" />

### Wallets and InstaPay
<img src="images/wallets.png" alt="Wallet balances with daily and monthly limits" />

### Mobile app
<img src="images/mobile.png" alt="Dashboard, wallets and sync review on three phones, in light and dark themes" />

### Reports
<img src="images/reports.png" alt="Reports page in dark theme with a daily summary" />

### Inventory
<img src="images/inventory.png" alt="Phone and accessory stock with quantities, cost and selling price" />

## Features

| Area | What it does |
| --- | --- |
| **Central cash drawer** | Actual balance, amount available after pending commitments, internal transfers and daily closing |
| **Fawry and companies** | Balance, top-ups, commissions and history for each account |
| **E-wallets and InstaPay** | Multiple wallets with daily and monthly limits, and commissions calculated on the server |
| **Agent collections** | Immediate or pending receipts, settlement and documented reversals |
| **Inventory and sales** | Phones, accessories, purchases, sales and stock movement |
| **Reports and permissions** | Reports for the owner, with control over what each employee can see and do |
| **Automatic wallet sync** | Reads transfer SMS messages, matches them to the right account and records them, or sends unclear ones to an employee for review |

The interface is in Arabic and English, with light and dark themes.

## Architecture

```mermaid
flowchart LR
    A[Flutter app<br/>Windows, macOS, Linux<br/>Android, iOS] -->|HTTPS| B[NestJS REST API]
    C[Transfer SMS<br/>Android or iPhone Shortcuts] -->|Per-device key| B
    B --> D[(PostgreSQL)]
```

## Engineering highlights

- **One codebase, five platforms.** The same Flutter app runs on desktop and mobile, with separate development and production environments.
- **Money rules live on the server.** The client never sends a commission value. The API calculates it and posts it with the transaction.
- **Nothing financial is silently deleted.** Mistakes are reversed with a linked entry, and accounts that have history are disabled instead of removed.
- **Duplicate protection.** The same transfer arriving twice, or from two sources, is recorded once and the other copy waits for review.
- **Privacy by design in SMS sync.** One-time codes and ads never create transactions, and messages from senders that are not linked stay on the Android phone.
- **Production operations.** Database migrations, automated workflows with GitHub Actions, and nightly backups.

## My role

I designed and built Hesba: the Flutter app, the backend API, the database and the deployment.

## بالعربي

حِسبة نظام لإدارة محلات التحصيل والمدفوعات: الخزنة، فوري والشركات، المحافظ وInstaPay، تحصيلات المندوبين، المخزون والتقارير، من شاشة واحدة على الكمبيوتر والموبايل. النظام شغّال فعليًا، والكود خاص، والصفحة دي لعرض المشروع وتفاصيله.

## Contact

**Shady Mohamed**, Flutter Developer

[LinkedIn](https://www.linkedin.com/in/shady-steha-182311230/) · [GitHub](https://github.com/shadymohamed532001)

---

© Shady Mohamed. All rights reserved. The images and text here are for viewing only.
