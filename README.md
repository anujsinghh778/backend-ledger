# Backend Ledger

A secure, backend-focused banking and ledger management system built using Node.js, Express.js, and MongoDB. The application provides user authentication, account management, and transaction processing with a ledger-based approach to maintaining financial records.

## Live Deployment

**Live API:** https://backend-ledger-5kdp.onrender.com/

**GitHub Repository:** https://github.com/anujsinghh778/backend-ledger

## Tech Stack

- **Runtime:** Node.js
- **Backend Framework:** Express.js
- **Database:** MongoDB Atlas
- **ODM:** Mongoose
- **Authentication:** JWT (JSON Web Tokens)
- **Password Security:** bcrypt
- **Email Service:** Nodemailer with Gmail OAuth2
- **API Testing:** Postman
- **Deployment:** Render

## Features

- User registration and login.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Cookie-based authentication.
- Account creation and management.
- Banking transactions and fund transfers.
- Ledger-based transaction records.
- Account balance management.
- Token blacklisting and logout functionality.
- Email notifications.
- MongoDB database integration.

## Project Structure

```text
backend-ledger/
│
├── src/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── services/
│
├── server.js
├── package.json
├── package-lock.json
└── .gitignore
```

## API Base URL

```text
https://backend-ledger-5kdp.onrender.com
```

### Main API Routes

| Module | Base Route |
|---|---|
| Authentication | `/api/auth` |
| Accounts | `/api/accounts` |
| Transactions | `/api/transactions` |

The root endpoint can be used to check whether the server is running.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/anujsinghh778/backend-ledger.git
```

### 2. Navigate to the project

```bash
cd backend-ledger
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory.

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

EMAIL_USER=your_email
CLIENT_ID=your_google_oauth_client_id
CLIENT_SECRET=your_google_oauth_client_secret
REFRESH_TOKEN=your_google_oauth_refresh_token
```

### 5. Start the server

```bash
node server.js
```

The server will run locally at:

```text
http://localhost:3000
```

## Testing

API endpoints can be tested using Postman.

1. Register a user.
2. Log in to obtain an authentication token.
3. Create a banking account.
4. Perform transactions between accounts.
5. Verify account balances and transaction records.
6. Test logout and authentication protection.

## Security

- Passwords are hashed before database storage.
- Protected routes use JWT authentication middleware.
- Sensitive credentials are stored in environment variables.
- Authentication tokens can be invalidated through token blacklisting.
- Database operations are handled through Mongoose.

## Author

**Anuj Kumar Singh**

GitHub: https://github.com/anujsinghh778

---

*Backend Ledger — Building secure and reliable banking backend systems.*
