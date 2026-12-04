Esta es la página recopilatoria oficial con **todo el Plan de Gestión de Riesgos** de nuestro proyecto **MotorFlow**, sincronizada al 100 % con los archivos oficiales del repositorio tras las **Revisiones Técnicas Formales (RRTTFF)**.

> - **[📂 Ver carpeta `Gestión_de_riesgos/` en el repositorio](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Gesti%C3%B3n_de_riesgos)**
> - **[📄 Abrir PDF `GESTION_DE_RIESGOS_RELEVANTES.pdf`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Gesti%C3%B3n_de_riesgos/GESTION_DE_RIESGOS_RELEVANTES.pdf)**
> - **[📊 Ver matriz completa `ANALISIS_DE_RIESGOS.xlsx`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Gesti%C3%B3n_de_riesgos/ANALISIS_DE_RIESGOS.xlsx)**

---

## 1. Priorización de riesgos relevantes (Pareto 80/20: 12 de 60 riesgos — 20,0 %)

Identificamos **60 riesgos potenciales** (`R1` a `R61`, habiéndose eliminado `R32` tras acuerdo en las RRTTFF por quedar cubierto en otros riesgos) y los clasificamos según su repercusión y probabilidad ($\text{Puntos} = \text{Repercusión} \times \text{Probabilidad}$) aplicando la **Tabla 1**. Fijando la **línea de corte en una exposición $\ge 12$ puntos**, resultan exactamente **12 riesgos relevantes (20,0 % exacto del catálogo — principio de Pareto 80/20)** —destacados en **negrita** en la Tabla 2— que concentran los riesgos de importancia *Intolerable* y *Alta* y reciben tratamiento individualizado RSGR.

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
| 1 | Quedarnos sin espacio en la RAM para la base de datos H2 | Seria | 3 | Improbable | 1 | Tolerable | 3 |
| 2 | Fallos de la aplicación en alguno de nuestros ordenadores | Seria | 3 | Remota | 2 | Baja | 6 |
| **3** | **Modificar código en local sin actualizar previamente el repositorio (git pull) ni coordinarse en GitHub, provocando conflictos de fusión o pérdida de cambios** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 4 | Tener problemas técnicos puntuales al migrar el esquema a MySQL | Crítica | 4 | Improbable | 1 | Baja | 4 |
| **5** | **Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende)** | Crítica | 4 | Frecuente | 5 | **Intolerable** | **20** |
| **6** | **Errores en la conexión e integración entre el backend y el frontend** | Catastrófica | 5 | Ocasional | 3 | **Alta** | **15** |
| 7 | Introducción de entradas y datos con formato incorrecto en formularios | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 8 | Retrasos leves al cerrar tareas secundarias de un Sprint | Menor | 2 | Ocasional | 3 | Baja | 6 |
| **9** | **Falta de comunicación entre los miembros del equipo** | Crítica | 4 | Frecuente | 5 | **Intolerable** | **20** |
| 10 | Indisponibilidad puntual de algún miembro del equipo | Seria | 3 | Ocasional | 3 | Media | 9 |
| 11 | Pérdida temporal de acceso o credenciales personales de GitHub | Seria | 3 | Remota | 2 | Baja | 6 |
| 12 | Perder sesiones presenciales por huelgas o cierres de facultad | Menor | 2 | Improbable | 1 | Tolerable | 2 |
| 13 | No poder trabajar por corte eléctrico o caída prolongada de red doméstica | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| **14** | **Fundir el presupuesto de IT (tokens IA) demasiado pronto** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 15 | Estar enfermos el día de una entrega o revisión presencial | Seria | 3 | Remota | 2 | Baja | 6 |
| 16 | No tener el ordenador cuando haya que trabajar en clase | Seria | 3 | Ocasional | 3 | Media | 9 |
| **17** | **Subida de código defectuoso o sin probar por parte de un compañero que impida el funcionamiento del proyecto (incompatibilidades, regresiones o bloqueos)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 18 | Imprecisiones de redacción inicial en historias de usuario | Seria | 3 | Ocasional | 3 | Media | 9 |
| 19 | Desactualización temporal de tablas auxiliares de riesgos | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 20 | Desajustes menores de formato en actas de ceremonias Scrum | Menor | 2 | Probable | 4 | Media | 8 |
| 21 | Dudas iniciales sobre el alcance funcional exacto del taller | Seria | 3 | Ocasional | 3 | Media | 9 |
| 22 | Dedicar demasiado tiempo a detalles estéticos secundarios | Menor | 2 | Probable | 4 | Media | 8 |
| **23** | **Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías, provocando sobrecompromiso, retrasos, mala planificación o pérdida de calidad** | Seria | 3 | Probable | 4 | **Alta** | **12** |
| **24** | **Ataques externos o manipulación malintencionada sobre la aplicación pública desplegada en Azure antes de blindar sesiones y accesos** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 25 | Sustracción o avería física grave del ordenador portátil de un integrante | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| 26 | Estimaciones iniciales optimistas en tareas nuevas | Seria | 3 | Ocasional | 3 | Media | 9 |
| **27** | **Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto (independientemente de que funcione o no), provocando retrabajo o desviaciones** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 28 | Inconsistencias menores de usabilidad entre paneles de usuario | Seria | 3 | Ocasional | 3 | Media | 9 |
| 29 | Incorporación de nuevos requisitos operativos al avanzar los sprints | Seria | 3 | Ocasional | 3 | Media | 9 |
| 30 | Deficiencias o cambios de versión en librerías externas de Maven | Menor | 2 | Probable | 4 | Media | 8 |
| 31 | Lentitud puntual de respuesta en consultas pesadas (arranque en frío) | Seria | 3 | Ocasional | 3 | Media | 9 |
| 33 | No acabar el proyecto para la entrega final | Catastrófica | 5 | Remota | 2 | Media | 10 |
| 34 | Emergencia sanitaria o fuerza mayor generalizada | Seria | 3 | Improbable | 1 | Tolerable | 3 |
| **35** | **Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure)** | Seria | 3 | Probable | 4 | **Alta** | **12** |
| **36** | **Acceso no autorizado a operaciones internas por falta de control de roles en endpoints del servidor** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 37 | Tener la base de datos alojada en una región europea lejana generando ligera latencia de red | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 38 | Extensiones del navegador (adblockers o traductores) alterando peticiones o textos en pruebas locales | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 39 | Desajuste de zona horaria (UTC vs CET) en la visualización de fechas y horas de citas | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| 40 | Límite diario de envíos o filtro de spam en el servidor SMTP durante pruebas de correo | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 41 | Fallos, caídas o mantenimientos en plataformas externas (GitHub, Azure u otros servicios) que interrumpan temporalmente el despliegue | Seria | 3 | Remota | 2 | Baja | 6 |
| 42 | Falta de adaptación visual en resoluciones móviles muy reducidas o navegadores obsoletos | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 43 | Caducidad o revocación accidental de variables de entorno o secretos de despliegue en Azure (SMTP, BD) | Seria | 3 | Remota | 2 | Baja | 6 |
| 44 | Saturación puntual de conexiones simultáneas en el plan básico de la base de datos en la nube | Seria | 3 | Remota | 2 | Baja | 6 |
| 45 | Borrado accidental de registros de demostración durante sesiones de prueba en vivo | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 46 | Diferencias menores de paginación al exportar documentos HTML a PDF entre distintos sistemas operativos | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| **47** | **Exposición o pérdida de confidencialidad de datos personales y fiscales (clientes, vehículos y facturas) almacenados en la nube (Azure MySQL)** | Crítica | 4 | Ocasional | 3 | **Alta** | **12** |
| 48 | Extravío del código localizador de 8 caracteres por parte de un cliente sin cuenta registrada | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 49 | Intento de subida de fotografías en formatos no soportados o superiores al límite de 10 MB desde móvil | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 50 | Solicitud simultánea de dos clientes sobre la última plaza libre de una misma franja horaria de cita previa | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 51 | Discrepancias de céntimos por redondeo en cálculos encadenados de margen comercial e IVA (21 %) | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 52 | Inestabilidad puntual de la red Wi-Fi universitaria (eduroam) durante sesiones presenciales de equipo | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 53 | Expiración del código temporal de 6 dígitos antes de que el cliente complete la recuperación de contraseña | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| 54 | Diferencias de sensibilidad a mayúsculas en rutas de archivos entre entornos locales Windows y contenedor Linux en Azure | Seria | 3 | Remota | 2 | Baja | 6 |
| 55 | Conflicto local de puertos ocupados (8080 o 3306) al arrancar el entorno de desarrollo | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| 56 | Desfase puntual de contadores documentales entre páginas de la Wiki y archivos del repositorio | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 57 | Agotamiento anticipado de créditos de Azure for Students antes de finalizar el periodo de evaluación | Seria | 3 | Remota | 2 | Baja | 6 |
| 58 | Uso de distintos alias locales de Git por un mismo integrante dificultando el conteo directo de autoría | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 59 | Intento de baja de un mecánico o material que mantiene órdenes de reparación o historial contable asociado | Seria | 3 | Remota | 2 | Baja | 6 |
| 60 | Caché del navegador sirviendo hojas de estilo o scripts antiguos inmediatamente después de un redespliegue | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 61 | Interrupción temporal del proveedor externo de correo impidiendo el envío de avisos por email | Menor | 2 | Remota | 2 | Tolerable | 4 |

---

## 2. Reducción, Supervisión y Gestión del Riesgo (RSGR)

A continuación se detalla el plan proactivo de **Reducción**, **Supervisión (con indicadores objetivos y medibles)** y **Gestión / Contingencia** para cada uno de los **12 riesgos relevantes**:

### Riesgo 3: Modificar código en local sin actualizar previamente el repositorio (git pull) ni coordinarse en GitHub, provocando conflictos de fusión o pérdida de cambios.
* **Justificación de valoración:** Repercusión Crítica (4) porque un conflicto o sobrescritura en main bloquea a todo el equipo y puede hacer perder horas de trabajo; Probabilidad Ocasional (3) al trabajar cinco personas sobre el mismo repositorio.
* **Reducción:** Obligar a todos los integrantes a ejecutar git pull justo antes de empezar a programar en local, avisar en el canal del equipo qué archivos se van a editar y hacer git push al terminar la sesión.
* **Supervisión:** Verificación de sincronización al inicio de cada sesión y recuento de conflictos en git log (indicador objetivo: > 1 commit de resolución de conflictos por sprint o detección de ficheros sobrescritos).
* **Gestión:** Guardar temporalmente los cambios locales (git stash), sincronizar la rama main con git pull y fusionar manualmente los bloques afectados junto al compañero implicado comprobando que nada se pierda.

### Riesgo 5: Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende).
* **Justificación de valoración:** Repercusión Crítica (4) porque introducir código que falla o nadie entiende degrada la calidad y rompe flujos del taller; Probabilidad Frecuente (5) por el uso intensivo de IA generativa durante el desarrollo.
* **Reducción:** Revisión cruzada entre compañeros, compilación y ejecución local obligatoria de pruebas unitarias, prohibiendo subir a main código generado por IA que falle o que su autor no sepa explicar línea a línea.
* **Supervisión:** Ejecución de la suite JUnit 5 antes de cada push y muestreo en reunión semanal donde cada autor explica sus commits (indicador objetivo: > 0 tests fallidos o >= 1 bloque de código cuya lógica el autor no sepa justificar).
* **Gestión:** Detener la subida del cambio afectado y realizar una sesión inmediata en pareja para depurar, simplificar o reescribir manualmente la lógica hasta comprenderla por completo y dejar todos los tests en verde.

### Riesgo 6: Errores en la conexión e integración entre el backend y el frontend.
* **Justificación de valoración:** Repercusión Catastrófica (5) porque un fallo de integración entre frontend y API REST deja inoperativa toda la aplicación; Probabilidad Ocasional (3) al evolucionar en paralelo DTOs, CORS y vistas.
* **Reducción:** Pactar y documentar previamente los contratos de la API REST (rutas, DTOs JSON, cabeceras CORS y códigos HTTP) antes de conectar las pantallas HTML/JS.
* **Supervisión:** Comprobación de llamadas fetch en consola del navegador y registro del servidor tras cada integración (indicador objetivo: >= 1 respuesta HTTP 400/500 o bloqueo CORS en los flujos principales).
* **Gestión:** Sesión conjunta inmediata entre los responsables de backend y frontend para alinear nombres de campos en los DTOs, configuración CORS y manejo de respuestas JSON.

### Riesgo 9: Falta de comunicación entre los miembros del equipo.
* **Justificación de valoración:** Repercusión Crítica (4) porque la falta de coordinación genera duplicidades y bloqueos entre capas; Probabilidad Frecuente (5) al compaginar la asignatura con el resto de clases y horarios distintos.
* **Reducción:** Centralizar los avisos en un único canal de mensajería del equipo y mantener actualizado el estado real de las tarjetas en el tablero de GitHub Projects.
* **Supervisión:** Control periódico de actividad en el canal común y en el tablero Kanban (indicador objetivo: >= 1 integrante que supere 48 horas sin reportar avances/bloqueos o con tarjetas desactualizadas al cierre semanal).
* **Gestión:** Convocatoria inmediata de reunión breve de sincronización para desbloquear dependencias y reequilibrar el reparto de tareas del Sprint.

### Riesgo 14: Fundir el presupuesto de IT (tokens IA) demasiado pronto.
* **Justificación de valoración:** Repercusión Crítica (4) porque quedarse sin cuota de IA frena el ritmo en fases clave; Probabilidad Ocasional (3) si se abusa de modelos avanzados sin acotar el contexto.
* **Reducción:** Reservar los modelos avanzados para tareas complejas de arquitectura o depuración y redactar prompts breves, estructurados y con el contexto estrictamente necesario.
* **Supervisión:** Revisión semanal del consumo acumulado en los paneles de uso de las herramientas de IA (indicador objetivo: superación del 80 % de la cuota semanal disponible antes del cierre del Sprint).
* **Gestión:** Contratar temporalmente las tarifas de pago de las compañías proveedoras de IA para disponer de capacidad adicional garantizada en los tramos críticos del proyecto.

### Riesgo 17: Subida de código defectuoso o sin probar por parte de un compañero que impida el funcionamiento del proyecto (incompatibilidades, regresiones o bloqueos).
* **Justificación de valoración:** Repercusión Crítica (4) porque subir código sin compilar o sin pasar tests rompe main para los cinco miembros; Probabilidad Ocasional (3) en entregas rápidas previas a cierre de sprint.
* **Reducción:** Prohibir terminantemente subir cambios a main sin haber verificado antes en local que el backend compila (mvn test) y que los flujos afectados funcionan sin errores.
* **Supervisión:** Comprobación del estado de compilación y pruebas en local y en el workflow de GitHub Actions tras cada push (indicador objetivo: >= 1 build roto en main o >= 1 test unitario fallido).
* **Gestión:** Revertir de inmediato el commit defectuoso mediante git revert para restaurar la estabilidad de main y corregir el fallo en local junto al autor antes de volver a publicar.

### Riesgo 23: Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías, provocando sobrecompromiso, retrasos, mala planificación o pérdida de calidad.
* **Justificación de valoración:** Repercusión Seria (3) porque estimar mal o saltarse ceremonias provoca sobrecompromiso y retrasos recuperables; Probabilidad Probable (4) al ser nuestro primer proyecto aplicando Scrum de forma completa.
* **Reducción:** Estudiar y consensuar las guías de Scrum (criterio INVEST, escala de tallas en tardes/horas y Definition of Done) y realizar apoyo técnico cruzado antes de abordar cada Sprint.
* **Supervisión:** Contraste cuantitativo entre planificación y entrega en cada Sprint Review (indicador objetivo: desviación > 25 % entre el esfuerzo planificado y el completado, o >= 2 historias que requieran dividirse a mitad de Sprint o carezcan de issues enlazados).
* **Gestión:** Recalibrar la escala de estimación con datos históricos de velocidad, dividir épicas mediante Splitting y asignar tutoría interna en pareja sobre la tecnología o ceremonia afectada.

### Riesgo 24: Ataques externos o manipulación malintencionada sobre la aplicación pública desplegada en Azure antes de blindar sesiones y accesos.
* **Justificación de valoración:** Repercusión Crítica (4) porque la aplicación está expuesta públicamente en Azure y un ataque comprometería la integridad del servicio; Probabilidad Ocasional (3) al existir rutas abiertas antes de completar el blindaje.
* **Reducción:** Priorizar el cifrado irreversible de contraseñas con BCrypt (HU #64), la validación de sesiones/tokens y permisos por rol en el servidor (HU #65) y la configuración estricta de CORS.
* **Supervisión:** Ejecución de pruebas de seguridad automatizadas y peticiones sin token contra rutas protegidas tras cada despliegue en Azure (indicador objetivo: >= 1 endpoint interno que responda 200 OK en lugar de 401/403 ante peticiones no autenticadas).
* **Gestión:** Bloquear o restringir inmediatamente el endpoint expuesto, revocar las sesiones activas en memoria, desplegar el parche de autorización en Azure y verificar los registros de actividad.

### Riesgo 27: Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto (independientemente de que funcione o no), provocando retrabajo o desviaciones.
* **Justificación de valoración:** Repercusión Crítica (4) porque aunque el código compile, si no cumple la arquitectura o criterios acordados obliga a rehacer trabajo; Probabilidad Ocasional (3) cuando los prompts iniciales son ambiguos.
* **Reducción:** Redactar prompts detallados que incluyan el enunciado de la Historia de Usuario, sus Criterios de Aceptación y las convenciones visuales y arquitectónicas acordadas por el equipo.
* **Supervisión:** Verificación funcional punto por punto contra los Criterios de Aceptación de la HU en local antes de ejecutar git push a main (indicador objetivo: >= 1 criterio de aceptación incumplido o aparición de pantallas/flujos no solicitados en la revisión previa al push).
* **Gestión:** Descartar o refactorizar manualmente en el acto la parte generada que no encaje con el diseño del equipo antes de integrarla en main, refinando el contexto para futuras consultas.

### Riesgo 35: Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure).
* **Justificación de valoración:** Repercusión Seria (3) porque perder las fotos de incidencias afecta a la transparencia con el cliente sin detener el resto del taller; Probabilidad Probable (4) porque Azure App Service reinicia el almacenamiento local efímero en cada despliegue.
* **Reducción:** Sustituir el guardado exclusivo en carpetas locales efímeras del contenedor por persistencia binaria directa en la base de datos MySQL (implementado mediante TDD en la HU #66).
* **Supervisión:** Comprobación de carga de fotografías existentes tras cada nuevo despliegue automático de GitHub Actions en Azure (indicador objetivo: >= 1 imagen previamente subida que devuelva HTTP 404 tras reiniciar el servicio).
* **Gestión:** Servir las fotografías directamente desde la columna binaria persistida en MySQL y permitir al mecánico volver a adjuntar la imagen si se detectase cualquier archivo corrupto.

### Riesgo 36: Acceso no autorizado a operaciones internas por falta de control de roles en endpoints del servidor.
* **Justificación de valoración:** Repercusión Crítica (4) porque permitir operaciones internas sin validar rol expone datos y acciones administrativas; Probabilidad Ocasional (3) mientras se migran endpoints a control estricto en servidor.
* **Reducción:** Incorporar un interceptor HTTP en el backend (AuthSecurityInterceptor y @RequiereRol, HU #65) junto a validaciones de rol en la capa de servicio para exigir token válido y permisos adecuados.
* **Supervisión:** Batería de pruebas unitarias y de seguridad RBAC en JUnit 5 y comprobaciones con clientes HTTP sin credenciales (indicador objetivo: >= 1 prueba RBAC fallida o acceso permitido con rol inferior al requerido).
* **Gestión:** Añadir de inmediato la restricción de rol sobre la ruta afectada, invalidar tokens activos y publicar la corrección automática mediante el pipeline CI/CD.

### Riesgo 47: Exposición o pérdida de confidencialidad de datos personales y fiscales (clientes, vehículos y facturas) almacenados en la nube (Azure MySQL).
* **Justificación de valoración:** Repercusión Crítica (4) porque una fuga de datos personales o fiscales en Azure MySQL supone un fallo grave de privacidad; Probabilidad Ocasional (3) al manejar credenciales en la nube y múltiples endpoints.
* **Reducción:** Externalizar todas las credenciales en variables de entorno de Azure fuera de Git, emplear códigos localizadores aleatorios de 8 caracteres para consultas públicas, cifrar claves con BCrypt y devolver DTOs sin campos sensibles.
* **Supervisión:** Auditoría de respuestas JSON de la API y revisión de ficheros subidos al repositorio en cada Sprint (indicador objetivo: >= 1 secreto/credencial real expuesto en Git o >= 1 endpoint público filtrando DNI, correo, teléfono o hashes de otros clientes).
* **Gestión:** Rotar de inmediato las contraseñas de Azure Database for MySQL, limpiar el historial o endpoint afectado y restringir el acceso de red únicamente a las direcciones autorizadas del App Service.

---

## 3. Resumen ejecutivo y planificación temporal

**Tabla 3: Resumen ejecutivo de gestión de riesgos relevantes**

| ID | Riesgo | Estrategia Principal | Control Scrum | Responsable |
|:---:|---|---|---|---|
| **3** | Modificar en local sin git pull previo | Obligatorio avisar y ejecutar git pull antes de editar | Inicio de sesión / Push | Equipo |
| **5** | Delegar demasiado en IA (código que falla o no se entiende) | Tests en verde y comprensión obligatoria antes de push | Revisión semanal / Push | Equipo |
| **6** | Error de conexión e integración Back-Front | Contratos API REST y DTOs pactados de antemano | Integración continua | Equipo |
| **9** | Falta de comunicación interna | Canal único y actualización continua de GitHub Projects | Seguimiento cada 48 h | Scrum Master / Equipo |
| **14** | Agotar presupuesto de tokens de IA | Prompts acotados y contratación de tarifa de pago si se agotan | Semanal | Equipo |
| **17** | Subida de código defectuoso o sin probar | Prohibido hacer push sin compilar y pasar tests en local | Cada push / CI | Equipo |
| **23** | Desconocimiento de Scrum y estimación | Calibración de velocidad en tardes/horas y tutoría interna | Sprint Planning / Review | Scrum Master / Equipo |
| **24** | Ataques a la app pública desplegada en Azure | Cifrado BCrypt (HU #64) e interceptor de sesión/roles (HU #65) | Despliegue / Sprint 5 | Equipo |
| **27** | Código de IA desajustado a nuestra concepción | Prompts alineados a HU y validación de Criterios antes de push | Pre-push en main | Equipo |
| **35** | Pérdida de fotos por reinicio en Azure | Persistencia permanente de imágenes en MySQL (HU #66) | Cada despliegue en Azure | Equipo |
| **36** | Acceso sin rol a endpoints del servidor | Interceptor de tokens Bearer y anotación @RequiereRol | Suite JUnit / Sprint Review | Equipo |
| **47** | Exposición de datos personales en la nube | Variables de entorno, localizador opaco, DTOs y BCrypt | Revisión de seguridad / CI | Equipo |
