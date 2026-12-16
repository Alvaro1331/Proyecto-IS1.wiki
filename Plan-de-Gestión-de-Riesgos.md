Esta es la página recopilatoria oficial con **todo el Plan de Gestión de Riesgos** de nuestro proyecto **MotorFlow**, sincronizada al 100 % con los archivos oficiales del repositorio (`ANALISIS_DE_RIESGOS.xlsx`, `Catalogo_Seguimiento_Riesgos.docx`, `Catalogo_Seguimiento_Riesgos.pdf`, `GESTION_DE_RIESGOS_RELEVANTES.docx`, `GESTION_DE_RIESGOS_RELEVANTES.pdf` y `Catalogo_Seguimiento_Riesgos.pdf`).

> - **[📂 Ver carpeta `Gestión_de_riesgos/` en el repositorio](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Gesti%C3%B3n_de_riesgos)**
> - **[📊 Ver matriz completa `ANALISIS_DE_RIESGOS.xlsx`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Gesti%C3%B3n_de_riesgos/ANALISIS_DE_RIESGOS.xlsx)**
> - **[📄 Abrir PDF `Catalogo_Seguimiento_Riesgos.pdf`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Gesti%C3%B3n_de_riesgos/Catalogo_Seguimiento_Riesgos.pdf)**
> - **[📄 Abrir PDF `GESTION_DE_RIESGOS_RELEVANTES.pdf`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Gesti%C3%B3n_de_riesgos/GESTION_DE_RIESGOS_RELEVANTES.pdf)**

## Índice de la página sobre Gestión de Riesgos

- [1. Marco Metodológico y Priorización de Riesgos (Pareto 80/20: 12 de 60 riesgos — 20,0 %)](#1-marco-metodológico-y-priorización-de-riesgos-pareto-8020-12-de-60-riesgos--200-)
- [2. Reducción, Supervisión y Gestión del Riesgo (RSGR — 12 Riesgos Relevantes)](#2-reducción-supervisión-y-gestión-del-riesgo-rsgr--12-riesgos-relevantes)
- [3. Resumen Ejecutivo y Planificación Temporal](#3-resumen-ejecutivo-y-planificación-temporal)
- [4. Catálogo Completo de Justificaciones y Contingencias (Resto de Riesgos: R1–R61)](#4-catálogo-completo-de-justificaciones-y-contingencias-resto-de-riesgos-r1r61)
- [5. Seguimiento Histórico: Riesgos Mitigados y Cerrados (Sprints 1–6)](#5-seguimiento-histórico-riesgos-mitigados-y-cerrados-sprints-16)

---

## 1. Marco Metodológico y Priorización de Riesgos (Pareto 80/20: 12 de 60 riesgos — 20,0 %)

Identificamos **60 riesgos potenciales** (`R1` a `R61`, habiéndose eliminado `R32` tras acuerdo en las RRTTFF por quedar cubierto en otros riesgos) y los evaluamos multiplicando el valor numérico asignado a su **Repercusión** o Impacto (escala de 1 a 5) por el valor numérico asignado a su **Probabilidad** de ocurrencia (escala de 1 a 5) bajo la rúbrica **Boehm / SQAS-SEI**, obteniendo una puntuación entre 1 y 25 puntos ($\text{Puntos} = \text{Repercusión} \times \text{Probabilidad}$), aplicando las **Tablas 1 y 2**.

Fijando la **línea de corte en los riesgos de importancia Intolerable y Alta ($\ge 12$ puntos)**, resultan exactamente **12 riesgos relevantes (20,0 % exacto del catálogo — principio de Pareto 80/20: 3 Intolerables y 9 Altos)**, los destacados en **negrita** en la **Tabla 4**, que reciben tratamiento individualizado RSGR. A nivel global, los **60 riesgos** se distribuyen por nivel de importancia en **3 Intolerables, 9 Altos, 12 Medios, 21 Bajos y 15 Tolerables**, resumen recogido en la **Tabla 3**, y por estado actual en **43 Activos, 14 Mitigados y 3 Cerrados**.

**Tabla 1: Criterios de Consideración de Repercusión y Probabilidad (Rúbrica Boehm / SQAS-SEI)**

| Valor | Nivel | Criterio de Repercusión (Impacto en caso de ocurrir) | Criterio de Probabilidad |
|:---:|:---:|---|---|
| **5** | **Catastrófica / Frecuente** | Compromete el alcance global o impide la entrega final del proyecto. | Ocurrencia habitual o casi segura en el flujo diario del equipo. |
| **4** | **Crítica / Probable** | Bloquea módulos troncales, seguridad, despliegue o calidad técnica. | Alta posibilidad de manifestarse varias veces durante los sprints. |
| **3** | **Seria / Ocasional** | Genera retrasos moderados, retrabajo o degradación parcial del servicio. | Puede suceder puntualmente ante cambios o picos de trabajo. |
| **2** | **Menor / Remota** | Incidencia acotada con soluciones alternativas rápidas y sin bloqueo. | Poco habitual; requiere condiciones específicas para producirse. |
| **1** | **Insignificante / Improbable** | Efecto meramente cosmético, documental o de resolución inmediata. | Escenario excepcional de muy baja probabilidad en el proyecto. |

**Tabla 2: Matriz de Clasificación de Importancia del Riesgo**

| REPERCUSIÓN / PROBABILIDAD | Catastrófica (5) | Crítica (4) | Seria (3) | Menor (2) | Insignificante (1) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **Frecuente (5)** | Intolerable (25) | Intolerable (20) | Intolerable (15) | Alta (10) | Media (5) |
| **Probable (4)** | Intolerable (20) | Intolerable (16) | Alta (12) | Media (8) | Baja (4) |
| **Ocasional (3)** | Alta (15) | Alta (12) | Media (9) | Baja (6) | Tolerable (3) |
| **Remota (2)** | Media (10) | Media (8) | Baja (6) | Tolerable (4) | Tolerable (2) |
| **Improbable (1)** | Media (5) | Baja (4) | Tolerable (3) | Tolerable (2) | Tolerable (1) |

**Tabla 3: Resumen cuantitativo por importancia del riesgo**

| IMPORTANCIA DEL RIESGO | Cantidad | Porcentaje |
|---|:---:|:---:|
| **INTOLERABLE** | 3 | 5,0 % |
| **ALTA** | 9 | 15,0 % |
| **MEDIA** | 12 | 20,0 % |
| **BAJA** | 21 | 35,0 % |
| **TOLERABLE** | 15 | 25,0 % |
| **Total riesgos considerados** | **60** | **100,0 %** |
| **Total riesgos priorizados (Pareto 80/20)** | **12** | **20,0 %** |

**Tabla 4: Análisis Completo de Riesgos (60 riesgos; en negrita los 12 relevantes: importancias Intolerable o Alta, $\ge 12$ ptos)**

| NÚMERO | RIESGO | REPERCUSIÓN | VALOR | PROBABILIDAD | VALOR | IMPORTANCIA | PUNTOS | ESTADO |
|:---:|---|---|:---:|---|:---:|:---:|:---:|:---:|
| 1 | Agotamiento de la cuota de memoria RAM asignada a la base de datos en memoria (H2) | Seria | 3 | Improbable | 1 | Tolerable | 3 | Cerrado |
| 2 | Incompatibilidades de ejecución de la aplicación entre los distintos entornos locales de desarrollo | Seria | 3 | Remota | 2 | Baja | 6 | Mitigado |
| **3** | **Modificar código en local sin actualizar previamente el repositorio (git pull) ni coordinarse en GitHub, así como olvidar subir los cambios realizados (git push), provocando conflictos de fusión o pérdida de cambios** | Seria | 3 | Frecuente | 5 | **Intolerable** | **15** | **Activo** |
| 4 | Tener problemas técnicos puntuales al migrar el esquema a MySQL | Crítica | 4 | Improbable | 1 | Baja | 4 | Cerrado |
| **5** | **Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende)** | Crítica | 4 | Frecuente | 5 | **Intolerable** | **20** | **Activo** |
| **6** | **Errores en la conexión e integración entre el backend y el frontend** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** | **Activo** |
| **7** | **Fallos en la validación o sanitización de entradas en formularios permitiendo persistir datos malformados** | Seria | 3 | Probable | 4 | **Alta** | **12** | **Activo** |
| 8 | Retrasos leves al cerrar tareas secundarias de un Sprint | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| **9** | **Falta de comunicación entre los miembros del equipo** | Crítica | 4 | Probable | 4 | **Intolerable** | **16** | **Activo** |
| 10 | Indisponibilidad prolongada de algún miembro del equipo durante un Sprint | Seria | 3 | Ocasional | 3 | Media | 9 | Activo |
| 11 | Pérdida temporal de acceso o credenciales personales de GitHub | Seria | 3 | Remota | 2 | Baja | 6 | Activo |
| 12 | Perder sesiones presenciales por huelgas o cierres de facultad | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 13 | No poder trabajar por corte eléctrico o caída prolongada de red doméstica | Seria | 3 | Improbable | 1 | Tolerable | 3 | Activo |
| **14** | **Agotamiento prematuro de tokens IA (IT)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** | **Mitigado** |
| 15 | Indisponibilidad de algún integrante en sesiones de presentación | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 16 | Ausencia de ordenador durante las sesiones presenciales | Seria | 3 | Ocasional | 3 | Media | 9 | Activo |
| **17** | **Subida de código defectuoso o sin probar por parte de un compañero que impida el funcionamiento del proyecto (incompatibilidades, regresiones o bloqueos)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** | **Activo** |
| 18 | Imprecisiones de redacción inicial en historias de usuario | Seria | 3 | Improbable | 1 | Tolerable | 3 | Mitigado |
| 19 | Desactualización temporal de tablas auxiliares de riesgos | Menor | 2 | Probable | 4 | Media | 8 | Activo |
| 20 | Desajustes menores de formato en actas de ceremonias Scrum | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 | Activo |
| 21 | Dudas iniciales sobre el alcance funcional exacto del taller | Crítica | 4 | Improbable | 1 | Baja | 4 | Cerrado |
| 22 | Dedicar demasiado tiempo a detalles secundarios | Menor | 2 | Probable | 4 | Media | 8 | Activo |
| **23** | **Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías, provocando sobrecompromiso, retrasos, mala planificación o pérdida de calidad** | Seria | 3 | Probable | 4 | **Alta** | **12** | **Activo** |
| 24 | Ataques externos o manipulación malintencionada sobre la aplicación pública desplegada en Azure | Crítica | 4 | Remota | 2 | Media | 8 | Mitigado |
| 25 | Sustracción o avería física grave del ordenador portátil de un integrante | Crítica | 4 | Improbable | 1 | Baja | 4 | Activo |
| **26** | **Desviaciones del cronograma por estimaciones iniciales imprecisas** | Seria | 3 | Probable | 4 | **Alta** | **12** | **Activo** |
| **27** | **Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto (independientemente de que funcione o no), provocando retrabajo o desviaciones** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** | **Activo** |
| 28 | Inconsistencias de usabilidad entre paneles de usuario | Seria | 3 | Remota | 2 | Baja | 6 | Mitigado |
| 29 | Incorporación de nuevos requisitos operativos al avanzar los sprints | Seria | 3 | Ocasional | 3 | Media | 9 | Activo |
| 30 | Deficiencias o cambios de versión en librerías externas de Maven | Menor | 2 | Remota | 2 | Tolerable | 4 | Mitigado |
| 31 | Lentitud puntual de respuesta en consultas pesadas (arranque en frío) | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 33 | Retrasos críticos que impidan completar el alcance previsto del proyecto para la entrega final | Catastrófica | 5 | Remota | 2 | Media | 10 | Activo |
| 34 | Ocurrencia de eventos de fuerza mayor que deriven en paralización de actividades presenciales a nivel nacional o global | Menor | 2 | Improbable | 1 | Tolerable | 2 | Activo |
| 35 | Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure) | Menor | 2 | Improbable | 1 | Tolerable | 2 | Mitigado |
| 36 | Acceso no autorizado a operaciones internas por falta de control de roles en endpoints del servidor | Crítica | 4 | Remota | 2 | Media | 8 | Mitigado |
| 37 | Tener la base de datos alojada en una región europea lejana generando ligera latencia de red | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 38 | Extensiones del navegador (adblockers o traductores) alterando peticiones o textos en pruebas locales | Menor | 2 | Probable | 4 | Media | 8 | Activo |
| 39 | Desajuste de zona horaria (UTC vs CET) en la visualización de fechas y horas de citas | Menor | 2 | Probable | 4 | Media | 8 | Activo |
| 40 | Límite diario de envíos o filtro de spam en el servidor SMTP durante pruebas de correo | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 41 | Fallos, caídas o mantenimientos en plataformas externas (GitHub, Azure u otros servicios) que interrumpan temporalmente el despliegue | Seria | 3 | Remota | 2 | Baja | 6 | Activo |
| 42 | Falta de adaptación visual en resoluciones móviles muy reducidas o navegadores obsoletos | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 43 | Caducidad o revocación accidental de variables de entorno o secretos de despliegue en Azure (SMTP, BD) | Crítica | 4 | Remota | 2 | Media | 8 | Activo |
| 44 | Saturación puntual de conexiones simultáneas en el plan básico de la base de datos en la nube | Seria | 3 | Remota | 2 | Baja | 6 | Activo |
| 45 | Borrado accidental de registros de demostración durante sesiones de prueba en vivo | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 46 | Diferencias menores de paginación al exportar documentos HTML a PDF entre distintos sistemas operativos | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 | Activo |
| **47** | **Exposición o pérdida de confidencialidad de datos personales y fiscales (clientes, vehículos y facturas) almacenados en la nube (Azure MySQL)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** | **Mitigado** |
| 48 | Incidencias operativas en mostrador por pérdida del código localizador de 8 caracteres sin procedimiento seguro de recuperación | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 49 | Errores no controlados en el servidor al procesar archivos multimedia malformados o superiores a 10 MB | Menor | 2 | Remota | 2 | Tolerable | 4 | Mitigado |
| 50 | Solicitud simultánea de dos clientes sobre la última plaza libre de una misma franja horaria de cita previa | Menor | 2 | Improbable | 1 | Tolerable | 2 | Activo |
| 51 | Discrepancias de céntimos por redondeo en cálculos encadenados de margen comercial e IVA (21 %) | Menor | 2 | Remota | 2 | Tolerable | 4 | Mitigado |
| 52 | Inestabilidad puntual de la red Wi-Fi universitaria (eduroam) durante sesiones presenciales de equipo | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 53 | Desincronización temporal o fallo en la expiración del código de 6 dígitos bloqueando el restablecimiento de contraseñas | Insignificante | 1 | Remota | 2 | Tolerable | 2 | Mitigado |
| 54 | Diferencias de sensibilidad a mayúsculas en rutas de archivos entre entornos locales Windows y contenedor Linux en Azure | Crítica | 4 | Remota | 2 | Media | 8 | Mitigado |
| 55 | Conflicto local de puertos ocupados (8080 o 3306) al arrancar el entorno de desarrollo | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 | Activo |
| 56 | Desfase puntual de contadores documentales entre páginas de la Wiki y archivos del repositorio | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| **57** | **Agotamiento anticipado de créditos de Azure for Students antes de finalizar el periodo de evaluación** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** | **Activo** |
| 58 | Uso de distintos alias locales de Git por un mismo integrante dificultando el conteo directo de autoría | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 | Activo |
| 59 | Ruptura de integridad referencial en MySQL al intentar eliminar mecánicos o materiales con historial de reparaciones asociado | Seria | 3 | Remota | 2 | Baja | 6 | Mitigado |
| 60 | Caché del navegador sirviendo hojas de estilo o scripts antiguos inmediatamente después de un redespliegue | Menor | 2 | Ocasional | 3 | Baja | 6 | Activo |
| 61 | Interrupción temporal del proveedor externo de correo impidiendo el envío de avisos por email | Menor | 2 | Remota | 2 | Tolerable | 4 | Activo |


---

## 2. Reducción, Supervisión y Gestión del Riesgo (RSGR — 12 Riesgos Relevantes)

A continuación se detalla el plan proactivo de **Reducción**, **Supervisión (con indicadores objetivos y medibles)** y **Gestión / Contingencia** para cada uno de los **12 riesgos relevantes** (importancias Intolerable o Alta: $\ge 12$ puntos), así como también su **Justificación de valoración**:

### Riesgo 3: Modificar código en local sin actualizar previamente el repositorio (git pull) ni coordinarse en GitHub, así como olvidar subir los cambios realizados (git push), provocando conflictos de fusión o pérdida de cambios.
- **Justificación de valoración:** Repercusión Seria (3) porque provocar conflictos en la rama `main` o sobrescribir ficheros compartidos (como `app.js`, `styles.css` o los controladores de Spring Boot) detiene temporalmente al equipo afectado y obliga a invertir tiempo de desarrollo en fusionar cambios manualmente, aunque el historial de Git permite recuperar versiones previas; Probabilidad Frecuente (5) al trabajar cinco integrantes en paralelo sobre el mismo repositorio (incluidas sesiones presenciales simultáneas) y existir el riesgo constante de editar sin hacer `git pull` previo o cerrar sesión olvidando el `git push`.
- **Reducción:** Obligar a todos los integrantes a ejecutar `git pull` justo antes de empezar a programar en local, avisar en el canal del equipo qué archivos se van a editar y hacer `git commit` + `git push` al terminar cada sesión.
- **Supervisión:** Verificación de sincronización al inicio y cierre de cada sesión y recuento de conflictos en `git log` (indicador objetivo: $> 1$ commit de resolución de conflictos por sprint o detección de ficheros sobrescritos/sin subir).
- **Gestión:** Guardar temporalmente los cambios locales (`git stash`), sincronizar la rama `main` con `git pull` y fusionar manualmente los bloques afectados junto al compañero implicado comprobando que nada se pierda.

### Riesgo 5: Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende).
- **Justificación de valoración:** Repercusión Crítica (4) porque introducir código generado por IA que no se comprende o que contiene errores sutiles degrada la mantenibilidad, introduce vulnerabilidades de seguridad o rompe reglas de negocio críticas (como la máquina de estados o el cálculo de facturas con margen e IVA); Probabilidad Frecuente (5) debido al uso intensivo y cotidiano de asistentes de IA durante los Sprints.
- **Reducción:** Revisión cruzada entre compañeros, compilación y ejecución local obligatoria de las 142 pruebas automatizadas (86 unitarias, 32 de caja negra y 24 de caja blanca) antes de cada push, prohibiendo subir a `main` código generado por IA que falle o que su autor no sepa explicar línea a línea.
- **Supervisión:** Ejecución de la suite JUnit 5 (en local y CI) antes de cada push y muestreo en reunión semanal donde cada autor explica sus commits (indicador objetivo: $> 0$ tests fallidos o $\ge 1$ bloque de código cuya lógica el autor no sepa justificar).
- **Gestión:** Detener la subida del cambio afectado y realizar una sesión inmediata en pareja para depurar, simplificar o reescribir manualmente la lógica hasta comprenderla por completo y dejar todos los tests en verde.

### Riesgo 6: Errores en la conexión e integración entre el backend y el frontend.
- **Justificación de valoración:** Repercusión Crítica (4) porque un desajuste entre las peticiones `fetch` del frontend nativo y los endpoints REST del backend (nombres de campos en DTOs, rutas `/api/...`, códigos HTTP o cabeceras Authorization/CORS) inutiliza pantallas enteras de los cuatro paneles hasta corregirse; Probabilidad Ocasional (3) al evolucionar en paralelo la interfaz HTML/JS y los 9 controladores Java durante cada iteración.
- **Reducción:** Pactar y documentar previamente los contratos de la API REST (rutas, DTOs JSON, cabeceras Authorization/CORS y códigos HTTP) antes de conectar las pantallas HTML/JS.
- **Supervisión:** Comprobación de llamadas `apiFetch` en consola del navegador y registro del servidor tras cada integración (indicador objetivo: $\ge 1$ respuesta HTTP 400/401/403/500 inesperada o bloqueo CORS en los flujos principales).
- **Gestión:** Sesión conjunta inmediata entre los desarrolladores para alinear nombres de campos en los DTOs, configuración CORS/seguridad y manejo de respuestas JSON.

### Riesgo 7: Fallos en la validación o sanitización de entradas en formularios permitiendo persistir datos malformados.
- **Justificación de valoración:** Repercusión Seria (3) porque persistir datos malformados (matrículas duplicadas, importes negativos, fechas inválidas o correos erróneos) corrompe la base de datos `tallerdb` y provoca fallos en presupuestos, facturas o citas previas; Probabilidad Probable (4) al convivir formularios en JavaScript nativo sin tipado estricto con varios endpoints que reciben mapas genéricos, lo que obliga a mantener validación en doble capa y pruebas negativas en `PruebasUnitariasTest`.
- **Reducción:** Aplicar validación en doble capa: restricciones HTML5/JS en el frontend y anotaciones Jakarta Validation (`@Valid`) junto con reglas estrictas de negocio en los servicios del backend para rechazar valores nulos, negativos o con formato incorrecto.
- **Supervisión:** Ejecución sistemática de la suite de 142 pruebas automatizadas (86 unitarias, 32 de caja negra y 24 de caja blanca, que incluye casos negativos de entrada inválida) y comprobación de respuestas HTTP 400 en pruebas manuales de formularios (indicador objetivo: $\ge 1$ dato malformado persistido en MySQL o $\ge 1$ prueba de validación fallida).
- **Gestión:** Añadir de inmediato la regla de validación faltante y su test unitario de regresión, limpiar los registros defectuosos en la base de datos y desplegar el parche en Azure.

### Riesgo 9: Falta de comunicación entre los miembros del equipo.
- **Justificación de valoración:** Repercusión Crítica (4) porque una descoordinación entre los miembros del equipo genera trabajo duplicado, bloqueos entre tareas dependientes y desajustes en los entregables de final de sprint; Probabilidad Probable (4) al compaginarse las sesiones presenciales con trabajo mayoritariamente asíncrono y horarios extracurriculares distintos entre los cinco integrantes.
- **Reducción:** Centralizar los avisos en un único canal de mensajería del equipo y mantener actualizado el estado real de las tarjetas en el tablero de GitHub Projects.
- **Supervisión:** Control periódico de actividad en el canal común y en el tablero Kanban (indicador objetivo: $\ge 1$ integrante que supere 48 horas sin reportar avances/bloqueos o con tarjetas desactualizadas al cierre semanal).
- **Gestión:** Convocatoria inmediata de reunión breve de sincronización para desbloquear dependencias y reequilibrar el reparto de tareas del Sprint.

### Riesgo 14: Agotamiento prematuro de tokens IA (IT).
- **Justificación de valoración:** Repercusión Crítica (4), dado que la interrupción del acceso a la IA en fases clave ralentiza de forma significativa el ritmo del Sprint, lo que deriva en retrasos o el incumplimiento de las tareas planificadas; Probabilidad Ocasional (3), por el tamaño del proyecto y porque nos apoyamos en la IA como herramienta principal, mitigado tras contratar tarifas de pago en los equipos de varios integrantes.
- **Reducción:** Reservar los modelos avanzados para tareas complejas de arquitectura o depuración y redactar prompts breves, estructurados y con el contexto estrictamente necesario.
- **Supervisión:** Revisión semanal del consumo acumulado en los paneles de uso de las herramientas de IA (indicador objetivo: superación del 80 % de la cuota semanal disponible antes del cierre del Sprint).
- **Gestión:** Contratar temporalmente las tarifas de pago de las compañías proveedoras de IA para disponer de capacidad adicional garantizada en los tramos críticos del proyecto.

### Riesgo 17: Subida de código defectuoso o sin probar por parte de un compañero que impida el funcionamiento del proyecto (incompatibilidades, regresiones o bloqueos).
- **Justificación de valoración:** Repercusión Crítica (4) dado que la integración en la rama principal (`main`) de código que no compila o introduce regresiones interrumpe el flujo de desarrollo simultáneo de los cinco integrantes del equipo y bloquea el despliegue continuo (CD) en Azure App Service a través de GitHub Actions; Probabilidad Ocasional (3), al tratarse de un fallo inherente al desarrollo colaborativo concurrente.
- **Reducción:** Prohibir terminantemente subir cambios a `main` sin haber verificado antes en local que el backend compila (`mvn test`) y realizar la automatización de pipelines de integración continua (CI) en GitHub Actions que ejecutan la suite de pruebas de forma obligatoria tras cada push antes del despliegue a Azure.
- **Supervisión:** Comprobación del estado de compilación y pruebas en local (`mvn test`) y en el workflow `.github/workflows/main_motorflow-app.yml` tras cada push (indicador objetivo: $\ge 1$ build roto en `main` o $\ge 1$ test unitario fallido en CI).
- **Gestión:** Revertir de inmediato el commit defectuoso mediante `git revert` para restaurar la estabilidad de `main` y corregir el fallo en local junto al autor antes de volver a publicar.

### Riesgo 23: Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías, provocando sobrecompromiso, retrasos, mala planificación o pérdida de calidad.
- **Justificación de valoración:** Repercusión Seria (3) porque aplicar de forma imprecisa Scrum (estimar sin criterio común o dividir mal las historias) provoca sobrecompromiso, tareas arrastradas entre Sprints y pérdida de calidad en las entregas; Probabilidad Probable (4) al tratarse de la primera experiencia del equipo aplicando Scrum de forma completa con seis Sprints, historias INVEST y Revisiones Técnicas Formales.
- **Reducción:** Estudiar y consensuar las guías de Scrum (criterio INVEST, escala de tallas en tardes/horas y Definition of Done) y realizar apoyo técnico cruzado antes de abordar cada Sprint.
- **Supervisión:** Contraste cuantitativo entre planificación y entrega en cada Sprint Review (indicador objetivo: desviación $> 25 \%$ entre el esfuerzo planificado y el completado, o $\ge 2$ historias que requieran dividirse a mitad de Sprint o carezcan de issues enlazados).
- **Gestión:** Recalibrar la escala de estimación con datos históricos de velocidad, dividir épicas mediante Splitting y asignar tutoría interna en pareja sobre la tecnología o ceremonia afectada.

### Riesgo 26: Desviaciones del cronograma por estimaciones iniciales imprecisas.
- **Justificación de valoración:** Repercusión Seria (3) porque subestimar el esfuerzo de historias complejas desplaza trabajo hacia el final del cuatrimestre y recorta el margen disponible para pruebas unitarias, despliegues y memoria final; Probabilidad Probable (4) al ser un desarrollo incremental donde se van incorporando nuevos requisitos y ajustes de alcance en medio de Sprint según vamos aprendiendo sobre gestión de proyectos (gestión de riesgos, pruebas unitarias) y también tras las RRTTFF.
- **Reducción:** Aplicar la escala consensuada de estimación en tardes/horas, descomponer historias grandes mediante Splitting antes del Sprint Planning y reservar margen de seguridad al final de cada iteración.
- **Supervisión:** Seguimiento de la velocidad real frente a la comprometida en cada Sprint Review y estado de tarjetas en GitHub Projects (indicador objetivo: desviación $> 20 \%$ entre esfuerzo estimado y completado en un Sprint o $\ge 2$ historias arrastradas al siguiente).
- **Gestión:** Repriorizar el Sprint Backlog enfocándose en las historias de mayor valor (MoSCoW), redistribuir la carga entre los cinco miembros y ajustar las estimaciones de los sprints restantes con el histórico real.

### Riesgo 27: Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto (independientemente de que funcione o no), provocando retrabajo o desviaciones.
- **Justificación de valoración:** Repercusión Crítica (4) porque, aunque el código generado compile y parezca funcional, si se aparta de la arquitectura por capas, del diseño visual azul claro/oscuro o de los Criterios de Aceptación de la HU obliga a descartar y rehacer trabajo; Probabilidad Ocasional (3) cuando los prompts no especifican con suficiente detalle las convenciones del proyecto MotorFlow.
- **Reducción:** Redactar prompts detallados que incluyan el enunciado de la Historia de Usuario, sus Criterios de Aceptación y las convenciones visuales y arquitectónicas acordadas por el equipo.
- **Supervisión:** Verificación funcional punto por punto contra los Criterios de Aceptación de la HU en local antes de ejecutar `git push` a `main` (indicador objetivo: $\ge 1$ criterio de aceptación incumplido o aparición de pantallas/flujos no solicitados en la revisión previa al push).
- **Gestión:** Descartar o refactorizar manualmente en el acto la parte generada que no encaje con el diseño del equipo antes de integrarla en `main`, refinando el contexto para futuras consultas.

### Riesgo 47: Exposición o pérdida de confidencialidad de datos personales y fiscales (clientes, vehículos y facturas) almacenados en la nube (Azure MySQL).
- **Justificación de valoración:** Repercusión Crítica (4) porque una exposición de datos personales o fiscales (DNI, teléfonos, correos, matrículas, presupuestos o facturas) almacenados en Azure Database for MySQL supondría un fallo grave de privacidad y seguridad; Probabilidad Ocasional (3) como riesgo prioritario a vigilar continuamente en producción al operar con una aplicación pública, aunque fuertemente acotada por BCrypt (HU #64), `@RequiereRol` en los 76 endpoints (HU #65), localizadores opacos y secretos externalizados.
- **Reducción:** Externalizar todas las credenciales en variables de entorno de Azure fuera de Git, cifrar contraseñas con BCrypt (HU #64), proteger los 76 endpoints internos con `@RequiereRol` y token Bearer (HU #65), emplear localizadores opacos de 8 caracteres para consultas públicas y devolver DTOs sin campos sensibles.
- **Supervisión:** Auditoría de respuestas JSON de la API, pruebas de seguridad RBAC y revisión de ficheros subidos al repositorio en cada Sprint (indicador objetivo: $\ge 1$ secreto/credencial real expuesto en Git o $\ge 1$ endpoint público filtrando DNI, correo, teléfono o hashes de otros clientes).
- **Gestión:** Rotar de inmediato las contraseñas de Azure Database for MySQL, revocar sesiones activas, limpiar el historial o endpoint afectado y restringir el acceso de red únicamente a las direcciones autorizadas del App Service.

### Riesgo 57: Agotamiento anticipado de créditos de Azure for Students antes de finalizar el periodo de evaluación.
- **Justificación de valoración:** Repercusión Crítica (4) porque agotar el crédito de Azure for Students suspendería tanto Azure App Service como Azure Database for MySQL, dejando caída la aplicación en vivo durante las evaluaciones y la defensa; Probabilidad Ocasional (3) al mantener ambos servicios activos 24/7 durante todo el cuatrimestre bajo una cuota académica limitada.
- **Reducción:** Utilizar planes de nivel básico/gratuito dimensionados al tráfico académico, evitar recursos o instancias duplicadas en Azure y revisar periódicamente el gasto diario estimado.
- **Supervisión:** Consulta semanal del saldo restante y previsión de consumo en el portal de Azure Cost Management (indicador objetivo: saldo restante $< 25 \%$ del crédito inicial antes de la fecha de evaluación o pico de gasto diario anómalo).
- **Gestión:** Migrar preventivamente el despliegue a la suscripción de Azure for Students de otro integrante del equipo manteniendo la configuración de arranque y respaldo de MySQL, o ajustar temporalmente la cuota del plan para garantizar disponibilidad en la defensa.

---

## 3. Resumen Ejecutivo y Planificación Temporal

**Tabla 5: Resumen ejecutivo de gestión de riesgos relevantes**

| ID | Riesgo | Estrategia Principal | Control Scrum | Responsable |
|:---:|---|---|---|---|
| **3** | Modificar en local sin `git pull` previo u olvidar `git push` | Obligatorio avisar, ejecutar `git pull` antes de editar y `git push` al finalizar | Inicio / Cierre sesión | Equipo |
| **5** | Delegar demasiado en IA (código que falla o no se entiende) | Tests en verde y comprensión obligatoria antes de push | Revisión semanal / Push | Equipo |
| **6** | Error de conexión e integración Back-Front | Contratos API REST y DTOs pactados de antemano | Integración continua | Equipo |
| **7** | Fallos de validación o sanitización en formularios | Doble validación (frontend + `@Valid`/servicios + 142 tests) | Cada push / CI | Equipo |
| **9** | Falta de comunicación interna | Canal único y actualización continua de GitHub Projects | Seguimiento cada 48 h | Scrum Master / Equipo |
| **14** | Agotamiento prematuro de tokens IA (IT) | Prompts acotados y contratación de tarifa de pago si se agotan | Semanal | Equipo |
| **17** | Subida de código defectuoso o sin probar | Compilación/tests locales obligatorios + CI automático (142 tests) | Cada push / CI | Equipo |
| **23** | Desconocimiento de Scrum y estimación | Calibración de velocidad en tardes/horas y tutoría interna | Sprint Planning / Review | Scrum Master / Equipo |
| **26** | Desviaciones del cronograma por estimación | Escala tardes/horas, Splitting y control de velocidad | Sprint Planning / Review | Scrum Master / Equipo |
| **27** | Código de IA desajustado a nuestra concepción | Prompts alineados a HU y validación de Criterios antes de push | Pre-push en `main` | Equipo |
| **47** | Exposición de datos personales en la nube | Variables de entorno, BCrypt, `@RequiereRol`, localizador opaco y DTOs | Revisión de seguridad / CI | Equipo |
| **57** | Agotamiento de créditos Azure for Students | Planes básicos y control semanal en Azure Cost Management | Revisión semanal / Release | Equipo |

---

## 4. Catálogo Completo de Justificaciones y Contingencias (Resto de Riesgos: R1–R61)

Para garantizar la trazabilidad completa del catálogo de **60 riesgos**, se incluye a continuación para los **48 riesgos restantes** con importancias Media, Baja o Tolerable (puntuación $< 12$ puntos) la justificación de valoración y, únicamente para los riesgos que además no están cerrados (todos los restantes menos R1, R4 y R21), el plan de contingencia:

- **Riesgo 1: Agotamiento de la cuota de memoria RAM asignada a la base de datos en memoria (H2)** `[Tolerable (3) — Estado: Cerrado]`
  - **Justificación de valoración:** Repercusión Seria (3) porque el agotamiento de memoria RAM en una base de datos en memoria interrumpiría las sesiones de prueba y haría perder los datos cargados al reiniciar; Probabilidad Improbable (1) en el estado actual al haberse completado la migración definitiva a MySQL persistente (`tallerdb` en local y Azure Database for MySQL), por lo que el riesgo figura como Cerrado.

- **Riesgo 2: Incompatibilidades de ejecución de la aplicación entre los distintos entornos locales de desarrollo** `[Baja (6) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Seria (3) porque las diferencias de versión de Java, Maven o configuración entre los ordenadores de los cinco integrantes retrasan la compilación y provocan fallos que solo ocurren en un equipo; Probabilidad Remota (2) tras estandarizar el entorno en Java 17 (JDK 17), incluir Maven Wrapper (`backend/apache-maven-3.9.6`) y documentar la configuración en `README.md` (riesgo Mitigado).
  - **Plan de contingencia:** Verificar que el equipo usa JDK 17, ejecutar el backend con `.\apache-maven-3.9.6\bin\mvn.cmd` y alinear las variables `SPRING_DATASOURCE_*` con `application.properties`.

- **Riesgo 4: Tener problemas técnicos puntuales al migrar el esquema a MySQL** `[Baja (4) — Estado: Cerrado]`
  - **Justificación de valoración:** Repercusión Crítica (4) porque una incompatibilidad de esquema o tipos de columna al pasar de H2 a MySQL impediría arrancar el backend o corrompería las tablas en producción; Probabilidad Improbable (1) en el estado actual dado que el esquema MySQL ya está completamente migrado, validado y operativo tanto en local como en Azure (riesgo Cerrado).

- **Riesgo 8: Retrasos leves al cerrar tareas secundarias de un Sprint** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque los retrasos en tareas secundarias o cosméticas no bloquean el núcleo operativo del taller ni la entrega de funcionalidades críticas; Probabilidad Ocasional (3) al tratarse de un equipo de cinco estudiantes compaginando la recta final del proyecto con entregas y exámenes de otras asignaturas.
  - **Plan de contingencia:** Reasignar la tarea secundaria a un compañero con carga libre o moverla al inicio del siguiente sprint sin bloquear las historias prioritarias.

- **Riesgo 10: Indisponibilidad prolongada de algún miembro del equipo durante un Sprint** `[Media (9) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Seria (3) porque la indisponibilidad de un desarrollador reduce la velocidad efectiva del sprint y puede retrasar los módulos asignados; Probabilidad Ocasional (3) porque, aunque los miembros del equipo compaginan el proyecto con otros compromisos —como exámenes, viajes o competiciones—, estos no suelen extenderse durante un periodo prolongado que afecte al Sprint.
  - **Plan de contingencia:** Redistribuir sus tareas críticas del sprint entre los otros cuatro integrantes priorizando por valor (MoSCoW) y documentar el relevo en el tablero.

- **Riesgo 11: Pérdida temporal de acceso o credenciales personales de GitHub** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Seria (3) porque perder acceso a GitHub impediría temporalmente hacer push, revisar Pull Requests o actualizar el tablero Kanban; Probabilidad Remota (2) al disponer de autenticación segura, métodos de recuperación de cuenta y copias locales del repositorio Git en los ordenadores de los integrantes.
  - **Plan de contingencia:** Recuperar la cuenta mediante 2FA/correo de respaldo y, mientras tanto, compartir los cambios locales mediante parche (`git diff` / ZIP) con otro miembro para integrarlos tras revisión.

- **Riesgo 12: Perder sesiones presenciales por huelgas o cierres de facultad** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque las sesiones presenciales de coordinación pueden sustituirse por reuniones telemáticas sin detener la programación ni las pruebas; Probabilidad Ocasional (3) durante el curso universitario ante posibles incidencias de calendario o cierres puntuales de la facultad.
  - **Plan de contingencia:** Trasladar la sesión al canal online del equipo (videollamada + GitHub Projects) manteniendo el mismo horario y orden del día.

- **Riesgo 13: No poder trabajar por corte eléctrico o caída prolongada de red doméstica** `[Tolerable (3) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Seria (3) porque un corte eléctrico o caída prolongada de red deja temporalmente inoperativo a un miembro del equipo para sincronizar cambios o probar contra Azure; Probabilidad Improbable (1) al ser sucesos excepcionales y habitualmente de corta duración.
  - **Plan de contingencia:** Seguir trabajando offline en local con Git o conectarse con datos móviles para sincronizar avances críticos, avisando al equipo del margen de retraso.

- **Riesgo 15: Indisponibilidad de algún integrante en sesiones de presentación** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque si un integrante no acude a una presentación o defensa parcial, debido al uso de la metodología Scrum, los otros cuatro miembros conocen el sistema completo y pueden cubrir la exposición; Probabilidad Ocasional (3) por imprevistos médicos o coincidencias horarias puntuales.
  - **Plan de contingencia:** Repartir sus diapositivas o bloques de demo entre los compañeros presentes que ya conocen la funcionalidad para cubrir la exposición sin huecos.

- **Riesgo 16: Ausencia de ordenador durante las sesiones presenciales** `[Media (9) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Seria (3) porque acudir a una sesión presencial de desarrollo sin ordenador obliga a trabajar en pareja y reduce el rendimiento individual de esa jornada; Probabilidad Ocasional (3) al depender de portátiles personales trasladados diariamente al campus.
  - **Plan de contingencia:** Trabajar en programación en pareja (*pair programming*) en el portátil de un compañero o asumir tareas de revisión, pruebas manuales y actas.

- **Riesgo 18: Imprecisiones de redacción inicial en historias de usuario** `[Tolerable (3) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Seria (3) porque una Historia de Usuario ambigua genera interpretaciones distintas entre backend y frontend y obliga a rehacer pantallas o endpoints; Probabilidad Improbable (1) porque actualmente las 46 Historias de Usuario ya están redactadas y detalladas, no se prevé crear nuevas y el equipo cuenta con la experiencia y los conocimientos necesarios para especificarlas con precisión (riesgo Mitigado).
  - **Plan de contingencia:** Aclarar las dudas en el canal del equipo, actualizar el enunciado y criterios de aceptación en `DOCUMENTO_HISTORIAS_DE_USUARIO.html` y ajustar el comportamiento si afecta a algún flujo.

- **Riesgo 19: Desactualización temporal de tablas auxiliares de riesgos** `[Media (8) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque un desfase temporal en tablas auxiliares no afecta al funcionamiento de la aplicación ni al código en producción, pero obliga a invertir tiempo adicional en revisar y corregir documentos antes de entregas o revisiones; Probabilidad Probable (4) debido a la existencia de múltiples artefactos documentales vivos (Excel, Word/PDF, Wiki y tablero Kanban) que se actualizan tras cada revisión.
  - **Plan de contingencia:** Revisar el catálogo en `ANALISIS_DE_RIESGOS.xlsx`, sincronizar conteos y estados con `GESTION_DE_RIESGOS_RELEVANTES.docx/.pdf` y subir la versión unificada.

- **Riesgo 20: Desajustes menores de formato en actas de ceremonias Scrum** `[Tolerable (3) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Insignificante (1) porque las pequeñas diferencias de formato en actas Scrum no alteran las decisiones técnicas ni el seguimiento del Sprint, limitándose a posibles molestias leves de lectura o unificación posterior; Probabilidad Ocasional (3) debido a que los distintos miembros del equipo redactan y editan las actas, provocando variaciones puntuales de estilo.
  - **Plan de contingencia:** Unificar encabezados, tipografía y tablas tomando como plantilla el acta previa antes de archivarla o entregarla.

- **Riesgo 21: Dudas iniciales sobre el alcance funcional exacto del taller** `[Baja (4) — Estado: Cerrado]`
  - **Justificación de valoración:** Repercusión Crítica (4) porque una definición dudosa o imprecisa del alcance funcional deriva en implementaciones incompletas o mal orientadas y compromete la validez del sistema, obligando a rediseñar módulos clave o flujos centrales de negocio; Probabilidad Improbable (1) en el estado actual al estar todo el catálogo funcional de 46 Historias de Usuario cerrado, verificado frente al código y en estado `Done` (riesgo Cerrado).

- **Riesgo 22: Dedicar demasiado tiempo a detalles secundarios** `[Media (8) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque el sobretrabajo en aspectos no prioritarios no bloquea el núcleo funcional, pero sí genera pequeñas desviaciones de tiempo respecto a las tareas planificadas del Sprint; Probabilidad Probable (4) ya que ver que el desarrollo funciona suele generar entusiasmo e inercia para encadenar retoques y mejoras complementarias no imprescindibles o más allá de los criterios de aceptación.
  - **Plan de contingencia:** Cortar la tarea estética/menor, dejarla registrada como mejora futura y redirigir el esfuerzo a las funcionalidades o pruebas principales del sprint.

- **Riesgo 24: Ataques externos o manipulación malintencionada sobre la aplicación pública desplegada en Azure** `[Media (8) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Crítica (4) porque la exposición pública en Azure sin protección habría permitido manipular datos o acceder a paneles internos, comprometiendo la integridad y confidencialidad del sistema; Probabilidad Remota (2) en el estado actual tras implementarse el cifrado BCrypt (HU #64) y el interceptor `AuthSecurityInterceptor` con tokens Bearer y `@RequiereRol` en los 76 endpoints internos (HU #65), lo que hace que el riesgo se haya mitigado notablemente.
  - **Plan de contingencia:** Revisar logs de Azure App Service, rotar credenciales/secretos, verificar que el endpoint afectado tiene `@RequiereRol` y token válido, y desplegar el parche de inmediato.

- **Riesgo 25: Sustracción o avería física grave del ordenador portátil de un integrante** `[Baja (4) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Crítica (4) porque la avería grave o sustracción de un portátil deja a un integrante sin equipo de desarrollo durante días, retrasando notablemente el avance del equipo; Probabilidad Improbable (1) ya que se trata de un suceso excepcional.
  - **Plan de contingencia:** Clonar el repositorio desde GitHub en un equipo de sustitución o aula informática, configurar JDK 17 y MySQL local y continuar desde el último commit sincronizado.

- **Riesgo 28: Inconsistencias de usabilidad entre paneles de usuario** `[Baja (6) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Seria (3) porque las inconsistencias visuales o de navegación entre los cuatro paneles (cliente, recepcionista, mecánico y administrador) empeoran la usabilidad; Probabilidad Remota (2) dado que, aunque se hayan desarrollado varias pantallas en paralelo, el frontend ya está construido sobre bases comunes (`styles.css`, `theme.js` y modales en `app.js`), limitándose el riesgo a algún ajuste puntual en revisiones o retoques finales (riesgo Mitigado).
  - **Plan de contingencia:** Homogeneizar la vista afectada reutilizando las clases de `styles.css`, `theme.js` y los modales compartidos de `app.js`.

- **Riesgo 29: Incorporación de nuevos requisitos operativos al avanzar los sprints** `[Media (9) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Seria (3) porque añadir nuevos requisitos operativos o ajustes funcionales durante los Sprints obliga a repriorizar el Product Backlog, adaptar modelos de datos o modificar vistas existentes; Probabilidad Ocasional (3) debido al carácter incremental del desarrollo y al feedback recogido en las Sprint Reviews y Revisiones Técnicas Formales (RRTTFF).
  - **Plan de contingencia:** Evaluar su impacto con el equipo, crear una HU acotada bajo criterio INVEST y reajustar la carga del sprint o sustituir una tarea de menor valor.

- **Riesgo 30: Deficiencias o cambios de versión en librerías externas de Maven** `[Tolerable (4) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Menor (2) porque al estar fijadas las versiones de Spring Boot (3.2.4) y dependencias en `backend/pom.xml`, el proyecto compila de forma estable y un eventual fallo o cambio en una librería externa no comprometería el núcleo funcional; Probabilidad Remota (2) dado que las versiones están fijadas y verificadas en el build y no se prevén actualizaciones de dependencias en esta etapa del proyecto.
  - **Plan de contingencia:** Fijar o revertir la versión exacta de la dependencia en `backend/pom.xml`, limpiar caché local de Maven si aplica y verificar compilación y tests.

- **Riesgo 31: Lentitud puntual de respuesta en consultas pesadas (arranque en frío)** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque la demora afecta únicamente a la primera petición tras un periodo de inactividad, sin bloquear funcionalidades ni impedir el uso fluido en el resto del tiempo; Probabilidad Ocasional (3) debido al comportamiento de suspensión por inactividad del plan básico de Azure App Service y la latencia inicial de conexión con Azure Database for MySQL.
  - **Plan de contingencia:** Realizar una petición de calentamiento previa antes de las demos/evaluaciones e indexar o acotar las consultas más pesadas si persiste.

- **Riesgo 33: Retrasos críticos que impidan completar el alcance previsto del proyecto para la entrega final** `[Media (10) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Catastrófica (5) porque no llegar con el alcance previsto a la entrega final comprometería la evaluación global de la asignatura; Probabilidad Remota (2) gracias a la planificación iterativa por Sprints y el seguimiento periódico del avance del equipo.
  - **Plan de contingencia:** Activar plan de contingencia recortando mejoras accesorias, centrar a todo el equipo en cerrar las HUs troncales, tests y documentación de entrega.

- **Riesgo 34: Ocurrencia de eventos de fuerza mayor que deriven en paralización de actividades presenciales a nivel nacional o global** `[Tolerable (2) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque alteraría la planificación presencial, aunque se podría continuar el desarrollo y la evaluación del proyecto en modalidad online; Probabilidad Improbable (1) al tratarse de eventos extraordinarios de fuerza mayor.
  - **Plan de contingencia:** Pasar a trabajo 100 % remoto coordinado mediante GitHub, mensajería y videollamadas, ajustando hitos según las indicaciones oficiales del centro.

- **Riesgo 35: Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure)** `[Tolerable (2) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Menor (2) porque perder las fotografías de incidencias subidas por los mecánicos afectaría a la trazabilidad visual y documental de las reparaciones hacia el cliente, aunque sin bloquear la gestión principal del taller; Probabilidad Improbable (1) tras implementarse el almacenamiento binario `LONGBLOB` directamente en MySQL servido vía API (HU #66), eliminando la dependencia del sistema de archivos efímero de Azure (riesgo Mitigado).
  - **Plan de contingencia:** Verificar la conexión con Azure MySQL (`LONGBLOB`), restaurar desde respaldo si hubo borrado y confirmar que el endpoint de lectura de fotos responde correctamente.

- **Riesgo 36: Acceso no autorizado a operaciones internas por falta de control de roles en endpoints del servidor** `[Media (8) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Crítica (4) porque un endpoint sin control de roles permitiría a un cliente o mecánico ejecutar acciones de administrador o recepcionista; Probabilidad Remota (2) tras blindar los 76 endpoints internos con `AuthSecurityInterceptor` y `@RequiereRol` (HU #65) y verificarlos con tests negativos en `PruebasUnitariasTest` (riesgo Mitigado).
  - **Plan de contingencia:** Añadir de inmediato `@RequiereRol` al endpoint expuesto, verificar `AuthSecurityInterceptor`, añadir un test de regresión RBAC en `PruebasUnitariasTest` y redesplegar.

- **Riesgo 37: Tener la base de datos alojada en una región europea lejana generando ligera latencia de red** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque una ligera latencia de red entre regiones europeas apenas es perceptible en una aplicación web de gestión académica; Probabilidad Ocasional (3) al alojarse el despliegue y la base de datos en la región Sweden Central de Azure.
  - **Plan de contingencia:** Mostrar indicadores de carga en el frontend (`app.js`) durante las peticiones `fetch` y evitar llamadas redundantes en bucle desde las vistas.

- **Riesgo 38: Extensiones del navegador (adblockers o traductores) alterando peticiones o textos en pruebas locales** `[Media (8) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque las extensiones del navegador (bloqueadores o traductores) solo distorsionan pruebas locales concretas sin afectar al servidor; Probabilidad Probable (4) dado que varios integrantes utilizan habitualmente bloqueadores de anuncios o traductores automáticos activos en sus navegadores personales.
  - **Plan de contingencia:** Repetir la prueba en una ventana de incógnito sin extensiones para aislar si el fallo es del navegador o del código.

- **Riesgo 39: Desajuste de zona horaria (UTC vs CET) en la visualización de fechas y horas de citas** `[Media (8) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque mostrar la hora desplazada una o dos horas puede generar confusión puntual al consultar una cita, aunque sin comprometer la integridad de los datos ni el funcionamiento del sistema; Probabilidad Probable (4) al ejecutarse el contenedor de Azure en horario UTC frente al horario local CET/CEST de los usuarios en España.
  - **Plan de contingencia:** Fijar explícitamente la zona horaria (`Europe/Madrid`) en el formateo/conversión de fechas de `CitaPreviaService` o en la JVM de Azure (`-Duser.timezone=Europe/Madrid`) y verificar las horas guardadas.

- **Riesgo 40: Límite diario de envíos o filtro de spam en el servidor SMTP durante pruebas de correo** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque un bloqueo temporal del servidor SMTP no impide las pruebas de desarrollo ni el flujo principal del taller; Probabilidad Ocasional (3) debido a las cuotas diarias restrictivas y filtros antispam de los proveedores de correo gratuitos cuando se realizan baterías repetidas de pruebas de envío, aunque mitigada en entorno local porque `RecuperacionPasswordService` imprime el código de 6 dígitos en la consola cuando no hay SMTP configurado.
  - **Plan de contingencia:** Usar el modo desarrollo sin SMTP (que imprime el código de 6 dígitos en consola) para pruebas locales y reservar el envío real para validaciones puntuales.

- **Riesgo 41: Fallos, caídas o mantenimientos en plataformas externas (GitHub, Azure u otros servicios) que interrumpan temporalmente el despliegue** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Seria (3) porque una caída de GitHub o Azure interrumpe temporalmente el despliegue continuo (CI/CD) o el acceso a la demo pública; Probabilidad Remota (2) dado el alto nivel de disponibilidad (SLA) de ambas plataformas cloud.
  - **Plan de contingencia:** Continuar desarrollando y probando en entorno local (`localhost:8080` + MySQL local) y lanzar el despliegue o demo en cuanto se restablezca el servicio externo.

- **Riesgo 42: Falta de adaptación visual en resoluciones móviles muy reducidas o navegadores obsoletos** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque el público objetivo gestiona el taller principalmente desde navegadores modernos de escritorio o móviles actuales; Probabilidad Ocasional (3) únicamente en resoluciones muy estrechas o navegadores obsoletos.
  - **Plan de contingencia:** Ajustar las reglas `@media` y `overflow-x: auto` en `frontend/css/styles.css` sobre tablas y formularios afectados y validar en vista responsive.

- **Riesgo 43: Caducidad o revocación accidental de variables de entorno o secretos de despliegue en Azure (SMTP, BD)** `[Media (8) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Crítica (4) porque la caducidad o borrado accidental de variables de entorno (`SPRING_DATASOURCE_*`, `SPRING_MAIL_*`) dejaría la aplicación sin base de datos o sin correo en Azure; Probabilidad Remota (2) al gestionarse de forma centralizada en la configuración de Azure App Service.
  - **Plan de contingencia:** Reponer de inmediato `SPRING_DATASOURCE_*` o `SPRING_MAIL_*` en la configuración de Azure App Service, reiniciar la instancia y comprobar la conectividad.

- **Riesgo 44: Saturación puntual de conexiones simultáneas en el plan básico de la base de datos en la nube** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Seria (3) porque superar el límite de conexiones simultáneas del plan básico de MySQL en la nube provocaría errores puntuales de acceso; Probabilidad Remota (2) dado el volumen moderado de usuarios concurrentes en pruebas y evaluación.
  - **Plan de contingencia:** Ajustar el tamaño del pool HikariCP en `application.properties` acorde al límite del plan básico y reiniciar el App Service para liberar conexiones colgadas.

- **Riesgo 45: Borrado accidental de registros de demostración durante sesiones de prueba en vivo** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque los registros de demostración pueden regenerarse rápidamente mediante `DatosPrueba` o scripts SQL sin pérdida de código; Probabilidad Ocasional (3) durante ensayos de prueba en vivo.
  - **Plan de contingencia:** Regenerar los datos de prueba reiniciando con `DatosPrueba` o ejecutando el script de carga inicial antes de la sesión de demo.

- **Riesgo 46: Diferencias menores de paginación al exportar documentos HTML a PDF entre distintos sistemas operativos** `[Tolerable (3) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Insignificante (1) porque pequeñas diferencias de salto de página al imprimir documentos HTML como PDF no alteran los importes ni los datos fiscales; Probabilidad Ocasional (3) según el navegador y sistema operativo usado.
  - **Plan de contingencia:** Ajustar las reglas CSS `@media print` (`page-break-inside: avoid`) en la plantilla afectada o reexportar desde el navegador recomendado (Chrome/Edge).

- **Riesgo 48: Incidencias operativas en mostrador por pérdida del código localizador de 8 caracteres sin procedimiento seguro de recuperación** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque los clientes registrados disponen de su historial completo en `dashboard-cliente.html` y los clientes sin cuenta pueden ser atendidos en mostrador; Probabilidad Ocasional (3) cuando un cliente de paso extravía su resguardo con el localizador de 8 caracteres.
  - **Plan de contingencia:** Verificar la identidad del cliente en recepción por teléfono/DNI y facilitarle el estado o reenviar el localizador desde el panel del recepcionista.

- **Riesgo 49: Errores no controlados en el servidor al procesar archivos multimedia malformados o superiores a 10 MB** `[Tolerable (4) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Menor (2) porque un archivo multimedia inválido solo afectaría a la subida de una foto de incidencia concreta; Probabilidad Remota (2) al estar limitado el tamaño máximo a 10 MB y validado el contenido tanto en frontend como en el backend (HU #18 y HU #66, estado Mitigado).
  - **Plan de contingencia:** Capturar la excepción en el controlador devolviendo un HTTP 400 claro al usuario, verificar el límite de `spring.servlet.multipart` y validar tipo/tamaño antes de subir.

- **Riesgo 50: Solicitud simultánea de dos clientes sobre la última plaza libre de una misma franja horaria de cita previa** `[Tolerable (2) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque dos peticiones simultáneas en la última plaza de una franja horaria podrían generar un conflicto de reserva puntual; Probabilidad Improbable (1) pues deben ocurrir tantas coincidencias que se trata de un suceso extraordinario.
  - **Plan de contingencia:** Capturar el rechazo de aforo completo en backend devolviendo un aviso claro al segundo cliente para que seleccione otra franja disponible.

- **Riesgo 51: Discrepancias de céntimos por redondeo en cálculos encadenados de margen comercial e IVA (21 %)** `[Tolerable (4) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Menor (2) porque una discrepancia de un céntimo por redondeo en IVA (21 %) y margen comercial (15 %) es mínima y no bloquea la facturación; Probabilidad Remota (2) tras verificarse los cálculos económicos en la suite `PruebasUnitariasTest`.
  - **Plan de contingencia:** Aplicar redondeo consistente a dos decimales (`Math.round(x*100)/100` o `BigDecimal`) en el cálculo afectado de factura/presupuesto y añadir el caso en `PruebasUnitariasTest`.

- **Riesgo 52: Inestabilidad puntual de la red Wi-Fi universitaria (eduroam) durante sesiones presenciales de equipo** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque la pérdida puntual de Wi-Fi en el campus solo retrasa la sincronización con GitHub mientras se sigue trabajando en local; Probabilidad Ocasional (3) en aulas con alta saturación de la red eduroam.
  - **Plan de contingencia:** Trabajar localmente sobre commits en local o usar conexión móvil puntual para sincronizar `git push` / probar Azure.

- **Riesgo 53: Desincronización temporal o fallo en la expiración del código de 6 dígitos bloqueando el restablecimiento de contraseñas** `[Tolerable (2) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Insignificante (1) porque si un código de recuperación de 6 dígitos falla o expira, el cliente puede solicitar uno nuevo al instante; Probabilidad Remota (2) al estar comprobada la lógica de caducidad temporal en `RecuperacionPasswordService` (estado Mitigado).
  - **Plan de contingencia:** Indicar al usuario que solicite un nuevo código de recuperación, revisar la hora del servidor frente a `RecuperacionPasswordService` y validar el flujo.

- **Riesgo 54: Diferencias de sensibilidad a mayúsculas en rutas de archivos entre entornos locales Windows y contenedor Linux en Azure** `[Media (8) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Crítica (4) porque una discrepancia de mayúsculas o minúsculas en rutas de recursos o controladores provoca errores 404 que inutilizan vistas o cargas críticas al desplegar en el contenedor Linux de Azure App Service; Probabilidad Remota (2) al haberse empaquetado los recursos estáticos del frontend dentro del JAR mediante Maven y trasladado el almacenamiento de fotografías de incidencias a columnas `LONGBLOB` en MySQL, eliminando dependencias de rutas de disco locales y dejando únicamente el cuidado habitual en nuevas rutas (riesgo Mitigado).
  - **Plan de contingencia:** Renombrar el archivo/ruta respetando exactamente mayúsculas y minúsculas mediante `git mv`, verificar los enlaces en HTML/JS y redesplegar en Azure.

- **Riesgo 55: Conflicto local de puertos ocupados (8080 o 3306) al arrancar el entorno de desarrollo** `[Tolerable (3) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Insignificante (1) porque un puerto local ocupado (8080 o 3306) se resuelve en segundos deteniendo la instancia previa o liberando el proceso; Probabilidad Ocasional (3) al levantar y reiniciar repetidamente Spring Boot y MySQL durante el desarrollo.
  - **Plan de contingencia:** Identificar y detener el proceso previo que ocupa el puerto (`netstat` / Administrador de tareas) o arrancar Spring Boot temporalmente en otro puerto (`--server.port=8081`).

- **Riesgo 56: Desfase puntual de contadores documentales entre páginas de la Wiki y archivos del repositorio** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque un desfase temporal entre cifras de la Wiki y documentos del repositorio no afecta al software desplegado; Probabilidad Ocasional (3) al mantenerse sincronizados README, Wiki, catálogo de HUs, pruebas y memoria final.
  - **Plan de contingencia:** Tomar como fuente única de verdad los documentos del repositorio (`README.md`, `DOCUMENTO_HISTORIAS_DE_USUARIO.html`, `PruebasUnitariasTest`) y actualizar las cifras en la Wiki al cierre de sesión.

- **Riesgo 58: Uso de distintos alias locales de Git por un mismo integrante dificultando el conteo directo de autoría** `[Tolerable (3) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Insignificante (1) porque usar distintos alias locales de Git solo dificulta el recuento automático de commits por autor sin afectar al código; Probabilidad Ocasional (3) cuando un desarrollador trabaja desde más de un ordenador.
  - **Plan de contingencia:** Unificar `git config user.name` y `git config user.email` en todos los equipos del integrante y mapear sus alias en el recuento de autoría de la memoria final.

- **Riesgo 59: Ruptura de integridad referencial en MySQL al intentar eliminar mecánicos o materiales con historial de reparaciones asociado** `[Baja (6) — Estado: Mitigado]`
  - **Justificación de valoración:** Repercusión Seria (3) porque eliminar directamente un mecánico, material, cliente o vehículo con historial provocaría errores de clave foránea en MySQL; Probabilidad Remota (2) tras implementarse validaciones previas de integridad referencial y protección de bajas en HU #59–#61 (estado Mitigado).
  - **Plan de contingencia:** Bloquear la eliminación desde servicio devolviendo un mensaje claro de que tiene historial asociado y ofrecer la baja lógica o desactivación en su lugar.

- **Riesgo 60: Caché del navegador sirviendo hojas de estilo o scripts antiguos inmediatamente después de un redespliegue** `[Baja (6) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque el uso de CSS o JS antiguos desde la caché del navegador tras un redespliegue se corrige con una recarga forzada; Probabilidad Ocasional (3) inmediatamente después de publicarse cambios visuales en Azure.
  - **Plan de contingencia:** Indicar recarga forzada (`Ctrl+F5`) tras el redespliegue o añadir un parámetro de versión en la importación de `styles.css` y `app.js` (`?v=...`).

- **Riesgo 61: Interrupción temporal del proveedor externo de correo impidiendo el envío de avisos por email** `[Tolerable (4) — Estado: Activo]`
  - **Justificación de valoración:** Repercusión Menor (2) porque la indisponibilidad temporal del proveedor de correo externo solo retrasa avisos por email sin detener las reparaciones ni la consulta por localizador; Probabilidad Remota (2) al depender de un servicio SMTP estándar con disponibilidad alta.
  - **Plan de contingencia:** Mantener operativa la aplicación (citas, seguimiento por localizador y notificaciones internas en panel) y activar el registro en consola/reintento hasta que el SMTP vuelva a responder.

---

## 5. Seguimiento Histórico: Riesgos Mitigados y Cerrados (Sprints 1–6)

Durante el desarrollo se implementaron medidas técnicas y de proceso definitivas (migración a MySQL, fijación de dependencias Maven, contratación de tarifas de pago de herramientas de IA, cifrado BCrypt, control RBAC en 76 endpoints, persistencia binaria de imágenes, validaciones de archivos y redondeo económico, control de expiración de códigos y blindaje de integridad referencial) que mitigaron (**14 riesgos**, reduciendo notablemente su probabilidad sin desaparecer al completo) o cerraron (**3 riesgos**, vinculados a hitos ya completados en su totalidad) los **17 riesgos** del catálogo que actualmente figuran fuera de estado activo:

**Tabla 6: Evolución completa de riesgos mitigados (14) y cerrados (3)**

| ID | Riesgo Mitigado / Cerrado | Valoración Inicial | Valoración Actual y Estado | Acción de Mitigación y Justificación de Estado |
|:---:|---|:---:|:---:|---|
| **R1** | Agotamiento de la cuota de memoria RAM asignada a la base de datos en memoria (H2) | Alta (12) — Seria (3) $\times$ Probable (4) | **Tolerable (3) — Cerrado** *(3 $\times$ 1)* | Migración completa de H2 en memoria a MySQL persistente (`tallerdb` en local y Azure Database for MySQL), eliminando por completo el riesgo al dejar de depender de memoria volátil. |
| **R2** | Incompatibilidades de ejecución de la aplicación entre los distintos entornos locales de desarrollo | Media (9) — Seria (3) $\times$ Ocasional (3) | **Baja (6) — Mitigado** *(3 $\times$ 2)* | Estandarización del entorno en Java 17 (JDK 17), inclusión de Maven Wrapper (`backend/apache-maven-3.9.6`) y configuración documentada en `README.md` y `application.properties`. |
| **R4** | Tener problemas técnicos puntuales al migrar el esquema a MySQL | Alta (12) — Crítica (4) $\times$ Ocasional (3) | **Baja (4) — Cerrado** *(4 $\times$ 1)* | Esquema MySQL (`tallerdb`) completamente migrado, validado y operativo tanto en local como en Azure Database for MySQL. |
| **R14** | Agotamiento prematuro de tokens IA (IT) | Intolerable (20) — Crítica (4) $\times$ Frecuente (5) | **Alta (12) — Mitigado** *(4 $\times$ 3)* | Contratación de tarifas de pago de herramientas de IA en los equipos de varios integrantes, junto con prompts acotados y reserva de modelos avanzados para tareas complejas. |
| **R18** | Imprecisiones de redacción inicial en historias de usuario | Media (9) — Seria (3) $\times$ Ocasional (3) | **Tolerable (3) — Mitigado** *(3 $\times$ 1)* | Catálogo completo de 46 Historias de Usuario redactadas y detalladas bajo criterio INVEST y Criterios de Aceptación verificados en `DOCUMENTO_HISTORIAS_DE_USUARIO.html`, sin previsión de nuevas HUs. |
| **R21** | Dudas iniciales sobre el alcance funcional exacto del taller | Alta (12) — Crítica (4) $\times$ Ocasional (3) | **Baja (4) — Cerrado** *(4 $\times$ 1)* | Catálogo funcional de 46/46 Historias de Usuario cerrado, verificado frente al código implementado tras las RRTTFF y en estado `Done`. |
| **R24** | Ataques externos o manipulación malintencionada sobre la aplicación pública desplegada en Azure | Alta (12) — Crítica (4) $\times$ Ocasional (3) | **Media (8) — Mitigado** *(4 $\times$ 2)* | Implementación de cifrado irreversible BCrypt (HU #64) y del interceptor `AuthSecurityInterceptor` con tokens Bearer y `@RequiereRol` en los 76 endpoints internos (HU #65). |
| **R28** | Inconsistencias de usabilidad entre paneles de usuario | Media (9) — Seria (3) $\times$ Ocasional (3) | **Baja (6) — Mitigado** *(3 $\times$ 2)* | Construcción de los cuatro paneles (cliente, recepcionista, mecánico y administrador) sobre bases visuales y funcionales comunes (`styles.css`, `theme.js` y modales compartidos en `app.js`). |
| **R30** | Deficiencias o cambios de versión en librerías externas de Maven | Baja (6) — Menor (2) $\times$ Ocasional (3) | **Tolerable (4) — Mitigado** *(2 $\times$ 2)* | Fijación de versiones exactas de Spring Boot (3.2.4) y de todas las dependencias en `backend/pom.xml`, verificadas en compilación y sin actualizaciones pendientes. |
| **R35** | Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure) | Media (8) — Menor (2) $\times$ Probable (4) | **Tolerable (2) — Mitigado** *(2 $\times$ 1)* | Almacenamiento binario `LONGBLOB` directamente en MySQL servido vía API (HU #66), eliminando la dependencia del sistema de archivos efímero de Azure App Service. |
| **R36** | Acceso no autorizado a operaciones internas por falta de control de roles en endpoints del servidor | Alta (12) — Crítica (4) $\times$ Ocasional (3) | **Media (8) — Mitigado** *(4 $\times$ 2)* | Blindaje de los 76 endpoints internos mediante `AuthSecurityInterceptor` y `@RequiereRol` (HU #65), verificado con pruebas negativas RBAC en `PruebasUnitariasTest`. |
| **R47** | Exposición o pérdida de confidencialidad de datos personales y fiscales (clientes, vehículos y facturas) almacenados en la nube (Azure MySQL) | Intolerable (16) — Crítica (4) $\times$ Probable (4) | **Alta (12) — Mitigado** *(4 $\times$ 3)* | Externalización de credenciales en variables de entorno fuera de Git, cifrado BCrypt (HU #64), protección de 76 endpoints con `@RequiereRol` (HU #65), localizadores opacos de 8 caracteres y DTOs sin datos sensibles. |
| **R49** | Errores no controlados en el servidor al procesar archivos multimedia malformados o superiores a 10 MB | Baja (6) — Menor (2) $\times$ Ocasional (3) | **Tolerable (4) — Mitigado** *(2 $\times$ 2)* | Limitación del tamaño máximo a 10 MB (`spring.servlet.multipart`) y validación de tipo y contenido tanto en frontend como en backend (HU #18 y HU #66). |
| **R51** | Discrepancias de céntimos por redondeo en cálculos encadenados de margen comercial e IVA (21 %) | Baja (6) — Menor (2) $\times$ Ocasional (3) | **Tolerable (4) — Mitigado** *(2 $\times$ 2)* | Estandarización del redondeo económico de margen comercial (15 %) e IVA (21 %) y verificación automatizada en la suite `PruebasUnitariasTest`. |
| **R53** | Desincronización temporal o fallo en la expiración del código de 6 dígitos bloqueando el restablecimiento de contraseñas | Tolerable (3) — Insignificante (1) $\times$ Ocasional (3) | **Tolerable (2) — Mitigado** *(1 $\times$ 2)* | Comprobación y validación estricta de la lógica de caducidad temporal y regeneración instantánea del código de 6 dígitos en `RecuperacionPasswordService`. |
| **R54** | Diferencias de sensibilidad a mayúsculas en rutas de archivos entre entornos locales Windows y contenedor Linux en Azure | Alta (12) — Crítica (4) $\times$ Ocasional (3) | **Media (8) — Mitigado** *(4 $\times$ 2)* | Empaquetado de los recursos estáticos del frontend dentro del JAR mediante Maven y traslado de fotografías de incidencias a columnas `LONGBLOB` en MySQL, eliminando dependencias de rutas de disco locales. |
| **R59** | Ruptura de integridad referencial en MySQL al intentar eliminar mecánicos o materiales con historial de reparaciones asociado | Media (9) — Seria (3) $\times$ Ocasional (3) | **Baja (6) — Mitigado** *(3 $\times$ 2)* | Implementación de validaciones previas de integridad referencial y protección de bajas para empleados, materiales, clientes y vehículos con historial asociado (HU #59–#61). |
