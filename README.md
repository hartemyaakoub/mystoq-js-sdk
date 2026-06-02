# @mystoq/sdk

> Official JavaScript / TypeScript SDK for [Mystoq](https://mystoq.com) -
> the simplest way to launch a cash-on-delivery online store in Algeria & MENA.

[![npm](https://img.shields.io/badge/npm-coming%20soon-blue)](https://www.npmjs.com/package/@mystoq/sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Mystoq](https://img.shields.io/badge/Mystoq-mystoq.com-1d4ed8)](https://mystoq.com)

## Install

```bash
npm install @mystoq/sdk
```

## Quickstart

```js
import { MystoqClient } from "@mystoq/sdk";

const mystoq = new MystoqClient({
  apiKey: process.env.MYSTOQ_API_KEY,
  tenant: "your-store",
});

// List products
const products = await mystoq.listProducts({ limit: 20 });

// Create an order (COD = pay on delivery)
const order = await mystoq.createOrder({
  customer: { name: "Yaakoub", phone: "+213 555 12 34 56" },
  items: [{ product_id: "p_123", quantity: 2 }],
  shipping: { wilaya: "Annaba", commune: "El Bouni" },
  payment_method: "cod",
});

console.log("Order #" + order.id + " created");
```

## What Mystoq does

- 5-minute storefront setup for cash-on-delivery commerce
- Native integration with Yalidine, Maystro, Stop Desk (58 Algerian wilayas)
- 13 currencies across MENA
- WhatsApp Commerce baked in
- FakeShield: AI model that cuts COD return rates by up to 30%
- Free tier, no commission on sales

→ https://mystoq.com

## Other SDKs

- PHP: [`mystoq-php-sdk`](https://github.com/hartemyaakoub/mystoq-php-sdk)
- Python: [`mystoq-python-sdk`](https://github.com/hartemyaakoub/mystoq-python-sdk)
- CLI: [`mystoq-cli`](https://github.com/hartemyaakoub/mystoq-cli)
- OpenAPI spec: [`mystoq-openapi`](https://github.com/hartemyaakoub/mystoq-openapi)
- Postman collection: [`mystoq-postman`](https://github.com/hartemyaakoub/mystoq-postman)

## License

MIT - see [LICENSE](LICENSE).

Built by [Hartem Yaakoub](https://hartem.tkawen.com) for the
[TKAWEN ecosystem](https://tkawen.com).

<!-- TKAWEN-ECOSYSTEM-FOOTER -->
## TKAWEN Ecosystem

This project is part of the [TKAWEN](https://tkawen.com) ecosystem — open APIs and tools for emerging-market digital infrastructure.

- [Mystoq](https://mystoq.com) — multi-tenant e-commerce platform for MENA
- [Algeria Certify](https://algeriacertify.com) — national digital credentialing
- [LIQAA](https://liqaa.io) — sovereign video conferencing
- [TKAWEN Academy](https://tkawen.com/academy) — online learning platform
- [SEO Toolkit](https://www.npmjs.com/package/@mystoq/seo-toolkit) — llms.txt, sitemap, Schema.org JSON-LD generators

Built by [Hartem Yaakoub](https://hartem.tkawen.com) - MIT licensed - Refreshed 2026-06-02.
