Esta es la página recopilatoria oficial de las **Revisiones Técnicas Formales (RRTTFF)** realizadas y recibidas por el equipo de **MotorFlow** en la asignatura *Ingeniería del Software I (UCM)*, diferenciando entre las actas elaboradas como **equipo revisor** (*Revisiones hechas*) y las actas recibidas como **equipo revisado** (*Revisiones recibidas*).

> ### 📂 Carpetas de Actas en el Repositorio (`Code`)
> - **[📂 Ver carpeta general `Revisiones/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones)**
> - **[📂 Revisiones hechas — `Revisiones/Revisadores/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisadores)**
> - **[📂 Revisiones recibidas — `Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados)**

---

## Resumen General de Revisiones

| Tipo de Revisión | Rol de Nuestro Equipo | Carpeta en `Code` | Estado Actual | Actas PDF Disponibles |
| :--- | :--- | :--- | :---: | :---: |
| **Revisiones hechas** | Equipo revisor (`Revisadores`) | [`Revisiones/Revisadores/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisadores) | **Completadas** | **2 PDFs** (`Better` y `RENFE`) |
| **Revisiones recibidas** | Equipo revisado (`Revisados`) | [`Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados) | **Realizadas (pendiente recibir actas)** | **0 PDFs** *(carpeta preparada)* |

---

## 1. Revisiones Hechas (Como Equipo Revisor — `Revisadores`)

Actas de las **Revisiones Técnicas Formales (RTF)** que nuestro equipo ha llevado a cabo auditando los repositorios y la documentación de otros grupos de la asignatura.

### Tabla Resumen de Actas Emitidas

| Proyecto / Grupo Revisado | Repositorio Revisado | Fecha | Dictamen | Documento PDF |
| :--- | :--- | :---: | :--- | :--- |
| **Proyecto Better — Grupo Apuestas** | [`riverri/IS1`](https://github.com/riverri/IS1) (`main`, commit `c21b72d`) | 27/11/2026 (09:30) | **Aceptado con cambios** *(ref.: 21 / 27 — 77,36 %)* | [📄 Ver en GitHub](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisadores/Acta_RTF_Proyecto_Better.pdf) · [📥 Descargar desde Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Acta_RTF_Proyecto_Better.pdf) |
| **Proyecto Optimización de rutas — Grupo RENFE** | [`RENFE-IS-1/RENFE-IS-1`](https://github.com/RENFE-IS-1/RENFE-IS-1) (`main`, commit `c6a8a7c`) | 27/11/2026 | **Aprobado con observaciones** | [📄 Ver en GitHub](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisadores/Acta_RTF_Proyecto_RENFE.pdf) · [📥 Descargar desde Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Acta_RTF_Proyecto_RENFE.pdf) |

---

### 1.1. Acta de RTF — Proyecto Better (Grupo Apuestas)

> **Documentos PDF:**
> - **[📄 Ver PDF en GitHub (`Acta_RTF_Proyecto_Better.pdf`)](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisadores/Acta_RTF_Proyecto_Better.pdf)**
> - **[🔗 Abrir PDF directo (`raw`) desde el repositorio](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Revisiones/Revisadores/Acta_RTF_Proyecto_Better.pdf)**
> - **[📥 Descargar PDF directamente desde la Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Acta_RTF_Proyecto_Better.pdf)**

* **Proyecto / Repositorio revisado:** Better — [`https://github.com/riverri/IS1`](https://github.com/riverri/IS1) (rama `main`, commit `c21b72d`).
* **Fecha y hora de la sesión:** 27/11/2026 · 09:30 am.
* **Dictamen:** **Aceptado con cambios** (calificación de referencia del informe técnico: `21 / 27 — 77,36 %`).
* **Equipo revisor:** Marcos Martín Clemente, Álvaro Sánchez Camacho, Nicolás Rodríguez Torrevejano, Marcos Arévalo Garrido y Marta Barbero Fuentes.
* **Equipo revisado:** Carlos Jurado Holgado, Jing Li, David Ortega Peñaranda, Carlos Martín-Salas García y Jaime Martín Berges.
* **Aspectos positivos destacados:** Documentación centralizada y navegable desde `README.md`, Historias de Usuario homogéneas con criterios de aceptación (*Dado / Cuando / Entonces*) vinculados a pruebas automáticas (JUnit y Playwright/axe) y buen planteamiento del plan principal de riesgos bajo Pareto 80/20.
* **Principales hallazgos y compromisos acordados:**
  * Resolver la colisión de identificadores (`HU-93` / `HU-114`) y cuadrar los totales entre `README.md`, la Wiki e `historias-de-usuario.md`.
  * Completar el Product Backlog y `trazabilidad.md` (`HU-54`, `HU-111` a `HU-114`), aclarar el estado de las historias retiradas de `main` y estimar las propuestas pendientes (`HU-93`, `HU-102` a `HU-113`).
  * Corregir valores fuera de la escala Fibonacci y retirar líneas, horas y costes imputados a las 8 historias descartadas (*Won't*).
  * Eliminar o sincronizar `TablaRiesgos.md`, centralizar el seguimiento de riesgos recogido en retrospectivas, completar los planes de contingencia de los 8 riesgos de nivel Alto y cerrar los huecos de `sprint-4.md` y `sprint-5.md`.
  * Reforzar el flujo de trabajo definido en `CONTRIBUTING.md` activando la protección de la rama `main` en GitHub para impedir commits directos y exigir revisión mediante Pull Request.

---

### 1.2. Acta de RTF — Proyecto Optimización de rutas (Grupo RENFE)

> **Documentos PDF:**
> - **[📄 Ver PDF en GitHub (`Acta_RTF_Proyecto_RENFE.pdf`)](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisadores/Acta_RTF_Proyecto_RENFE.pdf)**
> - **[🔗 Abrir PDF directo (`raw`) desde el repositorio](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Revisiones/Revisadores/Acta_RTF_Proyecto_RENFE.pdf)**
> - **[📥 Descargar PDF directamente desde la Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Acta_RTF_Proyecto_RENFE.pdf)**

* **Proyecto / Repositorio revisado:** RENFE — [`https://github.com/RENFE-IS-1/RENFE-IS-1`](https://github.com/RENFE-IS-1/RENFE-IS-1) (rama `main`, commit `c6a8a7c`).
* **Fecha de la sesión:** 27/11/2026.
* **Dictamen:** **Aprobado con observaciones**.
* **Equipo revisor:** Marta Barbero Fuentes, Marcos Arévalo Garrido, Nicolás Rodríguez Torrevejano, Marcos Martín Clemente y Álvaro Sánchez Camacho.
* **Equipo revisado:** Sergio Vázquez Fernández, Rodrigo Antequera Díaz, Diego Bañares Díez, Íñigo Cueto Hernández y Pedro Vicente Polo.
* **Aspectos positivos destacados:** Plan de Reducción, Supervisión y Gestión de Riesgos (RSGR) bien planteado con enfoque proactivo de Boehm y matriz SQAS-SEI, Historias de Usuario con criterios de aceptación verificables (4–8 por historia) y control de versiones (`v0.1` a `v1.3`), retrospectivas rigurosas del Sprint 1 al Sprint 5 y buena acotación del alcance inicial en Cercanías Madrid (`product_goal.md`).
* **Principales hallazgos y compromisos acordados:**
  * Actualizar `gestion_de_riesgos.md` (`v1.2`) cerrando riesgos resueltos (`R05`), recalibrando `R02`/`R06`, actualizando `R01`, unificando los 5 riesgos de `sprint_5_planning.md` con `R01–R17` y cuantificando Pareto 80/20 incluyendo riesgos menores.
  * Documentar explícitamente la validación INVEST, justificar individualmente el tamaño y la prioridad de cada historia y acotar superiormente la talla `XL (>7h)`.
  * Resolver el solapamiento entre `US-012` y `US-024`, unificar escalas `MoSCoW` y `P0/P1/P2`, corregir tallas divergentes (`US-019`, `US-020`, `US-002`), retirar referencias a Metro y EMT ajenas a Cercanías y añadir una tabla índice en `historiasdeusuario.md`.
  * Centralizar la Checklist / *Definition of Done* en una página propia de la Wiki enlazada en `_Sidebar.md` y actualizar `README.md` eliminando comentarios y añadiendo enlaces visibles a la Wiki y al tablero Kanban.
  * Actualizar `diario_de_trabajo.md` y `memoria.md`, reparar la imagen rota de `Home.md`, completar la tabla de equipo, eliminar archivos vacíos y enlaces muertos (`test_2..4`), y evitar el reparto rígido de trabajo por persona en Scrum.

---

## 2. Revisiones Recibidas (Como Equipo Revisado — `Revisados`)

En este apartado se recopilan las actas de las **Revisiones Técnicas Formales (RTF)** que otros grupos realizan sobre nuestro proyecto **MotorFlow** ([`Alvaro1331/Proyecto-IS1`](https://github.com/Alvaro1331/Proyecto-IS1)), junto con el dictamen y los compromisos de mejora derivados.

> **Estado actual:** Las dos sesiones de revisión recibidas ya se han realizado, pero **falta recibir sus actas**. La carpeta [`Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados) en *Code* está creada y lista (actualmente solo contiene `.gitkeep`); en cuanto recibamos ambas actas y se suban al repositorio, se incorporarán aquí sus enlaces directos.

### Tabla Resumen de Actas Recibidas

| Sesión | Equipo Revisor | Fecha | Dictamen | Documento PDF |
| :---: | :--- | :---: | :--- | :--- |
| **RTF Recibida #1** | *Pendiente de incorporar* | *Pendiente* | *Pendiente* | *Pendiente de subida en [`Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados)* |
| **RTF Recibida #2** | *Pendiente de incorporar* | *Pendiente* | *Pendiente* | *Pendiente de subida en [`Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados)* |
