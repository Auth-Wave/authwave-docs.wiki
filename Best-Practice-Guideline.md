# Best Practice Guideline

Here is the recommended modular approach to set up Auth Wave authentication methods in your application via an abstraction layer.

1. Create a new file named `authService.ts` in your project directory.

2. Import the `AuthService` class from the Auth Wave SDK and initialize it with your project ID and project key.

   ```typescript
   // authService.ts
   import { AuthService } from "authwave-sdk";
   ```

3. Initialize the `AuthService` instance with your project ID and project key (**NOTE:** Create a new project in the [Auth Wave Developer Console](https://dashboard.authwave.com/) to get your project ID and project key).

   ```typescript
   // authService.ts
   const authService = new AuthService(
     "<your-project-id>",
     "<your-project-key>"
   );
   ```

   >**Note**: For security reasons, it is highly recommended to store your project ID and project key in environment variables. Avoid hardcoding these values directly in your code. Additionally, make sure to change your project key frequently to enhance security.

4. Export the `authService` object from the file so that it can be imported and used in other parts of your application.

   ```typescript
   // authService.ts
   export { authService };
   ```

5. Example usage of the `authService` object in a React component:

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
