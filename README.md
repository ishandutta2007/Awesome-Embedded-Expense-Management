# Awesome-Embedded-Expense-Management

## Top Embedded Expense Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Receipt Capture, Policy Enforcement & Self-Hosted Expense Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Expense Management**. These tools help organizations capture receipts, enforce spending policies, and reimburse employees—covering everything from commercial platforms with free tiers and card-linked discounts to open-source applications that put expense tracking and reporting on your own infrastructure.

**Examples** include Ramp, Brex, Expensify, Zoho Expense, Rydoo, ezBookkeeping, and Firefly III (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted expense tracking, open-source receipt management, and community-driven financial tooling—ideal for freelancers, small businesses, and privacy-conscious teams seeking to avoid per-user SaaS fees and maintain full control over their financial data. The open-source landscape is genuinely functional: **ezBookkeeping** provides a feature-complete self-hosted finance manager with AI receipt OCR and MCP integration , while **Firefly III** offers a mature double-entry personal finance manager with a large community .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Valuation / Revenue | Pricing | Free Tier / Trial Limits | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[Ramp](https://ramp.com/)** | **$78B valuation** (~$2B+ ARR, Dec 2026) | **Free: $0/user/mo**; Plus: $15/user/mo | **Free forever** — unlimited cards, policy enforcement, auto-receipts (requires U.S. business with $25,000+ in linked bank account) | Finance teams wanting automated expense controls without per-seat fees |
| **[Zoho Expense](https://www.zoho.com/expense/)** | **~$12B+ est. valuation** (Zoho Corp: ~$1.5B / ₹12,313 Cr FY25 revenue) | **Free: ₹0**; Standard: ₹79/user/mo (annual); Premium: ₹149/user/mo (min 5 users on paid) | **Free forever** for up to **3 users** (expense reports & personal card tracking); **14-day free trial** on paid plans | SMBs already using Zoho Books or other Zoho apps |
| **[Brex](https://www.brex.com/)** | **$5.15B** (acquired by Capital One, Apr 2026) | **Essentials: $0/user/mo**; Premium: $12/user/mo | **Free forever** — global card acceptance & AI custom rules (requires U.S. EIN & incorporation) | Global teams wanting high limits and startup-friendly underwriting |
| **[Spendesk](https://www.spendesk.com/)** | **$1.1B–$1.5B valuation** ($50M–$100M+ ARR) | **~$7,600/yr avg. contract** (Vendr data; fixed monthly platform fee + variable usage fees) | **No free tier or free trial** — personalized product demo only | Mid-market European companies needing structured procurement & expense workflows |
| **[Expensify](https://www.expensify.com/)** | **~$110M–$130M market cap** ($142.1M FY25 revenue) | **Collect: $5/member/mo**; Control: $9/member/mo (card-discounted) or $18/member/mo | **Free forever** individual Submit plan (up to **25 SmartScans/mo**); **30-day free trial** on business plans | Teams wanting simple, predictable reimbursement without corporate cards |
| **[Rydoo](https://www.rydoo.com/)** | **~€17.4M est. annual revenue** (€10M–€50M range, PE-backed) | **Essentials: €8/user/mo** (annual, min 5 users); Pro: €10/user/mo | **14-day free trial** on self-serve Essentials/Pro tiers (no permanent free tier) | European companies wanting transparent per-user pricing & fair billing |

## Open-Source GitHub Projects

- **[ezBookkeeping](https://github.com/mayswind/ezbookkeeping)**  
  **The most feature-complete open-source self-hosted expense management platform.** **Lightweight and self-hosted**—runs on Raspberry Pi, NAS, or any server with Docker one-click deployment (x86 and ARM) . **Data privacy**: fully self-hosted, all financial data stored locally, with **2FA, app lock, and brute-force protection** . **AI-powered smart bookkeeping**: built-in **receipt image OCR recognition** and **MCP (Model Context Protocol) support** for integration with external LLMs . **Professional-grade accounting**: two-level account and category hierarchy, **recurring auto-transactions**, transaction image attachments, and **geolocation recording** . **Rich visualization and data analysis** with charts. **Global support**: multi-language, multi-currency, multi-timezone, dark mode, and **automatic exchange rate fetching** . **Data interoperability**: import/export **CSV, OFX, Beancount, and 10+ standard financial formats**, plus **Alipay and WeChat** bill import. **Flexible backend**: Go + Vue, compatible with **SQLite, MySQL, and PostgreSQL** . **PWA support** for native-like mobile experience . **Best for individuals and small teams** wanting a feature-rich, self-hosted expense tracker with AI capabilities and multi-currency support .

- **[Firefly III](https://github.com/firefly-iii/firefly-iii)**  
  **The most mature open-source personal finance manager with double-entry bookkeeping.** **AGPL-3.0 licensed**, **24,000+ GitHub stars and 27 million Docker pulls** . **Double-entry bookkeeping** with rigorous transaction management and rich reporting . **Budget feature** for tracking spending against planned amounts . **Self-hosted**—all data stays on your infrastructure . **Strictly single-user**—not designed for multi-user corporate expense management . **AGPL network clause** requires publishing modifications if offered as a service . **Best for individuals** wanting rigorous personal finance management—not a multi-user corporate expense tool .

- **[12Bucks](https://pypi.org/project/12bucks/)**  
  **Django-based finance and accounting app for freelancers and small businesses.** **MIT licensed** . **Income and expense tracking** by category and subcategory . **Client management** with invoice generation and email delivery . **Mileage tracking** with deductible/reimbursable tagging . **Receipt uploads** with image preview . **Year-over-year keyword-based financial summary** . **Financial statements and category summaries** . **PDF export** of invoices and reports via WeasyPrint . **Mobile-friendly Bootstrap 5 UI** . **Best for freelancers and small business owners** wanting a simple, self-hosted expense and invoicing app .

- **[Actual Budget](https://github.com/actualbudget/actual)**  
  **Local-first envelope budgeting app with a strong privacy posture.** **MIT licensed** . **Envelope budgeting**—allocate available money to categories and adjust as spending unfolds . **Desktop app** runs on Windows, macOS, and Linux without a server . **Imports** from CSV, QIF, OFX, QFX, and CAMT files . **SimpleFIN, GoCardless, and Pluggy.ai** for linked bank imports (availability depends on country/bank) . **Rules** based on repeated edits can reduce repetitive categorization . **Trade-off**: browser/mobile access and multi-device sync require a server; browser-only local use is not recommended for long-term use due to data-loss risk . **Best for individuals and households** wanting envelope budgeting with local-first data control—not a corporate expense platform .

- **[ExpenseOwl](https://github.com/Tanq16/ExpenseOwl)**  
  **Minimalist, self-hostable personal finance tracker.** **Designed for homelab deployment** with a clean UI and **offline operation** . **Multi-architecture Docker images** with persistent storage mount . **Best for homelab users** wanting a simple, beautiful expense tracker with minimal setup .

- **[Cashbook](https://github.com/)*  
  **Open-source bookkeeping for individuals and small businesses.** **Multi-account support**—differentiates it from ExpenseOwl . **Docker deployable** . **Best for small businesses** needing multiple accounts in a self-hosted expense tracker .

### Additional Strong Open-Source Options

- **Akaunting** (GPL-3.0) — **Open-source accounting software for individuals and small businesses** wanting a free, self-hosted alternative to QuickBooks or Xero. **Invoicing, billing automation, expense tracking**, and multi-currency/multi-language support . **Free version available**; paid plans from $9/month . **Best for SMBs** wanting a complete accounting foundation with expense tracking—not a dedicated expense management tool, but a broader platform .

- **Spliit** (MIT) — **Open-source group-expense splitting app** with groups, expenses, balances, reimbursements, uneven splits, categories, and image attachments. **Docker Compose** with PostgreSQL . **Best for shared expenses** (roommates, travel groups)—not corporate expense management .

**Frameworks for building custom systems**: Choose **ezBookkeeping** for a feature-complete self-hosted expense tracker with AI OCR and multi-currency support, **Firefly III** for rigorous double-entry personal finance, and **12Bucks** for freelancer-focused expense and invoicing. For group expense splitting, **Spliit** provides a purpose-built app.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Expense management platforms handle sensitive financial data and employee PII; enforce encryption at rest and in transit, least-privilege access, and compliance with applicable tax and data protection regulations.
- **Pricing models in this category have hidden traps.** **Ramp and Brex are free because they are card issuers**—the software is bundled into a card program decision, and adopting them means issuing new cards to every employee . **Expensify's $9 Control rate depends on card usage**—keeping your own cards puts it at $18 . **Zoho Expense's free tier caps at 3 users**; paid plans have a **minimum of 5 users** . **Spendesk and Rydoo Business/Enterprise are quote-only** . **Open-source options are genuinely functional for individuals and small teams**: ezBookkeeping is the most feature-complete with AI OCR and multi-currency , while Firefly III is a mature personal finance manager—but neither is a multi-user corporate expense platform . **Validate whether you need a managed corporate platform (Ramp, Brex, Expensify) or a self-hosted personal/small-team tracker (ezBookkeeping, Firefly III)** before committing.

---

**Made for freelancers, small business owners, finance teams, and organizations managing expense workflows.**  
Let's make embedded expense management more open, auditable, and cost-predictable.
