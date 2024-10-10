### Authentication Endpoints

#### Register User
- **URL**: `/api/v1/register`
- **Method**: `POST`
- **Description**: Registers a new user with hashed password, generates JWT tokens, sets an HTTP-only cookie and X-Request-Id header.
- **Request Body**:
  ```json
  {
    "fullName": "John Doe",
    "email": "someone@example.com",
    "password": "samplepass"
  }
  ```
- **Success Response**: `201 Created`
  ```json
  {
    "user": {
      "uuid": "92e275af-4803-4929-968c-3feb25e038d3",
      "fullName": "John Doe",
      "email": "someone@example.com",
      "status": "active",
      "role": "user",
      "createdAt": "2024-10-07T06:18:54.980941Z",
      "updatedAt": "2024-10-07T06:18:54.980941Z"
    }
  }
  ```
- **Error Responses**:
  - `400 Bad Request`: `{"error": "FullName must be at least 3 characters. Email must be a valid email. Password must be at least 8 characters"}`
  - `409 Conflict`: `{"error": "user with this email already exists"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

#### Login
- **URL**: `/api/v1/login`
- **Method**: `POST`
- **Description**: Authenticate a user, verifies password, generates JWT token, sets an HTTP-only cookie and X-Request-Id header.
- **Request Body**:
  ```json
  {
    "email": "someone@example.com",
    "password": "samplepass"
  }
  ```
- **Success Response**: `200 OK`
  ```json
  {
    "user": {
      "uuid": "92e275af-4803-4929-968c-3feb25e038d3",
      "fullName": "John Doe",
      "email": "someone@example.com",
      "status": "active",
      "role": "user",
      "createdAt": "2024-10-07T06:18:54.980941Z",
      "updatedAt": "2024-10-07T06:18:54.980941Z"
    }
  }
  ```
- **Error Responses**:
  - `400 Bad Request`: `{"error": "Email must be a valid email. Password must be at least 8 characters"}`
  - `401 Unauthorized`: `{"error": "Invalid credentials"}`
  - `404 Not Found`: `{"error": "user not found"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

### Wallet Endpoints

#### Create a New Wallet
- **URL**: `/api/v1/users/{user_uuid}/wallets`
- **Method**: `POST`
- **Description**: Creates a new wallet for the specified user.
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "currency": "USD"
  }
  ```
- **Success Response**: `201 Created`
  ```json
  {
    "wallet": {
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "balance": 0,
      "currency": "USD",
      "status": "active",
      "createdAt": "2024-10-07T06:18:54.980941Z",
      "updatedAt": "2024-10-07T06:18:54.980941Z"
    }
  }
  ```
- **Error Responses**:
  - `400 Bad Request`: `{"error": "Invalid currency"}`
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only create a wallet for yourself"}`
  - `409 Conflict`: `{"error": "User already has a wallet for this currency"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

#### Get Wallet Balance
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/balance`
- **Method**: `GET`
- **Description**: Retrieves the balance of a specific wallet for a user.
- **Authentication**: Required (Bearer Token)
- **Success Response**: `200 OK`
  ```json
  {
    "balance": 1000,
    "currency": "USD"
  }
  ```
- **Error Responses**:
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only access your own wallet"}`
  - `404 Not Found`: `{"error": "Wallet not found"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

#### Update Wallet Status
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/status`
- **Method**: `PUT`
- **Description**: Updates the status of a specific wallet for a user.
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "status": "inactive"
  }
  ```
- **Success Response**: `200 OK`
  ```json
  {
    "message": "Wallet status updated successfully"
  }
  ```
- **Error Responses**:
  - `400 Bad Request`: `{"error": "Invalid status"}`
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only update your own wallet"}`
  - `404 Not Found`: `{"error": "Wallet not found"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`


### Card Endpoints

#### Add a New Card to Wallet
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards`
- **Method**: `POST`
- **Description**: Adds a new card to the specified wallet, encrypting sensitive data.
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
  ```json
  {
    "card": {
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "provider": "visa",
      "type": "credit",
      "lastFour": "1111",
      "expiryDate": "12/25",
      "status": "active",
      "createdAt": "2024-10-07T06:18:54.980941Z",
      "updatedAt": "2024-10-07T06:18:54.980941Z"
    }
  }
  ```
- **Error Responses**:
  - `400 Bad Request`: `{"error": "Invalid card details"}`
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only add cards to your own wallet"}`
  - `404 Not Found`: `{"error": "Wallet not found"}`
  - `409 Conflict`: `{"error": "A card of this type and provider already exists"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

#### Get Card Details
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards/{card_uuid}`
- **Method**: `GET`
- **Description**: Retrieves details of a specific card.
- **Authentication**: Required (Bearer Token)
- **Success Response**: `200 OK`
  ```json
  {
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "provider": "visa",
    "type": "credit",
    "lastFour": "1111",
    "expiryDate": "12/25",
    "status": "active",
    "createdAt": "2024-10-07T06:18:54.980941Z",
    "updatedAt": "2024-10-07T06:18:54.980941Z"
  }
  ```
- **Error Responses**:
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only access your own cards"}`
  - `404 Not Found`: `{"error": "Card not found"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

#### Update Card Details
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards/{card_uuid}`
- **Method**: `PATCH`
- **Description**: Updates the details of a specific card.
- **Authentication**: Required (Bearer Token)
- **Request Body**:
  ```json
  {
    "expiryDate": "12/26",
    "status": "inactive"
  }
  ```
- **Success Response**: `200 OK`
  ```json
  {
    "message": "Card updated successfully"
  }
  ```
- **Error Responses**:
  - `400 Bad Request`: `{"error": "Invalid update details"}`
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only update your own cards"}`
  - `404 Not Found`: `{"error": "Card not found"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

#### Delete Card
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards/{card_uuid}`
- **Method**: `DELETE`
- **Description**: Soft deletes a specific card.
- **Authentication**: Required (Bearer Token)
- **Success Response**: `200 OK`
  ```json
  {
    "message": "Card deleted successfully"
  }
  ```
- **Error Responses**:
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only delete your own cards"}`
  - `404 Not Found`: `{"error": "Card not found"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

#### List Cards
- **URL**: `/api/v1/users/{user_uuid}/wallets/{wallet_uuid}/cards`
- **Method**: `GET`
- **Description**: Retrieves a list of cards for a specific wallet.
- **Authentication**: Required (Bearer Token)
- **Query Parameters**:
  - `provider` (optional): Filter by card provider
  - `status` (optional): Filter by card status
- **Success Response**: `200 OK`
  ```json
  {
      "cards": [
          {
              "uuid": "93289d24-1c46-4a05-b92c-2ce2284e6462",
              "provider": "mastercard",
              "type": "credit",
              "lastFour": "4444",
              "expiryDate": "11/26",
              "status": "active",
              "createdAt": "2024-10-10T06:04:31.807741+06:00",
              "updatedAt": "2024-10-10T06:05:59.505754+06:00"
          },
          {
              "uuid": "790dc5de-6d9f-44be-9edb-2579ab8bfb5a",
              "provider": "amex",
              "type": "credit",
              "lastFour": "8431",
              "expiryDate": "12/25",
              "status": "active",
              "createdAt": "2024-10-10T06:04:27.99682+06:00",
              "updatedAt": "2024-10-10T06:04:27.99682+06:00"
          },
          {
              "uuid": "77c9c9b9-4fe6-4d51-af7f-72ae5a181fc6",
              "provider": "visa",
              "type": "credit",
              "lastFour": "1111",
              "expiryDate": "12/25",
              "status": "active",
              "createdAt": "2024-10-10T06:04:20.158023+06:00",
              "updatedAt": "2024-10-10T06:04:20.158023+06:00"
          }
      ]
  }
  ```
- **Error Responses**:
  - `401 Unauthorized`: `{"error": "Authentication required"}`
  - `403 Forbidden`: `{"error": "You can only list cards from your own wallet"}`
  - `500 Internal Server Error`: `{"error": "An unexpected error occurred"}`

</details>

[Back to Top](#top)
