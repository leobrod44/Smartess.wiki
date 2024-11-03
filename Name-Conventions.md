# Website
To ensure readability, consistency, and maintainability in the web portion of our project (built with Next.js, Node.js, and Express.js), we have adopted specific naming conventions. Below are the common guidelines we will follow:

## Front End (Next.js)

### 1. File Naming

- **Components**: Use **PascalCase** for React component files.
  - Example:
    - ```Header.tsx``` for a header component.
    - ```UserProfile.tsx``` for a user profile component.

- **Routes**: Use **kebab-case** (all lowercase with dashes) for files representing routes within the relevant directories.
  - Example:
    - ```page.tsx``` → accessed via ```/```
    - ```about-us/page.tsx``` → accessed via ```/about-us```
    - ```user-profile/page.tsx``` → accessed via ```/user-profile```

- **Hooks and Utility Functions**: Use **camelCase** for utility files and custom hooks.
  - Example:
    - ```useAuth.ts``` for a custom hook handling authentication.
    - ```formatDate.ts``` for a utility function formatting dates.

- **API Routes**: Use **kebab-case** (all lowercase with dashes) for API routes.
  - Example:
    - ```/api/login.ts``` → accessed via ```/api/login```
    - ```/api/user/get-details.ts``` → accessed via ```/api/user/get-details```

### 2. Component and Function Naming

- **Components**: Use **PascalCase** for React component functions and filenames.
  - Example:
    ```TypeScript
    // UserCard.tsx
    export default function UserCard() {
      return <div>User Card</div>;
    }
    ```

- **Hooks**: Use **camelCase**, always starting with ```use``` for custom hooks.
  - Example:
    ```TypeScript
    function useFetchData() {
      // custom hook logic
    }
    ```

- **Utility Functions**: Use **camelCase** for general utility functions.
  - Example:
    ```TypeScript
    function formatCurrency(amount: number): string {
      return `$${amount.toFixed(2)}`;
    }
    ```

### 3. Type and Interface Naming

- **Types**: Use **PascalCase** for defining TypeScript types.
  - Example:
    ```TypeScript
    type User = {
      name: string;
      age: number;
      isActive: boolean;
    };
    ```

- **Interfaces**: Use **PascalCase**, optionally prefixing with an ```I``` for interfaces (though not required by convention).
  - Example:
    ```TypeScript
    interface IUser {
      name: string;
      age: number;
      email: string;
    }
    ```

### 4. Variable and Constant Naming

- **Variables**: Use **camelCase** for declaring variables.
  - Example:
    ```Typescript
    const userAge = 25;
    let userName = "John Doe";
    ```

- **Constants**: Use **UPPERCASE** with underscores separating words for constants.
  - Example:
    ```Typescript
    const API_URL = 'https://api.example.com';
    const MAX_RETRIES = 5;
    ```

### 5. Props and State Naming

- **Props**: Use **PascalCase** for prop types in components (with TypeScript's ```type``` or ```interface```).
  - Example:
    ```Typescript
    // UserCard.tsx
    type UserCardProps = {
      userName: string;
      age: number;
    };

    function UserCard({ userName, age }: UserCardProps) {
      return <div>{userName} is {age} years old.</div>;
    }
    ```

- **State Variables**: Use **camelCase** for state variables and setters.
  - Example:
    ```Typescript
    const [userName, setUserName] = useState<string>("John Doe");
    const [isLoggedIn, setIsLoggedIn] = useState<boolean>(false);
    ```

### 6. Enums

- Use **PascalCase** for the enum name and **UPPERCASE** for values.
  - Example:
    ```Typescript
    enum UserRole {
      ADMIN = 'ADMIN',
      USER = 'USER',
      GUEST = 'GUEST'
    }

    function getUserRole(role: UserRole) {
      if (role === UserRole.ADMIN) {
        return 'Admin Access';
      }
    }
    ```

## Backend (Node.js and Express.js)

### 1. File Naming

- **Controllers**: Use **camelCase** for controller files.
  - Example: ```userController.js```
    ```JavaScript
    // userController.js
    const getUserProfile = (req, res) => { /* logic */ };
    const updateUserDetails = (req, res) => { /* logic */ };
    module.exports = { getUserProfile, updateUserDetails };
    ```

- **Routes**: Use **camelCase** for route files.
  - Example: ```userRoutes.js```
    ```JavaScript
    // userRoutes.js
    const express = require('express');
    const router = express.Router();
    const { getUserProfile } = require('./UserController');

    router.get('/profile', getUserProfile);
    module.exports = router;
    ```

### 2. Function and Class Naming

- **Middleware**: Use **camelCase** for middleware functions.
  - Example: ```authenticate.js```
    ```JavaScript
    // authenticate.js
    const authenticate = (req, res, next) => { /* logic */ };
    module.exports = authenticate;
    ```

### 3. API Endpoint Naming

- Use **kebab-case** for endpoints.
  - Example:
    ```JavaScript
    // userRoutes.js
    router.post('/register', (req, res) => { /* logic */ });
    router.put('/update/:id', (req, res) => { /* logic */ });
    ```

### 4. Constants and Configurations Naming

- Use **UPPERCASE** for constants.
  - Example:
    ```JavaScript
    // config.js.js
    const DATABASE_URL = 'mongodb://localhost:27017/app';
    const JWT_SECRET = 'your_jwt_secret_key';
    module.exports = { DATABASE_URL, JWT_SECRET };
    ```

<br />

## Hub
To Do
