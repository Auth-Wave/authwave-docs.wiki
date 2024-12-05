# API Reference

## User Endpoints

- **Create Account**: `/api/v1/user/create`
- **Delete Account**: `/api/v1/user/delete`
- **Get Current User**: `/api/v1/user/`

## Authentication Endpoints

- **Password Login**: `/api/v1/user/auth/session/create`
- **OTP Login**: `/api/v1/user/auth/otp-on-email`
- **Magic URL Login**: `/api/v1/user/auth/magic-url`

## Admin Endpoints

- **Create Admin Account**: `/api/v1/admin/create`
- **Delete Admin Account**: `/api/v1/admin/delete`
- **Get Current Admin**: `/api/v1/admin/`

## Project Endpoints

- **Create Project**: `/api/v1/project/create`
- **Update Project**: `/api/v1/project/update`
- **Delete Project**: `/api/v1/project/delete`

Each endpoint requires specific headers and parameters. Refer to the SDK for integration details.
