# 🥐 Bakery Template

A free, responsive single-file website template for bakeries and cake shops. No build tools, no dependencies — open `index.html` and it works.

**Live demo:** https://samirhail917-collab.github.io/bakery-template/

## ✨ Features

- Warm, editorial design with a serif display font
- Filterable menu (Breads / Pastries / Cakes) with prices
- Custom-cake price estimator — size, extra tiers, fondant and delivery
- Cake order form with flavour, collection date and message on the cake
- Opening-hours table and bakery FAQs (lead times, dietary options, delivery)
- Mobile menu and a layout that adapts from phone to desktop

## 🚀 Quick start

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Search for `Golden Crumb` to rename the bakery, then update the menu and prices.

Publish it free with **Settings → Pages → Deploy from a branch → `main` / root** in your fork, or use any static host.

## 🎨 Customising

- **Menu items:** copy a card and set `data-cat` to `bread`, `pastry` or `cake` so the filters keep working.
- **Estimator:** size prices are the `<option value="…">` amounts; extra tiers, fondant and delivery fees are in the script (`35`, `25`, `10`).
- **Colours:** the palette is in the `<style>` block — start with `#d97706` (amber) and `#fffaf2` (cream).
- **Orders:** the form is a front-end demo; connect it to your inbox and keep the lead-time and allergy notes.

## 📄 Licence

MIT — free for personal and commercial use. See [LICENSE](LICENSE).
