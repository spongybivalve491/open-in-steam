# open-in-steam

Opens a Steam store page in the Steam client from an ordinary web link.

Email apps remove `steam://` links, so the rain report's Games report links game
names here instead: `https://spongybivalve491.github.io/open-in-steam/?app=<Steam app id>`.
On a computer, the page hands off to `steam://store/<app id>` (the browser may ask
to open Steam the first time) and offers the web store page as a fallback. On a
phone, it goes straight to the web store page.
