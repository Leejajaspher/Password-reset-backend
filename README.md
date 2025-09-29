# Password Reset Backend

A Node.js backend API for user authentication and password reset functionality using Express, MongoDB, JWT, and Nodemailer.

## Features

- User registration and login
- Secure password hashing with bcrypt
- JWT-based authentication
- Password reset via email (with token expiry)
- MongoDB database integration

## Project Structure

```
.env
.gitignore
index.js
package.json
README.md
config/
  db.js
controllers/
  authControllers.js
models/
  User.js
routes/
  authRoutes.js
```

## Setup

1. **Clone the repository**

   ```sh
   git clone <your-repo-url>
   cd Password-Reset-Backend
   ```

2. **Install dependencies**

   ```sh
   npm install
   ```

3. **Configure environment variables**

   Edit the `.env` file with your MongoDB URI, JWT secret, email credentials, and client URL.

4. **Start the server**

   ```sh
   npm run dev
   ```

   The server runs on the port specified in `.env` (`PORT=3000` by default).

## API Endpoints

Base URL: `/api/auth`

- `POST /register` — Register a new user
- `POST /login` — Login and receive JWT token
- `POST /forgot-password` — Request password reset link via email
- `POST /reset-password/:token` — Reset password using token

## Environment Variables

See `.env` for required variables:

- `PORT`
- `MONGO_URI`
- `JWT_SECRET`
- `EMAIL_USER`
- `EMAIL_PASS`
- `CLIENT_URL`

## License

ISC

## Author

[LEEJA JASPHER]