## Installation

Install the AuthWave SDK using npm:

```bash
npm install authwave-sdk
```

## Setup in a React Application (A modular approach)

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
   >**Note**: For security reasons, it is highly recommended to store your project ID and project key in environment variables. Avoid hardcoding these values directly in your code. Additionally, make sure to change your project key frequently to enhance security.

2. Example usage of the `authService` object in a React component:

   ```typescript
   // SampleComponent.tsx
   import React, { useState } from "react";
   import { authService } from "./authService";

   const SampleComponent: React.FC = () => {
     const [username, setUsername] = useState("");
     const [email, setEmail] = useState("");
     const [password, setPassword] = useState("");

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

