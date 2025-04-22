# Inventory Management Dashboard API User Manual

**Rahul Chaudhari, Shibam Pokhrel, Ritika Lama**\
**Last Updated Apr 22, 2025**


## Contents

- Overview
- Base URL
- Authentication
- Prerequisites
- Authentication: Obtaining a JWT Token
- Real-Time Database Connection
- CRUD Operations
  - 1\. Users Collection
    - 1.1 Create a User
    - 1.2 Read Users
    - 1.3 Read a Specific User
    - 1.4 Read Current User
    - 1.5 Update a User
    - 1.6 Delete a User
  - 2\. Vendors Collection
    - 2.1 Create a Vendor
    - 2.2 Read Vendors
    - 2.3 Read a Specific Vendor
    - 2.4 Read Items by Vendor
    - 2.5 Update a Vendor
    - 2.6 Delete a Vendor
  - 3\. InventoryItems Collection
    - 3.1 Create an Inventory Item
    - 3.2 Read Inventory Items
    - 3.3 Read a Specific Inventory Item
    - 3.4 Update an Inventory Item
    - 3.5 Delete an Inventory Item
  - 4\. Orders Collection
    - 4.1 Create an Order
    - 4.2 Read Orders
    - 4.3 Update an Order
    - 4.4 Delete an Order
  - 5\. VendorItems Collection
    - 5.1 Create a Vendor Item
    - 5.2 Read Vendor Items
    - 5.3 Read a Specific Vendor Item
    - 5.4 Update a Vendor Item
    - 5.5 Delete a Vendor Item
  - 6\. Notifications Collection
    - 6.1 Create a Notification
    - 6.2 Read Notifications
    - 6.3 Update a Notification
    - 6.4 Mark Notifications as Read
    - 6.5 Delete a Notification
  - 7\. Logs Collection
    - 7.1 Create a Log
    - 7.2 Read Logs
    - 7.3 Update a Log
    - 7.4 Delete a Log
  - 8\. InventoryUsage Collection
    - 8.1 Create an Inventory Usage Record
    - 8.2 Read Inventory Usage Records
    - 8.3 Read Usage by Item
    - 8.4 Update an Inventory Usage Record
    - 8.5 Delete an Inventory Usage Record
  - 9\. SlackManagement Collection
    - 9.1 Create a Slack Management Record
    - 9.2 Read Slack Management Records
    - 9.3 Update a Slack Management Record
- Additional Endpoints
  - Logout
  - Get Statistics
- Conclusion
- Authentication
- Common Response Codes
- Testing with Postman
- Contact

## Overview

This user manual provides detailed instructions on how to use the Inventory Management Dashboard API with Postman. The API is built using Flask and provides endpoints for managing various resources in a MongoDB database (`union_involvement`). The API is secured with JSON Web Tokens (JWT) and includes role-based access control (e.g., only admin users can manage users). Real-time updates are supported via WebSocket connections using MongoDB change streams.

## Base URL

The base URL for the API is dynamically fetched from the `config` collection in the `union_involvement` database (field: `api_base_url`). In this manual, it will be represented as `<API_BASE_URL>`. Ensure your database is configured to provide this value.

## Authentication

Most endpoints require a JWT token for authentication. You must first authenticate using the `/api/login` endpoint to obtain a token, which will be used in the `Authorization` header for subsequent requests. Authentication is performed using the user’s email, which is verified by the Auth0 client.

## Prerequisites

1. **Postman Installed**: Download and install Postman from postman.com.
2. **Flask Server Running**:
   - Navigate to the `backend-dev` directory. (if you have done gitclone from the following git repo: `https://github.com/shibampokerail/InventoryManagementSystem.git` )
   - Run the server:

     ```
     python3 main.py
     ```
   - Ensure the server is running and accessible at the URL specified in the `config` collection (`api_base_url`).
3. **MongoDB Running**:
   - Ensure MongoDB is running on your system (e.g., `mongod`).
   - The database `union_involvement` should be accessible.
   - Populate the following collections in the `union_involvement` database:
     - `config`: Should contain fields `api_base_url` (e.g., `http://localhost:5001`), `api_token`, and `secret_key` (used for JWT authentication).
     - `slack_management`: Should contain fields like `bot_token`, `app_token`, and `channel_ids` for Slack integration.
4. **Environment Variables**:
   - Ensure a `.env` file exists in the `flask-backend` directory with MongoDB connection details:

     ```
     DB_NAME=union_involvement
     USERNAME=your_username
     PASSWORD=your_password
     LOCALHOST=localhost
     PORT=27017
     X-API-KEy = {API key for slackbot to access database}
     ```
   - The application will construct the MongoDB URI as `mongodb://<USERNAME>:<PASSWORD>@<LOCALHOST>:<PORT>/<DB_NAME>`.

## Authentication: Obtaining a JWT Token

**Endpoint:** `/api/login`\
**Description:** Authenticates a user using their email (verified by the Auth0 client) and returns a JWT token for use in subsequent requests.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/login`\
**Headers:**

- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "email": "john.doe@example.com"
}
```

**Steps in Postman:**

1. Open Postman.
2. Create a new request.
3. Set the method to `POST`.
4. Enter the URL: `<API_BASE_URL>/api/login`.
5. Go to the `Headers` tab and add:
   - Key: `Content-Type`, Value: `application/json`
6. Go to the `Body` tab, select `raw`, and choose `JSON` from the dropdown.
7. Enter the body as shown above.
8. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "access_token": "eyJ0eXAi0iJKV1QiLCJhbGci0iJIUzI1NiJ9..."
}
```

**Error Cases:**

- **Invalid Email:**\
  **Body:**

  ```json
  {
    "email": "invalid@example.com"
  }
  ```

  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "error": "Invalid email"
  }
  ```

**Notes:**\
Copy the `access_token` from the response. You'll need to include it in the `Authorization` header for all protected endpoints as `Bearer <token>`.

## Real-Time Database Connection

**Description:** The API supports real-time updates through a WebSocket connection at the `/realtime` namespace. This feature allows clients to receive live updates when data in the MongoDB database changes (e.g., new records, updates, or deletions).\
**Requirements:**

- MongoDB change streams must be enabled on your MongoDB instance. Refer to the MongoDB Change Streams documentation for instructions on enabling this feature.
- A valid JWT token must be provided as a query parameter (`token`) when connecting to the WebSocket.\
  **Connection Details:**
- **Namespace:** `/realtime`
- **URL:** `ws://<API_BASE_URL>/realtime?token=<your-jwt-token>`
- **Events:**
  - `connection_status`: Emitted upon successful connection, with a payload like `{"status": "connected"}`.
  - The server watches collections using MongoDB change streams and emits updates to connected clients.\
    **Steps to Connect (Using a WebSocket Client):**

1. Obtain a JWT token using the `/api/login` endpoint.
2. Connect to the WebSocket using a client (e.g., `socket.io-client` in JavaScript):

   ```javascript
   import { io } from "socket.io-client";
   const socket = io("<API_BASE_URL>/realtime", {
     path: "/socket.io",
     query: { token: "<your-jwt-token>" },
     transports: ["websocket"],
   });
   socket.on("connection_status", (data) => {
     console.log(data); // { status: "connected" }
   });
   ```
3. Listen for events emitted by the server for real-time updates.

**Error Cases:**

- **No Token Provided:**\
  **Response:** Connection rejected with message:

  ```json
  "No token provided"
  ```
- **Invalid Token:**\
  **Response:** Connection rejected with message:

  ```json
  "Invalid token: <error-details>"
  ```

## CRUD Operations

The API provides Create, Read, Update, and Delete (CRUD) operations for the following collections:

- Users
- Vendors
- InventoryItems
- Orders
- VendorItems
- Notifications
- Logs
- InventoryUsage
- SlackManagement

Each operation requires a JWT token in the `Authorization` header, except for `/api/login`. Some operations (e.g., managing users) are restricted to admin users.

**General Headers for Protected Endpoints:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json` (for POST and PUT requests)

### 1. Users Collection

#### 1.1 Create a User

**Endpoint:** `/api/users`\
**Description:** Creates a new user in the `Users` collection. Restricted to admin users. The `slackId` field can be validated against the `slack_management` collection to ensure it corresponds to a valid Slack user (e.g., by checking `channel_ids` or tokens).\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/users`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "user",
  "slackId": "U1234567890"
}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/users`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "_id": "some-object-id",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "user",
  "slackId": "U1234567890",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "user"
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required fields: name, email, role, slackId"
  }
  ```
- **Unauthorized:** If the user is not an admin:\
  **Response:**\
  **Status:** 403 Forbidden\
  **Body:**

  ```json
  {
    "error": "Only admins can perform this action"
  }
  ```

#### 1.2 Read Users

**Endpoint:** `/api/users`\
**Description:** Retrieves all users from the `Users` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/users`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/users`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "user",
    "slackId": "U1234567890",
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 1.3 Read a Specific User

**Endpoint:** `/api/users/<id>`\
**Description:** Retrieves a specific user by their `_id` from the `Users` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/users/<id>`\
Replace `<id>` with the `_id` of the user to retrieve.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/users/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "_id": "some-object-id",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "user",
  "slackId": "U1234567890",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **User Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "User not found"
  }
  ```
- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 1.4 Read Current User

**Endpoint:** `/api/users/me`\
**Description:** Retrieves the currently authenticated user’s details from the `Users` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/users/me`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/users/me`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "_id": "some-object-id",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "user",
  "slackId": "U1234567890",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 1.5 Update a User

**Endpoint:** `/api/users/<id>`\
**Description:** Updates an existing user in the `Users` collection. Restricted to admin users.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/users/<id>`\
Replace `<id>` with the `_id` of the user to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "name": "Jane Doe",
  "slackId": "U9876543210"
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/users/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "User updated successfully"
}
```

**Error Cases:**

- **User Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "User not found"
  }
  ```
- **Unauthorized:** If the user is not an admin:\
  **Response:**\
  **Status:** 403 Forbidden\
  **Body:**

  ```json
  {
    "error": "Only admins can perform this action"
  }
  ```

#### 1.6 Delete a User

**Endpoint:** `/api/users/<id>`\
**Description:** Deletes a user from the `Users` collection. Restricted to admin users.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/users/<id>`\
Replace `<id>` with the `_id` of the user to delete.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/users/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "User deleted successfully"
}
```

**Error Cases:**

- **User Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "User not found"
  }
  ```
- **Unauthorized:** If the user is not an admin:\
  **Response:**\
  **Status:** 403 Forbidden\
  **Body:**

  ```json
  {
    "error": "Only admins can perform this action"
  }
  ```

### 2. Vendors Collection

#### 2.1 Create a Vendor

**Endpoint:** `/api/vendors`\
**Description:** Creates a new vendor in the `Vendors` collection.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/vendors`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "name": "Vendor Inc.",
  "contact": "vendor@example.com"
}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/vendors`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "_id": "some-object-id",
  "name": "Vendor Inc.",
  "contact": "vendor@example.com",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "contact": "vendor@example.com"
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required field: name"
  }
  ```

#### 2.2 Read Vendors

**Endpoint:** `/api/vendors`\
**Description:** Retrieves all vendors from the `Vendors` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/vendors`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/vendors`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "name": "Vendor Inc.",
    "contact": "vendor@example.com",
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 2.3 Read a Specific Vendor

**Endpoint:** `/api/vendors/<vendor_id>`\
**Description:** Retrieves a specific vendor by their `_id` from the `Vendors` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/vendors/<vendor_id>`\
Replace `<vendor_id>` with the `_id` of the vendor to retrieve.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/vendors/<vendor_id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "_id": "some-object-id",
  "name": "Vendor Inc.",
  "contact": "vendor@example.com",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Vendor Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Vendor not found"
  }
  ```
- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 2.4 Read Items by Vendor

**Endpoint:** `/api/vendors/<vendor_id>/items`\
**Description:** Retrieves all items associated with a specific vendor from the `VendorItems` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/vendors/<vendor_id>/items`\
Replace `<vendor_id>` with the `_id` of the vendor.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/vendors/<vendor_id>/items`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "vendorId": "some-vendor-id",
    "itemId": "some-item-id",
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

- **Vendor Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Vendor not found"
  }
  ```
- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 2.5 Update a Vendor

**Endpoint:** `/api/vendors/<id>`\
**Description:** Updates an existing vendor in the `Vendors` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/vendors/<id>`\
Replace `<id>` with the `_id` of the vendor to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "name": "Updated Vendor Inc.",
  "contact": "updated@example.com"
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/vendors/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Vendor updated successfully"
}
```

**Error Cases:**

- **Vendor Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Vendor not found"
  }
  ```

#### 2.6 Delete a Vendor

**Endpoint:** `/api/vendors/<id>`\
**Description:** Deletes a vendor from the `Vendors` collection.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/vendors/<id>`\
Replace `<id>` with the `_id` of the vendor to delete.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/vendors/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Vendor deleted successfully"
}
```

**Error Cases:**

- **Vendor Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Vendor not found"
  }
  ```

### 3. InventoryItems Collection

#### 3.1 Create an Inventory Item

**Endpoint:** `/api/inventory-items`\
**Description:** Creates a new inventory item in the `InventoryItems` collection.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/inventory-items`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "name": "Stapler",
  "description": "Standard office stapleras",
  "category": "Office Equipement",
  "quantity": 4,
  "minQuantity": 5,
  "unit": "pieces",
  "location": "Student Union",
  "status": "AVAILABLE",
  "condition": "LOST"
}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-items`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "name": "Stapler",
  "description": "Standard office stapleras",
  "category": "Office Equipement",
  "quantity": 4,
  "minQuantity": 5,
  "unit": "pieces",
  "location": "Student Union",
  "status": "AVAILABLE",
  "condition": "LOST"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "name": "Item A",
    "location": "Warehouse 1"
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required fields: name, quantity, location"
  }
  ```

#### 3.2 Read Inventory Items

**Endpoint:** `/api/inventory-items`\
**Description:** Retrieves all inventory items from the `InventoryItems` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/inventory-items`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-items`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
      "name": "Stapler",
      "description": "Standard office stapleras",
      "category": "Office Equipement",
      "quantity": 4,
      "minQuantity": 5,
      "unit": "pieces",
      "location": "Student Union",
      "status": "AVAILABLE",
      "condition": "LOST"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 3.3 Read a Specific Inventory Item

**Endpoint:** `/api/inventory-items/<item_id>`\
**Description:** Retrieves a specific inventory item by its `_id` from the `InventoryItems` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/inventory-items/<item_id>`\
Replace `<item_id>` with the `_id` of the inventory item to retrieve.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-items/<item_id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "_id": "some-object-id",
  "name": "Stapler",
  "description": "Standard office stapleras",
  "category": "Office Equipement",
  "quantity": 4,
  "minQuantity": 5,
  "unit": "pieces",
  "location": "Student Union",
  "status": "AVAILABLE",
  "condition": "LOST"
}
```

**Error Cases:**

- **Inventory Item Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Inventory item not found"
  }
  ```
- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 3.4 Update an Inventory Item

**Endpoint:** `/api/inventory-items/<id>`\
**Description:** Updates an existing inventory item in the `InventoryItems` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/inventory-items/<id>`\
Replace `<id>` with the `_id` of the inventory item to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "quantity": 150,
  "location": "Warehouse 2"
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-items/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Inventory item updated successfully"
}
```

**Error Cases:**

- **Inventory Item Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Inventory item not found"
  }
  ```

#### 3.5 Delete an Inventory Item

**Endpoint:** `/api/inventory-items/<id>`\
**Description:** Deletes an inventory item from the `InventoryItems` collection.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/inventory-items/<id>`\
Replace `<id>` with the `_id` of the inventory item to delete.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-items/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Inventory item deleted successfully"
}
```

**Error Cases:**

- **Inventory Item Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Inventory item not found"
  }
  ```

### 4. Orders Collection

#### 4.1 Create an Order

**Endpoint:** `/api/orders`\
**Description:** Creates a new order in the `Orders` collection.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/orders`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "itemId": "some-item-id",
  "vendorId": "some-vendor-id",
  "quantity": 10,
  "orderDate": "some date",
  "expectedDelivery": "some date"
  "status": "pending"
}
```


**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/orders`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "itemId": "some-item-id",
  "vendorId": "some-vendor-id",
  "quantity": 10,
  "orderDate": "some date",
  "expectedDelivery": "some date"
  "status": "pending"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "itemId": "some-item-id",
    "quantity": 10
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required fields: itemId, vendorId, quantity, status"
  }
  ```

#### 4.2 Read Orders

**Endpoint:** `/api/orders`\
**Description:** Retrieves all orders from the `Orders` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/orders`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/orders`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
      "itemId": "some-item-id",
      "vendorId": "some-vendor-id",
      "quantity": 10,
      "orderDate": "some date",
      "expectedDelivery": "some date"
      "status": "pending"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 4.3 Update an Order

**Endpoint:** `/api/orders/<id>`\
**Description:** Updates an existing order in the `Orders` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/orders/<id>`\
Replace `<id>` with the `_id` of the order to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "quantity": 20,
  "status": "shipped"
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/orders/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Order updated successfully"
}
```

**Error Cases:**

- **Order Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Order not found"
  }
  ```

#### 4.4 Delete an Order

**Endpoint:** `/api/orders/<id>`\
**Description:** Deletes an order from the `Orders` collection.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/orders/<id>`\
Replace `<id>` with the `_id` of the order to delete.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/orders/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Order deleted successfully"
}
```

**Error Cases:**

- **Order Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Order not found"
  }
  ```

### 5. VendorItems Collection

#### 5.1 Create a Vendor Item

**Endpoint:** `/api/vendor-items`\
**Description:** Creates a new vendor item in the `VendorItems` collection.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/vendor-items`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "vendorId": "some-vendor-id",
  "itemId": "some-item-id",
  "price": 19.99
}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/vendor-items`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "_id": "some-object-id",
  "vendorId": "some-vendor-id",
  "itemId": "some-item-id",
  "price": 19.99,
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "vendorId": "some-vendor-id",
    "price": 19.99
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required fields: vendorId, itemId, price"
  }
  ```

#### 5.2 Read Vendor Items

**Endpoint:** `/api/vendor-items`\
**Description:** Retrieves all vendor items from the `VendorItems` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/vendor-items`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/vendor-items`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "vendorId": "some-vendor-id",
    "itemId": "some-item-id",
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 5.3 Read a Specific Vendor Item

**Endpoint:** `/api/vendor-items/<vendor_item_id>`\
**Description:** Retrieves a specific vendor item by its `_id` from the `VendorItems` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/vendor-items/<vendor_item_id>`\
Replace `<vendor_item_id>` with the `_id` of the vendor item to retrieve.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/vendor-items/<vendor_item_id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "_id": "some-object-id",
  "vendorId": "some-vendor-id",
  "itemId": "some-item-id",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Vendor Item Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Vendor item not found"
  }
  ```
- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 5.4 Update a Vendor Item

**Endpoint:** `/api/vendor-items/<id>`\
**Description:** Updates an existing vendor item in the `VendorItems` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/vendor-items/<id>`\
Replace `<id>` with the `_id` of the vendor item to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "price": 24.99
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/vendor-items/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Vendor item updated successfully"
}
```

**Error Cases:**

- **Vendor Item Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Vendor item not found"
  }
  ```

#### 5.5 Delete a Vendor Item

**Endpoint:** `/api/vendor-items/<id>`\
**Description:** Deletes a vendor item from the `VendorItems` collection.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/vendor-items/<id>`\
Replace `<id>` with the `_id` of the vendor item to delete.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/vendor-items/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Vendor item deleted successfully"
}
```

**Error Cases:**

- **Vendor Item Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Vendor item not found"
  }
  ```

### 6. Notifications Collection

#### 6.1 Create a Notification

**Endpoint:** `/api/notifications`\
**Description:** Creates a new notification in the `Notifications` collection.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/notifications`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "message": "New notification message"
}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/notifications`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "_id": "some-object-id",
  "message": "New notification message",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {}
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required field: message"
  }
  ```

#### 6.2 Read Notifications

**Endpoint:** `/api/notifications`\
**Description:** Retrieves all notifications from the `Notifications` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/notifications`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/notifications`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "type": "lowStock",
    "message": "New notification message",
    "timestamp": "2025-03-31T12:00:00Z",
    "recipient": "general_channel",
    "read": true
  }
]
```


**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 6.3 Update a Notification

**Endpoint:** `/api/notifications/<id>`\
**Description:** Updates an existing notification in the `Notifications` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/notifications/<id>`\
Replace `<id>` with the `_id` of the notification to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "message": "Updated notification message"
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/notifications/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Notification updated successfully"
}
```

**Error Cases:**

- **Notification Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Notification not found"
  }
  ```

#### 6.4 Mark Notifications as Read

**Endpoint:** `/api/notifications/mark-read`\
**Description:** Marks all notifications as read in the `Notifications` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/notifications/mark-read`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/notifications/mark-read`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
      "_id": "some-object-id",
    "type": "lowStock",
    "message": "New notification message",
    "timestamp": "2025-03-31T12:00:00Z",
    "recipient": "general_channel",
    "read": true // change from false to true
}
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 6.5 Delete a Notification

**Endpoint:** `/api/notifications`\
**Description:** Deletes notifications from the `Notifications` collection.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/notifications`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/notifications`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Notifications deleted successfully"
}
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

### 7. Logs Collection

#### 7.1 Create a Log

**Endpoint:** `/api/logs`\
**Description:** Creates a new log in the `Logs` collection.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/logs`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "userId": "some-user-id",
  "action": "some-action",
  "details": {
    "key": "value"
  }
}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/logs`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "_id": "some-object-id",
  "userId": "some-user-id",
  "action": "some-action",
  "details": {
    "key": "value"
  },
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "userId": "some-user-id",
    "details": {
      "key": "value"
    }
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required fields: userId, action"
  }
  ```

#### 7.2 Read Logs

**Endpoint:** `/api/logs`\
**Description:** Retrieves all logs from the `Logs` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/logs`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/logs`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "userId": "some-user-id",
    "action": "some-action",
    "details": {
      "key": "value"
    },
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 7.3 Update a Log

**Endpoint:** `/api/logs/<id>`\
**Description:** Updates an existing log in the `Logs` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/logs/<id>`\
Replace `<id>` with the `_id` of the log to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "action": "updated-action",
  "details": {
    "key": "updated-value"
  }
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/logs/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Log updated successfully"
}
```

**Error Cases:**

- **Log Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Log not found"
  }
  ```

#### 7.4 Delete a Log

**Endpoint:** `/api/logs/<id>`\
**Description:** Deletes a log from the `Logs` collection.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/logs/<id>`\
Replace `<id>` with the `_id` of the log to delete.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/logs/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Log deleted successfully"
}
```

**Error Cases:**

- **Log Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Log not found"
  }
  ```

### 8. InventoryUsage Collection

#### 8.1 Create an Inventory Usage Record

**Endpoint:** `/api/inventory-usage`\
**Description:** Creates a new inventory usage record in the `InventoryUsage` collection.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/inventory-usage`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "itemId": "some-item-id",
  "userId": "some-user-id",
  "quantityUsed": 5,
   "action": "daily-usages",
  "timestamp": "some date"
}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-usage`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "itemId": "some-item-id",
  "userId": "some-user-id",
  "quantityUsed": 5,
   "action": "daily-usages",
  "timestamp": "some date"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "itemId": "some-item-id",
    "quantityUsed": 5
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required fields: itemId, userId, quantityUsed"
  }
  ```

#### 8.2 Read Inventory Usage Records

**Endpoint:** `/api/inventory-usage`\
**Description:** Retrieves all inventory usage records from the `InventoryUsage` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/inventory-usage`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-usage`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
      "itemId": "some-item-id",
      "userId": "some-user-id",
      "quantityUsed": 5,
      "action": "daily-usages",
      "timestamp": "some date"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 8.3 Read Usage by Item

**Endpoint:** `/api/inventory-usage/item/<item_id>`\
**Description:** Retrieves all inventory usage records for a specific item from the `InventoryUsage` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/inventory-usage/item/<item_id>`\
Replace `<item_id>` with the `_id` of the item.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-usage/item/<item_id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "itemId": "some-item-id",
    "userId": "some-user-id",
    "quantityUsed": 5,
    "action": "daily-usages",
    "timestamp": "some date"
  }
]
```

**Error Cases:**

- **Item Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Item not found"
  }
  ```
- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 8.4 Update an Inventory Usage Record

**Endpoint:** `/api/inventory-usage/<id>`\
**Description:** Updates an existing inventory usage record in the `InventoryUsage` collection.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/inventory-usage/<id>`\
Replace `<id>` with the `_id` of the inventory usage record to update.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "quantityUsed": 10
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-usage/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Inventory usage record updated successfully"
}
```

**Error Cases:**

- **Inventory Usage Record Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Inventory usage record not found"
  }
  ```

#### 8.5 Delete an Inventory Usage Record

**Endpoint:** `/api/inventory-usage/<id>`\
**Description:** Deletes an inventory usage record from the `InventoryUsage` collection.\
**Method:** DELETE\
**URL:** `<API_BASE_URL>/api/inventory-usage/<id>`\
Replace `<id>` with the `_id` of the inventory usage record to delete.\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `DELETE`.
2. Enter the URL: `<API_BASE_URL>/api/inventory-usage/<id>`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Inventory usage record deleted successfully"
}
```

**Error Cases:**

- **Inventory Usage Record Not Found:** If the specified `_id` does not exist:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Inventory usage record not found"
  }
  ```

### 9. SlackManagement Collection

#### 9.1 Create a Slack Management Record

**Endpoint:** `/api/slack-management`\
**Description:** Creates a new record in the `SlackManagement` collection to store Slack-related configurations, such as bot tokens, app tokens, and channel IDs.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/slack-management`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
  "bot_token": "xoxb-your-bot-token",
  "app_token": "xapp-your-app-token",
  "channel_ids": ["C1234567890"],
  "webhook":"slackwebhooklink"

}
```

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/slack-management`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 201 Created\
**Body:**

```json
{
  "_id": "some-object-id",
  "bot_token": "xoxb-your-bot-token",
  "app_token": "xapp-your-app-token",
  "channel_ids": ["C1234567890"],
   "webhook":"slackwebhooklink"
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

- **Missing Fields:**\
  **Body:**

  ```json
  {
    "bot_token": "xoxb-your-bot-token"
  }
  ```

  **Response:**\
  **Status:** 400 Bad Request\
  **Body:**

  ```json
  {
    "error": "Missing required fields: bot_token, app_token, channel_ids"
  }
  ```
- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 9.2 Read Slack Management Records

**Endpoint:** `/api/slack-management`\
**Description:** Retrieves all records from the `SlackManagement` collection.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/slack-management`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`\
  **Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/slack-management`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
[
  {
    "_id": "some-object-id",
    "bot_token": "xoxb-your-bot-token",
    "app_token": "xapp-your-app-token",
    "channel_ids": ["C1234567890"],
    "webhook":"slackwebhooklink"
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

- **Unauthorized:** If no token is provided or the token is invalid:\
  **Response:**\
  **Status:** 401 Unauthorized\
  **Body:**

  ```json
  {
    "msg": "Missing Authorization Header"
  }
  ```

#### 9.3 Update a Slack Management Record

**Endpoint:** `/api/slack-management`\ Note: Single There should be only one document in this collection, no need to update it by specific id.
**Description:** Updates an existing record in the `SlackManagement` collection. Note that this endpoint updates the first matching record; if multiple records exist, additional filtering may be required.\
**Method:** PUT\
**URL:** `<API_BASE_URL>/api/slack-management`\
**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\
  **Body (raw JSON):**

```json
{
    "_id": "some-object-id",
    "bot_token": "xoxb-your-bot-token",
    "app_token": "xapp-your-app-token",
    "channel_ids": ["C1234567890"],
    "webhook":"slackwebhooklink"
    "created_at": "2025-03-31T12:00:00Z"
}
```

**Steps in Postman:**

1. Set the method to `PUT`.
2. Enter the URL: `<API_BASE_URL>/api/slackmanagement`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Go to the `Body` tab, select `raw`, choose `JSON`, and enter the body as shown above.
5. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "SlackManagement Updated Successifully"
}
```

**Error Cases:**

- **Slack Document Not Found:** If the specified document is deleted or fileds are missing:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

  ```json
  {
    "error": "Error updating slack management configuration"
  }
  ```

## Additional Endpoints

### Logout

**Endpoint:** `/api/logout`\ 
**Description:** Logs the user out from the database and add the token in the RevokedTokens Collections.\
**Method:** POST\
**URL:** `<API_BASE_URL>/api/logout`\

**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\

**Steps in Postman:**

1. Set the method to `POST`.
2. Enter the URL: `<API_BASE_URL>/api/logout`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
  "message": "Successfully logged out".
}
```
**Error Cases:**

- **No Token Found:** If you are missing the JWT Token:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

```json
  {
    "error": "Failed to Logout"
  }
```

### Get Statistics


**Endpoint:** `/api/stats`\ 
**Description:** Gets the Dashboard status numbers like items, total orders, low stock itmes and total vendors.\
**Method:** GET\
**URL:** `<API_BASE_URL>/api/stats`\

**Headers:**

- `Authorization: Bearer <your-jwt-token>`
- `Content-Type: application/json`\

**Steps in Postman:**

1. Set the method to `GET`.
2. Enter the URL: `<API_BASE_URL>/api/stats`.
3. Go to the `Headers` tab and add:
   - `Authorization: Bearer <your-jwt-token>`
   - `Content-Type: application/json`
4. Click `Send`.

**Expected Response:**\
**Status:** 200 OK\
**Body:**

```json
{
    "total_items": "item numbers",
    "total_categories": "total_categories",
    "low_stock": "low_stock item numbers",
    "total_orders_placed": "total_orders_placed",
    "total_vendors": "total_vendors",
}
```
**Error Cases:**

- **No Token Found:** If you are missing the JWT Token:\
  **Response:**\
  **Status:** 404 Not Found\
  **Body:**

```json
  {
    "error": "Failed to Fetch"
  }
```

## Conclusion

This documentation covers the API endpoints for managing notifications, logs, and inventory usage in the Inventory Management Dashboard. All endpoints require JWT authentication using the `Authorization` header. The API follows REST principles with standard HTTP methods (GET, POST, PUT, DELETE) and appropriate status codes for responses.

## Authentication

All endpoints in this API require JWT authentication. To authenticate:

1. Include the JWT token in the `Authorization` header of your requests:
   - `Authorization: Bearer <your-jwt-token>`
2. If authentication fails, you will receive a 401 Unauthorized response.

## Common Response Codes

- **200 OK:** The request was successful.
- **201 Created:** A new resource was successfully created.
- **400 Bad Request:** Missing or invalid parameters.
- **401 Unauthorized:** Authentication failed.
- **404 Not Found:** The requested resource does not exist.
- **500 Internal Server Error:** An unexpected error occurred on the server.

## Testing with Postman

This documentation provides step-by-step instructions for testing each endpoint using Postman. Ensure you have valid JWT tokens and properly formatted request bodies as shown in the examples.

## Contact

For any issues or questions regarding the API, please contact the API development team at `rjaswal1634@outlook.com`, `ritikatheeng2002@gmail.com` and `shibampokerail@gmail.com`.