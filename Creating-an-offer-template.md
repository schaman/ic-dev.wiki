# Prerequisites

Creating a template includes some basic HTML writing, but it is okay if you are not too good in it, this instruction contains comprehensive examples.

So, you have found a beautiful webpage you would like to convert into a landing template.

First of all, save it to your local disk. You can download or [[grab it|Howto: Grab a webpage]].

Open the containing folder with [Sublime Text](https://www.sublimetext.com) (or any other editor you like) and select the index.html (or _somethingelse_.html) file.

# Understanding placeholders

A static webpage contains all the texts right inside, so the data gets mixed with its presentation (formats, fonts and so on):
```
<h1>Join the event: Marketing Conference in Istanbul</h1>
<h2>July 15 at 9am<h2>
```
**Template** is just a webpage containing **placeholders** instead of text. This means presentation is separated from data.
```
<h1>Join the event: {{ event.title }} in {{ event.location }}</h1>
<h2>{{ event.date }} at {{ event.time }}<h2>
```
All placeholders are replaced by corresponding data by the process of rendering. In that case, if the event happens every week, we just call our template with different parameters.
```
event:
  title: Marketing Conference
  location: Paris
  date: July 22
  time: 9am
```
produces this:
```
<h1>Join the event: Marketing Conference in Paris</h1>
<h2>July 22 at 9am<h2>
```
and on the next event I don't have to edit my webpage, just change some parameters:
```
event:
  title: Pool Party
  location: my apartment
  date: Today
  time: 6pm
```
produces this:
```
<h1>Join the event: Pool Party in my apartment</h1>
<h2>Today at 6pm<h2>
```

One data piece is often contained in multiple places of a webpage. A conference name can be found in a page title, heading, and maybe also in registration form. Moreover, a real webpage contains tons of presentation info – tags, stylesheets, icons, images. So it's getting harder to find and replace the data inside presentation.

Template with placeholders is a convenient way to deal with it.

# Loops

Sometimes you need to format not just a solid piece of text, but some repeating block. For example, your static page has a list with an image next to each item:
```
<ul>
  <li>
    <img src="img/bullet.png"/> Awesome feature #1
  </li>
  <li>
    <img src="img/bullet.png"/> Awesome feature #2
  </li>
  <li>
    <img src="img/bullet.png"/> Awesome feature #3
  </li>
</ul>
```
If you are sure that you'll always have exactly 3 items, you can just use 3 placeholders:
```
<ul>
  <li>
    <img src="img/bullet.png"/> {{ features.item1 }}
  </li>
  <li>
    <img src="img/bullet.png"/> {{ features.item2 }}
  </li>
  <li>
    <img src="img/bullet.png"/> {{ features.item3 }}
  </li>
</ul>
```
But what if there can be any number of items? In this case data with item #4 and greater will be placed nowhere – there is no such placeholder in your template. And if you have only 2 items, the third bulled will be just lonely hanging without any text next to it.

You need a **for** loop!
```
<ul>
  {% for item in features.items %}
    <li>
      <img src="img/bullet.png"/> {{ item }}
    </li>
  {% endfor %}
</ul>
```

***

[[Offer]] data is included into a template via placeholders like this:

`{{ offer.title }}`

# Template class

The offer data significantly differs depending on offer class.

> analyzing classes...

A template should contain placeholders for every bit of standard offer data of chosen class.

However, some templates are short, e.g. pre-order page with video+form only. This kind of template is also acceptable. User should be warned that it's a "special" template and does not contain every bit of structure.


## List of standard placeholders

```
offer:
  title: Sign up to be part of the Webinar of the Year
```

# Twig

* [Creating a loop](http://twig.sensiolabs.org/doc/tags/for.html)