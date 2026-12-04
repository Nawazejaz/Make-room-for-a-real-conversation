# Pulse

## Run

```bash
npm install
npm run dev        # http://localhost:3000
```

Open `http://localhost:3000` for the web app. Set `PORT` to use a different port. Data is stored in memory and resets when the server restarts.

## Test accounts

- Caller: `+910000000001`, starts at ₹0
- Listener: Asha (id `listener_asha`)

## Login

1. Send `POST /auth/otp/request` with `{ "phone": "+910000000001" }`. In non-production, the response includes `dev_code`. The code is also printed to the console.
2. Send `POST /auth/otp/verify` with `{ "phone": "+910000000001", "code": "<code>" }`. The response includes a `token`.
3. Send `Authorization: Bearer <token>` on all other requests.

OTP codes expire after five minutes and allow up to three verification attempts.

## Top up

Top-ups accept whole-rupee amounts from ₹1 to ₹10,000.

```bash
curl -X POST http://localhost:3000/wallet/topups \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"amount":5}'
```

## API

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/otp/request` | No | Request a login OTP with `{ "phone": "+<country><number>" }`. |
| `POST` | `/auth/otp/verify` | No | Verify `{ "phone": "...", "code": "..." }` and receive a bearer token. |
| `GET` | `/wallet` | Yes | Get the wallet balance and active call ID. |
| `POST` | `/wallet/topups` | Yes | Add funds with `{ "amount": 5 }`. |
| `POST` | `/calls` | Yes | Start a call with `{ "listener_id": "listener_asha" }`. |
| `GET` | `/calls/:id` | Yes | Get call status and billing details. |
| `POST` | `/calls/:id/heartbeat` | Yes | Settle elapsed-minute charges and get the latest call status. |
| `POST` | `/calls/:id/end` | Yes | End an active call. |

Calls cost ₹1 per started minute. The first minute is charged when the call starts; subsequent minutes are charged when a heartbeat or call-status request settles elapsed usage. A call ends automatically when its balance is exhausted.

Run the test suite with `npm test`.
