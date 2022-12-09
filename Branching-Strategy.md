# Branching Strategy for VEFramework

## Branching Strategy

- [`main`](https://github.com/fyziktom/VirtualEconomyFramework) reflects production ready state
- [`Development`](https://github.com/fyziktom/VirtualEconomyFramework/tree/Development) reflects the latest state of development

## Supporting Branches

- `feature` (`<issue-id>-feature-<title>`)
- `release`
- `hotfix`

### Feature

- Feature branches should be created from `Development` branche
- Developer works on a feature and commits once development completed
- Developer creates a pull request (PR) and merges the code after the review and approval

### Release

- Changes will be moved to the `release` branch once the development is completed and has enough features for the release

### Hot-Fix

- Hot-Fix branch is created for any critical issues in production
- Fixes are merged back into the `main` and `Development` branches

## Setup Policy for the Main Branch

- Keep a high quality, up-to-date `main` branch
- The code in your `main` branch should pass tests, build cleanly, and always be current
- Requires a pull request to merge code (This approach prevents direct pushes to the `main` branch and ensures discussion of proposed changes)
- Add reviewers when a pull request is created (The added team members review the code and comment on the changes in the pull request)
- Requires a successful build to complete a pull request (Code merged into the main branch should build cleanly)

## Suggestions for the Pull Request

- Recommending 1 reviewers from the core team
- Ensure enough details are provided in pull request description
- Include a build of your changes running in a staged environment with your pull request
