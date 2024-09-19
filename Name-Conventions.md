# Naming Convention
To ensure readability, consistency, and maintainability in our TypeScript and Next.js project, we have adopted specific naming conventions. Below are the common guidelines we will follow:

<br />

## 1. File Naming

<br />

- **Components**: Use **PascalCase** for React component files.

<br />

- **Pages**: Use **kebab-case** (all lowercase with dashes) for ```pages``` within the pages directory.

<br />

- **Hooks and Utility Functions**: Use **camelCase** for utility files and custom hooks.

<br />

- **API Routes**: Use **kebab-case** (all lowercase with dashes) for API routes.
<br />

## 2. Component and Function Naming

<br />

- **Components**: Use **PascalCase** for React component functions and filenames.

<br />

- **Hooks**: Use **camelCase**, always starting with ```use``` for custom hooks.

<br />

- **Utility Functions**: Use **camelCase** for general utility functions.

<br />

## 3. Type and Interface Naming

<br />

- **Types**: Use **PascalCase** for defining TypeScript types.

<br />

- **Interfaces**: Use **PascalCase**, optionally prefixing with an ```I``` for interfaces (though not required by convention).

<br />

## 4. Variable and Constant Naming

<br />

- **Variables**: Use **camelCase** for declaring variables.

<br />

- **Constants**: Use **UPPERCASE** with underscores separating words for constants.

<br />

## 5. Props and State Naming

<br />

- **Props**: Use **PascalCase** for prop types in components (with TypeScript's ```type``` or ```interface```).

<br />

- **State Variables**: Use **camelCase** for state variables and setters.

<br />

## 6. Enums

<br />

- Use **PascalCase** for the enum name and **UPPERCASE** for values.

<br />

## 7. File Structure

<br />

- **Pages**: The ```pages``` directory in Next.js uses a file-based routing system. Use **kebab-case** for page names that map directly to the URL.

<br />

- **API Routes**: Follow the same convention, but files are placed under ```/pages/api```.