This page contains the core conceptual and design elements of the project. The sections below will be completed progressively as the system architecture and domain model evolve.

---

## 1. Team Logo


<img width="527" height="521" alt="image (4)" src="https://github.com/user-attachments/assets/3efeb443-106a-41d4-a474-14539fbe45f3" />

---

## 2. Final Verbal Model
 PackTrack es una aplicación web para gestionar paquetes, bodegas, transportistas y usuarios dentro de una organización. La idea es tener todo en un solo lugar: ver en qué estado están los
  envíos, qué bodega tiene capacidad, qué transportistas están activos y quién tiene acceso al sistema.

  El alcance es claro: cuatro módulos principales, un dashboard con métricas, autenticación con roles y datos almacenados en el navegador vía localStorage. Sin backend, sin servidor — todo
  corre en el cliente.

  Los actores son básicamente dos: el administrador, que puede hacer todo, y el resto de usuarios (operadores, managers, viewers) que tienen acceso según su rol.

  El valor real del proyecto no está en el problema que resuelve sino en cómo está construido. La arquitectura sigue el patrón MVVM, los componentes son reutilizables, el tipado es estricto
  con TypeScript y hay guardias de ruta que protegen las páginas según autenticación y rol. Es un proyecto pequeño, pero hecho como si no lo fuera.

---

## 3. Class Diagram

Develop the class diagram for the project. This diagram should focus on the **domain of the application**, emphasizing the business models rather than technical components.

The diagram should identify:

* Core entities of the system
* Their attributes
* Relationships between entities
* Relevant domain constraints

![Diagrama de Clases](https://github.com/user-attachments/assets/91bcd61b-c940-499a-bce8-cddbe7514fd9)

---

## 4. Architecture Diagram

Develop the architecture diagram of the Front-end SPA. Focus on:

* The relationship between client and server
* The layers composing the frontend architecture
* Interaction between views, components, stores, services, and API

The diagram should clearly illustrate how the system is structured from a frontend perspective.

*Insert architecture diagram here.*

---
