# Color Picker

A minimal random RGB color generator built with vanilla HTML, CSS, and JavaScript.

**Live Demo:** https://mdsaimon0114.github.io/color-picker/ *(available after enabling GitHub Pages)*

## What It Does

- Generates a random `rgb(r, g, b)` color on every button click
- Displays the generated RGB value in the heading above the button
- Updates the preview box background with a smooth color transition
- Logs `"Color Updated"` to the browser console for quick DOM debugging

## How It Is Done

- **HTML (`index.html`):** Keeps the markup minimal with an `<h3>` heading for the RGB output, a `<button>` trigger, and a `<div>` preview box.
- **CSS (`style.css`):** Uses Flexbox centering and a minimal dark emerald theme (`#06130e` canvas, `#0f231b` preview card, `#10c981` / `#087a50` button gradient, subtle borders, and `Space Grotesk`, `Inter`, and `JetBrains Mono` typography) matching [saimon-cse.web.app](https://saimon-cse.web.app). Includes responsive sizing for smaller screens and a subtle text shadow inside the preview box so the label stays readable over random colors.
- **JavaScript (`script.js`):**
  - Selects the `<button>` and attaches a `click` event listener.
  - Calls `getRandomColor()`, which generates three random integers (`0–254`) with `Math.floor(Math.random() * 255)` and returns an `rgb(red,green,blue)` string.
  - Updates `h3.innerText` and `div.style.backgroundColor` using `document.querySelector(...)`.

## Project Structure

```text
color-picker/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Run Locally

No build step or dependencies are needed.

1. Clone this repository:
   ```bash
   git clone https://github.com/mdsaimon0114/color-picker.git
   ```
2. Open `index.html` in your browser.

## Built With

- HTML5
- CSS3
- Vanilla JavaScript (DOM Manipulation)

## Author

**Md. Saimon** — [GitHub](https://github.com/mdsaimon0114) · [Portfolio](https://saimon-cse.web.app)
