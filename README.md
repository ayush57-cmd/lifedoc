# LifeDoc — Neon Multi-Page Next.js Starter

A dark neon multi-page website built with **Next.js (App Router)**, **Tailwind CSS**, **Razorpay Checkout**, and **Web3Forms Contact Us**.

## Quick Start

1. Install dependencies:
   ```bash
   npm install
   ```

2. Rename `.env.example` to `.env.local` and paste your keys:
   - `NEXT_PUBLIC_RAZORPAY_KEY_ID` & `RAZORPAY_KEY_SECRET` from Razorpay Dashboard (Test Mode)
   - `NEXT_PUBLIC_WEB3FORMS_KEY` from Web3Forms

3. Start the local server:
   ```bash
   npm run dev
   ```

4. Deploy directly to Vercel:
   ```bash
   npx vercel
   ```
   (Remember to add your 3 environment variables in Vercel Project Settings -> Environment Variables.)
