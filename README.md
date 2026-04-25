# Simple Auth REST API

A RESTful authentication API built with Node.js and Express.js, providing user registration, login authentication with JWT tokens, and protected data endpoints.

## Project Overview

This project implements a minimal authentication backend with secure password hashing and JWT-based authorization. It demonstrates core API development concepts including user management, token-based authentication, and protected resource access.

## Features

- User registration with email validation and duplicate checking
- Secure user authentication with JWT token generation
- Protected endpoints requiring Bearer token authentication
- Password encryption using bcryptjs with salt rounds
- CORS support for cross-origin requests
- Environment-based configuration management

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Runtime | Node.js |
| Framework | Express.js 4.x |
| Authentication | JSON Web Tokens (JWT) |
| Security | bcryptjs |
| CORS | cors middleware |
| Environment | dotenv |

## Project Structure

```
.
├── src/
│   └── server.js           # Main application file with endpoints
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
├── package.json            # Project metadata and dependencies
├── package-lock.json       # Locked dependency versions
└── README.md               # This file
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm (v6 or higher)

### Steps

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   ```bash
   copy .env.example .env
   ```
   Edit `.env` with your configuration:
   ```
   PORT=3000
   JWT_SECRET=your_secret_key_here
   ```

3. **Start the server:**

   Development mode (with auto-reload):
   ```bash
   npm run dev
   ```

   Production mode:
   ```bash
   npm start
   ```

   The server will be accessible at `http://localhost:3000`

## API Endpoints

### 1. User Registration

**Endpoint:** `POST /api/register`

**Description:** Creates a new user account with the provided credentials.

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

**Success Response:** `201 Created`
```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

**Error Responses:**
- `400 Bad Request` - Missing required fields (username, email, or password)
- `409 Conflict` - Email already registered

---

### 2. User Authentication

**Endpoint:** `POST /api/login`

**Description:** Authenticates a user and returns a JWT token for subsequent requests.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securepassword123"
}
```

**Success Response:** `200 OK`
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error Responses:**
- `400 Bad Request` - Missing email or password
- `401 Unauthorized` - Invalid credentials

---

### 3. Protected Data Access

**Endpoint:** `GET /api/data`

**Description:** Retrieves protected data (requires authentication).

**Request Headers:**
```http
Authorization: Bearer <JWT_TOKEN>
```

**Success Response:** `200 OK`
```json
{
  "message": "Protected data fetched successfully",
  "data": {
    "serverTime": "2026-04-25T10:30:45.123Z",
    "requestedBy": "john@example.com",
    "info": [
      "This endpoint is protected with JWT auth",
      "Use /api/register and /api/login first"
    ]
  }
}
```

**Error Responses:**
- `401 Unauthorized` - Missing or invalid JWT token
- `401 Unauthorized` - Token verification failed

## Testing the API

### Using cURL

**1. Register a new user:**
```bash
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"john_doe\",\"email\":\"john@example.com\",\"password\":\"securepassword123\"}"
```

**2. Login (obtain JWT token):**
```bash
curl -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"john@example.com\",\"password\":\"securepassword123\"}"
```

**3. Access protected endpoint (replace TOKEN with actual JWT):**
```bash
curl http://localhost:3000/api/data \
  -H "Authorization: Bearer <TOKEN>"
```

### Using Postman or Insomnia

1. Create a `POST` request to `http://localhost:3000/api/register`
2. Set Content-Type header to `application/json`
3. Add the user registration payload
4. Send and retrieve the user ID
5. Repeat for login endpoint to obtain JWT token
6. Use the token in Authorization header for protected endpoint

## Security Considerations

- Passwords are hashed using bcryptjs with 10 salt rounds
- JWT tokens expire after 1 hour
- In-memory user storage (not persistent; suitable for development only)
- Implement database persistence for production environments
- Use strong JWT_SECRET in production (at least 32 characters)
- Enable HTTPS in production environments
- Add rate limiting for authentication endpoints
- Implement refresh token mechanism for production use

## Environment Variables

Configure the following variables in your `.env` file:

| Variable | Description | Default |
|----------|-----------|---------|
| `PORT` | Server port number | 3000 |
| `JWT_SECRET` | Secret key for JWT signing | dev_secret_only |

## Dependencies

- **express** ^4.19.2 - Web framework
- **cors** ^2.8.5 - CORS middleware
- **bcryptjs** ^2.4.3 - Password hashing
- **jsonwebtoken** ^9.0.2 - JWT authentication
- **dotenv** ^16.4.5 - Environment variables management

## Development Dependencies

- **nodemon** ^3.1.0 - Auto-reload server during development

## Submission

**GitHub Repository:** https://github.com/aps4934/webtism_backend_internship
