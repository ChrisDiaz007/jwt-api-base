# Rails 8 JWT API Base

A production-ready Rails 8 API template with JWT
authentication using Devise and devise-jwt.

## What's included

- Rails 8.1 API only mode
- PostgreSQL
- Devise 5.0 + devise-jwt 0.11
- JTI token revocation
- jsonapi-serializer
- Role-based authorization (user/admin)
- CORS configured
- Versioned routes (api/v1)

## Rails 8 specific fixes included

- RackSessionFix concern NOT needed
- Uses `store: false` on Warden scope instead
- `respond_to_on_destroy` uses `*args` (Devise 5.0 breaking change)
- Dedicated `devise_jwt_secret_key` separate from `secret_key_base`

## Setup

### 1. Clone and rename
Find and replace `JwtApiBase` with `YourAppName` across
all files using your editor.

Update `config/database.yml` with your app name:
- jwt_api_base_development → your_app_development
- jwt_api_base_test → your_app_test
- jwt_api_base_production → your_app_production

### 2. Install dependencies
bundle install

### 3. Set up credentials
EDITOR="code --wait" rails credentials:edit

Add the following — generate each with `rails secret`:
secret_key_base: your_generated_secret
devise_jwt_secret_key: your_generated_secret

### 4. Set up database
rails db:create db:migrate

### 5. Start server
rails s

## Endpoints

POST   /api/v1/signup   - Register new user
POST   /api/v1/login    - Login, returns JWT in Authorization header
DELETE /api/v1/logout   - Logout, revokes JWT via JTI

## Authentication

JWT is returned in the Authorization response header on login:
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

Include it in subsequent requests:
Authorization: Bearer your_token_here

## JWT Payload

{
  "jti": "unique-token-id",
  "sub": "user-id",
  "scp": "user",
  "email": "user@example.com",
  "role": "user",
  "iat": issued-at-timestamp,
  "exp": expiry-timestamp
}

## Roles

User model has enum role: { user: 0, admin: 1 }

Change a user's role:
user.update!(role: :admin, jti: SecureRandom.uuid)

Note: JTI is rotated alongside role change to force
re-login with updated token.

## Adding resources

Generate a model:
rails g model Post title:string body:text user:references

Generate a controller:
rails g controller api/v1/posts

Inherit from ApplicationController to require authentication:
class Api::V1::PostsController < ApplicationController
  before_action :authenticate_user!
end

## Testing with Postman

Signup:
POST http://localhost:3000/api/v1/signup
Content-Type: application/json
{
  "user": {
    "email": "test@example.com",
    "password": "password123",
    "password_confirmation": "password123"
  }
}

Login:
POST http://localhost:3000/api/v1/login
Content-Type: application/json
{
  "user": {
    "email": "test@example.com",
    "password": "password123"
  }
}

Copy the Authorization header from the login response.

Logout:
DELETE http://localhost:3000/api/v1/logout
Authorization: Bearer your_token_here

## Dependencies

- ruby 3.3.5
- rails 8.1.3
- devise 5.0.3
- devise-jwt 0.11.0
- jsonapi-serializer 2.2.0
- rack-cors 3.0.0
