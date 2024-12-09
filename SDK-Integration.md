## 1. User Account Management

#### 1.1 `createAccount`

```typescript
const createAccount = async () => {
  try {
    const response = await authService.createAccount(
      "username",
      "email@example.com",
      "password"
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

#### 1.2 `deleteAccount`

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

#### 1.3 `getCurrentUser`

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

#### 1.4 `updateAccount`

```typescript
const updateAccount = async () => {
  try {
    const response = await authService.updateAccount(
      "username",
      "email@example.com"
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

## 2. Authentication

#### 2.1 `passwordLogin`

```typescript
const passwordLogin = async () => {
  try {
    const response = await authService.passwordLogin(
      "username",
      "email@example.com",
      "password"
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

#### 2.2 (a) `otpLogin.init`

```typescript
const initiateOtpLogin = async () => {
  try {
    const response = await authService.otpLogin.init("email@example.com");
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

#### 2.2 (b) `otpLogin.complete`

```typescript
const completeOtpLogin = async () => {
  try {
    const response = await authService.otpLogin.complete(
      "email@example.com",
      "otp-token"
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

#### 2.3 (a) `magicURLLogin.init`

```typescript
const initiateMagicUrlLogin = async () => {
  try {
    const response = await authService.magicURLLogin.init(
      "email@example.com",
      "base-link"
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

#### 2.3 (b) `magicURLLogin.complete`

```typescript
const completeMagicUrlLogin = async () => {
  try {
    const response = await authService.magicURLLogin.complete(
      "email@example.com",
      "magic-url-token"
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

## 3. Session Management

#### 3.1 `refreshAccessToken`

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

#### 3.2 `logout`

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

#### 3.3 `getAllSessions`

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

#### 3.4 `deleteSessionById`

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

#### 3.5 `deleteAllSessions`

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

#### 4.1 `initiateVerification`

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

#### 4.2 `completeVerification`

```typescript
const completeVerification = async (verificationToken: string) => {
  try {
    const response = await authService.accountVerification.complete(
      verificationToken
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

## 5. Password Reset

#### 5.1 `initiatePasswordReset`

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

#### 5.2 `completePasswordReset`

```typescript
const completePasswordReset = async (
  resetToken: string,
  newPassword: string
) => {
  try {
    const response = await authService.resetPassword.complete(
      resetToken,
      newPassword
    );
    console.log(response);
  } catch (error) {
    console.error(error);
  }
};
```

## 6. Security Logs

#### 6.1 `getAllUserLogs`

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

#### 6.2 `getUserLogsByEventCode`

```typescript
const getUserLogsByEventCode = async (eventCode: string) => {
  try {
    const logs = await authService.getUserLogsByEventCode({
      eventCode,
      page: 1,
      itemLimit: 10,
    });
    console.log(logs);
  } catch (error) {
    console.error(error);
  }
};
```
