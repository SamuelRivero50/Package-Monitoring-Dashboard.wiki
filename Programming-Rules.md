This document defines the mandatory technical rules for the Vue.js project.
Unlike the Coding Style Guide, which defines how code should be written, this page defines architectural and functional constraints that must not be violated.

Any commit or pull request that breaks these rules may be rejected or reverted.

---

# 1. Routing Rules

* Every route must be associated with a view component.
* All views must be implemented as Vue Single File Components.
* Route guards must be used to restrict administrator-only pages.
* Navigation logic must not be implemented directly in components when it belongs in the router configuration.

---

# 2. View Rules

* Views represent pages only.
* Views must not contain business logic.
* Views must compose reusable components rather than implement UI logic themselves.
* Each view must correspond to a functional page of the system.

---

# 3. Component Rules

* Components must not access LocalStorage directly.
* Components must not perform data persistence logic.
* Components must communicate through props and emitted events.
* Components must remain reusable and independent of specific views.

---

# 4. Store Rules

* Stores are responsible for global application state.
* Authentication state must be handled exclusively by a store.
* Only stores or services may interact with LocalStorage.
* Stores must not contain UI rendering logic.

---

# 5. Service Rules

* Services handle data persistence and retrieval.
* All access to LocalStorage must be centralized in services or stores.
* Services must abstract data access from the rest of the system.
* Views and components must not manipulate storage directly.

---

# 6. Domain Model Rules

* All domain entities defined in the class diagram must be implemented.
* Models must be typed using TypeScript interfaces or classes.
* Domain logic must not be implemented inside components.

---

# 7. CRUD Rules

* At least two domain entities must implement full CRUD operations.
* CRUD logic must be handled in stores or services.
* Components may trigger CRUD actions but must not implement them.

---

# 8. Authentication and Authorization Rules

* Authentication state must persist between reloads.
* Admin-only routes must be protected using router guards.
* Role validation must be handled through the authentication store.

---

# 9. Data Initialization Rules

* The application must generate initial fake data on first load.
* Data initialization must be handled in a dedicated service or store.
* Components must not generate mock data.

---

# 10. Environment Configuration Rules

* All environment variables must be defined in `.env` files.
* Hardcoded configuration values are not allowed.

---

# 11. Code Ownership and Review Rules

* Each file must include author information at the top.
* The project architect reviews all incoming changes.
* Commits that violate these rules or the Coding Style Guide may be reverted.

---

These programming rules define the mandatory technical structure of the system and must be followed by all contributors.
