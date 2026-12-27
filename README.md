# Paradise Nursery Shopping Application

**Project name:** Paradise Nursery (e-plantShopping)

Paradise Nursery is an online plant shop built with React and Redux Toolkit.
Shoppers can browse houseplants by category, add them to a cart, and manage
the cart with totals that update as they go.

## Features

- Landing page with the company name, an About Us section and a "Get Started" button
- Product listing with 5 categories of 6 plants, each with a thumbnail, name, description and price
- "Add to Cart" buttons that are disabled once a plant is in the cart
- Navigation bar on the product and cart pages with Home, Plants and Cart links
- Cart icon showing the total number of items
- Cart page with unit prices, per-plant totals and the total cart amount
- Buttons to increase, decrease or delete items, continue shopping, and check out ("Coming Soon")

## Tech stack

React, Redux Toolkit, React Redux, Vite

## Run locally

```bash
npm install
npm run dev
```

## Deploy to GitHub Pages

```bash
npm run deploy
```

The `base` path in `vite.config.js` must match the GitHub repository name.
