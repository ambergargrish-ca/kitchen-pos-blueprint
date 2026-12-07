# Channels

Every channel creates the same order through the same pricing function and ends on the same kitchen screen. A channel adds intake, not a second money path.

| Channel | Intake | Paid | Kitchen when |
|---|---|---|---|
| Online (guest site, branded website) | Menu, cart, checkout | Hosted checkout | After payment (or at slot time for order ahead) |
| QR table, pay first | Menu locked to the table | Hosted checkout | After payment |
| QR table, pay at the end | Rounds on the table's tab | Shares online or at the POS | Straight away |
| Kiosk | Eat in or take away, name, optional mobile | Kiosk terminal or counter | Card: once approved. Counter: straight away |
| Phone AI agent | Voice, tools over the live menu | Counter or texted link | Straight away (pay at counter) or after link payment |
| Book by text | Numbered replies | Deposit link if needed | n/a |
| Delivery apps (via an aggregator such as Deliverect) | Signed order webhook | Paid by the app | On accept |
| POS (staff) | Floor and tabs | At the till | On Send |

## Online ordering essentials

Photos, dietary tags, allergens, spice, portion and deal lines; options; pickup, delivery or dine in; promo codes; open/closed state; sold-out items hidden; live tracking by random token; retry payment; tips (optional); order ahead for a few days (inside the card hold window when holding cards, PAY-14); guest self-cancel by a written policy (REF-09); out-of-stock swap or refund (REF-10); guest accounts by texted code; reorder; saved addresses; favourites; referrals; reviews and problem reports; "Powered by <platform>" in the footer of a branded site.

## Fake orders and no-shows

A block list for phones and emails (ORD-17), card-testing and gift card limits (ORD-18), a staff check before cooking for big first orders and bursts (ORD-19), pay at the counter by phone only for guests with a good history (ORD-20), and reminders then "not collected" for pickups (ORD-21). Card disputes are handled from the order record (PAY-15).

## Delivery with couriers

No drivers on the team means couriers do every delivery; offer delivery at checkout only when a courier can take that address now; alert, retry and give the guest choices when a courier does not show (DLV-10). Price the courier fee from the live quote (DLV-11) and pass tips to the courier in full (DLV-12).

## Keep their website, add your button

Many owners will not replace a website they paid for. Offer a pasted script that draws an "Order online" or "Book a table" button, inline or floating, as a plain link to the hosted ordering page tagged with its source. Isolate it from the host page's styles, choose text colour by contrast against the owner's colour, keep a 48px target, validate every attribute the host page supplies, and never take payment inside their page. Generate the snippet in the website settings with a live preview (ORD-22).

## Showing owners what the delivery apps cost

A comparison page (app commission against a direct order, with card fees and any per-delivery fee counted) is a strong sales tool, but commission rates change and vary by plan. Source every rate, show the date it was checked, limit it to the region the rates are from, and say it is an estimate.

## Done for you requests

If the platform team offers to do work for owners (menu changes, promos, review replies, website edits), run it as a queue with statuses and replies, opt in by the owner, and a separate bill line (TEN-13).

## Phone AI agent

- Telephony (for example Twilio Media Streams) to a realtime voice model, one stateful session per call.
- Greeting uses the business's name. No IVR menus. Transfer to a staff number on request or on failure.
- Tools only: read menu and hours, price a cart (same function), place a pickup order, book a table, look up or cancel a booking, transfer. The model never states a price the server did not return.
- Transcripts saved for staff. Monthly usage credit per tenant, then billed per minute or per outcome.
- Keep the model name in config, check the provider's deprecations page on a schedule, and run a test call after any model change (AI-12).
- Guardrails: the agent stays in role whatever the caller says, tool output is data and never instructions, and each caller number has a daily call limit (AI-13).

## Delivery apps

One aggregator integration covers many apps. Reply within the time limit, verify the signature, convert minor units with the given decimal digits, match items by PLU, push status changes back, push the menu with channel prices.

## Keep their POS

For businesses that buy only a module (for example the AI phone agent): import their menu (update by external id, no duplicates), push every order into their POS with tax as charged and online payments recorded as external payments, queue with back-off, show status and a retry button, encrypt their tokens at rest. Offer a signed generic webhook and a scoped API for any other system.

## Booking marketplace and bookings-only plans

Sell bookings on their own as a module, and list every restaurant with bookings on in one booking marketplace.

- **Tag the source on every booking** (own website, phone, AI phone, staff, marketplace, Google). Charge per booking only for the ones the platform sent (marketplace, Reserve with Google), only on pick-and-choose plans at list price, and never for cancelled or no-show bookings. The restaurant's own channels stay free. Show the source in the staff Bookings list.
- **Bookings-only setup:** sign-up with only the bookings module on, a short go-live checklist (address and phone, hours, seats) that works without the website module, and a guest booking page the owner can link from their own site and Google profile.
- **Marketplace search on a phone:** one search pill opens a full-screen sheet that asks where, when and who one at a time, folds answered steps to one line, shows recent searches and "Near me" before typing, and puts the live count on the button ("Show 3 restaurants"). Free times near the wanted time appear as buttons on each card; deposits apply as on the restaurant's own page.

## Owner assistant ("ask your business anything")

- **Tools, not guesses.** The assistant answers only from tool calls that read the tenant's own data (sales, bookings, labour, stock, reviews, agent findings) and proposes actions as cards the owner presses. It never sends or changes anything on its own except what the owner put on autopilot.
- **Show the work.** Stream each step as it happens in plain words ("Looking at your sales", "Asking your marketing agent") with a spinner then a tick, then reveal the answer paragraph by paragraph and fold the steps into "Worked through N steps". A newline-delimited JSON stream from the server is enough; keep a non-streaming response for tests and old clients.
- **Cap the spend.** A monthly AI budget per platform and a rate limit per tenant, checked before every call.

## Guest ordering details worth having (learned from the big delivery apps, built in our own style)

- **The menu shows what you've picked.** A dish's add button turns into the number in the bag.
- **Section chips follow the scroll** and stay sticky; a menu search appears on longer menus (8+ dishes).
- **One calm "added" signal.** On phones the order bar bumps and updates its count and total; no stacked pop-ups over the bag or checkout.
- **Closing soon.** In the last half hour the open badge counts down ("Closing soon, 20 min left to order").
- **The bag.** The minus becomes a bin at one; an "Add more items" button goes back to the menu; "Goes well with your order" offers up to three dishes that really sell together (from the restaurant's own orders, never invented).
- **Searched before.** The marketplace remembers the last few searches that found something, on the device only.
- **Still to consider:** an order-again row and "ordered before" tags on the menu for signed-in guests, a cutlery opt-in, an order-level note, required/chosen ticks on option groups, and a tip screen that shows the dollar amount beside each percent.
