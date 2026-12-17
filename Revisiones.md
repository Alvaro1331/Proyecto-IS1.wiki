Esta es la página recopilatoria oficial de las **Revisiones Técnicas Formales (RRTTFF)** realizadas y recibidas por el equipo de **MotorFlow** en la asignatura *Ingeniería del Software I (UCM)*, diferenciando entre las actas elaboradas como **equipo revisor** (*Revisiones hechas*) y las actas recibidas como **equipo revisado** (*Revisiones recibidas*).

> ### 📂 Carpetas de Actas en el Repositorio (`Code`)
> - **[📂 Ver carpeta general `Revisiones/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones)**
> - **[📂 Revisiones hechas — `Revisiones/Revisadores/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisadores)**
>   - **[📋 Rúbrica y Wishlist de Revisión Técnica de Repositorio GitHub](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisadores/R%C3%BAbrica%20y%20Wishlist%20de%20Revisi%C3%B3n%20T%C3%A9cnica%20de%20Repositorio%20GitHub.pdf)**
> - **[📂 Revisiones recibidas — `Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados)**

---

## Resumen General de Revisiones

| Tipo de Revisión | Rol de Nuestro Equipo | Carpeta en `Code` | Estado Actual | Actas PDF Disponibles |
| :--- | :--- | :--- | :---: | :---: |
| **Revisiones hechas** | Equipo revisor (`Revisadores`) | [`Revisiones/Revisadores/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisadores) | **Completadas** | **2 actas PDF** (`Better` y `RENFE`) + **1 rúbrica/plantilla PDF** |
| **Revisiones recibidas** | Equipo revisado (`Revisados`) | [`Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados) | **Completadas** | **2 PDFs** (`Equipo Sofía, Laura y Javier` y `Grupo 2 — Shelfie`) |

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

> **Estado actual:** Las dos sesiones de revisión recibidas ya se han realizado y ambas actas oficiales están incorporadas en [`Revisiones/Revisados/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Revisiones/Revisados) y resumidas a continuación.

### Tabla Resumen de Actas Recibidas

| Sesión | Equipo Revisor | Fecha | Dictamen | Documento PDF |
| :---: | :--- | :---: | :--- | :--- |
| **RTF Recibida #1** | **Equipo Sofía Puebla, Laura Ávila y Javier Monfort** | 27/11/2026 *(10:00)* | **Aceptado con cambios** *(ref.: 33 problemas — 7 graves, 24 moderados y 2 leves; `HU-01` retirado y `EM-08` excluido)* | [📄 Ver en GitHub](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisados/Acta_RTF.pdf) · [📥 Descargar desde Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Acta_RTF.pdf) |
| **RTF Recibida #2** | **Grupo 2 — Shelfie** *(Alba Rodríguez, Beatriz de Arriba y Álvaro Mota)* | 29/11/2026 *(online)* | **Aprobado con modificaciones** *(8 aceptados, 1 solución alternativa, 1 parcial)* | [📄 Ver en GitHub](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisados/Revisi%C3%B3n%20del%20grupo%202.pdf) · [📥 Descargar desde Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Revision_del_grupo_2.pdf) |

---

### 2.1. Acta de RTF Recibida — Equipo Sofía Puebla, Laura Ávila y Javier Monfort

> **Documentos PDF:**
> - **[📄 Ver PDF en GitHub (`Acta_RTF.pdf`)](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisados/Acta_RTF.pdf)**
> - **[🔗 Abrir PDF directo (`raw`) desde el repositorio](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Revisiones/Revisados/Acta_RTF.pdf)**
> - **[📥 Descargar PDF directamente desde la Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Acta_RTF.pdf)**

* **Proyecto / Repositorio revisado:** MotorFlow — [`https://github.com/Alvaro1331/Proyecto-IS1`](https://github.com/Alvaro1331/Proyecto-IS1) *(Wiki revisada a `24/11/2026`: Historias de Usuario, Gestión de Riesgos, Estimación y Métricas, Planificación, Checklist, Pruebas Unitarias y Sprints 1 a 4; sin incluir código fuente ni tablero de GitHub Projects)*.
* **Fecha y hora de la sesión:** 27/11/2026 · 10:00 am.
* **Dictamen:** **Aceptado con cambios** *(informe técnico de referencia: 33 problemas — 7 graves, 24 moderados y 2 leves; en la reunión se retiró `HU-01` por error de revisión y se excluyó `EM-08` por pertenecer al código)*.
* **Equipo revisor:** Sofía Puebla, Laura Ávila y Javier Monfort.
* **Equipo revisado (Grupo Taller — MotorFlow):** Marta Barbero Fuentes, Marcos Arévalo Garrido, Nicolás Rodríguez Torrevejano, Marcos Martín Clemente y Álvaro Sánchez Camacho.
* **Aspectos positivos detectados:**
  * **Aplicación funcional y desplegada:** Subida y operativa en Azure, con 58 pruebas unitarias pasando en la fecha de corte.
  * **Historias de usuario bien trabajadas:** Justificación INVEST en cada historia y 201 criterios de aceptación en total, redactados casi todos en formato *«Si…, entonces…»*.
  * **Plan de riesgos completo:** 34 riesgos valorados mediante probabilidad × consecuencia, con planes de reducción, supervisión y gestión para los más relevantes.
  * **Retrospectivas sinceras:** Reconocimiento explícito de fallos propios (planificación del Sprint 4, TDD, uso de Git) y mejora progresiva de un sprint a otro.
* **Problemas comentados y respuesta / acuerdos alcanzados:**
  * **`HU-01` (*Estado de las historias contradictorio*):** Tras revisarlo conjuntamente en la sesión, se comprobó que el estado era correcto y el punto quedó retirado.
  * **`HU-03` (*Contadores distintos entre HU y Checklist; épica #14 contada como Done*):** Se explicó la falta de la épica `HU #14` en el Checklist y se acordó incorporarla cuadrando los totales (historias, estados, prioridades y tamaños) dejando claro que las épicas no cuentan como historias `Done`.
  * **`HU-11` (*Historias duplicadas en el Product Backlog*):** Se acordó unificar o retirar una entre `HU #2` y `HU #30` (actualizando Product Backlog, Checklist y Sprint 2), y explicar en la Wiki la diferencia entre `HU #4` y `HU #36` tras validar que cubren contextos distintos.
  * **`RG-01` (*Riesgo de seguridad infravalorado*):** Se acordó incluir e implementar la `HU #65` (control de acceso en el servidor) en el sprint actual con responsable y fecha, revalorar `R24` teniendo en cuenta que la aplicación ya está desplegada en Azure y añadir un riesgo sobre los datos personales almacenados en la nube.
  * **`EM-01` (*Sin estimación en horas o puntos ni velocidad*):** Se aclaró que los «días» indicados equivalen a tardes de trabajo y se acordó reflejar en la escala de tallas su equivalencia aproximada en horas, además de registrar en cada sprint lo planificado frente al coste real para calcular la velocidad.
  * **`EM-08` (*Pruebas de RBAC sobre servicios simulados sin tests de integración*):** Excluido de la sesión al tratarse de aspectos de código fuente fuera del alcance de la revisión.
  * **`PL-01` y `PL-07` (*Sprint 4 sin Sprint Backlog trazable, carga del Sprint 2 y cadencia*):** Se acordó rehacer el plan del Sprint 4 con un Sprint Backlog que enlace historias e issues y un objetivo medible, revisar la carga del Sprint 2 con la nueva unidad de estimación y homogeneizar la duración de los sprints.
* **Tabla de compromisos de mejora acordados y acciones correctivas ejecutadas:**

| Área | Compromiso acordado | Estado / Acción correctiva aplicada |
| :--- | :--- | :--- |
| **Historias de Usuario** | Unificar las `HU #2` y `#30` en una sola (o retirar una) actualizando Product Backlog, Checklist y Sprint 2, y explicar en la Wiki la diferencia entre `#4` y `#36`. | **Completado** — `HU #30` queda absorbida dentro de `HU #2` (*Vista y consulta de seguimiento del cliente*) en `DOCUMENTO_HISTORIAS_DE_USUARIO.html/.pdf`, `Historias-de-Usuario`, `Home`, `Checklist` y `Sprint-2`; explicada la diferencia entre la Épica paraguas `#36` y la historia específica de cliente `#4`. |
| **Identificadores y contadores** | Añadir la épica `#14` al Checklist y cuadrar los totales (historias, estados, prioridades y tamaños) con la página de Historias de Usuario, sin contar la épica como historia `Done`. | **Completado** — Las Épicas `#14` y `#36` figuran como `Dividida en HUs` sin sumar en `Done`; contadores unificados al 100 % en **41 HU ejecutables en `Done`** al cierre del Sprint 5 (`13 Alta · 23 Media · 5 Baja` y `4 Grande · 19 Media · 18 Pequeño`), ampliados en el Sprint 6 hasta **46 HU ejecutables en `Done`** (`13 Alta · 26 Media · 7 Baja` y `4 Grande · 20 Media · 22 Pequeño`, incorporando `HU #71`–`#75`). |
| **Gestión de riesgos** | Incorporar la `HU #65` en el sprint con responsable y fecha, revalorar `R24` considerando el despliegue en Azure y añadir un riesgo sobre datos personales en la nube. | **Completado** — `HU #65` implementada y probada en el Sprint 5; `R24` revalorado a `Alta (12)` en relevantes tras la RTF (y mitigado posteriormente a `Media (8)` al implantar BCrypt y `@RequiereRol`) y añadido `R47` (*Exposición de datos personales y fiscales en Azure MySQL*, `Alta [12]`) en Excel, Word, PDF y Wiki. |
| **Estimación y métricas** | Indicar en la escala de tallas que un «día» equivale a una tarde de trabajo y su equivalencia aproximada en horas, y registrar lo planificado frente al coste real por sprint para calcular la velocidad. | **Completado** — Escala definida en tardes efectivas (`1 tarde ≈ 3–4 h`: Pequeño ~1 tarde, Medio 2–3 tardes, Grande 4–5 tardes [12–18 h máx.]) y añadidas tablas de *Planificado vs. Coste Real y Velocidad* en `Sprint-1` a `Sprint-6`. |
| **Planificación** | Rehacer el plan del Sprint 4 con un Sprint Backlog enlazado a historias e issues y un objetivo medible, revisar la carga del Sprint 2 con la nueva unidad y mantener igual duración para todos los sprints. | **Completado** — `Sprint-4` reconstruido con *Sprint Goal* medible y tabla de *Sprint Backlog* enlazada a Issues/código; carga de `Sprint-2` verificada en tardes-persona (33 tardes entre 5 miembros en 2 semanas) y cadencia homogénea de 2 semanas en los 6 sprints. |

* **Conformidad:** Acta validada por ambos equipos (equipo revisado Grupo Taller y equipo revisor) a `27/11/2026`.

---

### 2.2. Acta de RTF Recibida — Grupo 2 (Shelfie)

> **Documentos PDF:**
> - **[📄 Ver PDF en GitHub (`Revisión del grupo 2.pdf`)](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Revisiones/Revisados/Revisi%C3%B3n%20del%20grupo%202.pdf)**
> - **[🔗 Abrir PDF directo (`raw`) desde el repositorio](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Revisiones/Revisados/Revisi%C3%B3n%20del%20grupo%202.pdf)**
> - **[📥 Descargar PDF directamente desde la Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Revision_del_grupo_2.pdf)**

* **Proyecto / Repositorio revisado:** MotorFlow (Grupo Taller) — [`https://github.com/Alvaro1331/Proyecto-IS1`](https://github.com/Alvaro1331/Proyecto-IS1) *(historias de usuario y gestión de riesgos)*.
* **Fecha y modalidad de la sesión:** 29/11/2026 · modalidad online.
* **Dictamen:** **Aprobado con modificaciones** *(8 puntos aceptados, 1 solución alternativa aceptada y 1 acuerdo parcial)*.
* **Equipo revisor (Grupo 2 — Shelfie):** Alba Rodríguez de Frutos, Beatriz de Arriba Jaro y Álvaro Mota Martín.
* **Equipo revisado (Grupo Taller — MotorFlow):** Marta Barbero Fuentes, Nicolás Rodríguez Torrevejano, Marcos Arévalo Garrido, Marcos Martín Clemente y Álvaro Sánchez Camacho.
* **Objeto de la reunión:** Presentar la revisión del repositorio (historias de usuario y gestión de riesgos) y acordar qué cambios se aceptan, cuáles se adaptan y cuáles no.
* **Resumen del acta y acuerdos alcanzados:**
  * **1. Historias de usuario:**
    * **`H36`:** *Aceptado* — dividir la historia en 4 historias independientes (una por tipo de usuario), separando el inicio de sesión de lo que ve cada perfil.
    * **`H58`, `H59` y `H61` (justificación INVEST):** *Aceptado* — reescribir las justificaciones sin entrar en detalles internos del proyecto (entidades, anotaciones, archivos).
    * **`H64`, `H65` y `H66`:** *Aceptado* — reformular los enunciados desde la necesidad y valor para el usuario, trasladando los detalles técnicos (*hash con salt*, sesión segura, carpeta temporal, Azure App Service) a los criterios de aceptación.
  * **2. Gestión de riesgos:**
    * **`Riesgo 17` (*Problemas en el código de otros compañeros*):** *Aceptado* — dividirlo en 2 riesgos: (1) subir código que no funciona (prohibir subir sin comprobar que todo funciona) y (2) modificar código en local sin actualizar el repositorio (obligar a hacer `pull` antes de programar).
    * **`Riesgo 23` (*Desconocimiento de métodos de gestión*):** *Aceptado* — detallar las consecuencias concretas de no seguir los métodos Scrum.
    * **`Riesgo 27` (*Fallos en el código de la IA*) y solapamiento con `Riesgo 5`:** *Aceptado* — redefinir el riesgo 27 para cubrir los casos en que el código generado por la IA no se ajuste a lo que el equipo necesita (dejando en el riesgo 5 el código que no funciona), eliminando el solapamiento.
    * **`Riesgo 32` (*No aprovechar el potencial de las tecnologías*):** *Solución distinta (aceptada)* — se elimina al quedar ya cubierto dentro de otros riesgos existentes.
    * **Indicadores de supervisión (`Riesgos 23, 27 y 32`):** *Aceptado* — definir indicadores medibles al reformular los riesgos 23 y 27 (al eliminarse el 32, deja de aplicar).
    * **Cobertura incompleta (dependencias externas: GitHub, Azure…):** *Acuerdo parcial* — se añade a la lista inicial de riesgos a contemplar, sin gestión individual por priorización de Pareto (20/80).
    * **Contingencia del `Riesgo 14` (*presupuesto de tokens de IA*):** *Aceptado* — sustituir la rotación de cuentas por pagar las tarifas de las compañías de IA para obtener más tokens en caso de agotarlos.
* **Compromisos y trazabilidad de cierre:** Todos los acuerdos firmados se han ejecutado en el repositorio y en la Wiki:
  * **Historias de Usuario:** `HU #36` dividida en `#68, #69, #70 y #4`; justificaciones INVEST de `#58–#61, #64, #67–#70` y `#3` redactadas sin referencias internas a clases/archivos; enunciados de `#64, #65 y #66` enfocados al valor del usuario con detalles técnicos trasladados a criterios de aceptación (tanto en HTML/PDF como en Wiki).
  * **Gestión de Riesgos:** Desglose efectivo entre `R17` (subir código defectuoso sin probar, 12 ptos) y `R3` (modificar en local sin `git pull` previo, 15 ptos); consecuencias de Scrum detalladas en `R23` (12 ptos); separación sin solapamiento entre `R5` y `R27` eliminando referencias ficticias a *Pull Requests*; eliminación completa de `R32` en Excel, Word, PDF y Wiki; indicadores cuantitativos y medibles de supervisión en todos los riesgos relevantes; `R41` añadido para dependencias externas; contingencia de tarifas de pago en `R14`; y unificación de `R6` como `Alta (12)` según la rúbrica.
