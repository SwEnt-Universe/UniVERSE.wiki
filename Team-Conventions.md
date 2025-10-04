### Code Review Process
#### Pull Request:
* Create a feature/fix branch for the task you are working on
* Ensure you have pulled the latest commit in the main branch
* Keep the request focused (only include related changes)
* Include tests for new/changed functionality
* Avoid including a lot of commits that could be added into one, or have been replaced by a later commit
* Keep commit messages clear (feat: add login API, test: add unit tests for login)
* Include a description on the PR explaining what, why, how and include (if it is the case) the issue it solves
* Example of good PR:
```
Title: feat: add login form and authentication API integration

Description:
Implements user login form and integrates with backend authentication API.

- Added LoginForm component with validation
- Integrated API call to /api/auth/login
- Added unit tests for form validation
- Added integration test for login flow
- Updated README with login instructions

Closes #12

Commits inside PR:
- feat: add login form UI with email + password fields
- feat: connect login form to backend API
- test: add unit tests for login validation
- test: add integration test for login flow
- docs: update README with login usage
```
* To consider it approved:
   * At least one team mate approval required
   * All CI checks must pass
* To merge: 
   * Close the related issue (if it is the case)
   * Squash and Merge to main

#### Code Review: 
* Review as fast as possible
* Read/ask to understand clearly the goal of the PR
* Check for:
   * Correctness (does it solve the task?)
   * Design (clean, maintainable, not over-engineered)
   * Integration (doesn't break other code)
   * Tests (enough coverage, edge cases)
   * Clarity (commit history + code make sense later)
* Add prefixes to comments so the PR author can prioritize:
   * **Important:** must fix before merge
   * **Question:** asking for clarification
   * **Minor:** non-blocking, suggestion
 
### Communication Channel 
Team's Telegram group

### Branch Naming 
- **Features:** `feature/<feature-name>`  
- **Bugfixes:** `fix/<issue-number>` (issue number of the GitHub issue previously created)

### Figma
[View the Figma project](https://www.figma.com/design/Q5gPJQ5QiwWqm6ZMlabJ5x/Untitled?node-id=0-1&t=eL5ySc0rLxxM9p91-1)

