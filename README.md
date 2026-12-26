# Seyahatimgeldi Studio

**A graphics studio and Premiere Pro plugin for travel videos.** 38 tools in 8 categories, all in one design system.

I designed it for [seyahatimgeldi](https://www.seyahatimgeldi.com), the travel channel I run with my wife, and built it with Claude Code.

![Tool library with search, categories and previews](docs/library.png)

## Why I built it

Every travel video needs the same kinds of graphics: route maps, section screens, place labels, end screens. I was making them by hand each time. Now I pick a tool, change the text and download the clip.

## How it works

1. **Find a tool.** Search with ⌘K, browse by category or reopen a recent one.
2. **Edit the content.** Text, timing, layout and colours are simple form fields.
3. **Check it live.** The preview plays the animation as you edit.
4. **Save or export.** Keep the settings as a preset, or download the video in up to 4K.

![Tour Route tool: live preview on the left, settings on the right](docs/tour-route.png)

*Tour Route: a numbered list of stops beside a map, which then grows to full screen and plays the route.*

## What's inside

| Category | Tools | Examples |
| --- | --- | --- |
| Section | 3 | Cinematic title, section screen, day and time counter |
| Title | 5 | Typewriter title, name band, location, highlighted text, quote |
| Pointer | 4 | Place labels, positioned by dragging on the preview |
| Box | 5 | Info boxes |
| Full Page | 4 | Full-screen layouts |
| Promo | 4 | Tour promo, hotel QR card, small QR, partnership band |
| Map | 7 | Directions, flight, trip route, tour route, map pins, where to stay, trip plan |
| Branding | 6 | Social media band, YouTube and Instagram promos, like and subscribe, link card |

## Design decisions

- **One visual system.** Every tool shares the channel's orange (`#E54C01`) and the Satoshi typeface.
- **Readable on video.** On-screen text is timed to be read in 4–6 second clips.

## Built with

Claude Code · HTML · JavaScript · Cloudflare Workers

I directed the product, interface and motion design. Claude wrote the code.

> The interface is in Turkish. The app in this repository is an encrypted build, so the source code is not readable here.

---

Ömer Düğme · Product Designer · [@omerdugme](https://github.com/omerdugme)
