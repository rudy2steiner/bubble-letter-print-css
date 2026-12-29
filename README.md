# Bubble Letter Print CSS & SVG Utilities

Lightweight, print-safe CSS and SVG patterns for generating rounded bubble letter outlines that stay crisp on US Letter and A4 paper without clipped strokes or closed interior counters.

## 1. Preserving Counters with `paint-order: stroke fill`

Thick strokes on rounded letters (**A, B, D, O, P, Q, R**) can collapse inner holes when painted on top of the fill. Painting the stroke *behind* the fill keeps every counter open at display sizes:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 170">
  <text x="50%" y="120" text-anchor="middle"
        font-family="'Arial Rounded MT Bold', 'Fredoka', system-ui, sans-serif"
        font-size="98" font-weight="900"
        fill="#ffffff" stroke="#0f172a" stroke-width="14"
        stroke-linejoin="round" paint-order="stroke fill">
    ALPHABET
  </text>
</svg>
```

## 2. Print-Safe Letter & A4 Margins

```css
@page {
  size: auto;
  margin: 14mm;
}

.printable-sheet {
  max-width: 182mm;
  margin: 0 auto;
  print-color-adjust: exact;
  -webkit-print-color-adjust: exact;
}
```

## Online Generator & Printable Sheets

- Create custom bubble text and A–Z outlines in the browser with [Bubble Letter Alphabet](https://www.bubbleletteralphabet.com/)
- Download ready-to-print [printable bubble letters](https://www.bubbleletteralphabet.com/printable-bubble-letters/) for classrooms, banners, and coloring sheets
- Learn step-by-step hand lettering with [how to draw bubble letters](https://www.bubbleletteralphabet.com/how-to-draw-bubble-letters/)
