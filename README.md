# CLOTHING-DARK

<p align="center">
  <strong>A modern, dark-themed fashion storefront dedicated to premium black clothing.</strong>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#roadmap">Roadmap</a>
</p>

---

## Overview

CLOTHING-DARK is a responsive React fashion store built around a simple idea: black is more than a color—it is a statement. The application includes a branded landing page, product catalog, persistent cart, Firebase authentication, customer profile management, order history, and a WhatsApp-based contact experience.

The project is a front-end store prototype and is currently configured for local development.

## Highlights

- Curated collection of 12 black clothing products
- Product filtering and sorting
- Detailed product quick-view experience
- Size selection and quantity controls
- Persistent shopping cart using `localStorage`
- Promotional discount codes
- Demo checkout with multiple payment choices
- Email/password and Google authentication with Firebase
- User profile and profile-image storage
- Order history and feedback management
- WhatsApp contact form and live map integration
- Responsive desktop and mobile navigation

## Features

### Shopping Experience

- Browse products across T-shirts, shirts, and sweatshirts
- Search and filter the collection
- Sort by price, rating, or name
- View product ratings, discounts, descriptions, and available sizes
- Add items to the cart and update quantities or sizes
- Calculate discounts and shipping automatically
- Apply promo codes such as `SAVE10`, `SAVE20`, `DARK30`, `FREESHIP`, and `WELCOME15`

### Account Experience

- Create an account with email and password
- Sign in with email/password or Google
- View and edit personal profile information
- Upload a profile image with Firebase Storage
- Save profile details to Firebase Firestore
- View locally saved order history
- Submit and view customer feedback

### Store Pages

| Route | Description |
| --- | --- |
| `/` | Branded landing page |
| `/shop` | Product catalog |
| `/cart` | Cart, promo codes, totals, and demo checkout |
| `/features` | Collection and service benefits |
| `/about` | Brand story and company values |
| `/contact` | Contact form, FAQ, map, and WhatsApp support |
| `/login` | Email/password and Google sign-in |
| `/signup` | Account registration |
| `/profile` | Authenticated profile, feedback, and order history |

## Tech Stack

| Area | Technology |
| --- | --- |
| UI | React 19 |
| Routing | React Router 7 |
| Build Tool | Vite 8 |
| Authentication | Firebase Authentication |
| Database | Firebase Firestore |
| File Storage | Firebase Storage |
| Client Persistence | Browser `localStorage` |
| Email | EmailJS |
| Styling | Custom responsive CSS |
| Contact | WhatsApp and Google Maps |

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A Firebase project for authentication, Firestore, and Storage
- Optional EmailJS account for welcome emails

### Installation

```powershell
git clone https://github.com/KMDPriyashan/Clothing-Dark.git
cd Clothing-Dark\Front-end
npm install
npm run dev
```

Open the local address printed by Vite, typically:

```text
http://localhost:5173
```

### Firebase Configuration

Update the Firebase configuration in:

```text
Front-end\src\config\firebase.js
```

Enable the following in your Firebase project:

1. Authentication providers:
   - Email/Password
   - Google
2. Firestore Database
3. Firebase Storage

Configure your Firebase project security rules before deploying the application. Firebase API values used by the browser are project configuration values, but production access must still be restricted with authentication and secure database/storage rules.

### EmailJS Configuration

Optional welcome-email settings are stored in:

```text
Front-end\src\services\emailService.js
```

Replace the placeholder values with your EmailJS public key, service ID, and template ID. If EmailJS is not configured, account creation continues without blocking the user.

### Available Commands

Run commands from the `Front-end` directory.

```powershell
npm run dev      # Start the Vite development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

## Project Structure

```text
Clothing-Dark/
├── Front-end/
│   ├── public/
│   ├── src/
│   │   ├── assets/          # Local brand and product imagery
│   │   ├── components/      # Navigation and shared UI
│   │   ├── components_CSS/
│   │   ├── config/          # Firebase initialization
│   │   ├── contexts/        # Authentication state provider
│   │   ├── pages/           # Route-level application views
│   │   ├── pages_CSS/
│   │   ├── services/        # EmailJS integration
│   │   ├── App.jsx
│   │   └── index.js
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## Data and Demo Behavior

- Shopping cart items are stored in `localStorage` under `cart`.
- Confirmed demo orders are stored in `localStorage` under `orders`.
- Checkout currently simulates payment selection and order confirmation.
- No payment gateway or real monetary transaction is connected.
- Profile details and feedback use Firebase Firestore.
- Profile images use Firebase Storage.
- The contact form opens a preformatted WhatsApp conversation.

> For a production launch, replace demo checkout behavior with a secure payment provider and move checkout/order data to server-side or Firebase workflows.

## Production Notes

Before deploying:

- Add secure Firebase Authentication settings and authorized domains
- Add least-privilege Firestore and Storage security rules
- Remove or rotate any development credentials that are no longer used
- Integrate a real payment gateway
- Replace placeholder contact, address, social, and shipping claims with verified business information
- Replace static/local product data with a managed catalog API or database
- Add automated tests and CI/CD
- Configure a SPA rewrite for the hosting platform

## Roadmap

- [ ] Add real payment provider integration
- [ ] Move catalog and orders to Firestore
- [ ] Add product search improvements
- [ ] Add customer order tracking
- [ ] Add administrator catalog management
- [ ] Add environment-variable configuration
- [ ] Add automated unit and end-to-end tests
- [ ] Improve accessibility and Lighthouse scores
- [ ] Deploy a production-ready build

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Make and test your changes
4. Run `npm run lint` and `npm run build`
5. Open a pull request

## Author

Created and maintained by [KMDPriyashan](https://github.com/KMDPriyashan).

## License

No license has been added to this repository yet. All rights remain with the author until a license is selected.
