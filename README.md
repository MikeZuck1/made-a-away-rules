# Made a way – Internal Software Development Guidelines

> **Purpose**  
> This document defines the internal standards, workflows, and best practices for the Made a away development team.  
> It ensures consistency, maintainability, and quality across all Made a way projects.
---

## 1. General Rules

### 1.1 Git Workflow

#### Branch Naming Convention

| Branch Type | Description | Base Branch | Example |
|--------------|-------------|--------------|----------|
| `main` | Production-ready code only | — | — |
| `develop` | Integration branch before release | — | — |
| `feat/xyz` | New feature branch | `develop` | `feat/login` |
| `bugfix/xyz` | Non-critical bug fixes | `develop` | `bugfix/404-page` |
| `hotfix/xyz` | Urgent production fixes | `main` | `hotfix/500-error` |
| `refactor/xyz` | Refactor or code improvement | `develop` | `refactor/auth-service` |
| `chore/xyz` | Maintenance (dependencies, configs, etc.) | `develop` | `chore/update-deps` |
| `style/xyz` | Visual or formatting changes | `develop` | `style/navbar` |
| `test/xyz` | Add or update tests | `develop` | `test/api-endpoints` |
| `docs/xyz` | Documentation updates | `develop` | `docs/setup-guide` |

> Replace `xyz` with a short, descriptive keyword.

---

#### Commit Messages

Commit messages must:
- Be **clear**, **concise**, and in **English**.
- Use the **imperative form** (e.g., “Add”, “Fix”, “Update”).
- Start with a **capital letter** and **no final period**.

##### Examples:

Add login feature
Fix bug in user authentication
Update navbar component
chore: update dependencies
style: fix layout spacing
refactor: simplify payment logic

> When using `type: message` format, `type` must always be lowercase.

---

#### Pull Requests (PRs)

Pull Requests should:
- Have a **clear title** and **detailed description**.
- Be **reviewed by at least one developer** before merging.
- Pass all **tests and CI checks**.
- Be merged **only after approval**.

**Example Workflow:**
```bash
# 1. Fork the repository
# 2. Create your feature branch
git checkout -b feat/my-new-feature

# 3. Commit your changes
git commit -am "Add some feature"

# 4. Push the branch
git push origin feat/my-new-feature

# 5. Create a Pull Request
# 6. Wait for review and approval
# 7. Merge into develop or main
````

---

### 1.2 Code Quality

#### Code Style

All code must:

* Follow the **Airbnb JavaScript Style Guide** (forked version).
* Be **clean**, **readable**, and **well-documented**.
* Be **tested** before merging.

---

#### Code Reviews

* Each PR must be reviewed by another developer.
* Reviewers check:

  * Code clarity and structure
  * Documentation and comments
  * Tests and coverage
* Feedback can be shared via **GitHub comments** or **Slack**.

---

### 1.3 Documentation

All documentation must:

* Be **written in English**.
* Be **clear**, **concise**, and **updated regularly**.
* Use **Markdown (`.md`) format**.
* Reflect any significant code or architectural change.

---

### 1.4 Security

All code must:

* Follow **secure coding practices**.
* Be **audited** for vulnerabilities.
* Be **regularly updated** for dependency patches.
* Never expose **secrets or API keys** in commits.

---

### 1.5 Testing

* All code must be **tested**.
* Tests must be **automated**.
* Coverage should be **as high as possible**.

**Directory Structure Example:**

```
/tests
 ├── unit/
 ├── integration/
 └── e2e/
```

> The `/tests` folder must be **included in the repository**, so CI/CD can access it and developers can review test logic.

---

### 1.6 Deployment

* Deployment should be **fully automated** using **CI/CD pipelines**.
* Merging into:

  * `develop` → deploys to **staging**
  * `main` → deploys to **production**

---

### 1.7 Issues

All issues should:

* Be **clear and concise**.
* Include **labels** (bug, feature, enhancement, etc.).
* Be **assigned** to a developer.
* Be **closed** once completed and merged.

---

## 2. Language Policy

All non-user-facing content (including code) must be in **English**:

| Type                                    | Language                                   |
| --------------------------------------- | ------------------------------------------ |
| Code (variables, functions, components) | English                                    |
| Comments & documentation                | English                                    |
| Commit messages                         | English                                    |
| User interface texts                    | Multilingual (as per product requirements) |

---

## 3. Repository Structure

```
```

---

## Summary

| Category       | Rule                                             |
| -------------- | ------------------------------------------------ |
| **Git**        | Structured branches, clear commits, reviewed PRs |
| **Code**       | Clean, tested, documented                        |
| **Tests**      | Automated, visible in repo                       |
| **Security**   | Reviewed and updated regularly                   |
| **Deployment** | CI/CD automated                                  |
| **Docs**       | English, Markdown, always updated                |

---

###  Maintainer Note

> All contributors must comply with these rules.
> Any pull request that does not meet these standards may be rejected or requested for changes.

---

**Made a away Software Development Team – 2025**
*“Clean code, clear minds, better products.”*
```