# Richard Shi Zhang 张时

My personal website, live at [richardshizhang.com](https://richardshizhang.com/). Static pages with no build step: the home page is [index.html](index.html), the Sundays in LA page is [sundays.html](sundays.html), and the photos, video and music are in [assets/](assets/). Each page keeps its markup, styles and scripts in the one file.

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
| Two layouts | Computers and tablets get the Editorial layout. Phones (640 px wide or less, or a phone held sideways) get Quiet: one narrow column of text, with no film poster, staff, map or big headings. It's the same markup, restyled by "Phones: the Quiet layout" at the end of the styles, so most text only needs editing once. Parts with the class `q` show only on phones and parts with `ed` only on bigger screens. |
| Sky colours | Follows the hour in the city shown on the hero clock (Los Angeles until someone flips it): day 7am–5pm, dusk 5–7am and 5–8pm, night otherwise. Add `?time=day`, `?time=dusk` or `?time=night` to the address to force one until the clock is first flipped. |
| City clock | Beside the hero's buttons, as `LAX/Los Angeles 洛杉矶 10:36 PM`. Hovering with a mouse, tapping, or Enter/Space flips it departure-board style to the next stop (LAX, SJC, JFK, HKG, PEK, CGQ, then back to LAX) and repaints the sky for that city's hour. Edit the stops in the `CITIES` array in the "City clock in the hero" script. Reduced motion swaps the text without the flip. |
| Loading screen | The 时 stroke-order board with a mullet that leaps upright, wriggling, and belly-flops, then leaps again and lands on its side; the strokes are timed to the fish and start when its animation loads. Shows on a visitor's first visit only (remembered as `loader-seen` in localStorage); add `?loader=1` to the address to see it again. Its markup waits in a `<template>`, so returning visitors don't download the fish. It stays until 时 is fully drawn (about 3.4 s) and the page has loaded, but never more than 6 s. "Enter →" skips it. Under the name is the same city clock as the hero's. On the way out the LOADING line drops letter by letter, the mullet dives and the grid sinks into the paper while the whole board turns to the page's time of day (its paper, clouds, hills, 时 and clock take the day, dusk or night colours). Then only the thin clouds part to the left and right and the paper dissolves into the page as the hero rises, while 时 flies up into the red seal in the top bar (which stamps down as it lands) and the board's clock glides onto the hero's clock (about 3.4 s, or 1.9 s after Enter →; with reduced motion it just disappears). The timings are `MIN_MS` and `MAX_MS` near the bottom of index.html, and the exit is `leave()` just below them. |
| Music | The hero's play button, the featured score (All the Time), the swallows on the staff and the track list share one player. Anything with `data-track="n"` plays that piece. The card under the staff draws the playing piece as an ink stroke, thick where it's loud and red as far as you've listened. Click or drag on it to skip, or focus it and use the arrow keys (5 s), Page Up/Down (30 s), Home and End. Scroll the card out of view while a piece is loaded and the same controls dock in the bottom-right corner (a bar along the bottom on phones); × pauses and closes it. So nothing clicks, the sound fades in when it starts (80 ms), fades out before it pauses or changes piece (150 ms), and dips out and back in around a skip (40 ms); the lengths are `FADE_IN`, `FADE_OUT` and `DIP` in the player script. The `TRACKS` list near the bottom of index.html has to stay in the same order as the swallows and the track rows. Each entry's `dur` and `peaks` come from `python3 tools/waveform-peaks.py assets/music/*.m4a` (needs ffmpeg and numpy); a track without `peaks` shows a plain bar. |
| Writing | The newest four Substack posts, read from the feed when the page loads (through rss2json.com, because Substack's feed doesn't let other sites read it), skipping the "Start here" post. If that fails or takes more than 8 s, the four rows written in the HTML stay, so refresh them now and then. The script is "Writing: latest posts" at the bottom of index.html. |
| Footer clocks | Los Angeles, Hong Kong and Beijing time. They refresh every 30 seconds. |
| Sundays page | The 时 whose 日 turns into the sun (click it to replay), and the round timer: 45 minutes of work with the sun above the horizon, 10 minutes to talk below it. While it runs, the tab title shows the time left, as `44:59 · Work · Sundays in LA` (`⏸ 6:00 · Talk paused · …` when paused). When work or talk ends, a bell rings, a note drops in at the top of the card, and the next part starts by itself. The bell is `assets/bell.mp3`, my recreation of my high school's period-end bell; if it can't load, three soft synthesized notes ring instead. Each bell is booked ahead on the audio clock and a background worker keeps the countdown ticking, so both stay on time when the tab is in the background. Under the clock are Pause/Resume, "Skip phase", Reset and "Mute bell" (unmuting rings once so you hear it's on). On computers there's also "Notify me": the browser asks permission the first time and a test notification arrives straight away. From then on, when work or talk ends while the page isn't in front of you, a notification says so ("Time's up / 10 minutes to talk, until 3:55 PM"). It makes no sound of its own while the bell is on, and it closes when you come back to the page. Phone browsers don't let a web page do this, so the button doesn't show there. If no test notification appears, the computer may be blocking notifications from that browser (on a Mac: System Settings → Notifications). The timer is saved in the browser (`sundays-timer` in localStorage), so it carries on through a reload or a closed tab, but a running timer that nobody has had open for 12 hours starts over. Browsers only allow sound after a click, so after a reload the page asks for a tap or click before the bell can ring again. "Preview at 60×" runs a minute every second. The lengths are `DUR` at the top of the timer script in sundays.html. Not tried yet on an iPhone, where a locked screen or the silent switch will likely keep the bell quiet. |
| Say hello | At the bottom of the page, above the pond. The Email button shows "tap to show"; clicking it puts the address together and turns the button into a mailto link. The address is stored reversed in two pieces (`data-u` and `data-d` on `#email`), so it never appears in the page source for scrapers to find. |
| Scroll fade-ins | Blocks with the class `rv` fade up as they scroll into view, in browsers that support CSS scroll-driven animations; elsewhere they just show. Any box around one needs `overflow: clip`, not `hidden`, or the fade stops working. |
| Flying swallows | Eight swallows cross the page in `.sky`, each on its own `offset-path`. Reduced motion hides them. |
| Visit counts | Cookie-free counts from [GoatCounter](https://richardshizhang.goatcounter.com). |

## Still to fill in

- `[More to come: ...]` at the bottom of sundays.html
- A longer bio and a résumé, to link from About

## Past versions

[archive/](archive/) keeps old homepages working, linked from the footer as "Past versions". Each one is a folder named by date, with its own `index.html`, its own copies of its images in `img/`, and a `preview.webp` for the list. They play the music and video in `assets/`, so don't rename or delete those files.

To add one after a big redesign: copy the old `index.html` (from git) and its images into a new dated folder, point its paths at `/archive/<date>/img/` and `/assets/`, add the black bar and the `noindex` tag the others have, then add an entry to `archive/index.html`.

`RawAssets/` holds the original exports and isn't published. The site uses the smaller copies in `assets/`.
