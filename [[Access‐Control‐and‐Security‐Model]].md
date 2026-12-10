# Access Control and Security Model

## Overview
**DLingua** enforces authentication, plan entitlements, device limits, and data privacy on the server and in Postgres rather than trusting browser state. Privileged operations run exclusively inside server functions and server-only modules (`src/lib/*.server.ts`), while row-level security (RLS) restricts personal records to their owner and blocks direct client writes to protected system tables.

## Authentication and Session Flow
Learners can sign up or sign in using email and password or a Google account, with password reset and account deletion routes available. A global client middleware registered in `src/start.ts` attaches the learner's session token to server-function calls. On protected calls, the server verifies the token and executes database queries using a client scoped to that learner so RLS rules apply.

## Access Decision Matrix
The Postgres function `get_my_access()` serves as the single source of truth for access evaluation, checking verified email status, trial window, subscription state, and admin or beta-tester flags. The 7-day trial starts upon email verification to prevent repeated trials from unverified addresses, and canceled subscriptions remain valid through the end of the current billing period.

| Learner State | App Access | Pro Features |
| :--- | :--- | :--- |
| **Visitor (not signed in)** | No | No |
| **Signed in, email unverified** | No | No |
| **Verified email, within 7-day trial** | Yes | Yes |
| **Basic subscription (monthly or yearly)** | Yes | No |
| **Pro subscription (monthly or yearly)** | Yes | Yes |
| **Admin or beta tester** | Yes | Yes |

## Security Controls
* **Row-level security & role isolation:** RLS is enabled on all tables. Roles are stored in `user_roles` separately from `profiles` and checked via a `SECURITY DEFINER` function (`has_role`) so learners cannot self-escalate privileges.
* **Server-only secrets & privileged writes:** API keys, webhook secrets, and privileged database clients never ship to browser bundles; writes to shared content, roles, subscriptions, devices, and usage counters are restricted to server-side code.
* **Input validation & webhook verification:** Every server function validates inputs (including length and value bounds), and the public Stripe webhook endpoint (`/api/public/payments/webhook`) verifies Stripe signatures before processing events.
* **Device limits & live voice handling:** Accounts are capped at **3 registered devices** (**5** for admins) on the server. Spoken practice is processed live without permanent voice recording storage, as reflected in the iOS microphone privacy notice.

## Related Topics
* [[DLingua-System-Architecture]]
* [[Subscribing-and-Managing-Plans]]
* [[Data-Model-and-Technical-Debt]]
```[cite: 9, 15, 16, 17, 18]

---