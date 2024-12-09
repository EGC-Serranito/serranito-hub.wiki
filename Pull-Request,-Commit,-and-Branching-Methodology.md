<div align=center>
<img src="https://github.com/EGC-Serranito/serranito-hub/blob/develop/app/static/img/logos/logo-dark.svg" alt="image" width="600"/>

Evolución y gestión de la configuración

2024/25
</div>

This document outlines the policies and conventions for managing pull requests, commits, and branches in the repository. Following these guidelines ensures consistency, maintainability, and effective collaboration.

---

## Table of Contents
1. [Branching Policy](#branching-policy)
2. [Commit Policy](#commit-policy)
3. [Pull Request Policy](#pull-request-policy)

---

## Branching Policy

The repository follows a structured branching model to streamline development and integration.

### Main Branches
- **`main`**: The primary branch for production releases.
- **`develop`**: The branch for continuous integration and pre-production testing.

### Feature Branches
Feature branches are created for specific tasks or features. They follow this naming convention:

**Format**:  
`WI_<work_item_name>/feature_<functionality>`

- `<work_item_name>`: The name of the Work Item (WI).
- `<functionality>`: The specific functionality being implemented.

**Examples**:
- Work Item: *Download all datasets* with functionality *GitHub dataset upload*  
  `WI_download_all_datasets/feature_github_dataset_upload`
- Work Item: *Sign up validation* with functionality *email verification*  
  `WI_sign_up_validation/feature_email_verification`

**Guidelines**:
- Feature branches should have a **short lifespan**, ideally less than a week.
- Long-lived branches must be frequently updated with the latest changes from `develop`.
- Branches should be **closed** upon successful merge.

---

## Commit Policy

Commits are structured to maintain clarity and traceability.

### Commit Message Structure
**Format**:  
`[type]: [imperative verb] [description]`

### Types of Commits
- **feat**: Add new functionality.
- **fix**: Correct an error.
- **chore**: Routine maintenance tasks.
- **test**: Add or fix tests.
- **docs**: Update documentation.
- **ci**: Changes related to Continuous Integration.
- **style**: Code formatting or readability improvements.
- **refactor**: Code changes that do not alter functionality.
- **revert**: Revert a previous commit.

### Examples
- `[ci]: Create commits validation`
- `[feat]: Improve view dataset GUI`
- `[fix]: Resolve bug in create dataset`

**Note**: All commit messages must be written in **English**.

---

## Pull Request Policy

Pull requests (PRs) are essential for integrating changes into the main branches.

### PR Structure
**Format**:  
`[type]-WI [work_item_name]-feature [functionality]`

### Types of PRs
1. **ship**: Routine changes in development branches (no PR required). Minimal CI validation.
2. **show**: Merge feature branches into `develop` for simple or intermediate tasks. Requires:
   - CI validations
   - PR approval
3. **ask**: High-complexity tasks or merges into `main`. Requires:
   - Full CI validations
   - **At least two reviews**, preferably three for critical changes.

### Automated Issue Closure
To link and automatically close issues, include the following in the PR description:

**Format**:  
`Closes #[issue_number]`

**Example**:
- Work Item: *Download all datasets* with functionality *GitHub dataset upload*  
  PR: `show-WI download all datasets-feature github dataset upload`

---

Following these guidelines will ensure a smooth and efficient development process. If you have any questions, refer to the project lead or team documentation.
