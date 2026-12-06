# Backend Auth & User Management API

RESTful authentication service built with Node.js, TypeScript, Express, and Prisma ORM. Implements secure user registration, password hashing, and stateless JWT-based authentication.

## Tech Stack
- **Runtime & Language:** Node.js, TypeScript
- **Framework:** Express.js
- **Database & ORM:** SQLite, Prisma ORM
- **Security:** bcrypt (password hashing), JSON Web Tokens (JWT)

## API Endpoints

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | Server health check |
| `POST` | `/register` | Public | Register a new user with hashed password |
| `POST` | `/login` | Public | Authenticate user and issue a signed JWT |
| `GET` | `/me` | Private | Retrieve authenticated user profile (`Bearer <token>`) |

## Local Setup

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/andreafoggiato/backend-api-auth.git
   cd backend-api-auth
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file in the root directory:
   ```env
   DATABASE_URL="file:./dev.db"
   JWT_SECRET="your_secret_key"
   ```

3. **Run database migrations and start the development server:**
   ```bash
   npx prisma migrate dev
   npx tsx watch src/index.ts
   ```
