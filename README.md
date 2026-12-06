# KrishiCo: AI Pre Order Marketplace for Small Farmers

Aethermind 2026, Agriculture track, Round 1.

KrishiCo lets small farmers and farmer groups open a harvest batch with an order cutoff. Households and bulk buyers pre order before the harvest. Orders and farms are pooled, a backup farm covers any gap, and payment is held until the buyer confirms delivery. The interface is Bangla first, with English available.

## The problem

Small farmers sell after harvest, so they carry the price and spoilage risk and depend on middlemen. Buyers pay high markups for produce that is often days old. Pre orders move the sale before the harvest, so the farmer knows the demand and the price in advance.

## Open the prototype

This is a static mockup. There is no backend and no build step.

1. Open `index.html` in any browser, or use the deployed link.
2. Pick "I am a farmer" or "I am a buyer".
3. Use the EN and Bangla toggle at the top.
4. On a laptop, the "App view" button shows the same screens in a phone frame. Add `#app` to the link to open it directly.

## Screens

Landing, Farmer Home, Open Batch (with produce photo upload), Net Income, Buyer Browse, Order and Pool, Payment Held, Track Order, Bulk Buyer Pool.

## How the product is organised

The concept is split into nine modules, shared by every screen and by the deck.

| Group | Modules |
| --- | --- |
| People | M1 Accounts and roles |
| Marketplace | M2 Harvest batches, M3 Pre orders, M4 Pooling and backup farms |
| Delivery and money | M5 Handover modes, M6 Held payment and refunds |
| Intelligence | M7 Price suggestion, M8 Cost and net income, M9 Demand signals |

KrishiCo owns no trucks. Delivery is priced at cost and handled through pickup points, farm collection, or a third party partner. Matching is local first: upazila, then district, then division. The pilot is limited to crops. Dairy, fish, poultry, eggs and honey follow the same flow later.

## What is real and what is mocked

Real in this repo: the full clickable interface, the Bangla and English text, the photo upload on the device, and the price and net income arithmetic shown on screen.

Mocked: accounts, payments (bKash, Nagad, cash), orders, farms, and all prices. The numbers are sample values for one brinjal batch. There is no live market data and no server. The AI price suggestion in the prototype is a fixed rule over sample inputs, not a trained model.

## Planned data and testing

The price module is designed to read the daily price reports published by the Department of Agricultural Marketing (DAM), plus weather data. The plan is to test it on fixed dates that were not used to build it, and to compare it against a simple baseline of "same as last week". This test is not built yet.

## Tech

One HTML file with plain JavaScript and CSS, inline icons, and no external requests, so it works on slow connections and can be opened offline.

## AI and API use
Claude was used in prototyping. No API was used in the prototype.
## License

MIT. See `LICENSE`.
