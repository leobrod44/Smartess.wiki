# Testing Plan

## Frontend Testing
After discussing with our stakeholders, they have concluded that Frontend testing is not a priority for this project. Instead, we will manually test the UI for bugs and responsiveness without writing actual tests. We may, if we feel the need, write Jest tests to accompany our components- but it is not a requirement for our stakeholders and they would rather we focus our attention elsewhere in the project. The tests are represented as acceptance tests for each task and user story.

## Backend Testing

Every controllers in the backend are thoroughly tested to ensure reliability and functionality. The tests are automated as well as manual. For automated tests Our code coverage aim is 50% across the entire codebase, focusing on critical paths and business logic. For release 3, we successfully wrote over 410 unit tests using Jest, covering almost 90% of the codebase. This exceeds our initial coverage target by a significant margin.

![image](https://github.com/user-attachments/assets/51c41178-58bd-4343-8466-9ad23cada887)
![image](https://github.com/user-attachments/assets/e6ba58f3-5537-4a21-9a7a-9c2ddf7aacc5)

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
### 5. Push Image to Registry
- If all integration tests pass, the Docker image is pushed to the registry for deployment.