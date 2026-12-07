# Nexus - Modern E-Commerce Storefront

An Angular storefront demo: product catalogue, cart and wishlist drawers, English/Arabic switching, dark mode and a reactive-form checkout. Products come from the public [Fake Store API](https://fakestoreapi.com/); cart, wishlist and the mock session live in `localStorage`.

## What it does

The app covers a shopper's path from browsing to a simulated order:

- **Home** (`/`): hero plus the product grid
- **Shop** (`/shop`): the same grid on its own page, with a breadcrumb
- **Product detail** (`/product/:id`): one product, fetched by id
- **Checkout** (`/checkout`): reactive form with card-field validation and a simulated payment step

Unknown routes redirect to the home page.

The product grid filters by category (electronics, jewelery, men's and women's clothing) and by the navbar search box, then sorts by default order, price ascending, price descending or rating. Loading and empty states are handled, with a spinner while the API call is in flight.

Cart and wishlist are slide-in drawers. The cart keeps quantities and computed totals, persists to `localStorage` under `nexus_cart`, and drives the navbar badge. The wishlist does the same under `nexus_wishlist`. Toasts confirm add, remove and auth actions.

Sign-in is a mock: the login modal accepts any email and password, stores `nexus_token` and `nexus_user` in `localStorage`, and the navbar switches to the signed-in state. There is no server and no real authentication.

Two display toggles sit in the navbar: a light/dark theme switch that flips a `data-theme="dark"` attribute on the document element, and an English/Arabic language switch that swaps UI strings and sets `dir="rtl"` on the document for Arabic.

## Stack

| Layer | Version |
| --- | --- |
| Angular (standalone components, signals, zoneless change detection) | 21.2 |
| TypeScript | 5.9 |
| RxJS | 7.8 |
| Styling | SCSS with CSS custom properties, Boxicons 2.1.4, Outfit font |
| HTTP | `@angular/common/http` with `provideHttpClient()` |
| Tests | Angular unit-test builder (`@angular/build:unit-test`) with Vitest 4 and jsdom |
| Tooling | Angular CLI 21.2.9, Prettier 3.8, npm 11.6.2 |

## Features

- Standalone components and lazy-loaded routes via `loadComponent`
- Signals throughout: cart, wishlist, auth, theme, language and search state
- Computed signals for filtering, sorting, cart totals and item counts
- Persistence with `effect()` writing state to `localStorage`
- Debounced (300 ms) navbar search that feeds a shared search signal
- Reactive-form checkout with pattern validation for card number, expiry and CVV, a processing state and a success state
- Custom pipes (`translate`, `discount`) and a custom attribute directive (`appHighlight`)
- Toast notifications with auto-dismiss
- Unit specs for the app shell, navbar, hero, product card and product grid

## Run locally

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm start          # ng serve, http://localhost:4200
```

Other scripts:

```sh
npm run build      # production build into dist/
npm run watch      # development build in watch mode
npm test           # unit tests (Vitest)
```

The catalogue needs network access to `https://fakestoreapi.com/products`. If that request fails, the grid shows its empty state and the error is logged to the console.

## Structure

```
src/
  app/
    app.routes.ts            routes: '', shop, product/:id, checkout
    app.config.ts            zoneless change detection, router, HttpClient
    components/
      navbar/                links, search, cart badge, theme and language toggles
      hero/                  landing hero
      product-grid/          category filters, sorting, loading and empty states
      product-card/          single card with add-to-cart and wishlist
      cart-drawer/           line items, quantities, totals
      wishlist-drawer/       saved products
      login-modal/           mock sign-in form
      toast/                 transient notifications
    pages/
      home/ shop/ product-detail/ checkout/
    services/                cart, wishlist, product, auth, theme, translation, toast
    pipes/                   translate, discount
    directives/              highlight
    guards/                  checkout guard (demo, see notes)
  styles.scss                design tokens, light and dark themes
```

## Notes and limitations

- **Checkout is simulated.** Submitting a valid form waits two seconds and shows success; no payment is processed, no order is stored, and the cart is not cleared afterwards.
- **Auth is a mock.** Any credentials pass, and the token is a fixed placeholder string in `localStorage`. Nothing is verified server-side.
- `src/app/guards/checkout.guard.ts` contains a demo route guard that always denies access and shows an alert. It is not attached to any route in `app.routes.ts`.
- Catalogue data is the public Fake Store API, so product names, images and prices are not owned by this project and the app needs a connection.
- No live demo URL is recorded in this repository.
