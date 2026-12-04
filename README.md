# University of Lancashire Students' Union Shop – Legacy Jumpers

A responsive e-commerce web application developed for the **CO1077: The Computing Challenge** module at the University of Lancashire. The website showcases the Students' Union "Legacy Jumpers" collection and provides a complete, client-side shopping experience.

## Project Structure

- `index.html` – Home page featuring the hero promotional video, brand introduction, and consistent navigation/footer layout.
- `products.html` – Product catalogue dynamically populated from `inventory.js` with real-time stock availability filtering (`All Jumpers` vs. `In Stock Only`).
- `item.html` – Dynamic product details page driven by `sessionStorage`, featuring quantity selection, stock validation, and `localStorage` cart integration.
- `cart.html` – Interactive shopping cart powered by `localStorage`, supporting quantity updates, item removal, cart clearing, and promotional discount codes (`UCLAN10` and `LEGACY20`).
- `styles.css` – Shared responsive stylesheet implementing the official University of Lancashire colour palette, Flexbox layouts, and a CSS-only mobile hamburger menu (`max-width: 768px`).
- `inventory.js` – Product dataset containing jumper names, colours, prices, stock statuses, image paths, and descriptions.
- `images/` – Directory containing branding logos (`logo.png`, `logo_reverse.png`), promotional hero video (`video.mp4`), and product photography (`images/jumpers/`).

## Key Features & Standards

- **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile viewports using relative units (`em`, `%`, `vw`) and media queries.
- **Web Storage Integration:** Uses `sessionStorage` to pass selected item indices between pages and `localStorage` (`suCart`) to persist shopping cart data across browser sessions.
- **Accessibility & W3C Validation:** Built with semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`), proper heading hierarchy, descriptive `alt` attributes, and ARIA labels. All HTML and CSS files pass W3C Markup and CSS validation with zero errors.

## Credits & References

- **Visual Assets & Base Starter Structure:** Provided via the University of Lancashire CO1077 module brief (logos, product images, promotional video, and initial inventory structure).
- **Student Union External Link:** [University of Lancashire Students' Union](https://www.lancashiresu.co.uk/)