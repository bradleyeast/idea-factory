# Idea Factory
A repository for brainstorming and sharing ideas.

## Process Diagram

```mermaid
graph TD
    Marketing --> FinOps
    FinOps --> ComplianceLegal
    ComplianceLegal --> Architect
    Architect --> StubbornAmericanGuy
    StubbornAmericanGuy --> Developer
    Developer --> OpsEngineer
    OpsEngineer --> QA
    QA --> MockUser
    MockUser --> ProgramManager
    ProgramManager -->|Sign Off| IssueCreation
    IssueCreation -->|Post| GitHubIssue
```
