# Amazon Clone

An online store front end with sign-in, a shopping basket, and a Stripe test checkout, built with React and Firebase.

> Learning project for practising authentication and payments. Not affiliated with or endorsed by Amazon. Stripe runs in test mode, so do not enter real card details.

## Features

- Product listing and shopping basket
- Email and password sign-up and sign-in with Firebase Authentication
- Checkout form with Stripe Elements in test mode
- Order history stored per user in Cloud Firestore
- Payment intent endpoint built with Express on Firebase Cloud Functions

## Tech stack

React 19, React Router, Context API, Firebase (Authentication, Firestore, Cloud Functions), Express, Stripe

## Run locally

Requires Node.js 22 and, for checkout, the [Firebase CLI](https://firebase.google.com/docs/cli).

```bash
git clone https://github.com/AbdElRahman-7/Amazon-Clone.git
cd Amazon-Clone
npm install --legacy-peer-deps
npm start
```

`--legacy-peer-deps` is needed because `react-currency-format` does not list React 19 as a supported version.

Checkout also needs the local payment function. Set `STRIPE_SECRET_KEY` to your own Stripe **test** key in the functions environment, then run:

```bash
cd functions
npm install
npm run serve
```

Never commit the Stripe secret key.

## Project structure

```text
src/
  components/   Pages and UI: home, checkout, payment, orders, login
  context/      Global state and basket reducer
  firebase.js   Firebase client setup
functions/
  index.js      Express API that creates Stripe payment intents
```

## Current limitations

- The payment total is sent by the browser. A real store must calculate it on the server.
- The payment API address points to the local Firebase emulator.
