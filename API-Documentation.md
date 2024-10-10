### Authentication Endpoints

#### Register User
- **URL**: `/api/v1/register`
- **Method**: `POST`
- **Description**: Registers a new user with hashed password, generates JWT tokens, sets an HTTP-only cookie and X-Request-Id header.
- **Access**: Public
- **Request Body**:
  ```json
  {
    "fullName": "John Doe",
    "email": "someone@example.com",
    "password": "samplepass"
  }
  ```
- **Success Response**: `201 Created`
- **Error Responses**: `400 Bad Request`, `409 Conflict`, `500 Internal Server Error`

#### Login
- **URL**: `/api/v1/login`
- **Method**: `POST`
- **Description**: Authenticate a user, verifies password, generates JWT token, sets an HTTP-only cookie and X-Request-Id header.
- **Access**: Public
- **Request Body**:
  ```json
  {
    "email": "someone@example.com",
    "password": "samplepass"
  }
  ```
- **Success Response**: `200 OK`
- **Error Responses**: `400 Bad Request`, `401 Unauthorized`, `404 Not Found`, `500 Internal Server Error`

### User Management Endpoints

#### Create User with Specific Role
- **URL**: `/api/v1/users`
- **Method**: `POST`
- **Description**: Creates a new user with a specific role.
- **Access**: Admin (can create any role), Agent (can create user or merchant roles)
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "fullName": "Keanu Reeves",
    "email": "keanu@example.com",
    "password": "keanupass",
    "role": "admin"
  }
  ```
- **Success Response**: `201 Created`
- **Error Responses**: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `409 Conflict`, `500 Internal Server Error`

### Wallet Endpoints

#### Create a New Wallet
- **URL**: `/api/v1/users/{user_uuid}/wallets`
- **Method**: `POST`
- **Access**: Admin, Merchant, User
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "currency": "USD"
  }
  ```
- **Success Response**: `201 Created`
- **Error Responses**: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `409 Conflict`, `500 Internal Server Error`

#### Get Wallet Balance
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/balance`
- **Method**: `GET`
- **Access**: Admin, Agent, Merchant, User (own wallet only)
- **Authentication**: Required (Bearer Token)
- **Success Response**: `200 OK`
- **Error Responses**: `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`

#### Update Wallet Status
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/status`
- **Method**: `PATCH`
- **Access**: Admin, Agent, Merchant, User (own wallet only)
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "status": "inactive"
  }
  ```
- **Success Response**: `200 OK`
- **Error Responses**: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`

### Card Endpoints

#### Add a New Card to Wallet
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards`
- **Method**: `POST`
- **Access**: Admin, Merchant, User (own wallet only)
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "cardNumber": "4111111111111111",
    "provider": "visa",
    "type": "credit",
    "expiryDate": "12/25",
    "cvv": "123"
  }
  ```
- **Success Response**: `201 Created`
- **Error Responses**: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `500 Internal Server Error`

#### Get Card Details
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards/{card_uuid}`
- **Method**: `GET`
- **Access**: Admin, Agent (read-only), Merchant, User (own cards only)
- **Authentication**: Required (Bearer Token)
- **Success Response**: `200 OK`
- **Error Responses**: `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`

#### Update Card Details
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards/{card_uuid}`
- **Method**: `PATCH`
- **Access**: Admin, Merchant, User (own cards only)
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "expiryDate": "12/26",
    "status": "inactive"
  }
  ```
- **Success Response**: `200 OK`
- **Error Responses**: `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`

#### Delete Card
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards/{card_uuid}`
- **Method**: `DELETE`
- **Access**: Admin, Merchant, User (own cards only)
- **Authentication**: Required (Bearer Token)
- **Success Response**: `200 OK`
- **Error Responses**: `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`

#### List Cards
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards`
- **Method**: `GET`
- **Access**: Admin, Agent (read-only), Merchant, User (own wallet only)
- **Authentication**: Required (Bearer Token)
- **Query Parameters**:
  - `provider` (optional): Filter by card provider
  - `status` (optional): Filter by card status
- **Success Response**: `200 OK`
- **Error Responses**: `401 Unauthorized`, `403 Forbidden`, `500 Internal Server Error`