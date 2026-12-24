# Faceless-smm

## Deployment checklist
1. Provision PostgreSQL and copy its connection URL into Render's `DATABASE_URL` secret.
2. Set a unique `SESSION_SECRET`, `ADMIN_EMAIL`, and strong `ADMIN_PASSWORD` (12+ characters).
3. Deploy as a Render Node web service using `npm install` and `npm start`.
4. Confirm `/health` reports the database as connected.
5. Sign in with the bootstrap admin credentials, create only services you can actually fulfill, and test with a controlled low-value order before launch.
