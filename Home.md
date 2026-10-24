# Bienvenido a la wiki de nuestro software de gestión de un taller!

En esta wiki se documentará el proceso de desarrollo, así como el funcionamiento del software.

## Proceso de Desarrollo

### Semana 1:

#### Sprint Planning:
Para la primera semana nuestros objetivos son: fijar una idea clara sobre el proyecto; producir las historias de usuario asociadas a este proyecto; entender, aprender y empezar a funcionar con github; e idílicamente empezar a desarrollar el código del proyecto.

#### Sprint:
Nuestra idea de proyecto (y como lo habíamos planteado) no satisfacía los requisitos que nos exigía el cliente (profesor) acerca del funcionamiento en red. No obstante, previamente habíamos desarrollado la mayoría de las historias de usuario.

Hemos modificado la idea del proyecto dándole otro enfoque a la premisa "Simulador de taller" y hemos desarrollado las historias de usuario básicas.
Al mismo tiempo, hemos empezado a funcionar con GitHub, creación de cuentas, repositorios y proyectos, y traspaso de información de las historias de usuario.

#### Sprint review:
Como este primer sprint ha sido sobre la conceptualización del proyecto, no ha habido desarrollo. No obstante si hemos logrado el cometido de ir adaptandonos a las nuevas tecnologias como gitHub. Por otro lado, también hemos conseguido una idea de proyecto necesaria y suficiente respecto a los requisitos del proyecto.


### Sprint 2:

#### Sprint Planning:
Con el objetivo de empezar el desarrollo del software y, al final del sprint, enseñar nuestro progreso al cliente, hemos dividido el proyecto principalmente en dos: backend y frontend. El frontend cubre esa parte gráfica que visualiza el usuario y que a su vez se puede enseñar al cliente, y el backend es la parte que permite unir los distintos elementos del frontend y almacenar y gestionar toda la información que se puede producir.

En este sprint nos vamos a centrar en la creación de los entornos de trabajo y bases de datos, las primeras interfaces gráficas, las funcionalidades lógicas que permitan el registro y administración de los datos del taller respecto a los coches. Para el desarrollo de estos hitos se van a poner en marcha las siguientes historias de usuario: 


**Relativo al funcionamiento de la aplicacion con el cliente:**<br>
<br>HU #2: Vista del cliente
<br>HU #13: Registro de clientes
<br>
<br>**Relativo al funcionamiento de la aplicacion durante el proceso de gestion y reparacion de vehiculos**<br>
<br>HU #5: Registro de vehículos
<br>HU #6: Informe de los vehículos
<br>HU #9: Informar cuando se termina una fase de reparación
<br>HU #26: Terminar y archivar
<br>HU #15: Acceder a datos de clientes
<br>HU #35: Asignación de mecánicos
<br>
<br>**Relativo al funcionamiento de la aplicacion en tiempo real y en red**<br>
<br>HU #36: Log-In
<br>HU #4: Inicio de sesión de clientes
<br>HU #14: Actualizaciones en tiempo real. Que se divide en:
       <br>&emsp;&emsp;HU #29: Registro de datos y actividad
       <br>&emsp;&emsp;HU #30: Muestra de datos y actividad



#### Sprint:
Hemos comenzado con la escritura de código, tanto del backend, creando una simulación de una base de datos con datos falsos para poder tener algo sobre el que crear el frontend; como del frontend, creando un primer esquema visual simple de la aplicación para ver el funcionamiento de la misma.
Para ello, hemos implementado las siguientes historias de usuario:

HU #36: Log-In
<br>HU #4: Inicio de sesión de clientes
<br>HU #14: Actualizaciones en tiempo real. Que se divide en:
       <br>&emsp;&emsp;HU #29: Registro de datos y actividad
       <br>&emsp;&emsp;HU #30: Muestra de datos y actividad


A partir de esta base, hemos desarrollado la lógica y las pantallas para gestionar todo el ciclo del vehículo, desde que la recepcionista registra al cliente y su coche, hasta que el mecánico actualiza el estado de la avería y el cliente consulta su progreso. Además, al ver que íbamos bien de tiempo, hemos añadido también la parte del inventario, permitiendo registrar las piezas del taller y descontar del stock los materiales que se van gastando en cada reparación. Para ello, hemos implementado las siguientes historias de usuario: 

HU #2: Vista del cliente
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

#### Sprint review:
En este segundo sprint hemos cumplido con éxito el objetivo marcado en el Sprint Planning, entregando un primer Incremento funcional y demostrable de la aplicación (MotorFlow) tanto en el frontend como en el backend, conectado a una base de datos en memoria con datos de prueba para validar todos los flujos de trabajo en red.

Durante la revisión del incremento hemos comprobado que se han completado todas las historias de usuario comprometidas inicialmente en el Sprint Backlog:

Acceso y funcionamiento en red: inicio de sesión por roles para empleados y clientes, recuperación de contraseña y actualización de datos en tiempo real entre las distintas vistas (HU #36, HU #4, HU #14, HU #29 y HU #30).
Ciclo completo de gestión del taller: registro de clientes y vehículos por parte de recepción, creación de reparaciones con código localizador, asignación de mecánicos, cambio de estados de la reparación (Pendiente, En Proceso, Finalizada y retirada automática del taller al pasar a Entregada) y consulta del progreso por parte del cliente (HU #2, HU #13, HU #5, HU #6, HU #9, HU #26, HU #15 y HU #35).

Además, dado que la velocidad del equipo ha sido superior a la estimada inicialmente, hemos podido ampliar el alcance durante el sprint incorporando del Product Backlog el módulo de gestión de inventario y materiales (HU #27, HU #31, HU #32 y HU #34), permitiendo dar de alta piezas, descontar stock al usarlas en una reparación y mostrar alertas visuales de stock bajo. Por último, el tablero de GitHub Projects y el documento de Gestión de Riesgos han quedado actualizados y priorizados, dejando el Product Backlog refinado y listo para el próximo sprint.

### Sprint Retrospective:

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

### Sprint 3:
#### Sprint Planning:

#### Sprint:

#### Sprint review:


## Funcionamiento del Software
Esta parte se irá actualizando a medida que se desarrolle el software. Pero en una primera instancia buscamos el siguiente funcionamiento:
### Descripción General:
Nuestro software tiene como objetivo facilitar la interacción entre cliente y mecánico, para ello queremos que la aplicación funcione distinto según el rol que seas, las distintas vistas son:

**1. Vista como cliente:** Se podrá llevar un seguimiento del proceso de reparación, recibir notificaciones y todo de manera privada.

**2. Vista como recepcionista:** El recepcionista del taller (el que te atiende) podrá subir los datos de los coches (y la respectiva persona) así como lo que le ocurre al coche. 

**3. Vista como mecánico jefe (administrador/encargado):** El mecánico jefe podrá administrar los distintos problemas de cada coche estableciendo un orden de prioridad de reparación, designando a sus mecánicos a los coches averiados, siendo notificado del uso de piezas y otros consumibles que afectan al stock de la tienda.

**4. Vista como mecánico:** El mecánico será informado a través del software del coche a reparar y, además, podrá ir reportando el estado del coche en función de la reparación y las piezas consumidas.