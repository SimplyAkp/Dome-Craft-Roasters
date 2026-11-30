markdown

# Dome Craft Roasters - Pure HTML5 Small Business Website

## Project Description

A multi-page semantic HTML5 website built for **Dome Craft Roasters**, a fictional small-batch specialty coffee roastery and cafe in Accra, Ghana. In accordance with project constraints, the entire site is constructed using pure semantic HTML without CSS, Javascript, frameworks, or inline styles.

## Pages Included

- `index.html` - Homepage introducing the business, featured offerings, a roastery photo, an audio overview, and operating hours.
- `about.html` - Company Background, sourcing photo, an ordered quality process list, a coffee terminology description list, and an external industry link.
- `services.html` - Wholesale supply and barista training pricing table (`<table>` with `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, and `scope`) plus weekend workshop details.
- `blog.html` - Roastery journal featuring two full articles with `<time>` metadata and internal fragment links.
- `contact.html` - Physical location using `<address>`, direct `mailto:` and `tel:` links, and a quick-inquiry form.
- `pages/application.html` - Sub-directory job and apprenticeship application form demonstrating parent-folder (`../`) relative navigation and comprehensive form controls.

# HTML Features Used

- **Document & Metadat:** `<!DOCTYPE html>`, `<html lang="en">`, UFT-8 Charset, viewport meta tag, page descriptions, and unique `<title>` elements on every page.
- **Semantic Landmarks:** `<header>`, `<nav>` (with `aria-current="page"`), `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, and `<address>`.
- **Text & Lists:** Logical `<h1>`-`<h3>` heading hierarchy, `<p>`, `<strong>`, `<em>`, `<ul>`, `<ol>`, and `<dl>` (`<dt>`/`<dd>`).
- **Links & Paths:** Internal sibling links, child-folder paths (`pages/application.html`), parent-folder paths (`../index.html`), fragment links (`#wholesale-table`, `#water-chemistry`), external links (`rel="noopener noreferrer"`), and `mailto:` / `tel:` links.
- **Media:** `<figure>`, `<figcaption>`, `<img>` with descriptive `alt` text and dimensions and `<audio controls>`.
- **Data Table:** Accessible pricing table in `service.html` using `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `<th scope="col">`, `<th scope="row">`, and `colspan`.
- **Forms:** `<form>` with `<fieldset>`, `<lengend>`, explicit `<lable for="..">` bindings, `text`, `email`, `tel`, `<select>`, `radio`, `checkbox`, `<textarea>`, validation attributes (`required`, `minlength`, `maxlength`), and `<button type="submit">`.

## What I Learned

1. **Pure HTML Structure Carries Meaning Independently:** Even without CSS styling, proper heading levels, lists, tables, and landmarks create a clear visual and screen-reader hierarchy.
2. **Relative Path Precision Across Subdirectories:** Navigation form `page/application.html` back to root pages requires consistent `../` prefixes so links do not break when hosted.
3. **Native Form Validation & Accessibility:** Pairing explicit `<label>` elements with input `id` attributes and native constraints (`required`,`minlength`, `type="email"`) provides built-in usability and browser validation without Javascript.

## Challenges Encountered

- Ensuring every page maintained a strict, non-skipping heading hierarchy (`<h1>` -> `<h2>` -> `<h3>`) across nested `<section>` and `<article>` landmarks.
- Remembering to update every navigation link inside `pages/application.html` to use `../` relative paths while keeping `application.html` relative to itself.

## Resources & Media Attributions

- **HTML Specification & Reference:** [MDN Web - HTML Elements Reference](https://mozilla.org)
- **Markup Validation:** [W3C Nu HTML Checker](https://w3.org)
- **Media Assets (`images/` and `media/`):** Placeholder local assets created/sourced under Creative Commons CC0 / royalty-free license for educational demonstration.
