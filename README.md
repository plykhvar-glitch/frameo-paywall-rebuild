# Growth Audit — Frameo

**Live:** https://plykhvar-glitch.github.io/frameo-paywall-rebuild/
**Prototype on your phone:** https://plykhvar-glitch.github.io/frameo-paywall-rebuild/?view=proto

Frameo’s Frameo+ and Premium sheet, rebuilt to open on what the free plan just stopped: the 11th photo, the 16th second of video, the second calendar. It names the frame they were sending to and ticks the plan that does it. Same design, same prices. Three phones side by side, one per limit; change what they tried or who it’s for under a phone and its sheet rewrites itself.

## The five ideas

| # | Idea | Potential outcome |
|:--|:--|:--|
| 01 | Open the sheet on what they just tried to send | CR +15–20% |
| 02 | Show where Free stops, at the end of each row | CR +10–20% |
| 03 | Open on Yearly and price it by the month | CR +5–15% |
| 04 | Put 4.9 stars and 30 million downloads by the button | CR +10–15% |
| 05 | Spell out the 14 free days under the button | CR +3–8% |

Impact ranges are Adapty’s expected effect from teardowns and A/B tests across subscription apps, not measured lift for Frameo.

## Grounding

The sheet and its prices are from two frames of the iOS app in euros, shown as captured on the Today step:
- Frameo+: 1,99 € a month or 16,99 € a year.
- Frameo Premium: 6,99 € a month or 59,99 € a year.

The same four prices are in the German App Store’s in-app purchase list, read on 30 November 2026.

The rest comes from Frameo’s own pages and the stores:
- **Your App Store listing and frameo.com/subscriptions:** the free plan (10 photos or 15-second videos at a time, one synced calendar), the 14-day free trial on both plans and “Downloaded over 30 million times”.
- **US App Store:** 4.9 from 461K ratings.
- **App Store reviews:** quoted as written.
- **Meta Ad Library:** the retailer ads, active on 30 November 2026.

Photos and names on the phones come from Frameo’s App Store screenshots. The counts on the phones are samples.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Prepared by Adapty.
