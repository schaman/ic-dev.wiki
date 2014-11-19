Order is a record of customer's interest expression to accept an [[offer|offer]].

- Placed
  - Payment pending
  - Action pending
- Authorized (paid in full / paid partial / completed required action)
  - Shipment pending
  - Ticket issued
- Completed

Authorized order is one for which customer has completed payment or some other required action like (for free products) confirming email, sharing offer with friends and so on.

# Order structure

+ number
+ date
+ customer
- set of included products
- final price
- required prepay
- status? state? payment status? shipment status? is completed?
- is authorized

# Order placement

Order does not reference offer in any kind. It contains a copy of all relevant information – products, price, payment conditions – so the offer can be freely changed after some orders have been already placed.

# Order flow

- Product order page (if incoming request is not okay)
- Thank you + upsell page (thankyou) / OR / Payment page
- Confirmation letter (confirmation)
- Confirmed page + ? (confirmed)
- Asset letter
- Asset page