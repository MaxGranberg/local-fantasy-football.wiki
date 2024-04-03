## 1. Functional Requirements

I have chosen to handle my functional requirements as issues: https://github.com/MaxGranberg/Local-Fantasy-Football/issues Here will also the product backlog with all the issues be and contains everything that needs to be done in the project. Before each iteration the most prioritized issues will be chosen and worked on during the week. The backlog will be updated with new issues continuously.\
\
More specific issues/requirements to the project and its part will be in the product backlog and not in this document. For example, the issues regarding my API will be mentioned in the backlog with a link to the API project and its own issues that are more specific.
\

## 2. Non-functional Product Requirements

1. **Usability:** Applikationen ska vara enkel att använda och förstå för personer med olika tekniska erfarenheter, inklusive äldre användare och de som är nya till digitala plattformar.
2. **Performance:** The application will be a SPA which provides fast and smooth interaction with it which results in an enjoyable user experience.
3. **Security:** Users passwords and data will be stored securily. The application will use strong security measures to protect user details and make sure all user data is encrypted.
4. **Platform:** The application should be able to run on differrent platforms and browsers without any trouble. First priority is optimization for web browsers, not as much focus on mobile usage until maybe later on in the project.
5. **Deployment:** Will use automated tools and processes to make sure there is a smooth and efficient deployment of the application. For the deployment Heroku will be used.

## 3. Non-functional Organizational Requirements

* **Frontend-technology:** JavaScript och React
* **Backend-technology:** Node.js and Express
* **Database:** MongoDB Atlas
* **Production enviroment:** Heroku
* **Development enviroment:** Visual Studio Code
* **Version management:** GitHub
* **Platforms:** Browsers (ex. Chrome, Firefox, Edge and Safari)

### 3.1 Version management

For this project, GitHub will be used as the version control system. During the development process, a linear workflow will be used initially, where all changes and improvements will be made directly in the main branch. Once the application is considered somewhat complete and functions as expected, the project will transition to using the Feature Branch Workflow to manage improvements and changes. In this workflow, a new branch will be created for each feature or improvement, and once the work is complete and tested, the branch will be merged back into the main branch.

### 3.2 Code Standard

The project will use the Airbnb JavaScript Style Guide and the Airbnb React Style Guide as the basis for code standards. These standards will be implemented using ESLint, ensuring that the code is consistent and easy to read throughout the project. For the API that will be created, I will use the LNU ESlint config that I am familiar with from previous projects. If any specific deviations from these standards are needed, this text will be updated.

### 3.3 Code Documentation

During the project, I will use comments in the code to explain what different parts do and why. This makes it easier for both me and others looking at the code to understand its purpose.

To document the API, I will use JSDoc and Swagger, which automatically create an overview documentation based on code comments. This helps to quickly find and understand functions and modules in the project.

Regarding React components, I will use PropTypes to define and validate prop types. This helps us ensure that the components are used correctly and that the right data types are passed as props.

## 4. Non-functional External Requirements)

### 4.1 Ethical Requirements
The platform should be a safe and welcoming environment for all users. It is important to create an atmosphere that counteracts harassment, discrimination, and negative behavior. Measures should be taken to monitor and manage inappropriate usernames and team names. This application should be a secure and safe place where users do not risk being offended.

### 4.2 Laws & Standards
Since the application only collects usernames chosen by the user themselves, no personal data is processed in accordance with the definition under GDPR. This means that the user does not need to be informed that their personal data is being used to provide the services offered by the application, as no personal data is collected.