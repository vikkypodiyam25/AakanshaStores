# UX and security notes

## Admin route and login

The owner workspace route is `/AakanshaGarmentsCNTRL`. It uses the Express login endpoint, an HTTP-only JWT cookie, and a 12-hour session. The browser does not store the password or JWT. The API throttles repeated sign-in attempts. To create the first owner, set `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `MONGODB_URI`, and a long random `JWT_SECRET` on the server before starting it. The UI checks `/api/auth/me` on return and reports API connection errors inline.

Google OAuth and staff accounts are not enabled in this build. They require a Google OAuth client ID and a role/allowlist model. Do not enable Google login by trusting an email or an unverified browser token. Add the provider credentials server-side and verify token audience, issuer, expiry, and verified email before granting a role.

## Pagination and reporting

Public product and protected admin product APIs accept `page` and `limit`; the server caps `limit` at 50 and returns `items`, `total`, and `hasMore`. Public product cards render up to 50 at a time and use an intersection sentinel near item 30 to reveal the next chunk. Admin inventory reports are based on current products. Sales and revenue are intentionally marked unavailable until order persistence and checkout exist.

## Encryption

Use HTTPS at the production hosting layer for data in transit. Passwords are hashed with bcrypt and cannot be decrypted. The JWT is signed for integrity and stored in an HTTP-only cookie; it is not encrypted. Do not add custom URL “encryption”: URL paths are identifiers and hiding them does not provide access control. Vite frontend code is delivered to the browser and cannot be kept secret with code obfuscation. Keep secrets in backend environment variables, enforce authorization on every protected endpoint, and never put secrets in `VITE_*` values.

## Monitoring and access controls

This build does not profile customer or staff behavior, nor does it automatically block accounts based on an AI guess. There are no staff accounts or order actions in the current database model. A production monitoring feature should log only necessary admin actions, explain each alert, require a human admin to suspend an account or capability, and retain an audit trail of who suspended or restored it.

## Redis

The backend has optional Redis caching for public product reads. Set `REDIS_URL` on the server to activate it. Responses cache for 60 seconds, product mutations advance the cache version, and the API continues without cache if Redis cannot connect. Keep the URL server-side only. Admin data and authentication responses are not cached.

## UX states

- Admin sign-in disables the submit button during the request and shows a spinner; server errors appear beside the form.
- Offline state is announced at the top of the storefront.
- Empty product search offers recovery actions.
- Mobile admin product tables become stacked cards.
- Inventory reports offer a CSV export of the currently saved browser inventory.
- Order, revenue, and account reports need the not-yet-connected database modules before they can show real data.
