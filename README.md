# StockSmart

StockSmart is an AI-assisted storefront and inventory management app for small businesses. It combines a customer-facing product catalog and checkout with an admin portal for managing day-to-day operations.

## Features

- Browse and search products, manage a shopping cart, and submit orders.
- Track products, stock levels, orders, subscribers, and sales analytics.
- Get AI-generated business insights, growth ideas, and chat assistance.
- Use a voice assistant for hands-free interaction.
- Install the storefront as a progressive web app (PWA).

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Express, MongoDB (Mongoose), and the Google Gemini API.

## Getting started

**Prerequisites:** Node.js and npm, a MongoDB database, and a Gemini API key.

1. Install dependencies:

   ```sh
   npm install
   ```

2. Create a local environment file and set the values:

   ```sh
   cp .env.example .env
   ```

   Set `MONGODB_URI` to your MongoDB connection string, `ADMIN_SECRET` to a private value, and `GEMINI_API_KEY` to your Gemini API key. Keep `.env` private and do not commit it.

3. Start the Express API:

   ```sh
   npm run dev
   ```

   The API listens on port `3000` by default. In another terminal, build the frontend with:

   ```sh
   npm run build
   ```

   The production frontend is generated in `dist/`.

## Deployment

The repository includes Vercel configuration for the API and static frontend. Deploy the project to Vercel and add `MONGODB_URI`, `ADMIN_SECRET`, and `GEMINI_API_KEY` as project environment variables. Make sure your MongoDB deployment allows connections from the hosting environment.
