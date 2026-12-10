# Meal Lens Friends｜餐盤筆記

餐盤筆記用來記錄每天吃過的餐點。可以上傳照片或輸入文字，再依日期回顧餐點和熱量、蛋白質、脂肪等營養估算。

Private source archive for the Cloudflare Worker serving Meal Lens Friends.

- Production URL: https://meal-lens-friends.price-island-tw-1103.workers.dev/
- Entry point: [worker.js](./worker.js)
- Source was copied from the active Cloudflare Quick Edit editor on 2026-12-08 (Asia/Taipei).
- This repository does not deploy or change the Cloudflare Worker.

## Required Cloudflare configuration

Configure these values in the Worker environment. Do not commit their values here.

- Secret: `GEMINI_API_KEY`
- Secret: `MEAL_LENS_AUTH_SECRET` (use a randomly generated value of at least 32 characters)
- Secret: `MEAL_LENS_INVITE_CODE`
- Variable: `GOOGLE_CLIENT_ID`
- Binding: `INVITE_RATE_LIMITER` (rate limiter)

The Worker source expects Google OAuth and Google Drive app data access to be configured for the same application. Review all bindings and authentication settings before any future deployment.

## Deployment and checks

No deployment configuration or lint command is included in this source archive. Before deploying, inspect the current Cloudflare bindings and OAuth configuration, set up a local Wrangler project, and run an applicable lint check before publishing. Keep all secret values in Cloudflare's secret storage.
