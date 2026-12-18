# open-in-steam

Opens a Steam store page in the Steam client from an ordinary web link.

Email apps remove `steam://` links, so the rain report's Games report links game
names here instead: `https://spongybivalve491.github.io/open-in-steam/?app=<Steam app id>`.
On a computer, the page hands off to `steam://store/<app id>` (the browser may ask
to open Steam the first time) and offers the web store page as a fallback. On a
phone, it goes straight to the web store page.

Once Steam comes to the front, the page closes its own tab, so clicking a link
in an email app leaves no empty tab behind. Browsers allow that only for a tab
another app opened, with nothing else in its history. If Steam doesn't come up,
the tab stays with the link to the web store page. If a browser asks for
permission to open Steam and the tab closes before you can answer, paste the
link into a tab you've already been using instead. The page can't close that
tab, so the question stays up.
