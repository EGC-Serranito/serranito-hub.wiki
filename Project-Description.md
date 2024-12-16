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
8.   [AI Usage Declaration](#8-ai-usage-declaration)

# 1. Project Indicators

Teams Members| Hours | Commits | LoC | Test | Issues | Work Item |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Calero López, Marina](https://github.com/marcallop7) | 37 | 21 | 711 | 6 | 8 | View User Profile and Create Wiki |
[De los Santos Barrera, Elena](https://github.com/eledebar) | 40| 34 | 1278 | 8 | 5 | Tag Cloud and Create Wiki |
[García Carballo, Juan](https://github.com/JuaniniGC) | 30 | 28 | 837 | 7 | 2 | Rate Datasets |
[García Escudero, Ángel](https://github.com/Angelgares) | 42 | 31 | 4879 | 4 | 2 | Upload, analyse and repair UVL |
[García Rivero, Andrés Francisco](https://github.com/andgarriv) | 36 | 30 | 1635 | 6 | 6 | Improve UI |
[Galván Cancio, Daniel](https://github.com/Dangalcan) | 53 | 66 | 2568 | 36 | 6 | New testcases | 
[Herencia Solís, Lucas Manuel](https://github.com/luchersol) | 40 | 32 | 2251 | 8 | 3 | UVL editor |
[Muñoz Rodríguez, Jorge](https://github.com/jormunrod) | 40 | 43 | 2029 | 23 | 5 | Download all dataset and Fakenodo  |
[Pérez Santiago, Alejandro](https://github.com/alepez12) | 28 | 11 | 506 | 19 | 2 |  Sign up validation |
[Robles Russo, Eduardo](https://github.com/edurobrus) | 47 | 74 | 9539 | 28 | 6 | Bot integration |
[Solís Padilla, Isaac](https://github.com/IsaacSolisPadilla) | 37 | 38 | 1677 | 14 | 2 | Dashboard |
TOTAL | 429  | 408 | 27910 | 159 | 47 | 


The table contains information about each project member and the total as follows:
* Hours: number of hours spent on the project
* Commits: only count commits made by team members, not previous commits. You can see it [here.](https://github.com/EGC-Serranito/serranito-hub/graphs/contributors)
* LoC (lines of code): only count lines produced by the team and not those that already existed or those produced by including third-party code. You can see it [here.](https://github.com/EGC-Serranito/serranito-hub/graphs/contributors)
* Test: only count new tests performed by the team. You can see it [here.](https://github.com/EGC-Serranito/serranito-hub/issues?q=is%3Aissue+label%3Atest)
* Issues: only count issues managed within the project and that have been managed by the team. You can see it [here](https://github.com/EGC-Serranito/serranito-hub/issues?q=is%3Aissue++) by filtering by the _author_ you want to see.
* Work Item: main WI that the project member has taken charge of. You can see it [here](https://github.com/EGC-Serranito/serranito-hub/wiki/Project-Description#321-issues-policy)

_**Note**_: To see the wiki commits click [here.](https://github.com/EGC-Serranito/serranito-hub/wiki/_history)


[Back to Index](#index)

# 2. Executive Summary 
The Serranito-Hub project is developed using an agile methodology, which favors adaptability, continuous collaboration, and the progressive delivery of functionalities. This methodology allows the objectives to be met within the established deadlines, maintaining the quality of the project and aligning it with the user's needs. The work is organized in iterations structured in milestones (M1, M2, M3), each with clearly defined functional goals. The functionalities are divided into manageable tasks called Work Items (WI), which are assigned to the team members. To manage these tasks, GitHub Projects is used as a central tool, organizing the Work Items visually in columns such as No Status, Ready, In Progress, In Review, and Done. This not only allows activities to be prioritized, but also facilitates the quick detection of blockages and encourages open communication about progress between team members.

The project follows a series of structured policies to ensure an organized and efficient development process. The **Issues Policy** establishes that each task must be assigned to one or more team members and must include labels indicating the degree of difficulty, importance for merging changes, and task priority. In addition, detailed templates are used to report incidents and changes, which helps to gather essential information for problem resolution. As for the **Branching Policy**, a structured model is followed with main branches such as `main` for production releases and `develop` for continuous integration and testing. Feature branches follow a specific naming convention to ensure clarity and facilitate collaborative work. The **Commits Policy** structures commit messages into types such as `feat` for new features, `fix` for corrections, and other types that help maintain code traceability and clarity. Finally, the **Pull Requests Policy** defines three types of PRs (`ship`, `show`, `ask`), which vary according to the complexity of the task and require reviews by the team before integration into the main branches.

The Serranito-Hub project interacts with several internal and external subsystems that complement its functionalities. **GitHub Actions** automates testing, deployment, and continuous integration, ensuring that every code change goes through a validation process before being integrated into the main branch. **Codacy** is used to perform static analysis of the code and ensure it meets quality standards. **Vagrant** maintains a homogeneous development environment between team members, avoiding compatibility issues. The **Fakenodo API** provides mock data to facilitate testing and experiments without relying on real data. **CronJob** allows you to automate tasks at scheduled intervals, and **Render** is used to deploy the system into production.

Within the project, several significant changes have been made including improved user profile visualization, the implementation of a "Tag Cloud", a dataset rating system, and the loading, analysis, and repair of UVL (User Verification Layer). In addition, work has been done on improving the user interface, creating new test cases, improving rosemary CLI, integrating bots and a dashboard. These changes represent the ongoing evolution of the project to adapt to user needs and improve its functionality.

The development environment is based on **Visual Studio Code (VS Code)** as the main IDE, due to its flexibility and ability to integrate with modern tools. The team uses various extensions, such as **Python**, **Flake8** for static analysis of the code, and **Docker** to manage containers. In addition, **Ubuntu 22.04** is used as the operating system, since the repository is not compatible with Windows, which led the entire team to opt for this Linux-based system.

The project uses **MariaDB** as the main database due to its robustness, speed, and scalability, and its ease of integration with technologies such as Flask. In addition, various key tools are used in development, such as **Selenium** for user interface test automation, **Flask** as a web framework for creating lightweight applications, **Zenodo** for storing and distributing research data, and **Vagrant** and **Docker** to ensure consistent and optimized development environments.

To ensure software quality, the project implements various testing strategies, such as unit testing, integration testing, interface testing with Selenium, and load testing using tools such as Locust. These tests are automated within workflows on GitHub, so that they are automatically executed when a commit is made to the `develop` and `main` branches, ensuring that the software is robust and reliable.

Finally, to install the project manually, developers must clone the repository from GitHub and follow the detailed instructions on the repository installation page to set up the development environment correctly. This ensures that all team members work in a homogeneous environment, facilitating collaboration and joint development.

[Back to Index](#index)

# 3. System Description

## 3.1 Methodology
The project is developed under an agile methodology that encourages adaptability, continuous collaboration, and progressive delivery of functionalities. This approach ensures that objectives are met within the established deadlines, maintaining both quality and alignment with user needs. Work is organized in iterations structured in milestones (M1, M2, M3), each with clearly defined specific and functional goals. Functionalities are divided into manageable tasks called Work Items (WI), which are assigned to team members.

To manage these tasks, GitHub Projects is used as a central tool. Work Items are visually organized in columns such as No Status, Ready, In Progress, In Review, and Done. This system not only allows for prioritizing activities, but also facilitates the quick detection of blockages and encourages open communication about the progress of work among team members.

[Back to Index](#index)

## 3.2 Team Policies
1. [Issues Policy](#321-issues-policy)
2. [Branching Policy](#322-branching-policy)
3. [Commit Policy](#323-commit-policy)
4. [Pull Request Policy](#324-pull-request-policy)

## 3.2.1 Issues Policy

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

[Back Team Police](#32-team-policies)
or [Back to Index](#index)

## 3.2.2 Branching Policy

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

[Back Team Police](#32-team-policies)
or [Back to Index](#index)

## 3.2.3 Commit Policy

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

[Back Team Police](#32-team-policies)
or [Back to Index](#index)

## 3.2.4 Pull Request Policy

Pull requests (PRs) are essential for integrating changes into the main branches.

### PR Structure
**Format**:  
`<type>-WI <work_item_name>-feature <functionality>`

### Types of PRs
* **ship**: It is used for routine changes in development branches. In these cases, it is not necessary to create a _pull request_, since the changes are applied directly to the integration branch. However, if a minor change needs some commits in order to maintain commit atomicity, you can create a ship Pull Request and acept it. Minimal automatic _CI_ validations can be configured to verify basic changes.
* **show**: It is used to merge development branches with the continuous integration branch `develop` in easy or intermediate level tasks. Here a _pull request_ is required with more stringent automatic _CI_ validations, ensuring that the implementation is consistent and correct before integration. They can be merged both automatically or by you.

* **ask**: It is used in merging development branches with the continuous integration branch for tasks of high or intermediate complexity, as well as in any merge of `develop` with the `main` production branch. In these cases, _CI_ validations must be completed successfully and a review by the work team is necessary, with a minimum of one review recommended and even two to ensure the quality of the code before final integration.

To automate the process of pull request shows, a workflow has been created to handle the merging of this type of pull request. It verifies that all code validation and standard checks are met and ensures that the pull request has been open for at least 6 hours. This approach allows any team member to review the changes before they are automatically merged into the continuous integration branch.

On the other hand, to automate the process of pull request asks, a workflow has been created to handle the merging of this type of pull request. It verifies that all code validation and standard checks are met, that it has been approved by a team member, and that it has been open for at least 2 hours. This ensures that any team member has the opportunity to review the changes before they are automatically merged into the continuous integration branch.

### Automated Issue Closure
To link and automatically close issues, include the following in the PR description:

**Format**:  
`Closes #[issue_number]`

**Example**:
- Work Item: *Download all datasets* with functionality *GitHub dataset upload*  
  PR: `show-WI download all datasets-feature github dataset upload`

---

Following these guidelines will ensure a smooth and efficient development process. If you have any questions, refer to the project lead or team documentation.

[Back Team Police](#32-team-policies)
or [Back to Index](#index)

## 3.3 Relationship with Subsystems

The Serranito-hub project does not operate in isolation, but interacts with several external and internal subsystems that complement its functionalities. These subsystems include:

 - **GitHub Actions**: Automates testing, deployments, and continuous integration (CI/CD). Workflows configured in GitHub Actions allow each code change to go through a thorough validation process before being integrated into the main branch.

 - **Codacy**: This tool performs static analysis of the code to ensure that it meets quality standards. It helps identify potential errors and improve code readability and maintainability.

 - **Vagrant**: Used to maintain a homogeneous development environment between all developers. This reduces compatibility issues and ensures that new features are developed under optimal conditions.

 - **Fakenodo API**: Provides simulated data to facilitate testing and experimentation. The generated datasets allow users to practice analysis and testing without relying on real data, ensuring flexibility.

 - **CronJob**: It is used to create scheduled tasks that run automatically. In our case, six tasks have been created to execute the workflows for auto-merging pull requests. These tasks are scheduled to run daily at 12:00 AM, 8:00 AM, and 4:00 PM. Each task sends a POST request to the project's endpoint using the GitHub API, sending a JSON payload with the corresponding "repository_dispatch" name.

 - **Render**: Is the tool that has been used to deploy the system during its production.


[Back to Index](#index)

## 3.4 Changes made

We are going to look in great detail at the Work item of each team member as these have been the notable changes in the project:

* **View User Profile**: This feature allows users to view their profile, which includes essential information such as their name, surname, affiliation, Orcid, email, and the number of datasets they have uploaded. Below the profile information, users can see a list of the datasets they have uploaded, with the title and publication type of each one. Additionally, pagination is available to easily navigate through the datasets, making it easier to explore all the datasets the user has contributed. 
When exploring the datasets, the name of the user who uploaded them is displayed. Users can click on the name to view the profile of the uploader, including the datasets they have uploaded. On the sidebar, there is a tag cloud associated with the tags of each dataset. By clicking on a tag, users can filter datasets by that specific tag.

* **Tag Cloud**: This feature allows users to explore UVL models through a tag cloud, where the tags represent labels associated with datasets. In a tag cloud, the most frequently used tags appear larger, making it easier to identify the most relevant labels. Users can filter and search in real-time, view descriptions of the feature models associated with each dataset, and download them in various formats such as UVL, Glencoe, Slot, and Dimacs. This provides an interactive way to explore and analyze the feature models linked to different datasets.

* **Rate Datasets**: This feature allows users to rate each dataset with a score from 0 to 5 stars. When exploring datasets, visual star indicators are displayed, with the number of filled stars corresponding to the dataset’s rating. This provides users with a quick and intuitive way to assess the quality or relevance of datasets based on the community’s ratings.

* **Improve UI**: This feature aims to optimize the user experience when interacting with the platform, focusing on the design and usability of the dataset listing. The implemented improvements include:  

  - **Dataset sorting**: Users can now sort the contents based on the following criteria:
    - Newest first.  
    - Oldest first.  
    - Alphabetical order (A-Z or Z-A).  
    - Fewest feature models first.  
    - Most feature models first.  

  - **Visual redesign**: The top bar, toolbar, and dataset listing have been redesigned to resemble GitHub's style, offering a more modern and familiar user experience.  

  - **Dark mode**: A dark mode has been added, providing an alternative visualization that enhances accessibility and reduces eye strain, especially in low-light environments.  

  These improvements ensure more intuitive and efficient navigation, along with a more attractive and user-focused design.  

* **Upload, Analyse, and Repair UVL**. This feature allows users to upload datasets, validate the syntax of UVL files, and repair any identified issues. It focuses on ensuring the integrity and quality of UVL models through the following capabilities:

  - **Uploading datasets**: Users can upload datasets by providing basic information, including:
    - **Title** (required).  
    - **Description**.  
    - **Publication type**.  
    - **Publication DOI**.  
    - **Tags** (separated by commas).  
    - **Authors' details** (name, affiliation, ORCID).  
    - **UVL models**, which can be uploaded by dragging and dropping files into the interface.  

  - **Syntactic validation**: Once a dataset is uploaded, users can validate the UVL file syntax by clicking the "Check" button. This process involves:
    - Defining the UVL grammar and generating a parser.  
    - Analysing the file to identify and display syntax errors.  
    - Providing tools for error correction and revalidation (using **Flamapy**).  

   This comprehensive approach ensures that datasets are properly validated and that any issues are efficiently identified and resolved, improving the overall reliability of UVL models.


* **New testcases**: This feature aims to increase test coverage by improving Rosemary's testing scripts. Additionally, it seeks to include Selenium tests within the workflows to ensure that all functionalities are automatically tested in a controlled environment, improving the reliability and quality of the software.


* **UVL editor**: This feature provides a graphical and interactive way to edit UVL models. By clicking the "Edit" button, users can modify the content of UVL models directly through a visual interface. Once the edits are complete, users can choose to download the updated file or, if they wish to maintain a version history, they can click the "Save" button to create a new version of the file. This action generates a new dataset, and the user will be redirected to a graphical interface specifically designed to facilitate the creation and editing of UVL models. This tool not only enhances the editing experience but also ensures efficient version control of the models.

* **Download all dataset**: This feature allows users to download all the datasets stored in UVLHub in a compressed zip file. To do so, users can click the button provided to download the datasets in one go. Additionally, there are options to download datasets based on specific criteria. Users can filter datasets by a date range by selecting a start and end date, allowing them to download datasets created within that time period. Alternatively, users can download datasets created by a specific user by entering the user's email address. This functionality makes it easy for users to download datasets according to their needs.

* **Fakenodo**: It is an API integration that enables quick searches in simulated databases. This functionality is useful for both testing and demonstration purposes, providing a secure environment for experimentation without compromising real data. By integrating with the Fakenodo API, it ensures consistent and representative search results, allowing for testing with data volumes that mimic real-world scenarios.

* **Sign up validation**: This feature allows users to register securely by verifying their identity through email validation. The registration interface includes required fields for entering the name, surname, email, and password. The system validates the provided email address to ensure it is valid and correctly associated with the user. Once the registration is complete, a verification email will be sent to the user to confirm their identity before they can fully access the platform. This ensures that the registration process is secure and only verified users can access the application.

* **Bot integration**: This feature allows users to integrate their bot with different platforms like Discord and Telegram for notifications and updates based on selected frequencies. Users can choose to receive notifications either in real-time or on a daily basis at 9 AM. In Discord, the bot requires the channel ID, while in Telegram, the bot needs the chat ID, which can be obtained using a bot that provides this information. Users can configure up to 5 different bots with distinct settings, with a limit of 3 features per bot and a maximum of 3 chat channels per bot.

  The bot can interact with several features:

   - **Flamapy**: The bot sends a message based on the flamapy model, validating and checking the request.
   - **Hub Stats**: Users can access statistics related to UVLHub.
   - **Fakenodo**: The bot checks if the connection to Fakenodo is active or not.
   - **Dataset**: The bot fetches and provides detailed information about the user's datasets. The message includes dataset titles, descriptions, publication types, DOIs, and downloadable files in UVL format. Each dataset will be accompanied by a detailed list of features and constraints, with download links for each file.
   - **Auth**: The bot retrieves information about the person who has configured it, ensuring clarity on which user is managing and interacting with the bot.

* **Dashboard**: This feature allows users to explore various dashboards in UVLHub by selecting different options. Users can view graphs by author, which includes analyzing datasets and visualizations by author. Additionally, they can explore file size distribution by dataset and track the evolution of visualizations, with the option to filter the data by day, month, or year. The dashboard also provides graphs showing the distribution of datasets based on their publication type and insights into the number of downloads for each dataset. These features offer an interactive and comprehensive way to analyze the data and understand the usage patterns within UVLHub.

[Back to Index](#index)

# 4. Overview of the Development Process 

During the development process we use a Kanban board, GitHub, and some rules detailed in other sections. First, we have to create a new in the Kanban board that clearly defines the task and follows our template. This issue must be asigned to a member of the team. After that, we create a new feature or testing branch also following naming convention, either through GitHub's interface or via the terminal in Visual Studio Code. Development takes place in this branch, where the described functionality is implemented, including code changes, database updates, and UI adjustments. The commits must follow conventional commits rules. Once development or testing is complete, a Pull Request (PR) is created with a clear title, description, and reference to the related issue (following the PR template). Depending on the type of the PR, it takes some time or not to be merged, and it is necessary to have a review or not. We use workflows to analyze and merge the branch into develop and main. This workflows ensure lint, testing success, conventional commits notation, codacy analisys, codeQL analisys (for security) and even deploys the branch in a developement server. The issue is then moved to "Pending" until it is merged and, finally, to "Done" once the process is complete. For testing, a separate issue and branch can be created to validate the functionality through unit, integration, UI, and/or performance tests, following the same commit, PR, and review process. When time passes and develop adquires many changes or a milestone end is near, we create a PR for merging all changes to main branch. In this case we also deploy in dockerhub and in production enviroment the application. To resolve some questions you can see sections 5. and 6. It is also recommended to see our full detailed methodology and naming politics in section 3.

[Back to Index](#index)


# 5. Development Environment

For the development environment we will discuss the following points:

1. [Environment](#51-environments)
2. [Database](#52-database)
3. [Tools](#53-tools)
4. [Tests](#54-tests)
5. [Environment Installation](#55-environment-installation)


## 5.1 Environments

### IDE: Visual Studio Code
**Visual Studio Code (VS Code)** is the primary integrated development environment (IDE) used in the project. This IDE was chosen for its versatile extensions, performance, and ability to integrate with modern development tools.

The following extensions are required for the project to work properly:

* **Python**: For advanced development support in Python, since it is the language in which the project is programmed.

* **Python Debbuger**: This extension helps us to debug programs written in Python efficiently. Its main purpose is to help you identify and fix errors or problems in your code by allowing you to inspect its execution step by step.

* **Python Indent**: This extension helps us to manage and improve the behavior of automatic indentation in Python files. Since Python strictly relies on indentation to define code blocks, a tool that manages this efficiently can save time and reduce errors.

* **Docker**: This extension is used to integrate Docker functionalities directly into the development environment. Docker is a platform for creating, deploying, and managing applications inside containers, and this extension makes it easy to work with containers and related resources without leaving VS Code.

* **Flake8**: This extension is used to perform static code analysis on Python projects. It combines the functionalities of tools such as PyFlakes, pycodestyle, and optionally McCabe to identify syntax errors, style issues, and complexity metrics in code.

Some of the extensions that help but are not essential are:

* **Pylance**: This extension is an advanced tool for Python development that significantly improves the editor experience by providing static code analysis and advanced auto-completion features. It is an add-on to the native Python support in VS Code and uses the Pyright Python analysis engine.

* **Black Formatter**: This extension is used to simplify and standardize file editing by removing or adjusting blank lines in your code or text. Although it is a simple tool, it is useful for maintaining clean and consistent formatting in project files.

These are some extensions that are not essential but highly recommended:

* **PEP8**: This extension is used to help developers follow the style guidelines set out in PEP 8, which is the official style guide for writing Python code. This extension makes code more readable, consistent, and maintainable by aligning with Python best practices.

* **GitHub Actions**: This extension is used to integrate and manage GitHub Actions workflows directly from the editor. GitHub Actions is a continuous integration (CI) and continuous delivery (CD) platform that allows you to automate tasks such as building, testing, deployment, and other actions related to software development.

* **Copilot**: This extension is an AI-powered assistance tool that helps developers write code faster. It uses OpenAI Codex, a language model trained on millions of lines of code, to offer real-time code suggestions directly in the editor.

* **GitLens**: This extension is a powerful tool to improve the experience of using Git in the editor. GitLens provides advanced features for working with Git repositories, making it easier to navigate, understand, and manage the history of changes in your code.

### Operating System

All members of the Serranito-Hub team have been working on Ubuntu 22.04 since the uvlhub repository is not prepared to support Windows, so the entire team decided to make a partition and do it on Ubuntu (the way to make the partition can be seen in the repository's [here](https://github.com/EGC-Serranito/serranito-hub/tree/WI_Create_Wiki/feature_add_docs_and_images?tab=readme-ov-file#ubuntu-partition-manual)).

[Development Environment](#5-development-environment)
or [Back to Index](#index)

## 5.2 Database

Only one database was used in the project:

* **MariaDB**: is a robust, fast, and scalable database that offers all the advantages of MySQL with significant improvements in performance, security, and advanced features. Given its zero cost, ease of integration with common technologies like Flask and Django, and ability to handle growing web applications, it is an excellent choice for your project.

[Development Environment](#5-development-environment)
or [Back to Index](#index)

## 5.3 Tools

Let's define the different tools that have been used to carry out the project

### Selenium

Selenium is a software testing automation tool that is primarily used for testing web applications. It allows you to interact with a browser programmatically, simulating real-life user actions such as clicking buttons, filling out forms, or browsing web pages. Selenium is especially useful for performing user interface (UI) testing and ensuring that a web application works correctly across different browsers and environments.

### Flask

Flask is a lightweight and minimalist web framework for developing web applications in Python. It is known for its simplicity and flexibility, making it a popular choice for developers looking to build web applications quickly, without the complexity of other larger, heavier frameworks.

### Zenodo

Zenodo is a data storage and distribution platform for scientific publications, which allows researchers and scientists to share, archive and access research data, academic publications, technical reports and other types of scholarly materials. Zenodo is designed to facilitate data sharing and improve the visibility of research on a global level. It is an open and free initiative, supported by CERN (European Organization for Nuclear Research), and has become one of the most popular platforms for storing open access research resources.

### Vagrant

Vagrant is a virtualization and development environment management tool that enables developers to easily and efficiently create and manage virtual machines (VMs). Vagrant was designed to simplify the creation and maintenance of consistent development environments, ensuring that the local development environment is similar to the production environment, facilitating team collaboration and dependency management.

### Docker

Docker is a containerization platform that enables developers to efficiently and consistently package, distribute, and run applications in any environment. Containerization refers to the technique of bundling an application and all of its dependencies (such as necessary libraries, configurations, and tools) into an isolated container, which can run reliably on any machine that supports Docker.

[Development Environment](#5-development-environment)
or [Back to Index](#index)

## 5.4 Tests

We have used several test design strategies following the criterion of syntactic coverage (covering the largest number of lines of code possible)

The ones we have used have been equivalent sets, dividing the application into testable modules, and we have mixed it with the CRUD test (create, read, modify, read, delete, read) and with the study of limit values, testing the maximum values ​​allowed.

On the other hand, the technique based on known errors was also applied, that is, focusing on the parts that we know are most susceptible to failures.

We have distinguished between several types of tests:

* **Unit tests**: to test specific functionalities and methods in isolation.

* **Integration tests**: to ensure good connection and communication between components.

* **Interface tests**: to test the frontend and the system as a whole using Selenium.

* **Load tests**: using Locust to study the performance of the application.

Finally, we have automated the unit tests so that they are executed in the workflows when committing to `develop` and `main`

[Development Environment](#5-development-environment)
or [Back to Index](#index)

## 5.5 Environment Installation
To install the project manually, follow these steps:

First you must clone the repository and access its directory:

`git@github.com:EGC-Serranito/serranito-hub.git`

`cd serranito-hub`

After this, you will need to follow the instructions on the uvlhub installation manual page which you can find [here](https://docs.uvlhub.io/installation/manual_installation)

[Development Environment](#5-development-environment)
or [Back to Index](#index)

# 6. Change Proposal Exercise

The proposed change is as follows:  

*As a user, I want to be able to add datasets to a "Favorites" list so that I can quickly access the datasets I use most frequently without having to search for them every time.*

To implement it, follow these steps:

1. [Creating an Issue in Kanban](#61-creating-an-issue-in-kanban)
2. [Creating a Branch for Development](#62-creating-a-branch-for-development)
3. [Development in the Branch](#63-development-in-the-branch)
4. [Commit and Push Changes](#64-commit-and-push-changes)
5. [Create a Pull Request](#65-create-a-pull-request)
6. [Creation and Execution of Tests for the Functionality](#66-creation-and-execution-of-tests-for-the-functionality)


## 6.1 Creating an Issue in Kanban

#### Accessing the Kanban Board:

-   Access the project Kanban board on GitHub.
    

#### Creating a New Issue:

1.  Select the **"New Issue"** button.
    
2.  Fill in the information:
    
**Title:**

`WI Favourite Datasets - feature add datasets to favorites list`

**Description:**

```
**Summary:**
Implement a feature allowing users to add datasets to a "Favorites" list for easy access.

**Detailed Description:**
- Allow users to click a "Favorite" button to add datasets to a list of favorites.
- Display the list of favorites on the user profile page.
- Allow the user to easily remove datasets from the favorites list.

**Priority:** Medium
Fusion change relevance: Show
```

3.  Assign the Issue to one or more people.
    
4.  Move the Issue to the **"Ready"** column on the Kanban board to indicate that it is ready to start.
    

[Change Proposal Exercise](#6-change-proposal-exercise)
or [Back to Index](#index)

## 6.2 Creating a Branch for Development

This can be done in several ways:

### 6.2.1 From GitHub (Graphical Interface):

1.  Access the main page of the repository on GitHub.
    
2.  Select the branch selector.
    
3.  Write the name of the new branch following the convention: `WI_Favourite_Datasets/feature_favourites_list`
    
4.  Click **"Create branch"**.
    

### 6.2.2 From Visual Studio Code:

1.  Open the project in Visual Studio Code.
    
2.  Create a new branch by executing the following command in the integrated terminal:
    

```
git checkout -b WI_Add_datasets_to_Favourites_list/feature_favourites_list
```

[Change Proposal Exercise](#6-change-proposal-exercise)
or [Back to Index](#index)

## 6.3 Development in the Branch

#### Kanban Update:

-   Move the Issue to the **"In Progress"** column.
    

#### Implementation:

1.  Design and code the functionality defined in the Issue.
    
2.  Add the "Favorite" button to the datasets.
    
3.  Create a database table to store the favorites information.
    
4.  Update the user profile interface to display the list of favorites.
    
5.  Implement the logic for adding and removing favorites.
    
[Change Proposal Exercise](#6-change-proposal-exercise)
or [Back to Index](#index)

## 6.4 Commit and Push Changes

#### Save Changes Locally:

1.  Make commits as changes are made with a descriptive message:  
    An example would be:
    

```
git add *
git commit -m "feat: Add 'Favorite' button and backend logic"
```

#### Push Changes to GitHub:

1.  Push the commits to the remote branch with the command:
    

```
git push origin WI_Add_datasets_to_Favourites_list/feature_favourites_list
```

#### Verify on GitHub:

-   Confirm that the changes are correctly reflected in the corresponding branch.
    
[Change Proposal Exercise](#6-change-proposal-exercise)
or [Back to Index](#index)

## 6.5 Create a Pull Request

Once the changes are ready to be integrated into the main `develop` branch, create a Pull Request.

#### Creating the Pull Request:

1.  Go to the repository page on GitHub and select the functionality branch.
    
2.  Click **"Compare & pull request"**.
    
3.  Complete the title with:
    

`show-WI Favourite Datasets - feature favourite list`

4.  To ensure  that the Issue is automatically closed once the PR is merged, add in the PR description:
 

```
Closes #<issue number>
```

    
5.  Move the Issue to the **"Pending"** column in the Kanban.
    

#### PR Analysis and Merge:

1.  Allow the automatic workflows to analyze the Pull Request.
    
2.  Once approved, wait for the workflow to merge it automatically into the `develop` branch.
    
3.  Move the Issue to the **"Done"** column in Kanban.
  

[Change Proposal Exercise](#6-change-proposal-exercise)
or [Back to Index](#index)

## 6.6 Creation and Execution of Tests for the Functionality

### 6.6.1 Creating an Issue for Testing

#### Creating the Issue:

1.  Select **"New Issue"** and complete the information:
    

**Title:**

`WI Favourite Datasets - feature create tests`

**Description:**

```
**Summary:**
Validate the functionality of adding and managing datasets in the "Favorites" list.

**Detailed Description:**
- Test the addition of datasets to the favorites list.
- Validate the display of favorites in the user profile.
- Test the removal of datasets from the favorites list.
- Ensure data persistence in the database.
- Verify UI interactions for adding and removing favorites.
- Confirm API responses for favorite-related operations.

**Priority:** Medium
Fusion change relevance: Show
```

2.  Assign the Issue to one or more people.
    
3.  Move the Issue to the **"Ready"** column in the Kanban.
    

### 6.6.2 Creating a Branch for Testing

#### From GitHub:

1.  Create a new branch following the convention: `WI_Test_Favourites_List/create_tests`
    

#### From Visual Studio Code:

1.  Execute:
    

```
git checkout -b WI_Test_Favourites_List/tests
```

### 6.6.3 Test Development

#### Implementation:

1.  Design unit tests for the functionality.
    
2.  Create integration tests to validate:
    
    -   Addition of favorites.
        
    -   Removal of favorites.
        
    -   Display of favorites in the profile.
        
    -   Verify data persistence in the database.
        
    -   Validate API responses for favorite-related operations.
        
3.  Design Selenium tests.
    
4.  Design Locust tests.
    

#### Kanban Update:

-   Move the Issue to the **"In Progress"** column.
    

### 6.6.4 Commit and Push Changes

1.  Commit the test changes as you progress:
    

```
git add .
git commit -m "feat: create unit tests"
```

2.  Push the changes:
    

```
git push origin WI_Test_Favourites_List/tests
```

### 6.6.5 Create a Pull Request

Once the changes are ready to be integrated into the main `develop` branch, create a Pull Request.

#### Creating the Pull Request:

1.  Go to the repository page on GitHub and select the functionality branch.
    
2.  Click **"Compare & pull request"**.
    
3.  Complete the title with:
    

`show-WI Favourite Datasets - create tests`

4.   To ensure that the Issue is automatically closed once the PR is merged, add in the PR description:
    
```
Closes #<issue number>
```

5.  Move the Issue to the **"Pending"** column in the Kanban.
    

#### PR Analysis and Merge:

1.  Allow the automatic workflows to analyze the Pull Request.
    
2.  Once approved, allow the workflow to merge it automatically into the `develop` branch.
    
3.  Move the Issue to the **"Done"** column in Kanban.

[Change Proposal Exercise](#6-change-proposal-exercise)
or [Back to Index](#index)

# 7. Conclusions and Future Work

In this project, we have learned that, in addition to the importance of what is done, the key factor is how it is done. Throughout the development of the app, we have understood that evolution and change management are essential to adapting to new needs and challenges, as well as to constantly improving the user experience.

One of the main lessons learned has been the need for clear organization and communication within a large team. It is crucial that each team member understands the impact of their work on the overall system to avoid the "bus factor." We have also learned that each team member has unique skills and strengths, and the key to success lies in learning from one another and fostering an environment of collaboration and commitment. The synergy generated by leveraging the diverse skills of team members has been essential to moving the project forward.

Furthermore, we have found that working with well-defined workflows has been a positive aspect, as it has allowed for more efficient task management and improved coordination between team members, which will lead to a more organized and productive future.

To avoid future issues, an important improvement would be to make each team member more aware of the complete functionalities being developed, ensuring that everyone understands how their contributions integrate into the overall system. This will not only optimize the workflow but also improve the quality of the final product.

Looking ahead, several improvements are proposed that have not been implemented in the current version of the app but could be developed in the next phase:

1.  **Language Change:** Allow users to select their preferred language, making the app more accessible to a global audience.
    
2.  **Accessibility for People with Disabilities:** Incorporate accessibility features such as screen readers, text-to-speech, and high-contrast options to ensure all users can interact with the app effectively.
    
3.  **Duplicate Dataset Detection:** Implement a system for detecting and handling duplicate datasets, which would improve efficiency and accuracy when working with large volumes of data.
    
4.  **Calendar Integration:** Add the ability to integrate datasets with calendars (e.g., Google Calendar), allowing users to organize and schedule tasks related to the data.
    
5.  **Search History:** Create a personalized search history so users can quickly access datasets they have previously consulted.
    

In summary, this project has been a valuable learning experience both technically and in terms of teamwork, and the proposed improvements will help make the app even more useful and accessible to users in the future.

[Back to Index](#index)

# 8. AI Usage Declaration

In this project, AI has been used as a tool to assist and enhance various processes, rather than replacing human knowledge and expertise. The application of AI has been carefully supervised, with changes and adjustments made to ensure its proper functioning. Below is a list of files and tasks where AI has been utilized:

- **Auto-merge-ask-pr.yml**: 50% AI used for generating patterns.
- **Auto-merge-show-pr.yml**: 50% AI used for generating patterns.
- **Label-issue.yml**: 40% AI used for generating patterns.
- **SECURITY.md**: 90% AI used for content generation.
- **CONTRIBUTING.md**: 70% AI used for content generation.
- AI has been used in the creation, improvement, and correction of tests, always with human supervision and with adjustments made where necessary.
- AI has been used for CSS improvements.
- AI has been employed to refactor large functions, breaking them down into smaller, more manageable components.
- AI has also been used to assist in converting written content into Markdown format.

These actions demonstrate how AI has been applied to optimize and streamline various aspects of the project, always with human oversight to maintain quality and accuracy.


[Back to Index](#index)