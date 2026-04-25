# Simple Auth REST API

A simple backend REST API built with Node.js and Express.

## Features

- `POST /api/register` to register a user
- `POST /api/login` to authenticate and receive a JWT token
- `GET /api/data` protected endpoint to fetch data using Bearer token

## Tech Stack

- Node.js
- Express.js
- JWT (`jsonwebtoken`)
- Password hashing (`bcryptjs`)

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create `.env` from `.env.example`:

```bash
copy .env.example .env
```

3. Start the server:

```bash
npm run dev
```

or

```bash
npm start
```

Server runs on `http://localhost:3000` by default.

## API Endpoints

### 1) Register

- **URL:** `POST /api/register`
- **Body:**

```json
{
  "username": "john",
  "email": "john@example.com",
  "password": "123456"
}
```

- **Success Response:** `201 Created`

### 2) Login

- **URL:** `POST /api/login`
- **Body:**

```json
{
  "email": "john@example.com",
  "password": "123456"
}
```

- **Success Response:** `200 OK` with JWT token

### 3) Protected Data Fetch

- **URL:** `GET /api/data`
- **Headers:**

```http
Authorization: Bearer <your_jwt_token>
```

- **Success Response:** `200 OK`

## Quick cURL Test

Register:

```bash
curl -X POST http://localhost:3000/api/register -H "Content-Type: application/json" -d "{\"username\":\"john\",\"email\":\"john@example.com\",\"password\":\"123456\"}"
```

Login:

```bash
curl -X POST http://localhost:3000/api/login -H "Content-Type: application/json" -d "{\"email\":\"john@example.com\",\"password\":\"123456\"}"
```

Protected data (replace token):

```bash
curl http://localhost:3000/api/data -H "Authorization: Bearer <TOKEN>"
```

## Submission

GitHub repository link: **https://github.com/aps4934/webtism_backend_internship**
