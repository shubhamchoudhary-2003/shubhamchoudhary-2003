# Shubham Choudhary

**Senior Software Engineer · MedusaJS v2 · B2B Commerce · Payments**

I build commerce platforms end to end: checkout, payments, ERP and warehouse integrations, storefronts and admin tools.

I work full-time at Empire Imports, and part-time as a Senior Software Engineer at [306 Technologies](https://306technologies.com/about), a [listed Medusa expert](https://medusajs.com/experts/306-technologies). I also contribute to Medusa core.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square)](https://www.linkedin.com/in/shubham-choudhary-5074251ba/)

## Selected work

| Project | What I built or worked on |
|---|---|
| **[Wipertech](https://www.wipertech.com.au)**<br>Wiper retailer, Australia and New Zealand ([case study](https://306technologies.com/projects/wipertech)) | Warehouse, courier, accounting and ERP integrations, vehicle data, refunds and order management |
| **Waylo Commerce**<br>B2B platform on Medusa | Company accounts, credit and spending limits, sales rep ordering, card and ACH payments, point of sale payments |
| **Waylo Cloud**<br>Hosting for Waylo stores | Deployments and rollback, billing, single sign-on, roles and permissions |
| **Empire Imports**<br>Shared platform for several live stores: [Vapor Empire](https://vaporempire.com), [Flawless Vape Shop](https://flawlessvapeshop.com), [Puffin Vape Shop](https://puffinvapeshop.com), [Vapor Bridge](https://vaporbridge.com), [The Vaping Empire](https://thevapingempire.com) and [Loyal Distribution](https://loyaldistribution.com) | Retail and wholesale storefronts, checkout, audit logs, order fees and holds, analytics, WooCommerce AI chat |

## Engineering decisions

Most of my work is in private repositories, so here is how I solved some of the harder problems. I'm happy to walk through any of them in an interview.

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

- **Commerce:** MedusaJS v2, WooCommerce, B2B and wholesale, checkout, promotions, inventory
- **Payments:** Stripe, Authorize.net, PayPal, Braintree
- **Backend:** TypeScript, Node.js, NestJS, PostgreSQL, Redis, REST APIs, webhooks
- **Frontend:** React, Next.js, Payload CMS, Sanity
- **AI and ML:** Python, FastAPI, recommendation models, chat assistants, Whisper
- **Cloud and testing:** Docker, AWS, Cloudflare, GitLab CI, Jest, Vitest

