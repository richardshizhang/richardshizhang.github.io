# Richard Shi Zhang 张时

My personal website, live at [richardshizhang.com](https://richardshizhang.com/). Static pages with no build step: the home page is [index.html](index.html), the Sundays in LA page is [sundays.html](sundays.html), the site map is [map/](map/), and the photos, video and music are in [assets/](assets/). Each page keeps its markup, styles and scripts in the one file.

## Preview it

From this folder:

```bash
python3 tools/serve.py
```

Then open http://localhost:8642. This is Python's built-in file server plus byte ranges, which GitHub Pages also sends. Without them the browser can't seek in the music, so the player's waveform can't skip ahead or back.

## How the page behaves

| Part | What it does |
| --- | --- |
| Work screenshots | The QBA maps each have a day and a night image (`work-…-map.webp` and `work-…-map-night.webp`, classes `by-day` and `by-night`). Night shows the dark one; day and dusk show the light one. Retake both when the maps change. |
| Two layouts | Computers and tablets get the Handscroll layout: headings and text in Cardo, sections on alternating shades of paper, thin rules, and on wider screens (961 px and up) a rail down the left with the 时 seal at its top corner. The big section numbers are counted in the styles, so they stay right when sections move. Phones (640 px wide or less, or a phone held sideways) get Quiet: one narrow column of text, with no film poster, map or big headings. It's the same markup, restyled by "Phones: the Quiet layout" at the end of the styles, so most text only needs editing once. Parts with the class `q` show only on phones and parts with `ed` only on bigger screens. |
| Sky colours | Follows the hour in the city shown on the hero clock (Los Angeles until someone flips it): day 7am–5pm, dusk 5–7am and 5–8pm, night otherwise. Add `?time=day`, `?time=dusk` or `?time=night` to the address to force one until the clock is first flipped. |
| City clock | Beside the hero's buttons, as `LAX/Los Angeles 洛杉矶 10:36 PM`. Hovering with a mouse, tapping, or Enter/Space flips it departure-board style to the next stop (LAX, SJC, JFK, HKG, PEK, CGQ, then back to LAX) and repaints the sky for that city's hour. Edit the stops in the `CITIES` array in the "City clock in the hero" script. Reduced motion swaps the text without the flip. |
| Loading screen | The 时 stroke-order board, with the cursor's koi swimming along a loading bar under it. The koi swims at a steady pace and leaves a line of ink behind it, reaching the end just before 时 is finished; there it swims round a loop, then off to the side, and sinks. The bar runs on its own clock, not the download, but while the page is still loading the koi keeps circling at the end and the last stroke of 时 waits. Shows on a visitor's first visit only (remembered as `loader-seen` in localStorage). Add `?loader=1` to the address to see it again; the site map links to that, for testing. Its markup waits in a `<template>`, so returning visitors skip it. It stays until 时 is fully drawn (about 3.8 s) and the page has loaded, but never more than 6 s. "Enter →" skips it. Under the name is the same city clock as the hero's. On the way out the LOADING line drops letter by letter, the koi swims off and the grid sinks into the paper while the whole board turns to the page's time of day (its paper, clouds, hills, 时 and clock take the day, dusk or night colours). Then only the thin clouds part to the left and right and the paper dissolves into the page as the hero rises, while 时 flies up into the red seal (in the corner of the rail on computers, in the top bar on tablets, beside the name on phones; it stamps down as it lands) and the board's clock glides onto the hero's clock (about 3.4 s, or 1.9 s after Enter →). With reduced motion the board is a still picture, and it just disappears. The timings are `END`, `MAX_MS` and `WRITE` (when each stroke starts and ends) in the "Preloader" script in index.html, the exit is `leave()` below them, and the koi and its bar are `loaderKoi()` just above. |
| Music | The hero's play button, the featured score (All the Time) and the track list share one player. Anything with `data-track="n"` plays that piece. The card under the featured score draws the playing piece as an ink stroke, thick where it's loud and red as far as you've listened. Click or drag on it to skip, or focus it and use the arrow keys (5 s), Page Up/Down (30 s), Home and End. Scroll the card out of view while a piece is loaded and the same controls dock in the bottom-right corner (a bar along the bottom on phones); × pauses and closes it. So nothing clicks, the sound fades in when it starts (80 ms), fades out before it pauses or changes piece (150 ms), and dips out and back in around a skip (40 ms); the lengths are `FADE_IN`, `FADE_OUT` and `DIP` in the player script. The `TRACKS` list near the bottom of index.html has to stay in the same order as the track rows. Each entry's `dur` and `peaks` come from `python3 tools/waveform-peaks.py assets/music/*.m4a` (needs ffmpeg and numpy); a track without `peaks` shows a plain bar. |
| Writing | The newest four Substack posts, read from the feed when the page loads (through rss2json.com, because Substack's feed doesn't let other sites read it), skipping the "Start here" post. If that fails or takes more than 8 s, the four rows written in the HTML stay, so refresh them now and then. The script is "Writing: latest posts" at the bottom of index.html. |
| Footer clocks | Los Angeles, Hong Kong and Beijing time. They refresh every 30 seconds. |
| Sundays page | The 时 whose 日 turns into the sun (click it to replay), and the round timer: 45 minutes of work with the sun above the horizon, 10 minutes to talk below it. While it runs, the tab title shows the time left, as `44:59 · Work · Sundays in LA` (`⏸ 6:00 · Talk paused · …` when paused). When work or talk ends, a bell rings, a note drops in at the top of the card, and the next part starts by itself. The bell is `assets/bell.mp3`, my recreation of my high school's period-end bell; if it can't load, three soft synthesized notes ring instead. Each bell is booked ahead on the audio clock and a background worker keeps the countdown ticking, so both stay on time when the tab is in the background. Under the clock are Pause/Resume, "Skip phase", Reset and "Mute bell" (unmuting rings once so you hear it's on). On computers there's also "Notify me": the browser asks permission the first time and a test notification arrives straight away. From then on, when work or talk ends while the page isn't in front of you, a notification says so ("Time's up / 10 minutes to talk, until 3:55 PM"). It makes no sound of its own while the bell is on, and it closes when you come back to the page. Phone browsers don't let a web page do this, so the button doesn't show there. If no test notification appears, the computer may be blocking notifications from that browser (on a Mac: System Settings → Notifications). The timer is saved in the browser (`sundays-timer` in localStorage), so it carries on through a reload or a closed tab, but a running timer that nobody has had open for 12 hours starts over. Browsers only allow sound after a click, so after a reload the page asks for a tap or click before the bell can ring again. "Preview at 60×" runs a minute every second. The lengths are `DUR` at the top of the timer script in sundays.html. Not tried yet on an iPhone, where a locked screen or the silent switch will likely keep the bell quiet. |
| Say hello | At the bottom of the page, above the pond. The Email button shows "tap to show"; clicking it puts the address together and turns the button into a mailto link. The address is stored reversed in two pieces (`data-u` and `data-d` on `#email`), so it never appears in the page source for scrapers to find. |
| Scroll fade-ins | Blocks with the class `rv` fade up as they scroll into view, in browsers that support CSS scroll-driven animations; elsewhere they just show. Any box around one needs `overflow: clip`, not `hidden`, or the fade stops working. |
| Koi cursor | With a mouse, a koi swims after the pointer; its nose is the pointing end, and a dashed red ring shows over anything clickable. Each click sends it round one lap and into a jump back, with a red dot holding the place. The small round koi in the bottom-left corner (at the foot of the rail on computers) opens to "放生 Release the koi" when you point at it or tab to it; that (or Escape) brings the normal arrow back while the koi swims off the far side of the window, and the browser remembers it until "Call the koi back". Then it swims in from the far side, and the arrow stays until it reaches the mouse. Touch screens and reduced motion never get it, and the arrow stays while the loading screen is up. It stops drawing after 12 seconds without the mouse. The drawing is `assets/img/koi-cursor.webp` (the pond's `koi-1.webp`, straightened, with one side fin beside it), and `koiFish()` in `index.html` draws it, for the loading screen too; the cursor's own script is the last one in the file. |
| Site map | [map/index.html](map/index.html), linked from the footer as "Site map" and from the 404 page. The graph is drawn from the list under it, so the list is the only thing to edit: one `<li>` per dot, where `data-id` names it, `data-to` lists the dots it links to and `data-label` is a shorter name for the graph. The heading a line sits under decides the kind of dot (page, part of the home page, another site). Hovering or tabbing to a dot or a list line lights up what it links to, dots can be dragged with a mouse and spring back, and clicking opens them. The positions are worked out on each load and come out the same every time. The Substack posts there are written by hand, so refresh them along with the four rows on the home page. The two loading screen lines are there for testing: they play it even if you've already seen it. |
| Missing pages | [404.html](404.html) shows for any address that doesn't exist. Python's preview server doesn't do that, so open `/404.html` to see it. |
| Visit counts | Cookie-free counts from [GoatCounter](https://richardshizhang.goatcounter.com). |

## Adding a page

1. In its `<head>`, copy the block of tags from [sundays.html](sundays.html) that starts at `rel="canonical"`, and change the address, title, description and picture. The canonical line tells search engines that www.richardshizhang.com is the original, because the same pages are also on richardshizhang.github.io. The `og:` and `twitter:` lines are the title, description and picture that show when someone pastes the link into a message or post.
2. Add a line for it in [map/index.html](map/index.html), and one in [sitemap.xml](sitemap.xml), which is the list search engines read.

Pages that shouldn't turn up in search, like the past versions, get `<meta name="robots" content="noindex">` and stay out of sitemap.xml.

### Link preview pictures

`assets/img/share-home.jpg` and `share-sundays.jpg` are 1200×630 pictures of [tools/share-cards.html](tools/share-cards.html). After changing a card there, with the preview server running, remake it (`home` or `sundays`):

```bash
card=home; tmp=$(mktemp -d)
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --user-data-dir="$tmp/profile" --hide-scrollbars --window-size=1200,630 --virtual-time-budget=8000 --screenshot="$tmp/card.png" "http://localhost:8642/tools/share-cards.html?card=$card"
sips -s format jpeg -s formatOptions 86 "$tmp/card.png" --out "assets/img/share-$card.jpg"
```

Apps keep a copy of a preview for a while, so a changed picture can take time to show.

## Still to fill in

- `[More to come: ...]` at the bottom of sundays.html
- A longer bio and a résumé, to link from About

## Past versions

[archive/](archive/) keeps old homepages working, linked from the footer as "Past versions". Each one is a folder named by date, with its own `index.html`, its own copies of its images in `img/`, and a `preview.webp` for the list. They play the music and video in `assets/`, so don't rename or delete those files.

To add one after a big redesign: copy the old `index.html` (from git) and its images into a new dated folder, point its paths at `/archive/<date>/img/` and `/assets/`, add the black bar and the `noindex` tag the others have, take out its canonical link and link-preview tags, then add an entry to `archive/index.html` and a line to `map/index.html`.

`RawAssets/` holds the original exports and isn't published. The site uses the smaller copies in `assets/`.
