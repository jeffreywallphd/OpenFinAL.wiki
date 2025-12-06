This page outlines the management strategies and approaches used to govern the develop of the software and management of the ecosystem. Contributors are expected to adhere to the guidelines established in these documents to ensure effective and efficient management of the software and ecosystem.

# Our Core Agile Approach
Projects within the Open FinAL ecosystem rely on Agile management principles from the [Scrum framework](https://www.scrum.org/learning-series/what-is-scrum/) for teamwork and the scaled agile framework [(SAFe)](https://framework.scaledagile.com/#big-picture) for cross-team collaboration. The ecosystem is also supported by other common management practices.

## Team-Level Management with Scrum
The Scrum framework provides a team-level management approach with specific roles and "rituals" (i.e., meetings). The core elements we adopt from the Scrum framework include:
* Appointing a [Product Owner](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach#product-owner-team-level) for each team
* Appointing a [Scrum Master](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach#scrum-master-team-level) for each team
* Appointing a Technical Mentor for each team (useful for mentorship in classroom software projects)
* Managing a Product Backlog and Sprint Backlog 
* Holding Sprint Planning meetings bi-weekly (2-week sprints)
* Holding Daily Scrums as appropriate for context (i.e., on project days in class projects)
* Sprint Review Meetings are replaced by class-level System Demos 
* Holding Sprint Retrospective meetings to identify areas for continuous improvement

For a review of the basics of team management using Scrum, visit [Scrum.org](https://www.scrum.org/learning-series/what-is-scrum/what-is-scrum) or view the [Scrum Guide](https://scrumguides.org/scrum-guide.html).

## Classroom and Ecosystem Management with the Scaled Agile Framework (SAFe) 
The SAFe framework provides a multi-team approach to Agile management. SAFe also consists of a series of specific roles, but with more governance elements. The core elements we adopt from SAFe include:
* Appointing a [Product Manager](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach#product-manager-classecosystem-level) (PM) (one per class or for every 50-100 people) to work with Product Owners
* Appointing a [Release Train Engineer](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach#release-train-engineer-classecosystem-level) (RTE) to work with the Product Owner and Scrum Masters
* Appointing a [Systems Architect](https://github.com/jeffreywallphd/OpenFinAL/wiki/Management-Approach#systems-architect-classecosystem-level) (SA) to work with the PM, RTE, and team technical leads
* Holding System Demos (i.e., joint Sprint Review meetings) with all teams and key stakeholders
* Holding leadership retrospectives with PM, RTE, SA, SMs, and POs to ensure continuous improvement of class operations
* Developing a product vision and strategic roadmaps to guide long-term development priorities
* Planning increments (i.e., one semester) for features/enablers/stories (i.e., increment planning)
* Maintaining cadence across teams through shared scheduling of Scrum rituals
* Synchronizing planning and work across teams to facilitate cross-team support
* Utilizing communities of practice for deeper collaboration across teams

For a review of the basics of SAFe, please visit the interactive framework in [SAFe Studio](https://framework.scaledagile.com/).

## RACI Matrix with Management Expectations
A RACI matrix (Responsible, Accountable, Consulted, Informed) describes how different activities should be managed. Please download and review the [RACI Matrix](https://github.com/jeffreywallphd/OpenFinAL/blob/main/documentation/non_technical/project_startup/RACI_Matrix.xlsx) for class projects carefully to understand your role.

This document can be amended with approval of the faculty advisor, but members should follow the guidance in the matrix.

## Managing Scrum and SAFe Ceremonies
The following Agile ceremonies should be held throughout the semester.

### Managing Sprint Planning Meetings
Before a Sprint Planning Meeting the Product Owner and Scrum Master should:
* Meet to break down epics into detailed tasks with clear acceptance criteria for the upcoming sprint.
* The Scrum Master will enter the tasks into the project management software backlog. 
* The Product Owner will prioritize the tasks in the backlog. 

The Scrum Master leads the Sprint Planning Meeting with the team at the beginning of each sprint. The following occurs during the Spring Planning Meeting:
1. The Scrum Master does the following for each task in the backlog:
   * Reviews the task with the team a verifies that the task and acceptance criteria are clear and that no acceptance criteria are missing
   * Engages the team in planning poker or a similar estimation technique to identify how complex the task is
   * Assigns a person or pair to complete the task
   * The team verifies that the assigned work appears completable before the sprint deadline
2. The Scrum Master updates the task assignments in the project management software  

### Managing Daily Scrums
The Scrum Master should lead a daily scrum meeting on all project workdays, except for days when holding a Sprint Planning Meeting. This should be a short meeting of less than 10 minutes. Follow the [Scrum Meeting Minutes Template](https://github.com/jeffreywallphd/OpenFinAL/blob/main/documentation/non_technical/project%20management/scrum_ceremonies/TemplateDailyScrumMeetingMinutes.docx) to help you run and document these meetings.

### Managing System Demos (i.e., Class-level Sprint Reviews)
At the end of each sprint, the team will hold a System Demo meeting with the faculty advisor and any other stakeholders that should be in attendance. Members from all teams should be present.

The Release Train Engineer runs the Systems Demo meeting. The following occurs during the meeting:
1. The Product Manager provides updates, if any, on product vision and changes in product feature priorities.
2. The Systems Architect provides updates, if any, on the architecture of the system.
3. The Srum Masters take turns demoing the work their team completed during the sprint.
4. During the meeting, the faculty advisor and stakeholders can ask questions and provide feedback to teams.

### Managing Team and Leadership Retrospective Meetings
At the end of each sprint and after the System Demo, each team holds a Team Retrospective Meeting. The Scrum Master leads the retrospective meeting. Srcum Masters can use the [Retrospective Meeting Minutes Template](https://github.com/jeffreywallphd/OpenFinAL/blob/main/documentation/non_technical/project%20management/scrum_ceremonies/TemplateRetrospectiveMinutes.docx) to help them run and document the meeting. 

After each team completes their retrospective meeting, the Product Manager, Release Train Engineer, Systems Architect, and the Product Owners and Scrum Masters should meet for a Leadership Retrospective Meeting. The Release Train Engineer leads the leadership retrospective meeting. The meeting should focus on class-level concerns and cross-team collaboration. The Release Train Engineer can also use the [Retrospective Meeting Minutes Template](https://github.com/jeffreywallphd/OpenFinAL/blob/main/documentation/non_technical/project%20management/scrum_ceremonies/TemplateRetrospectiveMinutes.docx) to help them run and document the meeting.

Scrum Masters and the Release Train Engineer manage the implementation of the suggested changes. 

---------------------------------------------------------------------------------------------------------------------------------------------------------

# Software Engineering and Documentation Practices
Please be sure to read through the [Best Coding Practices](BestCodingPractices.md) document before you start collaborating.

As you use git and GitHub to manage your contributions, follow the guidelines outlined in the [Git Practices](GitPractices.md) document. Remember to pull from main regularly to avoid code conflicts.

## Documentation Management
To ensure smooth handoff and future maintenance, all teams are expected to document their feature contributions/edits as they design and code them. Documentation should follow the documentation format in the documentation template (TODO: link template). All documentation should be contained within the documentation folder (TODO: link to the documentation folder).  

------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Appendix: Role Descriptions

## Product Manager (class/ecosystem-level)

### Position Summary
The Product Manager leads the vision, strategy, and execution of a product or platform. This role connects user needs, business objectives, and technical capabilities, ensuring the product delivers meaningful value. The PM works closely with engineering, design, research, and stakeholders to guide the product from concept to launch and continuous improvement.

### Key Responsibilities

#### Product Strategy & Vision
- Define and communicate a clear product vision and roadmap.
- Work with Product Owners and other stakeholders to conduct market, competitor, and user research to identify opportunities.
- Establish success metrics and align product goals with organizational priorities.

#### Requirements & Planning
- Work with RTE, Product Owners, and Scrum Masters to translate user needs into epics, features, and user stories.
- Prioritize the release train backlog using data and stakeholder input.
- Coordinate planning and estimation with engineering and design teams.

#### Execution & Delivery
- Support sprint planning, reviews, and retrospectives.
- Ensure features meet acceptance criteria and product quality standards.
- Monitor product performance and identify areas for improvement.

#### User Insights & Validation
- Work with Product Owners to Gather voice-of-customer insights through interviews, surveys, and analytics.
- Validate solutions through prototypes, usability testing, and experiments.
- Advocate for the customer throughout the product lifecycle.

#### Cross-Functional Collaboration
- Facilitate communication across engineering, design, QA, marketing, and leadership.
- Align stakeholders on goals, progress, and trade-offs.
- Manage risks, dependencies, and timelines.

## Release Train Engineer (class/ecosystem-level)

### Position Summary
The Release Train Engineer (RTE) is a servant leader and coach for the Agile Release Train (ART). The RTE facilitates ART processes, events, and continuous improvement, helping teams deliver value consistently and predictably. This role removes impediments, manages risks, drives program-level execution, and ensures alignment across teams, stakeholders, and leadership.

### Key Responsibilities

#### ART Facilitation & Execution
- Lead and facilitate ART ceremonies including Product Increment (PI) Planning, System Demos, Scrum of Scrums, and Inspect & Adapt.
- Maintain and communicate the ART calendar, milestones, and release schedules.
- Support teams in delivering value aligned with PI objectives.

#### Coaching & Continuous Improvement
- Coach Agile teams, Scrum Masters, and stakeholders on Lean-Agile practices.
- Foster relentless improvement across the ART through retrospectives and data-driven insights.
- Encourage collaboration, transparency, and self-organization.

#### Risk & Dependency Management
- Identify, track, and help resolve cross-team risks, impediments, and dependencies.
- Collaborate with Product Management, System Architects, and leadership to address systemic issues.
- Facilitate risk management using SAFe techniques (e.g., ROAM).

#### Communication & Alignment
- Ensure alignment between business owners, product management, development teams, and leadership.
- Support product strategy execution through coordination of features and capabilities.
- Provide visibility into ART performance through metrics and reporting.

#### Program Support & Governance
- Assist Product Manager with feature readiness, backlog health, and the flow of work across the ART.
- Ensure compliance with organizational governance, quality, and release standards.
- Promote the use of tools and processes that improve ART efficiency and transparency.

#### Metrics & Performance Tracking
- Track and communicate ART flow metrics, predictability, quality indicators, and performance trends.
- Use data to identify bottlenecks, improve flow, and inform planning.
- Support decision-making by providing objective insights into ART progress.

## Systems Architect (class/ecosystem-level)

### Position Summary
The System Architect defines the overall technical vision, architecture, and system design for the product or solution. This role ensures that the architecture supports current business goals, scales for future needs, and aligns with organizational standards. The System Architect works closely with product management, engineering teams, and stakeholders to guide technical decisions, manage technical risk, and ensure cohesive, high-quality system development.

### Key Responsibilities

#### Architectural Vision & Strategy
- Develop and communicate the architectural vision and system roadmap.
- Ensure alignment between business goals, product strategy, and technical design.
- Define architectural standards, patterns, and best practices.

#### System Design & Technical Leadership
- Lead high-level system design, including data flows, integration patterns, and platform architecture.
- Evaluate and select appropriate technologies, tools, and frameworks.
- Provide technical guidance and support to engineering teams during implementation.

#### Governance & Quality Assurance
- Ensure system architecture adheres to security, compliance, performance, and scalability requirements.
- Review designs and code to ensure alignment with architectural standards.
- Establish architectural checkpoints and contribute to release readiness assessments.

#### Collaboration & Cross-Functional Alignment
- Partner with Product Management to ensure features and capabilities have clear architectural support.
- Collaborate with Release Train Engineers, DevOps, UX, and other roles to maintain cohesive system development.
- Communicate architectural decisions and trade-offs with stakeholders at all levels.

#### Risk & Dependency Management
- Identify and mitigate technical risks early in the planning process.
- Manage system-wide dependencies across teams and platforms.
- Ensure long-term maintainability and extensibility of the system.

#### Continuous Improvement & Innovation
- Stay current with emerging technologies and industry trends.
- Recommend innovative solutions to improve system performance and development velocity.
- Drive technical excellence through mentoring, design workshops, and knowledge sharing.

## Product Owner (team-level)

### Position Summary
The Product Owner is responsible for maximizing the value delivered by the development team. This role defines and prioritizes the product backlog, represents customer and stakeholder needs, and ensures the team builds the right features to achieve business outcomes. The Product Owner collaborates closely with the Scrum Master, development team, and stakeholders to refine requirements, clarify priorities, and validate delivered increments. The Product Owner reports to the Product Manager.

### Key Responsibilities

#### Product Vision & Backlog Management
- Work with the Product manager to maintain and communicate a clear product vision and roadmap.
- Own the product backlog, ensuring items are well-defined, prioritized, and ready for development.
- Write user stories with clear acceptance criteria aligned to customer and business needs.

#### Stakeholder Collaboration
- Act as the voice of the customer, gathering and representing stakeholder input.
- Align stakeholders around priorities, trade-offs, and progress toward goals.
- Ensure transparency around backlog status, release plans, and value delivery.

#### Sprint Planning & Execution Support
- Collaborate with the development team to refine backlog items and ensure readiness.
- Participate in sprint planning, reviews, and retrospectives.
- Make timely decisions to unblock development work and ensure smooth sprint execution.

#### Value Delivery & Validation
- Define acceptance criteria and validate completed work against requirements.
- Ensure each increment provides value to users and supports business objectives.
- Track product metrics and user feedback to guide future prioritization.

#### Continuous Improvement
- Analyze user behavior, market trends, and performance metrics to identify improvement opportunities.
- Support experimentation, A/B testing, and feedback loops.
- Drive iterative improvement of both the product and the development process.

## Scrum Master (team-level)

### Position Summary
The Scrum Master is a servant leader who supports the development team and the organization in applying Scrum effectively. This role facilitates Scrum events, removes impediments, fosters collaboration, and promotes continuous improvement. The Scrum Master works closely with the Product Owner and development team to ensure smooth sprint execution, healthy team dynamics, and alignment with Agile principles. The Scrum Master reports to the Release Train Engineer.

### Key Responsibilities

#### Facilitation of Scrum Events
- Plan, schedule, and facilitate Scrum ceremonies including Sprint Planning, Daily Scrum, Sprint Review, and Sprint Retrospective.
- Ensure events are productive, focused, and time-boxed.
- Support the team in maintaining transparency through artifacts such as the Sprint Backlog and Increment.

#### Team Support & Coaching
- Coach the development team on self-organization, accountability, and collaborative problem-solving.
- Help the team understand and apply Agile values and Scrum principles.
- Promote a healthy, psychologically safe team environment.

#### Impediment Removal
- Identify and remove obstacles that block team progress.
- Help the team address inefficiencies and resolve conflicts.
- Escalate issues appropriately when action is needed from outside the team.

#### Collaboration With Product Owner
- Support the Product Owner in maintaining a clear, prioritized backlog.
- Facilitate effective communication between the Product Owner and development team.
- Help ensure user stories are well-understood and ready for development.

#### Process Improvement & Metrics
- Lead continuous improvement efforts based on team feedback and performance data.
- Monitor key metrics such as velocity, predictability, and flow to guide improvements.
- Encourage experimentation and learning to enhance team performance.

#### Organizational Alignment
- Work with other Scrum Masters to improve Agile practices across teams.
- Support the organization’s adoption of Agile methodologies and culture.
- Help remove systemic impediments affecting multiple teams.