# Seller: Web

Sales dashboard where merchants manage products and sales.

[Live](https://seller-frontend-dusky.vercel.app) · API: [seller](https://github.com/WallyssonSousa/seller)

## Features

- Sign-up with company ID (CNPJ) and account activation by SMS code
- Products with image upload and activation status
- Sales registration
- Dashboard with bar and line charts

## Tech stack

Next.js · React · TypeScript · Tailwind CSS · Recharts

## Getting started

Requires pnpm and the API running. Create a `.env.local` file:

```bash
NEXT_PUBLIC_API_URL=http://127.0.0.1:5000
```

```bash
pnpm install
pnpm dev
```

## Technical decisions

- **One API client.** Requests, token and error handling live in `lib/api.ts`.
- **Masked inputs.** CNPJ and phone are formatted as the user types.

## Status

Complete. Built for the Full Stack Framework course at Faculdade Impacta. The interface is in Portuguese.
