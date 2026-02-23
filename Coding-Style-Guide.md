This document defines the coding standards for the Vue.js project.
The guide is divided into two sections:

1. Permanent project standards that apply throughout the entire lifecycle of the system
2. Requirements specific to the current academic deliverable

All contributors must follow both sections when applicable.

---

# Part I – Permanent Project Standards

These standards apply to the project at all times, regardless of the academic deliverable stage.

---

## 1. General Engineering Principles

The project must follow:

* DRY (Do Not Repeat Yourself)
* ETC (Easier to Change)
* Clean Code practices
* Separation of concerns
* Predictable architecture

Code must prioritize readability, maintainability, and scalability.

---

## 2. Technologies

The system architecture is based on:

* Vue.js 3 with TypeScript
* Pinia for global state management
* Vue Router for navigation

The architecture must remain modular and layered.

---

## 3. Project Structure

The system must separate:

* Views (application pages)
* Components (reusable UI units)
* Stores (state management)
* Services (data access logic)

Business logic must not be embedded inside components.

---

## 4. Naming Conventions

* Components and views use PascalCase
* Stores, services, and utilities use camelCase
* Folder names use lowercase

---

## 5. TypeScript Standards

* All functions must declare parameter and return types
* Domain entities must use interfaces or classes
* Avoid using `any` unless strictly necessary

---

## 6. Component Design

Components must:

* Have a single responsibility
* Be reusable where possible
* Communicate via props and events

Reusable components must remain generic and configurable.

---

## 7. State Management

Pinia stores must:

* Represent a clear domain
* Separate state, getters, and actions logically
* Avoid UI-specific logic

Stores manage global state and shared data.

---

## 8. Clean Code Rules

All code must:

* Use descriptive names
* Avoid deeply nested logic
* Prefer early returns
* Avoid hardcoded values
* Remove dead code before commits

---

## 9. File Header Requirement

Every file must include:

* Author name
* Creation date
* File responsibility description

---

## 10. Commit Standards

Commits must be:

* Small and focused
* Written in English
* Descriptive

---

# Part II – Requirements for the Current Deliverable

The following rules apply specifically to the current academic submission and may evolve in future iterations of the system.

---

## 1. Initial Data Persistence

For this deliverable, the application must use LocalStorage as its data source.

The system must:

* Generate fake data on first load
* Persist users and domain data in LocalStorage
* Centralize access through stores or services
* Avoid direct LocalStorage access in components

---

## 2. Required Pages for This Deliverable

The application must include between seven and nine pages, including:

* Home page
* Login page
* At least five functional system pages

At least two pages must be restricted to administrators.

---

## 3. Visualization Requirements

For this deliverable:

* Chart.js must be used for graphical visualization
* At least one additional visualization library must be included

At least two pages must include:

* Data tables
* Filtering selectors
* Charts displaying the data

Reusable components must be created for these elements.

---

## 4. Domain Model Implementation

All domain classes defined in the class diagram must be implemented in the system during this deliverable.

These models must be represented with TypeScript types and used consistently across the application.

---

## 5. Documentation Requirements

For this deliverable, the project must include:

* A functional README explaining execution steps
* Updated wiki documentation
* Screenshots of key sections of the application

---

This coding style guide defines both the permanent engineering standards of the project and the academic requirements for the current submission. All contributors must follow these rules.
