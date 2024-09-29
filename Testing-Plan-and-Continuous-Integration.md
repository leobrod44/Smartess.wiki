# Testing Plan

## Frontend Testing
Developers are in charge of testing their own changes to the codebase. The reasoning is that person who writes the React components has the most knowledge of their code, making them best suited to test it. Furthermore, writing tests promotes the development of clear, maintainable, and low-complexity code. The testing for frontend will be done using Jest unit tests. Our plan is to aim for 80% coverage, and to test as we code. Each user story will need to be tested before it can be considered complete. 

<br/>

# Continuous Integration
The **Continuous Integration (CI)** process automates the testing and validation of code changes as soon as they are pushed to the repository. This makes sure that new code integrates well with the existing codebase, allowing developers to catch bugs and issues early in the development cycle. In this project, we use GitHub Actions to automate the CI process.

<br/>

## Tools Used in the CI Pipeline

- **GitHub Actions**: A GitHub feature that automates the CI process by running tests, linting, and performing other checks whenever code is pushed or a pull request is created. It verifies all new changes are tested early, catching problems before they impact the main codebase.
- **Jest**: A testing tool that automatically runs unit and integration tests to check if the code works as expected. It helps find and fix bugs early in the development process, ensuring that new code doesn’t break existing features.
- **ESLint**: A code quality tool that checks for syntax errors and enforces consistent coding standards. This prevents minor errors and ensures the code remains clean, readable, and easy to maintain.
- **Docker**: A open source container service provider that packages the application and its dependencies into isolated containers, ensuring it behaves consistently across all environments whether in development, testing, or production. Docker eliminates issues related to environment differences and makes deployment simpler.

<br/>

## CI Pipeline Process

### 1. Developer Submits Code Changes
- The developer works on a new feature or fixes a bug in a separate branch to avoid affecting the main codebase.
- Once the work is ready, they push the code to GitHub and open a pull request for review.
### 2. GitHub Actions Automatically Triggered
- Automated Testing: GitHub Actions runs the Jest test suite for unit testing (testing individual components) to ensure the new code functions properly.
- Code Linting: The code is checked with ESLint for style or syntax errors, enforcing best practices and keeping the codebase consistent. Developers must resolve any flagged issues before the pull request can be merged.
- Code Coverage Check: GitHub Actions verifies that our unit tests cover at least a certain % threshold of the components. If the coverage falls below this threshold, the pipeline fails, and the developer is prompted to add additional tests.
### 3. Building with Docker
- Once the tests and linting checks pass, the application is built into a Docker image. This image contains the application and all its dependencies, ensuring it can run in a consistent environment, regardless of where it is deployed (development, testing, or production).
- The Docker image is tagged with a version number or commit ID, making it easy to track changes and ensure consistency when deploying or rolling back to previous versions.
### 4. Integration Testing
- Docker Compose: Integration tests are ran in the docker containers to ensure the application and all its dependencies are packaged together in a consistent environment similar at production.
### 5. Integration Testing
- Push Image to Registry: if all integration tests pass, the Docker image is pushed to the registry for deployment.