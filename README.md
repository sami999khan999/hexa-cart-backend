<div align="center">

# HexaCart API

**The backend of HexaCart, a full-stack shop: products, orders, payments and the admin's numbers.**

An Express API in TypeScript on MongoDB. It stores products with uploaded images, takes orders, creates Stripe payment intents, manages coupons, and works out the dashboard's statistics, cached in memory.

![Node.js](https://img.shields.io/badge/Node.js-Express-1a1b26?style=for-the-badge&logo=express&logoColor=c0caf5&labelColor=292e42) ![TypeScript](https://img.shields.io/badge/TypeScript-5-1a1b26?style=for-the-badge&logo=typescript&logoColor=6b8fe0&labelColor=292e42) ![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-1a1b26?style=for-the-badge&logo=mongodb&logoColor=9ece6a&labelColor=292e42) ![Stripe](https://img.shields.io/badge/Stripe-intents-1a1b26?style=for-the-badge&logo=stripe&logoColor=bb9af7&labelColor=292e42)

<sub>Part of **HexaCart** &nbsp;·&nbsp; [frontend](https://github.com/sami999khan999/hexa-cart-frontend) &nbsp;·&nbsp; **backend** (this repo)</sub>

[**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">Five routers under <code>/api/v1</code>.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Users</b><br><sub><code>/user</code>: sign-up from Firebase, and the user list for admins.</sub></td>
    <td width="33%" align="center" valign="top"><b>Products</b><br><sub><code>/product</code>: create with an image (Multer), latest, categories, search with filters and pages.</sub></td>
    <td width="33%" align="center" valign="top"><b>Orders</b><br><sub><code>/order</code>: place one, list yours or all, process and delete.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Payments</b><br><sub><code>/payment</code>: Stripe payment intents, and coupons to create, apply and delete.</sub></td>
    <td align="center" valign="top"><b>Dashboard</b><br><sub><code>/dashboard</code>: stats plus the pie, bar and line charts' data.</sub></td>
    <td align="center" valign="top"><b>Cached</b><br><sub>Products and stats kept in node-cache, cleared whenever the data they come from changes.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">Build the TypeScript, then start the server.</p>

> [!NOTE]
> Needs Node 18+, a MongoDB database and a Stripe secret key. Admin routes take the user's id as <code>?id=</code>.

```sh
git clone https://github.com/sami999khan999/hexa-cart-backend.git
cd hexa-cart-backend
npm install
npm run build && npm start
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Configuration</h3>
<p align="center">Everything it reads from <code>.env</code>.</p>

```sh
PORT=4000                                   # where it listens
MONGO_URI=mongodb://localhost/hexacart      # the database
STRIPE_KEY=sk_…                             # Stripe's secret key
PRODUCT_PER_PAGE=8                          # search results per page
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The commands, and where things are.</p>

```sh
npm run watch    # tsc in watch mode
npm run dev      # nodemon on dist/app.js
npm run build    # tsc into dist/
npm start        # node dist/app.js
```

```
src/app.ts           Express, CORS, Morgan, the cache, the routers
src/routes/          user, products, order, payment, stats
src/controllers/     what each route does
src/models/          the Mongoose schemas
src/middlewares/     errors, admin check, uploads
uploads/             product images
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">HexaCart API</h3>
<p align="center"><a href="#hexacart-api">Back to top</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/hexa-cart-frontend">The frontend</a> &nbsp;·&nbsp; <a href="https://hexacart-client.vercel.app/">Live demo</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a> &nbsp;·&nbsp; ISC licence</sub></p>
