Esta es la página oficial con la **Checklist de Desarrollo y Revisiones Técnicas Formales (RRTTFF)** de nuestro proyecto **MotorFlow**.

Su objetivo es servir tanto de **lista de comprobación interna del equipo** (*Definition of Done* y control de calidad antes de cerrar cada historia o sprint) como de **guía de auditoría estructurada para las Revisiones Técnicas Formales (RTF)** de la asignatura *Ingeniería del Software I*, garantizando que ningún requisito metodológico, técnico, de seguridad o documental quede sin verificar.

---

## Resumen Ejecutivo de Cumplimiento (Estado Actual)

| Área Auditada en las RRTTFF | Estado | Métrica / Evidencia Principal Verificada | Enlace Directo |
| :--- | :---: | :--- | :--- |
| **1. Historias de Usuario (INVEST)** | **CUMPLE** | **46 HU ejecutables en `Done`** (0 pendientes) + **2 Épicas divididas (`#14`, `#36`)** y `#30` unificada en `#2` tras RTF | [Ver HU](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Historias-de-Usuario) · [Tablero](https://github.com/users/Alvaro1331/projects/2) |
| **2. Arquitectura y Código (DoD)** | **CUMPLE** | Backend **Java 17 + Spring Boot 3**, BD **MySQL 8** y Frontend **HTML/CSS/JS** sincronizados | [Ver Repositorio](https://github.com/Alvaro1331/Proyecto-IS1) |
| **3. Seguridad y Roles (RBAC / BCrypt)** | **CUMPLE** | RBAC, tokens de sesión (`HU #65`), localizador de 8 caracteres y cifrado BCrypt (`HU #64`) verificados | [Ver Pruebas](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Pruebas-Unitarias) |
| **4. Pruebas Automatizadas (Unitarias, Caja Negra y Blanca)** | **CUMPLE** | **142/142 pruebas en verde** (86 unitarias + 32 caja negra + 24 caja blanca) con JUnit 5, Mockito, MockMvc y JaCoCo | [Ver Pruebas](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Pruebas-Unitarias) |
| **5. Plan de Gestión de Riesgos** | **CUMPLE** | **60 riesgos** identificados y **12 riesgos relevantes (20,0 % — Pareto 80/20, corte $\ge 12$)** con indicadores medibles | [Ver Riesgos](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Plan-de-Gestión-de-Riesgos) |
| **6. Seguimiento Scrum y Despliegue** | **CUMPLE** | Actas y métricas de **Sprints 1–6** (cadencia de 2 semanas), 4 RRTTFF cerradas y CI/CD en **Microsoft Azure** | [Ver Home](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Home) · [App Azure](https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net) |

---

## 1. Checklist de Historias de Usuario y Product Backlog (Criterio INVEST)

Lista de verificación aplicada a cada Historia de Usuario antes de darla por válida en el Product Backlog y durante las **RRTTFF**:

### 1.1. Estructura y Formato de Redacción
- [x] **Título claro y conciso:** Identifica de forma inequívoca la funcionalidad sin tecnicismos innecesarios.
- [x] **Enunciado estándar de 3 partes:** Todas las historias siguen la plantilla oficial *«Como **[rol concreto del taller]**, quiero **[funcionalidad o acción]**, para **[beneficio o valor de negocio]**»*.
- [x] **Identificación única:** Cada historia tiene asignado su número de *Issue* en GitHub (`HU #2` a `HU #75`, con desglose `HU #68`–`#70` + `#4` para la Épica `#36`) y está vinculada al tablero del proyecto [`HISTORIAS DE USUARIO`](https://github.com/users/Alvaro1331/projects/2).

### 1.2. Justificación Completa según el Criterio INVEST
- [x] **I — Independiente (*Independent*):** Se justifica cómo la historia puede implementarse y probarse sin bloqueos circulares con otras historias pendientes.
- [x] **N — Negociable (*Negotiable*):** El enunciado describe el *qué* y el *para qué*, dejando explícitamente documentado qué detalles de interfaz o flujo son acordables entre el equipo y el Product Owner.
- [x] **V — Valiosa (*Valuable*):** Aporta un beneficio real y directo al cliente del taller, al recepcionista, al mecánico o al administrador/mecánico jefe.
- [x] **E — Estimable (*Estimable*):** El equipo conoce el dominio y el alcance funcional afectado, pudiendo dimensionar con precisión el esfuerzo en tardes de trabajo (~3–4 h).
- [x] **S — Pequeña (*Small*):** Cada historia ejecutable cabe cómodamente dentro de un único Sprint de 2 semanas (cota máxima de 5 tardes). Cuando una historia resultó demasiado amplia (como la **Épica `HU #14` — *Actualizaciones en tiempo real***, dividida en `HU #29` y `HU #2` —que absorbe `HU #30` tras RTF—, o la **Épica `HU #36` — *Log-In***, dividida por rol en `HU #68` [Admin], `HU #69` [Recepcionista], `HU #70` [Mecánico] y `HU #4` [Cliente]), se aplicó ***Splitting*** y las Épicas quedaron fuera del cómputo de historias `Done` para evitar cualquier doble conteo.
- [x] **T — Testeable (*Testable*):** Puede comprobarse de forma objetiva tanto desde la interfaz web como mediante pruebas unitarias automatizadas en JUnit 5.

### 1.3. Criterios de Aceptación, Prioridad, Tamaño y Estado en el Tablero
- [x] **Criterios de aceptación verificables:** Redactados en formato condicional (*«Si [condición/acción], entonces [respuesta esperada del sistema]»*), cubriendo tanto el flujo principal como los casos de error o bloqueo (stock insuficiente, presupuesto no aceptado, acceso sin permisos, etc.).
- [x] **Prioridad asignada y justificada (sobre las 46 HU ejecutables):** Clasificada en **`ALTA`** (13 historias críticas para el núcleo y la seguridad), **`MEDIA`** (26 historias importantes para la operativa diaria) o **`BAJA`** (7 mejoras complementarias), con su explicación en el cuerpo de la historia.
- [x] **Tamaño asignado y justificado (1 «día» = 1 tarde efectiva de trabajo ≈ 3–4 h):** Dimensionado con cota superior explícita en **`PEQUEÑO`** (~1 tarde [3–4 h], 22 historias), **`MEDIA`** (2–3 tardes [6–10 h], 20 historias) o **`GRANDE`** (4–5 tardes [12–18 h] dentro del sprint, 4 historias: `#2, #4, #29, #65`), excluyendo del conteo las 2 Épicas `#14` y `#36` y la `#30` unificada en `#2`.
- [x] **Sincronización real del estado en GitHub Projects:** Se ha verificado cada historia frente al código fuente real del repositorio:
  - [x] **46 Historias de Usuario ejecutables en `Done` (+ 2 Épicas divididas `#14` y `#36`, que no cuentan como `Done`, y `#30` absorbida en `#2` tras RTF):** Todas las historias implementadas en `backend/` y `frontend/` y probadas.
  - [x] **0 historias en `Sin iniciar` / `Pendiente`:** Todo el catálogo actual de Historias de Usuario está completado y verificado frente al código fuente.
- [x] **Documento PDF para RRTTFF:** Catálogo completo compilado en [`Historias_de_usuario/DOCUMENTO_HISTORIAS_DE_USUARIO.pdf`](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Historias_de_usuario/DOCUMENTO_HISTORIAS_DE_USUARIO.pdf) y sincronizado con la página [Historias de Usuario](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Historias-de-Usuario) de la Wiki.

---

## 2. Checklist de Arquitectura, Código Fuente y *Definition of Done* (DoD)

Para que una Historia de Usuario pueda moverse a la columna **`Done`**, el equipo verifica que cumple todos los puntos siguientes:

### 2.1. Entorno, Compilación y Arquitectura Backend
- [x] **Estandarización en Java 17 (LTS):** El archivo `backend/pom.xml` y la configuración del proyecto emplean Java 17 sin errores de compilación cruzada entre los 5 miembros del equipo.
- [x] **Separación estricta en capas (Spring Boot 3):**
  - `com.taller.models`: Entidades JPA (`Usuario`, `Cliente`, `Vehiculo`, `Reparacion`, `Material`, `ReparacionMaterial`, `PresupuestoReparacion`, `LineaPresupuesto`, `Factura`, `CitaPrevia`, `IncidenciaReparacion`, `NotificacionCliente`, `ConfiguracionTaller`).
  - `com.taller.dtos`: Objetos de transferencia (`ReparacionRequestDTO`, `ReparacionResponseDTO`, `UsuarioResponseDTO`, `VehiculoRequestDTO`, etc.) para desacoplar la API REST del modelo de base de datos y evitar referencias circulares al serializar a JSON.
  - `com.taller.repositories`: Interfaces Spring Data JPA con consultas tipadas.
  - `com.taller.services`: Lógica de negocio, validaciones, cálculos contables y guardas de seguridad.
  - `com.taller.controllers`: Endpoints REST bajo `/api/...` con manejo limpio de códigos de estado HTTP (`200 OK`, `400 Bad Request`, `403 Forbidden`, `404 Not Found`).
- [x] **Persistencia real en MySQL (`tallerdb`):** Migración completada desde H2 en memoria a MySQL 8 persistente, manteniendo compatibilidad de esquema y carga automática de datos iniciales mediante `DatosPrueba.java`.

### 2.2. Reglas de Negocio e Integridad Funcional
- [x] **Máquina de estados de reparación unidireccional e íntegra:**
  - Ciclo principal validado: `PENDIENTE` ➔ `EN_PROCESO` ➔ `FINALIZADA` ➔ `CONFIRMADA` ➔ `ENTREGADA`.
  - Prohibición de saltos ilegales (por ejemplo, impedir pasar de `EN_PROCESO` directamente a `ENTREGADA` sin confirmación del administrador).
  - Prohibición de retrocesos incoherentes y bloqueo de modificaciones sobre órdenes ya cerradas (`ENTREGADA` o `CANCELADA`).
  - Soporte del estado `CANCELADA` (`HU #62`) únicamente cuando el presupuesto ha sido `RECHAZADO`, registrando fecha de salida y evitando generar facturas erróneas.
- [x] **Gestión económica, presupuestos y facturación:**
  - Bloqueo del consumo de piezas de almacén mientras el presupuesto no esté formalmente `ACEPTADO` (online por el cliente o presencial/telefónicamente por recepción/administración en `HU #63`).
  - Cálculo exacto al céntimo en presupuestos y facturas: coste de materiales + mano de obra ($\text{horas} \times \text{precio/hora}$), aplicación del margen comercial del taller (15% por defecto), base imponible e IVA (21%).
  - Actualización automática de la tesorería del taller (fondo inicial de 2.000 €, ingresos por facturas cobradas y gastos por compra de stock).
- [x] **Control de inventario y almacén:**
  - Prohibición de stocks negativos y rechazo de consumos cuando las unidades solicitadas superan el `stockDisponible`.
  - Alertas visuales automáticas por stock bajo (`HU #27`) y visualización del gasto diario de piezas (`HU #12`).
- [x] **Planificación, tiempos y trazabilidad técnica (`HU #7`, `#8`, `#19`, `#20`, `#21`):**
  - Cola de **registro cronológico de espera** (`HU #8`) con fecha/hora de entrada y tiempo de estancia de vehículos en estado `PENDIENTE`, excluyéndolos al pasar a `EN_PROCESO`.
  - **Ordenación dinámica de prioridad** (`HU #7`) por orden de llegada, tiempo estimado de reparación y uso de piezas.
  - **Temporizador interactivo de mano de obra** (`HU #19`) con estados `EN_MARCHA`, `PAUSADO` y `DETENIDO`, persistencia en base de datos ante recargas de página, modal de confirmación al terminar y bloqueo de dos cronómetros simultáneos para el mismo mecánico.
  - **Supervisión administrativa de mecánicos** (`HU #20`) con filtros por operario y período (`HOY`, `SEMANA`, `MES`, `TODOS`) y desglose por vehículo.
  - **Historial técnico para mecánicos en modo solo lectura** (`HU #21`) mostrando las reparaciones concluidas del vehículo de más reciente a más antigua y bloqueando en backend cualquier edición de horas o incidencias sobre reparaciones ya concluidas.

### 2.3. Frontend y Sincronización de Archivos Estáticos
- [x] **Interfaz adaptada por rol:** Pantallas independientes y coherentes para portada (`index.html`), consulta pública (`consulta-estado.html`), citas (`cita-previa.html`), acceso (`login.html`), cliente (`dashboard-cliente.html`), recepcionista (`dashboard-recepcionista.html`), mecánico (`dashboard-mecanico.html`) y administrador (`dashboard-admin.html`).
- [x] **Usabilidad y diseño visual:** Identidad visual unificada (con color principal azul), soporte completo de **modo claro y modo oscuro**, modales de confirmación en acciones críticas y actualización dinámica sin recargar toda la página.
- [x] **Empaquetado automático de `frontend/` vía Maven:** Al compilar el backend (`backend/pom.xml`), los recursos de `frontend/` se empaquetan automáticamente como contenido estático dentro del JAR para que Spring Boot y el despliegue en Azure sirvan siempre la última versión sin copias manuales intermedias.

---

## 3. Checklist de Ciberseguridad y Control de Acceso (RBAC)

Comprobaciones de seguridad aplicadas bajo el principio de *Security by Design*:

- [x] **Control de Acceso Basado en Roles (RBAC) en Backend y Frontend:**
  - [x] Un usuario con rol `MECANICO` no puede abrir órdenes de reparación de recepción (`Prueba 17`), ni aceptar/rechazar presupuestos en nombre del cliente (`Prueba 36`), ni acceder al módulo de supervisión de tiempos de mecánicos (`Prueba 42`).
  - [x] Un usuario con rol `RECEPCIONISTA` no puede ser asignado como mecánico técnico de una reparación (`Prueba 18`).
  - [x] Un usuario con rol `CLIENTE` o no autenticado no puede acceder a los paneles ni endpoints de administración o supervisión (`Prueba 42`).
- [x] **Privacidad de los vehículos mediante Código Localizador (`HU #2`, `#6`, `#30`):**
  - [x] La consulta pública de estado exige un código localizador alfanumérico aleatorio de 8 caracteres (generado por `Reparacion.generarLocalizador()`), impidiendo que terceros enumeren vehículos por matrícula.
- [x] **Protección de cuentas y autenticación (`HU #4`, `#13`, Épica `#36`: `#68`, `#69`, `#70`):**
  - [x] Rechazo inmediato de inicios de sesión con correos inexistentes o contraseñas erróneas (`Pruebas 8 y 16`).
  - [x] Bloqueo de inicio de sesión web sobre fichas de clientes presenciales que aún no han registrado cuenta con contraseña (`Prueba 19`).
  - [x] Auto-vinculación segura de reparaciones por teléfono al registrarse un cliente que ya había acudido presencialmente al taller (`Prueba 38`).
  - [x] Verificación de contraseña del cliente antes de confirmar la aceptación o rechazo online de un presupuesto (`HU #17`).
  - [x] Cifrado seguro de contraseñas con BCrypt (`spring-security-crypto`), política mínima de fortaleza (8 caracteres, letras y números) y migración automática de claves heredadas (`HU #64`, `Pruebas 44–51`).

---

## 4. Checklist de Pruebas Automatizadas (Unitarias, Caja Negra, Caja Blanca y TDD)

Lista de control del aseguramiento de calidad automatizado del proyecto (documentado en [Pruebas (Unitarias, Caja Negra y Blanca)](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Pruebas-Unitarias)):

- [x] **Aplicación de las 3 reglas de TDD y Patrón AAA:** Todas las pruebas están estructuradas claramente en las fases **1. Arrange (Preparar)**, **2. Act (Actuar)** y **3. Assert (Verificar)**.
- [x] **Aislamiento 100% en memoria con Mockito:** Los repositorios JPA (`ReparacionRepository`, `UsuarioRepository`, `ClienteRepository`, `MaterialRepository`, `VehiculoRepository`, `CitaPreviaRepository`, etc.) se simulan con `mock(...)` y `when(...).thenReturn(...)`, inyectándose con `ReflectionTestUtils` para que la suite se ejecute en ~1,8 segundos sin requerir conexión a MySQL.
- [x] **Ejecución al 100% de éxito verificada con Maven:**
  - Comando: `.\backend\apache-maven-3.9.6\bin\mvn.cmd -f .\backend\pom.xml test`
  - Resultado verificado: **`Tests run: 142, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS`** (**55 clases analizadas con JaCoCo**).
- [x] **Cobertura completa del sistema (142 pruebas automatizadas en tres suites):**
  - [x] **86 pruebas unitarias (`PruebasUnitariasTest.java`):** Cálculos contables, presupuestos, vigencia, facturas, márgenes e IVA (`Pruebas 1–15` y ampliaciones por HU), seguridad RBAC/BCrypt/tokens (`HU #64–#65`), notificaciones, CORS, citas, almacén, temporizador (`HU #19`), supervisión (`HU #20`), historial técnico (`HU #21`), CRUDs (`HU #58–#63`, `#67`) y persistencia binaria de fotografías (`HU #66` con TDD).
  - [x] **32 pruebas de caja negra (`PruebasCajaNegraTest.java`, `CN-01`–`CN-32`):** Análisis de Valores Límite (AVL), Partición de Equivalencia (PE), Tablas de Decisión HTTP/RBAC con `Spring MockMvc` (`401`/`403`/`400`/`200`), Transición de Estados de reparación y verificación funcional de facturación.
  - [x] **24 pruebas de caja blanca (`PruebasCajaBlancaTest.java`, `CB-01`–`CB-24`) y cobertura JaCoCo:** Sentencias y ramas, condiciones MC/DC, caminos independientes y bucles (`0`, `1`, `N`), con **100% de cobertura en seguridad y sesiones** y **85%–98%** en servicios clave.
- [x] **Documentación y respaldo sincronizados:** Archivos [`Pruebas/DOCUMENTO_CAMBIOS_Y_PRUEBAS.pdf`](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Pruebas/DOCUMENTO_CAMBIOS_Y_PRUEBAS.pdf), `DOCUMENTO_CAMBIOS_Y_PRUEBAS.html`, `CODIGO_PRUEBAS_UNITARIAS.txt`, `CODIGO_PRUEBAS_CAJA_NEGRA.txt`, `CODIGO_PRUEBAS_CAJA_BLANCA.txt` y página de la Wiki actualizados con las **142 pruebas**.

---

## 5. Checklist del Plan de Gestión de Riesgos

Comprobación del proceso de gestión proactiva de riesgos (documentado en [Plan de Gestión de Riesgos](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Plan-de-Gestión-de-Riesgos)):

- [x] **Identificación amplia de riesgos:** Se han identificado y listado **60 riesgos potenciales** (`R1` a `R61`, habiéndose eliminado `R32` tras acuerdo en las RRTTFF) que abarcan problemas técnicos (espacio en RAM con H2, integración frontend-backend, uso excesivo o desajustado de IA, errores en código subido o falta de `git pull`, seguridad en Azure y confidencialidad de datos personales en la nube, dependencias externas como GitHub/Azure), de gestión/Scrum (estimaciones, velocidad, planificación) y externos/personales.
- [x] **Matriz de evaluación cuantitativa (Tabla 1 y Tabla 2):**
  - Escala de **Repercusión** (1 *Insignificante* a 5 *Catastrófica*) y **Probabilidad** (1 *Improbable* a 5 *Frecuente*).
  - Cálculo riguroso del nivel de exposición: $\text{Puntos de Importancia} = \text{Repercusión} \times \text{Probabilidad}$, con total consistencia entre Excel, Word, PDF y Wiki (p. ej. `R6` clasificado uniformemente como `Alta (12)` y `R3` como `Intolerable (15)`).
- [x] **Priorización mediante Pareto 80/20:**
  - Línea de corte fijada en una **exposición $\ge 12$ puntos**.
  - Selección de los **12 riesgos más relevantes (20,0 % exacto sobre 60 riesgos)**: **R3, R5, R6, R7, R9, R14, R17, R23, R26, R27, R47 y R57**.
- [x] **Fichas detalladas de tratamiento (RSGR) para cada uno de los 12 riesgos relevantes:**
  - [x] Formulación explícita de causa, evento y consecuencia (incluyendo el desglose acordado entre `R3` [modificar sin `pull`] y `R17` [subir código defectuoso], las consecuencias de `R23` en Scrum, la revaloración de `R24` en Azure y su mitigación posterior a `Media (8)`, el nuevo `R47` de datos personales en la nube, la separación entre `R5` y `R27` y la eliminación del redundante `R32`).
  - [x] Medidas de **Reducción** e **indicadores objetivos y medibles de Supervisión** adaptados al flujo real en `main` (sin menciones ficticias a Pull Requests).
  - [x] **Plan de Gestión / Contingencia** actualizado (incluyendo la contratación temporal de tarifas de pago en `R14` ante agotamiento de tokens) y cobertura de plataformas externas (`R41` contemplado en la matriz inicial fuera de Pareto).
- [x] **Respaldo documental en el repositorio:** Archivos fuente disponibles y sincronizados en [`Gestión_de_riesgos/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Gesti%C3%B3n_de_riesgos) (`ANALISIS_DE_RIESGOS.xlsx`, `Catalogo_Seguimiento_Riesgos.docx`, `Catalogo_Seguimiento_Riesgos.pdf`, `GESTION_DE_RIESGOS_RELEVANTES.docx` y `GESTION_DE_RIESGOS_RELEVANTES.pdf`).

---

## 6. Checklist de Control de Versiones (Git/GitHub), Documentación y Despliegue

Comprobaciones de configuración, trazabilidad y entrega continua antes de cada cierre de Sprint y de las RRTTFF:

- [x] **Higiene en Git y GitHub:**
  - [x] Archivo `.gitignore` configurado para evitar subir carpetas locales de compilación o entorno (`target/`, `.idea/`, archivos temporales).
  - [x] Repositorio principal (`origin/main`) y repositorio de la Wiki (`origin/master`) limpios (`working tree clean`) y sincronizados.
- [x] **Coherencia documental completa:**
  - [x] [`README.md`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/README.md) actualizado con enlace a Azure, guía de instalación en 3 pasos, explicación de arquitectura, suite de 142 pruebas automatizadas (86 unitarias, 32 de caja negra y 24 de caja blanca) y tabla de cuentas de demostración.
  - [x] Portada de la Wiki ([`Home`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Home)) y menú lateral (`_Sidebar.md`) con enlaces directos a todas las secciones y PDFs para las RRTTFF.
  - [x] Diarios de [`Sprint 1`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-1), [`Sprint 2`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-2), [`Sprint 3`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-3), [`Sprint 4`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-4), [`Sprint 5`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-5) y [`Sprint 6`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-6) organizados en páginas individuales con sus 4 ceremonias (*Sprint Planning*, *Sprint*, *Sprint Review* y *Sprint Retrospective*).
- [x] **Despliegue en producción (CI/CD en Microsoft Azure):**
  - [x] Flujo de integración y despliegue continuo configurado en `.github/workflows/main_motorflow-app.yml`.
  - [x] Aplicación operativa en vivo en **Azure App Service (Java 17)** conectada a **Azure Database for MySQL**: [https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net](https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net).
