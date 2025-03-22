
# Software Development Processes

These are the software development processes our team uses.

## Roles

We aim to use the Scrum methodology to achieve the agile principles. To this end we assign some members roles. Each sprint we rotate each of these roles to maintain a horizontal team structure.

Although each role is primarily responsible for some things, every team member is somewhat involved with most responsibilities since we are a small team.

### Scrum Master

Assignee Sprint 1: Lewis

Assignee Sprint 2: Andrew

Assignee Sprint 3: Bella

Responsibilities:
- Creating quality tickets
- Guiding the team to more effectively use Scrum

### Product Owner

Assignee Sprint 1: Andrew

Assignee Sprint 2: Lewis

Assignee Sprint 3: Elle

Responsibilities:
- Being an expert in our product area (command line social media)
- Interacting with stakeholders
- Creating user stories

### Stakeholders

Assignees: All developers, "Client"

Responsibilities:
- Making decisions that shape the product
- Reviewing the product at Sprint Reviews

## Our Ceremonies

- Sprint Planning
- Stand-up
- Sprint Review
- Retrospective

## Branching Strategy

We use the GitHub Flow branching strategy. I recommend reading GitHub's documentation on this but I will also provide a brief description here. [Githubs Documentation on Github Flow](https://docs.github.com/en/get-started/using-github/github-flow)

The main branch should always have production ready code. All development work should be done in feature branches.

A pull request must be made to pull in a feature branch to main. For a pull request to be accepted, code must fulfil the following requirements:
- reviewed and signed off by at-least one other person
- sufficiently documented
- have unit tests for each public method
- some check for functionality for any end-to-end features

Each branch should be named descriptively including the feature's issue number: `feature/feature-name-issue-number`

## Commits

A commit should be:
- atomic
- well described
- small
- include an issue number

## Tickets

We use GitHub's issue tracker. Each issue should include:
- a description of an achievable piece of work
- an estimated time frame
- someone assigned
- any subtasks clearly linked
- an up-to-date status
- commentary on ticket changes in comments - not in the description
