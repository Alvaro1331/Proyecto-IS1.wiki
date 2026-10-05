# Bienvenido a la wiki de nuestro software de gestion de un taller!

En esta wiki se documentara el proceso de desarrollo, así como el funcionamiento del software.

## Proceso de Desarrollo

### Semana 1:

#### Sprint Planning:
Para la primera semana nuestros objetivos son: fijar una idea clara sobre el proyecto; producir las historias de usuario asociadas a este proyecto; entender, aprender y empezar a funcionar con github; e idilicamente empezar a desarrollar el codigo del proyecto.

#### Sprint:
Nuestra idea de proyecto (y de como lo habiamos planteado) no satisfacía los requisitos que nos exigia el cliente (profesor) acerca del funcionamiento en red. No obstante previamente habiamos desarrollado ya la mayoria de las historias de usuario.

Hemos modificado la idea del proyecto dandole otro enfoque a la premisa "Simulador de taller" y hemos desarrollado las historias de usuario basicas.
Al mismo tiempo hemos empezado a funcionar con GitHub, creacion de cuentas, repositorios y proyectos, y traspaso de informacion de las historias de usuario.

#### Sprint review:
Como este primer sprint ha sido sobre la conceptualizacion del proyecto no ha habido desarrollo. No obstante si hemos logrado el cometido de ir adaptandonos a las nuevas tecnologias como gitHub. Por otro lado también hemos conseguido una idea de proyecto necesaria y suficiente respecto los requisitos del proyecto.


### Sprint 2:

#### Sprint Planning:
Con el objetivo de emepezar el desarrollo del software y al final del sprint enseñar nuestro progreso al cliente, hemos dividido el proyecto principalmente en dos: backend y frontend. El fronted cubre esa parte grafica que visualiza el usuario y que a su vez se puede enseñar al cliente, y el backend es la parte que permite unir los distintos elementos del fronted y almacenar y gestionar toda la informacion que se puede producir.

En este sprint nos vamos a centrar en la creacion de los entornos de trabajo y bases de datos, las primeras interfaces graficas, las funcionalidades logicas que permitan el registro y administracion de los datos del taller respecto a los coches. Para el desarrollo de estos hitos se van a poner en marcha las siguientes historias de usuario: 


(LISTA DE HISTORIAS DE USUARIO QUE HAY QUE TRASLADAR DEL PROYECTO DE LAS HISTORIAS DE USUARIO DEL REPOSITORIO)


## Funcionamiento del Software
Esta parte se ira actualizando a medida que se desarrolle el software. Pero en una primera instancia buscamos el siguiente funcionamiento:
### Descripcion General:
Nuestro software tiene como objetivo facilitar la interaccion entre cliente y mecanico, para ello queremos que la aplicacion funcione distinto segun el rol que seas, las distintas vistas son:

**1. Vista como cliente:** Se podra llevar un seguimiento del proceso de reparación, recibir notificaciones y todo de manera privada.

**2. Vista como recepcionista:** El recepcionista del taller (el que te atiende) podra subir los datos de los coches (y la respectiva persona) asi como lo que le ocurre al coche. 

**3. Vista como mecánico jefe (administrador/encargado):** El mecanico jefe podra administrar los distintos problemas de cada coche estableciendo un orden de prioridad de reparación, designando a sus mecánicos a los coches averiados, y siendo notificado del uso de piezas y otros consumibles que afectan al stock de la tienda.

**4. Vista como mecánico:** El mecánico será informado a través del software del coche a reparar, y además podrá ir reportando el estado del coche en función de la reparación y las piezas consumidas.