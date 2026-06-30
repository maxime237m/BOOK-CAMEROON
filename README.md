# Harbor & Pine - Vacation Rental Platform

A full-stack web application for browsing and booking handpicked houses and cottages.

## Features

- 🏡 Browse verified vacation rentals
- 📅 Search by dates and location
- 👤 User authentication and accounts
- 🏠 Owner dashboard for property management
- 💳 Booking and payment processing
- ⭐ Guest reviews and ratings
- 📱 Fully responsive design

## Tech Stack

### Frontend
- React.js
- Tailwind CSS
- Axios for API calls
- React Router for navigation

### Backend
- Node.js
- Express.js
- MongoDB
- JWT authentication
- Stripe integration (payments)

### Deployment
- Netlify (Frontend)
- Heroku/Railway (Backend)
- MongoDB Atlas (Database)

## Getting Started

### Prerequisites
- Node.js 16+
- npm or yarn
- MongoDB account (Atlas)
- Stripe account (for payments)

### Installation

1. Clone the repository
```bash
git clone https://github.com/maxime237m/BOOK-CAMEROON.git
cd BOOK-CAMEROON
```

2. Install dependencies
```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

3. Set up environment variables
```bash
# Backend .env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_SECRET=your_stripe_secret_key
PORT=5000

# Frontend .env
REACT_APP_API_URL=http://localhost:5000
```

4. Run the application
```bash
# Backend (from backend directory)
npm run dev

# Frontend (from frontend directory)
npm start
```

## Project Structure

```
BOOK-CAMEROON/
├── backend/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── config/
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.js
│   └── public/
└── README.md
```

## Owner Access

Owners can:
- Create and manage property listings
- Set availability and pricing
- View bookings and reservations
- Manage guest communications
- Track revenue

## Guest Features

Guests can:
- Search properties by location and dates
- View detailed listings with photos
- Leave reviews and ratings
- Book properties
- Track reservations

## API Documentation

### Authentication
- POST `/api/auth/register` - Register new user
- POST `/api/auth/login` - Login user
- POST `/api/auth/logout` - Logout user

### Properties
- GET `/api/properties` - Get all properties
- POST `/api/properties` - Create new property (owner)
- GET `/api/properties/:id` - Get property details
- PUT `/api/properties/:id` - Update property (owner)
- DELETE `/api/properties/:id` - Delete property (owner)

### Bookings
- POST `/api/bookings` - Create booking
- GET `/api/bookings` - Get user bookings
- GET `/api/bookings/:id` - Get booking details
- PUT `/api/bookings/:id` - Update booking status

### Reviews
- POST `/api/reviews` - Submit review
- GET `/api/reviews/:propertyId` - Get property reviews

## License

MIT License - See LICENSE file for details

## Support

For support, email: support@harborandpine.com or call: +237652599618

---

Built with ❤️ for travelers who'd rather stay in a house
