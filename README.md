# Yearbook 2026–2027

**Grade 11 ICT — D. Banatao** · 33 students (24 male, 9 female)

A simple yearbook website built with **HTML and CSS only** — no JavaScript, no frameworks.

## Files

- `index.html` — page structure and all content
- `styles.css` — all styling
- `photos/` — drop your photos here

## Sections

- **Home** — class title and a blank cover photo frame
- **Students** — the full class list (from the masterlist), split into Male and Female groups, each with a blank photo frame

## How to add photos

Every empty photo box is a placeholder. To add a picture:

1. Put the image file in the `photos/` folder (e.g. `photos/blancia-verwin.jpg`).
2. In `index.html`, find the card for that student and replace the empty frame:

   ```html
   <div class="photo-frame" aria-label="Student photo placeholder"></div>
   ```

   with an image that keeps the same class:

   ```html
   <img class="photo-frame" src="photos/blancia-verwin.jpg" alt="Blancia, Verwin">
   ```

3. Update the quote text below the name if you like.

Photos are cropped to fit automatically (`object-fit: cover`), so any image size works.

## How to view

Open `index.html` in any web browser. That's it.