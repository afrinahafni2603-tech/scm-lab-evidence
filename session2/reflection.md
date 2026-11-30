
# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?

Issues help a team record change requests, explain why a change is needed, and define its expected results and acceptance criteria. Pull requests allow team members to review the proposed changes before they are merged into the main branch. Linking a pull request to an Issue creates a clear connection between the original request and the implemented change. This makes the change easier to track, review, and verify.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict in Part 4 happened because two branches modified the same line in the `conflict-demo.md` file with different deployment targets. Git could not automatically decide which change should be kept, so manual conflict resolution was required. A team can reduce these conflicts by communicating regularly, dividing file ownership when appropriate, and keeping branches updated with the latest changes from the main branch. Developers should also integrate their changes frequently instead of waiting until the end.

## Q3. What would be lost if people merged straight into main without a pull request?

Merging directly into the main branch would remove the opportunity for a proper review before changes are integrated. The team could lose important feedback, early detection of mistakes, and a clear record of who checked the changes. It would also make it harder to connect the implemented changes to their original Issues and requirements. Pull requests provide accountability, collaboration, and traceability throughout the change control process.
