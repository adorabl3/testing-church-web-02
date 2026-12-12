# DESIGN.md - Bread of Life Christian Church St John (Design C, "Dusk")

Direction: built around the colors in the church's own mockups. A page that
starts in warm blush, settles into taupe, and ends in a dark footer, like
the light of a Sunday morning turning to evening. Formal serif headings for
a church, a plain sans for reading. Not based on a comparison of real
websites (no design library was connected); based on the mockups provided.

## Color
| Token | Value | Role |
| --- | --- | --- |
| --blush | #F0DAD3 | Page top, light surfaces |
| --dusk | #C9B9AB | Page bottom (lightened taupe so text stays readable) |
| --taupe | #B3A596 | Footer fade, dividers on dark |
| --charcoal | #4A4C4F | Header bar, secondary surfaces, primary button |
| --ink | #1C1B1D | Body text and headings on blush |
| --ink-soft | #3A3B3E | Secondary text (4.5:1 or better on blush and dusk) |
| --cream | #E6D0A8 | Text and accents on charcoal or black |
| --gold-deep | #6B4F17 | Accent text on blush (numbers, labels) |
| --mist | #C8D2DC | Logo placeholder circle |
| --paper | #FBF3EF | Raised panels |
Rules: cream is only used on charcoal or black. Gold-deep is only used on
blush, dusk or paper. One accent (gold). No dark mode: the footer is the dark part.

## Typography
- Display: Bodoni Moda 500 and 600 (headings, numerals, dates).
- Body: Hanken Grotesk 400, 500, 600.
- Scale (rem): 0.9375 small, 1.0625 body, 1.25 lead, 1.75 h3, 2.5 h2, 3.5 to 5.5 h1.
- Body 17px, line height 1.6, lines under 70 characters.

## Spacing, shape, depth
- Spacing scale (rem): 0.25, 0.5, 0.75, 1, 1.5, 2, 3, 4.5. Content width 1120px.
- Radius: 8px inputs, 16px panels, full pill for buttons and chips.
- One shadow: 0 8px 24px rgba(28,27,29,0.18), used only on the header bar.

## Components
- Header: full-width charcoal bar, logo circle overlapping its lower edge on desktop, cream brand name, white links, gold underline on current page.
- Buttons: primary (charcoal fill, cream text), secondary (charcoal outline), quiet (underlined link). Hover darkens or tints, focus ring is a 3px gold-deep outline.
- Inputs: white, 1.5px charcoal border, 8px radius.
- Cards: paper surface, 16px radius, no shadow.
- Footer: dark gradient, four columns, cream headings, white text.

## Imagery and icons
Line icons drawn inline (document, YouTube, chevron). No photos yet; the logo
placeholder is replaced by the church logo.
