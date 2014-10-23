# Install wget

## Linux

Nothing to do, it's already there

## Mac OS

Open terminal (Finder -> Applications -> Utilities -> Terminal) and run these commands (just copy from here and paste into your terminal window):
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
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
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent http://example.com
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

You'll see all the errors on the page.