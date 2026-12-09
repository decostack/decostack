# Jason Grow

I design and build production SaaS for the decorated-apparel industry, using [Grok](https://grok.com) (Grok Chat and Grok Build CLI) as my day-to-day build workflow.

The application source lives in private repositories on this account. The live products are linked below.

## Products

### DecoStack — shop OS for decorated apparel and promo shops

**Live:** [decostack.net](https://decostack.net) (sign-in) · public demo shop with sample data: [northside.decostack.net](https://northside.decostack.net) (demo login shown on the sign-in page)

DecoStack is a multi-tenant shop-management system for embroidery, screen print, DTG, DTF, heat seal, and promo resale shops, built for teams from one person up to about twenty. Everything attaches to a Job: quotes, art and proofs, purchase orders, invoices, and schedule blocks. Shops get a daily "Today" board, quoting, a jobs board, station-capacity scheduling, an art library, a catalog, and money tools, with invoice push to QuickBooks Online or Xero. Accounting ledgers stay in those systems. Tenants are resolved by subdomain on `*.decostack.net`.

The product is in active beta. The web app is sign-in gated; there is not a separate public marketing site yet.

**Stack:** TypeScript, Next.js, React, Prisma, PostgreSQL, Tailwind CSS, hosted on Railway.

**Repo:** `decostack/urp` (private). Internal name: URP (Ultralite Resource Platform).

### Harbor Digitizing — embroidery digitizing with a published stitch price

**Live (public):** [passthrough-production.up.railway.app](https://passthrough-production.up.railway.app)

Harbor Digitizing is a customer-facing site where a shop can estimate a design from a stitch count, upload artwork, pay a published stitch-price schedule through PayPal, and download the finished machine file (formats such as DST or PES) from their account. Pricing, the estimator, and the how-it-works pages are public; placing an order requires an account.

**Stack:** TypeScript and Next.js, PostgreSQL, hosted on Railway.

**Repo:** `decostack/passthrough` (private).

## How I build with Grok

I use Grok Chat in my project to turn product decisions into detailed build prompts, then I run those prompts through Grok Build CLI to implement the work in the private repos. I also run specialist Grok Bots (including API and AI specialists) around the same codebase. New feature work is specified as markdown prompts before it is built. I am currently using that same workflow to design AI features for DecoStack, such as art-file assistance and production-schedule help; those are in progress and not claimed here as already shipping.

## About this GitHub account

`decostack` is my builder account. Repositories are private because they contain production shop and customer-facing systems. If you are reviewing a Grok for Builders application, please use the live links above. The Northside demo shop and Harbor Digitizing are the easiest places to look around.
