Branching Strategy
1. Overview

This repository follows a structured branching strategy to ensure that new features are developed, tested, and promoted to production in a controlled manner.

The development workflow uses three main branches:

dev_test – Integration and testing environment.
prod – Production-ready code.
main – Protected primary branch.
2. Branching Workflow
Step 1: Create a Feature Branch

Every developer must create a separate feature branch from dev_test.

Branch naming convention:

feature/<feature-name>
bugfix/<bug-name>
hotfix/<issue-name>

Example:

feature/user-authentication

Developers must not directly develop features on dev_test, prod, or main.

Step 2: Develop and Create a PR to dev_test
Develop the assigned feature on the feature branch.
Commit and push the changes.
Create a Pull Request (PR) targeting dev_test.
Address any review comments.
Merge the PR into dev_test after the required review and approval.
Step 3: Testing on dev_test

Once changes are merged into dev_test:

Test the newly integrated functionality.
Verify that existing functionality is not broken.
Fix any identified issues through additional feature or bugfix branches.
Ensure the changes work as expected before promoting them to production.
Step 4: Promote Changes from dev_test to prod

Once testing is successful, the developer responsible for the feature must promote the changes to production.

Create a Pull Request with:
Source branch: dev_test
Target branch: prod
Ensure that all intended changes are included.
Verify that no unintended or untested changes are being promoted.
Submit the PR for approval.
Merge only after the required approval is received.

Important: Promoting changes from dev_test to prod is the responsibility of the developer who owns the changes.

Step 5: Promote Changes from prod to main

After the production promotion is completed and verified, changes can be synchronized from prod to main through a Pull Request.

Source branch: prod
Target branch: main

The PR must receive the required approval before merging.

3. Branch Protection Rules

The following branches are protected:

Branch	Protection
dev_test	No mandatory approval currently
prod	PR and approval required
main	PR and approval required

Direct changes to protected branches are not permitted.

4. Important Guidelines
Always create feature branches from dev_test.
Never directly commit feature changes to dev_test, prod, or main.
Test changes thoroughly in dev_test before production promotion.
Developers are responsible for ensuring that only intended changes are promoted.
Never merge a PR into prod or main without the required approval.
Keep feature branches focused on individual features or fixes.
5. Workflow Summary

dev_test → feature branch → dev_test → Testing → prod → main

All production promotions must happen through Pull Requests and the required approval process.