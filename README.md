# Forme Studio – Apparel Brand Landing Page

An elegant, responsive brand homepage for **Forme Studio**, a contemporary apparel brand focused on timeless design, artisan craftsmanship, and slow fashion.

![Forme Studio Preview](https://placehold.co/1200x630/fefaf6/1e1b1a?text=Forme+Studio+Preview)

> **Live demo:** Open `index.html` in any modern browser – no build steps required.

---

## ✨ Features

- **Hero section** – Bold headline, call-to-action buttons, and a stylized apparel illustration.
- **Product showcase** – Signature silhouettes displayed in a responsive grid with hover effects.
- **Studio ethos** – Highlights sustainable values, natural materials, and atelier craftsmanship.
- **Editorial cards** – Latest lookbook, events, and bespoke tailoring teasers.
- **Newsletter signup** – Functional subscription form with email validation.
- **Interactive elements** – Gentle JavaScript alerts for navigation, wishlist, bag, and product discovery (easily replaceable with real logic).
- **Fully responsive** – Works seamlessly on desktop, tablet, and mobile devices.
- **Custom design system** – Neutral warm palette, Playfair Display + Inter fonts, soft shadows, and rounded corners.

---

## 🛠️ Technologies Used

- **HTML5** – Semantic markup.
- **CSS3** – Flexbox, Grid, custom properties, and keyframe transitions.
- **JavaScript (Vanilla)** – Lightweight interactivity for newsletter and UI feedback.
- **Font Awesome 6** – Icon library for social media, shopping bag, user, etc.
- **Google Fonts** – Inter (sans-serif) and Playfair Display (serif).

---

## 📂 File Structure

```
forme-studio/
├── index.html          # Main website file
└── README.md           # Project documentation (this file)
```

> No external dependencies, images, or build tools – everything is self-contained in `index.html`.

---

## 🚀 Getting Started

### 1. Clone or download
```bash
git clone https://github.com/your-username/forme-studio.git
```
Or simply download the ZIP and extract the folder.

### 2. Open the website
- Double-click `index.html` – it will open in your default web browser.
- Or use a local development server (e.g., VS Code Live Server) for hot reload.

### 3. Customize content
Edit `index.html` directly:
- **Logo / Brand name** – Change the text inside `.logo` span.
- **Hero headline & copy** – Modify `<h1>` and `<p>` within `.hero-content`.
- **Product grid** – Update product names, prices, and icon classes.
- **Newsletter** – Replace the `alert()` logic with a real API endpoint.
- **Colors & fonts** – Adjust CSS variables at the top of the `<style>` block.

---

## 🧩 Customization Guide

### Colors
The design uses a warm, earthy palette. Update these values in the `<style>` section:
```css
body { background-color: #fefaf6; }        /* off-white background */
.btn-primary { background-color: #1e1b1a; } /* dark charcoal */
.highlight, .price { color: #b48c5c; }     /* terracotta / gold accent */
```

### Product cards
Each product card follows this structure:
```html
<div class="product-card">
  <div class="product-img"><i class="fas fa-vest"></i> 👘</div>
  <h3>Linen Column Dress</h3>
  <div class="price">$345</div>
  <a href="#" class="shop-link">Discover →</a>
</div>
```
- Replace the icon + emoji with actual product images (see "Adding Real Images" below).
- Update link behavior by modifying the JavaScript `shop-link` click handler.

### Newsletter integration
Replace the `alert` in the subscription script with a `fetch` POST request:
```javascript
fetch('/api/subscribe', {
  method: 'POST',
  body: JSON.stringify({ email: email }),
  headers: { 'Content-Type': 'application/json' }
});
```

---

## 🖼️ Adding Real Product Images

Currently, the page uses Font Awesome icons and emojis as placeholders. To add real images:

1. **Place your images** in an `assets/` folder (e.g., `images/dress.jpg`).
2. **Replace the `.product-img` div** with an `<img>` tag:
```html
<div class="product-img">
  <img src="assets/linen-dress.jpg" alt="Linen Column Dress" style="width:100%; border-radius:24px;">
</div>
```
3. **Hero image** – Replace the `.img-placeholder` div similarly.

---

## 📱 Responsive Breakpoints

- **Desktop (>860px)**: Two-column hero, four product cards per row.
- **Tablet (≤860px)**: Single-column hero, two to three product cards.
- **Mobile (≤560px)**: Stacked navigation, smaller font sizes, condensed padding.

All media queries are defined at the bottom of the `<style>` block – easy to tweak.

---

## 🌟 Future Enhancements (Ideas)

- [ ] Replace placeholder alerts with actual shopping cart logic.
- [ ] Add a full product detail page (PDP).
- [ ] Integrate a headless CMS (e.g., Sanity) for dynamic collections.
- [ ] Implement a real newsletter backend (Mailchimp, ConvertKit).
- [ ] Lazy-load images for performance.
- [ ] Add a hamburger menu for mobile navigation.
- [ ] Dark mode toggle.

---

## 📄 License

This project is free to use for personal or commercial purposes.  
Attribution is appreciated but not required.  
(Icons by Font Awesome – licensed under CC BY 4.0.)

---

## 🙏 Credits

- **Font Awesome** – Icons & visual assets.
- **Google Fonts** – Inter & Playfair Display typefaces.
- **Unsplash / Pexels** – No stock images used (all vector/emoji based), but you can add your own photography.

---

## 📬 Contact

For questions, collaborations, or custom development inquiries, feel free to reach out:

- **Website:** [forme-studio.demo](https://example.com) *(replace with your actual domain)*
- **Email:** hello@formestudio.com *(placeholder)*

---

**Crafted with intention — just like every Forme Studio garment.** 👗