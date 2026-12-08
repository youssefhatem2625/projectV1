# Gaya Loop
### _Closing the Loop for a Cleaner, More Sustainable Future_

🌐 **Live Website:** [https://client-ten-sigma-80.vercel.app](https://client-ten-sigma-80.vercel.app)

---

## Team Members
- **Sama Saleh**
- **Mohamed Sayed**
- **Youssef Hatem**
- **Ziad Samy**
- **Habiba Zaki**
- **Mohamed Yasser**

---

## Instructor
**Hesham Mohamed**

---

## Project Overview

**Gaya Loop** is a sustainability-focused website designed to encourage recycling and help keep the environment clean. The platform connects households and schools with recycling collectors who collect recyclable materials such as **plastic, paper, and glass** directly from their locations. The collected materials are then delivered to specialized factories where they can be processed and recycled instead of being thrown away as waste.

To encourage people to participate, Gaya Loop introduces a **reward points system**. Users earn points whenever they recycle materials through the platform. These points can then be converted into **vouchers and rewards** that users can redeem and benefit from. In this way, Gaya Loop creates a simple cycle where people help protect the environment while also receiving rewards for their positive contribution.

The website presents this process through an easy-to-use interface where users can request collection services, track their recycling activities, view their earned points, and redeem available rewards.

---

## Project Objectives
- **Promote Recycling:** Encourage individuals, households, and schools to recycle plastic, paper, and glass instead of throwing them away.
- **Keep the Environment Clean:** Reduce waste and contribute to creating cleaner and healthier communities.
- **Connect Users with Collectors:** Provide an easy platform for requesting recyclable-material collection from homes and schools.
- **Reward Sustainable Behavior:** Give users points for their recycling activities and allow them to exchange these points for vouchers and rewards.

---

## Project Scope
- **Collection Requests:** Enable households and schools to request a collector to pick up recyclable materials.
- **Material Collection:** Collect recyclable materials such as plastic, paper, and glass from registered locations.
- **Recycling Process:** Deliver collected materials to recycling factories where they can be processed and reused.
- **Points & Rewards System:** Award users points based on their recycling activities and allow them to redeem their points for vouchers and available rewards.
- **Activity Tracking:** Allow users to view their recycling history, collected materials, earned points, and redeemed rewards.
- **Awareness & Sustainability:** Provide information that encourages users to understand the importance of recycling and protecting the environment.

> **Final Deliverable:** A fully functional MERN (MongoDB, Express, React, Node.js) Gaya Loop website that connects households and schools with recycling collectors, manages recyclable-material collection requests, tracks users' recycling activities, and provides a points-based rewards system where users can exchange their earned points for vouchers.

---

## Project Plan (5 Weeks)

### Week 1 — Project Planning & Requirements Analysis
- Define the project objectives and target users.
- Identify the main website features and requirements.
- Create the website structure and sitemap.
- Divide tasks among team members.
- Plan the front-end and back-end development workflow.

### Week 2 — UI/UX Design & Front-end Structure
- Design the website layout and user interface.
- Create the main HTML/React pages.
- Apply styling using CSS with Light & Dark modes plus responsive RTL Arabic/English support.
- Ensure the website structure is mobile-friendly and PWA-enabled.

### Week 3 — Front-end Development & Interactivity
- Complete the CSS styling and page layouts (`HomePage`, `AuthPages` with animated 6-digit OTP, Customer Portal, Admin Console).
- Implement interactive map selection & previews (`AddressMapModal`, `MapPreviewBox`), smart bin quantity & price calculation, and live 5-step pickup progress tracking.
- Add form validation, bilingual switching (`EN` / `AR`), and responsive navigation.

### Week 4 — Back-end Development & Integration
- Build modular Express MVC architecture (`routes/` + `controllers/` + `middleware/` + `models/`).
- Set up MongoDB schemas (`User`, `Address`, `Pickup`, `Operations`, `Pricing`, `RewardTransaction`, `Notification`).
- Implement JWT + HTTP-only cookie auth, Email OTP verification, Password Reset, Rate Limiting, and Admin analytics & CSV export.

### Week 5 — Testing, Debugging & Final Delivery
- Automated **Backend Unit & HTTP Integration Tests** (`31 / 31` passed via `npm --prefix server test`).
- Automated **Frontend Parity & Security CSP Tests** (`4 / 4` passed via `npm --prefix client test`).
- Detailed test reports included in [complete-testing-report.pdf](./complete-testing-report.pdf) & [unit-test-results.pdf](./unit-test-results.pdf).

---

## Technical Features & Setup (`client/` + `server/`)

### Highlights
- **Public Landing & Auth:** Landing page (`HomePage`), registration/login with animated 6-digit Email OTP verification & password reset (`EmailJS`), `404` page, Bilingual `EN / AR` (`RTL`), and Dark Mode.
- **Customer Portal:** Overview dashboard, Schedule Pickup with interactive Map pin & CO2 estimator, Smart Bin Requests with quantity selector & snapshot pricing, Live 5-stage Pickup Timeline & History with Reschedule/Cancel, Rewards catalog (`ECO-XXXXXX` vouchers), Notifications Bell, and Profile settings.
- **Admin Console:** Isolated admin portal (`/gaya-ops-ctrl-9m2x`, SHA-256 route-verified), Analytics Dashboard (`7d` / `30d` / `12m` + printable PDF report), Pickup Assignment/Completion/ECO Points awarding & CSV export, Bin Requests approval & live bin/kg pricing controls, and CRUD management for Users, Drivers, Factories, and Smart Bins.

---

## Admin Portal — How to Access & Use

The Admin Console is isolated from the public customer routes so regular visitors cannot discover or load admin UI bundles.

- **Admin Portal URL:** [`/gaya-ops-ctrl-9m2x`](https://client-ten-sigma-80.vercel.app/gaya-ops-ctrl-9m2x) (verified client-side via SHA-256 path digest `VITE_ADMIN_PATH_HASH` and lazy-loaded via `OpsConsoleRoutes`)
- **Local Admin Credentials:** Configure `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `server/.env`, then run `npm run seed` inside `server/` to create the admin account.
- **What You Can Do Inside the Admin Portal:**
  1. **Analytics Dashboard (`/admin/dashboard`):** View live KPIs (users, pickups, revenue, active drivers, pending requests), `7d` / `30d` / `12m` revenue trends, waste breakdown, and export a printable A4 PDF report.
  2. **Pickup Requests (`/admin/pickups`):** Filter & search requests, update the `$/kg` pickup rate for new completions, assign active drivers & recycling factories, mark pickups `Completed` (auto-calculating revenue & CO₂ saved), award `ECO` points (`10–5000`), and export `pickups.csv`.
  3. **Bin Requests (`/admin/bin-requests`):** Manage `Small`, `Medium`, `Large`, and `Smart` bin unit prices (new requests only, freezing legacy orders), inspect delivery locations on the map, and approve/reject/deliver requests.
  4. **Operations Management (`/admin/users`, `/admin/drivers`, `/admin/factories`, `/admin/bins`):** Manage customers, drivers, recycling factories, and smart bins.
  5. **Bilingual & Theme Controls:** Switch between `EN / AR` (`RTL` support) and `Light / Dark` mode anytime from the sidebar.

### 1. Server Setup
```bash
cd server
npm install
cp .env.example .env
# Fill MONGODB_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD in server/.env
npm run seed
npm run dev
npm test
```

### 2. Client Setup
```bash
cd client
npm install
cp .env.example .env
# Optionally fill VITE_EMAILJS_SERVICE_ID, VITE_EMAILJS_TEMPLATE_ID, VITE_EMAILJS_PUBLIC_KEY
npm run dev
npm test
npm run build
```
