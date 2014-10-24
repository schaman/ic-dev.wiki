This manual explains how to get a fully working copy of some webpage ready to use locally or be uploaded to your website.

# Install wget

## Linux

Nothing to do, it's already there

## Mac OS

The suggested and easiest way to install wget is using HomeBrew: http://brew.sh/

### Install HomeBrew

Open terminal (Finder -> Applications -> Utilities -> Terminal) and run this command (just copy from here and paste into your terminal window):
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Install Wget
Run this in terminal:
```
brew install wget
```

Then run wget:
```
wget
```

If installation was successful, you will see something like:
```
wget: missing URL
Usage: wget [OPTION]... [URL]...

Try `wget --help' for more options.
```

If you see this:
```
-bash: wget: command not found
```
it means installation has failed and you should visit http://brew.sh/ for detailed installation instructions.

## Windows

Download wget for Windows here http://downloads.sourceforge.net/gnuwin32/wget-1.11.4-1-setup.exe

Run it and follow installation instructions

Open terminal (Hit Win+R, type `cmd`, hit Enter) and run wget:
```
wget
```

You should see something like:
```
wget: missing URL
Usage: wget [OPTION]... [URL]...

Try `wget --help' for more options.
```

That means you have wget successfully installed.

# Download the page

Run this:
```
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent --user-agent="Mozilla/5.0 (Windows NT 5.2; rv:2.0.1) Gecko/20100101 Firefox/4.0.1" http://example.com
```
where `http://example.com` is the webpage of your interest.

By default wget is downloading to the current folder creating subfolder with the website name. Assuming you just ran terminal it will be your home folder.

* **Linux:** ~/example.com
* **MacOS:** Open Finder, then in top menu choose Go -> Home, locate folder named example.com there.
* **Windows:** Open your home folder, locate folder named example.com there.

# Check the webpage

Open downloaded page in your browser. Simply double-click index.html or _somethingelse_.html located in example.com folder.

The webpage should open and look exactly like it looks on the originating site. If some background is missing, you can fix that on the next step.

# Fix missing resources

For this step you need to download and install:
* Google Chrome: https://www.google.com/chrome/browser/
* Sublime Text: http://www.sublimetext.com/

Open downloaded page in Chrome.

Hit Cmd+Alt+J or choose More Tools -> Javascript Console from menu.

Chrome console opens and you see all the errors on the page.

You're lucky if page contains no errors, usually there are 5-10 of them. For example:
```
Failed to load resource: net::ERR_FILE_NOT_FOUND file://connect.facebook.net/ru_RU/all.js#xfbml=1
Failed to load resource: net::ERR_FILE_NOT_FOUND file://vk.com/images/icons/share_logo_2x.png
Failed to load resource: net::ERR_FILE_NOT_FOUND file://www.google-analytics.com/analytics.js
Failed to load resource: net::ERR_CACHE_MISS https://vk.com/widget_like.php?app=...
Failed to load resource: net::ERR_CACHE_MISS https://vk.com/widget_comments.php?app=...
XMLHttpRequest cannot load http://mc.yandex.ru/watch/... No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'null' is therefore not allowed access. index.html:1
```

## Understanding error messages

In general, there are few types of errors, and they are fixed differently depending on type.

### Original page errors

If you see something like
```
Failed to load resource: the server responded with a status of 404 (Not Found) http://example.com/... index.html:10
```
Notice the 404 status and a reference to original site (example.com). That usually means the original page contains same errors. As you can see, Chrome console shows file name and line number where the error resides. Here it is index.html, row 10.

Open downloaded folder in Sublime Text. Unlike usual text editors, Sublime can open not just a text file, but a whole folder and give you its own convenient navigation inside that folder. Use menu File -> Open and choose example.com in your home folder.

Locate the file with error (index.html here) and the mentioned line (10 here).

Now you find the erroneous tag. Usually it is a script
```
<script src="http://example.com/something.js"/>
```
a stylesheet
```
<link href="http://example.com/something.css"/>
```
or an image
```
<img src="http://example.com/something.jpg"/>
```
You can delete the whole erroneous tag. There are two possible notations of tag – full (open tag + closing tag):
```
<name attribute="value" otherattribute="othervalue">maybe some text</name>
```
or short:
```
<name attribute="value" otherattribute="othervalue"/>
```
Notice that the placement of a slash defines if it is a short notation or a closing tag of a full notation. You should delete the whole tag, not just the opening part.

## Widget errors

Widgets are parts of code provided by Facebook, Google, Yandex, Vkontakte and other services giving a page some features like visit statistics, comments or share buttons.

Good widget does not include schema (http or https) in its reference, but uses the same schema as the referring webpage. Your webpage is loaded from local hard drive, so all the services give in their widgets errors like:
```
Failed to load resource: net::ERR_FILE_NOT_FOUND file://connect.facebook.net/ru_RU/all.js#xfbml=1
Failed to load resource: net::ERR_FILE_NOT_FOUND file://vk.com/images/icons/share_logo_2x.png
Failed to load resource: net::ERR_FILE_NOT_FOUND file://www.google-analytics.com/analytics.js
```
Notice the file:// schema.

These errors will disappear when you will load the pages from remote location with http:// schema.

**BUT** you still need to fix something. Every widget contains API ID. When a website owner wants to use a widget on his pages, he registers himself on a widget provider's website (Facebook / Google / Yandex / Vk etc.) and obtains his personal API ID. If you will use the grabbed webpage with his API IDs, he will have access to all statistics and comments on YOUR webpage.

There are two ways to fix it:

### Delete the widgets

This option is good for metric services like Google (references to www.google-analytics.com) and Yandex (references to mc.yandex.ru).

You just delete these widgets and then register yourself with Google/Yandex and obtain your own code.

### Replace API ID

This option is good for **comment**, **like** and **share** widgets. You need comments and share widgets on your page too, right? Just change the API IDs.

Here are some examples of API IDs:

* Facebook
```
js.src = "//connect.facebook.net/en_US/sdk.js#xfbml=1&appId=645740123456789&version=v2.0";
```
* VK
```
VK.init({apiId: 4110123, onlyWidgets: true});
```
* Yandex
```
new Ya.Metrika({id:23300123, ...
<img src="//mc.yandex.ru/watch/23300123"...
```
* Google
```
ga('create', 'UA-47300123-1', 'auto');
```

Notice that API ID can be found on some pages more than once, so look carefully. Also, internet is not limited to Facebook and Google, there can more APIs than listed here.