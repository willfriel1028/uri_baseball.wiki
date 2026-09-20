# Agile

- **Incremental Development:** Work is broken down into small, manageable tasks
- **Continuous Integration & Delivery (CI/CD):** Features, bug fixes, and improvements are integrated frequently through GitHub pull requests to ensure code stability
- **Team Workflow:** Developers (and coaches) collaborate frequently. Team members can independently create or pick up tasks from the backlog.
- **Standup:** Quick check-ins to discuss progress, plan for the week, and to talk about any blockers
- **Review:** Showcase completed work and gather feedback from team members.
- **Retrospective:** Reflect on team processes and identify concrete actions for continuous improvement.
- DoR and DoD??

## Agile Work Hierarchy

- **Theme:** High-level strategic focus areas or long-term organizational goals that span across multiple projects (e.g., URI Baseball Analytics).

- **Epic:** A large body of work that captures a major feature or requirement. Epics cannot be completed in a single ticket and are broken down into multiple User Stories (e.g., Implementing Pitch+).


- **User Story:** A functional feature or requirement written from the end-user's perspective, estimable and deliverable within a single sprint. Follows the format: "As a [user/coach/player], I want [action] so that [benefit]" (e.g., As a coach, I want Stuff+ metrics to be filtered by season).

- **Task:** Technical or non-user-facing work required to support user stories or maintain the codebase (e.g., Ensure streamlit apps do not go to sleep).

(A user story explains what feature the user needs/why they would need it, while a task describes how the team will build it)

- **Subtask:** Small, actionable, and granular work items required to complete a specific User Story or Task.

- **Bug:** A defect or unexpected behavior in the software that needs to be prioritized and resolved.

# Kanban

* **Visual Workflow:** Progress is tracked using the project's GitHub Board (located in *Projects*), maintaining clear visibility of work items across stages (`Backlog`, `In Progress`, `In Review`, `Done`).
* **Column States:**
  * **Backlog / To Do:** Prioritized issues that meet the Definition of Ready and are queued for upcoming work.
  * **In Progress:** Items actively being worked on. Developers assign themselves and reference the issue number in their local feature branch.
  * **In Review:** Open Pull Requests undergoing peer code review and testing.
  * **Done:** Merged and verified code that satisfies all Definition of Done criteria.
* **Pull System:** Developers pull new tasks from the *Backlog* only when current work is completed.