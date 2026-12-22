# StayEase — full stack hotel booking project

A student project starter built with **Node.js 24**, built-in **SQLite**, and plain HTML/CSS/JavaScript. It has no npm packages or separate database server requirement.

## Run it

1. Install Node.js 24 or newer.
2. Open a terminal in this folder.
3. Run `npm start` (or `node server.js`).
4. Visit [http://localhost:3000](http://localhost:3000).

The first run creates `stayease.sqlite` and seeds six sample hotels. Existing database files are kept when the server restarts. The server must stay open while you use the site.

## Implemented

- Hotel catalogue with category and destination filters
- Date based search with room stock remaining shown on the hotel cards
- Three room types (Standard, Deluxe, Suite), each with its own rate, guest limit and room count
- Date based availability for each room category; properties remain visible while room stock changes
- Room specific reservations with guest contact details, optional special requests, live booking summaries with one-time per-account promo code discounts, guest details, pay-at-property and clearly marked demo Google Pay/PhonePe choices, reservation cancellation, online check-in details, account notifications, editable guest profile, sample guest reviews, verified post-stay reviews, contact/support requests, sample restaurant menus, hotel gallery images, city guide and local experience ideas, and room availability restoration
- Registration, sign in and sign out with salted password hashing and an HTTP-only session cookie
- Reservations saved per signed in user, with overlap protection and room/night price totals
- Saved stays for signed in users
- SQLite persistence and local API validation

## API overview

- `GET /api/health`
- `GET /api/hotels?city=Ahmedabad&category=boutique&check_in=YYYY-MM-DD&check_out=YYYY-MM-DD`
- `GET /api/hotels/:id`
- `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- `GET /api/bookings`, `POST /api/bookings`
- `GET /api/favorites`, `POST /api/favorites`

Hotel names, prices, room counts, and reservation data are sample project data. Reservations are demonstrations, and the app does not connect to real hotel inventory or collect payments. Before serving real customers, it would need HTTPS, a managed database, CSRF protections, rate limits, email verification, a payment provider, and stronger inventory/admin workflows.

## Local demo admin dashboard

1. Start the project with `npm start` and open `http://localhost:3000`.
2. Sign in to your account and open your profile (the round account icon in the top bar).
3. Choose **Enable demo admin dashboard**. In this local demo, the first signed-in account that chooses this becomes the only admin account.
4. Use **Open admin dashboard** from your profile to edit room prices/quantities or add a hotel. Existing reservations are protected from reducing room counts below the peak already booked.

The dashboard shows summary counts and hotel/room details. It does not show guest contact details. This is a learning-only local setup; do not expose it to the public internet or use it to manage real hotels.

The admin dashboard also includes a support inbox. It lists request subject/message and lets the admin mark requests resolved, without displaying the guest's email or phone.

The admin dashboard also has a read-only overview of the latest 100 reservations, including dates, hotel, room type, guest count, total, and payment/check-in status. It omits guest contact details.

Reservation overview can be filtered by confirmation number/hotel name and booking status.

The admin can cancel an upcoming confirmed reservation after a confirmation prompt. The demo marks it cancelled, releases rooms for those dates, and adds an in-app notification; it does not process payments or refunds.

Admins can edit existing hotel names, cities, descriptions, categories, and amenities from the hotel cards in the dashboard.

Search and booking dates use DD/MM/YYYY text fields with an 8-digit input mask (DDMMYYYY), so a year cannot contain more than four digits. Backspace can be used to correct or clear a date, and the adjacent calendar button opens a native date picker.

The catalogue seeds sample/demo listings in 53 additional Indian destinations, including Mumbai and Vadodara. Use the destination suggestions to browse them. Any other city can be added as a hotel from the local admin dashboard. These are fictional project listings, not live partner inventory.

Destination suggestions are filtered by the letters typed (for example, B matches Bihar, Bhopal, Bhubaneswar, and other B destinations). Bihar searches show sample stays in Patna, Gaya, Muzaffarpur, Bhagalpur, and Darbhanga.

Hotel search filters results using the selected room count and guest count, including room-type capacity and availability for the chosen stay dates.

Hotel results can be sorted by recommended order, lowest price, or highest rating.

The stays list also has multi-select amenity filters for pool, Wi-Fi, parking, breakfast, and spa; the Any chip clears amenity filters.

Hotel starting rates can be filtered by price bands: under ₹5,000, ₹5,000–₹8,000, and over ₹8,000 per night.

Signed-in guests can open Saved stays from the main navigation (or mobile menu), view a saved hotel, and remove it from the list.

Guests can select up to three hotel cards and compare their rating, starting rate, amenities, and room-type rates in a side-by-side view.

My Trips lets a signed-in guest print or save a local reservation summary as PDF. It is clearly labelled as a demo itinerary, not a payment receipt or hotel voucher.
