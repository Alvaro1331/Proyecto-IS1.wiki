# ¡Bienvenido a la Wiki de MotorFlow (Software de Gestión de un Taller Mecánico)!

En esta wiki documentamos todo el proceso de desarrollo de **MotorFlow**, la información técnica y metodológica del proyecto (preparada para las **Revisiones Técnicas Formales — RRTTFF**) y una guía detallada sobre el funcionamiento real del software según cada rol.

**Aplicación web desplegada en vivo (Microsoft Azure):** **[https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net](https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net)**

**Repositorio principal en GitHub:** **[Alvaro1331/Proyecto-IS1](https://github.com/Alvaro1331/Proyecto-IS1)**

**Equipo de desarrollo:** 
| Nombre | Usuario | Rol |
| :--- | :--- | :--- |
| Marta Barbero Fuentes | [`@martabarfue`](https://github.com/martabarfue) | Desarrolladora |
| Nicolás Rodríguez Torrevejano | [`@nicrod01`](https://github.com/nicrod01) | Desarrollador |
| Marcos Arévalo Garrido | [`@marcarev`](https://github.com/marcarev) | Scrum Master y desarrollador |
| Marcos Martín Clemente | [`@marcosmart-1`](https://github.com/marcosmart-1) | Desarrollador |
| Álvaro Sánchez Camacho | [`@Alvaro1331`](https://github.com/Alvaro1331) | Desarrollador |

## Índice de la información recogida en Home

- [Proceso de Desarrollo](#1-proceso-de-desarrollo-seguimiento-por-sprints)
- [Índice de HUs](#2-índice-rápido-de-historias-de-usuario-46-hu-ejecutables-en-done--2-épicas-divididas)
- [Funcionamiento del Software](#3-funcionamiento-del-software-motorflow)
  - [Descripción General y Flujo de Trabajo](#descripción-general-y-flujo-de-trabajo)
  - [Vistas y Funcionalidades según Rol](#vistas-y-funcionalidades-según-rol)
- [Arquitectura Tecnológica y Cuentas de Prueba](#4-arquitectura-tecnológica-y-cuentas-de-prueba)
  - [Tecnologías empleadas](#tecnologías-empleadas)
  - [Cuentas de Demostración para Pruebas](#cuentas-de-demostración-para-pruebas)


---

## 1. Proceso de Desarrollo (Seguimiento por Sprints)

A lo largo de los seis sprints de 2 semanas hemos ido documentando la planificación (*Sprint Planning*), el seguimiento del trabajo y métricas de velocidad (en tardes efectivas de ~3–4 h), las revisiones (*Sprint Review*) y las retrospectivas (*Sprint Retrospective*) aplicando la metodología Scrum:

* **[Sprint 1](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-1)** — Concepción del producto en red, Backlog inicial y entorno GitHub.
* **[Sprint 2](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-2)** — Primer incremento funcional (16 HU cerradas: acceso por roles, ciclo de vehículos/reparaciones e inventario).
* **[Sprint 3](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-3)** — Migración a MySQL, calendario de citas, presupuestos, facturas, tesorería e incidencias (9 HU cerradas).
* **[Sprint 4](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-4)** — Notificaciones (`HU #3`), suite inicial TDD/RBAC, rediseño azul con modo claro/oscuro y despliegue en Microsoft Azure.
* **[Sprint 5](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-5)** — Operativa avanzada, CRUDs, seguridad BCrypt/tokens (`HU #64, #65, #66`), 84 pruebas unitarias y celebración de las 4 RRTTFF (15 HU cerradas).
* **[Sprint 6](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-6)** — Cierre del proyecto (+5 HU `#71`–`#75` hasta completar 46/46 HU en `Done`, limpieza del repositorio, refuerzo RBAC, 142 pruebas [86 unitarias, 32 caja negra y 24 caja blanca], subsanación de acuerdos RRTTFF, documentación, Memoria Final y Release definitiva).

## 2. Índice Rápido de Historias de Usuario (46 HU Ejecutables en `Done` + 2 Épicas Divididas)

| ID | Título | Rol Principal | Prioridad | Tamaño | Estado | Issue |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **HU #2** | Vista y consulta de seguimiento del cliente *(Hija de Épica #14 · unifica #30)* | Cliente | **ALTA** | GRANDE | **Done** | [#2](https://github.com/Alvaro1331/Proyecto-IS1/issues/2) |
| **HU #3** | Notificaciones a clientes | Cliente | **MEDIA** | MEDIA | **Done** | [#3](https://github.com/Alvaro1331/Proyecto-IS1/issues/3) |
| **HU #4** | Inicio de sesión de clientes *(Hija de Épica #36)* | Cliente | **ALTA** | GRANDE | **Done** | [#4](https://github.com/Alvaro1331/Proyecto-IS1/issues/4) |
| **HU #5** | Registro de vehículos | Recepcionista | **ALTA** | MEDIA | **Done** | [#5](https://github.com/Alvaro1331/Proyecto-IS1/issues/5) |
| **HU #6** | Informe de los vehículos | Recepcionista | **ALTA** | PEQUEÑO | **Done** | [#6](https://github.com/Alvaro1331/Proyecto-IS1/issues/6) |
| **HU #7** | Ordenación de prioridad de vehículos según categorías | Administrador | **BAJA** | PEQUEÑO | **Done** | [#7](https://github.com/Alvaro1331/Proyecto-IS1/issues/7) |
| **HU #8** | Registro cronológico | Mecánico Jefe | **MEDIA** | PEQUEÑO | **Done** | [#8](https://github.com/Alvaro1331/Proyecto-IS1/issues/8) |
| **HU #9** | Informar cuando se termina una fase de reparación | Mecánico | **MEDIA** | PEQUEÑO | **Done** | [#9](https://github.com/Alvaro1331/Proyecto-IS1/issues/9) |
| **HU #10** | Orden según estado de reparación | Mecánico Jefe | **MEDIA** | PEQUEÑO | **Done** | [#10](https://github.com/Alvaro1331/Proyecto-IS1/issues/10) |
| **HU #12** | Visualizar gasto de piezas diario | Mecánico Jefe | **MEDIA** | PEQUEÑO | **Done** | [#12](https://github.com/Alvaro1331/Proyecto-IS1/issues/12) |
| **HU #13** | Registro de clientes | Recepcionista | **ALTA** | MEDIA | **Done** | [#13](https://github.com/Alvaro1331/Proyecto-IS1/issues/13) |
| **HU #14** | Actualizaciones en tiempo real *(Épica)* | Sistema (Épica) | — *(Épica)* | — *(Épica)* | **Dividida (#29, #2)** | [#14](https://github.com/Alvaro1331/Proyecto-IS1/issues/14) |
| **HU #15** | Acceder a datos de clientes | Recepcionista | **MEDIA** | MEDIA | **Done** | [#15](https://github.com/Alvaro1331/Proyecto-IS1/issues/15) |
| **HU #16** | Elaboración de presupuestos | Administrador | **MEDIA** | MEDIA | **Done** | [#16](https://github.com/Alvaro1331/Proyecto-IS1/issues/16) |
| **HU #17** | Aceptar o rechazar presupuestos | Cliente | **BAJA** | PEQUEÑO | **Done** | [#17](https://github.com/Alvaro1331/Proyecto-IS1/issues/17) |
| **HU #18** | Añadir pruebas gráficas | Mecánico | **BAJA** | MEDIA | **Done** | [#18](https://github.com/Alvaro1331/Proyecto-IS1/issues/18) |
| **HU #19** | Tiempo invertido en mano de obra | Mecánico | **MEDIA** | MEDIA | **Done** | [#19](https://github.com/Alvaro1331/Proyecto-IS1/issues/19) |
| **HU #20** | Supervisión del trabajo de los mecánicos | Administrador | **MEDIA** | MEDIA | **Done** | [#20](https://github.com/Alvaro1331/Proyecto-IS1/issues/20) |
| **HU #21** | Historial de reparaciones para mecánicos | Mecánico | **MEDIA** | MEDIA | **Done** | [#21](https://github.com/Alvaro1331/Proyecto-IS1/issues/21) |
| **HU #22** | Historial de reparaciones para clientes | Cliente | **MEDIA** | MEDIA | **Done** | [#22](https://github.com/Alvaro1331/Proyecto-IS1/issues/22) |
| **HU #23** | Solicitudes de cita | Cliente | **MEDIA** | MEDIA | **Done** | [#23](https://github.com/Alvaro1331/Proyecto-IS1/issues/23) |
| **HU #24** | Calendario organizado | Recepcionista | **MEDIA** | MEDIA | **Done** | [#24](https://github.com/Alvaro1331/Proyecto-IS1/issues/24) |
| **HU #25** | Generar facturas | Recepcionista | **BAJA** | MEDIA | **Done** | [#25](https://github.com/Alvaro1331/Proyecto-IS1/issues/25) |
| **HU #26** | Terminar y archivar | Recepcionista | **MEDIA** | PEQUEÑO | **Done** | [#26](https://github.com/Alvaro1331/Proyecto-IS1/issues/26) |
| **HU #27** | Alertas por stock bajo | Administrador | **BAJA** | PEQUEÑO | **Done** | [#27](https://github.com/Alvaro1331/Proyecto-IS1/issues/27) |
| **HU #29** | Registro de datos y actividad *(Hija de Épica #14)* | Personal del Taller | **ALTA** | GRANDE | **Done** | [#29](https://github.com/Alvaro1331/Proyecto-IS1/issues/29) |
| **HU #30** | Muestra de datos y actividad *(Absorbida en HU #2 tras RTF)* | Cliente | — | — | **Unificada en #2** | [#30](https://github.com/Alvaro1331/Proyecto-IS1/issues/30) |
| **HU #32** | Registro de piezas | Mecánico / Admin | **MEDIA** | MEDIA | **Done** | [#32](https://github.com/Alvaro1331/Proyecto-IS1/issues/32) |
| **HU #34** | Informar de piezas utilizadas | Mecánico | **MEDIA** | MEDIA | **Done** | [#34](https://github.com/Alvaro1331/Proyecto-IS1/issues/34) |
| **HU #35** | Asignación de mecánicos | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#35](https://github.com/Alvaro1331/Proyecto-IS1/issues/35) |
| **HU #36** | Log-In *(Épica)* | Sistema (Épica) | — *(Épica)* | — *(Épica)* | **Dividida (#4, #68-#70)** | [#36](https://github.com/Alvaro1331/Proyecto-IS1/issues/36) |
| **HU #68** | Inicio de sesión de administrador *(Hija de Épica #36)* | Administrador | **ALTA** | PEQUEÑO | **Done** | [#68](https://github.com/Alvaro1331/Proyecto-IS1/issues/68) |
| **HU #69** | Inicio de sesión de recepcionista *(Hija de Épica #36)* | Recepcionista | **ALTA** | PEQUEÑO | **Done** | [#69](https://github.com/Alvaro1331/Proyecto-IS1/issues/69) |
| **HU #70** | Inicio de sesión de mecánico *(Hija de Épica #36)* | Mecánico | **ALTA** | PEQUEÑO | **Done** | [#70](https://github.com/Alvaro1331/Proyecto-IS1/issues/70) |
| **HU #58** | Recepción de un vehículo con cita previa y apertura automática de orden de reparación | Recepcionista | **MEDIA** | PEQUEÑO | **Done** | [#58](https://github.com/Alvaro1331/Proyecto-IS1/issues/58) |
| **HU #59** | Edición de datos, cambio de rol y baja de empleados del taller | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#59](https://github.com/Alvaro1331/Proyecto-IS1/issues/59) |
| **HU #60** | Edición de datos comerciales y baja de materiales en el inventario del almacén | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#60](https://github.com/Alvaro1331/Proyecto-IS1/issues/60) |
| **HU #61** | Edición de datos y baja de fichas de clientes y vehículos registrados | Recepcionista | **MEDIA** | MEDIA | **Done** | [#61](https://github.com/Alvaro1331/Proyecto-IS1/issues/61) |
| **HU #62** | Cancelación de reparación tras rechazo de presupuesto y retirada del vehículo | Cliente / Recepcionista | **ALTA** | MEDIA | **Done** | [#62](https://github.com/Alvaro1331/Proyecto-IS1/issues/62) |
| **HU #63** | Gestión presencial o telefónica de presupuestos para clientes sin cuenta | Recepcionista / Admin | **ALTA** | PEQUEÑO | **Done** | [#63](https://github.com/Alvaro1331/Proyecto-IS1/issues/63) |
| **HU #64** | Seguridad en contraseñas | Todos los Roles | **ALTA** | MEDIA | **Done** | [#64](https://github.com/Alvaro1331/Proyecto-IS1/issues/64) |
| **HU #65** | Autenticación y control de accesos en el servidor | Todos los Roles | **ALTA** | GRANDE | **Done** | [#65](https://github.com/Alvaro1331/Proyecto-IS1/issues/65) |
| **HU #66** | Almacenamiento permanente de fotos de incidencias en despliegue | Mecánico / Recepcionista | **MEDIA** | MEDIA | **Done** | [#66](https://github.com/Alvaro1331/Proyecto-IS1/issues/66) |
| **HU #67** | Edición del perfil personal, contraseña y datos fiscales desde el área de cliente | Cliente | **MEDIA** | PEQUEÑO | **Done** | [#67](https://github.com/Alvaro1331/Proyecto-IS1/issues/67) |
| **HU #71** | Configuración de calendario de apertura, festivos y cierres del taller | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#71](https://github.com/Alvaro1331/Proyecto-IS1/issues/71) |
| **HU #72** | Selector de tema claro y oscuro en la interfaz web | Todos los Roles | **BAJA** | PEQUEÑO | **Done** | [#72](https://github.com/Alvaro1331/Proyecto-IS1/issues/72) |
| **HU #73** | Configuración económica global del taller | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#73](https://github.com/Alvaro1331/Proyecto-IS1/issues/73) |
| **HU #74** | Control de tesorería, historial de movimientos y reversión de gastos | Administrador | **MEDIA** | MEDIA | **Done** | [#74](https://github.com/Alvaro1331/Proyecto-IS1/issues/74) |
| **HU #75** | Buscador de historial de precios de reparaciones similares | Recepcionista / Admin | **BAJA** | PEQUEÑO | **Done** | [#75](https://github.com/Alvaro1331/Proyecto-IS1/issues/75) |
---
## 3. Funcionamiento del Software (MotorFlow)

### Descripción General y Flujo de Trabajo
**MotorFlow** tiene como objetivo digitalizar y automatizar la gestión diaria de un taller mecánico y facilitar la comunicación transparente entre el taller y sus clientes. Para proteger la privacidad y separar responsabilidades, la aplicación adapta su interfaz y permisos (**control de acceso basado en roles — RBAC**) según el perfil del usuario, organizando además cada reparación bajo dos pilares:

1. **Privacidad por Código Localizador:** Cada vez que un vehículo entra al taller, el sistema genera automáticamente un código alfanumérico único de 8 caracteres (por ejemplo, `Y6NDCVRP`), evitando exponer matrículas o datos de otros clientes.
2. **Ciclo de Vida Estricto de la Reparación:** Ninguna orden puede saltarse fases ni retroceder de forma incoherente. El flujo principal sigue los estados:
   `PENDIENTE` ➔ `EN_PROCESO` ➔ `FINALIZADA` *(el mecánico concluye el arreglo)* ➔ `CONFIRMADA` *(el administrador valida la calidad)* ➔ `ENTREGADA` *(se emite factura y el cliente retira el vehículo)*, contemplando además el estado `CANCELADA` cuando el cliente rechaza el presupuesto y retira su coche sin reparar.

### Vistas y Funcionalidades según el Rol

**1. Vista como cliente (con o sin cuenta web):**
* **Consulta rápida sin iniciar sesión (`consulta-estado.html`):** Cualquier cliente puede introducir el código localizador de 8 caracteres de su resguardo para consultar al instante el estado actual de su vehículo, el diagnóstico, los días estimados y las fotografías de incidencias sin necesidad de crear cuenta.
* **Solicitud de cita previa (`cita-previa.html` y panel del cliente):** Permite reservar día y franja horaria en un calendario inteligente que controla el aforo real del taller (máximo 8 vehículos diarios y 2 por hora) y bloquea automáticamente los días cerrados según el calendario configurado del taller (días semanales no laborables, festivos nacionales si aplica o cierres puntuales), funcionando tanto para usuarios registrados como para clientes sin sesión (indicando un correo de contacto).
* **Panel privado del cliente (`dashboard-cliente.html`):** Al registrarse o iniciar sesión (con auto-vinculación automática de las reparaciones asociadas a su teléfono y recuperación de contraseña mediante código de 6 dígitos), el cliente dispone de:
  * Seguimiento en tiempo real con línea temporal interactiva y galería de pruebas gráficas subidas por el mecánico.
  * Consulta del **presupuesto desglosado** (piezas y mano de obra) con opción de **aceptarlo o rechazarlo online** confirmando con su contraseña, o **cancelar la reparación** tras haber rechazado el presupuesto.
  * Bandeja de **notificaciones automáticas** (avisos en la web y envío de correo electrónico en cada cambio relevante de estado o cita).
  * Consulta del **historial de reparaciones concluidas** y visualización/descarga de sus **facturas detalladas en PDF** (con desglose de materiales, horas reales, margen e IVA del 21%).

**2. Vista como recepcionista (`dashboard-recepcionista.html`):**
* **Gestión de clientes y vehículos:** Alta y consulta de fichas de clientes (con o sin cuenta web) y registro de vehículos asociados con validación de matrícula única y año de fabricación.
* **Calendario organizado de citas previas:** Visualización mensual y diaria de las solicitudes de cita, permitiendo confirmarlas, rechazarlas/cancelarlas (con envío automático de aviso por correo al cliente) o marcarlas como recepcionadas.
* **Apertura y gestión de órdenes de reparación:** Creación de nuevas reparaciones indicando el vehículo, la descripción de la avería, una estimación económica orientativa y los días previstos de trabajo, generando al instante el código localizador para el cliente.
* **Gestión presencial o telefónica de presupuestos:** Permite marcar un presupuesto pendiente como aceptado o rechazado en nombre de aquellos clientes presenciales que no disponen de cuenta web, dejando constancia del empleado y del canal utilizado.
* **Facturación, entrega y archivo:** Emisión y consulta de facturas una vez confirmada la reparación por el administrador, formalización de la entrega del vehículo (`ENTREGADA`) y paso automático al archivo histórico.

**3. Vista como mecánico jefe / administrador (`dashboard-admin.html`):**
* **Registro cronológico de espera (`HU #8`):** Panel específico que muestra todos los vehículos en estado `PENDIENTE` ordenados desde el que lleva más tiempo esperando en el taller hasta el más reciente, con su fecha/hora exacta de entrada y tiempo de estancia acumulado, retirándolos automáticamente de la cola en cuanto pasan a `EN_PROCESO`.
* **Ordenación dinámica de prioridad por categorías (`HU #7`):** Permite reordenar en tiempo real las reparaciones del taller según el **orden de llegada**, el **tiempo estimado de reparación** o el **volumen de piezas utilizadas**, facilitando la toma de decisiones sin perder los filtros activos.
* **Asignación de mecánicos y elaboración de presupuestos:** Designación del mecánico responsable de cada orden, redacción de presupuestos formales con líneas de piezas y mano de obra, y **confirmación final de calidad** (`CONFIRMADA`) de las reparaciones terminadas por los mecánicos.
* **Supervisión del trabajo de los mecánicos (`HU #20`):** Pestaña exclusiva para el administrador (protegida por RBAC) que muestra el tiempo total invertido en mano de obra por cada mecánico, con filtros por operario y período (`Hoy`, `Esta semana`, `Este mes`, `Todo el historial`) y desglose detallado de horas, minutos y estado por vehículo.
* **Inventario de piezas, alertas y tesorería:** Alta de materiales y ajuste de stock con **alertas visuales automáticas por stock bajo**, visualización del **gasto diario de piezas**, configuración del margen comercial (15% por defecto) y precio por hora (35 €/h por defecto), y balance de ingresos y gastos de la caja del taller.
* **Gestión de personal:** Alta y listado de empleados del taller con asignación de rol (`ADMIN`, `RECEPCIONISTA`, `MECANICO`).

**4. Vista como mecánico (`dashboard-mecanico.html`):**
* **Órdenes de trabajo organizadas por estado:** Cada mecánico visualiza las reparaciones que tiene asignadas, clasificadas según su fase actual para priorizar su jornada.
* **Temporizador interactivo de mano de obra (`HU #19`):** Cronómetro en vivo persistente en servidor con controles para **Iniciar**, **Pausar** y **Terminar** (con modal de confirmación), que acumula automáticamente el tiempo real trabajado, sobrevive a recargas de página e impide que un mismo mecánico tenga dos cronómetros en marcha simultáneamente.
* **Consumo de piezas del almacén:** Registro de los repuestos utilizados en cada reparación (habilitado únicamente cuando el presupuesto ha sido `ACEPTADO`), descontando las unidades automáticamente del stock del almacén.
* **Reporte de fases, incidencias y pruebas gráficas:** Actualización del avance de la reparación (`EN_PROCESO` ➔ `FINALIZADA`) y registro de incidencias técnicas acompañadas de notas y **fotografías** visibles por la administración y el cliente.
* **Historial técnico de reparaciones del vehículo (`HU #21`):** Desplegable integrado en cada orden de trabajo que permite al mecánico consultar en **modo solo lectura** todas las reparaciones anteriores concluidas de ese mismo vehículo (ordenadas de más reciente a más antigua, con su diagnóstico, piezas empleadas, horas e incidencias) para facilitar el diagnóstico de averías recurrentes.

---

## 4. Arquitectura Tecnológica y Cuentas de Prueba

### Tecnologías empleadas
* **Backend:** Java 17 (LTS) con **Spring Boot 3** (Spring Web, Spring Data JPA, Jakarta Validation).
* **Base de Datos:** **MySQL 8** (`tallerdb`) en producción/desarrollo local y **Azure Database for MySQL** en el entorno desplegado (con soporte H2 en memoria para pruebas rápidas).
* **Frontend:** **HTML5, CSS3 y JavaScript nativo (Vanilla JS)** con color principal azul y soporte de tema claro y oscuro, servido estáticamente por Spring Boot e integrado mediante API REST JSON.
* **Calidad y Pruebas:** **JUnit 5 + Mockito + Spring MockMvc + JaCoCo** (**142 pruebas automatizadas**: 86 pruebas unitarias y de seguridad RBAC/BCrypt/tokens + 32 pruebas funcionales de caja negra + 24 pruebas estructurales de caja blanca).
* **Control de Versiones y Despliegue:** **Git + GitHub** y despliegue continuo (**CI/CD con GitHub Actions**) hacia **Microsoft Azure App Service**.

### Cuentas de Demostración para Pruebas
Para explorar cualquiera de las vistas de **MotorFlow** (tanto en local como en el enlace de Azure), están precargadas las siguientes credenciales en `DatosPrueba.java`:

| Rol en el Taller | Correo Electrónico | Contraseña | Panel / Vista que Abre |
| :--- | :--- | :--- | :--- |
| **Administrador (Mecánico Jefe)** | `admin@taller.com` | `admin123` | `dashboard-admin.html` — Control total, cola cronológica, prioridad, supervisión, almacén y caja |
| **Recepcionista** | `laura@taller.com` | `laura123` | `dashboard-recepcionista.html` — Clientes, vehículos, calendario de citas, órdenes y facturación |
| **Mecánico** | `pedro@taller.com` | `pedro123` | `dashboard-mecanico.html` — Órdenes asignadas, cronómetro de mano de obra, piezas, fotos e historial |
| **Cliente** | `juan@email.com` | `juan123` | `dashboard-cliente.html` — Seguimiento en tiempo real, presupuestos, citas, facturas y avisos |
