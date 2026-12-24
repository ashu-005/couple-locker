# Couple Locker 

**A Full-Stack Shared Savings Application**

Couple Locker is a web application that allows two people to create shared savings goals, contribute money, and track their progress together.

Users can create a savings locker, invite their partner using their mobile number, manage invitations, track contributions, and monitor their progress toward a financial goal.

🌐 **Live Demo:** https://couple-locker.vercel.app

📂 **Repository:** https://github.com/ashu-005/couple-locker

---

## Features

- **User Login:** Log in using a registered mobile number.
- **Create Savings Locker:** Create a shared locker with a name and target amount.
- **Partner Invitations:** Invite a partner using their registered mobile number.
- **Invitation Management:** Accept or reject incoming locker invitations.
- **Shared Savings:** Add ₹100 contributions to a savings locker.
- **Progress Tracking:** Monitor the current balance against the target amount.
- **Transaction History:** View contributions, contributor names, amounts, and timestamps.
- **Locker Status:** Track whether a locker is pending approval, active, rejected, or completed.

## Tech Stack

### Frontend
- React.js
- React Router
- Vite
- JavaScript
- CSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- REST APIs

### Tools
- Git
- GitHub
- Vercel

## Application Architecture

```text
             React Frontend
                   |
                   |
             REST API Calls
                   |
                   v
            Express.js Server
                   |
          ---------------------
          |                   |
     Auth Routes         Locker Routes
          |                   |
          v                   v
    Auth Controller    Locker Controller
                              |
                    -------------------
                    |        |        |
                    v        v        v
                  User    Locker  Transaction
                    |        |        |
                    -------------------
                              |
                              v
                          MongoDB
```

## Project Structure

```text
couple-locker/
│
├── Backend/
│   ├── server.js
│   ├── package.json
│   │
│   └── src/
│       ├── app.js
│       │
│       ├── controllers/
│       │   ├── authController.js
│       │   └── lockerController.js
│       │
│       ├── db/
│       │   └── db.js
│       │
│       ├── models/
│       │   ├── user.js
│       │   ├── locker.js
│       │   └── Transaction.js
│       │
│       └── routes/
│           ├── authRoutes.js
│           └── lockerRoutes.js
│
├── frontend/
│   └── vite-project/
│       ├── package.json
│       └── src/
│           ├── components/
│           │   ├── InvitationCard.jsx
│           │   └── TransactionList.jsx
│           │
│           ├── pages/
│           │   ├── Login.jsx
│           │   ├── Dashboard.jsx
│           │   ├── CreateLocker.jsx
│           │   └── LockerDetails.jsx
│           │
│           ├── services/
│           │   └── api.js
│           │
│           ├── App.jsx
│           └── main.jsx
│
└── README.md
```

## API Endpoints

Base URL:

```text
http://localhost:5000/api
```

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/login` | Login using mobile number |

### Locker Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/lockers/create` | Create a new savings locker |
| GET | `/lockers/user/:userId` | Get lockers associated with a user |
| GET | `/lockers/invitations/:userId` | Get pending invitations |
| GET | `/lockers/:id` | Get locker details |
| PATCH | `/lockers/:lockerId/accept` | Accept an invitation |
| PATCH | `/lockers/:lockerId/reject` | Reject an invitation |
| POST | `/lockers/:lockerId/add-money` | Add ₹100 to a locker |
| GET | `/lockers/:lockerId/transactions` | Get transaction history |

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB database

### 1. Clone the Repository

```bash
git clone https://github.com/ashu-005/couple-locker.git
```

```bash
cd couple-locker
```

### 2. Configure the Backend

Navigate to the backend directory:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
```

Start the backend server:

```bash
npm start
```

The backend server runs on:

```text
http://localhost:5000
```

### 3. Configure the Frontend

Open another terminal:

```bash
cd frontend/vite-project
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Database Models

The application uses three primary MongoDB models:

| Model | Responsibility |
|---|---|
| User | Stores user name and mobile number |
| Locker | Stores savings goals, participants, balances, and status |
| Transaction | Records contributions and timestamps |

## Future Improvements

- OTP-based authentication and secure session management.
- Individual contribution tracking and flexible contribution amounts.
- Real payment gateway integration.
- Notifications for partner invitations and contributions.
- Improved validation and error handling.
- Authorization checks for locker participants.
- Automated backend and frontend testing.
- Responsive UI improvements.

## Author

**Ashmit Yadav**

Full-Stack Developer | Backend Engineering

- GitHub: https://github.com/ashu-005
- LinkedIn: https://linkedin.com/in/ashmit-yadav009

---

*Built to explore full-stack development, REST API design, MongoDB data modeling, and collaborative financial goal tracking.*
