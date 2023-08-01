Welcome to the ozone wiki!

# ozone (aka Sigyn) User Manual

## Overview

ozone _(formerly known as **Sigyn**)_ is a Limnoria plugin built to fight spam and other abuse on an IRC network. At a high level, it utilizes [TimeoutQueue](https://github.com/ProgVal/Limnoria/blob/master/src/utils/structures.py#L308) to record abuse and then issue a kill and g-line if the abuse reaches a configurable threshold. Other factors can influence the threshold, including if there has been a lot of recent abuse on a channel or if defcon mode is enabled.

ozone was primarily developed for [Libera.Chat](https://libera.chat/).  This fork _(and thus **this wiki**)_ were modified to work with [IRC4Fun](https://irc4fun.net/)'s [InspIRCd-3](https://github.com/IRC4Fun/inspircd).

### NOTES  
This wiki is outdated, though most of the content is still helpful.  Work to update the wiki (as time permits) is _coming soon_.