In this smell test we try to see how good are the existing track blocker at doing their job, pointing their flows and issues. Let's verify if the Marketing behind those actually stands in real life scenarios by sniffing what goes in and out

# Extensions on the bench test
## Privacy Badger
Doesn't even pass the smell test after visiting https://theverge.com

## Disconnect
Advertised itself as "named favorite privacy tool by the new york times" but I wonder on which basis did they actually judge it. No it doesn't pass the very basic smell test visiting https://theverge.com

## Duck Duck Go privacy
Special mention for duck duck go who actually block quite a lot of things but made a few tests that made it failed: https://www.gizmodo.com.au/

## Ghostery
- Don't take action against site who still are trying to push cookies
- Can't tailor a configuration that fit for my needs (enable or disable js, css, images, fonts, ....)
- Not open source
- Advertise itself as a HTTP header, I hope it's not to ask money to some website once they've become popular ....
- The do not track header is not formatted correctly: https://www.w3.org/2011/tracking-protection/drafts/tracking-dnt.html#x5-2-dnt-header-field-for-http-requests


# Conclusion
1. Very few are the one taking actions against unfair tracking services
2. Not one took actions against browser fingerprinting that can identify you even if your cookies aren't enabled
4. Not one considered the tracking problem isn't a black and white problem but in nuances of grey. A tracker has no official definition, everyone has is own. Some would say, it's the big companies spying on me, anyone who is sniffing on me, anything that leaves a trace somewhere which I can't avoid but still attempt to minimise
3. Not one let me adjust what I want to see coming in and out, get actual policies like no XHR called outside the site, ...

Special mention for DuckDuck Go and Ghostery that was actually doing something but:
- I got no ideas of Ghostery works and because it's not open source I can't really make it work
- DuckDuck Go Privacy essentials is based on a database of trackers, it doesn't bother trying to detect them as it only relies on its database for detection. I don't like this approach, I think it's flowed by design whichever size is your database (in their case [2342 entries only ...](https://github.com/duckduckgo/duckduckgo-privacy-extension/blob/master/shared/data/tracker_lists/entityMap.json)).

=> This is why I started this project from scratch instead of contributing