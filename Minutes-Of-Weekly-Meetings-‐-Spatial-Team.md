# Welcome to the Spatial Team Wiki !
### Purpose
This document server as a structured record of our weekly meeting capturing key dicussions, attendees, decisiosns and action items. By maintaining a clear and organized log we ensure transparency, accountability and continuity across our team's activities.

### Scope & Accessibility
The minutes of each meeting will be documented and uploaded to the respective repository's wiki tab for easy reference. This documentation is publicly visible to maintain openness and facilitate collaboration.

###  Meeting Schedule
Team meetings are scheduled on Tuesday (Weekly) - 04:00 PM PST - Pacific Standard Time (USA) 


## Meeting Date :- Tue Sep 30,2025, 04:00 PM (PST)

### Meeting Lead :-

Dhruv Sati 

### Attendees :- 

* Rao Bhethanabotla
* Anusha Girish Ibrampur
* Dhruv Sati 
* Harsha Vasinenku
* Vidhi Upadhyay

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


