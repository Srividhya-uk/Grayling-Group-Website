# Grayling Group website: harmonisation changes (December 2026)

All findings in AUDIT.md (sections A to F) have been addressed. Checked on the Global, UK and London pages, on desktop and phone.

## Wording to review
Every new or changed piece of text has `data-draft="copy"` in the HTML, so it's easy to find.

| Where | Before | Draft |
|---|---|---|
| About heading | Five specialist agencies. One connected group, since 1980. | Why Grayling Group |
| Hero | Small "Meet our agencies" link | Same words, now the main button |
| Expertise intro | (none) | Specialist disciplines, offered by one agency or brought together across the Group. |
| Leadership intro | The people leading Grayling Group and its agencies, … | The Group leadership team, bringing international perspective together with deep knowledge of the markets we serve. |
| Leadership label | Our leadership · Leading across five agencies · 2026 | Our leadership |
| News & Views intro | (none) | Research, reports and conversations from across the Group. |
| Careers | No heading ("Opportunities" only) | Label "Work with us", heading "Careers", intro "Join specialist teams across the Group." "Opportunities" is now its sub-heading. |

The new About heading drops "since 1980". If you'd like to keep it, "Connected since 1980." also works. Regional About headings (for example the UK one) are unchanged.

## What changed
- **Type scale.** Every section title is 72px on desktop and 40px on phones. Sub-headings (Podcast, Opportunities, the About points) are 28 to 40px. Item titles (news, work, episodes) are 20 to 26px. Nothing is smaller than 13px.
- **Headings.** Careers has a real section heading. Our Work has a visible title on every screen size.
- **One label style.** A yellow dot with uppercase text, now also used for "Our clients" and the Leadership eyebrow.
- **One link style.** Normal case, underlined, 15px.
- **One button style.** A navy pill, or a white pill on dark sections. "View office" was yellow and "See our benefits" was green; both now follow this style.
- **Two greys.** `#4A5B71` for secondary text and `#7A8696` for inactive items. These replace about seven greys.
- **Colour pairs that pass.** Inactive Expertise services use the secondary grey on yellow, with a navy bar marking the selected one. News titles and links are white. Our Work uses yellow only for the large desktop title.
- **News & Views background.** The green behind text is now `#007F71`, the hover shade already in the palette. On the original `#009A89`, neither white (3.5) nor navy (4.2) reaches the 4.5 needed for normal-size text.
- **One section shape.** Every section is inset with 24px rounded corners and the same spacing. Light sections stay white, so their rounded corners only show where they meet a coloured section.
- **Two corner sizes.** 24px for sections and large cards, 16px for images and small cards. Pills are fully rounded.
- **Pause control.** A small "Pause animations" button appears bottom-left while the client logos, the globe or the Expertise auto-play is on screen. It stops all three, and the choice is remembered.
- **Leadership.** Scrolling highlights a name without changing its selected state or making screen readers announce it. Hovering, clicking or tabbing still selects normally.
- **New tabs.** Screen readers now hear "(opens in a new tab)" on the footer legal links, the "privacy policy" links and the office address link.

## How it was done
- **Styling.** All style changes are in one block at the end of the stylesheet, headed "Harmonisation layer". Nothing above it was deleted, so any fix can be undone by removing its lines.
- **Markup.** Each change was made in both the pre-written Global HTML and the JavaScript templates used by the regional and office pages, so the pages stay in step.
- **Testing.** No script errors on any page. Expertise tabs, the leadership list, job filters, office search, the globe, the mobile menu and the cookie banner all work as before.

## Review comments, round 8
- **Location banner:** see-through white glass with navy text and buttons.
- **Offices menu:** "All offices" is now "Global" and goes to the Global page. "Global" is also added to the mobile menu's region list.
- **Expertise mark:** the animation pulsed at every step. Each step was a full copy of the mark with its own faint background shape, and step 0's was fainter (0.41) than the rest (0.47), so the overlapping copies brightened and dimmed. The faint mark is now drawn once behind, and only the white segments fade.
- **Expertise services:** the unselected ones are smaller than the selected one (desktop).
- **Agencies:** on desktop, the title sticks on the left while the agencies light up one at a time as you scroll, like About. Hovering or tabbing to an agency also lights it up. Phones keep the simple list.
- **News & Views title:** yellow. At 72px it passes the large-text contrast level (3.4).
- **Section links:** "View all", "View all" (podcasts) and "More opportunities" are on the right.
- **Podcast link:** now reads "View all". Screen readers still hear "View all podcasts".
- **Office search:** small, and placed to the right of the "Find your local team." heading.
- **Office details:** shown when you hover over an office in the list. The hint reads "Hover over an office…" on devices with a mouse and "Select an office…" on touch screens.
- **Clients strip:** outline removed.
- **Not done: work images from grayling.com.** These images already point to grayling.com. They load on any normal connection, but can be blocked in some previews, and my workspace can't download them to build them into the file.

## Review comments, round 9
- **Hero:** the small "Grayling Group" label is removed on every region's hero. The Global intro no longer names the agencies: "We help organisations build brands, protect reputations and engage the people who shape their markets." (draft)
- **About:** the title column is 35% wide. A navy GG mark sits under "Why Grayling Group". On desktop, scrolling towards Expertise makes it travel, turn, grow and change from navy to white until it lands on the Expertise mark, which then carries on filling step by step. It's off on phones and for people who prefer reduced motion.
- **Expertise:** the services form a horizontal row of see-through white pills; the selected one is solid white. The photo card, points and mark sit below, so the section fits on one screen. These pills replace the previous size difference between selected and unselected services.
- **Location banner:** smaller (340px wide, smaller text and buttons).
- **Pause button:** reads "Pause" or "Play". Screen readers still hear "Pause animations".
- **Navigation highlight:** the menu now highlights the section that fills most of the screen. Before, "Our Work" lit up as soon as it reached a line 40% down the screen, while Expertise still filled the view.
- **Leadership:** light cream background (`#FFF6E7`), and the whole heading is navy.
- **Offices:** the office list is in two columns, so each row is narrower.

## Review comments, round 10
- **Hero:**
  - "Meet our agencies" is yellow and turns white on hover.
  - The photo drifts slowly (stops with the Pause button).
  - On desktop, the photo and text move at different speeds as you scroll, and the text fades out.
  - A stock video can replace the photo once a file is supplied.
- **Header:** "Get in touch" uses the same type as the menu (15px, regular).
- **About:**
  - The title is on two lines: "Why Grayling / Group".
  - The GG mark is yellow.
  - The points are wider (22 characters per line instead of 12), so they no longer wrap to three lines.
- **Morph:** it follows the scroll with a slight lag, so it moves smoothly. It turns a third of a turn instead of a full spin, changes from yellow to white, and lands on a larger Expertise mark (up to 340px).
- **Expertise:** the text is larger, in line with other sections: the pills, the photo card text and the points.
- **Agencies (desktop):** beside "Our agencies", a large figure counts up for the agency in focus, with a short label and two lines about it. The figures are real office counts from the site's directory: Grayling 68 offices in 54 countries, CDR 13 in 10, and CFF, Cirkle and Red Consultancy one office each. **The single-office figures are weak as a stat. Send award or other figures per agency to replace them.**
- **Leadership:**
  - The intro lines up with the names column and matches its width.
  - The whole heading has one style.
  - Unselected names are lighter (`#AAB3BE`, desktop). **This is 2:1 contrast, below the 3:1 standard for large text.**
- **Offices (desktop):**
  - The heading, a small search box below it, the office list and the selected office's details sit in the left column.
  - The globe starts beside the heading.
- **Reveals:** sections fade in more slowly and further (1.1s instead of 0.7s).

## Review comments, round 11
- **About:** the title column is 45% wide.
- **Morph:** the spin is gone. The yellow mark glides towards Expertise and fades out on the way, while the Expertise mark fades in.
- **Expertise:**
  - The intro is on the right of the title.
  - The photo card and mark are taller, so the section's space is shared evenly.
  - Unselected services are lighter. **They're now 3.7 contrast, below the 4.5 standard for small text.**
  - The mark's segments fill in softly: a 1.6s fade that starts slightly blurred and sharpens.
- **Agencies (desktop):** the logos are bigger and listed under "Our agencies". The figure panel sits on the right and follows the scroll. Every figure is above 10 and counts up from 40% rather than zero:
  - Grayling: 68 offices in 54 countries (office data)
  - CDR: 13 offices in 10 countries (office data)
  - CFF: 33 years, since 1993 (cffcommunications.nl)
  - Cirkle: 60+ awards won for clients over the past decade (cirkle.com)
  - Red Consultancy: 32 years, since 1994 (trade press)

  The year counts update automatically each year.
- **Leadership:** the highlighted name stays navy. Last round's lighter-grey rule had wrongly greyed it out as well.
- **Careers:**
  - The title is green.
  - "See our benefits" is a green button (`#007F71`, so the white text passes).
  - Job rows have no fill on hover; their text turns green instead.
- **Offices:**
  - "Find an office" is on the left, with a slim, wide search bar on the right.
  - The selected office's details are back under the globe.
  - Office rows have no fill on hover; the city turns yellow instead.
- **Globe:**
  - a soft blue glow around it
  - shading and a fine rim
  - round land dots that get smaller towards the edges
  - a soft halo around the offices in the selected region and the selected office

## Review comments, round 12
- **Spacing:** section spacing is tighter and the same everywhere: about 86px at the top and bottom on a 1440px screen, down from 112px. Space under section headings is also tighter. Expertise is no longer stretched to fill the screen, which removes the 126px empty bands above and below its content.
- **Expertise:** the six services sit on one row (fits from about 1280px wide). On narrower screens the row scrolls sideways.
- **Agencies (desktop):** "Our agencies" stays fixed while the logos scroll up beneath it. Each logo fades out completely before it reaches the title. The logos are 35% smaller.
- **Globe:** round-11 changes reverted. It's back to its earlier look.
- **Header:** "Get in touch" is 20% smaller (38px tall instead of 48px). The text stays the same size as the menu.

## Review comments, round 13
- **About:** the GG mark is centred under "Why Grayling Group" and 30% bigger.
- **Expertise:**
  - The intro is black.
  - The six services are bigger, in one row of equal-width pills; long names wrap onto two lines.
  - Where each white highlight ends, the white fades softly into the faint mark over the last stretch, instead of stopping with a hard edge.
- **Our Work:** the parallax movement on the images is removed.
- **Agencies (desktop):**
  - The section pins while you scroll, and one logo shows at a time, in step with its figure on the right.
  - Logos are sized by area, so wide wordmarks (Cirkle) and round marks (Red) carry equal weight.
- **Offices (desktop):** the globe is smaller and the selected office's details are compact (address, email and phone, with "View office" beside them), so everything fits on one screen.
- **New Awards section, before News & Views:** the 8 award logos supplied (CIPR, Creative Moment, Digital Impact, PRWeek, PRCA, PRmoment, Purpose, SABRE EMEA), built into the page. Intro (draft): "Our work is recognised across the industry’s leading awards."
- **Our Work images:** 7 case study images supplied and built into the file: My Pension Expert, Currys, McDonald’s, Yoplait, Accell, Birds Eye, Greene King.
  - Not used yet: Carlsberg Britvic, Centrepoint, Chemist4U, Huawei, National Grid, Skyborn, Stena Line, Zopa and Zudo. These have no case study text on the site yet.
  - Still missing: an image for Birmingham City FC.
- **Leadership photos:** all 20 supplied photos are built into the file. They replace the grayling.com links, plus the two older built-in photos for Jonny Curtis and Paul Taaffe.

## Review comments, round 14
- **About (desktop):** the three points are bigger (up to 70px headings). Each takes a full screen of scroll and sits in the middle of the screen, level with "Why Grayling Group". Points not in focus are fully faded. The GG mark is 20% bigger.
- **Expertise:** the services use the same 40px size as other highlights, in two rows of three. The selected one is solid navy with white text.
- **Agencies:** the pinned scene is replaced. The section now has the title, then a running strip of the five agency logos (like "Our clients", and it stops with the Pause button), then all five figures in a row. The figures are purple and count up when they come into view.
- **Awards:** the logos run in a strip like "Our clients".
- **Offices:** the search box sits right next to "Find an office".

## Review comments, round 15, and Stage 2 (office pages)
- **GG morph:** the travelling mark now fades out completely in the first third of the scroll, before it reaches Expertise. The Expertise mark fades in afterwards, so nothing floats over the heading or pills.
- **Expertise:**
  - The six services are 22px, in one row.
  - Unselected services are slightly darker than last round, so they pass the 4.5 contrast standard at this size.
  - The photo card, its text and the points are 20% larger.
- **Agencies:**
  - The scroll scene is back on desktop: one logo on the left and its counting figure (now purple) on the right.
  - A small, faded strip of all five logos runs along the bottom, at the "Our clients" size.
  - Phones show the list and then the strip.
- **Awards:** more space between the logos.
- **Phones:** in Offices, the globe block no longer overlaps the region tabs. An offset meant for the desktop sticky column was also being applied on phones. The full page was checked at 390px and 768px wide: no sideways scrolling and no overlaps.
- **Stage 2, office pages (DRAFT content):** every office other than Grayling London (which keeps its real content) now gets draft content where none exists. It's generated in `officeDraft()`, and the page is marked `data-draft="office:…"` listing which parts are drafts.
  - About: a short paragraph per agency, city and country.
  - Expertise: the agency's matching services.
  - Work: up to three real case studies from the same agency.
  - Leadership: a real leader, matched only where the data supports it (CDR UK → Claire Lewis, Red → Mike Morgan, CFF → Uneke Dekkers, Grayling by country such as France → Yoann Besse, otherwise the regional CEO).
  - Leadership quote: a draft line with the name left as "Name to confirm", so no real person is quoted.

  Still missing:
  - CFF has no case studies yet, so its Work section shows the "being prepared" note.
  - Every office except those with published photos uses the same placeholder hero photo.
