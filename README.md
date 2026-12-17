# Northstar Pay Demo

A responsive React payment gateway interface for an internship assignment. It demonstrates card entry, client-side validation, a mock payment lifecycle, retry handling, and local transaction history. It is a fictional front-end demo and does not charge a card.

## Technology stack

- React with Vite
- Plain JavaScript and CSS
- Zustand for payment and transaction state
- Browser `localStorage` for non-sensitive transaction history
- `Promise`, `setTimeout`, and `AbortController` for the mock gateway

No backend, payment SDK, router, HTTP client, CSS framework, or extra runtime library is used.

## Features

- Responsive checkout layout for phone and desktop widths
- Live card preview and amount summary
- Visa, Mastercard, and Amex detection and formatting
- Field-level validation for name, card, expiry, CVV, amount, and currency
- Accessible field errors and payment result focus
- Mock Success, Failed, and delayed responses
- Six-second cancellation deadline and up to three total attempts
- Retry reuse of the original transaction ID, amount, currency, timestamp, and request payload
- Local transaction history with retry deduplication and a details panel
- Safe recovery of a payment that was still Processing on page refresh

## Project structure

```text
src/
  components/       Form, card preview, status, history, and details UI
  hooks/            usePayment payment flow and cleanup
  services/         Independent mock gateway
  store/            Zustand payment and history state
  types/            Payment status constants
  utils/            Formatting, validation, and storage helpers
  App.jsx           Page layout and local form state
  App.css           Responsive application styles
  main.jsx          React application entry point
```

## Setup

Use Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Create and preview a production build with:

```bash
npm run build
npm run preview
```

The project currently defines `dev`, `build`, and `preview` scripts. It does not include a dedicated lint or test script.

## Architecture

`App.jsx` owns the editable form values and touched-field state with React `useState`. Formatting and validation live in `utils/`. `usePayment.js` receives the validated values, keeps the temporary card payload in hook memory, and coordinates the payment attempt. The Zustand store contains payment status and non-sensitive transaction metadata. `mockGateway.js` is independent of React and Zustand.

The local history contains only `id`, `amount`, `currency`, `status`, `attemptCount`, `timestamp`, `updatedAt`, and `message`. The storage helper also whitelists these properties before serializing them. Card number, CVV, expiry, and cardholder name are never written to history or local storage.

## Payment flow

1. The Pay button is enabled only after all fields pass validation.
2. A new submission creates an ID with `crypto.randomUUID()`, captures an ISO timestamp, and records the submitted amount and currency.
3. The transaction is saved as Processing before the mock gateway starts.
4. The gateway resolves Success or Failed after two seconds, or resolves a delayed response after eight seconds.
5. The front end aborts an attempt after six seconds. An abort at that deadline is displayed as Timeout.
6. Failed, Timeout, and unexpected service errors can be retried up to three total attempts. Retries reuse the same transaction snapshot and request payload but create a fresh `AbortController` and deadline timer.
7. Success or final failure clears the temporary card data. New payment resets the active payment and form.

The mock gateway uses `Math.random()` with 60% Success, 25% Failed, and 15% delayed outcomes. Since the front-end deadline is six seconds, the delayed eight-second branch normally appears as Timeout.

## Validation

- Name must contain a non-whitespace character.
- Visa and Mastercard numbers must contain 16 digits; Amex numbers must contain 15 digits. All supported card numbers must pass the Luhn checksum.
- Expiry uses `MM/YY`, a month from 01 to 12, and the current or a future month.
- CVV is three digits, or four for Amex.
- Amount must be finite, positive, and have no more than two decimal places.
- Currency must be INR or USD.

Validation is client-side demo behavior, not a substitute for server-side validation in a real payment application.

## Fictional test data

For manual UI exploration, use fictional values such as:

- Name: `Alex Example`
- Visa: `4111 1111 1111 1111`
- Expiry: `12/30`
- CVV: `123`
- Amount: `25.50`
- Currency: `INR`

The example card number is a public test value and must not be used for a real purchase.

## Assumptions and limitations

- This app simulates payment outcomes and is not connected to a bank or payment processor.
- Card type detection supports the requested Visa, Mastercard, and Amex prefixes only.
- Expiry years are interpreted as 20YY.
- Retry payloads exist temporarily in browser memory so a retry can reuse the original submission. They are cleared after success, final failure, or starting a new payment.
- Transaction history is local to one browser profile and can be cleared by the user. There is no server synchronization or cross-device history.
- A page refresh never resumes a payment. Persisted Processing records are converted to Failed with an interruption message.
- `crypto.randomUUID()` requires a modern browser and a secure context; localhost and HTTPS deployments provide one.
- No production-grade security, PCI compliance, real payment authorization, or server-side validation is provided.

## Vercel deployment

The repository includes `vercel.json` configured to run `npm run build` and publish the Vite `dist` directory. Import the repository into Vercel and deploy with the default Node build environment. No environment variables or deployment URL are configured in this project.
