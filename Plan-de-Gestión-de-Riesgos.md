Esta es la página recopilatoria oficial con **todo el Plan de Gestión de Riesgos** de nuestro proyecto **MotorFlow**, sincronizada al 100 % con los archivos oficiales del repositorio (`ANALISIS_DE_RIESGOS.xlsx`, `GESTION_DE_RIESGOS_RELEVANTES.docx` y `GESTION_DE_RIESGOS_RELEVANTES.pdf`).

> - **[📂 Ver carpeta `Gestión_de_riesgos/` en el repositorio](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Gesti%C3%B3n_de_riesgos)**
> - **[📄 Abrir PDF `GESTION_DE_RIESGOS_RELEVANTES.pdf`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Gesti%C3%B3n_de_riesgos/GESTION_DE_RIESGOS_RELEVANTES.pdf)**
> - **[📊 Ver matriz completa `ANALISIS_DE_RIESGOS.xlsx`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Gesti%C3%B3n_de_riesgos/ANALISIS_DE_RIESGOS.xlsx)**

---

## 1. Priorización de riesgos relevantes (Pareto 80/20: 12 de 60 riesgos — 20,0 %)

Identificamos **60 riesgos potenciales** (`R1` a `R61`, habiéndose eliminado `R32` tras acuerdo en las RRTTFF por quedar cubierto en otros riesgos) y los clasificamos según su repercusión y probabilidad ($\text{Puntos} = \text{Repercusión} \times \text{Probabilidad}$) aplicando la **Tabla 1**. Fijando la **línea de corte en una exposición $\ge 12$ puntos**, resultan exactamente **12 riesgos relevantes (20,0 % exacto del catálogo — principio de Pareto 80/20: 3 Intolerables y 9 Altos)** —destacados en **negrita** en la Tabla 2— que reciben tratamiento individualizado RSGR.

**Tabla 1: Rúbrica de Clasificación de Importancia del Riesgo**

| REPERCUSIÓN / PROBABILIDAD | Catastrófica (5) | Crítica (4) | Seria (3) | Menor (2) | Insignificante (1) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **Frecuente (5)** | Intolerable (25) | Intolerable (20) | Intolerable (15) | Alta (10) | Media (5) |
| **Probable (4)** | Intolerable (20) | Intolerable (16) | Alta (12) | Media (8) | Baja (4) |
| **Ocasional (3)** | Alta (15) | Alta (12) | Media (9) | Baja (6) | Tolerable (3) |
| **Remota (2)** | Media (10) | Media (8) | Baja (6) | Tolerable (4) | Tolerable (2) |
| **Improbable (1)** | Media (5) | Baja (4) | Tolerable (3) | Tolerable (2) | Tolerable (1) |

**Tabla 2: Análisis Completo de Riesgos (60 riesgos; en negrita los 12 relevantes $\ge 12$ ptos)**

| NÚMERO | RIESGO | REPERCUSIÓN | VALOR | PROBABILIDAD | VALOR | IMPORTANCIA | PUNTOS |
|:---:|---|---|:---:|---|:---:|:---:|:---:|
| 1 | Agotamiento de la cuota de memoria RAM asignada a la base de datos en memoria (H2) | Seria | 3 | Improbable | 1 | Tolerable | 3 |
| 2 | Incompatibilidades de ejecución de la aplicación entre los distintos entornos locales de desarrollo | Seria | 3 | Remota | 2 | Baja | 6 |
| **3** | **Modificar código en local sin actualizar previamente el repositorio (git pull) ni coordinarse en GitHub, así como olvidar subir los cambios realizados (git push), provocando conflictos de fusión o pérdida de cambios** | Seria | 3 | Frecuente | 5 | **Intolerable** | **15** |
| 4 | Tener problemas técnicos puntuales al migrar el esquema a MySQL | Crítica | 4 | Improbable | 1 | Baja | 4 |
| **5** | **Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende)** | Crítica | 4 | Frecuente | 5 | **Intolerable** | **20** |
| **6** | **Errores en la conexión e integración entre el backend y el frontend** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| **7** | **Fallos en la validación o sanitización de entradas en formularios permitiendo persistir datos malformados** | Seria | 3 | Probable | 4 | **Alta** | **12** |
| 8 | Retrasos leves al cerrar tareas secundarias de un Sprint | Menor | 2 | Ocasional | 3 | Baja | 6 |
| **9** | **Falta de comunicación entre los miembros del equipo** | Crítica | 4 | Probable | 4 | **Intolerable** | **16** |
| 10 | Indisponibilidad puntual de algún miembro del equipo durante la fase de desarrollo | Seria | 3 | Ocasional | 3 | Media | 9 |
| 11 | Pérdida temporal de acceso o credenciales personales de GitHub | Seria | 3 | Remota | 2 | Baja | 6 |
| 12 | Perder sesiones presenciales por huelgas o cierres de facultad | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 13 | No poder trabajar por corte eléctrico o caída prolongada de red doméstica | Seria | 3 | Improbable | 1 | Tolerable | 3 |
| **14** | **Agotamiento prematuro de tokens IA (IT)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 15 | Indisponibilidad de algún integrante en sesiones de presentación | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 16 | Ausencia de ordenador durante las sesiones presenciales | Seria | 3 | Ocasional | 3 | Media | 9 |
| **17** | **Subida de código defectuoso o sin probar por parte de un compañero que impida el funcionamiento del proyecto (incompatibilidades, regresiones o bloqueos)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 18 | Imprecisiones de redacción inicial en historias de usuario | Seria | 3 | Ocasional | 3 | Media | 9 |
| 19 | Desactualización temporal de tablas auxiliares de riesgos | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 20 | Desajustes menores de formato en actas de ceremonias Scrum | Menor | 2 | Probable | 4 | Media | 8 |
| 21 | Dudas iniciales sobre el alcance funcional exacto del taller | Seria | 3 | Improbable | 1 | Tolerable | 3 |
| 22 | Dedicar demasiado tiempo a detalles secundarios | Menor | 2 | Probable | 4 | Media | 8 |
| **23** | **Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías, provocando sobrecompromiso, retrasos, mala planificación o pérdida de calidad** | Seria | 3 | Probable | 4 | **Alta** | **12** |
| 24 | Ataques externos o manipulación malintencionada sobre la aplicación pública desplegada en Azure antes de blindar sesiones y accesos | Crítica | 4 | Remota | 2 | Media | 8 |
| 25 | Sustracción o avería física grave del ordenador portátil de un integrante | Crítica | 4 | Improbable | 1 | Baja | 4 |
| **26** | **Desviaciones del cronograma por estimaciones iniciales imprecisas** | Seria | 3 | Probable | 4 | **Alta** | **12** |
| **27** | **Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto (independientemente de que funcione o no), provocando retrabajo o desviaciones** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 28 | Inconsistencias menores de usabilidad entre paneles de usuario | Seria | 3 | Ocasional | 3 | Media | 9 |
| 29 | Incorporación de nuevos requisitos operativos al avanzar los sprints | Seria | 3 | Ocasional | 3 | Media | 9 |
| 30 | Deficiencias o cambios de versión en librerías externas de Maven | Menor | 2 | Probable | 4 | Media | 8 |
| 31 | Lentitud puntual de respuesta en consultas pesadas (arranque en frío) | Seria | 3 | Ocasional | 3 | Media | 9 |
| 33 | Retrasos críticos que impidan completar el alcance previsto del proyecto para la entrega final | Catastrófica | 5 | Remota | 2 | Media | 10 |
| 34 | Ocurrencia de eventos de fuerza mayor que deriven en paralización de actividades a nivel nacional o global | Crítica | 4 | Improbable | 1 | Baja | 4 |
| 35 | Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure) | Seria | 3 | Improbable | 1 | Tolerable | 3 |
| 36 | Acceso no autorizado a operaciones internas por falta de control de roles en endpoints del servidor | Crítica | 4 | Remota | 2 | Media | 8 |
| 37 | Tener la base de datos alojada en una región europea lejana generando ligera latencia de red | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 38 | Extensiones del navegador (adblockers o traductores) alterando peticiones o textos en pruebas locales | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 39 | Desajuste de zona horaria (UTC vs CET) en la visualización de fechas y horas de citas | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| 40 | Límite diario de envíos o filtro de spam en el servidor SMTP durante pruebas de correo | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 41 | Fallos, caídas o mantenimientos en plataformas externas (GitHub, Azure u otros servicios) que interrumpan temporalmente el despliegue | Seria | 3 | Remota | 2 | Baja | 6 |
| 42 | Falta de adaptación visual en resoluciones móviles muy reducidas o navegadores obsoletos | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 43 | Caducidad o revocación accidental de variables de entorno o secretos de despliegue en Azure (SMTP, BD) | Crítica | 4 | Remota | 2 | Media | 8 |
| 44 | Saturación puntual de conexiones simultáneas en el plan básico de la base de datos en la nube | Seria | 3 | Remota | 2 | Baja | 6 |
| 45 | Borrado accidental de registros de demostración durante sesiones de prueba en vivo | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 46 | Diferencias menores de paginación al exportar documentos HTML a PDF entre distintos sistemas operativos | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| **47** | **Exposición o pérdida de confidencialidad de datos personales y fiscales (clientes, vehículos y facturas) almacenados en la nube (Azure MySQL)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 48 | Incidencias operativas en mostrador por pérdida del código localizador de 8 caracteres sin procedimiento seguro de recuperación | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 49 | Errores no controlados en el servidor al procesar archivos multimedia malformados o superiores a 10 MB | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 50 | Solicitud simultánea de dos clientes sobre la última plaza libre de una misma franja horaria de cita previa | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 51 | Discrepancias de céntimos por redondeo en cálculos encadenados de margen comercial e IVA (21 %) | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 52 | Inestabilidad puntual de la red Wi-Fi universitaria (eduroam) durante sesiones presenciales de equipo | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 53 | Desincronización temporal o fallo en la expiración del código de 6 dígitos bloqueando el restablecimiento de contraseñas | Insignificante | 1 | Remota | 2 | Tolerable | 2 |
| 54 | Diferencias de sensibilidad a mayúsculas en rutas de archivos entre entornos locales Windows y contenedor Linux en Azure | Seria | 3 | Ocasional | 3 | Media | 9 |
| 55 | Conflicto local de puertos ocupados (8080 o 3306) al arrancar el entorno de desarrollo | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| 56 | Desfase puntual de contadores documentales entre páginas de la Wiki y archivos del repositorio | Menor | 2 | Ocasional | 3 | Baja | 6 |
| **57** | **Agotamiento anticipado de créditos de Azure for Students antes de finalizar el periodo de evaluación** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 58 | Uso de distintos alias locales de Git por un mismo integrante dificultando el conteo directo de autoría | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| 59 | Ruptura de integridad referencial en MySQL al intentar eliminar mecánicos o materiales con historial de reparaciones asociado | Seria | 3 | Remota | 2 | Baja | 6 |
| 60 | Caché del navegador sirviendo hojas de estilo o scripts antiguos inmediatamente después de un redespliegue | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 61 | Interrupción temporal del proveedor externo de correo impidiendo el envío de avisos por email | Menor | 2 | Remota | 2 | Tolerable | 4 |

---

## 2. Reducción, Supervisión y Gestión del Riesgo (RSGR)

A continuación se detalla el plan proactivo de **Reducción**, **Supervisión (con indicadores objetivos y medibles)** y **Gestión / Contingencia** para cada uno de los **12 riesgos relevantes**:

### Riesgo 3: Modificar código en local sin actualizar previamente el repositorio (git pull) ni coordinarse en GitHub, así como olvidar subir los cambios realizados (git push), provocando conflictos de fusión o pérdida de cambios.
* **Justificación de valoración:** Repercusión Seria (3) porque provoca conflictos en main que ralentizan al equipo y pueden causar sobrescritura o pérdida de cambios recuperables mediante historial de Git; Probabilidad Frecuente (5) al trabajar cinco personas en paralelo sobre el mismo repositorio (incluyendo sesiones presenciales simultáneas) y existir el riesgo recurrente de olvidar ejecutar git pull antes de editar o git push al terminar.
* **Reducción:** Obligar a todos los integrantes a ejecutar git pull justo antes de empezar a programar en local, avisar en el canal del equipo qué archivos se van a editar y hacer git commit + git push al terminar cada sesión.
* **Supervisión:** Verificación de sincronización al inicio y cierre de cada sesión y recuento de conflictos en git log (indicador objetivo: > 1 commit de resolución de conflictos por sprint o detección de ficheros sobrescritos/sin subir).
* **Gestión:** Guardar temporalmente los cambios locales (git stash), sincronizar la rama main con git pull y fusionar manualmente los bloques afectados junto al compañero implicado comprobando que nada se pierda.

### Riesgo 5: Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende).
* **Justificación de valoración:** Repercusión Crítica (4) porque introducir código que falla o no se entiende degrada la calidad, genera vulnerabilidades y deuda técnica que compromete la estabilidad del sistema y rompe flujos del taller; Probabilidad Frecuente (5) por el acceso constante y uso intensivo de IA generativa durante el desarrollo.
* **Reducción:** Revisión cruzada entre compañeros, compilación y ejecución local obligatoria de las 142 pruebas automatizadas (86 unitarias, 32 de caja negra y 24 de caja blanca), prohibiendo subir a main código generado por IA que falle o que su autor no sepa explicar línea a línea.
* **Supervisión:** Ejecución de la suite JUnit 5 (en local y CI) antes de cada push y muestreo en reunión semanal donde cada autor explica sus commits (indicador objetivo: > 0 tests fallidos o >= 1 bloque de código cuya lógica el autor no sepa justificar).
* **Gestión:** Detener la subida del cambio afectado y realizar una sesión inmediata en pareja para depurar, simplificar o reescribir manualmente la lógica hasta comprenderla por completo y dejar todos los tests en verde.

### Riesgo 6: Errores en la conexión e integración entre el backend y el frontend.
* **Justificación de valoración:** Repercusión Crítica (4) porque un fallo de integración entre frontend y API REST inutiliza módulos clave de la aplicación hasta corregirse; Probabilidad Ocasional (3) al evolucionar en paralelo DTOs, cabeceras de autorización, CORS y vistas.
* **Reducción:** Pactar y documentar previamente los contratos de la API REST (rutas, DTOs JSON, cabeceras Authorization/CORS y códigos HTTP) antes de conectar las pantallas HTML/JS.
* **Supervisión:** Comprobación de llamadas apiFetch en consola del navegador y registro del servidor tras cada integración (indicador objetivo: >= 1 respuesta HTTP 400/401/403/500 inesperada o bloqueo CORS en los flujos principales).
* **Gestión:** Sesión conjunta inmediata entre los responsables de backend y frontend para alinear nombres de campos en los DTOs, configuración CORS/seguridad y manejo de respuestas JSON.

### Riesgo 7: Fallos en la validación o sanitización de entradas en formularios permitiendo persistir datos malformados.
* **Justificación de valoración:** Repercusión Seria (3) porque almacenar datos incompletos o malformados (matrículas, fechas, importes o correos) degrada la integridad del taller y genera errores en facturación o citas; Probabilidad Probable (4) al convivir formularios en JavaScript nativo sin tipado estricto con varios endpoints que reciben mapas genéricos (Map<String, Object>) validados manualmente.
* **Reducción:** Aplicar validación en doble capa: restricciones HTML5/JS en el frontend y anotaciones Jakarta Validation (@Valid) junto con reglas estrictas de negocio en los servicios del backend para rechazar valores nulos, negativos o con formato incorrecto.
* **Supervisión:** Ejecución sistemática de la suite de 142 pruebas automatizadas (que incluye casos negativos, particiones de equivalencia y valores límite de entrada inválida) y comprobación de respuestas HTTP 400 en pruebas manuales de formularios (indicador objetivo: >= 1 dato malformado persistido en MySQL o >= 1 prueba de validación fallida).
* **Gestión:** Añadir de inmediato la regla de validación faltante y su test unitario de regresión, limpiar los registros defectuosos en la base de datos y desplegar el parche en Azure.

### Riesgo 9: Falta de comunicación entre los miembros del equipo.
* **Justificación de valoración:** Repercusión Crítica (4) porque la falta de coordinación genera duplicidad de trabajo y bloqueos entre módulos; Probabilidad Probable (4) al tener horarios distintos y tratarse de un trabajo mayoritariamente asíncrono fuera de las sesiones presenciales.
* **Reducción:** Centralizar los avisos en un único canal de mensajería del equipo y mantener actualizado el estado real de las tarjetas en el tablero de GitHub Projects.
* **Supervisión:** Control periódico de actividad en el canal común y en el tablero Kanban (indicador objetivo: >= 1 integrante que supere 48 horas sin reportar avances/bloqueos o con tarjetas desactualizadas al cierre semanal).
* **Gestión:** Convocatoria inmediata de reunión breve de sincronización para desbloquear dependencias y reequilibrar el reparto de tareas del Sprint.

### Riesgo 14: Agotamiento prematuro de tokens IA (IT).
* **Justificación de valoración:** Repercusión Crítica (4) porque deja al equipo sin una herramienta clave, disminuyendo notablemente el ritmo en fases clave; Probabilidad Ocasional (3) si se abusa de modelos avanzados o se realizan consultas masivas sin optimizar prompts, acotar el contexto o controlar el consumo acumulado.
* **Reducción:** Reservar los modelos avanzados para tareas complejas de arquitectura o depuración y redactar prompts breves, estructurados y con el contexto estrictamente necesario.
* **Supervisión:** Revisión semanal del consumo acumulado en los paneles de uso de las herramientas de IA (indicador objetivo: superación del 80 % de la cuota semanal disponible antes del cierre del Sprint).
* **Gestión:** Contratar temporalmente las tarifas de pago de las compañías proveedoras de IA para disponer de capacidad adicional garantizada en los tramos críticos del proyecto.

### Riesgo 17: Subida de código defectuoso o sin probar por parte de un compañero que impida el funcionamiento del proyecto (incompatibilidades, regresiones o bloqueos).
* **Justificación de valoración:** Repercusión Crítica (4) porque subir código sin compilar o sin pasar tests rompe main para los cinco miembros; Probabilidad Ocasional (3) en entregas rápidas previas a cierre de sprint.
* **Reducción:** Prohibir terminantemente subir cambios a main sin haber verificado antes en local que el backend compila (mvn test) y mantener activa la ejecución automática de los 142 tests (86 unitarios, 32 de caja negra y 24 de caja blanca) en el pipeline de GitHub Actions antes del despliegue a Azure.
* **Supervisión:** Comprobación del estado de compilación y pruebas en local y en el workflow .github/workflows/main_motorflow-app.yml tras cada push (indicador objetivo: >= 1 build roto en main o >= 1 test unitario fallido en CI).
* **Gestión:** Revertir de inmediato el commit defectuoso mediante git revert para restaurar la estabilidad de main y corregir el fallo en local junto al autor antes de volver a publicar.

### Riesgo 23: Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías, provocando sobrecompromiso, retrasos, mala planificación o pérdida de calidad.
* **Justificación de valoración:** Repercusión Seria (3) porque estimar mal o saltarse ceremonias provoca sobrecompromiso y retrasos recuperables; Probabilidad Probable (4) al ser nuestro primer proyecto aplicando Scrum de forma completa.
* **Reducción:** Estudiar y consensuar las guías de Scrum (criterio INVEST, escala de tallas en tardes/horas y Definition of Done) y realizar apoyo técnico cruzado antes de abordar cada Sprint.
* **Supervisión:** Contraste cuantitativo entre planificación y entrega en cada Sprint Review (indicador objetivo: desviación > 25 % entre el esfuerzo planificado y el completado, o >= 2 historias que requieran dividirse a mitad de Sprint o carezcan de issues enlazados).
* **Gestión:** Recalibrar la escala de estimación con datos históricos de velocidad, dividir épicas mediante Splitting y asignar tutoría interna en pareja sobre la tecnología o ceremonia afectada.

### Riesgo 26: Desviaciones del cronograma por estimaciones iniciales imprecisas.
* **Justificación de valoración:** Repercusión Seria (3) porque subestimar historias complejas desplaza tareas entre sprints y reduce el margen disponible para pruebas y documentación final; Probabilidad Probable (4) al tratarse de un desarrollo incremental con nuevos requisitos incorporados tras las revisiones y calibración progresiva de la velocidad.
* **Reducción:** Aplicar la escala consensuada de estimación en tardes/horas, descomponer historias grandes mediante Splitting antes del Sprint Planning y reservar margen de seguridad al final de cada iteración.
* **Supervisión:** Seguimiento de la velocidad real frente a la comprometida en cada Sprint Review y estado de tarjetas en GitHub Projects (indicador objetivo: desviación > 20 % entre esfuerzo estimado y completado en un Sprint o >= 2 historias arrastradas al siguiente).
* **Gestión:** Repriorizar el Sprint Backlog enfocándose en las historias de mayor valor (MoSCoW), redistribuir la carga entre los cinco miembros y ajustar las estimaciones de los sprints restantes con el histórico real.

### Riesgo 27: Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto (independientemente de que funcione o no), provocando retrabajo o desviaciones.
* **Justificación de valoración:** Repercusión Crítica (4) porque aunque el código compile, si no cumple la arquitectura o criterios acordados obliga a rehacer trabajo; Probabilidad Ocasional (3) cuando los prompts iniciales son ambiguos.
* **Reducción:** Redactar prompts detallados que incluyan el enunciado de la Historia de Usuario, sus Criterios de Aceptación y las convenciones visuales y arquitectónicas acordadas por el equipo.
* **Supervisión:** Verificación funcional punto por punto contra los Criterios de Aceptación de la HU en local antes de ejecutar git push a main (indicador objetivo: >= 1 criterio de aceptación incumplido o aparición de pantallas/flujos no solicitados en la revisión previa al push).
* **Gestión:** Descartar o refactorizar manualmente en el acto la parte generada que no encaje con el diseño del equipo antes de integrarla en main, refinando el contexto para futuras consultas.

### Riesgo 47: Exposición o pérdida de confidencialidad de datos personales y fiscales (clientes, vehículos y facturas) almacenados en la nube (Azure MySQL).
* **Justificación de valoración:** Repercusión Crítica (4) porque una fuga de datos personales o fiscales en Azure MySQL supone un fallo grave de privacidad; Probabilidad Ocasional (3) como riesgo residual prioritario en producción al mantener datos reales en la nube, múltiples endpoints de consulta y variables de entorno que requieren vigilancia continua.
* **Reducción:** Externalizar todas las credenciales en variables de entorno de Azure fuera de Git, cifrar contraseñas con BCrypt (HU #64), proteger los 76 endpoints internos con @RequiereRol y token Bearer (HU #65), emplear localizadores opacos de 8 caracteres para consultas públicas y devolver DTOs sin campos sensibles.
* **Supervisión:** Auditoría de respuestas JSON de la API, pruebas de seguridad RBAC y revisión de ficheros subidos al repositorio en cada Sprint (indicador objetivo: >= 1 secreto/credencial real expuesto en Git o >= 1 endpoint público filtrando DNI, correo, teléfono o hashes de otros clientes).
* **Gestión:** Rotar de inmediato las contraseñas de Azure Database for MySQL, revocar sesiones activas, limpiar el historial o endpoint afectado y restringir el acceso de red únicamente a las direcciones autorizadas del App Service.

### Riesgo 57: Agotamiento anticipado de créditos de Azure for Students antes de finalizar el periodo de evaluación.
* **Justificación de valoración:** Repercusión Crítica (4) porque el agotamiento de créditos suspendería Azure App Service y Azure Database for MySQL dejando inaccesible la demo pública durante la evaluación; Probabilidad Ocasional (3) al mantener ambos servicios activos 24/7 con el crédito limitado de Azure for Students durante todo el cuatrimestre.
* **Reducción:** Utilizar planes de nivel básico/gratuito dimensionados al tráfico académico, evitar recursos o instancias duplicadas en Azure y revisar periódicamente el gasto diario estimado.
* **Supervisión:** Consulta semanal del saldo restante y previsión de consumo en el portal de Azure Cost Management (indicador objetivo: saldo restante < 25 % del crédito inicial antes de la fecha de evaluación o pico de gasto diario anómalo).
* **Gestión:** Migrar preventivamente el despliegue a la suscripción de Azure for Students de otro integrante del equipo manteniendo la configuración de arranque y respaldo de MySQL, o ajustar temporalmente la cuota del plan para garantizar disponibilidad en la defensa.

---

## 3. Resumen ejecutivo y planificación temporal

**Tabla 3: Resumen ejecutivo de gestión de riesgos relevantes**

| ID | Riesgo | Estrategia Principal | Control Scrum | Responsable |
|:---:|---|---|---|---|
| **3** | Modificar en local sin git pull previo u olvidar git push | Obligatorio avisar, ejecutar git pull antes de editar y git push al finalizar | Inicio / Cierre sesión | Equipo |
| **5** | Delegar demasiado en IA (código que falla o no se entiende) | Tests en verde y comprensión obligatoria antes de push | Revisión semanal / Push | Equipo |
| **6** | Error de conexión e integración Back-Front | Contratos API REST y DTOs pactados de antemano | Integración continua | Equipo |
| **7** | Fallos de validación o sanitización en formularios | Doble validación (frontend + @Valid/servicios + 142 tests) | Cada push / CI | Equipo |
| **9** | Falta de comunicación interna | Canal único y actualización continua de GitHub Projects | Seguimiento cada 48 h | Scrum Master / Equipo |
| **14** | Agotamiento prematuro de tokens IA (IT) | Prompts acotados y contratación de tarifa de pago si se agotan | Semanal | Equipo |
| **17** | Subida de código defectuoso o sin probar | Compilación/tests locales obligatorios + CI automático (142 tests) | Cada push / CI | Equipo |
| **23** | Desconocimiento de Scrum y estimación | Calibración de velocidad en tardes/horas y tutoría interna | Sprint Planning / Review | Scrum Master / Equipo |
| **26** | Desviaciones del cronograma por estimación | Escala tardes/horas, Splitting y control de velocidad | Sprint Planning / Review | Scrum Master / Equipo |
| **27** | Código de IA desajustado a nuestra concepción | Prompts alineados a HU y validación de Criterios antes de push | Pre-push en main | Equipo |
| **47** | Exposición de datos personales en la nube | Variables de entorno, BCrypt, @RequiereRol, localizador opaco y DTOs | Revisión de seguridad / CI | Equipo |
| **57** | Agotamiento de créditos Azure for Students | Planes básicos y control semanal en Azure Cost Management | Revisión semanal / Release | Equipo |

---

## 4. Seguimiento histórico y riesgos mitigados (Sprints 1–6)

Durante los últimos sprints se aplicaron medidas técnicas definitivas (migración a MySQL, cifrado BCrypt, control RBAC en los 76 endpoints internos y persistencia binaria de imágenes en BD) que redujeron la probabilidad de varios riesgos inicialmente relevantes, haciéndolos salir del Top 12 de Pareto (corte $\ge 12$ ptos):

**Tabla 4: Evolución de riesgos mitigados**

| ID | Riesgo Mitigado | Valoración Inicial | Valoración Actual | Acción de Mitigación Aplicada |
|:---:|---|:---:|:---:|---|
| **R1** | Agotamiento de la cuota de memoria RAM en BD H2 | Alta / Media | **Tolerable (3)** | Migración completa de H2 en memoria a MySQL persistente (tallerdb en local y Azure Database for MySQL). |
| **R24** | Ataques sobre la app pública en Azure antes de blindar accesos | Alta (12) | **Media (8)** | Cifrado irreversible BCrypt (HU #64), tokens Bearer con expiración y control de sesiones/roles en servidor (HU #65). |
| **R35** | Pérdida de imágenes de incidencias por reinicio/despliegue en Azure | Alta (12) | **Tolerable (3)** | Persistencia binaria LONGBLOB directa en MySQL servida vía API (HU #66), eliminando la dependencia del disco efímero. |
| **R36** | Acceso no autorizado por falta de control de roles en endpoints | Alta (12) | **Media (8)** | Interceptor AuthSecurityInterceptor y @RequiereRol aplicados a los 76 endpoints internos + emisión de token en registro (HU #65). |
| **R59** | Ruptura de integridad referencial en MySQL al borrar entidades | Media | **Baja (6)** | Validaciones de integridad referencial previas al borrado de empleados, materiales, clientes y vehículos (HU #59–#61). |
