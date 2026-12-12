
# Backend API Documentation

The backend is organized into **18 Django applications**, each responsible for a specific area of the system and its own API endpoints. Here each app's documentation is provided.

## 1. Accounts

- **Name:** `accounts`

### 1.1. Authentication

- **Endpoint:** `/api/auth/`
- **Providers:** Google, Facebook, Clerk (Email OTP).
- **HTTP Method:** `POST`

#### Request Data Format

**Headers:**

```http
Authorization: Bearer <provider_token>
Content-Type: application/json
```

**Bearer provider_token:** Google authorization code, Facebook authorization code, Clerk session token.

**Request Body:**

```json
{
    "provider": "google or facebook or clerk",
    "device": {
        "device": "<device_platform>",
        "browser": "<browser_user_agent>",
        "operating_system": "<operating_system>"
    }
}
```

#### Request Fields

| Field | Type | Description |
|---|---|---|
| `provider` | String | Authentication provider: `google`, `facebook`, `clerk`. |
| `device` | Object | Contains device information. |
| `device.device` | String | Device type or platform. |
| `device.browser` | String | Browser user-agent string. |
| `device.operating_system` | String | Operating system information. |

#### Response

On successful authentication, the backend returns authentication tokens and user information.

```json
{
    "tokens": {
        "access": "<access_token>",
        "refresh": "<refresh_token>"
    },
    "email": "<user_email>",
    "first_name": "<first_name>",
    "last_name": "<last_name>",
    "new_user": false
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| `tokens` | Object | Contains authentication tokens. |
| `tokens.access` | String | JWT access token. |
| `tokens.refresh` | String | JWT refresh token. |
| `email` | String | Authenticated user's email address. |
| `first_name` | String | User's first name. |
| `last_name` | String | User's last name. |
| `new_user` | Boolean | Indicates whether the user was newly registered. |


#### Testing Instructions

For testing purposes, open the following files:

- `backend/accounts/services/clerk_verification.py`
- `backend/accounts/services/google.py`
- `backend/accounts/services/facebook.py`

In each file:

1. Comment out the main authentication code.
2. Uncomment the temporary test code.
3. Run the authentication API request using the test credentials. For bearer token use `xxx`.

**Important:** Restore the main authentication code and comment out the test code before deploying to production.


---

### 1.2. Refresh Token

- **Endpoint:** `/api/refresh/`
- **HTTP Method:** `POST`

#### Request Data Format

**Headers:**

```http
Content-Type: application/json
```

**Request Body:**

```json
{
    "refresh": "<refresh_token>"
}
```

#### Request Fields

| Field | Type | Description |
|---|---|---|
| `refresh` | String | Refresh token to be used for generating new access and refresh tokens. |

#### Response

On successful token refresh, the backend returns a new access token.

```json
{
    "access": "<new_access_token>"
}
```

#### Response Fields
| Field | Type | Description |
|---|---|---|
| `access` | String | New JWT access token. |

---


### 1.3. Logout All

- **Endpoint:** `/api/logout-all/`
- **HTTP Method:** `POST`

#### Request Data Format

**Headers:**

```http
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Bearer access_token:** Valid JWT access token of the authenticated user.

**Request Body:**

No request body is required.

#### Response

On successful logout, the backend invalidates the user's authentication sessions across all devices.

```json
{
    "success": true,
    "message": "Logged out from all devices successfully."
}
```

#### Response Fields

- `success` (boolean): Indicates whether the logout operation was successful.
- `message` (string): A message confirming the logout action.

---

## 1.4. Profile

- **Name:** `profile`

### 1.4.1. Get Profile

- **Endpoint:** `/api/profile/`
- **HTTP Method:** `GET`

#### Request Data Format

**Headers:**

```http
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Bearer access_token:** Valid JWT access token of the authenticated user.

**Request Body:**

No request body is required.

#### Response

On successful retrieval, the backend returns the authenticated user's profile information.

```json
{
    "username": "admin",
    "first_name": "Nahid",
    "last_name": "Hassan",
    "avatar": null,
    "phone_number": "01930282768",
    "date_of_birth": "2004-05-26",
    "gender": "male",
    "address": "22",
    "city": "Dhaka",
    "country": "Bangladesh",
    "created_at": "2026-10-23T12:50:11.701125+06:00",
    "updated_at": "2026-10-23T12:57:23.508810+06:00"
}
```

#### Response Fields

- `username` (string): The username of the user.
- `first_name` (string): The first name of the user.
- `last_name` (string): The last name of the user.
- `avatar` (string or null): The URL of the user's avatar, or null if no avatar is available.
- `phone_number` (string): The phone number of the user.
- `date_of_birth` (string): The user's date of birth in `YYYY-MM-DD` format.
- `gender` (string): The gender of the user.
- `address` (string): The address of the user.
- `city` (string): The city of the user.
- `country` (string): The country of the user.
- `created_at` (string): The timestamp when the profile was created (ISO 8601).
- `updated_at` (string): The timestamp when the profile was last updated (ISO 8601).

---
