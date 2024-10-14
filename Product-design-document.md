# Introduction

## Product Description:
The project entails a bank account management system which is designed to handle the creation and management of customer bank accounts.  
The purpose of this project was carrying out an upgrade to the underlying system that introduces new functionalities such as adding a “country” field to the account data and displaying a homepage at the root URL of the web application.  
This project enables better user experience and supports international banking features.

## Objectives:
- Develop and deploy a scalable web application.
- Ensure efficient development on Github
- Provide a user-friendly interface for welcoming the user that redirects them to the account creation and management interface.
- Allow the submission of a “country” field in account data.
- Deploy a User Acceptance Testing (UAT) environment for testing purposes.

## Important Features and Capabilities:
- Home page display at the root URL.
- Country field added to bank accounts.
- Backend integration with a PostgreSQL database for UAT and DEV environments, integration with SQLAlchemy local database for local environment.
- Frontend developed using Vue.js.
- Infrastructure built on Azure using App Services and PostgreSQL.

## Assumptions and Constraints

### Assumptions:
The following assumptions are made in the design and development of the software:

1. **Availability of a hardware/software platform:**
   - It is assumed that all necessary hardware (e.g., computer) and software (e.g., VSCode, libraries, internet access) will be available throughout the project lifecycle and provided by the student developing it.
   - The project assumes the continuous availability of the Azure platform for deployment and testing and sponsorship by IE University for the paid deployment possibilities. As there is a big undistributed reliance on Azure for core components like App Service, PostgreSQL, and App Service Plans Azure outages and and maintenance windows should also be taken into account, specifically during the deployment period which due to class planning falls on a one week window.

2. **Developments in technology:**
   - The project assumes no major technological disruptions during the 6-week development and deployment timeline that would impact the chosen technology stack (e.g., Flask for the backend, Vue.js for the frontend, and Azure for deployment). This comes after major technological disruptions have wreaked havoc this year. The continued availability of Azure is crucial but so is the availability of VSCode etc.

3. **Availability of personnel:**
   - The project assumes that all necessary team members (developers, testers, and DevOps engineers—who are concentrated to the single student, Els, taking care of all of this) will be available throughout the development phase with no extended absences (such as sickness) that could delay the project as the submission deadline is not flexible.

4. **Availability of specific equipment:**
   - It is assumed that any required equipment or infrastructure such as access to cloud resources (Azure) will remain available and will not face limitations that could impact the project, this includes any severe restrictions for budgeting reasons by IE university for the deployment of the application.

### Constraints:
The following constraints are imposed on the design of the software:

1. **Standards (including hardware and software) imposed on the solution:**
   - The system must adhere to Azure deployment standards ensuring compatibility with Azure services (and be deployable via a B1 plan). They also have to adhere to and be compatible with the specific Azure setup required for this project, OS: Linux-based servers running Ubuntu 22.04 LTS. DB: PostgreSQL Flexible Server on Azure, configured with 1 vCore, 2 GiB memory, and 640 max IOPS.
   - The software should comply with general web application security standards ensuring secure communication (HTTPS) and secure handling of sensitive data.
   - The specific Frontend and Backend development strategy and tools were given to the student, with very little variation ability from those guidelines. This constraints the student from using different languages for front or backend, or makes it very difficult. Also as the overall system setup was given to the student, very little varying from it is possible.

2. **Schedule:**
   - The UAT environment must be deployed within a strict 6-week timeline from the start of development. Any delays beyond this period will not be possible as there is a hard deadline for the submission of the project and delays may be penalised.

3. **Budget:**
   - There is no budget constraint in terms of Azure deployment per-se for this project since it is being sponsored by IE University, meaning all development and deployment costs on Azure are covered. However there is still cost of manpower which is also free as this project is aimed at educating the developer and no fees for any other infrastructure (software, hardware) apply or are covered by the developing student.

4. **Preferred Software Programming Languages:**
   - The backend is developed using Python (Flask) while the frontend is developed using JavaScript (Vue.js). These technologies have been selected and must remain consistent throughout the development process.

5. **Required Development Tools:**
   - The project will use GitHub for version control, CI/CD pipelines (GitHub Actions), and Azure for deployment.
   - Required testing tools include pytest for backend unit and functional tests.

6. **Handling of Security Requirements:**
   - The system must ensure secure data transmission using HTTPS for all API interactions.
   - Sensitive data (e.g., database credentials, API keys) must be securely stored using Github Secrets, Azure Key Vault or environment variables.

7. **Potential Risks:**
   - The main risk to the project is the failure to meet the 6-week timeline, which could delay the User Acceptance Testing phase and overall project deployment as there is only one student developing it.
   - There is also a risk of technological disruptions or service outages on Azure, which could impact deployment and testing.

8. **Policy and Regulation:**
   - As the system is developed, tested and deployed in EU upon production it must comply with any applicable data privacy regulations (GDPR) in handling sensitive user data.

## General System Description
<img width="578" alt="Screenshot 2024-10-14 at 15 50 55" src="https://github.com/user-attachments/assets/78207b55-ace6-45a0-9434-4ed01be17d99">

### System Context
The proposed bank account management system consists of three main components: the **Frontend**, the **Backend**, and the **Database**. Each component plays a specific role in the overall architecture of the system.

- **Frontend (Vue.js):**  
  - **Function:** The frontend is responsible for rendering the user interface and allowing users to interact with the system (e.g., creating, updating, and deleting bank accounts).
  - **Interface:** The frontend communicates with the backend through HTTP requests (using REST API endpoints). It sends data such as form submissions (for creating and updating accounts) and receives data (e.g., account details) from the environment appropriate backend link.

- **Backend (Flask API):**  
  - **Function:** The backend acts as the core data processing engine. It processes requests from the frontend, performs business logic, and interacts with the database.
  - **Interface:** The backend exposes RESTful API endpoints for the frontend to communicate with. It validates inputs, handles CRUD operations, and communicates with the database.

- **Database (PostgreSQL):**  
  - **Function:** The database stores data such as user bank account id, account details (balance, currency, country), activity status of the account.
  - **Interface:** The database interfaces with the backend using SQL queries executed through an ORM (SQLAlchemy), where data is queried, inserted, updated, or deleted.

### Infrastructure Architecture Design
The system is deployed across multiple environments: local development, cloud development (on Azure), and user acceptance testing (UAT). Below is a description of each environment’s infrastructure and architecture.

#### Infrastructure Components:
- **Azure App Service (Web Apps) for UAT and DEV deployments:**
  - **Function:** Hosts the frontend (Vue.js) and backend (Flask API) as web applications.
  - **Configuration:** Each environment (Dev, UAT) runs a separate instance of Azure App Service to ensure isolation and scalability. For production, an additional instance may be deployed. They also run on seperate resource groups, BCSAI2024-DEVOPS-STUDENTS-A-DEV and BCSAI2024-DEVOPS-STUDENTS-A-UAT respectively.

- **Azure Database for PostgreSQL used in DEV and UAT:**
  - **Function:** Serves as the relational database for storing all bank account data.
  - **Configuration:** A separate database instance is provisioned for each environment (Dev, UAT, etc.) to ensure data isolation and maintain security.

# Environments Design

The system will require three main environments: **Local Development**, **Cloud Development**, and **User Acceptance Testing (UAT)**. Each environment serves a specific purpose during the software development lifecycle.

## 1. Local Development Environment:

- **Local Development environment:**
  - **Function**: Runs the frontend (Vue.js) and backend (Flask) locally for developing and testing new features, specifically the new country attribute and the new homepage. The backend connects to a local SQLite database (local.db), while the frontend communicates with the backend through local API calls.
  - **Configuration**: Frontend:
	-	Vue.js runs on http://localhost:8080 using npm run serve.
	-	Environment variables: NODE_ENV=local, VUE_APP_API_URL=http://localhost:5000.
  - **Backend** :
	-	Flask runs on http://localhost:5000 using flask run with FLASK_DEBUG=1.
	-	Configuration: Uses LocalConfig to connect to sqlite:///local.db.
	-	Environment variables: ENV=local, FLASK_DEBUG=1.
  - **Database**: A local SQLite database (local.db) is used for data storage and testing.

## 2. Cloud Development Environment (Dev):

- **Purpose**: A cloud-based environment used for integration testing.
- **Components**:
  - **Frontend**: Hosted on Azure App Service.
  - **Backend**: Hosted on Azure App Service.
  - **Database**: Azure Database for PostgreSQL.
- **Configuration**: This environment mirrors the UAT and Production environments closely, allowing for the testing of the system in a cloud environment.

## 3. User Acceptance Test (UAT) Environment:

- **Purpose**: A dedicated environment for professors or testers to perform User Acceptance Testing.
- **Components**:
  - **Frontend**: Hosted on Azure App Service.
  - **Backend**: Hosted on Azure App Service.
  - **Database**: Azure Database for PostgreSQL.
- **Configuration**: The UAT environment has its own separate instance of the web app and database to ensure data isolation. It mirrors the production environment, allowing for testing before production releases.

# Release Strategy

The release strategy for the IE Bank system involves a structured deployment process across three main environments: **Local Development**, **Development (DEV)**, **User Acceptance Testing (UAT)**, and ultimately **Production**. This approach ensures that code and infrastructure are thoroughly tested and validated before being promoted to production.

## 1. Local Development:
- **Purpose**: Used for developing and testing features (e.g., new country attribute) locally.
- **Process**:
  - Developers run the frontend (Vue.js) and backend (Flask) locally with a local SQLite database (`local.db`).
  - Once a feature is tested locally, the code is committed and pushed to the version control system (GitHub).

## 2. Development Environment (DEV):
- **Purpose**: Testing the integration of the application in a cloud environment.
- **Deployment Process**:
  - Changes pushed to GitHub trigger **GitHub Actions**, which run integration tests.
  - Upon successful tests, code is automatically deployed to the **DEV environment** in **Azure App Services**.
  - The **Azure PostgreSQL** instance is used to simulate real-world data interactions.
  - Infrastructure and resources are provisioned using **Bicep files** with parameters specific to the DEV environment (`dev.parameters.json`).

## 3. User Acceptance Testing (UAT):
- **Purpose**: Validating the application with real-world scenarios and ensuring the feature set is complete.
- **Deployment Process**:
  - After DEV validation, the same codebase is promoted to the **UAT environment** using **GitHub Actions**, when the code is pull requested to be added to the main branch.
  - The UAT infrastructure (App Services, PostgreSQL) is deployed using **Bicep** with environment-specific configurations (`uat.parameters.json`).
  - Testers (fellow students) and the professor validate functionality, including newly introduced features (e.g., country attribute), to ensure they meet business requirements.

## Infrastructure Deployment:
- **Bicep Templates**: Used for deploying infrastructure resources across environments (App Service, PostgreSQL).
- **Environment-Specific Parameters**:
  - **Parameter files** (`dev.parameters.json`, `uat.parameters.json`) provide environment-specific settings.
  - Consistent provisioning of resources across environments ensures that the system behaves the same in each stage of the release process.

# Functional requirements

| Requirement ID | Description | Engineering Algorithms/Business Rules | Source of Inputs | Range of Validity/Validation | Processing Requirements | Outputs Required |
|----------------|-------------|----------------------------------------|-------------------|------------------------------|--------------------------|-------------------|
| **FR-01** | Allow users to create a new bank account | Generates unique account number, captures name, currency, and country | Manual data entry (name, currency, country) | Name, currency, country must be non-empty | Validate required fields | New account details in JSON format |
| **FR-02** | Allow users to retrieve all existing accounts | None | GET request to API (/accounts) | None | Fetch all accounts from the database, handle errors | List of accounts in JSON format |
| **FR-03** | Retrieve a single account by ID | None | GET request to API (/accounts) with ID as URL parameter | Account ID must exist, return 404 if not found | Fetch account by ID, log errors if not found | Account details in JSON format |
| **FR-04** | Update existing account details | Updates specific fields (name, country) | Manual data entry (name, country) | Name and country must be non-empty | Validate inputs, ensure account exists, handle database errors | Updated account details in JSON |
| **FR-05** | Delete an account by ID | Deletes the account if it exists | Account ID (URL parameter) | Account ID must exist, return 404 if not found | Verify account existence, handle database errors | Deletion confirmation message |
| **FR-06** | Ensure unique account numbers | Randomly generates 20-digit account number | Automatically generated | Must not duplicate existing account numbers | Check for uniqueness in database, retry if collision occurs | Unique account number |
| **FR-07** | Provide error messages for missing fields | Checks for missing required fields | Manual data entry (incomplete form) | Fields must not be empty | Validate required fields, return 400 Bad Request on errors | Error message in JSON format |
| **FR-09** | Display list of accounts in the accounts page | Fetch all accounts and display in table format | GET request to API (/accounts) | All accounts must be fetched from backend API | Display accounts in a table format with details | Accounts list displayed on frontend |
| **FR-09** | Display homepage when users access the root URL | Load homepage with welcome message | URL Access ("/") | None | Serve the homepage component from frontend | Display welcome message and navigation to accounts page |
| **FR-10** | Return 404 for non-existent account deletions | Ensures account exists before deletion | Account ID (URL parameter) | Account must exist, return 404 if not found | Check existence, handle errors, rollback on failure | 404 error message |
| **FR-11** | Support account creation through POST API | Validates input, saves new account to database | JSON payload (name, currency, country) | Name and country must be non-empty; currency must be valid | Validate fields, log action, store in database | Created account details in JSON |
| **FR-12** | Return appropriate HTTP status codes | Sends appropriate status codes (200, 400, 404) | API requests (POST, GET, PUT, DELETE) | Must return correct status codes based on operation outcome | Validate operation success, return status codes accordingly | HTTP status codes (200, 404, etc.) |
| **FR-13** | Display confirmation on account deletion | Sends confirmation message to frontend after account is deleted | Account deletion | None | Verify deletion success, log action | Confirmation message |
| **FR-14** | Generate unique account number | Uses random number generator | Automatically generated (on account creation) | Account number must be unique | Ensure account number uniqueness in database | Unique account number |
| **FR-15** | Allow users to navigate to accounts page from homepage | Provide a navigation button from homepage | Button click on homepage | Button click must be valid and linked to accounts page | Redirect to accounts page upon button click | Navigate to accounts page |
| **FR-16** | Display specific account details on account page | Show full details for selected account | GET request to API (/accounts/{id}) | Account ID must exist | Fetch and display full account details | Account details page |
| **FR-17** | Confirm before deleting an account | Prompt users with a confirmation dialog before deletion | User confirmation (manual input) | User must confirm account deletion | Display confirmation dialog, handle user input | Deletion confirmation or cancellation |
| **FR-18** | Allow users to cancel deletion of an account | Cancels account deletion when user chooses "Cancel" | User confirmation (manual input) | Deletion is canceled if user selects "Cancel" | Abort deletion process, return to accounts page | Return to accounts page |
| **FR-19** | Ensure accounts are retrieved in alphabetical order | Accounts must be displayed in alphabetical order | GET request to API (/accounts) | Account names must be sorted alphabetically | Fetch and sort accounts alphabetically | Sorted accounts list in JSON |
| **FR-20** | Set balance to zero by default | Automatically sets account balance to 0 upon creation | Automatically generated (on account creation) | Balance must be zero initially | Set balance to 0 during creation | Account balance initialized to 0 |

## Non-functional requirements
#### Security
| NFR ID | Description | Status |
|--------|-------------|--------|
| **NFR-S-01** | Ensure that all communication between the frontend and backend is encrypted using TLS (HTTPS). | Implemented |
| **NFR-S-02** | Ensure that database credentials and secrets are stored securely using Github secrets. | Implemented |
| **NFR-S-03** | Enable IP whitelisting to restrict access to the database and backend services from untrusted sources. | In progress, to be implemented in next UAT deployment |
| **NFR-S-04** | Set up alerts for suspicious login attempts or unusual API usage patterns. | Not implemented, to be done in production deployment |
| **NFR-S-05** | Restrict direct access to the database from the internet, only allowing connections via secure routes. | Not implemented, to be done in next UAT deployment |

#### Availability and reliability

| NFR ID | Description | Status |
|--------|-------------|--------|
| **NFR-AR-01** | Ensuring that the application has at least 99.9% availability per Azure's Service Level Agreement (SLA). | in-progress |
| **NFR-AR-02** | Ensuring that the system can handle a minimum of 100 concurrent users without performance degradation. | in-progress |
| **NFR-AR-03** | Scheduling of maintenance during low-traffic periods (22:00-05:00) to minimize impact on users in the UAV. | implemented |
| **NFR-AR-04** | Implement automatic scaling of the backend services to accommodate high traffic or usage spikes. | in-progress |
| **NFR-AR-05** | Provide real-time monitoring of the backend's API response times and latency. | in-progress |

#### Recoverability

| NFR ID | Description | Status |
|--------|-------------|--------|
| **NFR-RC-01** | Implement daily automated backups of the PostgreSQL database. | in progress |
| **NFR-RC-02** | Ensure that backups are stored in a geographically separate region for disaster recovery. | in progress |
| **NFR-RC-03** | Restore the system to operational status within 1 hour after a disaster or system failure. | in progress |
| **NFR-RC-04** | Provide point-in-time recovery for the database to minimize data loss in case of failure. | in progress |
| **NFR-RC-05** | Regularly test the disaster recovery plan to ensure that recovery procedures work as expected. | in progress |

#### Business Continuity

| NFR ID | Description | Status |
|--------|-------------|--------|
| **NFR-BC-01** | Ensure that the system can continue operating during regional outages by utilizing multi-region deployments. | in progress, to be in done in production deployment |
| **NFR-BC-02** | Maintain a secondary backup of critical data in a different Azure region. | In progress |
| **NFR-BC-03** | Implement automated failover to a backup region in the event of a primary region outage (North Europe) | In progress |
| **NFR-BC-04** | Ensure that communication with customers remains uninterrupted during a disaster via a status page or notifications. | In progress, to be added to the welcome page as an additional feature before deploying to production. |
| **NFR-BC-05** | Document and test business continuity plans twice a year to ensure preparedness for unexpected events. | Done |

#### Cost management

| NFR ID | Description | Progress |
|--------|-------------|----------|
| **NFR-CM-01** | Monitor and manage cloud resource usage to ensure cost-efficiency across all environments (Dev, UAT, Prod). | Done |
| **NFR-CM-02** | Implement auto-scaling for the backend services to reduce costs during low traffic periods. | in-progress, to be done in production deployment |
| **NFR-CM-03** | Limit the number of environments running concurrently (e.g., shutdown UAT during non-working hours). | Done, UAT and DEV are both shut down periodically to not exhaust resources |
| **NFR-CM-04** | Ensure that the system's design maximizes performance while minimizing operational costs. | Done, the only amassed cost so far is that of cloud deployment |
| **NFR-CM-05** | Use Azure Cost Management and Billing tools to track and optimize cloud resource expenses. | in-progress, will be properly implemented during deployment |

#### System maintenance and support

| NFR ID | Description | Status |
|--------|-------------|--------|
| **NFR-MS-01** | Implement real-time monitoring of the system using Azure Monitor and Application Insights. | To be done in production deployment |
| **NFR-MS-03** | Perform weekly maintenance to apply security patches and software updates without impacting system uptime. | implemented |
| **NFR-MS-04** | Ensure that logs are retained for a minimum of 30 days for auditing and troubleshooting purposes. | To be done in production deployment |
| **NFR-MS-08** | Allow customers to report issues directly through a support page linked to the system. | Not implemented, do be done in production deployment |
| **NFR-MS-06** | Provide 24/7 support for critical system components to minimize downtime. | To be implemented in development |


## Software modelling
#### Use Case and Sequential model
<img width="395" alt="image" src="https://github.com/user-attachments/assets/2aac96ca-a58e-4620-8181-5361d037e415">

| **Use Case Name**   | **Delete Bank Account**                                                                                                                   |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Summary**         | A user can delete an existing bank account. The system asks for confirmation before permanently deleting the account from the database.     |
| **Basic Flow**      | 1. The use case starts when a user selects an account to delete. <br> 2. The system prompts the user with a confirmation message: "Are you sure you want to delete this account?" <br> 3. The user confirms the action by selecting "Ok". <br> 4. The system sends a request to delete the account from the database. <br> 5. The system validates the request and deletes the account from the database. <br> 6. The system displays a success message confirming the deletion. |
| **Alternative Flows** | - Step 3: If the user selects "Cancel" at the confirmation step, the system cancels the deletion process, and the account remains unchanged. <br> - Step 5: If the account cannot be found or the deletion fails, the system displays an error message. |
| **Extension Points** | None.                                                                                                                                    |
| **Preconditions**   | - The user must have at least one bank account. <br> - The user is authenticated (if applicable).                                          |
| **Postconditions**  | The selected account is permanently deleted from the system.                                                                               |
| **Business Rules**  | - The system must confirm that the account exists before deleting it. <br> - Once deleted, the account cannot be recovered.                 |

<img width="452" alt="image" src="https://github.com/user-attachments/assets/6ebb8d9b-56ed-409c-a0d5-242bdd15251e">


| **Use Case Name**   | **View Bank Accounts**                                                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Summary**         | The user can view a list of all bank accounts associated with their profile. This allows the user to see account details such as the account number, balance, currency, and country. |
| **Basic Flow**      | 1. The use case starts when a user navigates to the accounts page. <br> 2. The system retrieves the list of all bank accounts associated with the user from the database. <br> 3. The system displays the list of bank accounts to the user, including account details (name, currency, balance, etc.). |
| **Alternative Flows** | - Step 2: If no accounts exist, the system displays a message indicating that no accounts are available.                                  |
| **Extension Points** | None.                                                                                                                                    |
| **Preconditions**   | - The user must have an existing account. <br> - The user is authenticated (if applicable).                                                |
| **Postconditions**  | The user is able to view the details of their bank accounts.                                                                               |
| **Business Rules**  | - Only accounts belonging to the user are retrieved and displayed. <br> - Account details (such as balance, currency, and country) must be correctly displayed. |

<img width="300" alt="image" src="https://github.com/user-attachments/assets/3ad039c3-a290-422f-8069-e8b7cd7fa51c">

| **Use Case Name**   | **Create a New Bank Account**                                                                                                              |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Summary**         | In order to open a new bank account, users must provide necessary information such as their name, the currency they wish to use, and the country where the account is based. |
| **Basic Flow**      | 1. The use case starts when a user indicates that they want to create a new bank account. <br> 2. The system presents a form requesting the account holder's name, currency, and country. <br> 3. The user enters the required details and submits the form. <br> 4. The system validates the entered data. <br> 5. The system creates the new account in the database and generates a unique account number. <br> 6. The system displays a confirmation message with the newly created account details. |
| **Alternative Flows** | - Step 4: If any required fields (e.g., name, currency, country) are missing, the system displays an error message and prompts the user to complete the missing fields. |
| **Extension Points** | None.                                                                                                                                    |
| **Preconditions**   | The user must be on the bank accounts page and able to access the account creation form.                                                    |
| **Postconditions**  | A new bank account is created and stored in the system.                                                                                    |
| **Business Rules**  | - The user must provide valid values for name, currency, and country. <br> - The system automatically assigns a unique account number.       |

## Entity relationship diagram

<img width="200" alt="Screenshot 2024-10-14 at 13 32 40" src="https://github.com/user-attachments/assets/242ff454-3961-4f14-ad25-9ee14f76ed0f">

## Data flow diagram
![Blank diagram](https://github.com/user-attachments/assets/32773ca5-649c-4f16-af74-5293e944b75e)

# Software Quality Assurance (SQA) requirements

## Testing Approach: Overview

The current testing approach ensures comprehensive coverage of both **functional** aspects of the bank account management system. The focus is on validating that all key features of the system, including account creation, retrieval, updating, and deletion, function as expected. The overall strategy includes:

1. **Unit Testing**

   Tests individual components, such as the Account model, ensuring that fields and methods work as intended. Unit tests check that the internal logic for account creation, validation, and handling is accurate and aligns with the functional requirements.

2. **Functional Testing**

   Validates the functionality of the system based on the **functional requirements (FRs)** provided. This involves testing the application's API for CRUD operations, ensuring correct data flow between the frontend and backend, and handling errors such as invalid inputs or missing data.

For future purposes testing of non-functional aspects of the systems will be integrated to ensure that the key features not only function but also maintain performance, security, and reliability under various scenarios.

Current testing is executable via pytest and test cases are highlighted below, with regards to the functional requirements they are testing against. The purpose of functional testing via pytest was to get or exceed 80% coverage which I succeeded in (see screenshots of coverage report below)

## Functional Test Cases for Bank Account Management System

| Test Case ID | Description | Preconditions | Test Steps | Expected Result | Tested FR |
|--------------|-------------|---------------|------------|-----------------|-----------|
| TC-01 | Get All Accounts (Basic Response Check) | System is running and accessible | 1. Send GET request to /accounts endpoint | 1. Response status code is 200 OK<br>2. Response body contains a list (even if empty) | FR-02 |
| TC-02 | Get All Accounts with Data Validation | 1. System is running and accessible<br>2. No existing accounts in the system | 1. Create account for Alice using POST /accounts<br>2. Create account for Bob using POST /accounts<br>3. Send GET request to /accounts endpoint | 1. Response status code is 200 OK<br>2. Response body contains at least two accounts<br>3. Alice and Bob's accounts are present in the response<br>4. Account details (name, currency, country) match the created accounts | FR-02 |
| TC-03 | Create Account (Valid Data) | System is running and accessible | 1. Send POST request to /accounts with valid data:<br>   {<br>     "name": "John Doe",<br>     "currency": "USD",<br>     "country": "US"<br>   } | 1. Response status code is 200 OK<br>2. Response body contains the created account details<br>3. Account details match the input data<br>4. Account has a unique account number<br>5. Initial balance is 0.0<br>6. Account status is "Active"<br>7. created_at timestamp is present and valid | FR-01 |
| TC-04 | Create Account with Missing Fields | System is running and accessible | 1. Send POST request to /accounts with missing country:<br>   {<br>     "name": "Jane Doe",<br>     "currency": "EUR"<br>   } | 1. Response status code is 400 Bad Request<br>2. Response body contains an error message indicating missing field | FR-07 |
| TC-05 | Get Specific Account by ID | 1. System is running and accessible<br>2. At least one account exists in the system | 1. Create a new account for Charlie using POST /accounts<br>2. Extract the account_id from the response<br>3. Send GET request to /accounts/{account_id} | 1. Response status code is 200 OK<br>2. Response body contains Charlie's account details<br>3. Account details (name, currency, country) match the created account | FR-03 |
| TC-06 | Update Account | 1. System is running and accessible<br>2. At least one account exists in the system | 1. Create a new account for Dave using POST /accounts<br>2. Extract the account_id from the response<br>3. Send PUT request to /accounts/{account_id} with updated data:<br>   {<br>     "name": "David Smith",<br>     "country": "CA"<br>   } | 1. Response status code is 200 OK<br>2. Response body contains updated account details<br>3. Name is changed to "David Smith"<br>4. Country is changed to "CA"<br>5. Other fields (currency, balance, status) remain unchanged | FR-04 |
| TC-07 | Delete Account | 1. System is running and accessible<br>2. At least one account exists in the system | 1. Create a new account for Eve using POST /accounts<br>2. Extract the account_id from the response<br>3. Send DELETE request to /accounts/{account_id}<br>4. Send GET request to /accounts/{account_id} | 1. DELETE response status code is 204 No Content<br>2. Subsequent GET request returns 404 Not Found | FR-05 |
| TC-08 | Delete Non-Existent Account | System is running and accessible | 1. Send DELETE request to /accounts/99999 (assuming this ID doesn't exist) | 1. Response status code is 404 Not Found<br>2. Response body contains an error message indicating account not found | FR-10 |

## Unit Test Case: Create Account (Account Model)

| Test Case ID | Description | Test Steps | Expected Results | Tested FR |
|--------------|-------------|------------|------------------|-----------|
| TC-Unit-01 | Account Model Initialization and Field Validation | 1. Initialize a new Account instance with:<br>   - name: "John Doe"<br>   - currency: "€"<br>   - country: "US"<br>2. Assert all field values<br>3. Verify account number generation<br>4. Check initial balance<br>5. Validate status setting<br>6. Confirm timestamp creation | 1. account.name == "John Doe"<br>2. account.currency == "€"<br>3. account.country == "US"<br>4. account.account_number is not None and is unique<br>5. account.balance == 0.0<br>6. account.status == "Active"<br>7. account.created_at is not None and is a valid timestamp | FR-01 |

These test cases are comprehensive and provide a 80% coverage of the code, with a 92% coverage of models.py, 78% of routes.py and 74% of **init**.py, ensuring fairly even coverage between all components of iebank_api. All of the tests pass and the code was tested throughout the initial development process and periodically changed to be in accordance to functional requirements and pass the tests. The functional requirements for which the tests were made were prioritized by the developer as they carry the most weight in ensuring the correct functioning of the application by her regard.

<img width="578" alt="Screenshot 2024-10-14 at 15 11 49" src="https://github.com/user-attachments/assets/4bb29eeb-2e25-4177-83f0-64f3f00a8809">
<img width="835" alt="Screenshot 2024-10-14 at 15 12 53" src="https://github.com/user-attachments/assets/ae567aeb-ced7-4a13-88d7-f144d96bffa1">
<img width="851" alt="Screenshot 2024-10-14 at 15 13 11" src="https://github.com/user-attachments/assets/bad2f8e6-1795-48d9-81d8-c4e027ee80c0">

