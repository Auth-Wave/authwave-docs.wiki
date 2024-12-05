## 1. User Account Management

### 1.1 **Create Account**: Register a new user.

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

### 1.2 **Delete Account**: Delete the current user's account.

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

### 1.3 **Get Current User**: Retrieve the current user's details.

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

## 2. Authentication

### 2.1 **Password Login**: Log in using email and password.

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

### 2.2 **OTP Login**: Initiate and complete OTP login.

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

### 2.3 **Magic URL Login**: Initiate and complete Magic URL login.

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

## 3. Session Management

### 3.1 **Refresh Access Token**: Refresh the user's access token.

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

### 3.2 **Logout**: Log out the current user.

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

### 3.3 **Get All Sessions**: Retrieve all sessions for the current user.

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

### 3.4 **Delete Session by ID**: Delete a specific session by its ID.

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

### 3.5 **Delete All Sessions**: Delete all sessions for the current user.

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

## 4. Account Verification

### 4.1 **Initiate Verification**: Send a verification email to the user.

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

### 4.2 **Complete Verification**: Complete the email verification process.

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

## 5. Password Reset

### 5.1 **Initiate Password Reset**: Send a password reset email to the user.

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

### 5.2 **Complete Password Reset**: Complete the password reset process.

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

## 6. Security Logs

### 6.1 **Get All User Logs**: Retrieve all security logs for the current user.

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

### 6.2 **Get User Logs by Event Code**: Retrieve logs filtered by event code.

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
