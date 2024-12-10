<br>
<div align=center>
<img src="https://github.com/EGC-Serranito/serranito-hub/blob/develop/app/static/img/logos/logo-dark.svg" alt="image" width="600"/>

Evolución y gestión de la configuración

Grupo 1

2024/25
</div>

# Index

1.   [Project Indicators](#1-project-indicators)
2.   [Executive Summary](#2-executive-summary)
3.   [System Description](#3-system-description)
4.   [Overview of the Development Process](#4-overview-of-the-development-process)
5.   [Development Environment](#5-development-environment)
6.   [Change Proposal Exercise](#6-change-proposal-exercise)
7.   [Conclusions and Future Work](#7-conclusions-and-future-work)

# 1. Project Indicators

Teams Members| Hours | Commits | LoC | Test | Issues | Work Item |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Calero López, Marina](https://github.com/marcallop7) | HH | XX | YY | ZZ | II | View User Profile|
[De los Santos Barrera, Elena](https://github.com/eledebar) | HH | XX | YY | ZZ | II | Tag Cloud |
[García Carballo, Juan](https://github.com/JuaniniGC) | HH | XX | YY | ZZ | II | Rate Datasets |
[García Escudero, Ángel](https://github.com/Angelgares) | HH | XX | YY | ZZ | II | Upload, analyse and repair UVL |
[García Rivero, Andrés Francisco](https://github.com/andgarriv) | HH | XX | YY | ZZ | II | Improve UI |
[Galván Cancio, Daniel](https://github.com/Dangalcan) | HH | XX | YY | ZZ | II | New testcases | 
[Herencia Solís, Lucas Manuel](https://github.com/luchersol) | HH | XX | YY | ZZ | II | UVL editor |
[Muñoz Rodríguez, Jorge](https://github.com/jormunrod) | HH | XX | YY | ZZ | II | Download all dataset and Fakenodo  |
[Pérez Santiago, Alejandro](https://github.com/alepez12) | HH | XX | YY | ZZ | II |  Sign up validation |
[Robles Russo, Eduardo](https://github.com/edurobrus) | HH | XX | YY | ZZ | II | Bot integration |
[Solís Padilla, Isaac](https://github.com/IsaacSolisPadilla) | HH | XX | YY | ZZ | II | Dashboard |
TOTAL | tHH  | tXX | tYY | tZZ | tII | 


The table contains information about each project member and the total as follows:
* Hours: number of hours spent on the project
* Commits: only count commits made by team members, not previous commits
* LoC (lines of code): only count lines produced by the team and not those that already existed or those produced by including third-party code
* Test: only count new tests performed by the team
* Issues: only count issues managed within the project and that have been managed by the team
* Work Item: main WI that the project member has taken charge of

[Back to Index](#index)

# 2. Executive Summary 
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: (Rellenar) (800 palabras aproximadamente)

[Back to Index](#index)

# 3. System Description

[Back to Index](#index)

## 3.1 Features



[Back to Index](#index)

## 3.2 System Architecture




[Back to Index](#index)

## 3.3 Relationship with Subsystems


[Back to Index](#index)

## 3.4 Changes Made


[Back to Index](#index)

# 4. Overview of the Development Process 
(1.500 palabras aproximadamente)

[Back to Index](#index)

## 4.1 Methodology


[Back to Index](#index)

## 4.2 Team Policies
1. [Issues Policy](#421-issues-policy)
2. [Branching Policy](#422-branching-policy)
3. [Commit Policy](#423-commit-policy)
4. [Pull Request Policy](#424-pull-request-policy)

## 4.2.1 Issues Policy

**Format**:  
`WI <work_item_name>-feature <functionality>`

- `<work_item_name>`: The name of the Work Item (WI).
- `<functionality>`: The specific functionality being implemented.

It is mandatory that each issue be assigned to one or more members of the work team, as well as the use of labels to determine the scope of the issue. An issue must have at **least three labels**: one that indicates the **degree of difficulty** of the task, another that determines the **importance for merging the changes** and another that indicates the **priority** in order of importance.

**Examples**:
- Work Item: *Download all datasets* with functionality *GitHub dataset upload*  
  `WI download all datasets-feature github dataset upload`
- Work Item: *Sign up validation* with functionality *email verification*  
  `WI sign up validation-email verification`

### Change Managements

A detailed template has been designed at the path .github/ISSUE_TEMPLATE/issue-report.yml. This template is structured to collect the essential information for defining the issues. The different fields of the template are listed below (words in bold are mandatory):

* **Summary**
* **Detaild description**
* **Priority**
* Addictional details (Optional)

### Incident Managements

A detailed template has been designed at the .github/ISSUE_TEMPLATE/bug-report.yml path. This template is structured to collect essential information for correct bug resolution. The different fields of the template are listed below (words in bold are mandatory):

* **Summary**
* **Steps to reproduce**
* **Expected result** and **actual result**
* **Priority**
* **Attachments**
* **Environments**
   - Operating system
   - Browser
   - Apllication version
   - Other details

**Format**:  
`[BUG] - WI <work_item_name>-feature <functionality>`

- `<work_item_name>`: The name of the Work Item (WI).
- `<functionality>`: The specific functionality being implemented.

**Note**: All commit messages must be written in **English**.

[Back Team Police](#42-team-policies)
or [Back to Index](#index)

## 4.2.2 Branching Policy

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

`BUG_<BUG_name>`
- `BUG`: Incident resolution branches.

**Examples**:
- Work Item: *Download all datasets* with functionality *GitHub dataset upload*  
  `WI_download_all_datasets/feature_github_dataset_upload`
- Work Item: *Sign up validation* with functionality *email verification*  
  `WI_sign_up_validation/feature_email_verification`

**Guidelines**:
- Feature branches should have a **short lifespan**, ideally less than a week.
- Long-lived branches must be frequently updated with the latest changes from `develop`.
- Branches should be **closed** upon successful merge.

[Back Team Police](#42-team-policies)
or [Back to Index](#index)

## 4.2.3 Commit Policy

Commits are structured to maintain clarity and traceability.

### Commit Message Structure
**Format**:  
`<type>: <imperative verb> <description>`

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

**Note**: All commit messages must be written in **English**.

### Examples
- `[ci]: Create commits validation`
- `[feat]: Improve view dataset GUI`
- `[fix]: Resolve bug in create dataset`

[Back Team Police](#42-team-policies)
or [Back to Index](#index)

## 4.2.4 Pull Request Policy

Pull requests (PRs) are essential for integrating changes into the main branches.

### PR Structure
**Format**:  
`<type>-WI <work_item_name>-feature <functionality>`

### Types of PRs
* **ship**: It is used for routine changes in development branches. In these cases, it is not necessary to create a _pull request_, since the changes are applied directly to the integration branch. Minimal automatic _CI_ validations can be configured to verify basic changes.
* **show**: It is used to merge development branches with the continuous integration branch `develop` in easy or intermediate level tasks. Here a _pull request_ is required with more stringent automatic _CI_ validations, ensuring that the implementation is consistent and correct before integration.
* **ask**: It is used in merging development branches with the continuous integration branch for tasks of high or intermediate complexity, as well as in any merge of `develop` with the `main`  production branch. In these cases, _CI_ validations must be completed successfully and a review by the work team is necessary, with a minimum of one review recommended and even two to ensure the quality of the code before final integration.

### Automated Issue Closure
To link and automatically close issues, include the following in the PR description:

**Format**:  
`Closes #[issue_number]`

**Example**:
- Work Item: *Download all datasets* with functionality *GitHub dataset upload*  
  PR: `show-WI download all datasets-feature github dataset upload`

---

Following these guidelines will ensure a smooth and efficient development process. If you have any questions, refer to the project lead or team documentation.

[Back Team Police](#42-team-policies)
or [Back to Index](#index)

# 5. Development Environment
 (800 palabras aproximadamente)

[Back to Index](#index)

# 6. Change Proposal Exercise

[Back to Index](#index)

# 7. Conclusions and Future Work

[Back to Index](#index)