# Folder Structure

This document outlines the folder structure for our frontend application. The structure is designed to ensure consistency, modularity, and scalability.

---

## Folder Overview

- **`/@types`**  
  Stores files that add custom properties or custom objects to interfaces (for 3rd party libraries).

- **`/assets`**  
  Contains static files such as images and styles (.scss, .css).

- **`/components`**  
  Holds component files.  
  - **Non-Generic Components:** If a component is used only for a specific menu, create a subfolder named after that menu.  
  - **Generic Components:** These can be placed directly inside the `components` folder.  
  - **Dialogs/Modals:** Append the word `Dialog` to the filename (e.g., `LoginDialog.vue`).

- **`/composables`**  
  Contains composable files.  
  - **Non-Generic Composables:** For those used only for a specific menu, create a subfolder named after that menu.  
  - **Generic Composables:** Place these directly inside the `composables` folder.

- **`/constants`**  
  Stores constant files.  
  - **Naming Convention:** Both the file name and enum names should be in plural form.  
  - **Example:** `roles.constant.ts` with an enum named `Roles`.

- **`/layouts`**  
  Contains layout files used for the application's wireframe.

- **`/router`**  
  Stores files related to routing configuration.

- **`/stores`**  
  Holds state management files (using Pinia).  
  - **Non-Generic Stores:** For state management used only for a specific menu, create a subfolder named after that menu.  
  - **Generic Stores:** Place these directly inside the `stores` folder.

- **`/types`**  
  Contains files defining application-specific interfaces and types.

- **`/utils`**  
  Stores utility/helper files.  
  - **Example:** Files containing functions to generate and check JWT tokens.

- **`/views`**  
  Contains view files used by the router.  
  - **Organization:** Each view should be placed in a folder corresponding to its parent menu.

---

## Key Considerations

- **Consistency:** Ensure that files and folders are placed according to their purpose to maintain a clean codebase.  
- **Modularity:** Separating generic and non-generic files helps maintain clarity and scalability as the project grows.  
- **Scalability:** This structure supports the addition of new features without cluttering the project.

---
