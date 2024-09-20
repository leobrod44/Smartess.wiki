# Naming Convention
To ensure readability, consistency, and maintainability in our TypeScript and Next.js project, we have adopted specific naming conventions. Below are the common guidelines we will follow:

<br />

## 1. File Naming

<br />

- **Components**: Use **PascalCase** for React component files.
  - Example:
    - ```Header.tsx``` for a header component.
    - ```UserProfile.tsx``` for a user profile component.

<br />

- **Pages**: Use **kebab-case** (all lowercase with dashes) for ```pages``` within the pages directory.
  - Example:
    - ```index.tsx``` → accessed via ```/```
    - ```about-us.tsx``` → accessed via ```/about-us```
    - ```user-profile.tsx``` → accessed via ```/user-profile```

<br />

- **Hooks and Utility Functions**: Use **camelCase** for utility files and custom hooks.
  - Example:
    - ```useAuth.ts``` for a custom hook handling authentication.
    - ```formatDate.ts``` for a utility function formatting dates.

<br />

- **API Routes**: Use **kebab-case** (all lowercase with dashes) for API routes.
  - Example:
    - ```/api/login.ts``` → accessed via ```/api/login```
    - ```/api/user/get-details.ts``` → accessed via ```/api/user/get-details```

<br />

## 2. Component and Function Naming

<br />

- **Components**: Use **PascalCase** for React component functions and filenames.
  - Example:
    ```TypeScript
    // UserCard.tsx
    export default function UserCard() {
      return <div>User Card</div>;
    }
    ```

<br />

- **Hooks**: Use **camelCase**, always starting with ```use``` for custom hooks.
  - Example:
    ```TypeScript
    function useFetchData() {
      // custom hook logic
    }
    ```

<br />

- **Utility Functions**: Use **camelCase** for general utility functions.
  - Example:
    ```TypeScript
    function formatCurrency(amount: number): string {
      return `$${amount.toFixed(2)}`;
    }
    ```

<br />

## 3. Type and Interface Naming

<br />

- **Types**: Use **PascalCase** for defining TypeScript types.
  - Example:
    ```TypeScript
    type User = {
      name: string;
      age: number;
      isActive: boolean;
    };
    ```

<br />

- **Interfaces**: Use **PascalCase**, optionally prefixing with an ```I``` for interfaces (though not required by convention).
  - Example:
    ```TypeScript
    interface IUser {
      name: string;
      age: number;
      email: string;
    }
    ```

<br />

## 4. Variable and Constant Naming

<br />

- **Variables**: Use **camelCase** for declaring variables.
  - Example:
    ```Typescript
    const userAge = 25;
    let userName = "John Doe";
    ```

<br />

- **Constants**: Use **UPPERCASE** with underscores separating words for constants.
  - Example:
    ```Typescript
    const API_URL = 'https://api.example.com';
    const MAX_RETRIES = 5;
    ```

<br />

## 5. Props and State Naming

<br />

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

<br />

- **State Variables**: Use **camelCase** for state variables and setters.
  - Example:
    ```Typescript
    const [userName, setUserName] = useState<string>("John Doe");
    const [isLoggedIn, setIsLoggedIn] = useState<boolean>(false);
    ```

<br />

## 6. Enums

<br />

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

<br />

## 7. File Structure

<br />

- **Pages**: The ```pages``` directory in Next.js uses a file-based routing system. Use **kebab-case** for page names that map directly to the URL.
  - Example:
    - ```/pages/about-us.tsx``` → available at ```/about-us```
    - ```/pages/blog/[slug].tsx``` → dynamic route for blog posts, available at ```/blog/my-first-post```

<br />

- **API Routes**: Follow the same convention, but files are placed under ```/pages/api```.
  - Example:
    - ```/pages/api/user/create.ts``` → available at ```/api/user/create```
    - ```/pages/api/posts/[id].ts``` → dynamic API route, available at ```/api/posts/123```