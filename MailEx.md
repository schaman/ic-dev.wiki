# MailEx is a bulk mailing system

## Campaign bundle

Campaign bundle controls how mails are sent. It knows nothing about subscribers, confirmations, groups and so on. You create a campaign, fill it with mails (create a mail for each recipient in campaign), and tell it to send itself. It makes sure your mails are sent, and receives callbacks to mark mails with statuses – sent, delivered, open, click and unsub.

* **Campaign** is a set of messages sent to multiple recipients. They all have same subject and text.
* **Mail** is a single message to one recepient of a campaign.

## Flow bundle

### Flow is a set of campaigns

Flow can be of type:

* **Newsletter** – for date-based sending, like daily newspaper or monthly magazine. Every subscriber gets the same message at the same time. In January everyone gets January newsletter.
* **Chain** – for subscription-date-based sending. Subscriber gets a set of messages after subscription. If I subscribe 01 Nov, I get first message on 01 Nov, second on 02 Nov and so on. If I subscribe on 15 Dec, I get first message on 15 Dec, second on 16 Dec and so on. Each message defines how long it should wait before sending itself.

Newsletter examples:

* **Newsletter** – is a regular Newsletter, like monthly company news.
* **One-timer** – is a Newsletter flow with a single campaign. Like marketing offer for a subset of subscribers.
* **Eventual** – is a Newsletter for a specific event. For everyone ordered a product.

### Flow is a set of subscribers

Flow defines its **members** – the subscribers it is sent to.