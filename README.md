# Elegant Context

A small clothing store built with React, where you can add products to a shopping cart and change their quantities. Cart state is shared across components with the Context API.

## Features

- Browse 6 clothing products with images, prices and descriptions
- Add products to the cart
- Increase or decrease item quantities
- Remove an item by reducing its quantity to zero
- See the total price update instantly
- View the cart in a dialog rendered through a portal

## Products

| Product                          | Price   |
|----------------------------------|---------|
| Majestic Vintage Mocha Overcoat  | $129.99 |
| Enchanting Blush Dream Gown      | $189.99 |
| Vintage Sunshine Rain Jacket     | $49.99  |
| Classic Merlot Business Suit     | $249.99 |
| Ethereal Moonlight Evening Dress | $159.99 |
| Pioneer Rugged Denim Jacket      | $79.99  |

## Tech Stack

- React
- Vite
- CSS
- Google Fonts (Quicksand, Merriweather)

## Getting Started

You need [Node.js](https://nodejs.org/) and npm installed.

```bash
git clone <your-repository-url>
cd <your-project-folder>
npm install
npm run dev
```

Then open the local URL shown in your terminal (usually `http://localhost:5173`).

## Project Structure

```
├── index.html
└── src/
    ├── main.jsx                        # React entry point
    ├── App.jsx                         # Page layout and product list
    ├── dummy-products.js               # Product data
    ├── index.css                       # Styles and animations
    ├── assets/                         # Product images
    ├── store/
    │   └── shopping-cart-context.jsx   # Cart context and provider
    └── components/
        ├── Header.jsx                  # Logo and cart button
        ├── Shop.jsx                    # Product grid
        ├── Product.jsx                 # Product card
        ├── CartModal.jsx               # Cart dialog
        └── Cart.jsx                    # Cart items and total
```

## Concepts Used

- **Context API (`createContext`, `useContext`):** shares the cart without passing props through every level.
- **`useState`:** stores the cart items, updated immutably.
- **`forwardRef` and `useImperativeHandle`:** let the header open the cart dialog.
- **`createPortal`:** renders the dialog into `#modal`.

## Limitations

- The cart is cleared when the page reloads.
- The **Checkout** button only closes the dialog for now.