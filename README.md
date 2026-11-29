# ZEVRN Store — deploy-ready ecommerce starter

A responsive ZEVRN streetwear store with product catalogue, search/filter/sort, product details, cart, customer registration/login, COD checkout, order history/tracking, and a protected admin dashboard for product and order management.

## Run locally
1. Install Node.js 20+.
2. Copy `.env.example` to `.env` and set a long `JWT_SECRET` plus a strong `ADMIN_PASSWORD`.
3. Run `npm install` then `npm start`.
4. Open http://localhost:3000

The database and uploaded product images are stored under `DATA_DIR` (default `./data`). The app seeds sample products on first start.

## Deploy to Render
1. Push this folder to a new GitHub repository.
2. In Render choose **New > Blueprint** and select the repository. `render.yaml` creates a Node web service and a persistent disk at `/var/data`.
3. Set `ADMIN_PASSWORD` in Render's environment settings before first login. Keep it private.
4. Deploy. Visit `/admin.html` and sign in using `ADMIN_EMAIL` / `ADMIN_PASSWORD`.

**Important:** Render persistent disks require a paid service plan. Do not remove the disk if you want orders, products and uploaded images to survive deploys/restarts. For a free ephemeral instance, data can be lost on restart/redeploy.

## Admin
- URL: `/admin.html`
- Email: `ADMIN_EMAIL` (default `admin@zevrn.in`)
- Password: set `ADMIN_PASSWORD` in environment variables. There is no public admin signup.
- Change the admin password by updating `ADMIN_PASSWORD` and restarting; create a new admin login token after restart.

## Features and notes
- Payment method is Cash on Delivery only.
- Checkout validates product prices and stock on the server.
- Passwords are hashed with bcrypt; admin routes require an admin role.
- Order status can be updated from admin. Customer can see their own orders.
- Product image upload accepts common image formats, up to 5 MB.
- This project does not include a courier/shipping carrier integration, automatic email/SMS/WhatsApp notifications, or online payments. Add those integrations separately if needed.
