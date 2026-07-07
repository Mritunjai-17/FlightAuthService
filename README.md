# Flight Auth Service

A dedicated microservice handling user registrations, authentication, secure password hashing, and role authorization.

## Features
- **User Authentication**: Signup and signin verification.
- **Session Tokens**: Generates and verifies signed JSON Web Tokens (JWT) valid for 1 day.
- **Password Protection**: Encrypted password storage using `bcrypt` salts.
- **Role-Based Access Control (RBAC)**: Supports roles (`ADMIN`, `CUSTOMER`, `FLIGHT_COMPANY`) with permissions check.

## Setup & Configuration

1. Create a `.env` file in the root directory:
   ```env
   PORT=3001
   JWT_KEY=your_jwt_secret_key
   DB_SYNC=true
   ```
2. Setup MySQL credentials in `src/config/config.json`.
3. Install dependencies and run migrations:
   ```bash
   npm install
   npx sequelize db:create
   npx sequelize db:migrate
   npx sequelize db:seed:all
   ```
4. Start the server:
   ```bash
   npm start
   ```

## API Endpoints

### 1. User Signup
*   **URL**: `/api/v1/signup`
*   **Method**: `POST`
*   **Body**:
    ```json
    {
      "email": "user@example.com",
      "password": "password123"
    }
    ```

### 2. User Signin
*   **URL**: `/api/v1/signin`
*   **Method**: `POST`
*   **Body**: Same as signup.
*   **Response**: Returns the JWT access token string in `data`.

### 3. Verify Authentication
*   **URL**: `/api/v1/isAuthenticated`
*   **Method**: `GET`
*   **Headers**: `x-access-token: <JWT_TOKEN>`
*   **Response**: Returns verified user ID.

### 4. Check Admin Authorization
*   **URL**: `/api/v1/isAdmin`
*   **Method**: `GET`
*   **Query Parameters**: `?id=<USER_ID>`
*   **Response**: `data: true` if the user has the `ADMIN` role.

### 5. Assign Role to User
*   **URL**: `/api/v1/role`
*   **Method**: `POST`
*   **Body**:
    ```json
    {
      "userId": 1,
      "roleName": "ADMIN"
    }
    ```
