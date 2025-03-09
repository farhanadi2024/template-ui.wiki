This document outlines our coding conventions and practical examples to ensure our code remains consistent, maintainable, and scalable. In this file, we cover our **Fetch Data Convention** with a real-world example of a User List Page.

---

# Fetch Data Convention: Example – User List Page

This example demonstrates how to fetch data and display it following our guidelines. It includes a complete implementation: the view, the composable, and the type definitions—all in one place.

## File Structure
src 

├── views

│ ├── user 

│ │ ├── Index.vue 

├── composables 

│ ├── user 

│ │ ├── user.composable.ts 

├── types 

│ ├── user.type.ts


---

## 1. `Index.vue` (User List Page)

Located in `src/views/user/Index.vue`, this file represents the user list page. It uses the `ShgTable` component to display data and calls the composable to fetch user data.

```vue
<template>
  <v-container fluid class="pa-0">
    <h1 class="text-h5 font-weight-bold">User List</h1>
    <p class="text-subtitle-1 text-grey-darken-2 mb-4">List of Users</p>

    <v-divider class="my-2"></v-divider>

    <ShgTable :columns="column" :items="userData" />
  </v-container>
</template>

<script setup lang="ts">
import { useUser } from '@/composables/user/user.composable';
import { ShgTable } from '@siloamhospitals/erp-template-vuetify-components';
import { onMounted } from 'vue';

const { userData, column, getAllUsers } = useUser();

onMounted(async () => {
  await getAllUsers();
});
</script>
```

## 2. `user.composable.ts` (User Data Fetching Composable) 
Located in `src/composables/user/user.composable.ts`, this composable handles fetching the user data from the API. It defines table columns and manages loading and error states.

```ts
import { useAxios } from '@/composables/axios.composable';
import type { User } from '@/types/User.type';
import { useLoadingStore, useToastStore, type ShgTableColumn } from '@siloamhospitals/erp-template-vuetify-components';
import { ref } from 'vue';

export function useUser() {
  const axios = useAxios();
  const { showLoading, hideLoading } = useLoadingStore();
  const toast = useToastStore();
  const baseUrl = `${import.meta.env.VITE_API_FUNCTIONAL_URL}/api/users`;

  const userData = ref<User[]>([]);

  const column = ref<ShgTableColumn<User>[]>([
    { field: 'id', label: 'ID', filter: true, sortable: true },
    { field: 'name', label: 'Name', filter: true, sortable: true },
    { field: 'email', label: 'Email', filter: true, sortable: true },
    { field: 'role', label: 'Role', filter: true, sortable: true },
    {
      field: 'action',
      label: 'Actions',
      filter: false,
      sortable: false,
    },
  ]);

  const getAllUsers = async () => {
    showLoading();

    const result = await axios.get<User[]>(`${baseUrl}/all`);

    if (result.is_success && result.data) {
      userData.value = result.data;
    } else {
      toast.error(result.message || 'Data is null');
    }

    hideLoading();
    return result;
  };

  return { getAllUsers, column, userData };
}
```

## 3. `User.type.ts` (User Type Definition) 
Located in `src/types/User.type.ts`, this file defines the structure of a user object used throughout the application.

```ts
export interface User {
  id: number;
  name: string;
  email: string;
  role: string;
}
```

## Explanation

- **Index.vue:**  
  This view is the main page for displaying the user list. It leverages the `ShgTable` component to render the data in a table format. The `useUser` composable is imported to manage data fetching and state management, ensuring that the UI remains decoupled from the underlying data logic.

- **user.composable.ts:**  
  This composable encapsulates the logic for fetching user data from an API endpoint. It utilizes:
  - `useAxios` for HTTP requests.
  - `useLoadingStore` to manage and display the loading state.
  - `useToastStore` to display notifications for success or error responses.
  
  Additionally, the composable defines the table columns for the `ShgTable` component. This modular approach ensures that the data-fetching logic is reusable and maintains a clean separation of concerns.

- **User.type.ts:**  
  The `User` interface defines the structure of a user object used across the application. Centralizing type definitions in one file improves consistency, enhances type safety, and makes the code easier to maintain.
