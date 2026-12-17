# Sprint 3 (Semanas 5–6 · Duración estándar: 2 semanas)

> **Seguimiento de estimación y velocidad (`1 tarde ≈ 3–4 h`):** En este sprint el equipo completó las 5 HU de citas, presupuestos y facturas comprometidas inicialmente y además cerró el módulo base de tesorería (formalizado como `HU #74` en Sprint 6), incidencias con fotografías, ordenación por estado, gasto diario de piezas, historial de clientes y migración real de H2 a MySQL (**9 HU ejecutables en `Done`**, sumando **31 tardes-persona** frente a las **24 tardes** estimadas en el Planning).

| Métrica del Sprint 3 | Planificado inicial | Ampliación / Ajustes | Coste Real Total | Velocidad Entregada |
| :--- | :---: | :---: | :---: | :---: |
| **Historias Ejecutables (`Done`) + Migración MySQL** | 5 HU + Migración BD | +4 HU (`#10, #12, #18, #22`) + base de Tesorería (`#74` en S6) | **9 HU + MySQL** | **9 HU / Sprint** |
| **Esfuerzo en tardes (~3–4 h/tarde)** | **24 tardes-persona** | **+7 tardes-persona** | **31 tardes-persona** | **31 tardes (~6,2 tardes/miembro en 2 semanas)** |

---

## Sprint Planning:
Nuestro objetivo principal de este sprint es tener el proyecto mucho más accesible, completo y visual. Para ello, hemos propuesto realizar un trabajo más ordenado y organizado, donde llevemos un recuento de la división y del progreso de lo que tenemos que hacer. Además, queremos mejorar la parte visual de nuestra wiki, añadir a esta toda la información del proyecto y retocar lo escrito de los últimos sprints. También vamos a unificar todos los proyectos de las historias de usuario y completarlas con la información necesaria.

Del mismo modo, queremos continuar con el desarrollo de nuestra aplicación. Para asentar el backend, hemos planificado migrar la base de datos para tener una ya definitiva que guarde los cambios que realicemos, continuando así con el desarrollo de la HU #29: _Registro de datos y actividad_. Asimismo, con el objetivo de que nuestra aplicación vaya cogiendo forma y, a su vez, de enseñar progreso al cliente, vamos a desarrollar nuevas funcionalidades a la aplicación, como: un calendario en la vista de la recepcionista para organizar las citas, que el cliente podrá solicitar; y el ciclo de presupuestos y facturas, donde el mecánico jefe realiza el presupuesto inicial, que el cliente decide si aceptarlo, y en tal caso, tras la reparación, se presupuesta la factura final.

Para poder desarrollar estas nuevas funcionalidades estaremos trabajando en las siguientes historias de usuario (que configurarán nuestro Sprint Backlog):
<br> &emsp; HU #23: _Solicitudes de cita_
<br> &emsp; HU #24: _Calendario organizado_
<br> &emsp; HU #16: _Elaboración de presupuestos_
<br> &emsp; HU #17: _Aceptar o rechazar presupuestos_
<br> &emsp; HU #25: _Generar facturas_

Finalmente, llevaremos a cabo pruebas unitarias, de caja negra, de caja blanca,… creando algunas para revisar el código ya escrito y a partir de ahí incorporándolas a nuestro método de trabajo para avanzar con el nuevo código, comprobándolo paso a paso.


## Sprint:

- **Relativo a la modificación y organización de gitHub.**

Lo primero que hemos hecho en este Sprint ha sido abrir en gitHub otro proyecto de Issues donde organizar nuestros objetivos relacionados con el proyecto para poder repartirnos mejor las tareas como grupo y poder llevar un seguimiento de la realización de cada parte de este proyecto, ya sea relativo más a desarrollar la app de cara al cliente (HHU) o más relacionado con la gestión y organización de un proyecto. Así, tras realizar el Sprint Planning, metimos los objetivos de este Sprint, especificando su importancia dentro del proyecto y asignando cada uno a uno o varios integrantes del grupo.

Tras esto, nos pusimos a reorganizar nuestro gitHub para que estuviese mucho más accesible y fuese más visual y, por tanto, más fácil para utilizar o encontrar la información.

Hemos reconfigurado nuestra wiki, separando cada Sprint en una página distinta de cara a que cuando avancemos en el proyecto nos sea más fácil acceder a cada Sprint y no tengamos una página de longitud desmesurada. También hemos hecho de nuestra wiki un punto de información mucho más completo, al añadir toda la información relacionada con el plan de gestión de riesgos, que teníamos separada en un Excel y un Word. A la par que la reconfiguración de nuestra wiki, nos hemos centrado también en el formato de cada página, con el objetivo de que sea mucho más atractiva para el lector y también de crear una cohesión entre todas las páginas de información de nuestra wiki.

Siguiendo con la reorganización del gitHub, hemos unificado los tres proyectos que teníamos de HHU en uno solo, donde se pueda encontrar toda la información para cada historia de usuario sin tener que ir cambiando de proyecto a proyecto. Información que hemos completado, explicando en un breve párrafo cada historia de usuario, además de especificar los criterios de aceptación y justificar el porqué del tamaño e importancia de cada una de ellas. Asimismo, hemos añadido alguna HU  que hemos visto necesaria según ha ido avanzando el proyecto, siguiendo el formato mencionado anteriormente para las que ya teníamos. 
<br><br>

- **Relativo al desarrollo de código de la aplicación.**

Antes de continuar con el desarrollo de la aplicación previsto en el Sprint Planning, encontramos algunos fallos con lo desarrollado en el anterior Sprint.

Primero, nos dimos cuenta de que no había una sincronización entre las diferentes vistas según el rol en el taller, es decir, no cuadraba la información que les aparecía a usuarios con diferentes roles (Por ejemplo, había coches que aparecían como que estaban siendo reparados sin que ningún mecánico los tuviese asignados, o vehículos ya entregados que seguían apareciendo como que estaban en el taller). Por tanto, arreglamos estas desincronizaciones, a lo que le sumamos una mejora de cada perspectiva y la creación de una identidad  visual común para todos.

Después, para evitar errores, pues vimos que se podía entregar y cobrar un coche sin necesitar validación, añadimos que el administrador tenga que confirmar que todo ha ido en orden y la reparación ha finalizado, y solo entonces es cuando ya se puede entregar y cobrar el coche, modificando así los estados en los que se puede encontrar el coche.

Una vez arreglado esto, nos dimos cuenta de que una parte fundamental no la estábamos teniendo en cuenta, el dinero. En primer lugar, no sabíamos el precio de usar cada material, cuánto ganábamos por cada reparación, si teníamos dinero suficiente para comprar más suministros, etc. En resumen, no habíamos desarrollado nada relacionado con el dinero, cuando el principal objetivo de un taller, es obtener ganancias. Por tanto, decidimos añadir una cuenta general del taller (una tesorería), la cual solo es visible desde la perspectiva del admin, y en la cual aparece todo el dinero del taller, y va disminuyendo o aumentado con cada reparación. Para ello, desarrollamos también que cada pieza que use el mecánico se contabilice y se añada al presupuesto de la reparación.

Tras esto, arreglamos un problema que encontramos a la hora de contabilizar los materiales usados, pues un mecánico podía usar más materiales de los disponibles en el taller. Ahora, al solicitar más de los disponibles, salta una alerta tanto por presupuesto superado como por stock insuficiente.

Una vez solucionamos todos estos problemas, nos pusimos a desarrollar las historias de usuario correspondientes a este sprint. En primer lugar, como ya habíamos añadido el dinero al taller, implementamos el sistema de asignación de presupuestos. Mediante el cual, se acuerda un presupuesto inicial con el cliente, y una vez se llega a un acuerdo, el mecánico comienza su trabajo, si durante la reparación el mecánico detecta cualquier otro problema, hemos añadido la funcionalidad que permite insertar fotos del coche del cliente que solo el cliente puede ver, junto con una nota explicando el problema, de este modo, si el cliente está de acuerdo en que el mecánico arregle dicho problema, se modifica el presupuesto y el mecánico tiene luz verde. 

Además, desarrollamos la historia de usuario que permite generar facturas detalladas de cada reparación, en las que se indican el tiempo en taller, los materiales usados, los nuevos problemas que se han detectado, etc. Así, tanto el cliente como el taller puede llevar un registro óptimo de todas sus reparaciones sabiendo exactamente qué partes del coche han sido arregladas. 

Como toda la parte relacionada con el dinero y la asignación de presupuestos y facturas no suponía mucho trabajo y tampoco mostraban un gran avance dentro de la app, creamos también un calendario de citas. Dicho calendario es visible por la recepción del taller, mostrando todas las citas que hay asignadas, y estableciendo la ocupación del taller dicho día en función de cuántas citas haya cada día. Del mismo modo que a cada cliente se le muestran todas sus citas en el taller en la pantalla principal. Por último, hemos añadido una línea temporal a la vista de cada cliente, que indica el estado exacto de su reparación, y su fecha estimada de entrega, la cual puede ir variando en función de los nuevos problemas que se detecten en el coche. 

Al mismo tiempo que desarrollábamos las historias de usuario relativas a este sprint, también migramos la base de datos a una común, para que la aplicación tenga una base de datos común que registre todos los cambios que se realicen independientemente del dispositivo. Este paso es muy importante a la hora de hacer que la aplicación pueda ser usada por cualquier usuario, que es una idea que tenemos pensada desarrollar en futuros sprints. Pues aportaría un gran valor a la aplicación, y supondría un gran avance en la utilidad de la misma.

Finalmente, como en muchas funciones de las que implementamos, el administrador tiene que dar su confirmación primero para que esta empiece a funcionar, añadimos en la vista del administrador un centro de control con todas las notificaciones de las tareas que tiene que confirmar.

## Sprint Review:

En este sprint hemos cumplido con todos los objetivos de forma muy correcta. Desarrollamos correctamente todo el proceso de asignación de presupuestos y creación de facturas. Al mismo tiempo que implementamos un calendario y una línea temporal que son muy útiles para la organización del taller y para la vista del cliente. 

Además, desarrollamos pruebas unitarias para asegurarnos del correcto funcionamiento de la aplicación, que nos permiten seguir avanzando con el desarrollo de nuevas funcionalidades. 

## Sprint Retrospective:
Nos dimos cuenta de que nuestra gestión de riesgos funciona correctamente, pues ocurrió uno de los riesgos previstos, relativo a la programación con IA generativa, y lo solucionamos muy rápidamente sin causar ningún problema a la aplicación. Como no entendíamos del todo el funcionamiento de las pruebas, pues se fueron explicando durante el desarrollo del sprint, el código desarrollado durante este sprint no cumple las reglas TDD.

Al mismo tiempo, que según avanzan los sprints y las semanas, vamos aprendiendo y trabajando de una forma mucho más eficiente, avanzando más rápido y más eficazmente hacia nuestro objetivo. Aplicando la metodología aprendida e integrando nuevas herramientas. 