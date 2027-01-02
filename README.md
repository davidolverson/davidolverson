[![Modern Grind Technology • Software engineering and AI automation](./assets/signature/mgt-profile-2027.jpg)](https://www.moderngrindtech.com/)

# David Olverson
**Full-stack software engineer · Founder of [Modern Grind Technology](https://github.com/ModernGrindTech) · U.S. Army veteran**

I build the software behind bookings, orders and payments. For [Service Plug](https://www.moderngrindtech.com/case-studies/2k-service-plug), I connected a React storefront, a Node.js API and a Discord bot so web orders and Discord tickets stay in sync while staff assign work and track payouts.

Based in **San Antonio, Texas**. Available for full-time engineering roles, agency partnerships and contract projects, locally or remotely across the U.S.

[**Discuss a role**](mailto:david@moderngrindtech.com?subject=Engineering%20role) · [**Discuss a project**](mailto:david@moderngrindtech.com?subject=Project%20inquiry) · [**LinkedIn**](https://www.linkedin.com/in/davidolversondev/) · [**Review the code**](./ENGINEERING.md)

## Try a workflow

| [Business OS](https://www.moderngrindtech.com/demos/business-os) | [AI Automation Studio](https://www.moderngrindtech.com/demos/automation-studio) |
| --- | --- |
| [![Salon bookings, schedule and payment totals](./assets/work/business-os.jpg)](https://www.moderngrindtech.com/demos/business-os) | [![Auto repair workflow templates and approval queue](./assets/work/automation-studio.jpg)](https://www.moderngrindtech.com/demos/automation-studio) |
| Open a customer request, approve a quote and follow the job through scheduling and invoicing. | Run a workflow, review the approval step and retry a simulated delivery failure. Check whether the customer gets a duplicate. |

[Explore 24 industries](https://www.moderngrindtech.com/demos) · [Try the API examples](https://www.moderngrindtech.com/demos/api). The demos use sample records and simulated payments.

## Client work

- **[Service Plug · Marketplace and memberships](https://www.moderngrindtech.com/case-studies/2k-service-plug)**. Staff can quote orders, assign work and track payouts in one dashboard. Stripe webhooks update Discord access when a membership changes.
- **[SolSip · Online booking](https://www.moderngrindtech.com/case-studies/solsip)**. I connected 36 treatment pages to the right Vagaro booking options and built an editor so the owner can change prices, treatment descriptions and add-ons without a developer.

## Engineering samples

These public templates show how I handle common failure cases. Client source code stays private.

| What can go wrong? | Implementation | Tests |
| --- | --- | --- |
| A scheduled job starts twice | [VIBE CRM scheduler](https://github.com/davidolverson/vibe-crm-template/blob/main/scripts/cron-runner.mjs) | [Overlapping runs](https://github.com/davidolverson/vibe-crm-template/blob/main/scripts/cron-runner.test.mjs) |
| A credit rounds differently from the original charge | [Invoice calculations](https://github.com/davidolverson/remodeling-contractor-site/blob/main/lib/invoicing/money.ts) | [Rounding and invalid amounts](https://github.com/davidolverson/remodeling-contractor-site/blob/main/tests/invoicing/money.test.ts) |
| A migration is missing or out of sequence | [Consulting platform](https://github.com/davidolverson/owners-rep-consulting-platform) | [Migration checks](https://github.com/davidolverson/owners-rep-consulting-platform/blob/main/tests/migration-integrity.test.ts) |

[Read the technical walkthrough and test results](./ENGINEERING.md)

**Stack** · TypeScript, React, Next.js, Node.js, Python, PostgreSQL, Prisma, Redis, Docker, Playwright

**Working together** · I take projects from requirements and interface design through implementation, deployment and maintenance. [Email me](mailto:david@moderngrindtech.com) with the role or the workflow you want to improve.

