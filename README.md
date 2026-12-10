# Lumière Beauty — Front-end E-commerce Website

A responsive multi-page beauty store demo built with **HTML, CSS and vanilla JavaScript**. No Node.js, Express.js, MongoDB or other backend technologies are used.

## Pages
- `index.html` — Home
- `shop.html` — Shop all products, search, category filter and sorting
- `categories.html` — Separate category landing page
- `about.html` — Our story
- `contact.html` — Contact form demo
- `login.html` / `register.html` — Browser-only demo account flow
- `cart.html` — Shopping bag with quantity controls and remove action
- `checkout.html` — Demo checkout
- `order-success.html` — Demo order confirmation

## Run in VS Code
1. Extract the ZIP.
2. Open the `Lumiere-Beauty-Final` folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the **Live Server** extension and click **Go Live**.

## Features
- Responsive blush-pink luxury beauty design
- Separate pages for Home, Shop, Categories, Our Story and Contact
- Product search, category filtering and sorting
- Add to cart, quantity updates, remove item and subtotal
- Wishlist toggle
- Demo register/login
- Cart and demo account data saved in browser `localStorage`
- Demo checkout and order confirmation

## Important limitations
This is a **front-end portfolio demonstration**, not a production e-commerce system. `localStorage` is browser-specific and is not secure authentication or a shared database. Passwords are stored locally for demonstration only; do not use real or reused passwords. Checkout does not collect payment, submit an actual order, or connect to a delivery service. Product information is sample data. Product photos and Google Fonts are loaded from external services, so an internet connection is needed for those assets.

For a real online store, a secure backend, database, authentication system and payment gateway would be required.


## Colour theme — Baby Pink & Rose
All colours live as CSS variables at the top of `style.css`.

| Role | Colour |
|---|---|
| Main background | `#FFF0F5` |
| Secondary background | `#FCE4EC` |
| Navigation text / buttons | `#754653` |
| Button hover | `#633946` |
| Accent (rose pink) | `#D87996` |
| Main text | `#35272D` |
| Borders | `#F0C9D6` |
| Footer background | `#FFF8FA` |
