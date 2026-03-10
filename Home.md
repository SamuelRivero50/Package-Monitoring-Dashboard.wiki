# Package Monitoring Dashboard

## Team Members

* Juan Andrés Young Hoyos 
* Samuel Enrique Rivero Urribarrí 
* David Hernández Herrera 

---

## Project Overview

PackTrack is a web dashboard for managing packages, warehouses, and users within an organization. The idea is to have everything in one place: seeing the status of shipments, which warehouse has capacity, and who has access to the system.

The scope: four main modules (Dashboard, Packages, Warehouses, and Users), role-based authentication, and data stored in the browser via localStorage. There are three actors: Admin, who has full access including user management and configuration; Manager and User, who access the operational modules according to their role. Access is protected by route guards at both the authentication and role levels.

The real value of the project lies not only in the problem it solves but in how it is built. The architecture follows the MVVM pattern: views delegate logic to ViewModels (composables), which consume Pinia Stores, which in turn call data access services. Components are reusable and the UI is built entirely with Tailwind CSS. For data visualization, Chart.js (donut and bar charts) and Leaflet (interactive warehouse map) are integrated.

---

## Wiki Navigation

Use the links below to access the different sections of the documentation:

* [[Deliverable]]
* [[Coding Style Guide]]
* [[Programming Rules]]
* [[Screenshots]]

---

## Purpose of this Wiki

This wiki serves as the central reference for project documentation, development standards, and collaboration guidelines.

All contributors are expected to review the coding style guide and programming rules before submitting commits or pull requests. Contributions that do not follow the defined standards may be rejected or reverted.

---

## Repository Organization

The project follows a modular Vue structure that separates:

* Views (application pages)
* Components (reusable interface elements)
* Stores (global state management)
* Router configuration

Further details are available in the linked documentation pages.
