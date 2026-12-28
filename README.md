# AuthScope
Role-based access control analysis and vulnerability detection.

## Project Overview

AuthScope is a web-based tool designed to help developers and security teams check whether users have access to the correct parts of an application. In many applications, different users have different permissions. For example, a normal user should not be able to access an administrator's dashboard or view another user's private information.

Sometimes these permissions are not configured correctly, which can create security problems. Finding these issues manually can take time, especially when an application has many API endpoints.

AuthScope aims to make this process easier. Users can upload API traffic files (HAR files) collected from different user accounts. The system analyses the requests, compares access between roles and helps identify possible authorization problems. It will also include a basic AI-based anomaly detection component to flag unusual API activity.

The main goal is to help users understand possible access-control problems, their severity and ways to fix them.

---

# Part 1 – Personas

The following personas are proto-personas created by the project group. They represent possible users of AuthScope and are based on our understanding of the problem.

## Persona 1: Alex – Cybersecurity Student

Alex is 23 years old and is studying computer science with an interest in cybersecurity. He has basic knowledge of web applications, APIs and common security problems. He understands concepts such as user roles and permissions but does not have much experience with professional security testing tools. During practical projects, he sometimes finds it difficult to identify whether an API is exposing information that should only be available to another user. He would use AuthScope to upload API traffic and understand possible authorization issues without having to inspect every request manually.

- **Feature Alex would love:** A report that explains detected vulnerabilities and suggests possible fixes.
- **Feature Alex might find confusing:** Detailed technical anomaly scores without an explanation.

## Persona 2: Daniel – Backend Developer

Daniel is 29 years old and works as a backend developer at a small software company. He regularly develops APIs and manages authentication and authorization for different types of users. He is comfortable working with Python, databases and API testing, but security testing is not his main responsibility. He wants to make sure that normal users cannot access administrator functions or information belonging to other users. He would use AuthScope while testing an application to find permission-related mistakes before the application is released.

- **Feature Daniel would love:** Comparing API access between different user roles.
- **Feature Daniel might find confusing:** An AI analysis that flags activity without showing which requests caused the warning.

## Persona 3: Sarah – Junior Security Analyst

Sarah is 26 years old and works as a junior security analyst at a technology company. Her work includes reviewing application activity, checking security reports and helping developers understand possible risks. She has a good understanding of access control and common web security issues, but reviewing large amounts of API traffic manually can be time-consuming. She would use AuthScope to identify suspicious access patterns and get a clearer overview of possible vulnerabilities. The results would help her decide which issues should be investigated first.

- **Feature Sarah would love:** A dashboard showing detected issues and their severity.
- **Feature Sarah might find confusing:** Having to configure too many technical settings before starting an analysis.

---

# Part 2 – Scenarios

## Scenario: Daniel checks API permissions before releasing an application

**Objective:** Daniel wants to check whether the API permissions in his application are configured correctly before releasing a new version.

**Actors:** Daniel, the backend developer, is the main user. The application has two types of accounts: a normal user and an administrator.

**Activities:** Daniel has recently made changes to the application's user management system. Before releasing the update, he wants to check whether each account can only access the information and functions allowed for its role. He logs into the application using a normal user account and an administrator account and records their API traffic. He then uploads the HAR files to AuthScope and provides the expected access rules for the two roles. AuthScope extracts the API requests and compares the access patterns of both accounts. Daniel reviews the results to see which endpoints are accessible to each role.

**Problem / Gap:** During the review, Daniel notices that one endpoint might allow a normal user to access information belonging to another user. This is difficult to identify by looking at the API requests alone. He also wants to know whether any administrator activity looks unusual. Manually checking every endpoint and request would take a lot of time.

**Resolution:** AuthScope compares the observed API access with the expected permissions and highlights possible authorization problems. It can identify cases where a normal user appears to access an administrator-only endpoint or another user's information, provided the required test accounts and expected permissions are available. The AI-based anomaly detection component can also flag unusual activity for further investigation. Daniel reviews the findings, checks their severity and follows the suggested mitigation steps before making changes to the application.

### Gap discovered from the scenario

One important gap is that uploading HAR files alone is not enough to confirm every authorization vulnerability. The system also needs expected role permissions and suitable test accounts. For example, detecting horizontal privilege escalation requires checking whether one user can access another user's data. This means AuthScope must allow users to define or provide the expected access rules before analysing the results.

---

# Part 3 – User Stories

The following user stories are based on Daniel's scenario. They are ordered according to their importance for the first development sprint.

## Prioritised User Stories

| Priority | User story | Reason |
|---|---|---|
| 1 | As a developer, I want to upload HAR files so that I can analyse API traffic collected from different user accounts. | Analysis cannot begin without the traffic data. |
| 2 | As a developer, I want the system to extract API requests from uploaded HAR files so that I can review the endpoints accessed by each account. | The system needs to process the uploaded data. |
| 3 | As a developer, I want to define expected permissions for different roles so that the system can check whether API access matches the intended rules. | Expected permissions are needed to identify access-control problems. |
| 4 | As a developer, I want to compare API access between normal users and administrators so that I can identify endpoints that may be available to the wrong role. | This is one of the main purposes of AuthScope. |
| 5 | As a security analyst, I want to see possible authorization vulnerabilities with their severity so that I can decide which issues need attention first. | Users need to understand the importance of each finding. |
| 6 | As a developer, I want to receive mitigation suggestions so that I can understand how to correct the identified permission problems. | Finding a problem is more useful when a possible solution is provided. |
| 7 | As a security analyst, I want the system to flag unusual API activity so that I can investigate requests that differ from normal behaviour. | This supports the AI-based anomaly detection component. |

## Identifying an Epic

The story about comparing API access and identifying authorization vulnerabilities is quite large. It involves several separate tasks, so it can be treated as an epic.

**Epic:** As a developer, I want to analyse API access permissions so that I can identify possible authorization vulnerabilities.

This epic can be divided into smaller user stories:

1. As a developer, I want to define the expected permissions for each user role so that the system knows which endpoints each role should access.
2. As a developer, I want to compare the API requests made by different roles so that I can find differences in their access.
3. As a security analyst, I want to see endpoints that appear to allow unauthorized access so that I can investigate possible privilege escalation.

These smaller stories are more specific and can be implemented and tested separately.

---

# Part 4 – Feature Identification

## 4.1 Candidate Features from the Scenario

After reviewing Daniel's scenario, the following actions and activities were identified as possible features:

| Activity from the scenario | Candidate feature |
|---|---|
| Record API traffic | Capture API traffic through external browser or testing tools |
| Upload HAR files | HAR file upload |
| Extract API requests | API request extraction |
| Provide expected access rules | Role and permission configuration |
| Compare access patterns | API permission comparison |
| Identify access to admin endpoints | Vertical privilege escalation detection |
| Identify access to another user's data | Horizontal privilege escalation detection |
| Flag unusual activity | AI-based anomaly detection |
| Review findings | Vulnerability results dashboard |
| Check severity | Severity assessment |
| Follow suggested fixes | Mitigation recommendations |

## 4.2 Filtering the Candidate Features

Some candidate features are not included as separate features because they are either outside the main scope or depend on another activity.

| Candidate feature | Decision | Reason |
|---|---|---|
| Capture API traffic | Not included as a core feature | Users can collect HAR files using existing browser or testing tools. AuthScope focuses on analysing uploaded traffic. |
| API request extraction | Included | It is a necessary and separate step for processing HAR files. |
| Role and permission configuration | Included | The system needs expected access rules to check permissions correctly. |
| API permission comparison | Included | It is one of the main functions of the project. |
| Vertical privilege escalation detection | Included as part of vulnerability detection | It is a specific type of authorization problem. |
| Horizontal privilege escalation detection | Included as part of vulnerability detection | It is another important type of authorization problem. |
| AI-based anomaly detection | Included | It adds the ability to flag unusual API activity for further investigation. |
| Severity assessment | Included | Users need to understand which findings may be more serious. |
| Mitigation recommendations | Included | Helps developers understand how to address detected issues. |
| Vulnerability results dashboard | Included | Provides a clear way to review the analysis results. |

## 4.3 Additional Features from the Product Vision

Apart from the scenario, the product vision suggests a few additional requirements:

- **Report generation:** Users should be able to save or share the results of an analysis.
- **Data protection:** Uploaded HAR files may contain tokens, cookies or personal information. Sensitive values should be handled carefully and removed or masked where possible.

These requirements are important even though they are not the main focus of Daniel's scenario.

## 4.4 Final Feature List

The final feature list for AuthScope contains the following eight features:

| No. | Feature | Description |
|---|---|---|
| 1 | HAR File Upload | Allows users to upload HAR files collected from different user accounts. |
| 2 | API Request Extraction | Reads uploaded HAR files and extracts relevant API information, such as endpoints, HTTP methods and response status codes. |
| 3 | Role and Permission Configuration | Allows users to define expected access permissions for roles such as normal user and administrator. |
| 4 | Authorization Vulnerability Detection | Compares actual API access with expected permissions and highlights possible vertical and horizontal privilege escalation. |
| 5 | AI-Based Anomaly Detection | Uses a basic machine-learning approach to flag unusual API activity that may need further investigation. |
| 6 | Severity Assessment | Assigns a severity level to identified issues based on their potential impact and risk. |
| 7 | Mitigation Recommendations | Provides suggestions to help developers correct permission-related problems. |
| 8 | Results Dashboard and Report | Displays findings, severity levels and analysis results, with an option to generate a report. |

---

# Proposed Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | React and TypeScript | User interface and dashboard |
| Backend | Python and FastAPI | Handles uploads and analysis requests |
| Data Processing | Pandas | Processes extracted API traffic |
| Machine Learning | Scikit-learn | Implements the anomaly detection component |
| ML Algorithm | Isolation Forest | Flags unusual API activity |
| Database | SQLite | Stores analysis information and configuration |
| Charts | Recharts | Displays analysis results |

The machine-learning component will be kept relatively simple. Isolation Forest will be used to identify unusual patterns in API activity. It will support the security analysis rather than independently deciding whether an authorization vulnerability exists. Actual permission checks will be handled by the authorization analysis component.

## Project Scope

AuthScope will focus on API authorization analysis using uploaded HAR files and configured role permissions. The main focus will be identifying possible vertical and horizontal privilege escalation, displaying the severity of findings and providing mitigation suggestions.

The machine-learning component will flag unusual API activity for further review. It will not claim to prove that an account is malicious or that a vulnerability definitely exists.

The project will not aim to become a complete penetration-testing tool or a production-level security monitoring platform. This keeps the implementation manageable within the project timeline.

---

## Conclusion

AuthScope aims to make checking API access permissions more understandable and manageable for developers and security analysts. By combining role-based permission checks with a basic machine-learning anomaly detection component, the system will help users identify possible security issues and decide what needs further investigation. The features and user stories defined in this document will be used as the starting point for the project's development.

# Project Team

Add the names of all group members here.

- Member 1: Shreya Bhise
- Member 2: Venkata Abhiram Kamtamraju
- Member 3: Palle Srikanth
- Member 4: Akashdeep Singh
