# 🔐 Auth Service

Authentication & authorization microservice for the Spring Microservices Shop Application.  
All protected endpoints use **cookie-based authentication** – tokens are issued as HTTP-only cookies.


## 📑 API Endpoints Overview

| Method | Endpoint           | Description                                  | Auth Required |
|--------|--------------------|----------------------------------------------|---------------|
| `POST` | `/signup`          | Register a new user                          | ❌ |
| `POST` | `/signin`          | Authenticate user and issue auth cookie      | ❌ |
| `POST` | `/refresh-token`   | Refresh access token (using cookie)          | ✅ |
| `POST` | `/verify`          | Verify email/phone with OTP                  | ❌ |
| `GET`  | `/role`            | Get roles of the current user                | ✅ |
| `POST` | `/resend-otp`      | Resend OTP for verification                  | ❌ |
| `POST` | `/forgot-password` | Initiate password reset (send OTP/link)      | ❌ |
| `POST` | `/reset-password`  | Reset password using OTP                     | ❌ |
| `POST` | `/change-password` | Change password (current → new, via cookie)  | ✅ |
| `GET`  | `/me`              | Get profile of the current user              | ✅ |


## 📖 API Reference

### 📝 Signup
```http
POST /signup
````

**Request Body:**

```json
{
  "username": "johndoe",
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Password123!",
  "role": "USER"
}
```

### 🔑 Signin

```http
POST /signin
```

**Request Body:**

```json
{
  "username": "johndoe",
  "password": "Password123!"
}
```

**Response:** HTTP-only cookie with token.


### ♻ Refresh Token

```http
POST /refresh-token
```

Refreshes access token using the **auth cookie**.

✅ Cookie required.
No request body.


### ✅ Verify Account

```http
POST /verify
```

**Request Body:**

```json
{
  "username": "johndoe",
  "verificationCode": "123456"
}
```


### 🔁 Resend OTP

```http
POST /resend-otp
```

**Request Body:**

```json
{
  "email": "john@example.com"
}
```


### 🔒 Forgot Password

```http
POST /forgot-password
```

**Request Body:**

```json
{
  "email": "john@example.com"
}
```


### 🔑 Reset Password

```http
POST /reset-password
```

**Request Body:**

```json
{
  "email": "john@example.com",
  "verificationCode": "123456",
  "newPassword": "NewPassword123!"
}
```


### 🔄 Change Password

```http
POST /change-password
```

✅ Cookie required.

**Request Body:**

```json
{
  "currentPassword": "Password123!",
  "newPassword": "NewPassword123!"
}
```


### 🛡 Get Roles

```http
GET /role
```

✅ Cookie required.
No request parameters.

**Response Example:**

```json
{
  "roles": ["USER", "ADMIN"]
}
```


### 👤 Get Current User

```http
GET /me
```

✅ Cookie required.
No request parameters.

**Response Example:**

```json
{
  "id": "12345",
  "username": "johndoe",
  "name": "John Doe",
  "email": "john@example.com",
  "roles": ["USER"]
}
```

## Author
[Vikas Singh](https://xanderbilla.com)