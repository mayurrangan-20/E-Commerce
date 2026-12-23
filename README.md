# ShopEase – E-Commerce Product Catalog

A responsive client-side e-commerce catalog built with Vite and vanilla JavaScript.

## Features
- Product catalog with search and category filters
- Product detail routes
- Add/remove items and update quantities
- Cart persistence using LocalStorage
- Responsive layout and lazy-loaded product images

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

The production build is generated in `dist/`.

## Deployment
Import the GitHub repository into Vercel. Use the Vite preset, build command `npm run build`, and output directory `dist`.

## Scope
This is a front-end capstone/demo. The cart is stored in the browser. Checkout is a demo alert only; there is no backend, user authentication, order database, or payment processing.
