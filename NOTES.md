# Project notes

## What this project does

Pulse is a small Express and TypeScript application for OTP sign-in, a prepaid wallet, and timed calls with a listener. It includes a browser interface served by the backend and a JSON API.

The application currently stores all data in memory. Users, OTP challenges, sessions, balances, and calls reset whenever the server restarts. OTP delivery and top-up payments are mock implementations; the development OTP is logged and can be returned by the API outside production.

## Running and testing

- `npm install` installs the project dependencies.
- `npm run dev` starts the TypeScript server in watch mode at `http://localhost:3000`.
- `npm start` starts the TypeScript server without watch mode.
- `npm test` runs the Node test runner through `tsx`.
- `npx tsc -p tsconfig.json --noEmit` checks the TypeScript source without writing build files.
- In PowerShell, use `npm.cmd` if the execution policy blocks the `npm.ps1` shim (for example, `npm.cmd run dev`).

## Files and responsibilities

- `package.json`
  - Defines the project scripts and package metadata.
  - Uses Express for HTTP, `tsx` to run TypeScript, and TypeScript plus Node/Express type definitions for development.

- `tsconfig.json`
  - Targets ES2022 and uses Node's ESM-aware `NodeNext` module rules.
  - Enables strict type checking and emits compiled files to `dist` if TypeScript is run without `--noEmit`.
  - Includes the `src` and `test` directories.

- `.gitignore`
  - Excludes `node_modules`, `dist`, and `.env` from version control.

- `src/billing.ts`
  - Defines `RATE_PER_MINUTE_INR` (₹1) and `MINUTE_MS` (60,000 ms) for call billing.
  - `minutesStarted(elapsedMs)` rounds elapsed time up to started minutes and always returns at least one.
  - Also contains the separate plan-based usage billing example: `free`, `pro`, and `enterprise` limits; API-call overage is billed in 1,000-call increments at 5 cents, and storage overage in 1 GiB increments at 100 cents.
  - `calculateBilling` rejects unknown plans and non-finite or negative usage. The free plan always returns a zero charge.

- `src/store.ts`
  - `Store` holds call-app state in maps: users, phone-to-user lookup, listeners, calls, OTP challenges, and bearer-token sessions.
  - A new `Store` seeds the caller `+910000000001` with a zero balance and the listener Asha (`listener_asha`).
  - `createUser` creates a UUID-backed user with a zero balance and indexes that user by phone.
  - `CustomerStore` is the earlier in-memory customer/usage store used by `BillingService`; it clones customer and usage data on reads and updates.

- `src/service.ts`
  - `PulseService` implements the call application behavior:
    - OTP requests validate international phone format, generate a six-digit code, and set a five-minute expiry.
    - OTP verification allows three attempts, then requires a new code. A successful verification creates a random bearer token and associates it with the user's session.
    - Wallet top-ups accept whole-rupee amounts from ₹1 through ₹10,000.
    - Starting a call charges the first ₹1 immediately. Repeated start requests return the caller's existing active call rather than creating another.
    - Subsequent started minutes are charged when a call is settled by a status request, heartbeat, or end request. A call ends when the wallet reaches zero.
    - Call lookups are restricted to the call's owner. `HttpError` carries an HTTP status for expected service errors.
  - `BillingService` wraps `CustomerStore` and `calculateBilling` for the plan-based billing example. The current HTTP routes are for Pulse calls and wallet; customer CRUD/invoice routes are not exposed.

- `src/server.ts`
  - Creates the seeded `Store` and `PulseService`, then configures Express JSON parsing and static-file serving from `public`.
  - Serves the browser app at `/`.
  - Requires `Authorization: Bearer <token>` for wallet and call endpoints.
  - Exposes OTP, wallet, top-up, and call routes listed in `README.md`. The listener is started on `PORT`, or port 3000 by default.
  - Enables `dev_code` in the OTP response whenever `NODE_ENV` is not `production`.

- `public/index.html`
  - Provides the responsive, single-page browser UI without a frontend framework or separate build.
  - Includes phone OTP request/verification, wallet balance and top-up controls, and Asha call start/update/end controls.
  - Calls the same-origin API, displays development OTPs when returned, and shows call elapsed time, billed minutes, charge, and ending reason.
  - Call usage is settled when the user selects **Update call** or requests/ends the call; the page does not run an automatic heartbeat timer.

- `test/billing.test.ts`
  - Checks free-plan billing, pro-plan API/storage overage, invalid usage rejection, and the started-minute boundaries.

- `test/store.test.ts`
  - Checks the seeded caller/listener and new-user phone indexing.

- `test/service.test.ts`
  - Uses an injected clock to check that repeated heartbeats within a minute do not double-charge, calls end at zero balance without extra debits, a one-rupee call ends immediately after its first charge, and repeated start requests do not create or charge a second call.

- `README.md`
  - Provides the quick-start instructions, seeded test accounts, login/top-up examples, API route table, and call pricing summary.

## HTTP API details

All request bodies are JSON. The browser app calls these routes on the same origin, so it does not need a separate API URL or CORS configuration.

### Authentication

- `POST /auth/otp/request`
  - Request: `{ "phone": "+910000000001" }`
  - Phone validation requires a `+` followed by 10 to 15 digits.
  - Success: `{ "sent": true, "dev_code": "..." }` outside production; `dev_code` is omitted when `NODE_ENV=production`.
  - The OTP is generated as a zero-padded six-digit value and expires five minutes after issuance. Requesting another code for the same phone replaces the previous challenge.
- `POST /auth/otp/verify`
  - Request: `{ "phone": "+910000000001", "code": "123456" }`
  - Success: `{ "token": "...", "user": { "id": "...", "phone": "..." } }`.
  - The token is a random 32-byte value represented as 64 hexadecimal characters. It is stored in the in-memory session map.
  - A successful login reuses a known phone's user ID, or creates a new zero-balance user for that phone.
  - Invalid, expired, or absent challenges return an authentication error. The fourth verification attempt deletes the challenge and returns a too-many-attempts error; a new OTP must then be requested.

### Authenticated wallet routes

- `GET /wallet`
  - Header: `Authorization: Bearer <token>`.
  - Success: `{ "balance": 5, "active_call_id": "..." }`; `active_call_id` is `null` when the user has no active call.
- `POST /wallet/topups`
  - Header: `Authorization: Bearer <token>`.
  - Request: `{ "amount": 5 }`.
  - Success: `{ "balance": 5 }` or the updated balance.
  - Amount must be an integer from 1 through 10,000. The mock top-up always succeeds for valid input and does not contact a payment provider.

### Authenticated call routes

- `POST /calls`
  - Header: `Authorization: Bearer <token>`.
  - Request: `{ "listener_id": "listener_asha" }`.
  - Success includes the call `id`, `status`, `listener_id`, `elapsed_seconds`, `billed_minutes`, `charged_total`, `balance`, and `end_reason`.
  - Unknown listeners return not found. If the wallet cannot pay the first minute, the service returns an insufficient-balance error.
  - If the caller already has an active call, the existing call is returned rather than creating another. The service settles it first.
- `GET /calls/:id`
  - Returns the owned call after settling any elapsed-minute charges.
- `POST /calls/:id/heartbeat`
  - Also settles elapsed-minute charges and returns the latest call state. Repeating a heartbeat at the same time does not charge twice.
- `POST /calls/:id/end`
  - Settles due charges first, then marks an active call as ended with `end_reason: "user_ended"`.
  - If settlement has already exhausted the wallet, the reason remains `balance_exhausted`.
- Call reads and updates are scoped to the authenticated caller. A missing call or a call owned by a different user returns not found.

### HTTP errors

- Requests without a valid bearer token on protected routes return `401` with `{ "error": "Not logged in" }`.
- Expected service errors use their `HttpError.status` value and return `{ "error": "..." }`.
- Unexpected synchronous handler errors are logged on the server and return `500` with `{ "error": "Server error" }`.
- Express serves its normal not-found response for paths not registered as API routes or static files.

## Call billing sequence

1. A call requires at least ₹1 before it can start.
2. The service deducts ₹1 immediately and records the call with `billedMinutes: 1` and `chargedTotal: 1`.
3. If this first debit reduces the wallet to zero, the call is created in the ended state with `balance_exhausted`.
4. On later settlement, `minutesStarted(now - startedAt)` computes how many minutes are due. Zero elapsed time through exactly 60 seconds counts as minute one; a time greater than 60 seconds starts minute two.
5. For each due minute not already billed, the service deducts ₹1 once and increments both the billed-minute count and charged total.
6. If there is not enough balance for a due minute, the service ends the call without taking that extra debit. If a valid debit brings the balance to zero, it ends the call at that point.
7. Ended calls are returned unchanged by later heartbeats, so later requests do not cause more charges.

Settlements happen only when the API receives a call start, read, heartbeat, or end request. There is no timer, media connection, or server-side background billing loop.

## Browser app workflow

1. Visit `http://localhost:3000`. Express serves `public/index.html` from the same server as the API.
2. The phone field starts with the seeded caller number. Click **Send code** to request an OTP. In development the UI displays the returned `dev_code`; the service also logs the code.
3. Enter the code and click **Verify**. The returned token is kept in page memory and added to subsequent API requests as a bearer token. Reloading the page clears the token and requires signing in again.
4. After sign-in, use **Add funds** to top up the wallet. The seeded account starts with zero balance, so it needs at least ₹1 to start a call.
5. Select **Start conversation** to call Asha. **Update call** sends a heartbeat to settle billing and refresh the figures; **End call** settles and ends the call.
6. The page shows balance, call state, elapsed time, billed minutes, charge, and an automatic balance-exhaustion message. Elapsed-time display refreshes when a call response is received; it does not update continuously.

The UI uses browser `fetch` calls and DOM `textContent` for response messages. It is a small demo interface, not a production client with persistent authentication, payment UI, or real-time audio.

## In-memory data model

- Users have a generated ID, phone number, and whole-rupee balance.
- `phoneIndex` maps a phone number to its user ID so OTP sign-in can find an existing user.
- Listeners contain an ID and display name. The initial listener is Asha.
- Calls record caller/listener IDs, active/ended status, start/end timestamps, end reason, billed minutes, and total amount charged.
- OTP challenges are indexed by phone and contain the code, expiration timestamp, and attempt count.
- Sessions map random bearer tokens to user IDs. There is currently no logout endpoint, token expiry, or persistent session storage.

## Billing calculator details

The plan-based calculator is separate from call wallet charging:

| Plan | Included API calls | Included storage |
| --- | ---: | ---: |
| Free | 1,000 | 100 MiB |
| Pro | 100,000 | 10 GiB |
| Enterprise | 10,000,000 | 1 TiB |

For paid plans, each started block of 1,000 API calls above the included allowance costs 5 cents. Each started GiB of storage above the included allowance costs 100 cents. The result is expressed in `amountCents`. Free always reports a zero amount even when its overage fields are positive.

## Test coverage

`npm test` currently runs ten tests across three files:

- Billing tests cover the free-plan zero charge, combined Pro API/storage overage, invalid negative usage, and minute rounding at 0 ms, 60,000 ms, and 60,001 ms.
- Store tests cover seeded caller/listener setup and indexing a newly created user's phone number.
- Service tests use a fake clock and cover same-minute heartbeat idempotency, billing at the next minute, wallet exhaustion without an extra debit, no billing after a call has ended, immediate ending after a one-rupee first charge, and duplicate start-call handling.

## Current behavior and limitations

- This is a local/demo implementation, not a production payment or messaging integration.
- State is not persisted and the seeded caller starts at zero after every restart.
- The browser app is available at `/`; the JSON endpoints are documented in the README.
- Call billing is ₹1 per started minute. The first minute is debited when the call starts; later charges occur on a heartbeat or call read/end request, rather than from a background timer.
- The plan-based API/storage billing helpers are separate from the prepaid call-wallet flow.
- OTP delivery is mocked. The service currently logs OTP values even when `NODE_ENV=production`; production use requires replacing this behavior with an appropriately secured delivery provider.
- Bearer sessions are kept in memory and have no expiry/revocation mechanism. The browser only holds its token until the page is reloaded.
