## Sprint Planning:
En este sprint, principalmente nos hemos centrado en culminar el desarrollo funcional de cara a la entrega, reforzar la seguridad de la aplicación y preparar todo el repositorio para las Revisiones Técnicas Formales (RTF), teniendo en cuenta tanto las dos revisiones que vamos a realizar como equipo revisor como las dos revisiones que vamos a recibir de otros grupos para detectar posibles mejoras y aplicar los cambios acordados.

Para ello, nos propusimos completar las historias de usuario clave que quedaban pendientes —entre ellas la ordenación por prioridad, el registro cronológico de espera, el temporizador y supervisión de mecánicos, el historial técnico (HU #7, #8, #19, #20 y #21), la seguridad de contraseñas (HU #64), el control de accesos y autenticación en servidor (HU #65) y el almacenamiento permanente de fotografías de incidencias en despliegue (HU #66)— aplicando las reglas de TDD (escribir primero las pruebas, implementar la funcionalidad y ampliar después la batería de tests). Además, planificamos ampliar la suite hasta cubrir la mayoría de historias de usuario y ordenarlas correlativamente según el número de HU para facilitar su consulta en la revisión.

Del mismo modo, orientamos parte del sprint a dejar la documentación y el despliegue en un estado sólido y coherente: unificar y actualizar el catálogo de Historias de Usuario (con su justificación INVEST, criterios de aceptación, prioridad, tamaño y estado real), revisar la Gestión de Riesgos, actualizar el README.md, eliminar duplicidades entre frontend y backend y crear la estructura de carpetas de Revisiones (Revisadores y Revisados) para centralizar las actas de las cuatro sesiones de RTF del sprint.

## Sprint:

Durante los primeros días del sprint (a partir del martes 17) focalizamos gran parte de nuestros esfuerzos en formalizar el documento recopilatorio de Historias de Usuario bajo el criterio INVEST (en HTML y PDF) para las RRTTFF y en implementar las funcionalidades operativas del taller (HU #7, #8, #19, #20 y #21) junto con sus pruebas unitarias. A continuación, dimos un paso importante en ciberseguridad desarrollando la HU #64 para cifrar todas las contraseñas con BCrypt, exigir una fortaleza mínima y migrar las credenciales heredadas sin perder acceso, además de actualizar la Gestión de Riesgos y el README.md.

En la segunda mitad del sprint nos centramos en pulir la arquitectura, el despliegue real en Azure y la eliminación de duplicidades entre frontend y backend. Corregimos el envío de notificaciones a clientes para que la URL base se resuelva dinámicamente sin depender de localhost, ajustamos la configuración global de CORS y reforzamos la seguridad del servidor implementando la HU #65 (sesiones con token Bearer y control de acceso por roles mediante @RequiereRol). Asimismo, desarrollamos la HU #66 siguiendo estrictamente TDD: primero creamos las pruebas unitarias para validar el guardado binario de imágenes en base de datos, después implementamos la persistencia en IncidenciaReparacion (evitando así la pérdida de fotos al reiniciar o redesplegar el contenedor de Azure) y, por último, ampliamos y reordenamos toda la suite hasta alcanzar 84 pruebas unitarias ordenadas por Historia de Usuario, actualizando tanto el documento HTML/PDF de pruebas como el de historias de usuario.

Durante esta fase técnica tuvimos un pequeño problema con los endpoints al apoyarnos en la IA, pero no hubo apenas dificultad en resolverlo gracias al correcto funcionamiento de GitHub como control de versiones, que nos permitió revisar los cambios entre commits, localizar exactamente qué faltaba y dejar el build, el despliegue y las pruebas funcionando sin complicaciones.

Por último, de cara a la recta final del sprint dedicada a las Revisiones Técnicas Formales, dejamos preparada la carpeta Revisiones dividida en Revisadores y Revisados incoporando las actas de las revisiones tanto las recibidas como revisados y las dadas como revisadores, asi como nuestra checklist y documentos de valor.



## Sprint review:


## Sprint retrospective: