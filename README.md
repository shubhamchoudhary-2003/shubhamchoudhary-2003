# Shubham Choudhary

**Senior Software Engineer · Commerce · ERP · CMS · Payments**

I build commerce platforms and the business systems around them: checkout, payments, ERP, CMS, warehouse integrations and admin tools.

I work full-time at Empire Imports, and part-time as a Senior Software Engineer at [306 Technologies](https://306technologies.com/about), a [listed Medusa expert](https://medusajs.com/experts/306-technologies). I also contribute to Medusa core.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square)](https://www.linkedin.com/in/shubham-choudhary-5074251ba/)

## At a glance

| | |
|---|---|
| **Commerce** | One shared platform behind several live stores, retail and wholesale |
| **ERP** | SAP Business One, OrderTime, Xero and Acumatica integrations, plus custom ERP software |
| **CMS** | Payload CMS and Sanity, with editors managing pages, navigation, banners and SEO themselves |
| **Payments** | Stripe and Authorize.net, card and ACH, saved cards and point of sale |
| **Open source** | Fix merged into Medusa core and credited in the v2.15.0 release |

## Check my work

| What you can check | Where |
|---|---|
| Code reviewed and merged by the Medusa team | [Pull request #14718](https://github.com/medusajs/medusa/pull/14718) |
| Medusa crediting me by name | [v2.15.0 release notes](https://github.com/medusajs/medusa/releases/tag/v2.15.0) |
| My role at 306 Technologies | [My 306 team page](https://306technologies.com/team/shubham-choudhary) |
| A client project I worked on | [Wipertech case study](https://306technologies.com/projects/wipertech) |
| Live stores on the platform I work on | [Vapor Empire](https://vaporempire.com), [Flawless Vape Shop](https://flawlessvapeshop.com), [Puffin Vape Shop](https://puffinvapeshop.com) |
| My own product | [VidyaOS](https://vidyaos.school) |

**Want to see more?** Most of my code belongs to employers and clients, so it is private. I'm happy to join a video call and walk you through the architecture, decisions and trade-offs, and show code where the owner allows it. [Message me on LinkedIn](https://www.linkedin.com/in/shubham-choudhary-5074251ba/) to arrange a time.

## Selected work

| Project | What I built or worked on |
|---|---|
| **[Wipertech](https://www.wipertech.com.au)**<br>Wiper retailer, Australia and New Zealand ([case study](https://306technologies.com/projects/wipertech)) | Warehouse, courier, accounting and ERP integrations, vehicle data, refunds and order management |
| **Waylo Commerce**<br>B2B platform on Medusa | Company accounts, credit and spending limits, sales rep ordering, card and ACH payments, point of sale payments |
| **Waylo Cloud**<br>Hosting for Waylo stores | Deployments and rollback, billing, single sign-on, roles and permissions |
| **Empire Imports**<br>Shared platform for several live stores: [Vapor Empire](https://vaporempire.com), [Flawless Vape Shop](https://flawlessvapeshop.com), [Puffin Vape Shop](https://puffinvapeshop.com), [Vapor Bridge](https://vaporbridge.com), [The Vaping Empire](https://thevapingempire.com) and [Loyal Distribution](https://loyaldistribution.com) | Retail and wholesale storefronts, checkout, audit logs, order fees and holds, analytics, WooCommerce AI chat |
| **UK online retailer**<br>Medusa, Next.js and Sanity, sole developer | Storefront and backend, Shopify product import, Mollie payments and saved cards, age checks, order holds, Algolia search, and ShipStation and Omnisend integrations |
| **Garment manufacturing ERP**<br>NestJS and Next.js, built with a small team | Built production schedules, analytics, and Excel and PDF reports. Also worked on quotes, samples and order tracking |
| **[VidyaOS](https://vidyaos.school)**<br>School management, from my own company, Eryx Innovations Lab | Students, attendance, fees and receipts for multiple schools, with RFID attendance |

## ERP and CMS

**ERP**

- **SAP Business One:** built a Medusa plugin that sends orders to SAP, with sync logs and failure tracking.
- **OrderTime and Xero:** worked with the team on order sync, payment checks and accounting exports for Wipertech.
- **Acumatica:** contributed to order sync, admin screens and sync logs.

**CMS**

- **Payload:** pages, navigation, home page, footer, blog and banners, plus a US shipping map that follows each store's product restrictions.
- **Sanity:** vehicle make and model pages, regional site maps, editable checkout messages and A/B tests for Wipertech.

## Architecture and ownership

- **Hosting platform, designed and built almost entirely by me:** Waylo Cloud lets a merchant launch and run a complete store. I chose to keep each store's data separate, run deployments in the background, and return to the last working version when a new build fails. I also wrote its design documents.
- **Online store, sole developer:** I built the storefront, backend and integrations, moved admin order search onto its own read model so it can stay fast as orders grow, and made the data migration safe to repeat.
- **Shared commerce platform, long-term ownership:** I've worked on the Empire Imports platform since March 2025 with a larger team. I started 17 of its plugins, including order fees, order holds and wishlist, and teammates have since worked on many of them.

I can draw any of these on a call and explain the trade-offs, within what each owner allows me to share.

## Engineering decisions

Most of my work is in private repositories, so here is how I solved some of the harder problems. Ask me about any of them on a call.

| Problem | What I did |
|---|---|
| **A payment gateway times out and may have charged the card** | Record the outcome as unknown, keep the session, and let the signed webhook find and void a charge that has no order |
| **The gateway sends the same webhook twice, or late** | Check the signature, record each notification once, and read the current state from the gateway. A repeat does nothing unless the first run failed |
| **Two staff members take payment for the same order** | Lock the order, authorize, place it, check the total still matches, and only then capture. A failure rolls back the earlier steps |
| **Employees share a company's saved cards** | Check who is paying again at checkout, and stop people using the cards once they leave the company |
| **Single sign-on between a hosting platform and its stores** | Single-use tokens, stored only as a hash, that expire after 60 seconds |
| **A deployment is interrupted by a restart** | Find jobs that no longer exist in the queue at startup and mark them failed, so they can be retried |
| **Choosing a recommendation model** | Compare KNN, EASE and ALS against a best-seller baseline, using later sales the models had not seen |

**Testing:** unit and HTTP integration tests with Jest, including payment failures, permissions and webhooks.

**Scale of work:** about 2,400 commits across 20 repositories since March 2025. Some are repeats from work moved between branches.

## Open source

**[medusajs/medusa#14718](https://github.com/medusajs/medusa/pull/14718)**: I reported and fixed a crash in `plugin:db:generate` when model files export enums. It was reviewed by the Medusa team and credited in the [v2.15.0 release](https://github.com/medusajs/medusa/releases/tag/v2.15.0).

## Skills

- **Commerce:** MedusaJS v2, WooCommerce, B2B and wholesale, checkout, promotions, inventory, Algolia search
- **Payments:** Stripe, Authorize.net, Mollie, PayPal, Braintree
- **Backend:** TypeScript, Node.js, NestJS, PostgreSQL, Redis, REST APIs, webhooks
- **ERP and accounting:** SAP Business One, OrderTime, Acumatica, Xero
- **CMS:** Payload CMS, Sanity
- **Frontend:** React, Next.js, Tailwind CSS
- **AI and ML:** Python, FastAPI, recommendation models, chat assistants, Whisper
- **Cloud and testing:** Docker, AWS, Cloudflare, GitLab CI, Jest, Vitest

