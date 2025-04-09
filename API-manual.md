# Inventory Management Dashboard API User Manual



## Overview

This user manual provides detailed instructions on how to use the Inventory Management Dashboard API with Postman. The API is built using Flask and provides endpoints for managing various resources in a MongoDB database (`union_involvement`). The API is secured with JSON Web Tokens (JWT) and includes role-based access control (e.g., only `admin` users can manage users).

### Base URL

The base URL for the API is:
```
http://localhost:5001
```

### Authentication

Most endpoints require a JWT token for authentication. You must first authenticate using the `/api/login` endpoint to obtain a token, which will be used in the `Authorization` header for subsequent requests.

---

## Prerequisites

1. **Postman Installed**: Download and install Postman from [postman.com](https://www.postman.com/downloads/).
2. **Flask Server Running**:
   - Navigate to the `flask-backend` directory.
   - Run the server:
     ```bash
     python3 main.py
     ```
   - Ensure the server is running on http://localhost:5001.
3. **MongoDB Running**:
   - Ensure MongoDB is running on your system (e.g., mongod).
   - The database `union_involvement` should be accessible.
4. **Environment Variables**:
   - Ensure a `.env` file exists in the flask-backend directory with:
     ```
     MONGO_URI=mongodb://localhost:27017
     SECRET_KEY=your-secret-key
     SLACKBOT_API_KEY='a key'
     DB_NAME = 'your database name'
     ```

## Authentication: Obtaining a JWT Token

### Endpoint: `/api/login`

#### Description
Authenticates a user and returns a JWT token for use in subsequent requests.

#### Method
POST

#### URL
```
http://localhost:5001/api/login
```

#### Headers
Content-Type: application/json

#### Body (raw JSON)
```json
{
  "email": "email" #this email have to be in the database
}
```

#### Steps in Postman
1. Open Postman.
2. Create a new request.
3. Set the method to POST.
4. Enter the URL: http://localhost:5001/api/login.
5. Go to the Headers tab and add:
   - Key: Content-Type, Value: application/json
6. Go to the Body tab, select raw, and choose JSON from the dropdown.
7. Enter the body as shown above.
8. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

#### Error Cases
**Invalid Credentials**:
Body:
```json
{
  "email" : "wrong email"
}
```
Response:
Status: 401 Unauthorized
Body:
```json
{
  "error": "Invalid credentials"
}
```

#### Notes
Copy the access_token from the response. You'll need to include it in the Authorization header for all protected endpoints as `Bearer <token>`.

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

Each operation requires a JWT token in the Authorization header, except for `/api/login`. Some operations (e.g., managing users) are restricted to admin users.

### General Headers for Protected Endpoints
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json (for POST and PUT requests)

## 1. Users Collection

### 1.1 Create a User

#### Endpoint: `/api/users`

#### Description
Creates a new user in the Users collection. Restricted to admin users.

#### Method
POST

#### URL
```
http://localhost:5001/api/users
```

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "user",
  "slackId": "U1234567890"
}
```

#### Steps in Postman
1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/users.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 201 Created
Body:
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

#### Error Cases
**Missing Fields**:
Body:
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "user"
}
```
Response:
Status: 400 Bad Request
Body:
```json
{
  "error": "Missing required fields: name, email, role, slackId"
}
```

**Unauthorized**:
If the user is not an admin, the response will be:
Status: 403 Forbidden
Body:
```json
{
  "error": "Only admins can perform this action"
}
```

### 1.2 Read Users

#### Endpoint: `/api/users`

#### Description
Retrieves all users from the Users collection.

#### Method
GET

#### URL
```
http://localhost:5001/api/users
```

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/users.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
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

#### Error Cases
**Unauthorized**:
If no token is provided or the token is invalid:
Status: 401 Unauthorized
Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 1.3 Update a User

#### Endpoint: `/api/users/<id>`

#### Description
Updates an existing user in the Users collection. Restricted to admin users.

#### Method
PUT

#### URL
```
http://localhost:5001/api/users/<id>
```
Replace `<id>` with the _id of the user to update.

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "name": "Jane Doe",
  "slackId": "U9876543210"
}
```

#### Steps in Postman
1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/users/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "User updated successfully"
}
```

#### Error Cases
**User Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "User not found"
}
```

**Unauthorized**:
If the user is not an admin:
Status: 403 Forbidden
Body:
```json
{
  "error": "Only admins can perform this action"
}
```

### 1.4 Delete a User

#### Endpoint: `/api/users/<id>`

#### Description
Deletes a user from the Users collection. Restricted to admin users.

#### Method
DELETE

#### URL
```
http://localhost:5001/api/users/<id>
```
Replace `<id>` with the _id of the user to delete.

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/users/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "User deleted successfully"
}
```

#### Error Cases
**User Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "User not found"
}
```

**Unauthorized**:
If the user is not an admin:
Status: 403 Forbidden
Body:
```json
{
  "error": "Only admins can perform this action"
}
```

## 2. Vendors Collection

### 2.1 Create a Vendor

#### Endpoint: `/api/vendors`

#### Description
Creates a new vendor in the Vendors collection.

#### Method
POST

#### URL
```
http://localhost:5001/api/vendors
```

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "name": "Vendor Inc.",
  "contact": "vendor@example.com"
}
```

#### Steps in Postman
1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/vendors.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 201 Created
Body:
```json
{
  "_id": "some-object-id",
  "name": "Vendor Inc.",
  "contact": "vendor@example.com",
  "created_at": "2025-03-31T12:00:00Z"
}
```

#### Error Cases
**Missing Fields**:
Body:
```json
{
  "contact": "vendor@example.com"
}
```
Response:
Status: 400 Bad Request
Body:
```json
{
  "error": "Missing required field: name"
}
```

### 2.2 Read Vendors

#### Endpoint: `/api/vendors`

#### Description
Retrieves all vendors from the Vendors collection.

#### Method
GET

#### URL
```
http://localhost:5001/api/vendors
```

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/vendors.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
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

#### Error Cases
**Unauthorized**:
If no token is provided or the token is invalid:
Status: 401 Unauthorized
Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 2.3 Update a Vendor

#### Endpoint: `/api/vendors/<id>`

#### Description
Updates an existing vendor in the Vendors collection.

#### Method
PUT

#### URL
```
http://localhost:5001/api/vendors/<id>
```
Replace `<id>` with the _id of the vendor to update.

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "name": "Updated Vendor Inc.",
  "contact": "updated@example.com"
}
```

#### Steps in Postman
1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/vendors/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Vendor updated successfully"
}
```

#### Error Cases
**Vendor Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Vendor not found"
}
```

### 2.4 Delete a Vendor

#### Endpoint: `/api/vendors/<id>`

#### Description
Deletes a vendor from the Vendors collection.

#### Method
DELETE

#### URL
```
http://localhost:5001/api/vendors/<id>
```
Replace `<id>` with the _id of the vendor to delete.

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/vendors/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Vendor deleted successfully"
}
```

#### Error Cases
**Vendor Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Vendor not found"
}
```

## 3. InventoryItems Collection

### 3.1 Create an Inventory Item

#### Endpoint: `/api/inventory-items`

#### Description
Creates a new inventory item in the InventoryItems collection.

#### Method
POST

#### URL
```
http://localhost:5001/api/inventory-items
```

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "name": "Item A",
  "quantity": 100,
  "location": "Warehouse 1"
}
```

#### Steps in Postman
1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/inventory-items.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 201 Created
Body:
```json
{
  "_id": "some-object-id",
  "name": "Item A",
  "quantity": 100,
  "location": "Warehouse 1",
  "created_at": "2025-03-31T12:00:00Z"
}
```

#### Error Cases
**Missing Fields**:
Body:
```json
{
  "name": "Item A",
  "location": "Warehouse 1"
}
```
Response:
Status: 400 Bad Request
Body:
```json
{
  "error": "Missing required fields: name, quantity, location"
}
```

### 3.2 Read Inventory Items

#### Endpoint: `/api/inventory-items`

#### Description
Retrieves all inventory items from the InventoryItems collection.

#### Method
GET

#### URL
```
http://localhost:5001/api/inventory-items
```

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/inventory-items.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
[
  {
    "_id": "some-object-id",
    "name": "Item A",
    "quantity": 100,
    "location": "Warehouse 1",
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

#### Error Cases
**Unauthorized**:
If no token is provided or the token is invalid:
Status: 401 Unauthorized
Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 3.3 Update an Inventory Item

#### Endpoint: `/api/inventory-items/<id>`

#### Description
Updates an existing inventory item in the InventoryItems collection.

#### Method
PUT

#### URL
```
http://localhost:5001/api/inventory-items/<id>
```
Replace `<id>` with the _id of the inventory item to update.

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "quantity": 150,
  "location": "Warehouse 2"
}
```

#### Steps in Postman
1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/inventory-items/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Inventory item updated successfully"
}
```

#### Error Cases
**Inventory Item Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Inventory item not found"
}
```

### 3.4 Delete an Inventory Item

#### Endpoint: `/api/inventory-items/<id>`

#### Description
Deletes an inventory item from the InventoryItems collection.

#### Method
DELETE

#### URL
```
http://localhost:5001/api/inventory-items/<id>
```
Replace `<id>` with the _id of the inventory item to delete.

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/inventory-items/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Inventory item deleted successfully"
}
```

#### Error Cases
**Inventory Item Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Inventory item not found"
}
```

## 4. Orders Collection

### 4.1 Create an Order

#### Endpoint: `/api/orders`

#### Description
Creates a new order in the Orders collection.

#### Method
POST

#### URL
```
http://localhost:5001/api/orders
```

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "itemId": "some-item-id",
  "vendorId": "some-vendor-id",
  "quantity": 10,
  "status": "pending"
}
```

#### Steps in Postman
1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/orders.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 201 Created
Body:
```json
{
  "_id": "some-object-id",
  "itemId": "some-item-id",
  "vendorId": "some-vendor-id",
  "quantity": 10,
  "status": "pending",
  "created_at": "2025-03-31T12:00:00Z"
}
```

#### Error Cases
**Missing Fields**:
Body:
```json
{
  "itemId": "some-item-id",
  "quantity": 10
}
```
Response:
Status: 400 Bad Request
Body:
```json
{
  "error": "Missing required fields: itemId, vendorId, quantity, status"
}
```

### 4.2 Read Orders

#### Endpoint: `/api/orders`

#### Description
Retrieves all orders from the Orders collection.

#### Method
GET

#### URL
```
http://localhost:5001/api/orders
```

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/orders.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
[
  {
    "_id": "some-object-id",
    "itemId": "some-item-id",
    "vendorId": "some-vendor-id",
    "quantity": 10,
    "status": "pending",
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

#### Error Cases
**Unauthorized**:
If no token is provided or the token is invalid:
Status: 401 Unauthorized
Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 4.3 Update an Order

#### Endpoint: `/api/orders/<id>`

#### Description
Updates an existing order in the Orders collection.

#### Method
PUT

#### URL
```
http://localhost:5001/api/orders/<id>
```
Replace `<id>` with the _id of the order to update.

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "quantity": 20,
  "status": "shipped"
}
```

#### Steps in Postman
1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/orders/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Order updated successfully"
}
```

#### Error Cases
**Order Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Order not found"
}
```

### 4.4 Delete an Order

#### Endpoint: `/api/orders/<id>`

#### Description
Deletes an order from the Orders collection.

#### Method
DELETE

#### URL
```
http://localhost:5001/api/orders/<id>
```
Replace `<id>` with the _id of the order to delete.

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/orders/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Order deleted successfully"
}
```

#### Error Cases
**Order Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Order not found"
}
```

## 5. VendorItems Collection

### 5.1 Create a Vendor Item

#### Endpoint: `/api/vendor-items`

#### Description
Creates a new vendor item in the VendorItems collection.

#### Method
POST

#### URL
```
http://localhost:5001/api/vendor-items
```

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "vendorId": "some-vendor-id",
  "itemId": "some-item-id",
  "price": 19.99
}
```

#### Steps in Postman
1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/vendor-items.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 201 Created
Body:
```json
{
  "_id": "some-object-id",
  "vendorId": "some-vendor-id",
  "itemId": "some-item-id",
  "price": 19.99,
  "created_at": "2025-03-31T12:00:00Z"
}
```

#### Error Cases
**Missing Fields**:
Body:
```json
{
  "vendorId": "some-vendor-id",
  "price": 19.99
}
```
Response:
Status: 400 Bad Request
Body:
```json
{
  "error": "Missing required fields: vendorId, itemId, price"
}
```

### 5.2 Read Vendor Items

#### Endpoint: `/api/vendor-items`

#### Description
Retrieves all vendor items from the VendorItems collection.

#### Method
GET

#### URL
```
http://localhost:5001/api/vendor-items
```

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/vendor-items.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
[
  {
    "_id": "some-object-id",
    "vendorId": "some-vendor-id",
    "itemId": "some-item-id",
    "price": 19.99,
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

#### Error Cases
**Unauthorized**:
If no token is provided or the token is invalid:
Status: 401 Unauthorized
Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 5.3 Update a Vendor Item

#### Endpoint: `/api/vendor-items/<id>`

#### Description
Updates an existing vendor item in the VendorItems collection.

#### Method
PUT

#### URL
```
http://localhost:5001/api/vendor-items/<id>
```
Replace `<id>` with the _id of the vendor item to update.

#### Headers
- Authorization: Bearer <your-jwt-token>
- Content-Type: application/json

#### Body (raw JSON)
```json
{
  "price": 24.99
}
```

#### Steps in Postman
1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/vendor-items/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Vendor item updated successfully"
}
```

#### Error Cases
**Vendor Item Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Vendor item not found"
}
```

### 5.4 Delete a Vendor Item

#### Endpoint: `/api/vendor-items/<id>`

#### Description
Deletes a vendor item from the VendorItems collection.

#### Method
DELETE

#### URL
```
http://localhost:5001/api/vendor-items/<id>
```
Replace `<id>` with the _id of the vendor item to delete.

#### Headers
Authorization: Bearer <your-jwt-token>

#### Steps in Postman
1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/vendor-items/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

#### Expected Response
Status: 200 OK
Body:
```json
{
  "message": "Vendor item deleted successfully"
}
```

#### Error Cases
**Vendor Item Not Found**:
If the specified _id does not exist:
Status: 404 Not Found
Body:
```json
{
  "error": "Vendor item not found"
}
```

## 6. Notifications Collection

### 6.1 Create a Notification

**Endpoint:** `/api/notifications`

**Description:** Creates a new notification in the Notifications collection.

**Method:** `POST`

**URL:** `http://localhost:5001/api/notifications`

**Headers:**
```
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

**Body (raw JSON):**
```json
{
  "message": "New notification message"
}
```

**Steps in Postman:**

1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/notifications.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

**Expected Response:**

Status: 201 Created

Body:
```json
{
  "_id": "some-object-id",
  "message": "New notification message",
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

Missing Fields:

Body:
```json
{}
```

Response:
Status: 400 Bad Request

Body:
```json
{
  "error": "Missing required field: message"
}
```

### 6.2 Read Notifications

**Endpoint:** `/api/notifications`

**Description:** Retrieves all notifications from the Notifications collection.

**Method:** `GET`

**URL:** `http://localhost:5001/api/notifications`

**Headers:**
```
Authorization: Bearer <your-jwt-token>
```

**Steps in Postman:**

1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/notifications.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
[
  {
    "_id": "some-object-id",
    "message": "New notification message",
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

Unauthorized:

If no token is provided or the token is invalid:

Status: 401 Unauthorized

Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 6.3 Update a Notification

**Endpoint:** `/api/notifications/<id>`

**Description:** Updates an existing notification in the Notifications collection.

**Method:** `PUT`

**URL:** `http://localhost:5001/api/notifications/<id>`

Replace `<id>` with the _id of the notification to update.

**Headers:**
```
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

**Body (raw JSON):**
```json
{
  "message": "Updated notification message"
}
```

**Steps in Postman:**

1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/notifications/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
{
  "message": "Notification updated successfully"
}
```

**Error Cases:**

Notification Not Found:

If the specified _id does not exist:

Status: 404 Not Found

Body:
```json
{
  "error": "Notification not found"
}
```

### 6.4 Delete a Notification

**Endpoint:** `/api/notifications/<id>`

**Description:** Deletes a notification from the Notifications collection.

**Method:** `DELETE`

**URL:** `http://localhost:5001/api/notifications/<id>`

Replace `<id>` with the _id of the notification to delete.

**Headers:**
```
Authorization: Bearer <your-jwt-token>
```

**Steps in Postman:**

1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/notifications/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
{
  "message": "Notification deleted successfully"
}
```

**Error Cases:**

Notification Not Found:

If the specified _id does not exist:

Status: 404 Not Found

Body:
```json
{
  "error": "Notification not found"
}
```

## 7. Logs Collection

### 7.1 Create a Log

**Endpoint:** `/api/logs`

**Description:** Creates a new log in the Logs collection.

**Method:** `POST`

**URL:** `http://localhost:5001/api/logs`

**Headers:**
```
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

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

1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/logs.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

**Expected Response:**

Status: 201 Created

Body:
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

Missing Fields:

Body:
```json
{
  "userId": "some-user-id",
  "details": {
    "key": "value"
  }
}
```

Response:

Status: 400 Bad Request

Body:
```json
{
  "error": "Missing required fields: userId, action"
}
```

### 7.2 Read Logs

**Endpoint:** `/api/logs`

**Description:** Retrieves all logs from the Logs collection.

**Method:** `GET`

**URL:** `http://localhost:5001/api/logs`

**Headers:**
```
Authorization: Bearer <your-jwt-token>
```

**Steps in Postman:**

1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/logs.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

**Expected Response:**

Status: 200 OK

Body:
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

Unauthorized:

If no token is provided or the token is invalid:

Status: 401 Unauthorized

Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 7.3 Update a Log

**Endpoint:** `/api/logs/<id>`

**Description:** Updates an existing log in the Logs collection.

**Method:** `PUT`

**URL:** `http://localhost:5001/api/logs/<id>`

Replace `<id>` with the _id of the log to update.

**Headers:**
```
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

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

1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/logs/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
{
  "message": "Log updated successfully"
}
```

**Error Cases:**

Log Not Found:

If the specified _id does not exist:

Status: 404 Not Found

Body:
```json
{
  "error": "Log not found"
}
```

### 7.4 Delete a Log

**Endpoint:** `/api/logs/<id>`

**Description:** Deletes a log from the Logs collection.

**Method:** `DELETE`

**URL:** `http://localhost:5001/api/logs/<id>`

Replace `<id>` with the _id of the log to delete.

**Headers:**
```
Authorization: Bearer <your-jwt-token>
```

**Steps in Postman:**

1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/logs/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
{
  "message": "Log deleted successfully"
}
```

**Error Cases:**

Log Not Found:

If the specified _id does not exist:

Status: 404 Not Found

Body:
```json
{
  "error": "Log not found"
}
```

## 8. InventoryUsage Collection

### 8.1 Create an Inventory Usage Record

**Endpoint:** `/api/inventory-usage`

**Description:** Creates a new inventory usage record in the InventoryUsage collection.

**Method:** `POST`

**URL:** `http://localhost:5001/api/inventory-usage`

**Headers:**
```
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

**Body (raw JSON):**
```json
{
  "itemId": "some-item-id",
  "userId": "some-user-id",
  "quantityUsed": 5
}
```

**Steps in Postman:**

1. Set the method to POST.
2. Enter the URL: http://localhost:5001/api/inventory-usage.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

**Expected Response:**

Status: 201 Created

Body:
```json
{
  "_id": "some-object-id",
  "itemId": "some-item-id",
  "userId": "some-user-id",
  "quantityUsed": 5,
  "created_at": "2025-03-31T12:00:00Z"
}
```

**Error Cases:**

Missing Fields:

Body:
```json
{
  "itemId": "some-item-id",
  "quantityUsed": 5
}
```

Response:

Status: 400 Bad Request

Body:
```json
{
  "error": "Missing required fields: itemId, userId, quantityUsed"
}
```

### 8.2 Read Inventory Usage Records

**Endpoint:** `/api/inventory-usage`

**Description:** Retrieves all inventory usage records from the InventoryUsage collection.

**Method:** `GET`

**URL:** `http://localhost:5001/api/inventory-usage`

**Headers:**
```
Authorization: Bearer <your-jwt-token>
```

**Steps in Postman:**

1. Set the method to GET.
2. Enter the URL: http://localhost:5001/api/inventory-usage.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
[
  {
    "_id": "some-object-id",
    "itemId": "some-item-id",
    "userId": "some-user-id",
    "quantityUsed": 5,
    "created_at": "2025-03-31T12:00:00Z"
  }
]
```

**Error Cases:**

Unauthorized:

If no token is provided or the token is invalid:

Status: 401 Unauthorized

Body:
```json
{
  "msg": "Missing Authorization Header"
}
```

### 8.3 Update an Inventory Usage Record

**Endpoint:** `/api/inventory-usage/<id>`

**Description:** Updates an existing inventory usage record in the InventoryUsage collection.

**Method:** `PUT`

**URL:** `http://localhost:5001/api/inventory-usage/<id>`

Replace `<id>` with the _id of the inventory usage record to update.

**Headers:**
```
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

**Body (raw JSON):**
```json
{
  "quantityUsed": 10
}
```

**Steps in Postman:**

1. Set the method to PUT.
2. Enter the URL: http://localhost:5001/api/inventory-usage/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
   - Content-Type: application/json
4. Go to the Body tab, select raw, choose JSON, and enter the body as shown above.
5. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
{
  "message": "Inventory usage record updated successfully"
}
```

**Error Cases:**

Inventory Usage Record Not Found:

If the specified _id does not exist:

Status: 404 Not Found

Body:
```json
{
  "error": "Inventory usage record not found"
}
```

### 8.4 Delete an Inventory Usage Record

**Endpoint:** `/api/inventory-usage/<id>`

**Description:** Deletes an inventory usage record from the InventoryUsage collection.

**Method:** `DELETE`

**URL:** `http://localhost:5001/api/inventory-usage/<id>`

Replace `<id>` with the _id of the inventory usage record to delete.

**Headers:**
```
Authorization: Bearer <your-jwt-token>
```

**Steps in Postman:**

1. Set the method to DELETE.
2. Enter the URL: http://localhost:5001/api/inventory-usage/<id>.
3. Go to the Headers tab and add:
   - Authorization: Bearer <your-jwt-token>
4. Click Send.

**Expected Response:**

Status: 200 OK

Body:
```json
{
  "message": "Inventory usage record deleted successfully"
}
```

**Error Cases:**

Inventory Usage Record Not Found:

If the specified _id does not exist:

Status: 404 Not Found

Body:
```json
{
  "error": "Inventory usage record not found"
}
```

## Conclusion

This documentation covers the API endpoints for managing notifications, logs, and inventory usage in the Inventory Management Dashboard. All endpoints require JWT authentication using the Authorization header. The API follows REST principles with standard HTTP methods (GET, POST, PUT, DELETE) and appropriate status codes for responses.

## Authentication

All endpoints in this API require JWT authentication. To authenticate:

1. Include the JWT token in the Authorization header of your requests:
   - `Authorization: Bearer <your-jwt-token>`
2. If authentication fails, you will receive a 401 Unauthorized response.

## Common Response Codes

- **200 OK**: The request was successful
- **201 Created**: A new resource was successfully created
- **400 Bad Request**: Missing or invalid parameters
- **401 Unauthorized**: Authentication failed
- **404 Not Found**: The requested resource does not exist
- **500 Internal Server Error**: An unexpected error occurred on the server

## Testing with Postman

This documentation provides step-by-step instructions for testing each endpoint using Postman. Ensure you have valid JWT tokens and properly formatted request bodies as shown in the examples.

## Contact

For any issues or questions regarding the API, please contact the API development team at rjaswal1634@outlook.com.