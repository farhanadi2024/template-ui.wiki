This document outlines the guidelines for versioning our project to ensure clear tracking of changes and smooth releases.

---

## Versioning Scheme

We follow **Semantic Versioning (SemVer)**:

- **MAJOR:** Increment when starting a new development timeline or making significant, potentially breaking changes.
- **MINOR:** Increment when new features are added in a backwards-compatible manner.
- **PATCH:** Increment when making backwards-compatible bug fixes.

**Example:** `1.2.3`

---

## Versioning Rules

- **Feature Additions:**  
  Every added feature should increase the **MINOR** version number.
  
- **Bug Fixes:**  
  Every bug fix should increase the **PATCH** version number.
  
- **New Development Timeline:**  
  When a new development timeline begins (i.e., major new changes or refactoring that might break compatibility), increase the **MAJOR** version number.

---

## Version Change Notes

Every time the version changes, ensure the following updates are made:

- **package.json:**  
  Update the `version` field with the new version number.
  
- **README.md:**  
  Update the "Latest Version" section to reflect the new version and add a brief message summarizing the changes (e.g., new features, bug fixes, or major updates).

---

Following these guidelines will help maintain a consistent versioning system, making it easier to track changes, manage releases, and communicate updates clearly within the project.
