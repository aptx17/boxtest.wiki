Youtube Ads showing (pre roll and mid roll)
Chrome/Brave:

Chrome/Brave: Clearing Cache, cookies in chrome://settings/clearBrowserData
In Firefox: about:preferences#privacy click Clear history.
Chrome/Brave: chrome://net-internals/#dns -> Clear host cache
Chrome/Brave: chrome://net-internals/#sockets -> Select Close idle sockets, and click Flush socket pools
Chrome/Brave: chrome://settings/onStartup -> Open New Tab on startup (to prevent loading caching on startup)
Add the filter rules from below into your Browser/extension. (See the headings, uBlock Origin, Brave and Adblock Plus)
Refresh the Youtube website, and re-login (since clearing cookies)
Once these are done ^. Hopefully the youtube ads are gone

uBLock Origin:

uBO menu -> Open Dashboard -> Filterlists.
Click on Purge all cache, and then Update now.
Click on My filterlists Tab.
Add the following filter rules (one rule per line).
Or alternatively just add Fanboy Annoyances filter List, which has these rules.
`
||music.youtube.com^$csp=worker-src 'none'

||www.youtube.com^$csp=worker-src 'none'

youtube.com##+js(json-prune, 2.playerResponse.adPlacements playerResponse.adPlacements playerResponse.playerAds adPlacements playerAds)

youtube.com##+js(json-prune, 2.playerResponse.adPlacements)

youtube.com##+js(json-prune, playerResponse.adPlacements)

youtube.com##+js(json-prune, playerResponse.playerAds)

youtube.com##+js(set, ytInitialPlayerResponse.adPlacements, null)
`

Brave:

Open brave://adblock
Add the following rules (one rule per line).
Or alternatively just add Fanboy Annoyances filter List via brave://adblock, which has these rules.
||music.youtube.com^$csp=worker-src 'none'
||www.youtube.com^$csp=worker-src 'none'
youtube.com##+js(json-prune, 2.playerResponse.adPlacements playerResponse.adPlacements playerResponse.playerAds adPlacements playerAds)
youtube.com##+js(json-prune, 2.playerResponse.adPlacements)
youtube.com##+js(json-prune, playerResponse.adPlacements)
youtube.com##+js(json-prune, playerResponse.playerAds)
youtube.com##+js(set, ytInitialPlayerResponse.adPlacements, null)
Adblock Plus:

ABP menu -> Cog icon -> Advanced Tab.
Click on Update All Filters lists.
Add the following filter rules into (one rule per line) My filter list:
||music.youtube.com^$csp=worker-src 'none'
||www.youtube.com^$csp=worker-src 'none'
youtube.com#$#json-prune '2.playerResponse.adPlacements playerResponse.adPlacements playerResponse.playerAds adPlacements playerAds'
youtube.com#$#json-prune '2.playerResponse.adPlacements'
youtube.com#$#json-prune 'playerResponse.adPlacements'
youtube.com#$#json-prune 'playerResponse.playerAds'
youtube.com#$#override-property-read ytInitialPlayerResponse.adPlacements null
Brave Android:

Clearing the cache via Settings -> Privacy and security and Clear browser data.
Comments not loading / Blank page
Chrome/Brave: Clearing Cache, cookies in chrome://settings/clearBrowserData
In Firefox: about:preferences#privacy click Clear history.
Chrome/Brave: chrome://net-internals/#dns -> Clear host cache
Chrome/Brave: chrome://net-internals/#sockets -> Select Close idle sockets, and click Flush socket pools
Close all Browser windows, and restart Browser.
Open youtube, and re-sign in (since the cookies were cleared).
Still having issues?
Start a clean browser profile, and reinstall adblock extension in the new profile (if applicable).
Test with/without a VPN
Chrome/Brave: Try disabling hardware acceleration via chrome://settings/system
In Firefox: Menu, Options, General. Untick Performance and Untick hardware acceleration
Disable all extensions, just in case its an extension causing the issue.
Open any support tickets on
https://forums.lanik.us/
https://github.com/uBlockOrigin/uAssets/issues/7636
https://community.brave.com/
(with the steps you have done, screenshot of the issue and any other directions followed, which extensions installed)

https://github.com/easylist/easylist/wiki/Youtube-Issues