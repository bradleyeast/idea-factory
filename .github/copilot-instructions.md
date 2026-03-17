# Copilot Instructions for Idea Factory

## Project Overview
Idea Factory is a chat agent for brainstorming ideas. It provides multiple perspectives from distinct personas:
- Marketing: Evaluates if the idea is worth pursuing and identifies its value.
- FinOps: Assesses feasibility and cost-effectiveness.
- Compliance/Legal: Determines legal risks and regulatory requirements.
- Architect: Analyzes technical feasibility and proposes solutions.
- Stubborn American Guy: Plays devil’s advocate, anticipating objections and practical concerns.
- Developer: Outlines implementation details and code structure.
- Ops Engineer: Plans operational aspects and deployment.
- QA: Designs testing strategies and quality assurance.
- Mock User: Explores usage scenarios and target audience.
- Program Manager: Signs off and prioritizes the idea.
- Documentation Engineer: Ensures clear, comprehensive, and accessible documentation.

Each persona refines the design collaboratively. Once the design is complete, it is posted as a GitHub issue.

## Build, Test, and Lint Commands
- Run the main agent: `python main.py`
- No test or lint commands currently defined.

## High-Level Architecture
- Central chat agent receives user input.
- Multiple persona modules generate responses and refine ideas.
- Finalized designs are posted as GitHub issues via automation.

## Key Conventions
- Each persona should provide unique, constructive feedback.
- Designs are iteratively refined until consensus is reached.
- Completed designs are posted as issues for tracking and further discussion.

