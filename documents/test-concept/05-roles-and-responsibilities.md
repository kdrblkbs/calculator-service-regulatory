# Roles and Responsibilities

<!-- INSTRUCTION
Purpose: Define who plans, executes, reviews and approves tests.
What to document:
- Test roles (test manager, tester, developer, reviewer, approver) and their responsibilities.
- Independence requirements (e.g. high-risk features tested by someone who did not implement them).
- Required qualifications / training for testers.
-->

| Role | Responsibilities | Staffed by |
|------|------------------|------------|
| Test Manager | Maintains this test concept, checks exit criteria, writes the test summary | Demo team lead |
| Tester | Performs manual smoke tests, reviews automated test cases against requirements | Demo team |
| Developer | Writes unit and integration tests together with the code, fixes defects | Demo team |
| Approver | Approves this test concept and the release (PR merge) | Demo team lead |

## Independence

Every change is reviewed in a pull request. For high-risk requirements (REQ-001 – REQ-007) the reviewer
checks that the test cases match the requirement. In a regulated setup the reviewer must not be the author of
the change. **Demo note:** in this demo, author and approver are the same person; independence is not given.

## Qualification

Developers and testers need working knowledge of Go testing (`testing`, table-driven tests, build tags) and of
the requirement ID convention. Training is documented informally in the team onboarding checklist.

## Qualification

Developers and testers need working knowledge of Go testing (`testing`, table-driven tests, build tags) and of
the requirement ID convention. Training is documented informally in the team onboarding checklist.
