# parkrun stats results card maker

A single-file web app that turns a parkrun results page into a set of shareable summary cards. Paste in the results, and it builds four 4:5 cards you can screenshot or save as PNG images (1080×1350) for social media or club newsletters.

Everything runs in the browser. There is no build step, no backend, and the pasted data never leaves your device.

## Features

- **Four cards generated automatically**
  - **Summary**: event name, date and number, finisher count, volunteers, first-timers, new PBs, total kilometres run, first man and first woman, plus fastest, median and last-home times.
  - **How the field finished**: a finish-time histogram with the median marked, average time, total hours on course, and a men/women split.
  - **Every age, every pace**: finishers by age category, split by men and women.
  - **Worth a mention**: best age-graded runs, milestone runs (10, 25, 50, 100, 250, 500, 1000), and a thank-you to volunteers.
- **Flexible input**: paste the page's copied text, paste the page's HTML source, or open a saved `.html` / `.htm` / `.txt` file.
- **Live updates**: cards re-render as you type or paste.
- **Editable details**: correct the event name, date and event number if auto-detection gets them wrong.
- **Privacy options**: names can be hidden (shown as "Finisher #N"), and junior names are hidden by default ("A junior parkrunner").
- **Export**: save any card as a PNG, or save all four as a zip.
- **Responsive and theme-aware**: works on phones and follows your light or dark mode setting.

## Usage

1. Open `index.html` in a modern browser.
2. Go to a parkrun results page, select everything (`Ctrl/Cmd + A`), copy, and paste into the text box.
   - For the richest data (clubs, volunteer counts and names), paste the page's HTML source or use **Open saved .html** instead.
3. Check the event name, date and number, and toggle **Show names** or **Show junior names** as needed.
4. Screenshot a card, or use **Save PNG** / **Save all as zip**.

If the app can't find a results table, it will say so. Make sure you copied the whole results page.

## How it works

- **Parsing**: if the input contains `Results-table-row` markup, it is read as HTML using `DOMParser`. Otherwise a text parser extracts positions, names, times, age categories, age grades, run counts and achievements from the copied page text.
- **Analysis**: finish times, medians, gender and age breakdowns, first-timers, PBs, age-graded performances and milestones are calculated from the parsed rows.
- **Rendering**: cards are plain HTML/CSS (the histogram is inline SVG), and exported to PNG at 2× scale with html2canvas.

## Dependencies

Loaded from CDNs, so an internet connection is needed on first load:

| Library | Version | Purpose |
| --- | --- | --- |
| [html2canvas](https://html2canvas.hertzen.com/) | 1.4.1 | Rendering cards to PNG |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | Bundling cards into a zip |
| [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) | Google Fonts | Typeface |

## Running locally

No installation is needed. Open `index.html` directly, or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Limitations

- Text parsing depends on the layout of parkrun's results page and may need adjusting if that layout changes. Pasting the HTML source is the most reliable input.
- Finishers without an age category are left out of the age chart.
- Dates are displayed in Australian English format (for example, "1 December 2026").
- Volunteer names appear only if they are included in what you paste.

## Privacy

Results data is processed locally in your browser. Please consider the privacy of the people named in results before sharing cards publicly. Names can be hidden with the **Show names** toggle, and junior names are hidden unless you turn them on.

## Disclaimer

This is an independent tool and is not affiliated with or endorsed by parkrun.

## License

Add your preferred license here (for example, MIT).
