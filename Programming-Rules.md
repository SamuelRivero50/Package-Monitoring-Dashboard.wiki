This document defines the mandatory technical rules for the Vue.js project. Unlike the Coding Style Guide, which defines how code should be written, this page defines architectural and functional constraints that must not be violated.

Any commit or pull request that breaks these rules may be rejected or reverted.

# Project Guidelines

## Type Safety
- Strict typing: All methods, functions, and variables must define their types. Implicit `any` is prohibited.
- Single File Components (SFC): Every view must be defined as an SFC with `.vue` extension.
- Import organization: Group imports using explicit comments to separate them. Use `// external imports` first (Vue, Pinia, vue-router) and then `// internal imports` using the `@/` alias for the `src/` folder.

## Views (Pages)
- Location: Must be placed in the `src/views/` folder.
- File naming: Use PascalCase always ending with the `View` suffix (e.g., `HomeView.vue`, `PackagesIndexView.vue`, `PackagesCreateView.vue`).
- Minimal logic: Views should not mutate data directly. All data operations and queries must be done through services.
- State management: Use local reactive variables with `ref` and `watch` to handle filters or visual states in the interface.

## Stores (Pinia)
- Location and file naming: Store files go in `src/stores/` and should be written in lowercase combining the entity with `store` (e.g., `packagestore.ts`, `userstore.ts`).
- Composition API style: Use the Setup Store syntax returning only what's necessary.

Example:

```ts
// external imports
import { defineStore } from 'pinia';
import { ref } from 'vue';

// internal imports
import type { PackageInterface } from '@/interfaces/PackageInterface';

export const usePackageStore = defineStore('package', () => {
  const packages = ref<PackageInterface[]>([]);
  return { packages };
});
```

## Interfaces
- Location and naming: One file per entity in `src/interfaces/`. Use PascalCase with the `Interface` suffix (e.g., `PackageInterface.ts`).
- Property naming: Always use `camelCase` for attributes.

Example:

```ts
export interface PackageInterface {
  id: number;
  name: string;
  category: string;
  price: number;
  weight: number;
}
```

## DTOs (Data Transfer Objects)
- Location and naming: Located in `src/dtos/` with the appropriate prefix followed by the `DTO` suffix (e.g., `CreatePackageDTO.ts`).
- Derivation: Created using TypeScript utility types like `Omit`, inheriting from base interfaces.

Example:

```ts
// internal imports
import type { PackageInterface } from '@/interfaces/PackageInterface';

export type CreatePackageDTO = Omit<PackageInterface, 'id'>;
```

## Router
- Location: Defined in `src/router/index.ts`.
- Route names: Every route must have a name.
- Nested routes: Use "dot notation" for routes of the same entity (e.g., `packages`, `packages.create`).
- Meta info: Mandatorily assign the `title` metadata for each view.

Example:

```ts
{ path: '/packages', name: 'packages', component: PackagesIndexView, meta: { title: 'Packages' } },
{ path: '/packages/create', name: 'packages.create', component: PackagesCreateView, meta: { title: 'Create Package' } }
```

## Services
- Design: Services are defined in `src/services/` as classes with static methods. They are not instantiated but called globally (e.g., `PackageService.getPackages()`).
- Read operations: Methods return direct types (e.g., `PackageInterface[]`) by reading the store state (`usePackageStore().packages`).
- Create/Mutate operations: Receive the DTO (not the full entity), handle business logic (like generating IDs in local projects), and insert into the store.

Example:

```ts
// internal imports
import type { PackageInterface } from '@/interfaces/PackageInterface';
import { usePackageStore } from '@/stores/packagestore';
import type { CreatePackageDTO } from '@/dtos/CreatePackageDTO';

export class PackageService {
  static getPackages(): PackageInterface[] {
    return usePackageStore().packages;
  }

  static createPackage(pkg: CreatePackageDTO): void {
    const id = usePackageStore().packages.length + 1;
    usePackageStore().packages.push({ id, ...pkg });
  }
}
```

## Utils
- Design: Utilities are pure functions exported individually (`export function name()`). Do not use static classes.
- Location: In `src/utils/` (e.g., `formatters.ts`).
- Golden rule: Pure input → predictable output. Calling stores or services inside utils is prohibited.

Example:

```ts
export function formatToCOP(price: number): string { ... }
export function formatDate(iso?: string | Date): string { ... }
```