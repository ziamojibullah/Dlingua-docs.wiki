# Subscribing and Managing Plans

## Overview
This task explains how learners compare **Basic** and **Pro** subscription plans, complete an embedded Stripe checkout, and manage or cancel a subscription in **DLingua**.

## Prerequisites
* A signed-in DLingua account to start checkout or open the billing portal (`/pricing` is publicly viewable, but checkout and portal actions require signing in).
* Note that an active **7-day trial** begins after email verification and already includes full access and Pro features until the trial period ends.

## Step-by-Step Instructions

1. **Open the Pricing page and choose a plan**
   * Navigate to `/pricing` and review the available **Basic** and **Pro** tiers (monthly or yearly billing):

| Plan | Monthly | Yearly | Price Keys |
| :--- | :--- | :--- | :--- |
| **Basic** | €3 | €28.50 | `basic_monthly`, `basic_yearly` |
| **Pro** | €4.50 | €44.85 | `pro_monthly`, `pro_yearly` |

2. **Start embedded checkout**
   * Select your preferred plan and billing cycle while signed in.
   * *Result:* The app calls `createCheckoutSession` with the chosen price key. On the server (`stripe.server.ts`), DLingua resolves the Stripe price by lookup key, finds or creates the Stripe customer tied to your learner ID, and returns a client secret so you can complete payment inside the embedded Stripe checkout on the page.

3. **Wait for webhook confirmation and access update**
   * Complete payment in the embedded checkout form.
   * *Result:* Stripe sends subscription events to `/api/public/payments/webhook?env=sandbox|live`. After verifying the Stripe signature header against the environment's webhook secret, the server upserts your record in the `subscriptions` table (status, price key, period dates, cancel flag) using the learner ID passed in subscription metadata. On subsequent requests, `get_my_access()` reads that updated subscription state. (When running in sandbox mode, an on-screen banner indicates the sandbox environment.)

4. **Manage or cancel your subscription in the billing portal**
   * Return to `/pricing` and open the billing portal action.
   * *Result:* The app calls `createPortalSession` for your learner account and opens the Stripe billing portal, where you can update billing details or cancel your subscription. If canceled, your subscription continues to count toward access through the end of the current paid period.

## Related Topics
* [[Access-Control-and-Security-Model]]
* [[Deploying-and-Operating-the-App]]
* [[Server-Functions-and-API-Reference]]
```[cite: 7, 9, 11, 17, 18]

---