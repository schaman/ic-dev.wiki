Offer is a single marketing effort of selling a set of [[product|product]] options.

One offer = one landing, maybe with split-testing.

# Marketing (offer data)

Offer contains structured marketing information for landing page (offer data), like:

- title, date and place of event (textual)
- heading: subtitle, video, image
- intro, outro
- semantic sections: customer, topic, screenshots, format, authors, reviews, productmap

User is welcome to fill structure with his products' marketing data, and then choose a landing template. The template will be filled with product data automatically (landing generation).

User can switch template anytime. User is free to edit generated landing. However, user should be warned that editing and switching are mutually exclusive, i.e. he will lose edits if switching.

## Landing generation flow

1. Entering offer title
2. Entering required marketing data
3. Adding optional data like product features and testimonials
4. Choosing a template
5. Optionally editing generated page

## Creating new templates

You can use a variety of predefined templates. If an existing template is not exactly what you are looking for, you can edit generated page, or make a copy of existing template and edit it, or even create your own template.

Creating a template requires some additional knowledge of HTML and Twig, but we have quite simple beginner instructions.

So, you have found a beautiful webpage you would like to convert to landing template.

First of all – you don't have to create a template if you wish to use it only once. You can load it to [[Themes|Themes]] and use it for your offer right away.

If you still wish to use your template with offer functionality, i.e. filling it with your product data automatically, then you should [[create an offer template|Creating an offer template]].

## Custom data

Some templates contain extra data like schedule, FAQ and other pieces not included in standard data.

Offer should be able to store such custom data with the note that it's special and suitable only for use with particular templates.

# Options

Offer includes options. Each option:

- references a set of [[products|product]]
- has its price
- payment conditions
- deadlines
- discounts and so on.

## Pricing

Price and payment may be replaced with requiring user to perform some other action like confirming email, sharing offer with friends and so on.

Option can have either a price or a set of required actions. If you want both variants available, you should create two distinct options.

Price may change depending on time. Deadlines and so on goes here. Option may have limited availability time: startAt / due.

# Order flow

Each option references an [[order|order]] flow. This includes:

- "Your order is placed" page
  - Please confirm – may include upsell
  - Payment page
- Order confirmation letter with link to Confirmation page
- Confirmation page with link to Assets page
- "You forgot to pay" letter with link to payment page

Asset access pages are controlled by [[product|product]].