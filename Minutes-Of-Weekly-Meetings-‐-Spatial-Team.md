# Welcome to the Spatial Team Wiki !
### Purpose
This document server as a structured record of our weekly meeting capturing key dicussions, attendees, decisiosns and action items. By maintaining a clear and organized log we ensure transparency, accountability and continuity across our team's activities.

### Scope & Accessibility
The minutes of each meeting will be documented and uploaded to the respective repository's wiki tab for easy reference. This documentation is publicly visible to maintain openness and facilitate collaboration.

###  Meeting Schedule
Team meetings are scheduled on Tuesday (Weekly) - 04:00 PM PST - Pacific Standard Time (USA)

## Meeting Date :- Tuesday April 21st, 04:00 PM (PST)

## Meeting Lead :-

Harsha Vasinenku

### Attendees :-

* Bhumi Kakade
* Harsha Vasinenku
* Ashwini Bailangadi
* Divya Narahari

Agenda

* Review completion of API test cases
* Discuss AWS Parameter Store implementation and deployment
* Align API architecture with existing backend structure
* Review progress on real-time volunteer tracking feature
* Confirm project status for MVP 1.0

Key Discussion Points

* Test cases for both APIs (Update Volunteer Location & Find Nearby Volunteers) are completed, tested, and the task is closed.
* Curl-based testing and demo have already been completed successfully.
* Custom error codes task is almost complete; pending confirmation on where to update before closure.
* AWS Parameter Store implementation is completed locally; requires support for deployment and testing on AWS Lambda.
* Need clarification and coordination on deployment steps to AWS.
* Real-time volunteer tracking API development is completed but needs alignment with existing Flask-based architecture.
* No new tasks currently assigned; need to identify and assign work to team members.
* Geospatial team tasks for MVP 1.0 are completed successfully.

Decisions

* Completed API testing task is officially closed.
* Code changes will be made to align new API with existing architecture.
* AWS deployment process will be reviewed collaboratively before execution.
* BA team will handle closure of their tracked tickets.

Next Steps

* Deploy AWS Parameter Store changes and test on Lambda
* Align real-time tracking API with Flask architecture
* Confirm and update error codes in required locations
* Coordinate with frontend team for remaining API integration
* Inform project manager about completion of geospatial MVP tasks

## Meeting Date :- Tuesday April 14th, 04:00 PM (PST)

## Meeting Lead :-

Harsha Vasinenku

### Attendees :-

* Bhumi Kakade
* Harsha Vasinenku
* Ashwini Bailangadi
* Venkata Sai Manikanta Rohan

Agenda

* Review progress on API test case development
* Update task board and close completed/duplicate tasks
* Discuss AWS deployment and parameter store work
* Review progress on real-time volunteer tracking feature
* Assign tasks to new team members

Key Discussion Points

* Test cases for both APIs (Update Volunteer Location & Find Nearby Volunteers) are completed and tested locally.
* Code will be moved to test branch and then merged to dev branch; task can be closed after merge.
* Custom error codes have been updated in backend wiki; pending update in frontend wiki before closure.
* Duplicate test case task identified and closed.
* AWS Parameter Store task is completed locally; next step is deployment and testing on AWS Lambda.
* Clarification needed on proper steps for pushing code to AWS (team to verify process).
* Documentation is required for AWS-related implementation and testing.
* Real-time volunteer tracking feature is in progress; API development is nearly complete.
* Existing implementation works but needs alignment with current Flask-based architecture.
* Backend responsibility limited to API creation; majority of further work depends on frontend.
* Some legacy/older tasks require validation before closure.

Decisions

* Tasks will be closed after proper code merge and verification.
* Duplicate tasks will be removed to maintain clarity.
* Backend team will align all APIs with consistent architecture (Flask-based).
* Documentation will be required for AWS-related work.
* Team member records in wiki will be updated to reflect current team structure.

Next Steps

* Merge completed test cases into test/dev branches and close tasks
* Complete AWS deployment and validate APIs on Lambda
* Update frontend wiki with error codes
* Align real-time tracking API with existing backend architecture
* Provide documentation for AWS setup and testing

## Meeting Date :- Tuesday April 7th, 04:00 PM (PST)

## Meeting Lead :-

Harsha Vasinenku

### Attendees :-

* Bhumi Kakade
* Harsha Vasinenku
* Divya Narahari

Agenda

* Review progress on API test case development
* Update and clean up task board (Kanban/issues)
* Discuss new feature real-time volunteer location visualization
* Clarify API requirements for location tracking
* Assign and track ongoing development tasks

Key Discussion Points

* Test cases for Update Volunteer Location API are completed; next is Find Nearby Volunteers API.
* Several completed tasks were reviewed and closed (API creation, AWS Lambda deployment).
* New task created: API test case development and assigned accordingly.
* Discussion on real-time volunteer tracking feature (not yet started).
* New API requirement: fetch location data for both volunteers and users.
* Need to define clear API inputs and outputs before development begins.
* Some legacy tasks remain unverified and need review before closure.
* AWS parameter-related task is in progress

Decisions

* Completed tasks will be formally closed during/after review.
* Backend team will focus on API logic; frontend dependencies separated.
* Comments/updates must be added to tasks regularly for tracking.


## Meeting Date :- Tuesday March 31st, 04:00 PM (PST)

## Meeting Lead :- 

Sugandha Agrawal 

### Attendees :- 

* Bhumi Kakade
* Harsha Vasinenku
* Ashwini Bailangadi
* Divya Narahari
* Chaitanya Kharche

Agenda

* Review progress on API integration and AWS tasks
* Assign testing responsibilities and demo timelines
* Onboard project manager on Kanban tracking
* Discuss API updates for GPS based inputs
* Plan next steps for testing, demo, and feature development

Key Discussion Points

* AWS integration coding is completed; testing and deployment are pending.
* API integration with frontend is completed, but testing is still pending.
* Testing responsibility needs reassignment due to bandwidth constraints.
* Curl-based test cases need to be created for backend validation.
* Demo initially planned for Thursday is postponed to Friday or next week.
* API input requirement updated from city-based to GPS-based coordinates.
* New feature (volunteer location visualization) assigned but not yet started.
* Backend API should be developed independently using dummy frontend before integration.
* API expected to return updated coordinates at regular intervals (2–3 minutes)

Decisions

* Testing will be completed before demo and must not be delayed further.
* Demo will be conducted on Friday (or next week if required, but no further delay).
* Kanban board will be used for tracking all tasks and updates during meetings.
* Backend development will proceed independently of frontend dependencies.

Next Steps

* Assign testing to a team member and complete it within this week.
* Prepare and deliver demo (target: Friday or next scheduled session).
* Complete AWS testing and Lambda deployment.
* Begin development of GPS based API changes.
* Start work on volunteer location visualization feature.
* Create curl-based test cases for APIs.


## Meeting Date :- Thursday Nov 13th(Since Tuesday was an off on the ocassion of Veterans Day), 04:00 PM (PST)

### Meeting Lead :-

Anusha Girish Ibrampur
### Attendees :- 

* Ashwini Bailangadi
* Anusha Girish Ibrampur
* Dhruv Sati 
* Shilpesh Mistry
* Harsha Vasinenku
* Vidhi Upadhyay
* Sumeet Khedkar 

Agenda

* Review MVP page structure and required clean-up across Netlify test site
* Identify where spatial microservices are used across UI pages
* Assign correction tasks for MVP table updates
* Onboard new team member and clarify testing workflow
* Define expectations for manual testing of spatial APIs
* Discuss API behavior, validations, helper files, and Lambda integration
* Review deployment flow, required access requests, and remaining tasks for MVP
* Align on error code standardization and upcoming communication microservice
* Set timelines and branch-merge expectations for MVP completion


Key Discussion Points
* Clean-up required on the MVP page to remove incorrect spatial entries and align microservice usage accurately.
* Spatial microservices must appear only on UI pages where their logic is directly invoked.
* Two spatial APIs are ready and require testing before merging into the development branch.
* Manual testing will be performed using Postman, curl commands, and AWS API Gateway once access is granted.
* New tester onboarding includes reviewing branches, writing test cases, and validating API error handling.
* Confusion around helper files and unused Lambda scripts must be resolved through cleanup after merge.
* Error codes need standardization following the new range beginning at 10,000 for this microservice.
* Distance conversion logic (meters → km/miles) and calamity “donut radius” logic must be implemented.
* AWS access issues for Lambda, API Gateway, and MVP table editing require DevSecOps intervention.
* Final integration steps include merging code, deploying to AWS, coordinating with frontend/request teams, and documenting APIs.

Decisions

* Spatial microservice will be listed only on pages where it is actually invoked in workflow.
* MVP page will be corrected page-by-page to remove unnecessary geospatial entries.
* Manual testing will be performed on the test branch using Postman and curl before merge.
* Helper files not used by the app will be removed during final cleanup.
* Spatial error codes will follow a new standardized numbering range (starting 10,000+).
* Distance-unit conversion and calamity-radius logic must be added to the API.
* Deployment to AWS will run in parallel while local testing continues.
* Separate shared email ID will be created for stable JWT token generation in Postman.

Next Steps

* Confirm access permissions for API Gateway and Lambda for new testers within 24–48 hours.
* Complete MVP table corrections and page clean-up by the end of day.
* Finalize branch merges and complete two-developer testing for both APIs.
* Deploy updated APIs to AWS and conduct end-to-end validation.
* Begin coordination with UI and request teams for integration and workflow testing.
* Review and update error codes, distance logic, and calamity radius support before final MVP freeze.
* Prepare for transition to the upcoming communication microservice after spatial MVP delivery.

## Meeting Date :- Tue Nov 4th ,2025, 04:00 PM (PST)

### Meeting Lead :-

Dhruv Sati 
### Attendees :- 

* Rao Bhethanabotla
* Anusha Girish Ibrampur
* Dhruv Sati 
* Shilpesh Mistry
* Harsha Vasinenku
* Vidhi Upadhyay
* Sumeet Khedkar 

Agenda

* Review readiness of two spatial microservice APIs
* Clarify JWT token requirements and API security
* Validate API Gateway configuration, authorizers, and stage creation
* Discuss integration workflow with frontend and request microservice
* Review Lambda deployment, testing approach, and use of Parameter Store
* Discuss ElastiCache use case, cost management, and environment readiness
* Align next tasks and cross-team support responsibilities

Key Discussion Points

* Confirmed that both spatial APIs are functionally complete aside from minor code housekeeping.
* Highlighted the need for JWT token authentication for APIs exposed through API Gateway.
* Discussed API Gateway configuration, including Cognito authorizers and stage creation.
* Identified challenges testing the API via Postman despite successful internal AWS Gateway tests.
* Clarified that API protection requires mapping to the correct dev user pool authorizer.
* Reviewed Lambda deployment flow: packaging code, attaching to API, and enabling security.
* Discussed limitation with creating test users due to phone number/e-mail requirements.
* Confirmed that request microservice may invoke the Lambda directly or via API Gateway.
* Described remaining work: designing custom error codes, validating responses, and completing unit-level fixes.
* Discussed upcoming use of Parameter Store to replace hardcoded database credentials.
* Explored ElastiCache as optional optimization for location update checks but raised cost concerns.
* Identified need to coordinate with DevSecOps regarding ElastiCache shutdown during idle hours.
* Emphasized prioritizing end-to-end integration testing with frontend and request teams.
* Discussed expectation to support other teams (web app, mobile app) once spatial tasks are stable.
* Encouraged continuous tracking of other stakeholder readiness for full integration.

Decisions

* JWT-secured API will remain mandatory for volunteer location update since it's accessed by web/mobile clients.
* API Gateway will use the existing Cognito dev user pool as the authorizer for secured endpoints.
* Team will engage frontend owners to integrate and test API invocation from their environment.
* Request microservice may directly invoke Lambda if ARM reference is provided, bypassing API Gateway.
* Parameter Store will be mandatory for database credentials starting in QA; no hardcoded values allowed.
* ElastiCache usage will proceed only if cost optimization steps are validated with DevSecOps.
* Spatial microservice is considered technically complete pending integration confirmation.

Next Steps

* Spatial team will validate both APIs end-to-end with frontend and request microservices.
* Parameter Store integration will be implemented before QA environment rollout.
* DevSecOps to advise on ElastiCache cost handling and required permissions.
* Team members who have completed spatial tasks will begin assisting frontend for remaining UI flows.
* Regular follow-up with stakeholders to determine integration readiness and unblock dependencies.

## Meeting Date :- Tue Nov 28th ,2025, 04:00 PM (PST)

### Meeting Lead :-

Dhruv Sati 
### Attendees :- 
* Ashwini Bailangadi 
* Anusha Girish Ibrampur
* Dhruv Sati 
* Shilpesh Mistry
* Harsha Vasinenku
* Vidhi Upadhyay
* Sumeet Khedkar 

Agenda

* Review progress on spatial APIs after securing API Gateway
* Clarify integration dependencies with frontend and request microservice
* Discuss branch readiness, testing responsibilities, and outstanding code updates
* Align team expectations before MVP page-level cleanup and tester onboarding
* Identify pre-requirements for AWS-side testing and deployment

Key Discussion Points

* Spatial API security using Cognito authorizer was reviewed, confirming JWT token requirement for public-facing endpoints.
* Both APIs (update volunteer location & find volunteers) are functionally ready but require Postman-level external validation.
* Integration with frontend/request teams depends on confirming API behavior within dev environment.
* Discussion highlighted the need for clearer separation between Lambda helper files and core business logic.
* Team identified the need to finalize custom error handling framework before merging branches.
* Code branches were not yet merged into the test branch due to pending developer self-testing.
* Team acknowledged the need for two independent verifications before moving code to the development branch.
* Deployment plan was outlined: local testing → test branch → development branch → AWS Lambda → API Gateway integration.
* Need for proper documentation of API inputs/outputs was raised to help downstream teams integrate smoothly.
* Recognized upcoming need for AWS access (API Gateway + Lambda) for testers once code reaches dev environment.
* Team agreed to standardize distance units internally and expose user-friendly units through API responses.
* Alignment was made that calamity-mode radius filtering would need dedicated logic before final MVP closure.

Decisions

* API Gateway security (JWT + Cognito authorizer) remains mandatory and must be validated through Postman.
* Developers must complete local testing before raising pull requests to move code into test branch.
* Documentation draft for both spatial APIs must begin before integration starts.
* Error handling will follow a unified structure, to be finalized closer to branch merge.
* Helper Lambda files that are irrelevant will be removed after code stabilization.


Next Steps

* Merge both APIs into test branch once developer testing is completed.
* Conduct dual manual testing of both APIs prior to moving them into development.
* After dev merge, deploy APIs to AWS Lambda and test via API Gateway & Postman.
* Begin preparing for integration with UI and request microservices.
* Finalize error code conventions and distance/calamity logic before MVP lock.

## Meeting Date :- Tue Oct 14 ,2025, 04:00 PM (PST)

### Meeting Lead :-

Anusha Girish Ibrampur 
### Attendees :- 

* Rao Bhethanabotla
* Anusha Girish Ibrampur
* Dhruv Sati 
* Shilpesh Mistry
* Harsha Vasinenku
* Vidhi Upadhyay
* Sumeet Khedkar 
Agenda

* Review of new user and volunteer location tables
* Demonstration of database schema, triggers, and indexes
* Education on SQL standards, NoSQL types, and system architecture
* Discussion on Cognito roles, user groups, and API behavior
* Clarification on table access, permissions, and DDL/DML responsibilities
* Define spatial team API requirements for location updates and volunteer matching
* Align expectations for testing, unit test cases, and upcoming migration steps

Key Discussion Points
* Reviewed the challenges in coordinating team progress and managing unresponsive members.
* Discussed matrix management and the role of project managers without formal authority.
* Highlighted creation of user and volunteer location tables with geographic fields, triggers, and indexes.
* Explained SQL standards, NoSQL categories, and differences across database technologies.
* Walked through schema design decisions for separating user and volunteer location data.
* Reviewed cloud architecture, RDS cost management, subnet placement, and multi-environment setup.
* Discussed caching, content delivery networks, and system behavior under high-load scenarios.
* Addressed permission issues preventing access to new tables and clarified privilege management.
* Differentiated DDL vs. DML responsibilities and the need for microservice-specific grants.
* Identified need for API-level logic for updating user and volunteer locations at different intervals.
* Discussed unit testing requirements for validating triggers, inserts, and table behavior.
* Reviewed Cognito groups, JWT role mapping, and how user roles inform spatial flows.
* Defined spatial API requirements for updating volunteer locations and retrieving nearby volunteers.
* Clarified use of longitude/latitude, radius parameters, and spatial queries for matching.
* Emphasized timeline urgency for dev/QA/stage/prod environment readiness before year-end.

Decisions

* Location tables for users and volunteers will remain separate due to differing update frequencies and API behavior.
* Geographic fields will be stored using POINT datatypes (longitude + latitude).
* API logic will determine when to update user vs. volunteer location data.
* Database team will manage all DDL operations; microservices will only perform DML.
* Permissions will be tightened, and newly created tables must explicitly grant access to required service accounts.
* Spatial team will use longitude, latitude, and configurable radius values to implement nearby-volunteer matching.
* Dev environment will keep RDS public for development convenience; QA and above will move to private subnets.

Next Steps

* Database team will finalize permissions and share updated schema + sample scripts.
* Spatial team will begin integrating API calls with the new location tables.
* DevSecOps will prepare the QA environment, ensuring RDS is moved to a secure private subnet.
* Teams will align on expected data formats and test the full trigger flow using pgAdmin.
* Frontend will integrate the role-based logic ensuring location updates are triggered only for designated roles.
* Follow-up meeting will review unit test results and validate API-to-database interactions.

## Meeting Date :- Tue Sep 30,2025, 04:00 PM (PST)

### Meeting Lead :-

Dhruv Sati 

### Attendees :- 

* Rao Bhethanabotla
* Anusha Girish Ibrampur
* Dhruv Sati 
* Harsha Vasinenku
* Vidhi Upadhyay
* Shilpesh Mistry 
* Sumeet Khedkar 


Agenda
* Understand end-user workflows of Uber and DoorDash to support system design
* Discuss spatial logic for “in-person” help request feature
* Review UX best practices for action-based button labels
* Identify and respond to Cognito login failure
* Align spatial team responsibilities with frontend needs

Key Discussion Points
* Discussed the full user journey of ride-sharing apps to understand end-to-end system flow.
* Reviewed food delivery flow and the impact of distance on delivery time, quality, and feasibility.
* Highlighted the need for developers to think from an end-user perspective across all scenarios.
* Compared workflows of ride requests vs. food delivery to understand differing system logic.
* Addressed a critical login failure in the Cognito dev environment requiring escalation.
* Emphasized UX best practice that button labels must reflect clear action intent.
* Connected Uber-like spatial logic to the help-request assignment flow in the current application.

Decisions

* All members must watch the Uber System Design video before the next meeting.
* Cognito issue will be treated as high severity and escalated immediately.
* Spatial logic will incorporate configurable parameters for distance, time, and service radius.

Next Steps

* SWAT/DevSecOps team to provide root cause analysis and restoration timeline for Cognito.
* Spatial team to schedule discussion with frontend team for integration alignment.
* Review Uber system design learnings and prepare questions for next meeting.
* Continue refining help request assignment logic based on location and service rules.


## Meeting Date :- Tue Sep 16,2025, 04:00 PM (PST)

### Meeting Lead :- 

 Shilpesh Mistry 

### Attendees :- 
                
* Rao Bhethanabotla
* Anusha Girish Ibrampur
* Dhruv Sati 
* Harsha Vasinenku
* Sayantan Shaw
* Vidhi Upadhyay
* Srijan Sareen 
* Sumeet Khedkar


Agenda	
* Reuse & onboarding (templates/env files)
* Spatial domain & MVP scope
* Request flow (categories, request type, i18n/IDs)
* Architecture (REST vs WebSocket)
* Documentation & design rigor (DDD, diagrams)

Key Discussion Points
* Use plain Python scripts for most work; any editor is fine (VS Code common).
* Prioritize reuse: share starter templates and environment files so newcomers don’t start from scratch.
* Spatial team is the location backbone: capture volunteer lat/long and enable nearby matching.
* MVP focuses on volunteers and in-person flow; location is required only when request type = in-person.
* Front-end must send IDs/enums, not labels (e.g., helper_category_id, request_type, priority); labels are i18n UI only.
* REST-first APIs: POST to create requests; consider WebSockets only if true bi-directional updates are needed.
* Apply Domain-Driven Design; produce flow diagrams, sequence diagrams, and swimlanes for the request lifecycle.
* Team should be able to explain the domain crisply (beneficiaries, volunteers, volunteer orgs, donors).

Decisions
* Standardize on Python scripts (not heavy notebooks); editor flexible.
* Establish shared templates & env files to speed onboarding.
* Proceed with a volunteer-focused MVP for spatial matching.
* IDs/enums are the source of truth across services; i18n stays in the UI layer.
* Use REST for now; revisit WebSockets later if required.

Action Items 
* Publish canonical enum registry and request-creation API schema.
* Draft sequence and swimlane diagrams for request lifecycle (create → route → assign; remote vs in-person).
* Provide starter templates (Python service & Spring Boot) with env files and a quick-start README.
* Implement basic spatial service to capture volunteer coordinates and support nearby-volunteer queries.
* Host a brief knowledge session on REST vs WebSockets, DDD basics, and the end-to-end request flow.

Next Steps
* Circulate the API/schema and diagrams for review and sign-off.
* Validate FE↔BE ID alignment, then run an E2E demo (in-person request → matched volunteer).
* Schedule a follow-up to assess MVP readiness and plan expansion to volunteer organizations.

## Meeting Date and Time :- Tue Sep 9,2025, 04:00 PM (PST)

### Meeting Lead :- 

 Shilpesh Mistry 

### Attendees :- 
                
* Anusha Girish Ibrampur
* Dhruv Sati 
* Harsha Vasinenku
* Sayantan Shaw
* Vidhi Upadhyay
* Srijan Sareen 
* Sumeet Khedkar

Agenda
* Review ongoing issues and assignments
* Clarify inactive members and cleanup task ownership
* Discuss database updates and GIS tasks
* Plan deployment of Lambda functions and APIs
* Confirm team membership and onboarding issues
* Track timeline for MVP release

Key Discussions
* Some issues had inactive members still assigned. Decision to remove inactive names and reassign to active contributors.
* Database clearification updates are pending, Pallavi’s approval needed.
* Some Lambda issues (nearest volunteer location, evict record logic) were moved to backlog.
* Deployment tasks assigned to Sumit and others.

Decisions
* Remove inactive members from issues (except a few uncertain cases).
* Reassign tasks to current active contributors.
* Keep unclear tasks in backlog for now.
* Database update to be completed by tomorrow; escalation if delayed.

Action Items
* Work on Lambda onboarding and deployment tasks.
* Complete GIS table updates by tomorrow,coordinate with Pallavi.
* Cross-check timesheet tomorrow and clean up inactive members.
* Follow up with DevOps for pending GitHub access requests.


