This Wiki page is designed to help students in universities start team-based course projects. 

# 1. Review the Product Vision and Roadmaps
To start, review the product vision and the [product roadmap](https://github.com/users/jeffreywallphd/projects/9/views/1) and the [ecosystem management roadmap](https://github.com/users/jeffreywallphd/projects/9/views/4). You should pay attention to the features that are planned for the year you start working on the project. These prioritized milestones are what you should work on during the semester. Depending on team composition, your teams may be able to complete an epic from the product roadmap and ecosystem management roadmap.

# 2. Review the Ecosystem Management Approach
After understanding the vision of Open FinAL, take a moment to review the current [management approaches](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach) used within the Open FinAL ecosystem. These approaches are based on Agile management principles from the [Scrum framework](https://www.scrum.org/learning-series/what-is-scrum/) for teamwork and the scaled agile framework [(SAFe)](https://framework.scaledagile.com/#big-picture) for cross-team collaboration, along with other management frameworks. 

# 3. Set Up Communication and Collaboration Tools
To successfully communicate throughout the semester, as a minimum, you will want:
* Communication Platform: Discord/Slack/Teams (check whether this already exists)
* Project Management Software: GitHub Projects/Jira/ClickUp/Trello (check whether this already exists)
* Shared Filesystem: Google Folder/Google Drive (check whether this already exists)

# 4. Appoint Class/Ecosystem-Level Leadership
Per the approved [Management Approach](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach), the following positions should be established:

* Product Manager - role description in Management Approach documentation
* Release Train Engineer - role description in Management Approach documentation
* Systems Architect (if software engineering will occur) - role description in Management Approach documentation

Individuals should self-nominate for a position and submit a resume and cover letter for review to the advisor in charge of the class/ecosystem. 

The advisor may also seek feedback on the candidates from class/ecosystem members through a survey. 

The advisor will then appoint individuals to the roles.

# 5. Develop a Project Charter
After reviewing the roadmap and management approach, work with others to create a project charter that aligns with the roadmap priorities and ecosystem management approach. Please follow the subsections below to help you develop a strong charter.

## 5.1 Identify the Assigned Epics
An epic is a large chunk of work that can be assigned to one or more teams. Look through the roadmaps to identify which epics are assigned to your class. Read through the epics to understand the work you will need to accomplish over the project time period. 

## 5.2 Conduct a Talent Assessment
Part of the charter will require you to identify what teams need to be created and who will be assigned to what team. To do this well, you will need to assess the skills that will be needed to accomplish the work in the assigned epics. You will then determine who in the class possesses these skills and at what level.

The following Excel spreadsheet offers a simple [talent assessment template](https://github.com/jeffreywallphd/OpenFinAL/blob/main/documentation/non_technical/project_startup/TalentAssessmentTemplate.xlsx) to download and store on your shared file storage system.  

## 5.3 Establish Teams 
Create the teams to complete the work for the epics. Use the results of your talent analysis to help you assign members to teams, ensuring that each team has the necessary talent to succeed. Be fair and thoughtful in your assignment of members to teams. 

The [talent assessment template](https://github.com/jeffreywallphd/OpenFinAL/blob/main/documentation/non_technical/project_startup/TalentAssessmentTemplate.xlsx) has a column for team assignment and a sheet that tracks how many people have been assigned to each team.

Per the approved [Management Approach](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach), the following positions should be established on each team:
* Product Owner - role description in Management Approach documentation
* Scrum Master - role description in Management Approach documentation
* Technical Lead (if software engineering will occur; this role provides technical mentorship to the team)

Team size: when possible, teams should not exceed 6 individuals 

Reporting structure:
* The Product Owner reports to the Product Manager
* The Scrum Master reports to the Release Train Engineer
* The Technical Lead reports to the Systems Architect (if software engineering will occur)

## 5.4 Write the Project Charter

The project charter will include sections and information, such as:
1. Basic Information:
   * Project Name
   * Start Date and End Date
   * Product Manager - you will need to select someone for this role
   * Release Train Engineer - you will need to select someone for this role
   * Systems Architect - you will need to select someone for this role

2. Purpose and Objectives:
   * Describe the core business problem(s) or opportunity(ies) your project will tackle based on the prioritized milestones in the roadmaps
   * What value will your work provide to users or other key stakeholders?
   * How does the work align with the strategic vision for the product?
   * Objectives: what core outcomes do you expect to meet this semester? 
   * How will you know you have successfully achieved the desired outcomes (i.e., metrics/key performance indicators)? What are you core success metrics?

3. Key Stakeholders:
   * List key stakeholders who will be affected by the work you will complete this semester
   * You can consider organizing the stakeholders using frameworks like RACI (Responsible, Accountable, Consulted, and Informed)

4. Scope of Work:
   * Given the priorities in the product roadmap and the number of available teams, what features and tasks are in-scope?
   * What boundaries and practices will help you avoid out-of-scope features and tasks?
   * What percent of time is allocated to managing technical debt (i.e., bugs, code refactoring, architectural improvements, etc.)? How will you decide which technical debt management tasks you will complete?

5. Roles and Responsibilities:
   * What teams will exist?
   * How will the prioritized work be spread across the teams?
   * What roles will exist on the teams (e.g., Scrum Master, Product Owner, Technical Lead, Members)?
   * You will need to do a talent assessment to determine what skills are needed and who has those skills. Who needs to be on each team?
   * How will cross-team communication and work occur (e.g., reporting structures, communities of practice, etc.)?

6. Expectations and Governance:
   * What core values, norms, and expectations do you hold?
   * How will you escalate issues with team members?
   * How will you escalate technical or management issues that your team is struggling with?
   * How will cross-team decisions be made (e.g., communities of practice, product manager, etc.)?
   * What types of decisions require approval from the Product Manager, Release Train Engineering, and/or Systems Architect?
   * What types of decisions should include the professor?
   * How will you manage the GitHub repository and the contributions submitted (e.g., gitflow vs. trunk-based vs. hybrid approach)?

7. Risks and Constraints
   * Given the in-scope tasks you will complete this semester, what core risks exist within these tasks? Are there potential privacy or compliance concerns you must account for?
   * What personnel, technical, budget, time or other constraints might limit what you are capable of accomplishing? How can you manage some of these constraints?

# 6. Prepare your Computer to Work on the Software Product
If you will be contributing to development of features within the software, go through the [Installation guide](https://github.com/jeffreywallphd/OpenFinAL/wiki/Installation). Please note that this is for development of the software for software development and testing, not for software use. Upon completion of the instructions, you should have a working version of the codebase.

# 7. Review the Technical Documentation
Before you begin planning or working in the software on your assigned epics, be sure to review the [Technical Documentation](https://github.com/jeffreywallphd/OpenFinAL/wiki/Technical-Documentation). 

All who contribute to the software should at least read the documentation about the [Core Systems Architecture](https://github.com/jeffreywallphd/OpenFinAL/wiki/Technical-Documentation#core-system-architecture). 

If your task includes work on an existing feature, you will also want to review the [Feature-Level Documentation](https://github.com/jeffreywallphd/OpenFinAL/wiki/Technical-Documentation#feature-level-documentation) for the feature to make sure you understand the packages and files used for the feature.

# 8. Conduct your First Sprint Planning Meeting
Once leadership is in place and your teams are established, begin breaking down the roadmap epics your team was assigned. To do this, you will:
1. Review the work required by the epic assigned to your team.
2. Functionally decompose the work required for each epic into detailed tasks that you can assign to individuals or pairs on your team. 
3. Do the following for each epic that your team was assigned:
   * Within the assigned epic on GitHub, click the "Create sub-issue" dropdown and click the "Create sub-issue" option.
   * In the window that pops up, click on the Task/Story template.
   * Create a meaningful title for the task.
   * Fill out the sections of the template.
   * Before saving the task, click the Label button and select two labels: 
      * The label for your team number (ex. Team 1 or Team 3).
      * The label for your class (ex. MIS 3200 Spring 2026). 
   * Click "Create" to save the task.
   * Repeat this process for each task associated with the epic.
4. Using the "Assignees" under each task, appoint a member(s) of the team to complete the work.

# 9. Start Working on the Assigned Tasks
Once you have functionally decomposed the epics into tasks and assigned tasks to individuals, everyone can begin working on the project. 