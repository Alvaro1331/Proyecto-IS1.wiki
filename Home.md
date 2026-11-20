# ¡Bienvenido a la Wiki de MotorFlow (Software de Gestión de un Taller Mecánico)!

En esta wiki documentamos todo el proceso de desarrollo de **MotorFlow**, la información técnica y metodológica del proyecto (preparada para las **Revisiones Técnicas Formales — RRTTFF**) y una guía detallada sobre el funcionamiento real del software según cada rol.

* 🌐 **Aplicación web desplegada en vivo (Microsoft Azure):** **[https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net](https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net)**
* 📂 **Repositorio principal en GitHub:** **[Alvaro1331/Proyecto-IS1](https://github.com/Alvaro1331/Proyecto-IS1)**
* 👥 **Equipo de desarrollo:** Marta Barbero Fuentes · Nicolás Rodríguez Torrevejano · Marcos Arévalo Garrido · Marcos Martín Clemente · Álvaro Sánchez Camacho

---

## 1. Proceso de Desarrollo (Seguimiento por Sprints)

A lo largo de los distintos sprints hemos ido documentando la planificación (*Sprint Planning*), el seguimiento del trabajo, las revisiones (*Sprint Review*) y las retrospectivas (*Sprint Retrospective*) aplicando la metodología Scrum:

* #### [Sprint 1](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-1) — Toma de contacto, definición inicial de historias de usuario y arranque de la arquitectura base.
* #### [Sprint 2](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-2) — Desarrollo del núcleo del taller (clientes, vehículos, reparaciones, almacén y vistas principales por rol).
* #### [Sprint 3](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-3) — Migración a base de datos persistente MySQL (`tallerdb`), presupuestos desglosados, facturación, citas previas e incidencias con fotos.
* #### [Sprint 4](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-4) — Aplicación de TDD con la suite de pruebas unitarias y de seguridad, notificaciones por correo, rediseño de interfaz (modo claro/oscuro), revisión INVEST/riesgos y despliegue en Azure.
* #### [Sprint 5](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-5) — Cierre de historias pendientes del backlog (`HU #7`, `#8`, `#19`, `#20` y `#21`), ampliación de la suite a 43 pruebas unitarias y consolidación documental para las RRTTFF.

---

## 2. Información sobre el Proyecto y Documentación para RRTTFF

En esta sección se encuentran centralizados los documentos principales de ingeniería del software y aseguramiento de la calidad del proyecto:

* #### [Historias de Usuario (Criterio INVEST, Criterios de Aceptación, Tamaño y Prioridad)](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Historias-de-Usuario)
  * Catálogo completo de las **38 Historias de Usuario** del proyecto (**33 en estado `Done`** verificadas en el código y **5 en `Sin iniciar`** para evolutivos futuros).
  * 📄 **[Abrir / Descargar PDF de Historias de Usuario (GitHub)](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Historias_de_usuario/DOCUMENTO_HISTORIAS_DE_USUARIO.pdf)** · **[Descargar PDF desde la Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/DOCUMENTO_HISTORIAS_DE_USUARIO.pdf)**
  * 📋 **[Ver Tablero del Proyecto `HISTORIAS DE USUARIO` en GitHub Projects](https://github.com/users/Alvaro1331/projects/2)**

* #### [Plan de Gestión de Riesgos](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Plan-de-Gestión-de-Riesgos)
  * Identificación y clasificación de **24 riesgos del proyecto**, priorización de los **13 riesgos más relevantes** aplicando Pareto 80/20 (línea de corte $\ge 10$ puntos) y fichas individuales de mitigación y contingencia.
  * 📂 **[Ver carpeta `Gestión_de_riesgos/` en el repositorio](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Gesti%C3%B3n_de_riesgos)**

* #### [Pruebas Unitarias y de Seguridad (JUnit 5 + Mockito)](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Pruebas-Unitarias)
  * Documentación metodológica (patrón AAA, aislamiento con Mocks y catálogo de aserciones) y desglose de las **43 pruebas unitarias automatizadas** (**43/43 superadas con 0 fallos**).
  * 📄 **[Abrir / Descargar PDF de Pruebas Unitarias](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Pruebas_unitarias/DOCUMENTO_CAMBIOS_Y_PRUEBAS.pdf)** · 📂 **[Ver carpeta `Pruebas_unitarias/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Pruebas_unitarias)**

* #### [Checklist de Calidad, Desarrollo y Revisiones Técnicas Formales (RRTTFF)](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Checklist)
  * Lista de comprobación integral para las **RRTTFF** y *Definition of Done* del proyecto, estructurada en 6 bloques: Historias de Usuario (INVEST), Arquitectura y Código, Ciberseguridad y RBAC, Pruebas Unitarias (TDD / AAA), Gestión de Riesgos y Control de Versiones / Despliegue en Azure.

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
* **Solicitud de cita previa (`cita-previa.html` y panel del cliente):** Permite reservar día y franja horaria en un calendario inteligente que controla el aforo real del taller (máximo 8 vehículos diarios y 2 por hora) y bloquea fines de semana y festivos nacionales, funcionando tanto para usuarios registrados como para clientes sin sesión (indicando un correo de contacto).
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
* **Frontend:** **HTML5, CSS3 y JavaScript nativo (Vanilla JS)** con soporte de tema claro y oscuro, servido estáticamente por Spring Boot e integrado mediante API REST JSON.
* **Calidad y Pruebas:** **JUnit 5 + Mockito** (43 pruebas unitarias y de seguridad RBAC en total aislamiento).
* **Control de Versiones y Despliegue:** **Git + GitHub** y despliegue continuo (**CI/CD con GitHub Actions**) hacia **Microsoft Azure App Service**.

### Cuentas de Demostración para Pruebas
Para explorar cualquiera de las vistas de **MotorFlow** (tanto en local como en el enlace de Azure), están precargadas las siguientes credenciales en `DatosPrueba.java`:

| Rol en el Taller | Correo Electrónico | Contraseña | Panel / Vista que Abre |
| :--- | :--- | :--- | :--- |
| **Administrador (Mecánico Jefe)** | `admin@taller.com` | `admin123` | `dashboard-admin.html` — Control total, cola cronológica, prioridad, supervisión, almacén y caja |
| **Recepcionista** | `laura@taller.com` | `laura123` | `dashboard-recepcionista.html` — Clientes, vehículos, calendario de citas, órdenes y facturación |
| **Mecánico** | `pedro@taller.com` | `pedro123` | `dashboard-mecanico.html` — Órdenes asignadas, cronómetro de mano de obra, piezas, fotos e historial |
| **Cliente** | `juan@email.com` | `juan123` | `dashboard-cliente.html` — Seguimiento en tiempo real, presupuestos, citas, facturas y avisos |
