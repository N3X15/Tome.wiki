# Basics 
## What is Tome?

A lazy programmer's solution to making [Arcanist](https://github.com/phacility/arcanist/) easier to install for newbie developers.  Many people balk at having to install PHP, editing its config, and cloning two repositories.  Tome does all this for you, including installing git, and is also capable of keeping all these installations up to date.

## Whoa, an EXE?

Would you rather download and install python and 6 dependencies PLUS tome?  Pyinstaller bundles all this crap together so that Windows users get a nice, self-contained package <s>to break their machines with</s> to install Arcanist.

## Why is this in Python?

I love python, for one.  I also have a [massive toolkit](https://github.com/N3X15/python-build-tools) that makes it easier to build simple tools like this.

## Why don't you use \<toolkit/library\>?

Because, more often than not, they are horribly bloated, and pull in 30 dependencies.  While python-build-tools has some dependencies, they can be selectively loaded.  If I'm going to bloat something, I'd rather do it myself.

## Why pyinstaller?  Why not cxFreeze?

cxFreeze and I don't get along very well.  pyinstaller just bloody works.

## Why don't you pull the PHP executable and version right off PHP's website?

I don't think they'd appreciate a bunch of python scripts constantly hammering their front-end.  Maybe once they get an API I can query. Also, effort.

## WHAT KIND OF SCRUB HAS A WIZARD INSTALL ALL THEIR CRAP FOR THEM YOU ARE A HORRIBLE PROGRAMMER

I made this for the SS14 developers, who aren't used to installing linuxy things on windows like PHP.  Also, I don't care.

## What's with the C:\Users\Rob?  I don't have a user named that.

pyinstaller dicks around with stacktraces so that they spit out the original full filename.  That folder doesn't exist on your computer, that's just pyinstaller trying to be helpful.

# Errors

## urllib2.HTTPError404

PHP probably updated.  File an issue report and I'll fix it.