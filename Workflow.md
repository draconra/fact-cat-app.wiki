This section describes the GitHub Actions workflows used in the Fact Cat App project. These workflows automate various tasks such as building, testing, and releasing the application.

#### Workflows

The Fact Cat App project utilizes the following workflows:

1. **Check PR Workflow**
2. **Release Workflow**

#### Check PR Workflow

The Check PR workflow is triggered on every pull request to the `pre-develop`, `develop`, and `main` branches. It ensures that the application builds successfully and all tests pass before any code is merged.

##### Workflow File: `.github/workflows/check-pr.yml`

Key Steps:
- Checkout repository
- Set up JDK 17
- Build with Gradle
- Run tests

#### Release Workflow

The Release workflow allows the creation of alpha and beta releases. It creates pull requests from `pre-develop` to `develop` for alpha releases and from `develop` to `main` for beta releases. It also generates release notes based on the title and labels of the pull request.

##### Workflow File: `.github/workflows/release.yml`

Key Steps:
- Checkout repository
- Set up JDK 17
- Set Git user.name and user.email
- Extract version from build.gradle.kts
- Determine target branch
- Fetch target branch
- Merge target branch into source branch
- Push changes back to source branch
- Create Pull Request

### Viewing the Workflows

To view the workflows, navigate to the [Actions](https://github.com/draconra/fact-cat-app/actions) tab in the GitHub repository.

### Contributing to Workflows

To contribute to the workflows, follow these steps:
1. Fork the repository.
2. Create a new branch for your workflow changes (`git checkout -b feature/update-workflow`).
3. Make your changes to the workflow files in the `.github/workflows` directory.
4. Commit and push your changes (`git commit -m 'Update workflow'` and `git push origin feature/update-workflow`).
5. Open a pull request to merge your changes into the `pre-develop` branch.