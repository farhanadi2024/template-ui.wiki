This document defines the naming conventions for our project to ensure consistency, clarity, and maintainability across the codebase.

---

## File Naming Conventions

### TypeScript Files (.ts)
- **Style:** Use `camelCase` for file names.
- **Examples:**  
  - `documentStatus.constant.ts`  
  - `nav.store.ts`

### Vue Files (.vue)
- **Style:** Use `PascalCase` for Vue component files.
- **Examples:**  
  - `Dashboard.vue`  
  - `Login.vue`

---

## Code Naming Conventions

### Classes, Interfaces, Types, and Constants
- **Style:** Use `PascalCase`.
- **Examples:**  
  - `LegalEntity`  
  - `LegalEntityAttributes`

### Functions
- **Style:** Use `camelCase` for naming functions.
- **Examples:**  
  - `getOptionsData`  
  - `deleteData`

### Composables and State Management (Stores)
- **Style:** Use `camelCase` and always prefix with `use` for composables.
- **Examples:**  
  - `useLogin`  
  - `useLegalEntity`

---

## Additional Guidelines

- **Consistency:** All team members must adhere to these naming standards to maintain a uniform codebase.
- **Descriptiveness:** Names should clearly describe the purpose or functionality of the file or entity.
- **Enforcement:** Utilize tools such as ESLint and Prettier to help enforce these conventions automatically.
