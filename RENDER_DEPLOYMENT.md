# PharmaGrid — Render deployment checklist

This repository contains `frontend/` (Vite/React) and `backend/` (Spring Boot).

## 1. Deploy PostgreSQL
1. In Render, create a new PostgreSQL database.
2. Copy its **Internal Database URL** details (host, database, user, password, port).
3. Keep these values private.

## 2. Deploy the backend
1. Create a new **Web Service** from this repository.
2. Select the branch containing this code.
3. Set **Root Directory** to `backend`.
4. Choose **Docker** runtime (uses `backend/Dockerfile`).
5. Add environment variables:
   - `SPRING_DATASOURCE_URL` = `jdbc:postgresql://<INTERNAL_HOST>:5432/<DATABASE_NAME>`
   - `SPRING_DATASOURCE_USERNAME` = database user
   - `SPRING_DATASOURCE_PASSWORD` = database password
   - `APP_JWT_SECRET` = a new random secret of at least 32 UTF-8 bytes
   - `CORS_ALLOWED_ORIGINS` = the deployed frontend origin, e.g. `https://your-site.onrender.com`
   - `APP_OTP_EXPOSE_CODE` = `false`
6. Deploy and copy the backend service URL.

## 3. Deploy the frontend
1. Create a **Static Site** from the same repository and branch.
2. Set **Root Directory** to `frontend`.
3. Build command: `npm ci && npm run build`
4. Publish directory: `dist`
5. Add build-time environment variable:
   - `VITE_API_BASE_URL` = backend service URL, e.g. `https://your-api.onrender.com`
6. Deploy and copy the frontend URL.

## 4. Finish CORS
1. Return to backend environment variables.
2. Set `CORS_ALLOWED_ORIGINS` to the exact frontend origin (scheme + hostname, no trailing slash).
3. Redeploy the backend.

## Important production notes
- This code's OTP controller currently generates and stores OTPs but does not send an SMS. A real SMS provider (e.g. MSG91) must be integrated before production OTP login is usable.
- OTP is not returned in the response unless `APP_OTP_EXPOSE_CODE=true`; do not enable that setting in production.
- Public signup now always creates a PATIENT. Pharmacy onboarding/approval needs a trusted workflow.
- The old `/api/auth/token` endpoint was removed because it could mint a token from a caller-supplied user ID.
- The frontend's demo-user shortcut is not production authentication and must not be used for real accounts.
- Review and secure every write endpoint and ownership check before handling real patient data.
- Never commit `.env`, database credentials, JWT secrets, or SMS provider keys.
