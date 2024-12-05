## Admin Account
1. Head over to the [Auth Wave Developer Console](https://authwave.com/console), create your admin account and start a new project. After successful project creation, copy the Project-ID and Project-Key from the project page.

2. Create a `.env` file in the root directory of your project and paste the project credentials
```typescript
// .env file

AUTHWAVE_PROJECT_ID = "<your-project-id>"
AUTHWAVE_PROJECT_KEY = "<your-project-key>"
```
   >**NOTE**: For security reasons, it is highly recommended to store your project ID and project key in environment variables. Avoid hardcoding these values directly in your code. Additionally, make sure to change your Project-Key frequently to enhance security.

## Installation

Install the AuthWave SDK using npm:

```bash
npm install authwave-sdk
```

## Usage in a React project

Here is a modular and recommended approach to set up authentication methods in your application.

1. Create a new file named `authService.ts` in your project directory.

   ```typescript
   // authService.ts

   import { AuthService } from "authwave-sdk";

   const authService = new AuthService(
     "<your-project-id>",
     "<your-project-key>"
   );

   export default authService;
   ```

2. Example usage of the `authService` object in a React component:

   ```typescript
   // SampleComponent.tsx

   import React, { useState } from "react";
   import { authService } from "./authService";

   const SampleComponent: React.FC = () => {
     const [username, setUsername] = useState("");
     const [email, setEmail] = useState("");
     const [password, setPassword] = useState("");

    /* ---------------------------------------------------------------- */
    // Method to create a new user-account
     const handleCreateAccount = async () => {
       try {
         const response = await authService.createAccount(
           username,
           email,
           password
         );
         console.log("Account created successfully:", response);
       } catch (error) {
         console.error("Error creating account:", error);
       }
     };
    /* ---------------------------------------------------------------- */

     return (
       <div>
         <h2>Create Account</h2>
         <input
           type="text"
           placeholder="Username"
           value={username}
           onChange={(e) => setUsername(e.target.value)}
         />
         <input
           type="email"
           placeholder="Email"
           value={email}
           onChange={(e) => setEmail(e.target.value)}
         />
         <input
           type="password"
           placeholder="Password"
           value={password}
           onChange={(e) => setPassword(e.target.value)}
         />
         <button onClick={handleCreateAccount}>Create Account</button>
       </div>
     );
   };

   export default SampleComponent;
   ```
>*For detailed information about other SDK methods offered in the AuthService class, head over to [SDK-Integration](SDK-Integration)*
