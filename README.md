# ecpi-ecom

A small e-commerce front end in Angular 17 (standalone components) and Angular Material. It pulls its catalogue from the public [Fake Store API](https://fakestoreapi.com).

## Features

- Landing page, product list and product cards
- Browse products by category (`/category/:id`)
- Users page
- 404 page for unknown routes

## Structure

```
src/app/
├── core/
│   ├── models/       # Product model
│   └── services/     # ProductService (HttpClient → Fake Store API)
└── pages/            # landing, products, categories, users, 404
```

## Run it

```bash
npm install
npm start          # http://localhost:4200
npm run build      # production build in dist/
```

Requires Node.js 18 or later.
