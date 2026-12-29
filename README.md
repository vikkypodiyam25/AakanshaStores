# Aakansha Garment's

A responsive clothing shop and owner dashboard, built as a quick-start project for Aakansha Garment's in Geedam.

## Run it

1. Install Node.js 18 or newer and MongoDB Community Server.
2. In the project folder run `npm install`.
3. Copy `.env.example` to `.env`, then set a private `JWT_SECRET`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD`. Set `VITE_API_URL` for the frontend API origin.
4. Start MongoDB locally.
5. In one terminal run `npm run server`.
6. In another terminal run `npm run dev` and open the URL Vite prints (usually `http://localhost:5173`).

The storefront's initial collection is labeled starter content. Product edits and leave requests in the current UI still persist in browser storage; they are not yet wired to MongoDB. The API includes paginated public/admin product reads, an optional Redis cache for public products, a real owner login/session endpoint, sign-in throttling, and an inventory report endpoint. Google OAuth, staff roles, behavior/audit monitoring, cloud image uploads, orders, checkout, payments, and customer accounts need additional configuration or implementation.

## First admin account

The API creates the first admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD` the first time it connects to MongoDB. The owner UI is at `/AakanshaGarmentsCNTRL`; it authenticates through `/api/auth/login` and restores the HTTP-only cookie session through `/api/auth/me`. Do not use the example credentials for a public site.

## Image storage

The browser form currently stores a small image locally so an owner can try adding a product right away. For a real multi-device shop, configure Cloudinary on the backend and save image URLs to MongoDB. Avoid putting Cloudinary secrets in `VITE_*` variables.

## Deployment notes

Build the frontend with `npm run build`. Host the Vite `dist` directory and the Express API separately, use MongoDB Atlas for the database, and set `CLIENT_URL` to the deployed frontend origin. Add Cloudinary credentials and payment credentials only in server-side environment settings. Razorpay checkout and payment signature verification must be implemented and verified before accepting online payments.

Read [UX_SECURITY.md](./UX_SECURITY.md) for authentication, encryption, reporting, monitoring, and Redis status.
