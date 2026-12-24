# CLAUDE.md: emeraldcity.apnea.fyi (apnea_fyi)

Project context for Claude sessions. Keep this file current when the structure, deployment, or event format changes.

## What this is

- A static site built with **Jekyll**, live at https://emeraldcity.apnea.fyi. It is the website for the **Emerald City Apnea Challenge (ECAC)**, an organization that hosts AIDA freediving competitions in the Pacific Northwest.
- Local path: `~/Desktop/projects/apnea_fyi` on macOS (Apple silicon MacBook Air). GitHub repo: `kstensland/apnea_fyi`.
- The old personal freediving blog content still lives in `_posts/` and `_pages/` (partial pressures, freediving organizations, an incident report, advanced examples, welcome posts). Decide with the owner whether to keep, rewrite, or remove it. It is not linked from the navigation.

## Purpose and audience

The site is for **athletes and volunteers** of ECAC. It should let them:

- Find **upcoming events** (dates, locations, registration, map).
- Find **photos and results from past events**.
- Find the **rules for AIDA freediving competitions**.
- Find the organization's **social media** (Facebook, Instagram, YouTube) and contact email.

Write for readers new to competition freediving. Verify AIDA rules against AIDA's official sources before publishing them, since rules change. Do not paraphrase them from memory.

## Pages and navigation

| Page | Source | URL |
|---|---|---|
| Home | `index.html` includes `_includes/home.html` | `/` |
| About (the organization) | `about.md` | `/about/` |
| Events list (upcoming and past) | `events.html` | `/events/` |
| Upcoming event pages | `_events/*.md`, layout `event` | `/events/<name>/` |
| Past event pages | `_past_events/*.md`, layout `past_event` | `/events/past/<name>/` |
| Get Involved (placeholder) | `get-involved/index.md` | `/get-involved/` |
| Compete and Sponsor (placeholders), Volunteer, Judge and Safety (real text) | `get-involved/<name>.md` | `/get-involved/<name>/` |
| Hidden drafts for review (noindex, not in sitemap or menu): Compete, AIDA Rules, First Competition Guide, Safety, About, from the athlete info packet. To publish: move each into place (rules and first-competition go to `get-involved/` with permalinks `/get-involved/compete/rules/` and `/get-involved/compete/first-competition/`), drop the draft note, `noindex` and `sitemap: false`, change `/drafts/...` links to the real URLs, add Rules to `_data/menu.yml`, and add the "what you need to compete" line under Register in `_layouts/event.html`. Then delete `drafts/`. | `drafts/*.md` | `/drafts/` and `/drafts/<name>/` |
| Competitions (upcoming competitions as the home page's registration cards via `register_cards=true`, then past competitions) | `competitions.md` | `/events/competitions/` |
| Other Events (placeholder; not in the menu, `noindex` and `sitemap: false` until it has content, reachable only by its URL) | `other_events.md` | `/events/other/` |
| Contact (email form) | `contact.md` | `/contact/` |
| Contact form thank-you | `contact_thanks.md` | `/contact/thanks/` |
| Linktree redirect | `linktree.html`, `ecac_linktree.html` (no layout, meta refresh; body in `_includes/linktree_redirect.html`) | `/linktree`, `/emeraldcity/linktree` |
| Old blog post list (noindex) | `emeraldcity.html` | `/emeraldcity/` |

- The header is always dark (`$dark`, `#0f1612`, light text), in light and dark mode alike. It has `color-scheme: dark`, and the `theme-color` meta (`#0f1612`, from `_includes/seo.html`) keeps the browser's own bar (Safari) dark too.
- The header has the logo and title on the left (they link home). On wide screens (60em and up) the menu's top items sit across the right of the header as links (`_includes/header_nav.html`, styles under "Header links" in `_sass/menu.sass`): GET INVOLVED, EVENTS, ABOUT, CONTACT in MENU's small spaced capitals, with the current section underlined in emerald. Get Involved and Events open a dropdown of their pages on hover or keyboard focus. At the end of the links, one filled button, "REGISTER | FEB 7" (`.header-register`), goes to the `registration_url` of the next event still open for registration (open through `registration_deadline`, or through `event_date` without one). The build writes the open events into the button's `data-events`, and a small script re-picks by the visitor's date, so it moves on to the next event without a rebuild; it hides itself when nothing is open. The date is inside the button, after a thin divider; it's hidden below 72em, where the links also sit closer. It updates itself and disappears when no upcoming event has a registration link. The MENU button is hidden there. Below 60em the links are hidden and MENU opens the full-screen Menu as before. Both use `_data/menu.yml`, so edit the items there. The old nav links and the `navigation` list in `_config.yml` stay removed.
- The **MENU** button at the far right of the header opens the full-screen Menu (`_includes/site_menu.html`, styles in `_sass/menu.sass`). Its items come from `_data/menu.yml`: Get Involved (Compete, Volunteer, Safety, Judge, Sponsor), Events (`/events/`, the standalone page; Competitions `/events/competitions/`. The Other link was removed in December 2026 because there are no other events yet; add `{title: "Other", url: "/events/other/"}` back to `_data/menu.yml` and drop the page's `noindex` to bring it back), About (`/about/`, the standalone page), Contact (`/contact/`). Each top-level item is a big link with its small links beside it, or below it on phones.
  - The design follows the Super Evil Genius Corp menu on Awwwards. When it opens, the page dims, a panel shows on the right (full width on phones), the divider lines draw in, and the titles flicker through random letters before settling. On hover, a highlight sweeps across a title. Small links and MENU/CLOSE show brackets on hover. Close with CLOSE, Escape, or a click on the dimmed page. A link to a spot on the same page (like `/#about`) closes the menu at once so the page can scroll. The effects are skipped when the reader prefers reduced motion.
  - It is a native `<dialog>` opened with `showModal()`, so focus stays inside it. Page scroll is locked with `html.menu-open`.
  - The **Get Involved** page shows five full-width linked photos, one after another (not a carousel), the same size as the home hero: Compete, Volunteer, Safety, Judge, Sponsor. They reuse `home_page_hero_2.jpg` to `_6.jpg`, keeping the same crops. The list is `roles` in `get-involved/index.md`'s front matter, and `_includes/role_photos.html` renders it (styles in `_sass/roles.sass`). On hover or keyboard focus, a photo darkens and the role name appears in the Get Involved title's Montserrat capitals (larger). The names have no highlight sweep, on purpose. On touch screens the names always show. The photos break out of the page column with `margin: calc(50% - 50vw)`, and `html:has(.role-photos) { overflow-x: clip }` prevents a sideways scrollbar.
  - **Page titles:** every page's `<h1>` (layouts `page`, `event`, `past_event`, and `events.html`) looks and behaves like the big menu titles: the same Montserrat capitals and size, and a highlight sweep shortly after the page loads and again on hover. The page titles do not scramble, on purpose; only the menu does. Those layouts put `menu-title` on the `<article>`. The script in `site_menu.html` splits the title into letters, grouped by word so long titles wrap only between words, once the page has loaded. A page using `layout: page` can also set `article_class: menu-text` (Get Involved and Contact do; `events.html` puts it on its `<article>` directly), so its paragraphs and form labels use the menu's small-link lettering.
  - The **Safety** page has an autoplaying photo carousel above its title, the same carousel as the home hero (`_includes/photo_carousel.html`), without text overlays. `_layouts/page.html` shows it for any page with `photos` in its front matter (`photos_label` names it for screen readers), right under the header (the page's top padding is removed). The Safety photos are `assets/images/safety_1_2000.jpg` to `_4`, each with a 1200 px copy and a `position` that keeps the SAFETY lettering in the crop. The photographer's round logo was painted out of photo 1. The **Judge** page has a carousel the same way (`photos` in `get-involved/judge.md`, `assets/images/judge_1_2000.jpg` to `_3`). The **Volunteer** page has one too (`photos` in `get-involved/volunteer.md`, `assets/images/volunteer_1_2000.jpg` to `_5`). It reaches the window edges (`.page-carousel` in `hero.sass`). The Volunteer page also sets `outline: true`, so `_layouts/page.html` puts an "On this page" box of links to its `##` role sections just before the first one (`_includes/page_outline.html`, styles in `classes.sass`). It lists every `<h2>` automatically, so adding or renaming a role heading updates it. The role headings use the page title's Montserrat capitals at their usual size (`article_class: section-titles`). They get the highlight sweep only when reached through an outline link (script in `site_menu.html`), never on hover or load. With `collapsible: true` (Volunteer), `page.html` wraps each `##` section in a `<details>` that opens and closes from its heading, open by default, with a chevron (`.page-section` in `classes.sass`). Following an outline link opens a closed section. Opening a section from its heading also sweeps the heading; closing it doesn't. Those pages also get a fixed back-to-top button at the bottom right (a round version of `.outline-button` with a thin up chevron, an inline SVG) (`.back-to-top` in `buttons.sass`, script in `page.html`), shown once the outline box has scrolled off the top of the screen.
  - The **Compete** page (`get-involved/compete.md`, and its draft in `drafts/compete.md`) opens with an "Upcoming Competitions" heading and the home page's registration cards (`{% include register_cards.html limit=3 %}`), one per row like on the home page (that's the cards' default look), lined up with the page text (`article .register-cards` in `register.sass`). They replaced a line pointing to the events page.
  - The Get Involved and Other Events pages are placeholders ("details coming soon" plus the contact email), marked with an HTML comment. Replace them with real content.
- The **Contact** page has an email form (Name, Email, Message). GitHub Pages can't send email, so the form posts to **FormSubmit** at `https://formsubmit.co/a9463ffb7787f5549fc2f7b593ad6843`, its alias for emeraldcityapneachallenge@gmail.com. FormSubmit emails each message to that inbox. The sender's address is the reply-to. Hidden fields set the subject, a table layout, and the redirect to `/contact/thanks/` (built from `url` in `_config.yml` with `absolute_url`). A hidden `_honey` field catches bots. FormSubmit shows a captcha after Send.
  - **The form is activated** (November 2026), and the alias came from FormSubmit's activation email. If the form is ever pointed at a different address, FormSubmit sends a new activation email to that inbox, and someone must click it before messages are delivered.
  - Form styles are in `_sass/forms.sass`.
- `/about/` and `/events/` still exist as standalone pages for old links. Their content comes from the same includes as the home page sections (`_includes/about_content.html`, `_includes/event_lists.html`), so edit it there.
- `README.md` is developer documentation. It is excluded from the site (see `exclude` in `_config.yml`). Do not put organization content there.
- `CLAUDE.md` is excluded from the site too.

## SEO

- `_includes/seo.html` (included from the head of `_layouts/default.html`) writes the `<title>`, meta description, canonical URL, robots, Open Graph and Twitter tags, and JSON-LD: `SportsOrganization` + `WebSite` on the home page, `SportsEvent` + `BreadcrumbList` on every event page.
- Titles: home is `site.title | site.tagline`; other pages are `<page title> | Emerald City Apnea Challenge`. Front matter `seo_title` replaces the whole title, `description` sets the meta description (aim for about 150 characters), `image` overrides the share image.
- Event pages get a generated one-sentence summary from `_includes/event_description.html`. It is shown under the event title and used as the meta description. An event's `description` front matter replaces it. Event `city` (e.g. `"Snohomish, WA"`) goes into that sentence.
- Give event titles their month and year ("February 2027 Pool Competition") so each page has a unique title in search results.
- `noindex: true` adds `<meta name="robots" content="noindex">`; pair it with `sitemap: false`. Used on 404, archive, `/emeraldcity/` and the theme demo post.
- `jekyll-sitemap` writes `/sitemap.xml`; `robots.txt` points to it. Site URL is `url` in `_config.yml`.
- Default share image: `assets/images/og_image.jpg` (1200 × 630, cropped from the hero). The hero itself is served as `home_page_hero_1200.jpg` / `home_page_hero_2400.jpg` (the 5 MB original is kept but unused). If the hero photo changes, regenerate all three, e.g. with `sips -Z 2400 -s formatOptions 82`.
- Google Search Console ownership is verified by the `google-site-verification` meta tag on the home page, from `google_site_verification` in `_config.yml`. Keep it, or Search Console loses verification.
- After deploying, submit `https://emeraldcity.apnea.fyi/sitemap.xml` in Google Search Console and check event pages with Google's Rich Results Test.

## Home page

`_includes/home.html` renders the home page as a **vertical carousel**: Home (hero), About and Events are each a full-screen page, and scrolling snaps from one page to the next:

- **First screen (two columns on desktop, 60em and up; stacked on phones, photo first):** on the left, a **photo carousel** of slides from `_data/hero_slides.yml` (image, optional `srcset`, width, height, alt, and optional `position` for the crop). The photos show without text on top, in one shape (about 16:9.5, `aspect-ratio: 1.68`, `.home-hero-photos` in `hero.sass`), wide enough that the Nov 2026 pool-deck group photo (slide 3, `nov_2026_pool_crew.jpg`) keeps everyone's heads; the old full-width strip cut them off. Slide 1 is `home_page_hero_2400.jpg`, slide 2 `hero_boat_2000.jpg` (crop `position: "50% 35%"`), slide 3 `nov_2026_pool_crew.jpg`. On desktop the photo is bigger: it starts at the window's left edge (as wide as fits the screen height, up to 66vw) and runs under the right column, its right side fading into the background (a `mask-image` gradient), with its arrows at the bottom left so they stay clickable. On the right, over the faded part (`.home-hero-side`): a small emerald eyebrow, the page's `<h1>` "Community-Hosted Freediving Competitions in Seattle and the PNW", a line ("A friendly environment that welcomes new and experienced freediving athletes."), the registration cards, and links to All events and Volunteer. That text is in `_includes/home.html`; it used to sit on the slides (`text` in the data file), which the photo carousel still supports for other uses.
- The carousel **crossfades**: the slides are stacked in one spot (`.hero-track` is a one-cell grid), and the current slide (`.is-current`, set by the script) fades in over 1.4s while the previous one fades out, with a slow 4% zoom on the photo being shown. It used to slide sideways (a scroll-snap track), which was distracting. Swipes (touch and sideways trackpad gestures) change slides the same way. No fade or zoom with reduced motion. It has arrows (shown only while the pointer is over the carousel or keyboard focus is in it, and never below 40em), a short line per slide (`.hero-dots`), swipe and left/right keys. The current slide's line fills from left to right as a countdown, and the slide advances when the fill finishes (the length is `--hero-interval`, 7s, in `hero.sass`; the JS waits on that animation, so the two can't drift apart). Auto-advance stops for good once the visitor uses a control, pauses on hover or focus or when the hero is off screen, and is off with reduced motion; the current line is then shown full. Headless Chrome with `--virtual-time-budget` never finishes the fill animation, so test the auto-advance in a visible browser. The markup and JS are in `_includes/photo_carousel.html` (shared with the Safety page; each copy sets up only its own carousel); styles are in `_sass/hero.sass`.
- The **registration cards** for the next three upcoming events (`_includes/register_cards.html`, styles in `_sass/register.sass`): a date block, the name and venue, a filled emerald **Register** button that goes straight to the event's `registration_url`, and a Details link to its page. They come from `_events/`, sorted by `event_date`, so they update themselves; an event without `registration_url` shows only Details. They replaced a single "Register for an upcoming event" button that only scrolled to the event list. On the home page they're one per row in the right column; short laptop screens (under 760px tall) get tighter spacing so the column fits.
- `home_page_hero_2.jpg` to `home_page_hero_6.jpg` came from an earlier cross-fade slideshow that this carousel replaced. They are not used; add them to `_data/hero_slides.yml` to show them.
- (Safety, Judge, Volunteer and other `.hero` carousels.) Hero height steps at fixed widths in `_sass/hero.sass` (11em, 16em, 22em, 28em, 34em), set on `.hero-media`. Each photo is cropped with `object-fit: cover`, centered. The height is also capped by the window's height: `max-height: 58svh` (home), `52svh` (`.page-carousel`, the Safety, Judge and Volunteer pages). Without the cap, a laptop screen showed little more than the photo, with the Register button pressed against the bottom edge.
- The home heading uses **Montserrat** at weight 400. Montserrat is the whole site's font (body text and the big capital titles), the same font as the ECAC social posts. It is loaded from Google Fonts in `_layouts/default.html` (weights 300, 400, 600, 700 and italic 400). It replaced PT Sans (body) and Montserrat (titles) in December 2026. The families are `$font-family` and `$title-family` in `index.sass`.
- The pages are `<section class="home-page">` elements with ids `home`, `about`, `events` inside `.home-pages`. Styles are at the end of `_sass/hero.sass`. Snapping (`scroll-snap-type: y mandatory`), the sticky header and smooth scrolling apply only on pages containing `.home-pages` (`html:has(.home-pages)`).
- The home section headings, "About" on the home about page and "Upcoming Events" and "Past Events" on the home events page, use the menu titles' Montserrat capitals at heading size. The two event headings get the highlight sweep each time they scroll into view and on hover (set up in `site_menu.html`). "About" has no sweep, and the standalone Events page shares the event headings but not the sweep; both on purpose.
- Each page is exactly `100svh` minus the header height, with `overflow-y: auto`. When a page's content is longer than the screen (About and Events on small phones such as the iPhone SE), it scrolls inside its page, and the next swipe after its end snaps to the next page. Before this, iPhone Safari kept snapping a too-tall page back to its top, so the email link at the end of About couldn't be tapped. A small script in `home.html` sets `--header-height` and highlights the carousel dots (`.home-dots`) on the right edge.
- Each slide's `alt` describes its photo. Update it when a photo changes.

## Events

Events are Jekyll **collections**. Each event is one Markdown file, and the collection is set in `_config.yml`.

### Upcoming events (`_events/`)

- Collection `events`, layout `event`, URL `/events/<file-name>/`.
- Listed under "Upcoming Events" on the home page and `/events/` (from `_includes/event_lists.html`), sorted by `event_date` ascending.
- Front matter:

```yaml
---
layout: event
title: "Pool Competition"
event_date: 2027-02-07
event_end_date: 2027-02-08     # optional, for multi-day events
location: "Snohomish Aquatic Center"
map_query: "Snohomish Aquatic Center, Snohomish, WA"
registration_url: "https://ecac.wufoo.com/forms/..."
registration_deadline: 2027-01-24   # optional, last day to register
---
```

- **Registration deadline (optional):** `registration_deadline` is the last day to register. It shows as "Register by Jan 24" on the registration cards and a "Register by" row on the event page. Without it, registration counts as open through `event_date`. A small script in each place checks the visitor's date, so nothing waits for a rebuild: after the deadline the Register buttons become "Registration closed", the header button moves on to the next open event, and once an event is over (after `event_end_date` or `event_date`) its card is hidden and the next one shown. Still move finished events to `_past_events/` by hand.

- Shows the date and location with a big filled **Register** button (from `registration_url`) in one panel right under the title (`.event-register` in `register.sass`), then the map. `.register-button` is the shared filled Register button.

### Past events (`_past_events/`)

- Collection `past_events`, layout `past_event`, URL `/events/past/<file-name>/`.
- Listed under "Past Events" newest first: all of them on `/events/`, and only the newest three on the home events page (`past_limit=3` in `home.html`). On the home events page the "Upcoming Events" and "Past Events" headings link to `/events/#upcoming-events` and `/events/#past-events` (`link_headings=true`). Upcoming and past events never share a list.
- Same front matter as upcoming events, **without** `registration_url`. There is no Register button.
- Adds `drive_url` (the Google Drive photo folder) and a `results` list:

```yaml
---
layout: past_event
title: "Sept 2026 Depth Competition"
event_date: 2026-09-05
event_end_date: 2026-09-06
location: "Seacrest Park Cove 1"
map_query: "Seacrest Park Cove 1, Seattle, WA"
drive_url: "https://drive.google.com/drive/folders/..."
results:
  - image: "/assets/images/sept_2026_depth_results_sheet.jpg"
    label: "September 5th results"
    alt: "Results table for the Saturday, September 5, 2026 Depth Competition"
  - image: "/assets/images/sept_2026_depth_whiteboard.jpg"
    label: "September 6th"
    alt: "Whiteboard listing the ECAC Depth Results from the September 6, 2026 competition"
---
```

- Optional `aida_results` (a file name in `_data/aida_results/`, without `.yml`) shows the **Official AIDA Results** after the results thumbnails: a tab for each competition day plus an **Event Ranking** tab with Discipline and Gender filters, like AIDA's own page. The disciplines come from the data file (depth: CWT, CNF, FIM, CWTB; pool: DYN, DNF, STA, DYNB), and each Overall row's `scores` list follows that order. Diver names link to their AIDA athlete profiles. Rendered by `_includes/aida_results.html`.
  - The data is copied by hand from the AIDA event page (`/Events/EventResults-<id>`, one table per day tab) and ranking page (`/Events/EventRanking-<id>`, a form posted with `discipline` = 3 CWT, 4 CNF, 5 FIM, 12 CWTB or `overall`, and `gender` = 0 male or 1 female). Follow `_data/aida_results/sept_2026_depth.yml` (depth, two days), `aug_2026_training_depth.yml` (depth, one day) or `nov_2026_pool.yml` (pool, one day) for the format. The ranking form also needs `apply=` in the POST, or it ignores the filters. Keep every discipline AIDA lists, even one nobody dove: an empty list (`male: []`) shows "No dives in this discipline." When an event's results are split across two AIDA events (Nov 2025: the competition 4788 and the Double Dippers 4836), add the second as another `days` entry with its own `label` and `source_url`. It becomes another tab, and the Source line links both. For a ranking tab per AIDA event, use a `rankings` list instead of `ranking`. Each entry has its own `label` ("Nov 2 Event Ranking", "Double Dippers Event Ranking"), `ranking_url`, `disciplines` and `overall`, and gets its own Discipline and Gender filters. An optional `note` on a ranking shows a line above it. AIDA can correct results later, so re-check before relying on it.
- Optional `sponsors` (a list of `name`, `image`, and optional `url`) shows a **Sponsors** section at the end of the page, after the map: logos on light cards (so black logos stay readable on the dark background), five across on desktop and two on phones. Sponsor logos are transparent PNGs in `assets/images/sponsor_*.png`. The Sept 2026 ones were cut from the Sept 5 results sheet and the Nov 2026 ones from the Nov 1 sheet, with white turned to transparency (white inside letters too). Two logos keep their white because it is part of the artwork: the Lighthouse Freediving square icon (white waves) and the Lighthouse Diving Center dive flag (white stripe). SPITSEA and Jana Strain appear on both sheets; the files hold the sharper Nov versions and both events use them. The Apr 2026 sheet has Lighthouse Freediving and Jana Strain, the same artwork, so that event reuses the existing files. The Jan 2026 sheet has its logos at the top right: Lighthouse Freediving, Salvimar and Jana Strain. Salvimar (`sponsor_salvimar.png`) was cut from that sheet; its outline letters rely on the light card. The Nov 2025 logos came from the start list on Instagram (Lighthouse Freediving, Salvimar, Jana Strain, Shark Snot). Only Shark Snot (`sponsor_shark_snot.png`) was new: it was captured from the 818 px post image, upscaled 3x, smoothed and lightly sharpened.
- Optional `youtube_id` (the ID from a YouTube link, e.g. `lBtrWxJAnho`) embeds the video under a "Competition Livestream" heading, just before the map, with a "Watch on YouTube" link below. For several videos use `livestreams` instead, a list of `{id, label}` in order (April and January 2026: Part 1, 2, 3). They show as a carousel under "Competition Livestreams": one video at a time, with ‹ › arrows and "Part 1 of 3" between them, looping at the ends. Leaving a video pauses it, and each player loads the first time it's shown. The summary line then says "the livestreams", and the first video is used in the search data. The video's owner must allow embedding (YouTube Studio → the video → Details → Show more → Allow embedding), or the player shows "Video unavailable". Check with `curl -s -o /dev/null -w '%{http_code}' "https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=<id>"`: 200 means embedding is allowed, 401 means it's off. As of 2026-11-12 the Nov 2026 video allows it and the Apr 2026 video (`72jNI_c2tTs`) does not.
- Each result is a **thumbnail** with a caption. Results sit side by side on wide screens and stack on phones.
- Thumbnails are fixed at 15rem wide and 3:4 tall (`aspect-ratio: 0.75`), cropped with `object-fit: cover`. The modal shows the full image.
- Clicking a thumbnail opens that result in a native `<dialog>` modal. Clicking the image inside the modal toggles full-width zoom. Close with the × button, a click on the dark backdrop, or Escape.
- Each result gets its own dialog (`results-dialog-1`, `results-dialog-2`, ...). The JS in `_layouts/past_event.html` wires them up.

### Dates

- **Use `event_date`, not `date`.** Jekyll hides any document whose `date` is in the future, and both kinds of event are often in the future. `event_date` is not special to Jekyll.
- `_includes/event_date_text.html` formats the date. It shows "May 22 & 23, 2027" for multi-day events and "February 7, 2027" for single-day events.

### Maps

- `_includes/event_map.html` renders the map. Pass it `query` and `label`.
- It shows a "Loading map…" placeholder with an "Open in Google Maps" link. The Google embed iframe is hidden until it loads, then the placeholder is removed.
- Do not add `loading="lazy"` to the iframe. Browsers skip lazy-loading hidden frames, so the map would never load.
- An event held at two places lists `maps` instead of `map_query`. Each entry has a `label` (shown above its map) and a `query`. July 2025 uses this for depth at Magnuson Park and pool at Snohomish. Write its `location` and `city` to cover both, or give it a `description`.
- `map_query` is a Google Maps search string. Check the pin on the built page, since a search can land on the wrong place. Precise coordinates are the most reliable fix.

### Adding an event

1. Create `_events/<name>.md` (upcoming) or `_past_events/<name>.md` (past) with the front matter above. The file name becomes the URL slug.
2. For past events, add result images to `assets/images/`:
   - **PDF results:** render page 1 to JPG at about 216 dpi, for example with `pypdfium2` (`page.render(scale=3)`, saved as JPEG quality 90). This gives about 1836 × 2376 px.
   - **Photos (for example a whiteboard):** apply `ImageOps.exif_transpose` so the rotation is right, then resize to 1800 px on the longest side (JPEG quality 88).
   - Use a clear `label` and `alt` for each result.
3. Restart `jekyll serve` (see below) and check the event page, the events list, the map pin, and the modal.

### Testing events in a headless browser

Chrome is installed at `/Applications/Google Chrome.app`. For a quick visual check:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-sandbox --disable-gpu \
  --hide-scrollbars --window-size=1280,900 --virtual-time-budget=4000 \
  --screenshot=/path/to/out.png http://localhost:8000/events/
```

Serve a built copy (`bundle exec jekyll build -d <scratch dir>`) with `python3 -m http.server`. `--dump-dom` shows the DOM after scripts run. A test script that sets `document.title` is a simple way to read results back.

## Toolchain (local)

| Tool | Version |
|---|---|
| Ruby | 4.0.9, installed with `ruby-install`, selected with `chruby` (`~/.rubies/ruby-4.0.9`) |
| Jekyll | 4.4.1 |
| Bundler | 4.0.24 |
| jekyll-sass-converter | 3.1.0 (Dart Sass via `sass-embedded`) |

The Gemfile pins `gem "jekyll", "~> 4.4"` and the plugins `jekyll-feed` and `jekyll-sitemap`. It also lists `bigdecimal`: Liquid 4 needs it, Ruby 3.4+ no longer includes it, and since `google-protobuf` 4.37 (December 2026) nothing else pulls it in, so CI failed with `cannot load such file -- bigdecimal`. `Gemfile.lock` is currently in `.gitignore`, so CI resolves gems fresh.

### Run locally

```bash
cd ~/Desktop/projects/apnea_fyi
chruby ruby-4.0.9        # if `ruby -v` is not 4.0.9
bundle install
bundle exec jekyll serve --livereload   # http://localhost:4000/
```

- Always use `bundle exec`.
- `_config.yml` and the Gemfile are read only at startup. **After editing either, restart the server** (Ctrl+C, then run it again). A stale server keeps serving old config, such as an old nav.
- `jekyll serve` rewrites `_site/` every time a source file changes. To keep `_site/` untouched while you work, build into a scratch folder instead: `bundle exec jekyll build -d <scratch dir>`.
- If `webrick` is reported missing: `bundle add webrick`.
- Clean rebuild: `rm -rf _site .jekyll-cache`.

## Project structure

- `_layouts/`
  - `default.html`: head (stylesheet, favicons, Google Fonts), header (logo `ecac_black.png`, the `.header_title` text, nav), content, and footer (social links and the mail link in one centered `.footer-links` row; `site.description` is no longer shown there).
  - `page.html`, `post.html`: for the old blog content.
  - `event.html`: upcoming event pages.
  - `past_event.html`: past event pages, including the results thumbnails and modal JS.
- `_includes/`
  - `home.html`: home page carousel and hero.
  - `seo.html`: head metadata and structured data (see SEO).
  - `event_description.html`: one-sentence event summary.
  - `about_content.html`, `event_lists.html`: shared by the home page and `/about/`, `/events/`.
  - `event_date_text.html`: formatted event date.
  - `event_map.html`: map embed with placeholder.
  - `social-links.html`: footer social icons (from `site.social`).
  - `social_text_links.html`: the Instagram, Facebook, YouTube and Email text links at the bottom of the menu (URLs from `site.social`).
  - `menu.html`: nav and footer link lists.
  - `role_photos.html`: full-width linked photos (Get Involved page).
  - `page_outline.html`: the "On this page" list of a page's `<h2>` sections (pages with `outline: true`).
  - `photo_carousel.html`: the autoplaying photo carousel (home hero, Safety and Judge pages). Pass `slides`, `label`, and optionally `h1=true` and `id`.
  - `site_menu.html`: the header MENU button and full-screen Menu (items from `_data/menu.yml`).
  - `sidebar.html`, `archive.html`, `ecac_home.html`, `embed.html`, `meta.html`: older, mostly unused.
- `_events/`, `_past_events/`: event collections (see Events).
- `_sass/`: partials, all in indented `.sass` syntax.
  - `index.sass`: color and typography variables (`$dark`, `$light`, `$link-color`, `$heading-weight`) and the `reduce()` function.
  - `font.sass`: `@font-face` rules for PT Sans (local `assets/fonts/`), the old body font. Nothing uses it since the switch to Montserrat, so browsers don't download it.
  - `basic.sass`, `layout.sass`, `classes.sass`: base styles, header, `.icon`, `.header_icon`, `.header_title`.
  - `social.sass`: footer social icons and the `.footer-links` row.
  - `events.sass`: event cards, event details, map placeholder, results grid, and the modal.
  - `hero.sass`: home hero, overlay text, and stepped heights.
  - `menu.sass`: the header Menu, plus a `.visually-hidden` helper class.
  - `forms.sass`: the Contact page form.
  - `roles.sass`: the Get Involved linked photos.
  - `buttons.sass`: `.outline-button`, the outlined button (MENU's lettering, fills white on hover) used by the Contact page's Send button.
  - `register.sass`: `.register-button` (filled emerald Register button), the home page's registration cards and the event pages' registration panel.
- `assets/css/`: `main.sass` (the live stylesheet), `frame.sass` (unused, `show_frame: false`), `sidebar.sass` (unused, `show_sidebar: false`). Each starts with `---` front matter, then `@use "index" as *;` and `@use` for each partial.
- `assets/images/`: logos (`ecac_black.png` in the header, `ecac_white.png`), `snorkel_frog.png` (old header image), favicons (`favicon-192.png` and `favicon-48.png`, the green gem; Google shows a site's icon in search results only if it is square and a multiple of 48 px. `favicon.png` (64 px) is no longer used. A copy of `favicon.ico` sits at the site root, `/favicon.ico`, where Google looks by default), `home_page_hero.jpg`, event result images, and placeholder SVGs (`hero_placeholder.svg`, `results_placeholder.svg`).
- `assets/fontawesome/icons.svg`: Font Awesome sprite used by the menu and footer.
- `assets/katex/`: KaTeX assets (math, off by default).
- `_config.yml`: `external` (footer mail link), `social`, `collections` (`events`, `past_events`), `exclude` (`README.md`, `CLAUDE.md`), `plugins` (`jekyll-feed`, `jekyll-sitemap`), `url`, `tagline`, `description`, `logo`, `og_image`, and the layout flags `minimal` (dark header), `show_frame`, `show_sidebar`, `show_excerpts`, `mathjax`. There is no `navigation` list any more; the header uses the Menu (`_data/menu.yml`).

### Styling notes

- Stylesheets use `@use "index" as *;` and `@use "sass:color";` for `color.adjust()` and `color.mix()`. Use `math.div()` or `* 0.01` instead of `/` for division.
- Only `main.sass` is served. Put new partials in `_sass/` and add a `@use` line to `main.sass` and `frame.sass`.
- **Colors follow the ECAC logo:** `index.sass` holds the palette: `$dark` (`#0f1612`, the logo's near-black green; header, overlays), `$light` (`#e8f0e8`, pale mint; text), `$deep` (`#040b07`, bottom of the page background and dark text on light buttons) and `$field` (`#0b2418`, form fields, dropdowns, the active results tab). The page background in `basic.sass` is deep emerald water (it was blue until December 2026). Use these variables rather than new hex values. The AIDA card badges, medals, sponsor cards and social brand hover colors keep their own colors on purpose.
- **Highlight sweep look:** a lit letter (`.site-menu-letter.is-lit` in `menu.sass`) gets a faint emerald tint and glow that fades out slowly, a soft shimmer. It used to flip to a solid white block with dark text, which was too distracting. The timing is in the script in `site_menu.html`.
- **ECAC post look:** a few touches come from the ECAC social-post generator (`make_cards.py` / `make_posts.py` in the separate ECAC repo). The emerald colors are `$emerald`, `$emerald-light` (also `$link-color`) and `$emerald-pale` in `index.sass`. The posts' triangle net is `assets/images/net_emerald.webp`, a faint layer on the fixed page background (`body::before` in `basic.sass`); it is drawn only near the edges. Event cards' date lines use the posts' small spaced emerald capitals (`.event-card-meta` in `events.sass`). The Seattle skyline (`assets/images/skyline.png`, used as a CSS mask so its color is set in CSS) stands on the footer's top border (`body > footer::before` in `social.sass`), and the footer's `margin-top` leaves room for it.
- Avoid `aspect-ratio: 3 / 4` in Sass (`/` is treated as division). Write `aspect-ratio: 0.75`.
- The footer and header rules rely on `body > header`, `body > article`, and `body > footer` being direct children of `<body>`.

## Rules and gotchas

- **Never edit `_site/` by hand.** It is generated. `_site/` and `.jekyll-cache/` belong in `.gitignore`. Confirm `git ls-files _site | wc -l` prints 0.
- **Stylesheet and partial names must differ.** `assets/css/main.sass` and `_sass/index.sass` are named differently on purpose. A stylesheet with the same name as a partial imports itself.
- The compiled stylesheet is `/assets/css/main.css`.
- Do not paste shell commands into the Gemfile.
- GitHub Pages lets browsers cache `main.css` for 10 minutes (`max-age=600`). The stylesheet link in `default.html` adds `?v=<build time>`, so each deploy gets a fresh URL and browsers fetch the new CSS right away. If the live site still looks wrong after a push, try a hard refresh (Cmd+Shift+R) before debugging.
- Dates for events: use `event_date` (see Events).

## Hosting and deployment

The site is hosted on **GitHub Pages** at **emeraldcity.apnea.fyi** (custom domain set in Settings → Pages; the `CNAME` file matches it; HTTPS enforced). It moved from the bare `apnea.fyi` in November 2026. DNS: a CNAME record `emeraldcity` → `kstensland.github.io` at Namecheap. The wildcard `*` record is to be removed once the move is done.

- Deployment uses the GitHub Actions workflow in `.github/workflows/pages.yml`. It runs on every push to `main` (and on manual dispatch). It builds with `bundle exec jekyll build` on Ruby 3.4 using the Gemfile and `Gemfile.lock`, uploads `_site/`, and deploys it with `actions/deploy-pages`.
- Pages' **source is "GitHub Actions"** (Settings → Pages → Build and deployment). The old built-in "pages build and deployment" job should no longer run. If it does (`gh run list` shows `pages-build-deployment`), check the Pages source setting.
- The old built-in build used GitHub's Jekyll 3.10 and Ruby Sass, which could not compile `@use` or `color.*`. That is why the switch was needed.
- Check deploys with `gh run list --limit 5`, and read failures with `gh run view <id> --log-failed`.
- The `actions/*` steps were moved to their Node.js 24 versions in December 2026 (checkout v7, configure-pages v6, upload-pages-artifact v5, deploy-pages v5). Update them again when GitHub warns about a deprecated Node.js version.

## Known work and ideas

- **Sass:** the Stage 1 deprecation fixes (`color.adjust`, `color.mix`, `math.div`) and Stage 2 (`@use` instead of `@import`) are both done.
- **Second past event:** the owner has not yet provided details for a second September 2026 event. Ask for them before adding one.
- **Results sheets:** the Sept and Nov 2026 events show the Official AIDA Results tables instead of their results sheet images. The `results` images were removed from both pages on purpose, but the image files stay in `assets/images/` (the sponsor logos were cut from those sheets). New past events can follow the steps under "Adding an event".
- **Map pins:** the Seacrest Park Cove 1 pin has not been confirmed. Check it on the page and send coordinates if it is off.
- **Footer social links:** icons for Facebook (`https://www.facebook.com/profile.php?id=61584381043663`), Instagram (`https://www.instagram.com/emeraldcityapneachallenge`), YouTube (`https://www.youtube.com/@emeraldcityapneachallenge`), plus the mail icon from `external`. They are gray by default and take brand colors on hover. Two alternatives were tried and reverted on purpose: text links like the menu's (too easy to miss) and thin line icons in outlined circles.
- **Linktree:** `/linktree` and the older `/emeraldcity/linktree` redirect to the ECAC Linktree (`https://linktr.ee/emeraldcityapneachallenge`). The `fbclid` parameter was dropped on purpose.
- **Old blog content:** posts in `_posts/` are not linked from the navigation. Decide whether to keep them.

## Conventions for edits

- Fix problems in source files (`_layouts`, `_includes`, `_sass`, `assets`, `_config.yml`, `_events`, `_past_events`), not in `_site/`.
- Prefer small, reviewable changes.
- When something fails, share the first `Error:` block, not the whole stack trace.
- The owner reviews changes in the browser. Build and check pages before reporting them as done.
