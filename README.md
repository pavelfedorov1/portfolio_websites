# Portfolio Websites

A single-page portfolio of the data-driven web platforms I build and run. One static file, `index.html`: no build step, no framework, no dependencies except the Inter font.

## The sites

| Site | What it is |
|------|------------|
| [qmetrics.net](https://qmetrics.net) | Directory of open-source alternatives to commercial software. Every "alternative to" link is backed by a quote from the project's own documentation. |
| [AI Alternative](https://aialternative.dev) | Directory of open and closed AI models with sourced benchmarks and prices. A missing price stays blank instead of being estimated. |
| [BJJMetrics](https://www.bjjmetrics.com) | Competition results, rankings and match histories for Brazilian Jiu-Jitsu athletes, with a video library. |
| [Pro Judo](https://projudo.xyz) | IJF results, match history and ELO ratings for judo athletes, 2009 to present. |
| [Grappler Blog](https://kimonofighter.blogspot.com) | News and commentary on MMA, BJJ and judo. |
| [Sheerio Fan](https://sheerio-fan.vercel.app) | Unofficial fan archive of Ed Sheeran's discography. |
| [The Gable Era](https://thegableera.vercel.app) | Unofficial fan archive of the wrestling and MMA career of Gable Steveson. |
| [Coney Island Queen](https://coney-island-queen.vercel.app) | Unofficial fan archive of Lana Del Rey's discography. |

## Open datasets

Open data from these projects, published under CC BY 4.0:

- [Open-weight model releases, 2026](https://github.com/pavelfedorov1/open-weights-2026) (from AI Alternative)
- [Open-source stacks](https://github.com/pavelfedorov1/open-source-stacks) (from qmetrics.net)
- [Open-source AI agent files](https://github.com/pavelfedorov1/open-source-ai-agent-files) (from qmetrics.net)

## Editing the page

- The featured band at the top is AI Alternative. Its numbers and newest-models list are read live from `https://aialternative.dev/api/stats.json`; if that request fails the blocks stay hidden. `aialternative.png` is the screenshot (refresh it with headless Chrome when the site's look changes); the share-preview image (`og:image`) is served from aialternative.dev.
- qmetrics.net is the wide card under the featured band (`website-card wide qm`): stats, `qmetrics.png` screenshot (headless Chrome 1200x1000, cropped to the top 630 px so the cookie banner is out of frame), and a "From the data" strip from the agent-files dataset. Its numbers are static: copy them from the live qmetrics.net home and categories pages and the dataset when refreshing, never round up.
- Each other site is one `.website-card` block in `index.html`. Use `website-card wide` for a full-width card.
- Cards are numbered by position (`:nth-child(n)`) for the animation delay and the accent colour. When you add or move a card, update those rules so every card keeps its own colour. Keep the small cards in multiples of three so the grid rows stay even.
- Numbers on a card (project counts, athletes, tracks) should come from the site's own data. Do not round up or estimate.
- Preview locally by opening `index.html` in a browser.

## Analytics

The page loads a Google Analytics tag (`gtag.js`). The measurement ID is in the `<head>`.
