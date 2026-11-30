Esta es la página oficial con la **Checklist de Desarrollo y Revisiones Técnicas Formales (RRTTFF)** de nuestro proyecto **MotorFlow**.

Su objetivo es servir tanto de **lista de comprobación interna del equipo** (*Definition of Done* y control de calidad antes de cerrar cada historia o sprint) como de **guía de auditoría estructurada para las Revisiones Técnicas Formales (RTF)** de la asignatura *Ingeniería del Software I*, garantizando que ningún requisito metodológico, técnico, de seguridad o documental quede sin verificar.

---

## Resumen Ejecutivo de Cumplimiento (Estado Actual)

| Área Auditada en las RRTTFF | Estado | Métrica / Evidencia Principal Verificada | Enlace Directo |
| :--- | :---: | :--- | :--- |
| **1. Historias de Usuario (INVEST)** | **CUMPLE** | **44 entradas** documentadas (42 HU + 2 Épicas: 44 en `Done` y 0 en `Sin iniciar`) + PDF recopilatorio | [Ver HU](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Historias-de-Usuario) · [Tablero](https://github.com/users/Alvaro1331/projects/2) |
| **2. Arquitectura y Código (DoD)** | **CUMPLE** | Backend **Java 17 + Spring Boot 3**, BD **MySQL 8** y Frontend **HTML/CSS/JS** sincronizados | [Ver Repositorio](https://github.com/Alvaro1331/Proyecto-IS1) |
| **3. Seguridad y Roles (RBAC / BCrypt)** | **CUMPLE** | RBAC, localizador de 8 caracteres y cifrado BCrypt de contraseñas (`HU #64`) verificados | [Ver Pruebas](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Pruebas-Unitarias) |
| **4. Pruebas Unitarias y TDD** | **CUMPLE** | **60/60 pruebas unitarias en verde** (0 fallos, 0 errores) con JUnit 5, Mockito y patrón AAA | [Ver Pruebas](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Pruebas-Unitarias) |
| **5. Plan de Gestión de Riesgos** | **CUMPLE** | **41 riesgos** analizados y **15 riesgos relevantes** priorizados (Pareto $\ge 10$ ptos) con contingencia | [Ver Riesgos](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Plan-de-Gestión-de-Riesgos) |
| **6. Seguimiento Scrum y Despliegue** | **CUMPLE** | Actas de **Sprints 1–5**, documentación unificada y despliegue CI/CD activo en **Microsoft Azure** | [Ver Home](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Home) · [App Azure](https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net) |

---

## 1. Checklist de Historias de Usuario y Product Backlog (Criterio INVEST)

Lista de verificación aplicada a cada Historia de Usuario antes de darla por válida en el Product Backlog y durante las **RRTTFF**:

### 1.1. Estructura y Formato de Redacción
- [x] **Título claro y conciso:** Identifica de forma inequívoca la funcionalidad sin tecnicismos innecesarios.
- [x] **Enunciado estándar de 3 partes:** Todas las historias siguen la plantilla oficial *«Como **[rol concreto del taller]**, quiero **[funcionalidad o acción]**, para **[beneficio o valor de negocio]**»*.
- [x] **Identificación única:** Cada historia tiene asignado su número de *Issue* en GitHub (`HU #2` a `HU #67`, con desglose `HU #68`–`#70` + `#4` para la Épica `#36`) y está vinculada al tablero del proyecto [`HISTORIAS DE USUARIO`](https://github.com/users/Alvaro1331/projects/2).

### 1.2. Justificación Completa según el Criterio INVEST
- [x] **I — Independiente (*Independent*):** Se justifica cómo la historia puede implementarse y probarse sin bloqueos circulares con otras historias pendientes.
- [x] **N — Negociable (*Negotiable*):** El enunciado describe el *qué* y el *para qué*, dejando explícitamente documentado qué detalles de interfaz o flujo son acordables entre el equipo y el Product Owner.
- [x] **V — Valiosa (*Valuable*):** Aporta un beneficio real y directo al cliente del taller, al recepcionista, al mecánico o al administrador/mecánico jefe.
- [x] **E — Estimable (*Estimable*):** El equipo conoce las entidades, servicios y pantallas afectadas, pudiendo dimensionar con precisión el esfuerzo de desarrollo.
- [ ] **S — Pequeña (*Small*):** La historia cabe dentro de un único Sprint. Cuando una historia resultó demasiado amplia (como la **Épica `HU #14` — *Actualizaciones en tiempo real***, dividida en `HU #29` y `HU #30`, o la **Épica `HU #36` — *Log-In***, dividida por rol en `HU #68` [Admin], `HU #69` [Recepcionista], `HU #70` [Mecánico] y `HU #4` [Cliente]), se aplicó ***Splitting*** (pendiente retirar las Épicas `HU #14` y `HU #36` del conteo de `Done` para evitar doble conteo y revisar el resto de historias `GRANDE` como `#4`, `#29` y `#30`).
- [x] **T — Testeable (*Testable*):** Puede comprobarse de forma objetiva tanto desde la interfaz web como mediante pruebas unitarias automatizadas en JUnit 5.

### 1.3. Criterios de Aceptación, Prioridad, Tamaño y Estado en el Tablero
- [x] **Criterios de aceptación verificables:** Redactados en formato condicional (*«Si [condición/acción], entonces [respuesta esperada del sistema]»*), cubriendo tanto el flujo principal como los casos de error o bloqueo (stock insuficiente, presupuesto no aceptado, acceso sin permisos, etc.).
- [x] **Prioridad asignada y justificada:** Clasificada en **`ALTA`** (16 historias críticas para el núcleo y la seguridad), **`MEDIA`** (23 historias importantes para la operativa diaria) o **`BAJA`** (5 mejoras complementarias), con su explicación en el cuerpo de la historia.
- [x] **Tamaño asignado y justificado:** Dimensionado en **`PEQUEÑO`** (~1 día, 18 historias), **`MEDIA`** (2–3 días, 19 historias) o **`GRANDE`** (+3 días dentro del sprint, 7 entradas incluidas las 2 Épicas `#14` y `#36`), detallando el alcance técnico en backend y frontend.
- [x] **Sincronización real del estado en GitHub Projects:** Se ha verificado cada historia frente al código fuente real del repositorio:
  - [x] **44 entradas en `Done`:** Todas las historias implementadas en `backend/` y `frontend/` y probadas (`#2`–`#36` incluyendo las Épicas `#14` y `#36` y las hijas `#68`–`#70` y `#4`, más `#58`, `#59`, `#60`, `#61`, `#62`, `#63`, `#64`, `#65`, `#66` y `#67`).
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
- [x] **Sincronización obligatoria `frontend/` ➔ `static/`:** Todo cambio realizado en `frontend/` se copia y sincroniza en `backend/src/main/resources/static/` para que el servidor Spring Boot y el despliegue en Azure sirvan siempre la última versión.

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

## 4. Checklist de Pruebas Unitarias y Metodología TDD

Lista de control del aseguramiento de calidad automatizado del proyecto (documentado en [Pruebas Unitarias y de Seguridad](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Pruebas-Unitarias)):

- [x] **Aplicación de las 3 reglas de TDD y Patrón AAA:** Todas las pruebas están estructuradas claramente en las fases **1. Arrange (Preparar)**, **2. Act (Actuar)** y **3. Assert (Verificar)**.
- [x] **Aislamiento 100% en memoria con Mockito:** Los repositorios JPA (`ReparacionRepository`, `UsuarioRepository`, `ClienteRepository`, `MaterialRepository`, `VehiculoRepository`, `CitaPreviaRepository`, etc.) se simulan con `mock(...)` y `when(...).thenReturn(...)`, inyectándose con `ReflectionTestUtils` para que la suite se ejecute en ~1,8 segundos sin requerir conexión a MySQL.
- [x] **Ejecución al 100% de éxito verificada con Maven:**
  - Comando: `.\backend\apache-maven-3.9.6\bin\mvn.cmd -f .\backend\pom.xml test -Dtest=PruebasUnitariasTest`
  - Resultado verificado: **`Tests run: 60, Failures: 0, Errors: 0, Skipped: 0 — BUILD SUCCESS`**.
- [x] **Cobertura completa de los 6 bloques del sistema (60 pruebas):**
  - [x] **Bloque A (Pruebas 1 – 15):** Cálculos de `Factura`, `PresupuestoReparacion`, vigencia temporal, `generarLocalizador()`, `Material`, `login()`, `Cliente.tieneCuenta()`, `generarCodigoCita()`, bloqueo de stock negativo, emails duplicados, constructor de `Reparacion`, `Vehiculo` y `ConfiguracionTaller`.
  - [x] **Bloque B (Pruebas 16 – 20):** Auditoría de seguridad y RBAC en login, apertura de reparaciones, asignación de mecánico, cuentas presenciales y recuperación de contraseña.
  - [x] **Bloque C (Pruebas 21 – 22):** Creación, lectura y persistencia en `NotificacionCliente` y `NotificacionService`.
  - [x] **Bloque D (Pruebas 23 – 33):** Validaciones de `VehiculoService` (matrícula vacía, duplicada, año inválido), calendario en `CitaPreviaService` (fines de semana, festivos nacionales y días laborables), `MaterialService` (stock insuficiente y bloqueo sin presupuesto aceptado) y máquina de estados en `ReparacionService`.
  - [x] **Bloque E (Pruebas 34 – 51):** Citas sin sesión (`Prueba 34`), notificación al cancelar cita (`Prueba 35`), presupuesto presencial y RBAC (`Prueba 36`), cancelación por rechazo (`Prueba 37`), auto-vinculación por teléfono (`Prueba 38`), ordenación de prioridad `HU #7` (`Prueba 39`), registro cronológico `HU #8` (`Prueba 40`), temporizador de mano de obra `HU #19` (`Prueba 41`), supervisión de mecánicos , RBAC `HU #20` (`Prueba 42`) e historial técnico de solo lectura `HU #21` (`Prueba 43`) y seguridad y cifrado BCrypt de contraseñas HU #64 (`Pruebas 44–51`).
  - [x] **Bloque F (Pruebas 59 – 60):** Despliegue web, URLs de notificación (`Prueba 59`) y configuración estática (`Prueba 60`).
- [x] **Documentación y respaldo sincronizados:** Archivos [`Pruebas_unitarias/DOCUMENTO_CAMBIOS_Y_PRUEBAS.pdf`](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Pruebas_unitarias/DOCUMENTO_CAMBIOS_Y_PRUEBAS.pdf), `DOCUMENTO_CAMBIOS_Y_PRUEBAS.html`, `CODIGO_PRUEBAS_UNITARIAS.txt` y página de la Wiki actualizados con las 51 pruebas.

---

## 5. Checklist del Plan de Gestión de Riesgos

Comprobación del proceso de gestión proactiva de riesgos (documentado en [Plan de Gestión de Riesgos](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Plan-de-Gestión-de-Riesgos)):

- [x] **Identificación amplia de riesgos:** Se han identificado y listado **41 riesgos potenciales** que abarcan problemas técnicos (espacio en RAM con H2, migración de BD, integración frontend-backend, uso excesivo de IA, errores en código subido por compañeros, dependencias externas como GitHub/Azure), de gestión/Scrum (estimaciones, enfoque, uso de Git/GitHub) y externos/personales (indisponibilidad, caídas eléctricas, huelgas).
- [x] **Matriz de evaluación cuantitativa (Tabla 1 y Tabla 2):**
  - Escala de **Repercusión** (1 *Insignificante* a 5 *Catastrófica*) y **Probabilidad** (1 *Improbable* a 5 *Frecuente*).
  - Cálculo riguroso del nivel de exposición: $\text{Puntos de Importancia} = \text{Repercusión} \times \text{Probabilidad}$.
- [x] **Priorización mediante Pareto 80/20:**
  - Línea de corte fijada en una **exposición $\ge 10$ puntos** (riesgos de importancia *Alta* e *Intolerable*).
  - Selección de los **15 riesgos más relevantes**: **R1, R4, R5, R6, R9, R14, R16, R17, R23, R27, R31, R33, R35, R36 y R42**.
- [x] **Fichas detalladas de tratamiento (RSGR) para cada uno de los 15 riesgos relevantes:**
  - [x] Formulación explícita de causa, evento y consecuencia (incluyendo el desglose de `R17` y `R42`, las consecuencias de `R23`, la separación entre `R5` y `R27` y la eliminación del redundante `R32`).
  - [x] Medidas de **Reducción** y **Supervisión** definidas para cada riesgo relevante.
  - [x] **Plan de Gestión / Contingencia** actualizado (incluyendo la contratación temporal de tarifas de pago en `R14` ante agotamiento de tokens) y cobertura de plataformas externas (`R41` contemplado en la matriz inicial fuera de Pareto).
- [x] **Respaldo documental en el repositorio:** Archivos fuente disponibles en la carpeta [`Gestión_de_riesgos/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Gesti%C3%B3n_de_riesgos) (`GESTION_DE_RIESGOS_RELEVANTES_ACTUALIZADO.docx` y `_ANALISIS DE RIESGOS_ACTUALIZADO.xlsx`).

---

## 6. Checklist de Control de Versiones (Git/GitHub), Documentación y Despliegue

Comprobaciones de configuración, trazabilidad y entrega continua antes de cada cierre de Sprint y de las RRTTFF:

- [x] **Higiene en Git y GitHub:**
  - [x] Archivo `.gitignore` configurado para evitar subir carpetas locales de compilación o entorno (`target/`, `.idea/`, archivos temporales).
  - [x] Repositorio principal (`origin/main`) y repositorio de la Wiki (`origin/master`) limpios (`working tree clean`) y sincronizados.
- [x] **Coherencia documental completa:**
  - [x] [`README.md`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/README.md) actualizado con enlace a Azure, guía de instalación en 3 pasos, explicación de arquitectura, suite de 51 pruebas unitarias y tabla de cuentas de demostración.
  - [x] Portada de la Wiki ([`Home`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Home)) y menú lateral (`_Sidebar.md`) con enlaces directos a todas las secciones y PDFs para las RRTTFF.
  - [x] Diarios de [`Sprint 1`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-1), [`Sprint 2`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-2), [`Sprint 3`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-3), [`Sprint 4`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-4) y [`Sprint 5`](https://github.com/Alvaro1331/Proyecto-IS1/wiki/Sprint-5) organizados en páginas individuales con sus 4 ceremonias (*Sprint Planning*, *Sprint*, *Sprint Review* y *Sprint Retrospective*).
- [x] **Despliegue en producción (CI/CD en Microsoft Azure):**
  - [x] Flujo de integración y despliegue continuo configurado en `.github/workflows/main_motorflow-app.yml`.
  - [x] Aplicación operativa en vivo en **Azure App Service (Java 17)** conectada a **Azure Database for MySQL**: [https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net](https://motorflow-app-haagege7guh4fva4.swedencentral-01.azurewebsites.net).
