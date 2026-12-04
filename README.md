# Umoja Online Event Management System

A responsive front-end prototype for **Umoja Events**, built with plain HTML, CSS and JavaScript. It demonstrates event discovery, user registration/login, event booking, payment-status tracking, administrator verification, FAQs and the Umoja chatbot.

## Run locally

No build tools or dependencies are required.

1. Download and extract the project folder.
2. Open `index.html` in a modern browser.
3. For best results, run it through a local static server (for example VS Code Live Server).

## Demo administrator

- **Email:** `admin@umoja.demo`
- **Password:** `admin123`

For participant testing, create a new account using the Create account button. Select **Event participant** as the account type.

> This is an academic prototype. Authentication and records are stored in the browser's `localStorage`. The demo administrator credentials are intentionally visible and are not secure. Do not use real personal information or payment references.

## Main functionality

### Public visitor
- Responsive landing page and event catalogue.
- Search by event name, venue or description.
- Filter by Community, Music, Learning and Wellness.
- Event details include date, time, venue and price.
- FAQ modal available from the navigation, footer and help links.
- Umoja chatbot with common answers about events, booking, payments and verification.

### Participant account
- Create an account and log in.
- Book an event while signed in.
- Submit participant name, email, payment method and optional payment reference.
- View personal bookings and their payment/verification status.
- Bookings start as **Pending verification**. A payment reference is treated as submitted evidence, not proof of payment.

### Administrator
- Log in using the demo administrator account.
- View all bookings with the participant's name, email, event, amount, payment reference, payment status and booking status.
- Review the submitted payment externally.
- Select **Verify & mark paid** only after confirming the real payment. This updates the record to **Paid** and **Verified**.
- View summary counts for total, pending, paid and verified bookings.

## Files

- `index.html` — page structure, forms, modals, dashboard sections and chatbot.
- `styles.css` — responsive layout, colours, typography and component styling.
- `app.js` — event data, local authentication, booking workflow, admin verification, FAQ/chatbot responses and local storage.

## Technology

- HTML5
- CSS3 (Grid, Flexbox and responsive media queries)
- Vanilla JavaScript (ES6)
- Browser `localStorage` for prototype persistence

## Important production upgrade

This prototype is interactive but is **not production-secure**. Browser storage is not a trusted database and client-side role checks can be bypassed. Before real deployment:

1. Add a backend (for example PHP + MySQL, Node.js + PostgreSQL, or Supabase).
2. Store password hashes on the server; never store plaintext passwords.
3. Enforce role-based permissions and booking ownership on the server.
4. Store bookings and payment-verification audit logs in the database.
5. Integrate a payment provider (such as a properly configured M-Pesa Daraja integration) and verify payment callbacks server-to-server. Never mark a payment paid based only on a user-entered reference.
6. Add server-side validation, CSRF protection, rate limiting, secure sessions, HTTPS, privacy notices and backups.
7. Add email/SMS booking confirmations and admin notifications.

## Suggested academic project description

Umoja Online Event Management System is a web-based platform prototype intended to simplify event discovery, participant registration and booking administration. It provides event listings, user authentication screens, booking submission, payment-status tracking, an administrator verification dashboard, frequently asked questions and a rule-based chatbot. The project demonstrates how HTML, CSS and JavaScript can be combined to build a responsive and interactive user interface for an event-management workflow.
