Esta es la página recopilatoria oficial con **todo el Plan de Gestión de Riesgos** de nuestro proyecto **MotorFlow**, preparada para facilitar su localización y revisión durante las **Revisiones Técnicas Formales (RRTTFF)**.

> ### 📄 Documentos Recopilatorios (Listo para RRTTFF)
> - **[📄 Abrir / Ver Word de Gestión de riesgos en GitHub](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Gestión_de_riegos/GESTION_DE_RIESGOS_RELEVANTES.docx)**
> - **[📥 Descargar Word directamente desde la Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/GESTION_DE_RIESGOS.docx)**
> - **[📄 Abrir / Ver Excel de Alálisis de riesgos en GitHub](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Gestión_de_riegos/ANALISIS_DE_RIESGOS.xlsx)**
> - **[📥 Descargar Excel directamente desde la Wiki](https://github.com/Alvaro1331/Proyecto-IS1/wiki/ANALISIS_DE_RIESGOS.xlsx)**
> - **[📂 Ver carpeta Gestión_de_riesgos/ en el repositorio](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Gestión_de_riesgos)**

---
<br>

## 1. Priorización de riesgos relevantes

Para empezar, consideramos los diferentes posibles riesgos que podríamos tener durante el desarrollo del proyecto. Tras esto, los clasificamos en la tabla 2: *"Análisis de riesgos"* según su importancia, basándonos en la repercusión que tendrían en nuestro proyecto y su probabilidad de ocurrir ($\text{Importancia} = \text{Repercusión} \times \text{Probabilidad}$) siguiendo la tabla 1: *"Importancia del riesgo"*. Así, aplicando la regla de priorización de riesgos (Pareto 80/20) y estableciendo la **línea de corte en una exposición $\ge 10$ puntos**, seleccionamos los **14 riesgos más relevantes**, que serán los que trataremos en profundidad (mostrados en la tabla 2 en **negrita**).

**Tabla 1: Importancia del Riesgo**

| REPERCUSIÓN /<br> PROBABILIDAD | Catastrófica | Crítica | Seria | Menor | Insignificante |
|:---:|---|---|---|---|---|
| **Frecuente** | Intolerable | Intolerable | Intolerable | Alta | Media |
| **Probable** | Intolerable | Intolerable | Alta | Media | Baja |
| **Ocasional** | Alta | Alta | Media | Baja | Tolerable |
| **Remota** | Media | Media | Baja | Tolerable | Tolerable |
| **Improbable** | Media | Baja | Tolerable | Tolerable | Tolerable |
<br>

**Tabla 2: Análisis de Riesgos**

| *NÚMERO* | *RIESGO* | *REPERCUSIÓN* | *VALOR* | *PROBABILIDAD*  | *VALOR* | *IMPORTANCIA DEL RIESGO* | *PUNTOS* |
|---|---|---|---|---|---|---|---|
| **1** | **Quedarnos sin espacio en la RAM para la base de datos H2** | Seria | 3 | Probable | 4 | Alta | **12** |
| 2 | Fallos de la aplicación en alguno de nuestros ordenadores | Seria | 3 | Remota | 2 | Baja | 6 |
| **3** | **Tener una mala gestión de GitHub (personas trabajando a la vez, modificar en local y no hacer pull o pull,...), provocando conflictos de fusión, pérdida de cambios o bloqueos de integración** | Crítica | 4 | Ocasional | 3 | Alta | **12** |
| **4** | **Tener problemas con la migración de base de datos** | Crítica | 4 | Ocasional | 3 | Alta | **12** |
| **5** | **Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende)** | Crítica | 4 | Frecuente | 5 | Intolerable | **20** |
| **6** | **Errores en la conexión del backend y frontend** | Catastrófica | 5 | Ocasional | 3 | Alta | **15** |
| 7 | Introducción de entradas y datos incorrectos | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 8 | No acabar los Sprints | Menor | 2 | Ocasional | 3 | Baja | 6 |
| **9** | **Falta de comunicación entre los miembros del equipo** | Crítica | 4 | Frecuente | 5 | Intolerable | **20** |
| 10 | Indisponibilidad de los miembros | Seria | 3 | Ocasional | 3 | Media | 9 |
| 11 | Perder la contraseña de GitHub | Seria | 3 | Remota | 2 | Baja | 6 |
| 12 | Perder clases por muchas huelgas o de muy larga duración | Menor | 2 | Improbable | 1 | Tolerable | 2 |
| 13 | No poder trabajar porque se vaya la luz durante un tiempo significativo | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| **14** | **Fundir el presupuesto de IT (tokens IA) demasiado pronto** | Crítica | 4 | Ocasional | 3 | Alta | **12** |
| 15 | Estar enfermos el día de la presentación | Seria | 3 | Remota | 2 | Baja | 6 |
| **16** | **No tener el ordenador cuando haya que trabajar en clase** | Seria | 3 | Frecuente | 5 | Intolerable | **15** |
| **17** | **Subida de código defectuoso por parte de un compañero que impida el funcionamiento del proyecto (incompatibilidades, regresiones o bloqueos de integración)** | Crítica | 4 | Ocasional | 3 | Alta | **12** |
| 18 | No hacer correctamente las historias de usuario | Seria | 3 | Ocasional | 3 | Media | 9 |
| 19 | No hacer correctamente la gestión de riesgos | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 20 | Emplear incorrectamente las técnicas de Scrum | Menor | 2 | Probable | 4 | Media | 8 |
| 21 | Equivocarnos en el enfoque del proyecto | Seria | 3 | Ocasional | 3 | Media | 9 |
| 22 | Dedicar demasiado tiempo a aspectos no tan relevantes | Menor | 2 | Probable | 4 | Media | 8 |
| **23** | **Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías, provocando retrasos, errores de implementación, mala planificación o pérdida de calidad** | Seria | 3 | Frecuente | 5 | Intolerable | **15** |
| 24 | Que nos hackeen el código | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| 25 | Que nos roben los ordenadores | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| 26 | Realizar planificaciones incoherentes o demasiado ambiciosas | Seria | 3 | Ocasional | 3 | Media | 9 |
| **27** | **Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto (independientemente de que funcione o no), provocando retrabajo o desviaciones funcionales** | Crítica | 4 | Ocasional | 3 | Alta | **12** |
| 28 | Desarrollar erróneamente la interfaz de usuario | Seria | 3 | Ocasional | 3 | Media | 9 |
| 29 | Cambios continuos en los requisitos del proyecto | Seria | 3 | Ocasional | 3 | Media | 9 |
| 30 | Deficiencias en componentes proporcionados externamente | Menor | 2 | Probable | 4 | Media | 8 |
| 31 | Deficiencias en rendimiento en tiempo real (lentitud de la app) | Seria | 3 | Ocasional | 3 | Media | 9 |
| 32 | Mal aprovechamiento del potencial de las distintas tecnologías | Menor | 2 | Probable | 4 | Media | 8 |
| **33** | **No acabar el proyecto para la entrega final** | Catastrófica | 5 | Remota | 2 | Media | **10** |
| 34 | Pandemia repentina | Seria | 3 | Improbable | 1 | Tolerable | 3 |
| **35** | **Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure)** | Seria | 3 | Probable | 4 | Alta | **12** |
| **36** | **Acceso no autorizado a datos sensibles por falta de control en endpoints del servidor** | Crítica | 4 | Ocasional | 3 | Alta | **12** |
| 37 | Tener la base de datos alojada en una región lejana (Polonia / Norte de Europa) generando ligera latencia de red | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 38 | Extensiones del navegador (adblockers o traductores) bloqueando peticiones o alterando textos en pruebas locales | Menor | 2 | Remota | 2 | Tolerable | 4 |
| 39 | Desajuste de zona horaria (UTC vs CEST) en la visualización de fechas y horas de citas | Insignificante | 1 | Ocasional | 3 | Tolerable | 3 |
| 40 | Límite diario de envíos o filtro de spam en el servidor de correo en pruebas de recuperación de contraseña | Menor | 2 | Ocasional | 3 | Baja | 6 |
| 41 | Fallos, caídas o errores en plataformas externas (GitHub, Azure u otros servicios) que interrumpan temporalmente el desarrollo o despliegue | Seria | 3 | Remota | 2 | Baja | 6 |
<br>

## 2.	Reducción, Supervisión y Gestión del Riesgo (RSGR)

Aquí analizaremos cada riesgo relevante seleccionado en el apartado anterior, especificando cómo los enfrentaremos considerando su reducción, supervisión y gestión.

<br><br>

- **RIESGO 1: Quedarnos sin espacio en la RAM para la base de datos H2.**

*<u>Reducción:</u>* Limitar el script de datos de prueba (DatosPrueba.java) a un dataset mínimo y cerrar procesos pesados en local al desarrollar.

*<u>Supervisión:</u>* Revisión periódica del consumo de memoria del proceso de Spring Boot en el Administrador de Tareas al arrancar la aplicación.

*<u>Gestión:</u>* Reducir el volumen de datos semilla en H2, reiniciar el servidor local para liberar memoria o acelerar la migración a MySQL online.

<br><br> 

- **RIESGO 3: Tener una mala gestión de GitHub (personas trabajando a la vez, modificar en local y no hacer pull o pull,...), provocando conflictos de fusión, pérdida de cambios o bloqueos de integración.**

*<u>Reducción:</u>*  Obligar a todos los integrantes del equipo a ejecutar git pull justo antes de ponerse a programar en su entorno local, git push al terminar de trabajar y avisar al resto del equipo cuando se vayan a poner a trabajar para ejecutar git merge en caso de haber trabajado varias personas a la vez; evitando así conflictos de fusión, pérdida de cambios o bloqueos de integración.

*<u>Supervisión:</u>* Comprobación al inicio de cada sesión de trabajo de que la copia local de cada miembro está sincronizada con la última versión del repositorio.

*<u>Gestión:</u>* Apartar los cambios locales (git stash o rama auxiliar), actualizar la carpeta con git pull e integrar manualmente las modificaciones resolviendo los conflictos en conjunto; o realizar git merge tras hacer el commit para fusionar el main de GitHub modificado con las modificaciones locales.

<br><br>

- **RIESGO 4: Tener problemas con la migración de base de datos.**

*<u>Reducción:</u>* Apegarse estrictamente al estándar JPA/Hibernate sin funciones específicas de H2 y mantener configurada la alternativa MySQL en pom.xml.

*<u>Supervisión:</u>* Prueba temprana de conexión y mapeo sobre un servidor MySQL real en una rama experimental previa a la entrega definitiva.

*<u>Gestión:</u>* Si MySQL falla en vísperas de entrega, mantener H2 en memoria con create-drop para asegurar la demostración funcional en la evaluación.

<br><br>

- **RIESGO 5: Delegar demasiado en la IA (dependencia excesiva y código generado que no funciona correctamente o no se comprende).**

*<u>Reducción:</u>* Code reviews obligatorias, compilación/verificación local y prohibido subir código generado por IA que no funcione correctamente o que el autor no pueda explicar con detalle.

*<u>Supervisión:</u>* Auditoría aleatoria de comprensión del código durante las reuniones de sprint; detección precoz de commits o PRs muy grandes que el autor no sepa explicar.

*<u>Gestión:</u>* Si un integrante no comprende código generado, se congela la rama y se realiza una sesión conjunta de refactorización hasta dominar la lógica.

<br><br>

- **RIESGO 6: Errores en la conexión del backend y frontend.**

*<u>Reducción:</u>* Pactar y documentar los contratos de la API REST (endpoints, estructura de DTOs JSON y códigos HTTP) antes de programar las interfaces.

*<u>Supervisión:</u>* Pruebas de integración tempranas con Postman/consola y monitorización de logs en Spring Boot ante errores 400 o 500.

*<u>Gestión:</u>* Sesión conjunta inmediata entre el desarrollador del endpoint y el de frontend para alinear nombres de atributos y esquemas JSON.

<br><br>

- **RIESGO 9: Falta de comunicación entre los miembros del equipo.**

*<u>Reducción:</u>* Uso de un único canal central de mensajería para el equipo y actualización diaria obligatoria del tablero de tareas en GitHub Projects.

*<u>Supervisión:</u>* Comprobación en cada sprint de que ningún integrante pase más de 48 horas sin reportar avances, bloqueos o dudas en el canal común.

*<u>Gestión:</u>* Convocatoria urgente de reunión extraordinaria de reajuste y reasignación temporal de tareas.

<br><br>

- **RIESGO 14: Fundir el presupuesto de IT (tokens IA) demasiado pronto.**

*<u>Reducción:</u>* Reservar modelos avanzados solo para arquitectura/diseño; usar prompts breves, claros y con contexto estrictamente acotado.

*<u>Supervisión:</u>* Control semanal del saldo y consumo de tokens en los paneles de las herramientas de IA empleadas por el equipo.

*<u>Gestión:</u>* Contratar temporalmente las tarifas de pago de las compañías de IA para disponer de más tokens en caso de quedarnos sin ellos, priorizando su uso en las tareas críticas del proyecto.

<br><br>

- **RIESGO 16: No tener el ordenador cuando haya que trabajar en clase.**

*<u>Reducción:</u>* Lista de comprobación la noche previa a las clases de laboratorio y recordatorio automático en el canal de mensajería del equipo.

*<u>Supervisión:</u>* Verificación de posesión de equipo portátil por todos los integrantes al inicio de cada sesión presencial en la universidad.

*<u>Gestión:</u>* Al no haber ordenadores fijos en el aula, el miembro sin portátil trabajará en pair programming con un compañero (rol copiloto/revisor).

<br><br>

- **RIESGO 17: Subida de código defectuoso por parte de un compañero que impida el funcionamiento del proyecto.**

*<u>Reducción:</u>* Prohibir terminantemente que ningún miembro suba código al repositorio sin comprobar antes en local que todo compila y funciona correctamente, evitando incompatibilidades, regresiones o bloqueos de integración.

*<u>Supervisión:</u>* Verificación previa obligatoria de compilación y funcionamiento antes de cada push y revisión de los cambios subidos en cada sesión.

*<u>Gestión:</u>* Revertir de inmediato el commit defectuoso (`git revert`) y corregir el fallo junto al autor antes de volver a subir el código.

<br><br>

- **RIESGO 23: Desconocimiento de los métodos de gestión del proyecto (Scrum) y tecnologías (consecuencias: retrasos, errores de implementación, mala planificación o pérdida de calidad).**

*<u>Reducción:</u>* Estudiar los métodos Scrum y las herramientas que vamos a utilizar antes de ponerlos a funcionar, para evitar retrasos en las entregas, errores de implementación, mala planificación de los sprints o pérdida de calidad del producto.

*<u>Supervisión:</u>* Identificación de dudas o bloqueos reiterados sobre una misma tarea durante la Daily/reunión semanal de seguimiento de Scrum.

*<u>Gestión:</u>* Tutoría directa de un compañero con mayor soltura en el área afectada o simplificación/desglose del componente técnico asignado.

<br><br>

- **RIESGO 27: Desajuste del código generado por la IA respecto a nuestra concepción y requisitos del proyecto.**

*<u>Reducción:</u>* Redactar prompts claros y alineados con las historias de usuario y el diseño acordado, verificando que lo generado por la IA se acopla fielmente a nuestra concepción (independientemente de que compile o funcione).

*<u>Supervisión:</u>* Revisión de pull requests comprobando que la solución generada cumple exactamente con el enfoque funcional y visual esperado por el equipo.

*<u>Gestión:</u>* Descartar o adaptar de inmediato el código desajustado, redefiniendo el enfoque con el equipo y rehaciendo manualmente la parte que no encaja con lo previsto.

<br><br>

- **RIESGO 33: No acabar el proyecto para la entrega final.**

*<u>Reducción:</u>* Sprints cortos en Scrum, priorización estricta del MVP y aplicación de fregado de requisitos ante falta de tiempo.

*<u>Supervisión:</u>* Revisión del Burndown Chart / tablero de historias de usuario en cada reunión semanal frente al calendario oficial.

*<u>Gestión:</u>* Congelar los requisitos secundarios, concentrar a todo el equipo en las historias indispensables y acordar el alcance con el profesor.

<br><br>

- **Riesgo 35: Pérdida de imágenes de incidencias por reinicio o despliegue en la nube (Azure).**

*<u>Reducción:</u>* Migrar el guardado de fotos desde la carpeta local efímera uploads/ a un servicio de almacenamiento persistente en la nube (Azure Blob Storage o base de datos).

*<u>Supervisión:</u>* Verificación visual tras cada nuevo despliegue o reinicio del contenedor comprobando que las fotos de reparaciones anteriores siguen visibles.

*<u>Gestión:</u>* Mantener copias de seguridad de las imágenes y habilitar la opción de resubida al mecánico en caso de fallo temporal en la persistencia.

<br><br>

- **Riesgo 36: Acceso no autorizado a datos sensibles por falta de control en endpoints del servidor.**

*<u>Reducción:</u>* Implementar un filtro/interceptor de seguridad en el backend que valide sesiones o tokens y permisos por rol en cada petición protegida.

*<u>Supervisión:</u>* Pruebas automáticas y manuales (Postman/curl) intentando consultar o borrar clientes y facturas sin credenciales para verificar códigos 401/403.

*<u>Gestión:</u>* Despliegue inmediato de parches de seguridad en el backend, revocación de sesiones dudosas y bloqueo temporal del acceso externo a los endpoints afectados.

<br><br>


## 3. Resumen ejecutivo y planificación temporal

Finalmente, resumiremos en la siguiente tabla nuestro plan de actuación de cada riesgo relevante, añadiendo información importante como cuándo lo llevaremos a cabo y quién es el responsable.

**Tabla 3: Resumen gestión de riesgos.**
| Número | Riesgo | Estrategia Principal | Control Scrum | Responsable |
|---|---|---|---|---|
1 | RAM insuficiente (H2) | Limitar dataset de prueba a valores mínimos | Desarrollo | Equipo
3 | Mala gestión de GitHub | Obligatorio avisar y hacer `git pull` antes de empezar a trabajar y `git push` (con previo `git merge` si necesario) al finalizar | Daily | Equipo
4 | Problemas migración BD | Probar MySQL en rama experimental; H2 como respaldo | Sprint intermedio | Equipo
5 | Delegar demasiado en IA (código que falla o no se entiende) | Code review obligatoria; prohibido subir sin entender | Sprint Review | Equipo
6 | Error conexión Back-Front | Contratos API REST pactados de antemano | Integración | Equipo
9 | Falta de comunicación | Canal único y actualización obligatoria de GitHub Projects | Daily / Semanal | Scrum Master /   Equipo
14 | Agotar tokens de IA | Uso responsable y contratación de tarifas de pago si se agotan tokens | Semanal | Equipo
16 | Olvido del portátil | Pair programming inmediato con un compañero en clase | Presencial | Equipo
17 | Subida de código defectuoso de compañeros | Prohibido subir código sin comprobar que todo funciona en local | Daily / Push | Equipo
23 | Desconocimiento de Scrum y tecnologías (retrasos, errores, mala planificación) | Formación cruzada y simplificación de tecnologías | Sprint Planning | Mentores internos
27 | Código de IA desajustado a nuestra concepción | Prompts fieles a requisitos y revisión funcional antes de integrar | Pull Request | Equipo
33 | No llegar a fecha final | Fregado de requisitos y priorización estricta del MVP | Sprint Planning | Scrum Master /   Equipo
35 | Pérdida de fotos en la nube (Azure) | Almacenamiento persistente en Azure / BD | Despliegue | Equipo
36 | Acceso no autorizado a endpoints | Filtro de seguridad y roles en backend | Sprint Review | Equipo








