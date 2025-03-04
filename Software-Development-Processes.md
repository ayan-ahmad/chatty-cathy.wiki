
# Software Development Processes

These are the software development processes our team uses.

## Branching Strategy

We use the GitHub Flow branching strategy. I have linked GitHub's documentation on this but I will also provide a brief description here.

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
- an estimated time frame in story points
- someone assigned
- any subtasks clearly linked
- an up-to-date status
- commentary on ticket changes in comments - not in the description
