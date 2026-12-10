# Flipkart Demo — E-commerce Landing Page

**A responsive, Flipkart-inspired shopping landing page built with HTML5, CSS3, Bootstrap 5 and vanilla JavaScript.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> This is a **front-end practice / demo project** recreating the look of an e-commerce home page. It is not affiliated with Flipkart, and there is no backend, cart or checkout.

## Overview

A single static page that showcases common e-commerce UI patterns: a promotional banner carousel, a product grid, a customer review form and a dark / light theme switch. It is a compact example of combining Bootstrap components with custom CSS and DOM scripting.

## Features

- **Responsive navigation** with a mobile menu that opens and closes via JavaScript
- **Hero carousel** (Bootstrap) with sale and offer banners and captions
- **Featured products grid:** 12 product cards (earbuds, watches, perfumes, shoes, accessories) built with Bootstrap cards
- **Customer reviews:** a form that adds a review card with product name, comment and star rating to the page instantly (client-side only, not saved)
- **Dark / light mode** toggle using Bootstrap 5.3's `data-bs-theme` attribute
- Custom media queries for phones, tablets and large screens
- Font Awesome 6 icons

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3, Bootstrap 5.3 (local copy plus CDN), Font Awesome 6.4 |
| Behaviour | Vanilla JavaScript (DOM events), Bootstrap JS + Popper |

## Project Structure

```
Flipkart-Demo/
├── index.html              # The whole page: nav, carousel, products, reviews, footer
├── assets/
│   ├── css/
│   │   ├── styles.css      # Custom styles and responsive breakpoints
│   │   └── bootstrap.min.css
│   └── images/             # Banners, logo and products/ images
└── js/
    ├── scripts.js          # Mobile menu, review form, theme toggle
    ├── bootstrap.min.js
    └── popper.min.js
```

## Getting Started

No build step or dependencies are needed.

```bash
git clone https://github.com/sulthanularief148/Flipkart-Demo.git
cd Flipkart-Demo
```

Then open `index.html` in a browser, or serve the folder locally, for example:

```bash
npx serve .
# or
python3 -m http.server 8000
```

An internet connection is needed for the CDN-hosted Bootstrap and Font Awesome files.

## Deployment

As a plain static site it can be hosted on GitHub Pages, Netlify or Vercel by publishing the repository root.

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
