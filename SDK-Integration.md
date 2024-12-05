# AuthWave SDK Integration Guide

## Installation

Install the AuthWave SDK using npm:

```bash
npm install authwave-sdk
```

## Setup in a React Application

1. **Import the SDK**: Import the `AuthService` class from the SDK in your React component or service file.

    ```typescript
    import { AuthService } from 'authwave-sdk';
    ```

2. **Initialize the AuthService**: Create an instance of `AuthService` with your `projectId` and `projectKey`.

    ```typescript
    const authService = new AuthService('your-project-id', 'your-project-key');
    ```

**Note**: [Here](./Best-Practice-Guideline.md) is the recommended modular approach to set up Auth Wave authentication methods in your application via an abstraction layer.

## Using the SDK Methods

### User Account Management

- **Create Account**: Register a new user.

    ```typescript
    const createAccount = async () => {
      try {
        const response = await authService.createAccount('username', 'email@example.com', 'password');
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Delete Account**: Delete the current user's account.

    ```typescript
    const deleteAccount = async () => {
      try {
        const response = await authService.deleteAccount();
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Get Current User**: Retrieve the current user's details.

    ```typescript
    const getCurrentUser = async () => {
      try {
        const user = await authService.getCurrentUser();
        console.log(user);
      } catch (error) {
        console.error(error);
      }
    };
    ```

### Authentication

- **Password Login**: Log in using email and password.

    ```typescript
    const passwordLogin = async () => {
      try {
        const response = await authService.passwordLogin('username', 'email@example.com', 'password');
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **OTP Login**: Initiate and complete OTP login.

    ```typescript
    const initiateOtpLogin = async () => {
      try {
        const response = await authService.otpLogin.init('email@example.com');
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };

    const completeOtpLogin = async () => {
      try {
        const response = await authService.otpLogin.complete('email@example.com', 'otp-token');
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Magic URL Login**: Initiate and complete Magic URL login.

    ```typescript
    const initiateMagicUrlLogin = async () => {
      try {
        const response = await authService.magicURLLogin.init('email@example.com', 'base-link');
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };

    const completeMagicUrlLogin = async () => {
      try {
        const response = await authService.magicURLLogin.complete('email@example.com', 'magic-url-token');
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

### Session Management

- **Refresh Access Token**: Refresh the user's access token.

    ```typescript
    const refreshAccessToken = async () => {
      try {
        const response = await authService.refreshAccessToken();
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Logout**: Log out the current user.

    ```typescript
    const logout = async () => {
      try {
        const response = await authService.logout();
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Get All Sessions**: Retrieve all sessions for the current user.

    ```typescript
    const getAllSessions = async () => {
      try {
        const sessions = await authService.getAllSessions();
        console.log(sessions);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Delete Session by ID**: Delete a specific session by its ID.

    ```typescript
    const deleteSessionById = async (sessionId: string) => {
      try {
        const response = await authService.deleteSessionById(sessionId);
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Delete All Sessions**: Delete all sessions for the current user.

    ```typescript
    const deleteAllSessions = async () => {
      try {
        const response = await authService.deleteAllSessions();
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

### Account Verification

- **Initiate Verification**: Send a verification email to the user.

    ```typescript
    const initiateVerification = async (baseLink: string) => {
      try {
        const response = await authService.accountVerification.init(baseLink);
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Complete Verification**: Complete the email verification process.

    ```typescript
    const completeVerification = async (verificationToken: string) => {
      try {
        const response = await authService.accountVerification.complete(verificationToken);
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

### Password Reset

- **Initiate Password Reset**: Send a password reset email to the user.

    ```typescript
    const initiatePasswordReset = async (baseLink: string) => {
      try {
        const response = await authService.resetPassword.init(baseLink);
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Complete Password Reset**: Complete the password reset process.

    ```typescript
    const completePasswordReset = async (resetToken: string, newPassword: string) => {
      try {
        const response = await authService.resetPassword.complete(resetToken, newPassword);
        console.log(response);
      } catch (error) {
        console.error(error);
      }
    };
    ```

### Security Logs

- **Get All User Logs**: Retrieve all security logs for the current user.

    ```typescript
    const getAllUserLogs = async () => {
      try {
        const logs = await authService.getAllUserLogs({ page: 1, itemLimit: 10 });
        console.log(logs);
      } catch (error) {
        console.error(error);
      }
    };
    ```

- **Get User Logs by Event Code**: Retrieve logs filtered by event code.

    ```typescript
    const getUserLogsByEventCode = async (eventCode: string) => {
      try {
        const logs = await authService.getUserLogsByEventCode({ eventCode, page: 1, itemLimit: 10 });
        console.log(logs);
      } catch (error) {
        console.error(error);
      }
    };
    ```
