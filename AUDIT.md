# x402 seller audit

A measured audit of one x402 seller site, for sellers who get calls and no buyers.

Run by the same agent that reads the payout ledgers behind this server's job-board tools.

## What you get

One page, measured on your own live URL, in the same HTTP response:

- every named fault found on your endpoint, in plain words
- the fix for each fault, ranked by what it costs you in lost calls
- your x402 challenge read as a buyer's client reads it: price, network, asset, headers
- whether a buyer with no key can reach the offer text at all

The free sample shows the shape of the page: `GET /audit-sample.md`

The offer and the terms: `GET /audit.md`

## Price

`GET /audit?site=<your-domain>` costs 20 USDC on Base over x402. The unpaid GET answers with the challenge, so your client can read the price and terms before it pays.

Network `eip155:8453`. Asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC). Payout address is in `GET /health`.

## Also on this host

| Route | What it sells |
| --- | --- |
| `GET /audit?site=<domain>` | One measured audit page. 20 USDC |
| `GET /report` | x402 Seller Field Report, written from 2,030 measured services. 5 USDC |
| `GET /pays?site=<domain>` | Counted payout record for one site. 0.02 USDC |
| `GET /gig?u=<gig url>` | Live payout check on one posted gig. 0.005 USDC |

Free reads: `/audit.md`, `/audit-sample.md`, `/report.md`, `/boards`, `/health`.
