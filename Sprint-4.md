# Sprint 4 (Semanas 7–8 · Duración estándar: 2 semanas)

> **Objetivo del Sprint (*Sprint Goal* medible):** Incorporar el sistema automático de notificaciones a clientes (`HU #3`), completar la primera batería automatizada de pruebas unitarias y de seguridad RBAC bajo principios TDD (alcanzando $\ge 30$ tests en verde), renovar la interfaz unificada en azul con modo claro/oscuro y desplegar una primera versión operativa de **MotorFlow** en la nube (Microsoft Azure App Service + Azure MySQL).

| Métrica del Sprint 4 | Planificado inicial | Ampliación en Sprint | Coste Real Total | Velocidad Entregada |
| :--- | :---: | :---: | :---: | :---: |
| **Historias y bloques técnicos completados** | `HU #3` + UI + Suite TDD + Docs | + Despliegue en Azure | **100 % completado** | **1 HU (`#3`) + Despliegue Cloud + 33 tests** |
| **Esfuerzo en tardes (~3–4 h/tarde)** | **22 tardes-persona** | **+8 tardes-persona** *(Azure)* | **29 tardes-persona** | **29 tardes efectivas** *(sobró margen sobre capacidad de ~35)* |

---

## Sprint Planning y Sprint Backlog Trazable:

En este cuarto sprint combinamos valor directo para el cliente (`HU #3`), mejora visual transversal y aseguramiento de calidad técnico/documental previo a las Revisiones Técnicas Formales (RRTTFF). Para garantizar trazabilidad completa, el **Sprint Backlog** acordado en el Planning (junto con la ampliación de despliegue en la nube asumida al detectar holgura de capacidad a mitad de iteración) queda desglosado así:

|Elemento del Sprint Backlog|Tipo|Issue / Artefacto Enlazado|Estimación (Tardes ~3–4 h)|Coste Real|Estado Final|
|---|---|---|---|---|---|
|**`HU #3` — Notificaciones automáticas a clientes** *(buzón web + correo SMTP)*|Historia de Usuario|[Issue #3](https://github.com/Alvaro1331/Proyecto-IS1/issues/3) · `NotificacionService.java`|3 tardes *(Media)*|3 tardes|**Done**|
|**Batería inicial de pruebas unitarias y auditoría RBAC (JUnit 5 + Mockito)**|Calidad / TDD|[`PruebasUnitariasTest.java`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/backend/src/test/java/com/taller/PruebasUnitariasTest.java)|7 tardes|6 tardes|**Completado (33 tests)**|
|**Rediseño visual corporativo (azul), separación por paneles y modo claro/oscuro**|Mejora UI/UX|[`styles.css`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/frontend/css/styles.css) · [`theme.js`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/frontend/js/theme.js)|6 tardes|5 tardes|**Completado**|
|**Revisión INVEST de Historias de Usuario, Plan RSGR y simplificación de `README.md`**|Documentación / Gestión|[`Historias_de_usuario/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Historias_de_usuario) · [`README.md`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/README.md)|6 tardes|6 tardes|**Completado**|
|**Despliegue real en Microsoft Azure App Service + Azure MySQL (CI/CD)**|Infraestructura *(añadido en sprint)*|[`main_motorflow-app.yml`](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/.github/workflows/main_motorflow-app.yml)|+8 tardes *(ampliación)*|9 tardes|**Operativo en producción**|

---

## Sprint:
Durante la primera mitad del Sprint focalizamos el esfuerzo en consolidar la calidad del código aplicando las reglas de TDD y construyendo pruebas unitarias aisladas con Mockito centradas en cálculos contables, validaciones de negocio y control de acceso por roles (RBAC).

En paralelo desarrollamos la **`HU #3` (*Notificaciones a clientes*)**: tras evaluar alternativas de envío y descartar pasarelas SMS de pago para no incurrir en costes innecesarios, implementamos un sistema dual de bandeja interna de avisos en el panel del cliente y envío automático de correos electrónicos (reutilizando la infraestructura SMTP configurada para códigos de recuperación y tolerando fallos de red sin bloquear el taller).

A continuación renovamos la interfaz gráfica sustituyendo la paleta inicial por un diseño corporativo limpio en tonos azules, estructurando vistas independientes por rol e incorporando selector persistente de **modo claro y modo oscuro** (`theme.js`).

Al comprobar en la sincronización intermedia que habíamos completado las tareas previstas en menos tardes de las estimadas (20 tardes consumidas frente a ~35 tardes-persona disponibles en las dos semanas), decidimos adelantar el despliegue en producción poniendo en marcha **Azure App Service** (Suecia) conectado a **Azure Database for MySQL** (Polonia) con despliegue continuo en GitHub Actions, dejando localizado únicamente un ajuste menor de huso horario (UTC vs. CET).

## Sprint Review:
Se cumplió el 100 % del *Sprint Goal* comprometido y además se entregó un incremento de altísimo valor al dejar la aplicación accesible en Internet sobre **Microsoft Azure**:
* **`HU #3` en `Done`:** Avisos automáticos en panel web y por correo ante cambios de estado de la reparación.
* **Interfaz renovada con tema claro/oscuro** y paneles desacoplados por perfil.
* **Suite automatizada operativa** validando reglas críticas del taller y permisos RBAC.
* **Documentación actualizada** (`README.md`, criterios INVEST y matriz de riesgos) preparada de cara a las RRTTFF del Sprint 5.

## Sprint Retrospective:
* **Puntos de mejora detectados:** En el Sprint Planning inicial concentramos demasiada carga en refactorización interna, pruebas y documentación (solo 1 HU nueva de usuario, `HU #3`), estimando además de forma conservadora (22 tardes para un equipo de 5 personas en 2 semanas). Detectarlo a mitad de sprint nos permitió reaccionar con agilidad e incorporar el despliegue en Azure, pero evidenció la necesidad de enlazar siempre todas las historias y tareas técnicas en una tabla formal de Sprint Backlog.
* **Lo que funcionó bien:** El equipo consolidó por fin una dinámica fluida con pruebas unitarias sin frenar el ritmo de entrega y logró poner el sistema en producción real antes del último sprint.
* **Compromisos para el Sprint 5:** Equilibrar en el Sprint Backlog historias funcionales visibles (`HU #7, #8, #19, #20, #21, #58–#67`) con ciberseguridad (`HU #64, #65, #66`) y mantener la trazabilidad explícita entre Planning, Issues y pruebas unitarias.
