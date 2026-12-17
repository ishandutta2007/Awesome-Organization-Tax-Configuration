# Awesome-Organization-Tax-Configuration

## Top Organization & Tax Configuration Ecosystem

![Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Organization-Tax-Configuration?style=flat-square&color=gold" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Organization-Tax-Configuration?style=flat-square&color=blue" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Organization-Tax-Configuration?style=flat-square&color=green" alt="Issues" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Organization-Tax-Configuration?style=flat-square&color=orange" alt="Last Commit" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Organization-Tax-Configuration?style=flat-square&color=red" alt="License" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

</div>

---

## Sector Overview & Market Dynamics

The **global accounting software market** is estimated at **~$20-25B** (2024) and growing at ~8-10% CAGR. The sector is **moderately concentrated** at the top (Intuit, Sage, Xero, Oracle NetSuite hold significant share in SMB/mid-market/enterprise respectively) but has a **long tail of specialized/niche players** (industry-specific, regional tax compliance, vertical SaaS). Open-source alternatives exist primarily as **developer libraries/frameworks** rather than turnkey platforms — the "guided onboarding wizard" gap remains the key differentiator between commercial and OSS offerings.

---

## SaaS/Hosted Platforms

| Company | Product | Starting Price (USD/mo) | Free Tier / Trial | Company Size (Revenue/Valuation) | Best For |
|---------|---------|------------------------|-------------------|----------------------------------|----------|
| **Intuit** | [QuickBooks Online](https://quickbooks.intuit.com/) | **$30/mo** (Simple Start) | 30-day free trial; no forever-free plan | **~$14.4B revenue** (FY2024) | SMBs wanting province-specific tax setup with filing frequency configuration 🇨🇦🇺🇸 |
| **Oracle** | [NetSuite SuiteTax](https://www.netsuite.com/) | **~$999/mo** (base license) + per-user | No free tier; demo/trial via sales only | **~$53B revenue** (Oracle FY2024) | Enterprises needing multi-subsidiary, multi-nexus indirect tax configuration 🏢 |
| **Sage** | [Sage Accounting](https://www.sage.com/) | **$25/mo** (Start) | 30-day free trial; no forever-free plan | **~$2.3B revenue** (FY2024) | Canadian businesses wanting province-aware tax setup with registration number tracking 🇨🇦 |
| **Xero** | [Xero](https://central.xero.com/) | **$15/mo** (Early) | 30-day free trial; no forever-free plan | **~$1.1B revenue** (FY2024) | SMBs wanting guided tax setup with automatic defaults 🌏 |
| **Zoho** | [Zoho Books](https://www.zoho.com/books/) | **$0/mo** (Free plan ≤$50K AR) | **Forever free** ≤$50K annual revenue, 1 user, 1 accountant | **~$1B+ revenue** (Zoho Corp, private) | Indian businesses needing GSTIN validation & multi-location GST 🇮🇳 |
| **Gusto** | [Gusto](https://docs.gusto.com/) | **$40/mo** + $6/person/mo | 30-day free trial (partner); no forever-free | **~$1B+ revenue** (est., private, $9.6B valuation 2021) | Payroll platforms embedding Gusto onboarding with federal tax detail collection 💼 |
| **Rippling** | [Rippling](https://www.rippling.com/) | **$8/user/mo** (core) | No free tier; demo only | **~$500M+ ARR** (est., private, $13.5B valuation 2024) | Companies wanting payroll tax setup integrated with HR & IT 🤝 |
| **FreshBooks** | [FreshBooks](https://www.freshbooks.com/) | **$17/mo** (Lite) | 30-day free trial; no forever-free plan | **~$200M+ revenue** (est., private) | Freelancers & small service businesses wanting simple tax config 🧾 |
| **Wave** | [Wave](https://www.waveapps.com/) | **$0/mo** (Free) | **Forever free** (accounting & invoicing; payroll paid) | **Acquired by H&R Block** (2019, ~$400M) | Freelancers/small businesses wanting simple tax setup with multi-currency 💰 |
| **Okta** | [Okta](https://www.okta.com/) | **$2/user/mo** (SSO) | 30-day free trial; no forever-free plan | **~$2.3B revenue** (FY2024) | Identity governance (SSO, MFA, lifecycle) — **not a tax tool** 🔐 |

> **Sorting:** By company size (revenue/valuation) descending. Pricing reflects **starting tier** for core accounting/tax features as of 2024. "Free Tier" specifies forever-free limits or trial duration.

---

## Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description | License | Best For |
|---------|--------:|-------------|---------|----------|
| [beancount/beancount](https://github.com/beancount/beancount) | [![Stars](https://img.shields.io/github/stars/beancount/beancount?style=social)](https://github.com/beancount/beancount/stargazers) | **6,318** ⭐ — Double-entry accounting from text files; plain-text ledger, powerful querying, web UI (fava), multi-currency, tax lot tracking | GPL-3.0 | Power users wanting plain-text, version-controlled accounting with full tax-lot support 📊 |
| [rotki/rotki](https://github.com/rotki/rotki) | [![Stars](https://img.shields.io/github/stars/rotki/rotki?style=social)](https://github.com/rotki/rotki/stargazers) | **4,112** ⭐ — Portfolio tracking, analytics, accounting & management; privacy-first, local-first, crypto + traditional assets, tax reporting | AGPL-3.0 | Crypto + trad-fi portfolio managers needing unified accounting & tax reports 🔐 |
| [arrobalytics/django-ledger](https://github.com/arrobalytics/django-ledger) | [![Stars](https://img.shields.io/github/stars/arrobalytics/django-ledger?style=social)](https://github.com/arrobalytics/django-ledger/stargazers) | **1,402** ⭐ — Double-entry accounting system & financial analysis engine for Django; chart of accounts, journals, financial statements, tax support | BSD-3-Clause | Django devs building custom accounting/tax apps with a full ledger engine ⚙️ |
| [OCA/account-financial-tools](https://github.com/OCA/account-financial-tools) | [![Stars](https://img.shields.io/github/stars/OCA/account-financial-tools?style=social)](https://github.com/OCA/account-financial-tools/stargazers) | **447** ⭐ — Odoo Community Association financial tools: chart of accounts, taxes, fiscal positions, reporting, localization packs | LGPL-3.0 | Odoo implementers needing modular financial/tax tooling & localization 🌍 |
| [adamcharnock/django-hordak](https://github.com/adamcharnock/django-hordak) | [![Stars](https://img.shields.io/github/stars/adamcharnock/django-hordak?style=social)](https://github.com/adamcharnock/django-hordak/stargazers) | **273** ⭐ — Double-entry bookkeeping for Django; accounts, transactions, legs, balances; minimal, extensible core | BSD-3-Clause | Django projects needing a clean, minimal ledger foundation to build tax logic on 🏗️ |
| [ekmungai/python-accounting](https://github.com/ekmungai/python-accounting) | [![Stars](https://img.shields.io/github/stars/ekmungai/python-accounting?style=social)](https://github.com/ekmungai/python-accounting/stargazers) | **221** ⭐ — Python double-entry accounting with IFRS-compliant reporting focus; pure Python, no framework deps | MIT | Python apps needing framework-agnostic accounting core with reporting 🐍 |
| [dulacp/django-accounting](https://github.com/dulacp/django-accounting) | [![Stars](https://img.shields.io/github/stars/dulacp/django-accounting?style=social)](https://github.com/dulacp/django-accounting/stargazers) | **220** ⭐ — Configurable double-entry accounting for Django REST Framework; TaxAuthority, TaxRate, TaxGroup, TaxLine models with compound/inclusive rates | MIT | Django/DRF developers needing a complete tax data model (TaxAuthority, TaxRate, TaxGroup, TaxLine) 🧩 |
| [PolicyEngine/policyengine-us](https://github.com/PolicyEngine/policyengine-us) | [![Stars](https://img.shields.io/github/stars/PolicyEngine/policyengine-us?style=social)](https://github.com/PolicyEngine/policyengine-us/stargazers) | **187** ⭐ — US tax-benefit system rules engine & microsimulation; federal + state tax, transfers, parametric reforms | MIT | Researchers/policy analysts simulating US tax/benefit impacts 📐 |
| [devag7/jantahr](https://github.com/devag7/jantahr) | [![Stars](https://img.shields.io/github/stars/devag7/jantahr?style=social)](https://github.com/devag7/jantahr/stargazers) | **1** ⭐ — HR & payroll for India (AGPL-3.0); professional tax slabs (11 states), TDS (old/new regimes), ESI, compliance calendar, filing artifacts | AGPL-3.0 | Indian SMBs (~10–200) wanting statutory tax config with filing-ready outputs 🇮🇳 |

> **Sorting:** By GitHub_Stars descending. Stars_Badges link to each repo's stargazers page. Stars_Counts fetched Dec 2024.

### Additional Strong Open-Source Options

- **BittyTax** ([BittyTax/BittyTax](https://github.com/BittyTax/BittyTax), 509 ⭐) — Crypto-currency tax calculator supporting all popular wallets/exchanges, migration from other platforms
- **OpenFisca France** ([openfisca/openfisca-france](https://github.com/openfisca/openfisca-france), 324 ⭐) — French tax & benefit system simulation engine
- **PSLmodels/Tax-Calculator** ([PSLmodels/Tax-Calculator](https://github.com/PSLmodels/Tax-Calculator), 329 ⭐) — USA Federal Individual Income & Payroll Tax Microsimulation Model
- **itr-wala** ([karanb192/itr-wala](https://github.com/karanb192/itr-wala), 897 ⭐) — File Indian ITR from terminal; deterministic tax engine, both regimes, AY 2026-27
- **Tax-Calculator (UK)** ([cgt-calc/capital-gains-calculator](https://github.com/cgt-calc/capital-gains-calculator), 335 ⭐) — UK capital gains tax from broker exports for HMRC Self Assessment

---

## How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing table format).
3. Include: name, link, 1–2 sentence description, SaaS or open-source, pricing, free tier, company size/stars.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Tax configuration is jurisdiction-specific and high-stakes**: Xero auto-assigns rates based on location; QuickBooks asks for province & filing frequency; Sage calculates GST/HST/PST/QST by Province; Zoho validates GSTIN against state codes. **JantaHR explicitly states its statutory tables are seed defaults that a chartered accountant must confirm**. Verify all tax configuration against your jurisdiction's current rules before filing.
- **Okta is not a tax configuration tool**: It is an identity platform for SSO, MFA, and user lifecycle — included per user reference only. Do not confuse identity organization settings with financial/tax organization settings.
- **Open-source libraries are developer tools, not turnkey platforms**: They provide tax data models (TaxAuthority, TaxRate, TaxGroup, TaxLine) but not UI, onboarding wizards, or jurisdiction-specific rate tables. You build the operational layer.
- **Gusto's API requires federal tax details from IRS Form CP-575**: `tax_payer_type`, `filing_form` (941 or 944), `legal_name`, and `deposit_schedule` must be provided before payroll activation. Misconfigured federal details can cause filing errors.

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Organization-Tax-Configuration&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Organization-Tax-Configuration&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Organization-Tax-Configuration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Organization-Tax-Configuration&type=date&legend=top-left)

---

## Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** to create your own curated version
- 📢 **Sharing** with colleagues and communities
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Thank you for your support! 🙏

---

<div align="center">

**Made for finance administrators, accounting platform developers, and organizations evaluating tax configuration infrastructure.**

*Let's be honest about the gap between open-source tax data models and commercial onboarding wizards.*

</div>
