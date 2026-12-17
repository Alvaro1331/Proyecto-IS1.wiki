# Sprint 5 (Semanas 9–10 · Duración estándar: 2 semanas)

> **Seguimiento de estimación y velocidad (`1 tarde ≈ 3–4 h`):** Cierre completo de las **15 Historias de Usuario ejecutables pendientes hasta ese momento** (operativa avanzada `#7, #8, #19, #20, #21`, CRUD y cancelaciones `#58–#63, #67` y ciberseguridad/persistencia cloud `#64, #65, #66`), ampliación de la batería automatizada hasta **84 pruebas unitarias** y celebración de las **4 sesiones de RRTTFF** (2 realizadas como revisadores y 2 recibidas como revisados).

| Métrica del Sprint 5 | Planificado inicial | Ampliación en Sprint | Coste Real Total | Velocidad Entregada |
| :--- | :---: | :---: | :---: | :---: |
| **Historias Ejecutables (`Done`) + RRTTFF** | 10 HU + 4 RRTTFF | +5 HU (`#58–#61, #67`) + 84 tests | **15 HU cerradas (41/41 acumuladas)** | **15 HU / Sprint + 84 tests** |
| **Esfuerzo en tardes (~3–4 h/tarde)** | **30 tardes-persona** | **+8 tardes-persona** | **38 tardes-persona** | **38 tardes (~7,6 tardes/miembro en 2 semanas)** |

---

## Sprint Planning:
En este sprint, principalmente nos hemos centrado en culminar el desarrollo funcional de cara a la entrega, reforzar la seguridad de la aplicación y preparar todo el repositorio para las Revisiones Técnicas Formales (RTF), teniendo en cuenta tanto las dos revisiones que vamos a realizar como equipo revisor como las dos revisiones que vamos a recibir de otros grupos para detectar posibles mejoras y aplicar los cambios acordados.

Para ello, nos propusimos completar las historias de usuario clave que quedaban pendientes —entre ellas la ordenación por prioridad, el registro cronológico de espera, el temporizador y supervisión de mecánicos, el historial técnico (HU #7, #8, #19, #20 y #21), la seguridad de contraseñas (HU #64), el control de accesos y autenticación en servidor (HU #65) y el almacenamiento permanente de fotografías de incidencias en despliegue (HU #66)— aplicando las reglas de TDD (escribir primero las pruebas, implementar la funcionalidad y ampliar después la batería de tests). Además, planificamos ampliar la suite hasta cubrir la mayoría de historias de usuario y ordenarlas correlativamente según el número de HU para facilitar su consulta en la revisión.

Del mismo modo, orientamos parte del sprint a dejar la documentación y el despliegue en un estado sólido y coherente: unificar y actualizar el catálogo de Historias de Usuario (con su justificación INVEST, criterios de aceptación, prioridad, tamaño y estado real), revisar la Gestión de Riesgos, actualizar el README.md, eliminar duplicidades entre frontend y backend y crear la estructura de carpetas de Revisiones (Revisadores y Revisados) para centralizar las actas de las cuatro sesiones de RTF del sprint.

## Sprint:

Durante los primeros días del sprint (a partir del martes 17) focalizamos gran parte de nuestros esfuerzos en formalizar el documento recopilatorio de Historias de Usuario bajo el criterio INVEST (en HTML y PDF) para las RRTTFF y en implementar las funcionalidades operativas del taller (HU #7, #8, #19, #20 y #21) junto con sus pruebas unitarias. A continuación, dimos un paso importante en ciberseguridad desarrollando la HU #64 para cifrar todas las contraseñas con BCrypt, exigir una fortaleza mínima y migrar las credenciales heredadas sin perder acceso, además de actualizar la Gestión de Riesgos y el README.md.

En la segunda mitad del sprint nos centramos en pulir la arquitectura, el despliegue real en Azure y la eliminación de duplicidades entre frontend y backend. Corregimos el envío de notificaciones a clientes para que la URL base se resuelva dinámicamente sin depender de localhost, ajustamos la configuración global de CORS y reforzamos la seguridad del servidor implementando la HU #65 (sesiones con token Bearer y control de acceso por roles mediante @RequiereRol). Asimismo, desarrollamos la HU #66 siguiendo estrictamente TDD: primero creamos las pruebas unitarias para validar el guardado binario de imágenes en base de datos, después implementamos la persistencia en IncidenciaReparacion (evitando así la pérdida de fotos al reiniciar o redesplegar el contenedor de Azure) y, por último, ampliamos y reordenamos toda la suite hasta alcanzar 84 pruebas unitarias ordenadas por Historia de Usuario, actualizando tanto el documento HTML/PDF de pruebas como el de historias de usuario.

Durante esta fase técnica tuvimos un pequeño problema con los endpoints al apoyarnos en la IA, pero no hubo apenas dificultad en resolverlo gracias al correcto funcionamiento de GitHub como control de versiones, que nos permitió revisar los cambios entre commits, localizar exactamente qué faltaba y dejar el build, el despliegue y las pruebas funcionando sin complicaciones.

Por último, de cara a la recta final del sprint dedicada a las Revisiones Técnicas Formales, dejamos preparada la carpeta `Revisiones` dividida en `Revisadores` y `Revisados`, incorporando las actas emitidas como revisadores y preparando la recepción e integración de las actas como revisados, así como nuestra checklist y documentos de valor.


## Sprint Review:

En este quinto sprint hemos cumplido con creces los objetivos marcados en el Sprint Planning, cerrando el conjunto principal de funcionalidades operativas del taller, reforzando la seguridad y la arquitectura de producción en Azure, corrigiendo los bugs e incidencias detectadas y completando la fase de Revisiones Técnicas Formales (RRTTFF).

Durante la revisión del incremento hemos verificado las siguientes entregas:

- **Operativa avanzada del taller y seguimiento técnico:**
  - Ordenación dinámica de prioridad de vehículos por orden de llegada, tiempo estimado y uso de piezas (**HU #7**).
  - Registro cronológico de espera de vehículos en estado `PENDIENTE` (**HU #8**).
  - Temporizador interactivo de mano de obra (`Iniciar` / `Pausar` / `Terminar`) con persistencia en servidor y bloqueo de tareas simultáneas (**HU #19**).
  - Supervisión administrativa de tiempos por mecánico con filtros por operario/período y control de acceso RBAC (**HU #20**).
  - Historial técnico de reparaciones concluidas por vehículo en modo solo lectura para mecánicos (**HU #21**).
- **Flujo completo de clientes, citas previas y presupuestos:**
  - Acceso público a la solicitud de citas previas desde la portada (`index.html` y `cita-previa.html`) para clientes sin cuenta.
  - Auto-vinculación automática de las reparaciones existentes al registrarse un cliente con su teléfono (`ClienteService.java`).
  - Gestión presencial o telefónica de presupuestos por parte de recepción y administración para clientes sin cuenta web (**HU #63**).
  - Cancelación definitiva de una reparación tras rechazo de presupuesto mediante el nuevo estado `CANCELADA`, retirando el vehículo de las listas activas sin generar factura (**HU #62**).
- **Gestión integral de entidades y ciclo CRUD del taller (pasadas a `Done`):**
  - Conversión directa de una cita previa confirmada en orden de reparación (**HU #58**).
  - Edición de datos, cambio de rol y baja segura de empleados (**HU #59**).
  - Edición comercial y baja protegida de materiales del inventario (**HU #60**).
  - Edición de datos y baja protegida de fichas de clientes y vehículos (**HU #61**).
  - Edición del perfil personal, cambio seguro de contraseña y datos fiscales desde el área de cliente (**HU #67**).
- **Seguridad y arquitectura preparada para producción:**
  - Cifrado irreversible de contraseñas con **BCrypt**, política mínima de fortaleza y migración automática de credenciales heredadas (**HU #64**).
  - Autenticación por sesión/token Bearer y control de accesos en servidor mediante `@RequiereRol` e interceptor de seguridad (**HU #65**).
  - Almacenamiento permanente de fotografías de incidencias en base de datos para evitar pérdidas tras reinicios o redespliegues en Azure App Service (**HU #66**).
- **Corrección de bugs, incidencias técnicas, deuda técnica y batería de pruebas (TDD):**
  - Resolución de inconsistencias y fallos detectados en el código: eliminación de la doble contabilidad en gastos de Tesorería (`gastosMateriales`), inmutabilidad de facturas ya cerradas/cobradas al modificar tarifas en `ConfiguracionTallerService`, corrección del filtro de «Vehículos en Taller» y selector para coches con más de una reparación, suma del `impactoPrecio` de incidencias en la factura final, sustitución de URLs hardcodeadas a `localhost:8080` en los correos de notificación por resolución dinámica para Azure, eliminación de la duplicación entre `frontend/` y `backend/src/main/resources/static/` (automatizando la copia con `maven-resources-plugin` en `pom.xml`) y actualización del `README.md` al diseño real (azul con modo claro/oscuro y 5 pestañas en recepción).
  - Resolución de la incidencia en la API (`500 Internal Server Error` en `/api/**` al combinar una configuración CORS global en `WebConfig.java` con `.allowedOriginPatterns("*")` y `.allowCredentials(true)` mientras los nueve controladores REST mantenían `@CrossOrigin(origins = "*")` en Spring Boot 3): se localizó el origen con el control de versiones en Git y se corrigió actualizando los controladores a `originPatterns`, dejando el servicio y el despliegue en Azure operativos.
  - Ampliación y reordenación de la suite automatizada en `PruebasUnitariasTest.java` siguiendo TDD hasta alcanzar **84 pruebas unitarias** ordenadas por Historia de Usuario, con su documentación HTML y PDF actualizada.
- **Documentación, Wiki y Revisiones Técnicas Formales (RRTTFF):**
  - Actualización del catálogo de Historias de Usuario bajo criterios INVEST (reflejando el paso a `Done` de todas las historias implementadas), del Plan de Gestión de Riesgos, de la Checklist y creación del nuevo apartado **Revisiones** en la Wiki y la carpeta `Revisiones/` en el repositorio.
  - Realización de las **dos revisiones como equipo revisor** (Proyecto *Better* y Proyecto *RENFE*), cuyas actas PDF están publicadas tanto en `Revisiones/Revisadores/` como en la Wiki, y celebración de las **dos sesiones de revisión recibida como equipo revisado**, dejando pendiente para el Sprint 6 la recepción formal de ambas actas (`Acta_RTF.pdf` y `Revisión del grupo 2.pdf`), su incorporación a `Revisiones/Revisados/` y la ejecución documental completa de sus acuerdos.

---

## Sprint Retrospective:

Tras evaluar nuestro desempeño y dinámica de trabajo como equipo durante este quinto sprint, hemos recogido las siguientes conclusiones:

### Lo que ha salido bien (Qué mantener)

- **Gran organización y ritmo de trabajo del equipo:** hemos sabido repartir con claridad el desarrollo de funcionalidades, las correcciones de bugs, las pruebas TDD, la documentación y las RRTTFF, avanzando en paralelo sin bloqueos hasta completar tanto el alcance previsto como historias adicionales del backlog (`HU #58`–`#61` y `#67`).
- **Aplicación de TDD sin incidencias:** el trabajo en pruebas TDD ha funcionado con normalidad y nos ha dado confianza al desarrollar y ampliar la batería de tests.
- **Gestión ágil de las Revisiones Técnicas Formales:** hemos planificado y completado a tiempo las dos sesiones como revisadores (con sus actas entregadas y subidas a la Wiki) y las dos sesiones en las que hemos sido revisados, a falta únicamente de recibir las actas correspondientes.
- **Apoyo en control de versiones y metodología Scrum:** trabajar con control de versiones y bajo Scrum nos permitió reaccionar rápido ante fallos y dejarlos resueltos en media hora.

### Problemas encontrados (Qué mejorar)

- **Falta de pruebas suficientes antes de dar cambios por cerrados:** en algún tramo del sprint no se probó lo suficiente o nadie revisó a fondo una parte del código antes de avanzar, de modo que hubo fallos que pasaron desapercibidos hasta comprobarlo después. Aun así, gracias al control de versiones y a la dinámica de Scrum, el problema se detectó y quedó solucionado en media hora.
- **Revisión y ampliación de la Gestión de Riesgos:** la gestión de riesgos vuelve a actualizarse y revisarse, pero vemos necesario considerar más riesgos en general para tenerlos mejor contemplados.
- **Desfase temporal al actualizar estados en la Wiki:** varias historias ya terminadas y probadas (`HU #58`–`#61`, `#65`, `#66` y `#67`) quedaron marcadas durante unos días como `Sin iniciar` en las tablas de la Wiki hasta que se sincronizaron al cierre del sprint.

### Compromisos de mejora para el Sprint 6

- **Verificación de extremo a extremo tras cambios transversales:** siempre que modifiquemos configuración global (`pom.xml`, `WebConfig.java`, CORS o interceptores de seguridad), arrancar la aplicación y comprobar manualmente los endpoints principales (`/api/**`) además de pasar los tests unitarios antes de dar el cambio por definitivo.
- **Integrar y atender las actas de las revisiones recibidas:** incorporar a `Revisiones/Revisados/` y a la página `Revisiones` de la Wiki las dos actas en cuanto las recibamos, y priorizar en el Sprint 6 las mejoras o correcciones que se deriven de ellas.
- **Actualizar estados en la Wiki como parte de la *Definition of Done*:** sincronizar en el mismo momento el estado (`Done`) y los contadores de la Wiki y del tablero en cuanto se cierre una Historia de Usuario.