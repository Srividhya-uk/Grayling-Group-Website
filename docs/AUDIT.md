# Grayling Group website: accessibility and consistency audit

Checked twice: an automated pass (every heading, colour, link, button, form field and section on the Global, UK and London pages, desktop and phone), then a manual review.

**Status (December 2026): all findings below have been fixed. See CHANGES.md for what changed and the wording to review.**

## A. Text that is hard to read (WCAG AA needs 4.5 for normal text, 3 for large text)
1. Expertise: inactive service names, faded white on yellow, contrast 1.46.
2. About: inactive points, light grey on white, 2.32.
3. Leadership: inactive names 2.32, roles 1.96.
4. Leadership heading: grey "Leadership" 2.87 (minimum 3).
5. News & Views: yellow title on green 2.4; yellow "View all" 2.4; small labels and dates 3.51; item titles on phones 3.51.
6. "See our benefits": white on green 3.51.
7. Our Work titles on phones: yellow on slate blue 3.61.

## B. Headings and structure
8. About: the section heading (37px) is smaller than its three points (58px).
9. Careers: no section heading; "Opportunities" is a sub-heading, so screen readers file Careers under News & Views.
10. Our Work: no visible section title on desktop.
11. Section titles vary: 80px (Expertise, Agencies, News), 115px (Leadership), 60px (Offices), 49px (Contact), 37px (About).
12. Same-level headings vary: News titles 30px regular, Podcast 45px bold, Our Work 19px, Opportunities 58px.

## C. Inconsistent styles
13. Four link styles (small uppercase, normal with arrow, green pill, plain underline).
14. Three label styles (yellow dot uppercase, uppercase with line, none).
15. About seven different greys for secondary text.
16. Corner rounding varies: 24, 16, 14, 12, 10px.
17. Some sections are inset with rounded corners, others run edge to edge; rounded white sections on white show no shape.
18. Section spacing varies: 140, 110, 96, 80, 64px.
19. Five button styles (yellow, navy, white, green, outline).
20. Some sections have an intro sentence, others don't.

## D. Very small text (under 12px)
21. Hero label, "Work with us", "Insights", "Reports", "Meet our agencies", "View all work", "Read more", podcast dates, Careers column and filter labels, office tab counts, "Find an office", footer column titles and copyright, London page labels.

## E. Movement and accessibility
22. Client logos scroll forever with no pause.
23. Globe turns forever with no pause control.
24. Expertise auto-play can't be paused on phones.
25. Leadership names change "selected" state from scrolling alone.
26. Some links open a new tab without saying so: footer legal links, "privacy policy" links, office address link.

## F. Content consistency
27. Hero and About repeat "Five specialist agencies".
28. Leadership intro mentions "its agencies" but only Group-wide leaders are shown.
29. Hero has no main button.
30. "Our clients" label is styled unlike any other section title.

## Checked and not real problems
- Header links "white on white": a test artefact; the header always sits on the hero or the navy bar.
- Location banner empty button: filled in when the banner appears.
- Hidden Our Work image links: hidden from screen readers and not tabbable, which is correct.
- Small "privacy policy" link: inside a sentence, which WCAG allows.
- One main heading per page, no duplicate IDs, all fields labelled, all images have alt text, one font (Inter).
