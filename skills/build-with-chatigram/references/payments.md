# Payments and orders in Applications

Any Application can take money, not only shops: a booking, an appointment, a car rental, a course, a donation or a service. The same widgets and the same three ways of paying work in all of them.

## Ask the owner which way

Before building payments, ask in one short question how they want to be paid, and explain the choices in plain words:

| Way | Best when | How buyers pay | Tool |
| --- | --- | --- | --- |
| **Orders without online payment** | No payment account yet, any currency, pay later | The order or booking is saved as Awaiting confirmation; the owner confirms it and the payment by hand: bank transfer, cash, card machine, or the owner's own payment link | applications_set_manual_orders |
| **The owner's own Stripe or PayPal account** | The owner already has Stripe or PayPal and wants card payments with no Chatigram fee | On Stripe's or PayPal's own page, straight into the owner's account; the order becomes Paid when the provider confirms it | applications_set_payment_connection |
| **Online payment through Chatigram** | The owner wants Chatigram to set up a Stripe account for them | On Stripe's page into the organization's own account; Chatigram's fee is taken off each payment | applications_payments_set |

Only one way is active at a time: Chatigram's payments, then the owner's own account, then orders without online payment. Never ask for card, bank or identity details, or for API keys, in chat.

## What the Application needs

1. **An orders table**: a table with a TEXT reference column, and usually items, total and a TEXT Status column. Set it with applications_payments_set checkout (ordersTableId, referenceColumnId, itemsColumnId, totalColumnId, statusColumnId). Every payment or order is saved there for the buyer, and its Status follows the payment.
2. **What is sold**:
   - Several items with prices (products, services, rental cars, tickets): a table with a name column and a NUMBER price column, set as productsTableId, nameColumnId and priceColumnId. Show it with Records display cards, cartButton true and details true, and put a Cart on /cart.
   - One fixed price (a consultation, a deposit, a booking fee): a PayButton with props ("label", amount: "25.00", "description", "returnPath"). No products table is needed.
3. **Sign-in** for buyers (applications_identity_configure), so each order belongs to someone and appears in their own list (Records onlyMine on the orders table).
4. **A return page**: returnPath on the Cart or PayButton, usually the buyer's own orders or bookings page with a PaymentStatus widget, which shows what the payment provider confirmed.

Prices always come from the server: the products table or the PayButton's amount, never from the visitor's page.

## Orders without online payment

applications_set_manual_orders: enabled true, currency (three letters, for example USD, EUR, GBP, CAD or JPY), optional currencyLabel (a word shown after amounts), instructions (how to pay, shown after the order) and paymentLink (the owner's own payment page; the words amount, currency and reference, each in braces, are filled in there).

The Cart shows Place order and a PayButton saves a request; both save an order as Awaiting confirmation and show the reference, the instructions and the payment link. The owner changes Status by hand: Confirmed, Paid, Shipped, Completed or Canceled.

## The owner's own Stripe or PayPal account

1. Read applications_payments. gatewayAccounts lists the Stripe (stripe → token) and PayPal (paypal → token) connections the organization already added.
2. None yet: the owner adds one in Chatigram, never in chat. Give connectionsUrl from applications_payments, or tell them to open Application > Payments and orders > Connect Stripe or Connect PayPal. What they need:
   - Stripe: a secret key from Stripe Dashboard > Developers > API keys (a test key starts with sk_test_).
   - PayPal: the client ID and secret of a REST app from PayPal Developer Dashboard > Apps & Credentials, and live or sandbox.
3. When the connection is there, call applications_set_payment_connection with enabled true, connection, accountId and the currency.
4. Buyers then pay on the provider's page. Chatigram asks the provider whether the payment went through, both when the buyer returns and again later, before the order shows Paid. Refunds and payouts are in the owner's Stripe or PayPal dashboard.

The same connections also power workflow nodes: Create Payment Page, Get Payment and Refund Payment for Stripe and PayPal, for example to email a payment link for an invoice.

## Online payment through Chatigram

applications_payments shows whether it is offered for the organization and the state of its account. With no account yet, call applications_payments_account_link and give the owner the link with one sentence; they finish Stripe's form themselves. When the account is ready, ask whether to start, then applications_payments_set enabled true. Sales and refunds are in Studio, Application > Payments and orders.

## Any other payment provider

- Its own payment page or link: use orders without online payment with paymentLink, and the owner confirms each payment.
- An API: a workflow with an HTTP Request node can call it, for example when a new order row is added, and update the order's Status. Only mark an order Paid from the provider's own answer.

## What was sold

When the owner asks how sales are going, applications_sales lists them, newest first, with the buyer, the amount, what the organization receives and what was refunded. Orders confirmed by hand are rows of the shop's Orders table: read those with read_records.

## Never

- Never replace a Cart or PayButton with a form: forms can't price or pay.
- Never show "paid" from the return address alone; PaymentStatus asks the server.
- Ordering and paying are off in preview links; test them on the published Application, after the owner agrees to publish.
