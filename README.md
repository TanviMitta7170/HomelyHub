# HomelyHub – MERN Stack Hotel Booking Platform

HomelyHub is a full-stack, responsive hotel booking application built using the MERN stack (MongoDB, Express.js, React.js, Node.js). Developed as a capstone project for the Webstack Academy Internship, it replicates core Airbnb functionalities including property browsing, secure booking, and payment integration.

HomelyHub manages the complete reservation lifecycle—from search and filtering to real-time availability checks and secure payments—ensuring a seamless experience for guests and hosts.

## Key Features
* **AI-Ready Architecture:** Designed with modularity to support future AI recommendations for stays.
* **Advanced Search & Filtering:** Filter properties by destination, date range, price, and amenities.
* **Role-Based Authentication:** Secure JWT login for Guests and Hosts.
* **Interactive Booking System:** Real-time calendar, guest selection, and dynamic price calculation.
* **Payment Gateway Integration:** Secure transaction processing for bookings.
* **User & Host Dashboards:** Manage profiles, view booking history, and handle property listings.
* **Responsive Design:** Optimized for mobile, tablet, and desktop experiences.
* **Secure Data Handling:** Encrypted passwords and protected API routes.

## System Story
Modern travel platforms require seamless coordination between property seekers and property owners. HomelyHub automates the connection between these two roles:

1.  **Guests:** Browse unique stays, view detailed property maps/images, and book instantly.
2.  **Hosts:** List accommodations, manage availability, and view incoming reservations.
3.  **Admin (Scalable):** Oversee platform activity and manage users.

The system reduces the friction of booking by offering instant feedback on availability and pricing, ensuring that "what you see is what you get" regarding property details and costs.

## Architecture Overview

### Backend (Node.js + Express + MongoDB)
* RESTful API endpoints under `/api/v1`
* Stores Users, Properties, and Bookings
* **Authentication:** JSON Web Tokens (JWT) & bcrypt for password hashing
* **Schema includes:** User profiles, Property details (amenities, location, price), Booking records

### Frontend (React + Redux)
* **State Management:** Redux for handling global user and booking states
* **UI Framework:** Bootstrap/CSS for responsive layout
* **Components:** `Home`, `PropertyDetails`, `BookingSummary`, `PaymentGateway`
* **Routing:** React Router for seamless navigation

### Security & Logic
* **RBAC (Role-Based Access Control):** Middleware to protect Host/Admin routes
* **Validation:** Multi-step form validation for bookings and logins
* **Payment:** Integrated secure payment flow

## Workflow Overview
1.  **User** → Registers/Logs in (JWT Token issued)
2.  **User** → Searches Destination & Filters (Price/Amenities)
3.  **System** → Fetches matching properties from MongoDB
4.  **User** → Selects Dates on Calendar (Dynamic Price Calc)
5.  **User** → Confirms Booking & Pays
6.  **System** → Updates Booking Status & Blocks Dates
7.  **Host** → Sees new reservation in Dashboard

## Installation & Setup

### Prerequisites
* Node.js (v14+)
* MongoDB (Local or Atlas)
* Git

### 1. Backend Setup (Node + Express)
Clone Repository
```bash
git clone [https://github.com/TanviMitta7170/HomelyHub.git](https://github.com/TanviMitta7170/HomelyHub.git)
cd HomelyHub/backend
```

Configure Environment
Create a `.env` file in the `backend` folder:
```properties
PORT=4000
MONGO_URI=mongodb+srv://<your-db-uri>
JWT_SECRET=<your-secret-key>
STRIPE_API_KEY=<your-stripe-key>
```

Run Backend
```bash
npm install
npm start
```
*Backend runs at: `http://localhost:4000`*

### 2. Frontend Setup (React)
Open a new terminal and run:
```bash
cd ../frontend
npm install
```

Run Frontend
```bash
npm run dev
```
*Frontend runs at: `http://localhost:5173`*

### Environment Variables
**Backend `.env` Reference:**

| Variable | Description |
| :--- | :--- |
| `PORT` | Server port (default 4000) |
| `MONGO_URI` | Connection string for MongoDB |
| `JWT_SECRET` | Secret key for signing tokens |
| `STRIPE_API_KEY` | (Optional) Payment gateway keys |

## Running the Application
**Start the full stack:**
1.  Ensure MongoDB is running.
2.  Start the **Backend** terminal: `npm start`
3.  Start the **Frontend** terminal: `npm run dev`
4.  Navigate to `http://localhost:5173` to view the app.

## End-to-End Usage (Demo)
*Since this project relies on a visual interface, the "testing" flow is user-driven:*

1.  **Create Account:** Sign up as a new user.
2.  **Search:** Enter "Tamil Nadu" or "Kerala" in the search bar.
3.  **Book:** Select a property, choose dates on the calendar, and click "Book".
4.  **Verify:** Go to "My Bookings" to see the confirmed reservation.

## API Endpoints

### Users
* `POST /api/users/register` - Register new user
* `POST /api/users/login` - Authenticate user
* `GET /api/users/profile` - Get user details

### Properties
* `GET /api/properties` - Get all properties
* `GET /api/properties/{id}` - Get single property details
* `GET /api/properties/search` - Search by location/date

### Bookings
* `POST /api/booking/new` - Create a booking
* `GET /api/booking/mybookings` - Get user booking history

## Folder Structure
```text
HomelyHub/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── redux/
│   │   ├── App.js
│   │   └── main.jsx
│   └── package.json
│
└── backend/
    ├── controllers/
    ├── models/
    ├── routes/
    ├── utils/
    ├── server.js
    └── package.json
```

## Security & Validation
HomelyHub includes robust security measures:
* **JWT Middleware:** Verifies token on every protected request.
* **Input Validation:** Ensures booking dates and user data are formatted correctly.
* **Error Handling:** Centralized error responses for API failures.
* **Sensitive Data:** Passwords hashed before storage.

## Troubleshooting
**Database connection fails?**
* Check if your IP is whitelisted in MongoDB Atlas.
* Ensure `MONGO_URI` in `.env` is correct.

**Login not working?**
* Verify `JWT_SECRET` matches in your configuration.
* Check console logs for token expiration errors.

**Images not loading?**
* Ensure the `public/assets` folder contains the required images or image URLs are valid.

## Future Enhancements
* **Admin Dashboard:** Dedicated panel for platform oversight.
* **Review System:** Allow guests to rate and review properties.
* **Map Integration:** Live Google Maps integration for property location.
* **Chat System:** Real-time messaging between Host and Guest.
