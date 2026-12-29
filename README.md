# GX Auto storefront

Vue 3 + Vite storefront concept for GX AUTO. The page keeps the existing black, white and lime-green identity and adds product shopping for Vantrue dash cams and KQD floor mats.

## Run in VS Code

```bash
npm install
npm run dev
```

This project pins Vite 2 and its matching Vue plugin so it also works with older Node 14 installations. Node 18 or newer is recommended for new development.

The cart and checkout are currently front-end demo interactions. Replace `completeOrder()` in `src/App.vue` with a Stripe Checkout or Stripe Elements request when the server and Stripe keys are ready.

## Demo roles

- Customer sign-in opens order history and a saved shipping address editor.
- An email containing `admin` opens the store dashboard. The dashboard can add, edit, delete, price and update stock for products.
- Demo account and product data are stored in the browser with `localStorage`. Add a real authentication API and server-side authorization before production use.
