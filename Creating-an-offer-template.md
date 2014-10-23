# Prerequisites

Creating a template requires some additional knowledge of HTML and Twig, but we have quite simple beginner instructions.

So, you have found a beautiful webpage you would like to convert to landing template.

# Understanding placeholders

[[Offer]] data is included into a template via placeholders like this:

`{{ offer.title }}`

A template should contain placeholders for every bit of standard offer data.

However, some templates are short, e.g. pre-order page with video+form only. This kind of template is also acceptable. User should be warned that it's a "special" template and does not contain every bit of structure.

## List of standard placeholders

```
offer:
  title: Sign up to be part of the Webinar of the Year
```

# Twig

* [Creating a loop](http://twig.sensiolabs.org/doc/tags/for.html)