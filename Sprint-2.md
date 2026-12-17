# Sprint 2 (Semanas 3–4 · Duración estándar: 2 semanas)

> **Revisión de carga y velocidad con la escala calibrada (`1 día = 1 tarde de trabajo ≈ 3–4 h`):** Con 5 integrantes durante 2 semanas el equipo dispuso de **~38–40 tardes-persona efectivas** (unas 7,5–8 tardes por miembro). El compromiso inicial sumó **27 tardes-persona** (13 HU ejecutables —contando `#2` como hija de `#14` tras unificar `#30` y las 4 hijas `#4, #68–#70` de `#36` sin duplicar las Épicas `#14` y `#36`—), y al avanzar más rápido de lo previsto se incorporaron 3 HU de inventario (`#27, #32, #34`, absorbiendo `#31` entre `#29` y `#32`, +6 tardes), cerrando el Sprint con **16 HU ejecutables en `Done` (~33 tardes reales invertidas)**.

| Métrica del Sprint 2 | Planificado inicial | Ampliación en Sprint | Coste Real Total | Velocidad Entregada |
| :--- | :---: | :---: | :---: | :---: |
| **Historias Ejecutables (`Done`)** *(sin contar Épicas `#14` y `#36`)* | 13 HU | +3 HU (`#27, #32, #34`, absorbiendo `#31`) | **16 HU cerradas** | **16 HU / Sprint** |
| **Esfuerzo en tardes (~3–4 h/tarde)** | **27 tardes-persona** | **+6 tardes-persona** | **33 tardes-persona** | **33 tardes (~6,6 tardes/miembro en 2 semanas)** |

---

## Sprint Planning:
Con el objetivo de empezar el desarrollo del software y, al final del sprint, enseñar nuestro progreso al cliente, hemos dividido el proyecto principalmente en dos: backend y frontend. El frontend cubre esa parte gráfica que visualiza el usuario y que a su vez se puede enseñar al cliente, y el backend es la parte que permite unir los distintos elementos del frontend y almacenar y gestionar toda la información que se puede producir.

En este sprint nos vamos a centrar en la creación de los entornos de trabajo y bases de datos, las primeras interfaces gráficas, las funcionalidades lógicas que permitan el registro y administración de los datos del taller respecto a los coches. Para el desarrollo de estos hitos se van a poner en marcha las siguientes historias de usuario: 


**Relativo al funcionamiento de la aplicación con el cliente:**<br>
<br>HU #13: Registro de clientes
*(Además de HU #2: Vista del cliente, detallada en el desglose de la Épica HU #14 más abajo)*
<br>
<br>**Relativo al funcionamiento de la aplicación durante el proceso de gestión y reparación de vehículos**<br>
<br>HU #5: Registro de vehículos
<br>HU #6: Informe de los vehículos
<br>HU #9: Informar cuando se termina una fase de reparación
<br>HU #26: Terminar y archivar
<br>HU #15: Acceder a datos de clientes
<br>HU #35: Asignación de mecánicos
<br>
<br>**Relativo al funcionamiento de la aplicación en tiempo real y en red**<br>
<br>HU #36: Log-In *(Épica)*. Que se divide en:
       <br>&emsp;&emsp;HU #68: Inicio de sesión de administrador
       <br>&emsp;&emsp;HU #69: Inicio de sesión de recepcionista
       <br>&emsp;&emsp;HU #70: Inicio de sesión de mecánico
       <br>&emsp;&emsp;HU #4: Inicio de sesión de clientes
<br>HU #14: Actualizaciones en tiempo real *(Épica)*. Que se divide en:
       <br>&emsp;&emsp;HU #29: Registro de datos y actividad *(paneles internos del personal)*
       <br>&emsp;&emsp;HU #2: Vista y consulta de seguimiento del cliente *(absorbe e integra la antigua HU #30 tras acuerdo de RTF)*



## Sprint:
Hemos comenzado con la escritura de código, tanto del backend, creando una simulación de una base de datos con datos falsos para poder tener algo sobre el que crear el frontend; como del frontend, creando un primer esquema visual simple de la aplicación para ver el funcionamiento de la misma.
Para ello, hemos implementado las siguientes historias de usuario:

HU #36: Log-In *(Épica dividida, no computa como Done independiente)*. Cuyas historias hijas son:
       <br>&emsp;&emsp;HU #68: Inicio de sesión de administrador
       <br>&emsp;&emsp;HU #69: Inicio de sesión de recepcionista
       <br>&emsp;&emsp;HU #70: Inicio de sesión de mecánico
       <br>&emsp;&emsp;HU #4: Inicio de sesión de clientes
<br>HU #14: Actualizaciones en tiempo real *(Épica dividida, no computa como Done independiente)*. Cuyas historias hijas son:
       <br>&emsp;&emsp;HU #29: Registro de datos y actividad
       <br>&emsp;&emsp;HU #2: Vista y consulta de seguimiento del cliente *(unificada con la antigua HU #30 tras RTF)*


A partir de esta base, hemos desarrollado la lógica y las pantallas para gestionar todo el ciclo del vehículo, desde que la recepcionista registra al cliente y su coche, hasta que el mecánico actualiza el estado de la avería y el cliente consulta su progreso. Además, al ver que íbamos bien de tiempo, hemos añadido también la parte del inventario, permitiendo registrar las piezas del taller y descontar del stock los materiales que se van gastando en cada reparación. Para ello, hemos implementado las siguientes historias de usuario: 

<br>HU #13: Registro de clientes
<br>HU #5: Registro de vehículos
<br>HU #6: Informe de los vehículos
<br>HU #9: Informar cuando se termina una fase de reparación
<br>HU #26: Terminar y archivar
<br>HU #15: Acceder a datos de clientes
<br>HU #35: Asignación de mecánicos
<br>HU #27: Alertas por stock bajo
<br>HU #31: Visualización de los recursos del taller
<br>HU #32: Registro de piezas
<br>HU #34: Informar de piezas utilizadas<br>
<br>


También hemos organizado las historias de usuario en gitHub según el tiempo que requieren, su importancia en el proyecto y según el estado en el que se encuentran. Así, los desarrolladores tendrán una forma muy visual y organizada a la hora de trabajar, para poder priorizar y decidir lo próximo de lo que se encargarán. Por otro lado, los que quieran ver el progreso del proyecto también podrán hacerlo de una forma más sencilla, organizada y visual.

Además, hemos empezado con la gestión de riesgos. Primero, hemos valorado distintos posibles riesgos. Luego los hemos clasificado según su probabilidad y repercusión. Tras eso, los hemos organizado según su prioridad considerando estos dos aspectos ya evaluados. Así, podremos aplicar en este proyecto una gestión de riesgos proactiva, donde nos anticipamos y, por tanto, evitamos en la medida de lo posible, la mayoría de los riesgos más importantes que pueden afectar a nuestro proyecto.

## Sprint Review:
En este segundo sprint hemos cumplido con éxito el objetivo marcado en el Sprint Planning, entregando un primer Incremento funcional y demostrable de la aplicación (MotorFlow) tanto en el frontend como en el backend, conectado a una base de datos en memoria con datos de prueba para validar todos los flujos de trabajo en red.

Durante la revisión del incremento hemos comprobado que se han completado todas las historias de usuario comprometidas inicialmente en el Sprint Backlog:

Acceso y funcionamiento en red: inicio de sesión por roles para empleados y clientes, recuperación de contraseña y actualización de datos en tiempo real entre las distintas vistas (historias hijas `HU #68`, `HU #69`, `HU #70` y `HU #4` de la Épica `HU #36`, junto con `HU #29` y `HU #2` —que unifica la antigua `HU #30`— de la Épica `HU #14`).
Ciclo completo de gestión del taller: registro de clientes y vehículos por parte de recepción, creación de reparaciones con código localizador, asignación de mecánicos, cambio de estados de la reparación (Pendiente, En Proceso, Finalizada y retirada automática del taller al pasar a Entregada) y consulta del progreso por parte del cliente (`HU #2`, `HU #13`, `HU #5`, `HU #6`, `HU #9`, `HU #26`, `HU #15` y `HU #35`).

Además, dado que la velocidad del equipo ha sido superior a la estimada inicialmente, hemos podido ampliar el alcance durante el sprint incorporando del Product Backlog el módulo de gestión de inventario y materiales (HU #27, HU #31, HU #32 y HU #34), permitiendo dar de alta piezas, descontar stock al usarlas en una reparación y mostrar alertas visuales de stock bajo. Por último, el tablero de GitHub Projects y el documento de Gestión de Riesgos han quedado actualizados y priorizados, dejando el Product Backlog refinado y listo para el próximo sprint.

## Sprint Retrospective:

Tras analizar cómo ha trabajado el equipo durante este segundo sprint en cuanto a procesos, herramientas y comunicación, hemos extraído las siguientes conclusiones:

Lo que ha salido bien (Qué mantener):

La división del trabajo entre frontend y backend ha permitido avanzar en paralelo sin bloquearnos, logrando un incremento funcional más completo de lo previsto.
El uso del tablero de GitHub Projects (clasificando las historias de usuario por estado, prioridad y estimación de tiempo) ha mejorado mucho la visibilidad del progreso y la organización del equipo.
Haber elaborado la matriz de gestión de riesgos nos ha ayudado a anticipar problemas técnicos y de integración antes de que ocurrieran.

Problemas encontrados (Qué mejorar):

Al integrar el frontend con el backend surgieron algunas discrepancias en los nombres de los campos de los DTOs y referencias circulares al convertir entidades a JSON, que requirieron correcciones de última hora.
Todavía hemos tenido algún tropiezo puntual con el uso de Git / GitHub (por ejemplo, archivos nuevos que quedaron sin marcar al hacer commit/push o archivos de configuración local del IDE como .idea que generaban conflictos al hacer pull).

Acciones de mejora para el Sprint 3 (Compromisos):

Acordar contratos de datos (DTOs) antes de programar: definir de antemano qué campos exactos devuelve cada endpoint del backend para que el frontend los consuma sin errores de integración.
Buenas prácticas en Git: revisar siempre con git status (o marcando los archivos nuevos de código en TortoiseGit) antes de hacer commit & push, mantener actualizado el archivo .gitignore para excluir configuraciones locales (.idea/, target/) y comprobar que el proyecto compila limpiamente antes de subir cambios a la rama main.
Revisión continua de riesgos: actualizar al inicio de cada sprint la tabla de riesgos según avance el desarrollo hacia la entrega final.
