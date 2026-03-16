This page contains the core conceptual and design elements of the project. The sections below will be completed progressively as the system architecture and domain model evolve.

---

## 1. Team Logo


<img width="527" height="521" alt="image (4)" src="https://github.com/user-attachments/assets/3efeb443-106a-41d4-a474-14539fbe45f3" />

---

## 2. PackTrack - Final Verbal Model

PackTrack is a web application for managing packages, warehouses, carriers, and users within an organization. The idea is to have everything in one place: track shipment status, monitor warehouse capacity, view active carriers, and control system access.

The scope is clear: four main modules, a dashboard with metrics, role-based authentication, and data stored in the browser via localStorage. No backend, no server — everything runs on the client.

There are two primary actors: the administrator, who has full access, and other users (operators, managers, viewers) who have role-based permissions.

The real value of this project lies not in the problem it solves but in how it's built. The architecture follows the MVVM pattern, components are reusable, TypeScript provides strict typing, and route guards protect pages based on authentication and roles. It's a small project, but built as if it weren't.

---

## 3. Class Diagram

### New version
<img width="2481" height="4495" alt="Package Status Update Flow-2026-03-16-024157" src="https://github.com/user-attachments/assets/d9fbb7b2-a182-4bda-af8a-906c311145de" />


### Old version

![Diagrama de Clases](https://github.com/user-attachments/assets/68a6e9f2-3285-4028-8413-70b3aa0ff987)

---

## 4. Architecture Diagram

### New version
<img width="1392" height="826" alt="image" src="https://github.com/user-attachments/assets/3030d804-a694-4be8-b5a1-d1b1c338b7e2" />

### Old version
<img width="1467" height="833" alt="pack drawio (1)" src="https://github.com/user-attachments/assets/7da7ef86-20e0-4740-85ed-94e5e913567d" />



---
