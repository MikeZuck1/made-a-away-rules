# Contributing Guidelines

Thank you for your interest in contributing to this project!  
This document outlines the rules, workflow, and best practices to ensure smooth and professional collaboration.

---

## 1. Before You Start

### ✔ Read the documentation  
Please read the **README.md** and any related internal documentation to understand:

- the project vision  
- internal rules (naming, structure, conventions)  
- architecture guidelines  
- the roadmap or current priorities  

### ✔ Open an issue before coding  
Before writing any code, open a **GitHub Issue** to:

- propose a new feature  
- report a bug  
- ask a technical question  
- discuss an architectural change  

No development should begin without prior discussion or approval.

---

## 2. Branching & Git Workflow

### Branch types

- `main` → stable and deployable code  
- `dev` → active development branch  
- `feature/<feature-name>` → new features  
- `fix/<bug-name>` → bug fixes  
- `docs/<topic>` → documentation updates  

### Examples
```
feature/payment-integration
fix/transaction-validation
docs/update-readme
```

---

## 3. Code Conventions

Please follow these standards:

- Consistent indentation  
- Clear naming for variables, functions, and components  
- Comments only when necessary  
- Follow the project’s folder structure  
- Automatic formatting (Prettier, ESLint, Black, etc. depending on the stack)

If linters are configured:  
all commits must pass without errors.

---

## 4. Tests

If the project includes tests:

- all new features must include tests  
- existing tests must continue to pass  
- PRs without tests may be rejected  

---

## 5. Commit Message Guidelines

Use a clear commit convention:

```
feat: add a new feature
fix: fix a bug
docs: update documentation
refactor: refactor code without changing behavior
style: formatting or style changes
test: add or update tests
chore: minor updates (dependencies, configs…)
```

### Examples
```
feat: implement donation creation logic
fix: fix amount validation error
docs: update installation instructions
```

---

## 6. Pull Requests (PR)

### Before opening a PR:

- Make sure your code runs correctly  
- Add appropriate tests  
- Keep the PR small and focused  
- Link your PR to the corresponding Issue  

### In the PR description:

- Explain clearly what was changed  
- Add screenshots if relevant  
- Request the correct reviewers  
- Mark the PR as ready or draft  

---

## 7. Communication & Collaboration

- Stay respectful and professional
- Ask for help when needed  
- Prefer discussing issues publicly rather than privately  
- Follow decisions documented in the project rules or team discussions  

---

## 8. Code of Conduct

All contributors must follow the **Code of Conduct** provided in this repository.  
No toxic, discriminatory, or disrespectful behavior will be tolerated.

---

## Thank You

Thank you for taking the time to contribute and help improve this project.  
Every contribution — big or small — is appreciated!