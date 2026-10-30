Esta es la página dedicada a la gestión de riesgos de nuestro proyecto.
<br>
## 1. Priorización de riesgos relevantes

Para empezar, consideramos los diferentes posibles riesgos que podríamos tener durante el desarrollo del proyecto. Tras esto, los clasificamos en la tabla 2: *”Ánalisis de riesgos”* según su importancia, basándonos en la repercusión que tendrían en nuestro proyecto y su probabilidad de ocurrir (Importancia = Repercusión * Probabilidad) siguiendo la tabla 1: *”Importancia del riesgo”*. Así, pudimos seguir la regla de priorización de riesgos (pareto 80/20) y elegir los riegos más relevantes, que serán los que trataremos (mostrados en la tabla 1 en negrita).

**Tabla 1: Importancia del Riesgo**

| REPERCUSIÓN /<br> PROBABILIDAD | Catastrófica | Crítica | Seria | Menor | Insignificante |
|:---:|---|---|---|---|---|
| **Frecuente** | INTOLERABLE | INTOLERABLE | INTOLERABLE | ALTA | MEDIA |
| **Probable** | INTOLERABLE | INTOLERABLE | ALTA | MEDIA | BAJA |
| **Ocasional** | ALTA | ALTA | MEDIA | BAJA | TOLERABLE |
| **Remota** | MEDIA | MEDIA | BAJA | TOLERABLE | TOLERABLE |
| **Improbable** | MEDIA | BAJA | TOLERABLE | TOLERABLE | TOLERABLE |
<br>

**Tabla 2: Análisis de Riesgos**

| *NÚMERO* | *RIESGO* | *REPERCUSIÓN* | *I* | *PROBABILIDAD*  | *I* | *IMPORTANCIA DEL RIESGO* | *I* |
|---|---|---|---|---|---|---|---|
| **1** | **Quedarnos sin espacio en la RAM para la base de datos H2** | Seria | 3 | Probable | 4 | Alta | 12 |
| 2 | Fallos de la aplicación en alguno de nuestros ordenadores | Seria | 3 | Remota | 2 | Baja | 6 |
| 3 | Tener una mala gestión del github (ej.: personas trabajando a la vez, no hacer push o pull,...) | Menor | 2 | Ocasional | 3 | Baja | 6 |
| **4** | **Tener problemas con la migración de base de datos** | Crítica | 4 | Ocasional | 3 | Alta | 12 |
| **5** | **Delegar demasiado en la IA** | Crítica | 4 | Frecuente | 5 | Intolerable | 20 |
| **6** | **Errores en la conexión del backend y frontend** | Catastrófica | 5 | Ocasional | 3 | Alta | 15 |
| 7 | Introducción de entradas y datos incorrectos | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 8 | No acabar los Sprints | Menor | 2 | Ocasional | 3 | Baja | 6 |
| **9** | **Falta de comunicación entre los miembros del equipo** | Crítica | 4 | Frecuente | 5 | Intolerable | 20 |
| 10 | Indisponibilidad de los miembros | Seria | 3 | Ocasional | 3 | Media | 9 |
| 11 | Perder la contraseña del github | Seria | 3 | Remota | 2 | Baja | 6 |
| 12 | Perder clases por muchas huelgas o de muy larga duración | Menor | 2 | Improbable | 1 | Tolerable | 2 |
| 13 | No poder trabajar porque se vaya la luz por un tiempo significante | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| 14 | Fundir el presupuesto de IT demasiado pronto | Crítica | 4 | Ocasional | 3 | Alta | 12 |
| 15 | Estar enfermos el día de la presentación | Seria | 3 | Remota | 2 | Baja | 6 |
| **16** | **No tener el ordenador cuando haya que trabajar en clase** | Seria | 3 | Frecuente | 5 | Intolerable | 15 |
| **17** | **Errores o problemas en el código que suba otro compañero** | Crítica | 4 | Ocasional | 3 | Alta | 12 |
| 18 | No hacer correctamente las historias de usuarios | Seria | 3 | Ocasional | 3 | Media | 9 |
| 19 | No hacer correctamente la gestión de riesgos | Insignificante | 1 | Probable | 4 | Baja | 4 |
| 20 | Emplear incorrectamente las técnicas de scrum | Menor | 2 | Probable | 4 | Media | 8 |
| 21 | Equivocarnos en el enfoque del proyecto | Seria | 3 | Ocasional | 3 | Media | 9 |
| 22 | Dedicar demasiado tiempo a aspectos no tan relevantes | Menor | 2 | Probable | 4 | Media | 8 |
| **23** | **Desconocimiento en tecnologías, técnicas de scrum, gestión de proyecto,...** | Seria | 3 | Frecuente | 5 | Intolerable | 15 |
| 24 | Que nos hackeen el código | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| 25 | Que nos roben los ordenadores | Catastrófica | 5 | Improbable | 1 | Media | 5 |
| 26 | Realizar planificaciones incoherentes o demasiado ambiciosas | Seria | 3 | Ocasional | 3 | Media | 9 |
| **27** | **Fallos en el código de la IA** | Crítica | 4 | Ocasional | 3 | Alta | 12 |
| 28 | Desarrollar erróneamente la interfaz de usuario | Seria | 3 | Ocasional | 3 | Media | 9 |
| 29 | Cambios continuos en los requisitos del proyecto | Seria | 3 | Ocasional | 3 | Media | 9 |
| 30 | Deficiencias en componentes proporcionados externamente | Menor | 2 | Probable | 4 | Media | 8 |
| 31 | Deficiencias en rendimiento en tiempo real | Menor | 2 | Frecuente | 5 | Alta | 10 |
| **32** | **Mal aprovechamiento del potencial de las distintas tecnologías** | Seria | 3 | Probable | 4 | Alta | 12 |
| **33** | **No acabar el proyecto para la entrega final** | Catastrófica | 5 | Remota | 2 | Media | 10 |
| 34 | Pandemia repentina | Seria | 3 | Improbable | 1 | Tolerable | 3 |

<br>

## 2.	Reducción, Supervisión y Gestión del Riesgo (RSGR)

Aquí analizaremos cada riesgo relevante seleccionado en el apartado anterior, especificando cómo los enfrentaremos considerando su reducción, supervisión y gestión.
<br><br>
- **Riesgo 5: *Delegar demasiado en la IA.***

*<u>Reducción:</u>* Code reviews obligatorias; prohibido subir código generado que el autor no pueda explicar con detalle.

*<u>Supervisión:</u>* Auditoría aleatoria de comprensión del código durante las reuniones de sprint; detección precoz de commits o PRs muy grandes que el autor no sepa explicar.

*<u>Gestión:</u>* Si un integrante no comprende código generado, se congela la rama y se realiza una sesión conjunta de refactorización hasta dominar la lógica.

### Riesgo 9: *Falta de comunicación entre los miembros del equipo.*

- *<u>Reducción:</u>* Uso de un único canal central de mensajería para el equipo y actualización diaria obligatoria del tablero de tareas en GitHub Projects.

**Supervisión:** Comprobación en cada sprint de que ningún integrante pase más de 48 horas sin reportar avances, bloqueos o dudas en el canal común.

**Gestión:** Convocatoria urgente de reunión extraordinaria de reajuste y reasignación temporal de tareas.

<br>

**Riesgo 6: *Errores en la conexión del backend y frontend.***
 
**Reducción:** Pactar y documentar los contratos de la API REST (endpoints, estructura de DTOs JSON y códigos HTTP) antes de programar las interfaces.

**Supervisión:** Pruebas de integración tempranas con Postman/consola y monitorización de logs en Spring Boot ante errores 400 o 500.

**Gestión:** Sesión conjunta inmediata entre el desarrollador del endpoint y el de frontend para alinear nombres de atributos y esquemas JSON.

### Riesgo 16: *No tener el ordenador cuando haya que trabajar en clase.*

**Reducción:** Lista de comprobación la noche previa a las clases de laboratorio y recordatorio automático en el canal de mensajería del equipo.

**Supervisión:** Verificación de posesión de equipo portátil por todos los integrantes al inicio de cada sesión presencial en la universidad.

**Gestión:** Al no haber ordenadores fijos en el aula, el miembro sin portátil trabajará en pair programming con un compañero (rol copiloto/revisor).

### Riesgo 23: *Desconocimiento en tecnologías, técnicas de scrum, gestión de proyecto,...* 

**Reducción:** Estudiar los métodos y herramientas que vamos a utilizar antes de ponerlos a funcionar.

**Supervisión:** Identificación de dudas o bloqueos reiterados sobre una misma tarea durante la Daily/reunión semanal de seguimiento de Scrum.

**Gestión:** Tutoría directa de un compañero con mayor soltura en el área afectada o simplificación/desglose del componente técnico asignado.

### Riesgo 1: *Quedarnos sin espacio en la RAM para la base de datos H2.* 

**Reducción:** Limitar el script de datos de prueba (DatosPrueba.java) a un dataset mínimo y cerrar procesos pesados en local al desarrollar.

**Supervisión:** Revisión periódica del consumo de memoria del proceso de Spring Boot en el Administrador de Tareas al arrancar la aplicación.

**Gestión:** Reducir el volumen de datos semilla en H2, reiniciar el servidor local para liberar memoria o acelerar la migración a MySQL online.

### Riesgo 4: *Tener problemas con la migración de base de datos.* 

**Reducción:** Apegarse estrictamente al estándar JPA/Hibernate sin funciones específicas de H2 y mantener configurada la alternativa MySQL en pom.xml.

**Supervisión:** Prueba temprana de conexión y mapeo sobre un servidor MySQL real en una rama experimental previa a la entrega definitiva.

**Gestión:** Si MySQL falla en vísperas de entrega, mantener H2 en memoria con create-drop para asegurar la demostración funcional en la evaluación.

### Riesgo 14: *Fundir el presupuesto de IT demasiado pronto (tokens IA).*

**Reducción:** Reservar modelos avanzados solo para arquitectura/diseño; usar prompts breves, claros y con contexto estrictamente acotado.

**Supervisión:** Control semanal del saldo y consumo de tokens en los paneles de las herramientas de IA empleadas por el equipo.

**Gestión:** Rotación de uso hacia las cuentas de otros integrantes del equipo, uso de herramientas gratuitas o codificación manual directa.

### Riesgo 17: *Errores o problemas en el código que suba otro compañero.*

**Reducción:** Trabajar obligatoriamente en ramas independientes (feature/...) y prohibir terminantemente commits directos a la rama main.

**Supervisión:** Hacer git pull diario de main y compilar localmente para asegurar que no se introducen regresiones antes de subir cambios.

**Gestión:** Revertir temporalmente el commit conflictivo (git revert) y convocar al autor para corregir el fallo en conjunto.

### Riesgo 27: *Fallos en el código de la IA.*

**Reducción:** Compilación local y verificación manual en el navegador antes de dar por válido cualquier fragmento generado por IA.

**Supervisión:** Revisión de pull requests con foco en llamadas a métodos inexistentes, dependencias obsoletas o sintaxis desfasada.

**Gestión:** Descarte inmediato del código defectuoso, rollback al último commit funcional y depuración manual por el equipo.

### Riesgo 32: *Mal aprovechamiento del potencial de las distintas tecnologías.*

**Reducción:** Consultar la documentación oficial de Spring Data JPA y JavaScript antes de implementar soluciones caseras complejas.

**Supervisión:** Revisión de código en sprint reviews para detectar algoritmos repetitivos que el framework resuelva de forma nativa.

**Gestión:** Refactorización rápida sustituyendo código redundante por abstracciones estándar de Spring Boot o funciones nativas JS.

### Riesgo 31: *Deficiencias en rendimiento en tiempo real (lentitud de la app).*
 
**Reducción:** Diseñar consultas JPA directas sin problema N+1, emplear DTOs planos y mantener el frontend en vanilla JS sin dependencias pesadas.

**Supervisión:** Inspeccionar los tiempos de respuesta en la pestaña Network del navegador comprobando latencias inferiores a 300 ms.

**Gestión:** Analizar consultas lentas mediante logs SQL (show-sql=true), añadir índices a columnas clave o implementar paginación.

### Riesgo 33: *No acabar el proyecto para la entrega final.* 

**Reducción:** Sprints cortos en Scrum, priorización estricta del MVP y aplicación de fregado de requisitos ante falta de tiempo.

**Supervisión:** Revisión del Burndown Chart / tablero de historias de usuario en cada reunión semanal frente al calendario oficial.

**Gestión:** Congelar requisitos secundarios, concentrar a todo el equipo en las historias indispensables y acordar alcance con el profesor.
<br>

## 3. Resumen ejecutivo y planificación temporal.








