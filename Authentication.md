## Authentication Flow

1. User registers or logs in
2. Server issues an access token and a refresh token
3. Client uses the access token for authenticated requests
4. When the access token expires, the client uses the refresh token to obtain a new access token
5. If the refresh token is invalid or expired, the user must log in again

## Endpoints

### 1. Register

<details>
<summary>Click to view/hide register flow diagram</summary>
<div>
<img src="https://github.com/user-attachments/assets/972a90f4-3c70-40ab-aa4b-ccf06ac6afac" alt="Register flow diagram">
</div>
</details>

- URL: /auth/register
- Method: POST
- Request Body: Requires username, email, and password
- Response: User object
- Description: Creates a new user account. The username and email must be unique.

### 2. Login

<details>
<summary>Click to view/hide login flow diagram</summary>
<div>
<img src="https://github.com/user-attachments/assets/1551430b-8d35-4661-b61e-b3dfb2779800" alt="Login flow diagram">
</div>
</details>

- URL: /auth/login
- Method: POST
- Request Body: Requires username and password
- Response: Returns access_token, refresh_token, token_type, and expires_at
- Description: Authenticates a user and returns access and refresh tokens.

### 3. Refresh Token

<details>
<summary>Click to view/hide token refresh flow diagram</summary>
<div>
<img src="https://github.com/user-attachments/assets/fe737fc5-b050-4fe3-960b-377a50a9893f" alt="Token refresh flow diagram">
</div>
</details>

- URL: /auth/refresh
- Method: POST
- Request Body: Requires refresh_token
- Response: Same as login response
- Description: Uses a valid refresh token to obtain a new access token.

### 4. Logout

<details>
<summary>Click to view/hide logout flow diagram</summary>
<div>
<img src="https://github.com/user-attachments/assets/95af5aea-c580-4b2b-82aa-60b44313869f" alt="Logout flow diagram">
</div>
</details>

- URL: /auth/logout
- Method: POST
- Headers: Authorization: Bearer {access_token}
- Response: Message confirming logout
- Description: Invalidates the current access token, effectively logging out the user.

## Token Usage

- Include the access token in the Authorization header for authenticated requests
- The access token is typically valid for a short period (e.g., 15 minutes)
- Use the refresh token to obtain a new access token when it expires
- Store tokens securely on the client side (e.g., in secure HTTP-only cookies or encrypted local storage)

## Implementation Details

- Passwords are hashed using bcrypt before storage
- Tokens are JWT (JSON Web Tokens) signed with a secret key
- Refresh tokens are stored in the database and validated on each use
- Failed login attempts are logged and may trigger account lockouts (implement if not already in place)