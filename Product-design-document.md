## Functional requirements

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