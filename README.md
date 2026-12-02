# ZalTrack for Hermes Agent

Zalando prices for [Hermes Agent](https://hermes-agent.nousresearch.com), through the [ZalTrack](https://www.zaltrack.dev) API.

- **Find a product** on five Zalando stores and get its article reference.
- **Know if a price is good**: the product's price history with its lowest, highest and average price.
- **Watch prices for you**: add products to a watchlist, set a target price, and ZalTrack checks them on a schedule and emails you when the price drops or the product is back in stock. Hermes can add, adjust, check and remove them in conversation.

Zalando stores: zalando.de (`de`, default), .fr, .it, .es and .co.uk.

## Contents

- [Install](#install)
- [How it works](#how-it-works)
- [Tools](#tools)
- [Is this a good price?](#is-this-a-good-price)
- [The watchlist](#the-watchlist)
- [Example prompts](#example-prompts)
- [Credits and errors](#credits-and-errors)
- [What it does on your machine](#what-it-does-on-your-machine)

## Install

```sh
hermes plugins install zaltrack
```

Hermes asks for `ZALTRACK_API_KEY` during the install. Create a key in the [ZalTrack dashboard](https://www.zaltrack.dev/app).

Answer yes to `Enable 'zaltrack' now?`, or run `hermes plugins enable zaltrack` later. The tools join the `zaltrack` toolset, which is on by default; turn it on or off in `hermes tools` like any other toolset. They stay hidden from the model until the API key is set.

## How it works

Each tool is one HTTPS call to `https://www.zaltrack.dev/api/v1`, authenticated with your key. ZalTrack reads prices from Zalando on a schedule and keeps every price it reads. Because that history is shared, a product someone else already tracks comes with months of prices the day you look at it.

```
Hermes  ──tool call──▶  plugin  ──/api/v1/...──▶  zaltrack.dev  ──scheduled checks──▶  Zalando
        ◀──JSON──────          ◀──JSON──────────            ──email alerts──▶  you
```

Most tools only read what ZalTrack already knows and are free. Each price check of a tracked product (scheduled, or `zaltrack_check_now`) costs 1 credit.

## Tools

| Tool | What it does | Input | Credits |
|---|---|---|---|
| `zaltrack_search_zalando` | Search a Zalando store (sponsored results included) to find a product's article reference. Up to 30 searches per hour. | `query` | free |
| `zaltrack_price_history` | Every price ZalTrack has read for the article reference over the period (90 days by default), with the lowest, highest and average. Up to 600 reads per hour. | `article_id` | free |
| `zaltrack_track_product` | Adds a product to the watchlist by article reference or Zalando product link, with an optional target price and check interval. | `product` | 1 per check |
| `zaltrack_list_tracked` | The watchlist with current prices and trends. Filters: `drops`, `target`, `out_of_stock`, `attention`, `paused`. | none | free |
| `zaltrack_tracked_product` | One tracked product: price, stock, target, check interval, last error and full price history. | `product_id` | free |
| `zaltrack_update_tracking` | Changes the target price, drop and restock alerts, check interval, or pauses and resumes checks. | `product_id` | free |
| `zaltrack_check_now` | Checks the price right away, at most once every 5 minutes. | `product_id` | 1 |
| `zaltrack_stop_tracking` | Removes the product and its price history from the watchlist. | `product_id` | free |
| `zaltrack_account` | Plan, credits left, tracked products and their monthly credit use, alert email cost, readable history, requests left on the free plan. | none | free |

Every tool that takes a article reference also takes `marketplace` (`de`, `fr`, `it`, `es`, `co.uk`; `de` by default).

## Is this a good price?

Ask Hermes and it combines two free calls:

1. `zaltrack_search_zalando` finds the article reference if you gave a name.
2. `zaltrack_price_history` shows where today's price sits between the lowest, highest and average of the last months.

When the product has no history yet, `zaltrack_track_product` starts one.

## The watchlist

- **Adding:** `zaltrack_track_product` adds a product by article reference or Zalando product link. The first check runs within seconds; `wait: true` returns its result in the same answer.
- **Alerts:** with `target_price`, ZalTrack emails the account owner when the price reaches it. With `alert_on_drop`, it emails on every drop and when the product is back in stock. Each alert email costs credits (20 on the free plan, 10 with a pack or Starter, 3 on Pro, 1 on Business); on the free plan, only the first 5 products with an alert send emails.
- **Interval:** `interval_minutes` is 1440 (daily) by default. Faster checks need a credit pack or a paid plan: every 60 minutes with a pack or Starter, 30 with Pro, 5 with Business.
- **Cost:** each check costs 1 credit, so a product checked daily uses about 30 credits a month. Failed checks are refunded. `paused: true` stops the checks and the cost without losing the history.
- **Removing:** `zaltrack_stop_tracking` deletes the product and its history; its description tells the model to ask you first.

## Example prompts

- "Find the Nike Air Force 1 on zalando.fr and give me its article reference."
- "Is €89.95 a good price for NI112N022-A11 on zalando.de?"
- "Track this link and tell me when it drops under €70: https://www.zalando.de/…"
- "Which products on my watchlist hit their target price?"
- "Check the price of my tracked jacket now."
- "How many ZalTrack credits do I have left?"

## Credits and errors

- Searching, history, the watchlist and the account are free. Price checks cost 1 credit each, alert emails a few. The cost is in each tool's description, so the model knows it before it calls. The free plan includes 200 API requests a month and reads the last 30 days of history; a plan or a credit pack lifts both. Plans and prices: [zaltrack.dev/pricing](https://www.zaltrack.dev/pricing).
- Errors come back to the model as `{"error": "ZalTrack: <message>"}` with the API's own message (invalid key, no credits left, rate limit), so it can fix the input instead of stopping. When a scheduled check fails, the reason is in the product's `last_error`.
- Calls time out after 60 seconds.

## What it does on your machine

- **Network:** calls `https://www.zaltrack.dev/api/v1` only, with your `ZALTRACK_API_KEY`, and refuses a redirect to any other address, so the key never leaves that host. Some calls use credits on your ZalTrack account.
- **Credentials:** reads the key only through Hermes's secret scope. It stores nothing.
- **Nothing else:** no files written, no processes started, no telemetry, no self-update. Standard library only, no dependencies.

## Development

```sh
python -m pytest
```

The tests mock the network and run without Hermes installed.

## Contact

- Source: https://github.com/zaltrackdev/hermes-plugin-zaltrack
- ZalTrack: https://www.zaltrack.dev
- Issues: https://github.com/zaltrackdev/hermes-plugin-zaltrack/issues

## License

MIT

ZALANDO® is a registered trademark of Zalando SE. ZalTrack is not affiliated with, endorsed or sponsored by Zalando.
