Test Cycle folder structure and Naming

Test cycles are managed in their own separate area of Zephyr Scale, this can be accessed by select the 'Test Cycles' clink at the top of the page


Base Folder Structure
Test Cycles can be managed in a folder structure in the same manner as Test Cases and as Scale is setup individually for each Jira project it is vital that we define a common base structure for each area.

When Setting up a project for test execution we need to ensure that we can easily identify and report against specific sprints to ensure we understand what testing has been executed. With this in mind we should  use the following simple structure within the Jira project for Test Cycles.

Deliverable Product

Automated Cycles

Sprints/Releases

Sprint/Release n

Sprint/Release n+1

Test Cycle 

Folder Naming Convention
Deliverable Product Level: This is base folder for a specific deliverable that will identify what the folders and cycles below are relevant to. 

Examples

Janus App

Janus Web

Pickswise App

Pickswise Web

My Racing

Free Super Tips

Note: The separation of test cycles into the correct deliverable is a must when a jira project contains more than one deliverable product (e.g Janus & Affiliates).

Automated Cycles: This folder needs to exist so that as we grow our automated testing capabilities we have a catch all folder for each product deliverable that will contain the relevant automations testing results and executions.

Sprints/Releases parent level: Within each project there will be a containing folder called

 Sprints for Scrum based projects 

 Releases for Kanban based projects

Individual sprint/release level: These folders will be where we will create the relevant test Cycles for a specific Sprint or release, This Folder will be named for the sprint/release it is related to.

Example:

Sprint 73

Sprint 74

Release 1.2

Release API v4

Test Cycle Level: Test Cycles will not be folders but the actual cycles that need to be executed, these will need to be sensibly named to clearly identify what is being tested and may differ considerably from project to project. Namimg conventions for these is covered in the next section : [Test Cycle creation and Naming](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3335421958) 

Add label