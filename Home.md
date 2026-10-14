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

(LISTA DE HISTORIAS DE USUARIO QUE HAY QUE TRASLADAR DEL PROYECTO DE LAS HISTORIAS DE USUARIO DEL REPOSITORIO)

#### Sprint:
Hemos comenzado con la escritura de código, tanto del backend, creando una simulación de una base de datos con datos falsos para poder tener algo sobre el que crear el frontend; como del frontend, creando un primer esquema visual simple de la aplicación para ver el funcionamiento de la misma.
Para ello, hemos implementado las siguientes historias de usuario:

(LISTA DE HISTORIAS DE USUARIO QUE HAY QUE TRASLADAR DEL PROYECTO DE LAS HISTORIAS DE USUARIO DEL REPOSITORIO)

También hemos organizado las historias de usuario según el tiempo que requieren, su importancia en el proyecto y según el estado en el que se encuentran.
Para ello, hemos implementado las siguientes historias de usuario:

(LISTA DE HISTORIAS DE USUARIO QUE HAY QUE TRASLADAR DEL PROYECTO DE LAS HISTORIAS DE USUARIO DEL REPOSITORIO)

Además, hemos empezado con la gestión de riesgos, ya que hemos valorado distintos posibles riesgos, y luego los hemos clasificado según su probabilidad y repercusión, para finalmente realizar una priorización para poder enfocarnos en los más importantes.
Para ello, hemos implementado las siguientes historias de usuario:

(LISTA DE HISTORIAS DE USUARIO QUE HAY QUE TRASLADAR DEL PROYECTO DE LAS HISTORIAS DE USUARIO DEL REPOSITORIO)

#### Sprint review:


## Funcionamiento del Software
Esta parte se ira actualizando a medida que se desarrolle el software. Pero en una primera instancia buscamos el siguiente funcionamiento:
### Descripcion General:
Nuestro software tiene como objetivo facilitar la interaccion entre cliente y mecanico, para ello queremos que la aplicacion funcione distinto segun el rol que seas, las distintas vistas son:

**1. Vista como cliente:** Se podra llevar un seguimiento del proceso de reparación, recibir notificaciones y todo de manera privada.

**2. Vista como recepcionista:** El recepcionista del taller (el que te atiende) podra subir los datos de los coches (y la respectiva persona) asi como lo que le ocurre al coche. 

**3. Vista como mecánico jefe (administrador/encargado):** El mecanico jefe podra administrar los distintos problemas de cada coche estableciendo un orden de prioridad de reparación, designando a sus mecánicos a los coches averiados, y siendo notificado del uso de piezas y otros consumibles que afectan al stock de la tienda.

**4. Vista como mecánico:** El mecánico será informado a través del software del coche a reparar, y además podrá ir reportando el estado del coche en función de la reparación y las piezas consumidas.