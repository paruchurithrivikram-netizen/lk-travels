# LK TRAVELS — Complete Travel Booking Website

**Tagline:** *Travel Smarter. Explore Further.*

LK TRAVELS is a full-stack Indian domestic travel booking web application built with **HTML**, **CSS**, **JavaScript**, **Node.js**, **Express.js**, and **MongoDB Atlas (Mongoose)**. Travelers can search hotels (including interactive 360° photo views), flights, intercity buses, express trains, holiday packages, and Indian state destinations, compare up to three hotels side by side, save hotels to a wishlist, and create reservation requests stored with `Pending` status—with zero AI features and zero online payment/card collection.

---

## 1. Project Folder Structure

```text
LK-TRAVELS/
├── frontend/
│   ├── pages/
│   │   ├── index.html              # Home page with unified hero, Search & Indian travel modes
│   │   ├── hotels.html             # Hotel search, filters, sorting, 360° link & 3-hotel compare
│   │   ├── hotel-details.html      # Real gallery, 360° panoramic canvas viewer, rooms & reviews
│   │   ├── flights.html            # Domestic flight search & live fare estimator
│   │   ├── flight-details.html     # Full flight specs, baggage & fare calculator
│   │   ├── buses.html              # Intercity bus search & booking trigger
│   │   ├── trains.html             # Express train search & class fare trigger
│   │   ├── packages.html           # Holiday packages catalog & category filters
│   │   ├── package-details.html    # Package itinerary, hotel/transfer info & estimator
│   │   ├── explore.html            # Indian state & destination explorer
│   │   ├── bookings.html           # Reservation request form & My Bookings dashboard
│   │   ├── wishlist.html           # Saved wishlist hotels
│   │   ├── login.html              # User & admin login
│   │   ├── register.html           # Traveler registration
│   │   ├── profile.html            # Profile editor & password update
│   │   ├── contact.html            # Contact support desk & inquiry form
│   │   ├── about.html              # Company overview & travel modules
│   │   └── admin.html              # Admin Dashboard & CRUD panels
│   ├── css/
│   │   ├── style.css               # Core navy, white, grey & gold design system
│   │   ├── responsive.css          # Tablet & mobile breakpoints + reduced motion
│   │   ├── auth.css                # Login, registration & profile layouts
│   │   └── admin.css               # Admin KPI cards & CRUD table styles
│   ├── js/
│   │   ├── api.js                  # Fetch helper, currency formatter, dialogs & compare store
│   │   ├── main.js                 # Shared header/footer, hero search tabs, home & contact
│   │   ├── auth.js                 # Login & registration form handlers
│   │   ├── hotels.js               # Hotel filtering, 3-hotel comparison & 360° details viewer
│   │   ├── flights.js              # Flight search & round-trip fare estimation
│   │   ├── buses.js                # Intercity bus search & operator filters
│   │   ├── trains.js               # Express train search & class filters
│   │   ├── packages.js             # Holiday packages, package details & destination explore
│   │   ├── bookings.js             # Reservation request submission & My Bookings list
│   │   ├── wishlist.js             # Protected saved hotels list
│   │   ├── profile.js              # Profile update & sign-out controls
│   │   └── admin.js                # First-run admin setup, RBAC guard & CRUD actions
│   └── assets/
│       ├── images/                 # Real Indian travel photography assets
│       ├── icons/                  # SVG UI icons
│       └── logo/                   # LK TRAVELS SVG logo mark
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB Atlas connection & local JSON fallback detector
│   ├── models/
│   │   ├── User.js                 # User schema (bcrypt passwordHash, role)
│   │   ├── Hotel.js                # Hotel schema (rooms, images, facilities, ratings)
│   │   ├── Flight.js               # Flight schema (airline, schedules, fares)
│   │   ├── Bus.js                  # Intercity Bus schema (operator, coachType, schedules)
│   │   ├── Train.js                # Express Train schema (trainNumber, trainName, classes)
│   │   ├── Package.js              # Holiday Package schema (duration, itinerary, hotelInfo)
│   │   ├── Booking.js              # Booking schema (referenceId, Pending/Confirmed/Cancelled)
│   │   ├── Wishlist.js             # User-to-Hotel wishlist schema
│   │   └── Review.js               # Verified guest review schema
│   ├── controllers/
│   │   ├── authController.js       # Registration, login, logout & admin bootstrap
│   │   ├── hotelController.js      # Hotel search, details & admin CRUD
│   │   ├── flightController.js     # Flight search, details & admin CRUD
│   │   ├── busController.js        # Bus search & admin CRUD
│   │   ├── trainController.js      # Train search & admin CRUD
│   │   ├── packageController.js    # Holiday packages listing & admin CRUD
│   │   ├── bookingController.js    # Create Pending booking, list & cancel/status updates
│   │   ├── wishlistController.js   # Wishlist list, add & remove
│   │   └── adminController.js      # Destinations, contact inquiries & admin stats
│   ├── routes/
│   │   ├── authRoutes.js           # /api/auth/*
│   │   ├── hotelRoutes.js          # /api/hotels/*
│   │   ├── flightRoutes.js         # /api/flights/*
│   │   ├── busRoutes.js            # /api/buses/*
│   │   ├── trainRoutes.js          # /api/trains/*
│   │   ├── packageRoutes.js        # /api/packages/*
│   │   ├── bookingRoutes.js        # /api/bookings/*
│   │   ├── wishlistRoutes.js       # /api/wishlist/*
│   │   ├── reviewRoutes.js         # /api/reviews/*
│   │   └── userRoutes.js           # /api/users/*
│   ├── middleware/
│   │   ├── authMiddleware.js       # JWT HttpOnly cookie & Bearer verification
│   │   └── adminMiddleware.js      # Role-Based Access Control (role === 'admin')
│   ├── data/
│   │   ├── seedData.js             # Initial Indian Hotels, Flights, Buses, Trains & Packages
│   │   └── repository.js           # Unified data access layer (MongoDB + JSON fallback)
│   ├── utils/
│   │   ├── bookingMath.js          # Night count, cost estimation & hotel filter math
│   │   └── bookingMath.test.js     # Automated unit tests using node:test
│   ├── server.js                   # Express server serving REST API & frontend pages
│   ├── package.json                # Backend package metadata & start scripts
│   └── .env.example                # Backend environment variable template
├── .env.example                    # Root environment variable template
├── .gitignore
├── package.json
└── README.md
```

---

## 2. MongoDB Atlas Setup Instructions

1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Create an **M0 Free Cluster** and add a database user (`username` and `password`).
3. Under **Network Access**, allow access from your IP address (or `0.0.0.0/0` for development).
4. Click **Connect -> Drivers** and copy your connection string:
   ```text
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/lk_travels?retryWrites=true&w=majority
   ```
5. Paste this URI into `MONGODB_URI` in `.env` (see `.env.example` or `backend/.env.example`).

> **Note:** When `MONGODB_URI` is left blank or Atlas is unreachable, LK TRAVELS automatically falls back to a persistent local JSON store (`.lk-travels-store.json`) pre-loaded with sample hotels, flights, packages, and reviews.

---

## 3. Environment Variables

Copy `.env.example` to `.env` (or configure secrets in your hosting panel):

```env
PORT=3000
MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/lk_travels?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_long_random_secret_string
ADMIN_EMAIL=admin@lktravels.in
ADMIN_PASSWORD=choose_a_strong_admin_password
```

---

## 4. Installation & Run Commands

```bash
# 1. Install dependencies
npm install

# 2. Run unit tests for booking math and hotel filtering
node --test backend/utils/bookingMath.test.js

# 3. Start the full-stack server (Express API + Frontend on port 3000)
npm run dev

# 4. Production build and start
npm run build
npm start
```

Open `http://localhost:3000` in your browser.

---

## 5. Admin Account Setup

- **Option A (Environment Variables):** Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env` before starting the server.
- **Option B (First-Run Setup Screen):** If `ADMIN_EMAIL` / `ADMIN_PASSWORD` are not configured, navigate to `/admin.html`. When no administrator exists yet, a one-time **Initialize Administrator Account** form appears and locks automatically after setup.

---

## 6. B.Tech Viva Guide & Architecture Notes

- **Frontend-Backend Communication:** Vanilla ES modules in `frontend/js/` call Express REST API endpoints under `/api/*` using `fetch(..., { credentials: 'same-origin' })`.
- **Authentication & Security:** Passwords are hashed with `bcryptjs` (10 salt rounds). Login sets a signed `HttpOnly` JWT cookie (`lk_token`), paired with Origin/`X-Requested-With` validation on mutating requests.
- **Role-Based Access Control:** `adminMiddleware.js` enforces `req.user.role === 'admin'` on server routes before allowing hotel/flight/package CRUD, review deletion, user role changes, or booking confirmations.
- **Zero-Payment Reservation Workflow:** All bookings calculate `estimatedTotal` independently on the server (`rate × nights × rooms`, flight one-way/round-trip fare, or package per-traveler cost), assign a unique reference (`LK-2026-XXXX`), and save in `Pending` status without credit card fields.
