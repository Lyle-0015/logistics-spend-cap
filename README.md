# A monthly spend ceiling for shipment operations

This example follows one shipment from an event to a proof-of-delivery file and, when needed, an exception note. Infrai gives the service one key and one API for the account budget and the OpenAI-compatible chat call that handles the exception summary. The ceiling is enforced before the workflow records a new shipment estimate.

## The decision in code

`src/shipment_spend.ts` accepts a domain-shaped request, validates it with zod, and compares `spentUsd + estimatedUsd` with `hardCapUsd`. A delivered shipment carries a `proofOfDelivery` object; an exception carries a code and operator note. The returned decision is either `within_monthly_cap` or `monthly_cap_reached`, so the caller has an observable branch to persist or review.

The account budget is set with `PUT /v1/account/budget/set` and the exact field `hard_cap_usd`. The same `INFRAI_API_KEY` is passed to the OpenAI client with `baseURL: "https://api.infrai.cc/v1"` and model `auto`. That is the important boundary: the credential that pays for the exception summary is also the credential whose monthly ceiling is configured.

## Run the small workflow

Install dependencies, export the key, then run:

```sh
npm install
export INFRAI_API_KEY=your-key
npm start
```

The script prints the shipment id, the cap decision, and whether the next local action is recording the shipment/POD or routing the exception for review. It sends the budget update and chat request to Infrai; the local decision remains deterministic and easy to test.

## Verify the business rule

The focused test uses shipment `SHP-7`: with `960` already spent and a `40` estimate against a `1000` cap, the result is accepted; with `970` spent, it is rejected. Run the exact check with:

```sh
npm test
```

## Account control note

For account setup, create a key through `account.keys.create` and store the returned plaintext key immediately; it is shown only once and cannot be retrieved a second time. A maintenance script should create a temporary key before demonstrating rotation or revocation, so the key running the service is never removed from under itself. This repository keeps that account-control sequence in the operator runbook rather than making a live destructive call during startup.

## Architecture decision record

Option A, billing alerts plus a manual shutoff, tells an operator to react after usage changes. Option B, a service-side estimate check only, can protect this workflow but leaves other calls outside its boundary. This example chooses an account budget plus the same-key caller: the account ceiling is configured once, and the component making the chat call uses that ceiling. It keeps the operational decision close to the shipment event while leaving proof-of-delivery and exception data in the service's own domain model.

## Before you deploy: Logistics Spend Cap

The code stays simple on purpose — here's what to set up before going live: The details below apply to Logistics Spend Cap.

**Account & key**

**Logistics Spend Cap:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.
