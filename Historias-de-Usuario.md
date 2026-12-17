Esta es la página recopilatoria oficial con **todas las Historias de Usuario** de **MotorFlow**, preparada para facilitar su localización y revisión durante las **Revisiones Técnicas Formales (RRTTFF)**.

> ### 📄 Documento PDF Recopilatorio (Listo para RRTTFF)
> - **[📄 Abrir / Ver PDF de Historias de Usuario en GitHub](https://github.com/Alvaro1331/Proyecto-IS1/blob/main/Historias_de_usuario/DOCUMENTO_HISTORIAS_DE_USUARIO.pdf)**
> - **[📥 Descargar PDF directamente desde la Wiki](https://raw.githubusercontent.com/Alvaro1331/Proyecto-IS1/main/Historias_de_usuario/DOCUMENTO_HISTORIAS_DE_USUARIO.pdf)**
> - **[📂 Ver carpeta Historias_de_usuario/ en el repositorio](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Historias_de_usuario)**

---

## 1. Resumen del Tablero HISTORIAS DE USUARIO

* **Total de Historias Ejecutables Activas:** **46 Historias de Usuario** (+ **2 Épicas divididas**: `#14` en `#29` y `#2`, y `#36` en `#68`, `#69`, `#70` y `#4`; más la antigua `#30`, **unificada dentro de `#2`** tras acuerdo de RTF).
* **Estado actual verificado frente al código fuente:** **46 en `Done`** · **0 pendientes / `Sin iniciar`** *(las 2 Épicas `#14` y `#36` figuran como `Dividida en HUs` y no computan como `Done` para evitar doble conteo)*.
* **Distribución por Prioridad (sobre las 46 HU ejecutables):** **13 Alta** · **26 Media** · **7 Baja**.
* **Unidad de estimación y Distribución por Tamaño (`1 día = 1 tarde efectiva de trabajo ≈ 3–4 h`):** **4 Grande (4–5 tardes, 12–18 h máx.)** · **20 Media (2–3 tardes, 6–10 h)** · **22 Pequeño (~1 tarde, 3–4 h)**.
* **Diferencia entre la Épica `HU #36` y la Historia `HU #4` (aclaración RRTTFF):** `HU #36` (*Log-In*) es la épica paraguas que agrupó inicialmente el control de acceso de los cuatro perfiles y que se descompuso por *Splitting* en cuatro historias por rol (`#68` Admin, `#69` Recepción, `#70` Mecánico y `#4` Cliente). Por su parte, `HU #4` es específicamente la historia ejecutable del **portal privado de clientes**, que incorpora flujos exclusivos que no existen en el personal interno: autorregistro público desde la web, auto-vinculación automática de reparaciones previas por teléfono y recuperación de contraseña mediante código temporal de 6 dígitos por correo.
---

## 2. Índice Rápido de Historias de Usuario

| ID | Título | Rol Principal | Prioridad | Tamaño | Estado | Issue |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **HU #2** | Vista y consulta de seguimiento del cliente *(Hija de Épica #14 · unifica #30)* | Cliente | **ALTA** | GRANDE | **Done** | [#2](https://github.com/Alvaro1331/Proyecto-IS1/issues/2) |
| **HU #3** | Notificaciones a clientes | Cliente | **MEDIA** | MEDIA | **Done** | [#3](https://github.com/Alvaro1331/Proyecto-IS1/issues/3) |
| **HU #4** | Inicio de sesión de clientes *(Hija de Épica #36)* | Cliente | **ALTA** | GRANDE | **Done** | [#4](https://github.com/Alvaro1331/Proyecto-IS1/issues/4) |
| **HU #5** | Registro de vehículos | Recepcionista | **ALTA** | MEDIA | **Done** | [#5](https://github.com/Alvaro1331/Proyecto-IS1/issues/5) |
| **HU #6** | Informe de los vehículos | Recepcionista | **ALTA** | PEQUEÑO | **Done** | [#6](https://github.com/Alvaro1331/Proyecto-IS1/issues/6) |
| **HU #7** | Ordenación de prioridad de vehículos según categorías | Administrador | **BAJA** | PEQUEÑO | **Done** | [#7](https://github.com/Alvaro1331/Proyecto-IS1/issues/7) |
| **HU #8** | Registro cronológico | Mecánico Jefe | **MEDIA** | PEQUEÑO | **Done** | [#8](https://github.com/Alvaro1331/Proyecto-IS1/issues/8) |
| **HU #9** | Informar cuando se termina una fase de reparación | Mecánico | **MEDIA** | PEQUEÑO | **Done** | [#9](https://github.com/Alvaro1331/Proyecto-IS1/issues/9) |
| **HU #10** | Orden según estado de reparación | Mecánico Jefe | **MEDIA** | PEQUEÑO | **Done** | [#10](https://github.com/Alvaro1331/Proyecto-IS1/issues/10) |
| **HU #12** | Visualizar gasto de piezas diario | Mecánico Jefe | **MEDIA** | PEQUEÑO | **Done** | [#12](https://github.com/Alvaro1331/Proyecto-IS1/issues/12) |
| **HU #13** | Registro de clientes | Recepcionista | **ALTA** | MEDIA | **Done** | [#13](https://github.com/Alvaro1331/Proyecto-IS1/issues/13) |
| **HU #14** | Actualizaciones en tiempo real *(Épica)* | Sistema (Épica) | — *(Épica)* | — *(Épica)* | **Dividida (#29, #2)** | [#14](https://github.com/Alvaro1331/Proyecto-IS1/issues/14) |
| **HU #15** | Acceder a datos de clientes | Recepcionista | **MEDIA** | MEDIA | **Done** | [#15](https://github.com/Alvaro1331/Proyecto-IS1/issues/15) |
| **HU #16** | Elaboración de presupuestos | Administrador | **MEDIA** | MEDIA | **Done** | [#16](https://github.com/Alvaro1331/Proyecto-IS1/issues/16) |
| **HU #17** | Aceptar o rechazar presupuestos | Cliente | **BAJA** | PEQUEÑO | **Done** | [#17](https://github.com/Alvaro1331/Proyecto-IS1/issues/17) |
| **HU #18** | Añadir pruebas gráficas | Mecánico | **BAJA** | MEDIA | **Done** | [#18](https://github.com/Alvaro1331/Proyecto-IS1/issues/18) |
| **HU #19** | Tiempo invertido en mano de obra | Mecánico | **MEDIA** | MEDIA | **Done** | [#19](https://github.com/Alvaro1331/Proyecto-IS1/issues/19) |
| **HU #20** | Supervisión del trabajo de los mecánicos | Administrador | **MEDIA** | MEDIA | **Done** | [#20](https://github.com/Alvaro1331/Proyecto-IS1/issues/20) |
| **HU #21** | Historial de reparaciones para mecánicos | Mecánico | **MEDIA** | MEDIA | **Done** | [#21](https://github.com/Alvaro1331/Proyecto-IS1/issues/21) |
| **HU #22** | Historial de reparaciones para clientes | Cliente | **MEDIA** | MEDIA | **Done** | [#22](https://github.com/Alvaro1331/Proyecto-IS1/issues/22) |
| **HU #23** | Solicitudes de cita | Cliente | **MEDIA** | MEDIA | **Done** | [#23](https://github.com/Alvaro1331/Proyecto-IS1/issues/23) |
| **HU #24** | Calendario organizado | Recepcionista | **MEDIA** | MEDIA | **Done** | [#24](https://github.com/Alvaro1331/Proyecto-IS1/issues/24) |
| **HU #25** | Generar facturas | Recepcionista | **BAJA** | MEDIA | **Done** | [#25](https://github.com/Alvaro1331/Proyecto-IS1/issues/25) |
| **HU #26** | Terminar y archivar | Recepcionista | **MEDIA** | PEQUEÑO | **Done** | [#26](https://github.com/Alvaro1331/Proyecto-IS1/issues/26) |
| **HU #27** | Alertas por stock bajo | Administrador | **BAJA** | PEQUEÑO | **Done** | [#27](https://github.com/Alvaro1331/Proyecto-IS1/issues/27) |
| **HU #29** | Registro de datos y actividad *(Hija de Épica #14)* | Personal del Taller | **ALTA** | GRANDE | **Done** | [#29](https://github.com/Alvaro1331/Proyecto-IS1/issues/29) |
| **HU #30** | Muestra de datos y actividad *(Absorbida en HU #2 tras RTF)* | Cliente | — | — | **Unificada en #2** | [#30](https://github.com/Alvaro1331/Proyecto-IS1/issues/30) |
| **HU #32** | Registro de piezas | Mecánico / Admin | **MEDIA** | MEDIA | **Done** | [#32](https://github.com/Alvaro1331/Proyecto-IS1/issues/32) |
| **HU #34** | Informar de piezas utilizadas | Mecánico | **MEDIA** | MEDIA | **Done** | [#34](https://github.com/Alvaro1331/Proyecto-IS1/issues/34) |
| **HU #35** | Asignación de mecánicos | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#35](https://github.com/Alvaro1331/Proyecto-IS1/issues/35) |
| **HU #36** | Log-In *(Épica)* | Sistema (Épica) | — *(Épica)* | — *(Épica)* | **Dividida (#4, #68-#70)** | [#36](https://github.com/Alvaro1331/Proyecto-IS1/issues/36) |
| **HU #68** | Inicio de sesión de administrador *(Hija de Épica #36)* | Administrador | **ALTA** | PEQUEÑO | **Done** | [#68](https://github.com/Alvaro1331/Proyecto-IS1/issues/68) |
| **HU #69** | Inicio de sesión de recepcionista *(Hija de Épica #36)* | Recepcionista | **ALTA** | PEQUEÑO | **Done** | [#69](https://github.com/Alvaro1331/Proyecto-IS1/issues/69) |
| **HU #70** | Inicio de sesión de mecánico *(Hija de Épica #36)* | Mecánico | **ALTA** | PEQUEÑO | **Done** | [#70](https://github.com/Alvaro1331/Proyecto-IS1/issues/70) |
| **HU #58** | Recepción de un vehículo con cita previa y apertura automática de orden de reparación | Recepcionista | **MEDIA** | PEQUEÑO | **Done** | [#58](https://github.com/Alvaro1331/Proyecto-IS1/issues/58) |
| **HU #59** | Edición de datos, cambio de rol y baja de empleados del taller | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#59](https://github.com/Alvaro1331/Proyecto-IS1/issues/59) |
| **HU #60** | Edición de datos comerciales y baja de materiales en el inventario del almacén | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#60](https://github.com/Alvaro1331/Proyecto-IS1/issues/60) |
| **HU #61** | Edición de datos y baja de fichas de clientes y vehículos registrados | Recepcionista | **MEDIA** | MEDIA | **Done** | [#61](https://github.com/Alvaro1331/Proyecto-IS1/issues/61) |
| **HU #62** | Cancelación de reparación tras rechazo de presupuesto y retirada del vehículo | Cliente / Recepcionista | **ALTA** | MEDIA | **Done** | [#62](https://github.com/Alvaro1331/Proyecto-IS1/issues/62) |
| **HU #63** | Gestión presencial o telefónica de presupuestos para clientes sin cuenta | Recepcionista / Admin | **ALTA** | PEQUEÑO | **Done** | [#63](https://github.com/Alvaro1331/Proyecto-IS1/issues/63) |
| **HU #64** | Seguridad en contraseñas | Todos los Roles | **ALTA** | MEDIA | **Done** | [#64](https://github.com/Alvaro1331/Proyecto-IS1/issues/64) |
| **HU #65** | Autenticación y control de accesos en el servidor | Todos los Roles | **ALTA** | GRANDE | **Done** | [#65](https://github.com/Alvaro1331/Proyecto-IS1/issues/65) |
| **HU #66** | Almacenamiento permanente de fotos de incidencias en despliegue | Mecánico / Recepcionista | **MEDIA** | MEDIA | **Done** | [#66](https://github.com/Alvaro1331/Proyecto-IS1/issues/66) |
| **HU #67** | Edición del perfil personal, contraseña y datos fiscales desde el área de cliente | Cliente | **MEDIA** | PEQUEÑO | **Done** | [#67](https://github.com/Alvaro1331/Proyecto-IS1/issues/67) |
| **HU #71** | Configuración de calendario de apertura, festivos y cierres del taller | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#71](https://github.com/Alvaro1331/Proyecto-IS1/issues/71) |
| **HU #72** | Selector de tema claro y oscuro en la interfaz web | Todos los Roles | **BAJA** | PEQUEÑO | **Done** | [#72](https://github.com/Alvaro1331/Proyecto-IS1/issues/72) |
| **HU #73** | Configuración económica global del taller | Administrador | **MEDIA** | PEQUEÑO | **Done** | [#73](https://github.com/Alvaro1331/Proyecto-IS1/issues/73) |
| **HU #74** | Control de tesorería, historial de movimientos y reversión de gastos | Administrador | **MEDIA** | MEDIA | **Done** | [#74](https://github.com/Alvaro1331/Proyecto-IS1/issues/74) |
| **HU #75** | Buscador de historial de precios de reparaciones similares | Recepcionista / Admin | **BAJA** | PEQUEÑO | **Done** | [#75](https://github.com/Alvaro1331/Proyecto-IS1/issues/75) |

---

## 3. Catálogo Completo (INVEST, Criterios de Aceptación, Prioridad y Tamaño)

### HU #2 — Vista y consulta de seguimiento del cliente *(Hija de Épica HU #14 · Unifica antigua HU #30 tras RTF)*
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `GRANDE (4–5 tardes, ~12–16 h)` · **Enlace:** [Issue #2](https://github.com/Alvaro1331/Proyecto-IS1/issues/2)

> Como cliente del taller, quiero consultar en tiempo real el avance y estado de la reparación de mi(s) vehículo(s) tanto mediante mi código localizador sin contraseña como desde mi panel personal (vinculando nuevos localizadores), para tener visibilidad completa del servicio y planificarme sin necesidad de llamar o desplazarme al taller.

#### Justificación como Historia de Usuario
Esta historia de usuario (que integra en una única ficha coherente el alcance de la antigua `HU #30` tras el acuerdo de las RRTTFF) cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Se centra exclusivamente en la consulta pública y privada que realiza el cliente sobre las órdenes de reparación existentes, sin bloquear ni interferir con el trabajo interno de mecánicos, almacén o contabilidad.
- **Negociable (N):** Permite acordar una presentación clara con etiquetas de estado por colores, línea temporal de progreso y vinculación de códigos localizadores, manteniendo ocultas las notas internas o márgenes comerciales del taller.
- **Valiosa (V):** Elimina llamadas de seguimiento a recepción, ofrece transparencia inmediata desde casa y protege la privacidad del propietario al buscar por un código único de 8 caracteres en lugar de exponer matrículas.
- **Estimable (E):** Presenta un flujo funcional de consulta rápida, listado privado y vinculación de localizadores claramente delimitado y dimensionable por el equipo.
- **Pequeña (S):** Como historia hija de cliente derivada de la Épica `HU #14`, queda acotada a la vista de seguimiento y vinculación para completarse dentro de un único Sprint de 2 semanas (4–5 tardes).
- **Testeable (T):** Es directamente verificable comprobando la consulta rápida con un localizador válido de 8 caracteres, el rechazo controlado ante localizadores inexistentes, la carga de vehículos en el panel privado y la actualización inmediata ante cambios de estado en el taller.

#### Criterios de Aceptación
1. Si introduzco un código localizador válido de 8 caracteres en la pantalla pública de consulta rápida, entonces la web me muestra al instante la marca, modelo y matrícula de mi vehículo junto a su estado actual ("PENDIENTE", "EN_PROCESO", "FINALIZADA", "CONFIRMADA" o "ENTREGADA") sin exigirme iniciar sesión.
2. Si inicio sesión en mi cuenta personal teniendo uno o varios vehículos en el taller, entonces veo en mi panel privado el listado completo de mis vehículos con su código localizador, descripción de la avería, línea temporal de progreso y estado actualizado.
3. Si inicio sesión y todavía no tengo ningún vehículo en reparación, entonces el sistema me muestra un mensaje claro indicando que no tengo reparaciones activas en este momento.
4. Si introduzco un código localizador válido de 8 caracteres en el apartado de vinculación de mi panel privado, entonces el vehículo queda asociado permanentemente a mi cuenta personal para futuras consultas.
5. Si escribo un código localizador inexistente o incorrecto (tanto en la consulta rápida como al intentar vincularlo), entonces el sistema muestra un aviso claro indicando que no se ha encontrado ninguna reparación con ese código.
6. Si el estado de mi vehículo se actualiza en el taller, entonces al volver a consultar por localizador o desde mi panel privado veo reflejado de inmediato el nuevo estado alcanzado.

- **Prioridad (Alta):** Es esencial para descongestionar la atención telefónica en recepción y constituye una de las dos ramas fundamentales de valor en que se desglosa la épica de seguimiento de actividad en tiempo real.
- **Tamaño (Grande):** Dentro del Sprint supone un esfuerzo alto pero acotado (4–5 tardes, ~12–16 h) al abarcar la pantalla pública de consulta rápida por localizador (`consulta-estado.html`), la visualización detallada con línea temporal en el panel privado (`dashboard-cliente.html`) y la vinculación de reparaciones en el backend.

---
### HU #3 — Notificaciones a clientes
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #3](https://github.com/Alvaro1331/Proyecto-IS1/issues/3)

> Como cliente del taller, quiero recibir notificaciones automáticas en mi panel de usuario y por correo electrónico cuando cambie el estado de mi(s) vehículo(s), para estar informado al instante sobre el avance del servicio sin tener que consultar la aplicación manualmente.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST:

- Independiente (I): Aunque reacciona a los cambios de estado de la reparación, opera como un mecanismo de avisos desacoplado que no bloquea ni altera el trabajo interno del taller.
- Negociable (N): Permite acordar los canales de aviso al cliente (bandeja de notificaciones dentro de la aplicación web y/o envío de correo electrónico) según el alcance técnico del sprint.
- Valiosa (V): Mantiene informado proactivamente al cliente ante cada avance importante (presupuesto listo, inicio de reparación, vehículo listo para recoger o entregado), reduciendo la incertidumbre.
- Estimable (E) y Testeable (T): El disparo de eventos ante cambios de estado y la creación de notificaciones son fácilmente automatizables y verificables mediante pruebas unitarias y de integración.
- Pequeña (S): Está acotada a la generación, consulta y marcado de lectura de alertas sin alterar la lógica mecánica ni contable del taller, involucrando únicamente el flujo de aviso al cliente.

#### Criterios de Aceptación
1. Si el taller cambia el estado de reparación de mi vehículo en el sistema, entonces se genera automáticamente una notificación inmediata en mi buzón del panel de cliente (y/o aviso por correo electrónico) indicando la matrícula del vehículo y el nuevo estado alcanzado.
2. Si el cambio de estado corresponde a "CONFIRMADA" (vehículo listo para recoger), entonces la notificación informa de manera destacada de que la reparación ha finalizado con éxito y que ya puedo pasar por el taller a recoger el vehículo.
3. Si consulto mis notificaciones en el panel del cliente, entonces veo el contador de avisos pendientes de leer y puedo marcarlos como leídos individualmente o todos a la vez.
4. Si ocurre algún fallo puntual en el servidor de correo externo al enviar un aviso por email, entonces el sistema captura el error, registra la notificación igualmente en el panel web del cliente y continúa sin interrumpir el flujo normal de la aplicación.

- **Prioridad (Media):** Es un complemento de alto valor para la experiencia del cliente, aunque la funcionalidad principal de consulta manual del estado no depende de esta automatización para operar.
- **Tamaño (Medio):** Requiere la implementación del sistema de eventos ante cambios de estado en el backend, el almacenamiento de notificaciones en base de datos, el envío de correo y el buzón desplegable de avisos en el panel del cliente.

---

### HU #4 — Inicio de sesión de clientes *(Hija de Épica HU #36)*
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `GRANDE` · **Enlace:** [Issue #4](https://github.com/Alvaro1331/Proyecto-IS1/issues/4)

> Como cliente del taller, quiero poder registrar una cuenta personal protegida, iniciar sesión y recuperar mi contraseña en caso de olvido, para garantizar que solo yo pueda acceder de forma privada a la información de mis vehículos en reparación y a su historial.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Constituye la historia hija para el rol **Cliente** resultante de dividir la **Épica `HU #36` (Log-In)**, separada del acceso interno del personal del taller (`HU #68`, `HU #69` y `HU #70`). Sienta las bases de identidad y gestión de cuenta del cliente sin bloquear el modelado interno de las órdenes de reparación en el taller.
- **Negociable (N):** Permite acordar los campos de registro del cliente, el inicio de sesión tanto por correo electrónico como por teléfono y el mecanismo de recuperación de contraseña (mediante código de verificación de 6 dígitos enviado al correo electrónico).
- **Valiosa (V):** Garantiza la privacidad de datos sensibles del cliente (matrículas, presupuestos y facturas) y le permite gestionar su acceso de forma autónoma sin llamar al taller si olvida su clave.
- **Estimable (E) y Testeable (T):** Es verificable mediante pruebas de registro, autenticación, recuperación de clave, aislamiento estricto de datos por identificador de cliente y bloqueo de acceso a las vistas internas de empleados.
- **Pequeña (S):** Al desgajarse de la Épica `HU #36` como historia específica del área de clientes, queda acotada al flujo completo de cuenta y acceso privado del cliente dentro de un único Sprint.

#### Criterios de Aceptación
1. Si me registro como nuevo cliente o introduzco mis credenciales válidas (correo electrónico o teléfono y contraseña) en la pestaña de Área Clientes de `login.html`, entonces el servidor valida la contraseña contra el hash BCrypt almacenado (`/api/clientes/login`), guarda la sesión en el navegador y me redirige automáticamente a mi panel privado (`dashboard-cliente.html`).
2. Si estoy autenticado en la plataforma, entonces el sistema solo me muestra los vehículos y reparaciones asociados a mi identificador de cliente, impidiendo estrictamente el acceso a datos de otros usuarios.
3. Si olvido mi contraseña y solicito recuperarla introduciendo mi correo electrónico, entonces el sistema genera un código temporal de 6 dígitos con caducidad que me permite restablecer una nueva contraseña de forma segura.
4. Si intento acceder mediante una URL directa al panel privado de clientes (`dashboard-cliente.html`) sin haber iniciado sesión previamente, o si siendo cliente autenticado intento entrar a los paneles internos del personal del taller (`dashboard-admin.html`, `dashboard-recepcionista.html` o `dashboard-mecanico.html`), entonces el sistema bloquea el acceso y me redirige a la pantalla de inicio de sesión (`login.html`).
5. Si introduzco un correo o teléfono inexistente, una contraseña incorrecta o intento iniciar sesión con una ficha de cliente presencial sin cuenta registrada, entonces el sistema me muestra un mensaje de error claro sin crear sesión ni cambiar de página.
6. Si decido cerrar sesión de forma voluntaria, entonces la sesión activa se elimina de inmediato de `sessionStorage` y se me redirige a la pantalla de inicio de sesión.
7. Si me registro como nuevo cliente indicando el mismo número de teléfono con el que el taller ya me había dado de alta en mostrador, entonces el sistema vincula automáticamente a mi cuenta todos mis vehículos y reparaciones previas existentes sin necesidad de introducir manualmente sus códigos localizadores.

- **Prioridad (Alta):** Es un pilar fundamental para la seguridad y privacidad del cliente, además de ser imprescindible para asociar de manera única a cada propietario con sus vehículos, citas, presupuestos y facturas.
- **Tamaño (Grande):** Dentro del Sprint supone una tarea de envergadura alta (4–5 tardes) porque abarca el alta de cuenta de cliente, el inicio de sesión, el flujo de recuperación de contraseña por correo con código temporal y la protección de acceso a sus datos privados. Constituye la historia hija de rol Cliente dentro de las 4 historias en las que se divide la Épica `HU #36`.

---

### HU #5 — Registro de vehículos
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #5](https://github.com/Alvaro1331/Proyecto-IS1/issues/5)

> Como recepcionista del taller, quiero registrar la entrada de los vehículos que ingresan al taller asociando sus datos y los del cliente, para dar de alta la orden de trabajo y comenzar la gestión del servicio.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST:

- Independiente (I): No depende del módulo de consulta pública del cliente ni de la facturación final para ser funcional a nivel administrativo en recepción.
- Negociable (N): Permite acordar los campos mínimos obligatorios requeridos en el formulario de recepción (matrícula, marca, modelo, propietario y descripción de la avería) para una primera entrega.
- Valiosa (V): Es el punto de partida operativo de todo el proceso en el taller, permitiendo la trazabilidad técnica y organizativa del trabajo desde el primer minuto y generando el código localizador único de 8 caracteres.
- Estimable (E) y Testeable (T): Es fácilmente verificable comprobando la validación del formato de matrícula, la creación y persistencia de los registros en la base de datos y la generación del localizador.
- Pequeña (S): Se limita al flujo de registro inicial del vehículo y su orden de entrada sin incluir la edición avanzada de presupuestos desglosados ni el cobro final.

#### Criterios de Aceptación
1. Si introduzco los datos obligatorios del vehículo (matrícula válida, marca y modelo), lo asocio a un cliente existente y registro el motivo de entrada, entonces el sistema crea la orden de reparación con el estado inicial "PENDIENTE", genera su código localizador único de 8 caracteres y me devuelve una confirmación de registro exitoso.
2. Si intento registrar un vehículo con una matrícula que ya está dada de alta en el sistema o con un formato de matrícula no válido, entonces el sistema bloquea el duplicado o formato erróneo y me muestra un aviso claro en pantalla.
3. Si intento registrar un vehículo dejando campos obligatorios en blanco (ej. matrícula, marca o cliente sin seleccionar), entonces el sistema bloquea el guardado y me señala claramente los campos pendientes por completar.
4. Si el cliente que entrega el coche es nuevo en el taller, entonces el panel de recepción me permite darlo de alta previamente de forma rápida para asociarlo inmediatamente a su vehículo.

- **Prioridad (Alta):** Es un proceso imprescindible de la operativa diaria; sin el registro inicial en recepción no existe información para que los mecánicos trabajen ni para que el cliente pueda consultar el estado de su vehículo.
- **Tamaño (Medio):** Involucra la creación de formularios con validación en frontend y backend (formato de matrícula y control de duplicados), la integración con las entidades de cliente y vehículo en base de datos, y la lógica de apertura de la orden de reparación inicial.

---

### HU #6 — Informe de los vehículos
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #6](https://github.com/Alvaro1331/Proyecto-IS1/issues/6)

> Como recepcionista del taller, quiero registrar las observaciones y detalles específicos reportados por el cliente en la orden del vehículo, para transmitir de forma clara los síntomas o peticiones a los mecánicos encargados de la reparación.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST: es Independiente (I) porque actúa como un módulo complementario al registro del vehículo sin bloquear el flujo principal de entrada; Negociable (N) al permitir acordar el formato de captura (ej. campo de texto libre con etiquetas o lista de comprobación inicial); Valiosa (V) ya que evita la pérdida o mala interpretación de la información clave entregada por el cliente, mejorando la precisión en el diagnóstico técnico; Estimable (E) y Testeable (T) mediante la verificación del guardado y correcta visualización de las notas en la ficha de la orden; y Pequeña (S) porque se limita a la edición e incorporación de una descripción dentro de la orden existente.

#### Criterios de Aceptación
1. Si abro una orden de trabajo activa e introduzco notas o detalles (ej. síntomas, ruidos, peticiones especiales), entonces el sistema guarda la información asociada a esa orden y muestra la fecha, hora y autor del apunte.
2. Si el mecánico o el equipo técnico consulta la orden del vehículo, entonces puede visualizar las observaciones del recepcionista de forma clara y destacada antes de iniciar la revisión.
3. Si necesito añadir información adicional durante el proceso de recepción, entonces el sistema me permite anexar nuevas notas sin sobrescribir las observaciones registradas previamente.
4. Si me dispongo a guardar una orden sin haber introducido ninguna observación técnica, entonces el sistema me solicita confirmación o me permite continuar dejando el campo como opcional.

- **Prioridad (Alta):** Es fundamental para la comunicación interna entre el personal de atención al cliente y el equipo técnico, reduciendo errores en el diagnóstico y garantizando que se atiendan todas las solicitudes del cliente.
- **Tamaño (Pequeño):** Requiere únicamente la adición de un campo de texto enriquecido o historial de notas en la entidad de la orden de trabajo existente, junto con su persistencia y visualización en la interfaz.

---

### HU #7 — Ordenación de prioridad de vehículos según categorías
**Estado:** `Done` · **Prioridad:** `BAJA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #7](https://github.com/Alvaro1331/Proyecto-IS1/issues/7)

> Como mecánico jefe (administrador) del taller, quiero ordenar y filtrar la lista de vehículos según distintos criterios operativos (orden de llegada, tiempo estimado de reparación o espera de piezas), para priorizar las averías más urgentes y optimizar el reparto de trabajo en el taller.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST:

- Independiente (I): No afecta al registro ni a la consulta de los vehículos por parte del cliente; simplemente mejora la forma en que el jefe de taller los organiza y visualiza en su panel.
- Negociable (N): Permite acordar con el equipo cuáles serán las opciones de ordenación iniciales más útiles para la gestión diaria.
- Valiosa (V): Optimiza el flujo de trabajo en la zona de reparación y ayuda a repartir las tareas según la prioridad o la carga de trabajo acumulada.
- Estimable (E) y Testeable (T): Se comprueba fácilmente verificando que la lista de reparaciones responde y se reordena correctamente al cambiar el criterio elegido.
- Pequeña (S): Se limita a reorganizar y filtrar en pantalla la información de las reparaciones que ya existe en el sistema.

#### Criterios de Aceptación
1. Si selecciono el criterio "Orden de llegada", entonces la pantalla me muestra los vehículos ordenados del más antiguo al más reciente según su fecha de entrada en el taller.
2. Si elijo el criterio "Tiempo estimado de reparación", entonces los vehículos se organizan de menor a mayor (o viceversa) según la duración prevista del trabajo.
3. Si selecciono la opción "Uso de piezas", entonces puedo agrupar o ver primero los vehículos según los materiales requeridos o consumidos en la intervención.
4. Si cambio de criterio de ordenación, entonces la lista se actualiza al instante en pantalla sin necesidad de recargar la página completa.

- **Prioridad (Baja):** Es una herramienta de apoyo organizativo muy útil para la eficiencia diaria, pero el taller puede seguir operando con la lista estándar mientras se completan otras funciones principales.
- **Tamaño (Pequeño):** Aprovecha los datos que ya están guardados en el sistema y solo requiere añadir los controles de selección y ordenar dinámicamente los elementos en la pantalla.

---

### HU #8 — Registro cronológico
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #8](https://github.com/Alvaro1331/Proyecto-IS1/issues/8)

> Como mecánico jefe, quiero disponer de un registro organizado por fecha y hora de llegada de cada vehículo, para dar prioridad a los coches que llevan más tiempo esperando y decidir fácilmente cuál entra a reparación a continuación.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST: es Independiente (I) porque utiliza la fecha de entrada registrada en la recepción sin interferir con otros procesos del taller; Negociable (N) al permitir acordar cómo se presenta la línea de tiempo (ej. una lista cronológica simple o una vista con indicadores visuales de tiempo transcurrido); Valiosa (V) ya que garantiza una gestión justa del turno de atención, evitando retrasos excesivos en vehículos antiguos y mejorando la satisfacción general del cliente; Estimable (E) y Testeable (T) mediante la verificación de que la lista sitúa siempre en primer lugar los vehículos con mayor tiempo de estancia; y Pequeña (S) porque se limita a mostrar un historial ordenado por fecha de ingreso sin añadir procesos complejos.

#### Criterios de Aceptación
1. Si accedo a la vista del registro cronológico, entonces el sistema me muestra la lista de vehículos pendientes ordenada automáticamente desde el que lleva más tiempo en el taller hasta el más reciente.
2. Si consulto un vehículo de la lista, entonces puedo ver claramente la fecha, la hora exacta de entrada y el tiempo total transcurrido en el taller (ej. 2 días y 4 horas).
3. Si un mecánico comienza a trabajar en un vehículo y su estado cambia a "En reparación", entonces ese coche sale de la lista de espera cronológica para no confundir la planificación.
4. Si ingresa un nuevo vehículo en recepción, entonces se añade automáticamente al final del registro cronológico respetando su hora de llegada.

- **Prioridad (Media):** Ayuda a mantener un flujo de trabajo ordenado y a evitar descuidos con reparaciones antiguas, aunque la operativa básica del taller puede funcionar temporalmente con listas estándar.
- **Tamaño (Pequeño):** Utiliza la marca de tiempo (timestamp) que se guarda al registrar el vehículo en la recepción y solo requiere calcular el tiempo de estancia y mostrarlo de forma ordenada en pantalla.

---

### HU #9 — Informar cuando se termina una fase de reparación
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #9](https://github.com/Alvaro1331/Proyecto-IS1/issues/9)

> Como mecánico, quiero marcar el cierre de cada fase de reparación en la orden de trabajo, para que el taller conozca el avance exacto del vehículo y se pueda organizar la siguiente tarea sin demoras.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST: es Independiente (I) porque no depende del sistema de notificaciones ni de la vista del cliente para funcionar dentro de la zona de trabajo; Negociable (N) al permitir acordar si el marcado de fases se hace mediante casillas de verificación (checklists) o un botón de avance rápido; Valiosa (V) ya que aporta visibilidad interna en tiempo real sobre la evolución del trabajo, facilitando la coordinación entre mecánicos y la asignación de elevadores o herramientas; Estimable (E) y Testeable (T) mediante la comprobación de que el cambio de fase se guarda y refleja correctamente en el sistema; y Pequeña (S) porque se centra únicamente en la acción de actualizar las etapas del trabajo activo.

#### Criterios de Aceptación
1. Si estoy trabajando en un vehículo y completo una tarea (ej. Diagnóstico completado, Desmontaje finalizado o Cambio de pieza realizado), entonces puedo marcar esa fase como terminada desde la ficha del vehículo.
2. Si marco una fase como completada, entonces el sistema registra de forma automática la fecha, hora exacta y el mecánico que finalizó dicha etapa.
3. Si activo la finalización de una fase, entonces el sistema muestra de forma clara cuál es la siguiente tarea pendiente en el flujo de trabajo del vehículo.
4. Si marco por error una fase como terminada, entonces el sistema me permite desmarcarla o corregir el estado previa confirmación para evitar errores de seguimiento.

- **Prioridad (Media):** Aporta un gran control sobre el rendimiento interno y la logística del taller, aunque no bloquea las reparaciones si el equipo trabaja con órdenes en formato físico.
- **Tamaño (Pequeño):** Aprovecha la orden de trabajo existente y solo añade un listado de etapas actualizable con un clic en la interfaz del mecánico.

---

### HU #10 — Orden según estado de reparación
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #10](https://github.com/Alvaro1331/Proyecto-IS1/issues/10)

> Como mecánico jefe, quiero ver los vehículos agrupados según su estado de reparación (ej. En diagnóstico, Esperando piezas, En reparación, Listo), para tener una visión clara de la carga de trabajo del taller y distribuir mejor las tareas entre los mecánicos.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST: es Independiente (I) porque no modifica los datos de los vehículos ni interfiere con las notificaciones, solo organiza la forma de visualizarlos; Negociable (N) al permitir acordar el formato visual de agrupación (ej. por columnas estilo tablero o por pestañas separadas); Valiosa (V) ya que evita confusiones sobre el progreso global del taller, permite detectar cuellos de botella (como acumulación de coches esperando piezas) y optimiza el uso de los espacios de trabajo; Estimable (E) y Testeable (T) mediante la comprobación de que cada vehículo aparece reflejado en su categoría correspondiente; y Pequeña (S) porque se limita a clasificar y presentar los registros existentes en pantalla.

#### Criterios de Aceptación
1. Si accedo a la vista de organización del taller, entonces el sistema me muestra los vehículos agrupados claramente por su columna o sección de estado actual.
2. Si el estado de un vehículo cambia (por ejemplo, cuando un mecánico termina una etapa), entonces el coche se desplaza automáticamente a la categoría que le corresponde sin tener que reordenarlo manualmente.
3. Si consulto una categoría específica (ej. Esperando piezas), entonces puedo ver el número total de vehículos retenidos en ese estado para identificar posibles bloqueos en el taller.
4. Si filtro por un estado en particular, entonces la pantalla se limpia para mostrarme únicamente los vehículos que se encuentran en esa fase de trabajo.

- **Prioridad (Media):** Facilita enormemente la gestión del trabajo diario y la coordinación del equipo, aunque el taller puede seguir operando con listados básicos mientras se desarrollan otras partes críticas.
- **Tamaño (Pequeño):** Aprovecha el campo de estado que ya tienen asignado los vehículos en la base de datos y solo requiere estructurar la interfaz para mostrarlos agrupados visualmente.

---

### HU #12 — Visualizar gasto de piezas diario
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #12](https://github.com/Alvaro1331/Proyecto-IS1/issues/12)

> Como mecánico jefe, quiero consultar un resumen diario del número y tipo de piezas utilizadas en las reparaciones, para llevar un control preciso del inventario y saber qué repuestos necesito reponer en el taller.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST: es Independiente (I) porque lee el registro de repuestos asociados a las órdenes de trabajo sin bloquear la gestión de los vehículos; Negociable (N) al permitir acordar el formato de presentación (ej. un listado acumulado del día o un reporte descargable sencillo); Valiosa (V) ya que evita la falta de recambios esenciales, previene descuadres entre el stock físico y el registro, y agiliza los pedidos a proveedores; Estimable (E) y Testeable (T) mediante la verificación de que la suma de piezas usadas en las reparaciones coincide exactamente con el total diario mostrado; y Pequeña (S) porque se limita a realizar un conteo y agrupado de los componentes registrados durante la jornada.

#### Criterios de Aceptación
1. Si accedo a la sección de control de piezas, entonces el sistema me muestra el total de repuestos empleados durante el día de hoy, agrupados por nombre y tipo de pieza (ej. 4 filtros de aceite, 2 juegos de pastillas de freno).
2. Si selecciono un tipo de pieza de la lista diaria, entonces puedo ver en qué órdenes de trabajo o vehículos específicos se utilizó cada repuesto.
3. Si cambio la fecha de consulta a un día anterior, entonces el sistema actualiza la pantalla para mostrarme el historial de piezas consumidas en esa jornada específica.
4. Si en el día actual no se ha registrado el uso de ninguna pieza, entonces el sistema me muestra el mensaje: "No se han registrado consumos de piezas en el día de hoy".

- **Prioridad (Media):** Es una herramienta muy útil para el control de inventario y la planificación de compras, aunque la operativa de reparación en el taller puede continuar mientras se consolida este reporte.
- **Tamaño (Pequeño):** Aprovecha el registro de materiales que se añaden a las órdenes de trabajo y solo requiere sumar y agrupar las cantidades por fecha en una pantalla de consulta.

---

### HU #13 — Registro de clientes
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #13](https://github.com/Alvaro1331/Proyecto-IS1/issues/13)

> Como recepcionista del taller, quiero registrar los datos personales y de contacto de los nuevos clientes, para mantener una base de datos organizada y poder asociarlos rápidamente a sus vehículos y órdenes de trabajo.

#### Justificación como Historia de Usuario
Esta historia de usuario cumple íntegramente con el criterio INVEST: es Independiente (I) porque sienta la ficha base del cliente sin depender de la existencia previa de un vehículo o reparación; Negociable (N) al permitir acordar con el equipo los campos de contacto mínimos obligatorios para una primera versión (ej. nombre, teléfono y DNI/CIF); Valiosa (V) ya que es imprescindible para la comunicación diaria con el cliente, el cumplimiento normativo de datos y la gestión administrativa del taller; Estimable (E) y Testeable (T) mediante la verificación de la correcta creación, validación y guardado de los perfiles en el sistema; y Pequeña (S) porque se centra exclusivamente en el alta y almacenamiento inicial de datos de contacto sin abarcar la facturación o historiales complejos.

#### Criterios de Aceptación
1. Si introduzco los datos obligatorios del cliente (DNI/CIF, nombre, apellidos, teléfono y correo electrónico) y guardo el formulario, entonces el sistema crea la ficha del cliente y me confirma que los datos se han guardado correctamente.
2. Si intento registrar a un cliente con un DNI/CIF que ya existe en la base de datos, entonces el sistema me avisa del duplicado y me muestra la ficha guardada previamente para evitar cuentas repetidas.
3. Si dejo campos obligatorios vacíos o introduzco un formato de teléfono/correo no válido, entonces el sistema me señala los errores en la pantalla y no permite guardar el registro hasta corregirlos.
4. Si necesito localizar a un cliente recién creado para asociarlo a un vehículo, entonces el sistema me permite buscarlo por su nombre, teléfono o DNI de forma inmediata.

- **Prioridad (Alta):** Es un pilar básico para la gestión del taller; sin los datos del cliente guardados no es posible formalizar órdenes de reparación de manera correcta ni contactar con ellos para avisos o entregas.
- **Tamaño (Medio):** Involucra la creación del formulario de captura en la interfaz, las validaciones de campos (formatos de DNI, teléfono y correo), el control de duplicados y la persistencia segura de los datos en el sistema.

---

### HU #14 — Actualizaciones en tiempo real *(Épica)*
**Estado:** `Dividida en HU #29 y HU #2` *(no suma como Done independiente)* · **Enlace:** [Issue #14](https://github.com/Alvaro1331/Proyecto-IS1/issues/14)

> [ÉPICA] Como usuario del sistema (cliente o miembro del personal del taller), quiero que los cambios en el estado de los vehículos, piezas e intervenciones se reflejen en tiempo real en toda la plataforma, para mantener sincronizado el trabajo del taller y la información que consulta el cliente.

#### Justificación de División (Splitting según criterio INVEST)
Esta funcionalidad originalmente abarcaba a todo el taller y a los clientes al mismo tiempo, por lo que no cumplía el criterio Pequeña (S - Small) de INVEST al superar la cota máxima de 5 tardes dentro de un único Sprint de 2 semanas.

En lugar de abordar todo el trabajo junto ni contabilizar esta épica como historia `Done` independiente, se clasifica como **Épica** y se descompone en dos Historias de Usuario independientes y manejables:

- **HU #29 (Registro de datos y actividad):** Enfocada en los paneles internos de trabajo para el personal del taller (recepcionista, mecánico y administrador).
- **HU #2 (Vista y consulta de seguimiento del cliente — unifica antigua HU #30 tras RTF):** Enfocada en la consulta pública rápida por código localizador y el seguimiento/vinculación en el panel privado del cliente.

---
### HU #15 — Acceder a datos de clientes
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #15](https://github.com/Alvaro1331/Proyecto-IS1/issues/15)

> Como recepcionista del taller, quiero buscar y consultar los datos de los clientes y sus vehículos, para poder atender de forma rápida y personalizada a quien llame por teléfono o venga al mostrador.

#### Justificación como Historia de Usuario
Esta historia cumple con el criterio INVEST de manera equilibrada y clara:

- Independiente (I): Se centra únicamente en consultar información que ya existe en el taller (clientes y vehículos), sin depender de si esos coches tienen o no una reparación en marcha en ese momento.
- Negociable (N): Podemos acordar entre nosotros qué datos mostrar de un primer vistazo en la lista rápida (por ejemplo, el nombre y el teléfono) antes de abrir la ficha completa con todos los detalles.
- Valiosa (V): Aporta una ayuda enorme en la atención diaria: cuando un cliente entra por la puerta o llama con dudas, el recepcionista puede saber en pocos segundos quién es, cuántos coches tiene y cómo contactarle sin hacerle esperar.
- Estimable (E): Es muy fácil de calcular y repartir, ya que consiste en diseñar el recuadro de búsqueda en la pantalla de recepción y organizar cómo se muestran los datos del cliente y sus vehículos en tarjetas o tablas ordenadas.
- Pequeña (S): Tiene un tamaño muy cómodo para el sprint porque se limita a buscar y mostrar información en pantalla; no modifica datos, no crea averías ni toca presupuestos.
- Testeable (T): Se puede comprobar en las pruebas con facilidad: escribimos un DNI, un teléfono o una matrícula de prueba y verificamos que la web nos devuelve al cliente correcto con sus coches asociados.

#### Criterios de Aceptación
1. Si escribo un DNI, un número de teléfono o una matrícula en el buscador del panel de recepción, entonces el sistema me muestra la lista de coincidencias encontradas de forma inmediata.
2. Si elijo a un cliente de los resultados, entonces la pantalla me abre su ficha completa mostrando sus datos de contacto (nombre, apellidos, DNI, teléfono y correo) junto con la lista de sus vehículos (matrícula, marca y modelo).
3. Si realizo una búsqueda y no coincide con ningún registro, entonces la pantalla me muestra un aviso claro de que no se ha encontrado nada y me muestra un botón directo para registrar al cliente como nuevo.
4. Si una persona que no tiene rol de recepcionista o administrador intenta entrar a esta sección de búsqueda, entonces la web bloquea la pantalla para proteger la privacidad de los datos personales.

- **Prioridad (Media):** Es muy útil para la atención al público y el orden del taller, pero el núcleo de reparaciones puede seguir funcionando con datos de prueba si esta pantalla se deja para después del alta básica de clientes y coches.
- **Tamaño (Medio):** Comprende la creación del buscador en la pantalla de recepción, el diseño de la vista donde se muestran juntos los datos de la persona y sus vehículos, y el aviso visual cuando no se localiza ninguna coincidencia.

---

### HU #16 — Elaboración de presupuestos
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #16](https://github.com/Alvaro1331/Proyecto-IS1/issues/16)

> Como administrador del taller, quiero fijar el presupuesto desglosando mano de obra y límite de piezas para cambiar el estado a "PENDIENTE_ACEPTACION", permitiendo que el cliente revise el importe y decida si autoriza la reparación.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en establecer los importes económicos de una avería registrada, funcionando por sí sola sin depender de que el mecánico haya comenzado a trabajar ni del cobro final.
- Negociable (N): Podemos acordar entre nosotros si el desglose se introduce mediante importes numéricos directos (horas estimadas, precio por hora y tope para materiales) o si toma como referencia la estimación que anotó recepción al recibir el coche.
- Valiosa (V): Es clave para el control del dinero y la transparencia: fija el coste que verá el cliente para decidir si sigue adelante y, al mismo tiempo, establece el límite de gasto en piezas que tendrá permitido el mecánico.
- Estimable (E): Es fácil de medir y repartir en el equipo, ya que consiste en diseñar el formulario de importes en el panel de administración, calcular el total y actualizar el estado de la reparación en el servidor.
- Pequeña (S): Tiene un alcance acotado y manejable para el sprint: calcula la suma en pantalla, guarda las cantidades y cambia el estado a "PENDIENTE_ACEPTACION", sin meterse todavía en la pasarela de pago ni en la entrega del coche.
- Testeable (T): Se verifica con facilidad durante las pruebas: introducimos las cifras, comprobamos que el total se calcula bien y verificamos que la avería pasa al estado "PENDIENTE_ACEPTACION", quedando visible para que el cliente tome su decisión.

#### Criterios de Aceptación
1. Si estoy en el panel de administración revisando una avería registrada, entonces el sistema me muestra un formulario para introducir las horas estimadas de mano de obra, el coste por hora y el importe máximo autorizado para piezas.
2. Si introduzco estos importes, entonces la pantalla calcula y muestra de forma automática el total sumando la mano de obra y el tope de piezas previsto.
3. Si intento guardar el presupuesto con campos vacíos, con valores negativos o con importes iguales a cero, entonces el sistema me muestra un aviso de error y no guarda los cambios hasta que introduzca números válidos.
4. Si confirmo y guardo el presupuesto con datos válidos, entonces el sistema actualiza el estado de la avería a "PENDIENTE_ACEPTACION", guarda el presupuesto total para el cliente y deja fijado el tope de piezas para el mecánico.

- **Prioridad (Media):** Es indispensable para dar transparencia económica al cliente y fijar los límites de gasto interno, pero no impide probar de forma aislada la asignación de mecánicos con datos de prueba si se deja para después del alta básica de reparaciones.
- **Tamaño (Medio):** Comprende la creación del formulario de cálculo dentro del panel del administrador con el diseño corporativo azul (modo claro/oscuro), la suma automática de los conceptos en pantalla y el envío de los importes y del nuevo estado al servidor.

---

### HU #17 — Aceptar o rechazar presupuestos
**Estado:** `Done` · **Prioridad:** `BAJA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #17](https://github.com/Alvaro1331/Proyecto-IS1/issues/17)

> Como cliente del taller con cuenta, quiero poder aceptar o rechazar el presupuesto de mi coche introduciendo mi contraseña, para autorizar o denegar el inicio del arreglo de forma rápida y segura desde mi móvil u ordenador.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en la decisión del cliente sobre el presupuesto. Funciona por sí sola en cuanto el taller deja el coche en estado "PENDIENTE_ACEPTACION", sin depender de la facturación posterior ni de cómo el mecánico organice sus herramientas.
- Negociable (N): Podemos acordar entre nosotros si al rechazar es obligatorio escribir un motivo o si es opcional, y cómo mostrar la ventana donde se pide la contraseña para que sea cómoda de usar.
- Valiosa (V): Ahorra llamadas y esperas innecesarias: el cliente decide cuándo y cómo dar el visto bueno sin desplazarse al taller, y la confirmación con contraseña asegura que nadie acepte o rechace un gasto importante por error o sin permiso.
- Estimable (E): Es fácil de medir y programar: consiste en mostrar los dos botones en el panel del cliente, abrir una ventanita para pedir la contraseña y enviar al servidor la orden para cambiar el estado.
- Pequeña (S): Tiene un alcance muy bien delimitado para el sprint: solo gestiona la validación de la contraseña y la actualización del estado del presupuesto a "ACEPTADO" o "RECHAZADO".
- Testeable (T): Es muy fácil de comprobar en las pruebas: entramos como cliente, pulsamos en aceptar o rechazar, probamos a meter una contraseña errónea para ver que falla y luego la correcta para comprobar que el estado cambia al que corresponde.

#### Criterios de Aceptación
1. Si inicio sesión como cliente y consulto una reparación en estado "PENDIENTE_ACEPTACION", entonces la web me muestra el importe del presupuesto y dos botones claros: "Aceptar Presupuesto" y "Rechazar Presupuesto".
2. Si pulso cualquiera de los dos botones, entonces la pantalla me abre una ventana emergente pidiéndome escribir la contraseña de mi cuenta para confirmar mi decisión (y un campo opcional para explicar el motivo si elijo rechazar).
3. Si introduzco mi contraseña correctamente y confirmo la aceptación, entonces el sistema cambia el estado del presupuesto a "ACEPTADO" y deja la avería lista para que el taller comience a trabajar.
4. Si introduzco mi contraseña correctamente y confirmo el rechazo, entonces el sistema cambia el estado a "RECHAZADO", guarda el motivo si lo he escrito y avisa al taller de que el cliente no aprueba el gasto.
5. Si escribo mal mi contraseña en la ventana emergente, entonces la web me muestra un aviso de error indicando que la contraseña no es válida, no cambia el estado del coche y me permite volver a intentarlo.
6. Si una reparación ya se encuentra previamente en estado "ACEPTADO" o "RECHAZADO", entonces los botones de acción aparecen bloqueados o desactivados para impedir cambios repetidos.

- **Prioridad (Baja):** Es una función muy cómoda y moderna de cara al cliente, pero no bloquea el trabajo diario del taller si al principio el personal confirma los presupuestos por teléfono. Puede desarrollarse tras tener bien asentada la creación de averías y la asignación de mecánicos.
- **Tamaño (Pequeño):** Requiere añadir en el panel privado del cliente los botones de acción, una ventana emergente sencilla con el campo de contraseña y conectar la respuesta con el servidor para comprobar las credenciales y guardar el nuevo estado.

---

### HU #18 — Añadir pruebas gráficas
**Estado:** `Done` · **Prioridad:** `BAJA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #18](https://github.com/Alvaro1331/Proyecto-IS1/issues/18)

> Como mecánico del taller, quiero adjuntar fotos de las piezas rotas o desgastadas a la reparación de un coche, para que el cliente pueda ver claramente la avería y entienda por qué es necesario arreglarla o sustituirla.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro equipo:

- Independiente (I): Se centra únicamente en añadir fotos a una reparación ya asignada. Funciona de manera autónoma sin depender del inventario del almacén ni de la facturación o cobro final del vehículo.
- Negociable (N): Podemos acordar entre nosotros un límite máximo de imágenes por coche (por ejemplo, permitir hasta 3 fotos de prueba) y prescindir de archivos pesados como vídeos para no complicar el servidor en este primer proyecto.
- Valiosa (V): Aporta una enorme confianza y claridad al cliente al permitirle ver el problema real con sus propios ojos, facilitando que dé su visto bueno a los presupuestos sin desconfiar del taller.
- Estimable (E): Es fácil de medir y calcular: consiste en añadir un botón de selección de archivos en la pantalla del mecánico, enviar la imagen guardándola en el sistema y mostrar la miniatura en pantalla.
- Pequeña (S): Al limitarla a imágenes ligeras en lugar de vídeos, se convierte en una tarea muy asumible para el sprint que podemos completar y probar paso a paso.
- Testeable (T): Se puede comprobar fácilmente en las pruebas: seleccionamos una imagen de prueba desde el ordenador, comprobamos que se sube y aparece en la ficha de la avería, y probamos a subir un formato no válido para verificar que la web avisa del error.

#### Criterios de Aceptación
1. Si inicio sesión como mecánico y consulto una reparación asignada a mí en estado "EN_PROCESO", entonces veo un apartado para añadir fotos con un botón para seleccionar imágenes desde mi dispositivo.
2. Si subo una imagen en formato permitido (como JPG o PNG), entonces el sistema la guarda asociada a ese coche y me muestra una vista en miniatura con un campo de texto opcional para escribir un breve comentario sobre la rotura.
3. Si intento subir un archivo con un formato no permitido o que supere el tamaño máximo establecido (por ejemplo, más de 10 MB), entonces la web cancela la subida y me muestra un mensaje en pantalla indicando el problema.
4. Si la reparación ya se encuentra en estado "FINALIZADA", "CONFIRMADA" o "ENTREGADA", entonces el botón para subir fotos aparece desactivado para que no se puedan alterar las pruebas una vez terminado el trabajo.
5. Si intento acceder a una reparación que está asignada a otro compañero del taller, entonces el sistema no me permite añadir ni modificar ninguna fotografía.

- **Prioridad (Baja):** Es una funcionalidad muy atractiva para dar transparencia y mejorar la imagen del taller, pero el flujo principal de reparación y entrega de coches funciona perfectamente sin ella. Conviene dejarla para cuando el circuito básico de estados y asignaciones esté terminado.
- **Tamaño (Medio):** Involucra diseñar el botón de subida y el recuadro de previsualización en la pantalla del mecánico, gestionar el envío de archivos de imagen al servidor y guardar la ruta de la fotografía vinculada a la avería correspondiente.

---

### HU #19 — Tiempo invertido en mano de obra
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #19](https://github.com/Alvaro1331/Proyecto-IS1/issues/19)

> Como mecánico del taller, quiero medir con un temporizador el tiempo que dedico a cada arreglo (iniciando, pausando y parando), para que el taller registre las horas reales de trabajo y se cobre la mano de obra de forma justa.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en contabilizar las horas de trabajo sobre un coche que ya está en el taller. Funciona por sí sola mientras la reparación se encuentra en estado "EN_PROCESO", sin depender de cómo se haga el cobro final ni del almacén de piezas.
- Negociable (N): Podemos acordar entre nosotros si el tiempo se guarda en minutos totales o en horas con decimales, y permitir si hace falta que el administrador corrija el tiempo a mano en caso de que al mecánico se le olvide parar el contador.
- Valiosa (V): Ayuda a saber exactamente cuánto tiempo cuesta reparar cada avería, evitando cobrar de más o de menos al cliente y permitiendo al taller saber si el trabajo se está haciendo con agilidad.
- Estimable (E): Es fácil de comprender y desglosar: consiste en poner tres botones de control en la pantalla del mecánico y guardar las horas trabajadas en la ficha de la avería.
- Pequeña (S): Aunque requiere cuidar que el contador no se pierda al recargar la página, se acota exclusivamente a contar y acumular tiempo de trabajo dentro de una reparación en marcha.
- Testeable (T): Se comprueba muy fácilmente en las pruebas: entramos como mecánico, iniciamos el contador, lo pausamos durante unos segundos, lo detenemos y verificamos que el tiempo final acumulado queda guardado en la reparación.

#### Criterios de Aceptación
1. Si inicio sesión como mecánico y consulto una reparación asignada a mí en estado "EN_PROCESO", entonces la pantalla me muestra un contador de tiempo con tres botones claros: "Iniciar", "Pausar" y "Terminar".
2. Si pulso en "Iniciar", entonces el contador empieza a sumar minutos en pantalla y el sistema anota la hora exacta de comienzo para no perder la cuenta si se cierra o recarga el navegador.
3. Si pulso en "Pausar", entonces el contador se detiene guardando los minutos acumulados hasta el momento, permitiéndome reanudar la cuenta más tarde sin empezar desde cero.
4. Si pulso en "Terminar", entonces la web me pide una confirmación para evitar paradas accidentales, detiene el contador por completo y guarda el total de horas y minutos dedicados en la ficha de la avería.
5. Si intento iniciar el contador en un coche mientras ya tengo otro en marcha, entonces la web me muestra un aviso pidiéndome pausar la tarea activa antes de comenzar una nueva.

- **Prioridad (Media):** Es muy útil para controlar la rentabilidad del taller y justificar las horas cobradas, pero no impide que el flujo básico de arreglar y entregar coches funcione con horas estimadas fijadas a mano.
- **Tamaño (Medio):** Requiere programar el reloj en la pantalla del mecánico con el estilo visual del taller, coordinar las horas de inicio y fin con el servidor para que el tiempo no se borre al actualizar la página, y acumular el tiempo total en la avería.

---

### HU #20 — Supervisión del trabajo de los mecánicos
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #20](https://github.com/Alvaro1331/Proyecto-IS1/issues/20)

> Como administrador del taller, quiero consultar los tiempos que ha dedicado cada mecánico a sus reparaciones, para revisar el rendimiento del equipo y saber si las averías se resuelven con agilidad.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en consultar y sumar los tiempos que ya han quedado guardados en el sistema. Funciona por sí sola como una pantalla de consulta, sin frenar el trabajo de los mecánicos ni modificar las averías en curso.
- Negociable (N): Podemos pactar entre nosotros si empezamos mostrando un resumen sencillo del mes actual y dejamos los filtros avanzados entre fechas personalizadas para una mejora posterior.
- Valiosa (V): Proporciona al responsable del taller una visión real del trabajo: permite detectar qué arreglos se están atascando, felicitar a los empleados eficientes y ajustar mejor las estimaciones de mano de obra futuras.
- Estimable (E): Es fácil de entender y repartir: consiste en hacer una pantalla en el panel de administración con una tabla resumen que sume las horas trabajadas por cada operario.
- Pequeña (S): Tiene un alcance muy cómodo para el sprint porque se limita a leer y ordenar datos que ya existen en el sistema; no modifica piezas, no altera la caja del taller ni cambia estados de coches.
- Testeable (T): Se comprueba muy fácilmente en las pruebas: entramos como administrador, seleccionamos a un mecánico de prueba con tiempos ya registrados y verificamos que la suma de horas y el desglose de sus coches coinciden exactamente.

#### Criterios de Aceptación
1. Si inicio sesión como administrador y entro al apartado de tiempos del equipo, entonces veo una lista con todos los mecánicos del taller y el total de horas acumuladas por cada uno.
2. Si uso los filtros de la pantalla para seleccionar a un mecánico concreto o un periodo de tiempo (por ejemplo, esta semana o este mes), entonces la tabla se actualiza mostrando únicamente los registros que coinciden con esa búsqueda.
3. Si elijo a un mecánico del listado, entonces la pantalla me abre el desglose de los coches en los que ha trabajado, mostrando el identificador de la avería y el tiempo exacto (en horas y minutos) que dedicó a cada uno.
4. Si realizo una búsqueda y no hay ningún tiempo anotado para ese empleado o esas fechas, entonces el sistema me muestra un mensaje en pantalla avisando de que no existen registros de trabajo para ese periodo.
5. Si una persona con rol de mecánico o cliente intenta entrar a esta sección de control de tiempos, entonces la web bloquea la pantalla para proteger la privacidad laboral del personal.

- **Prioridad (Media):** Es muy práctica para el control interno y la gestión del negocio, pero el taller puede seguir arreglando y entregando coches con normalidad aunque esta vista se implemente un poco más adelante.
- **Tamaño (Medio):** Consiste en diseñar la tabla de consulta en el panel del administrador con el diseño corporativo azul (modo claro/oscuro), crear los filtros de búsqueda por empleado o fechas, y programar la llamada para traer los tiempos sumados y pintarlos de forma limpia.

---

### HU #21 — Historial de reparaciones para mecánicos
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #21](https://github.com/Alvaro1331/Proyecto-IS1/issues/21)

> Como mecánico del taller, quiero consultar el historial de reparaciones anteriores de un vehículo, para conocer qué piezas se le han cambiado antes o si ha tenido fallos repetidos y diagnosticar la avería actual más rápido.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro equipo:

- Independiente (I): Se centra únicamente en consultar información del pasado que ya está guardada en el sistema. Funciona de manera autónoma sin entorpecer la avería actual que el mecánico tenga entre manos ni depender de la facturación.
- Negociable (N): Podemos acordar entre nosotros qué datos mostrar en la vista previa de cada reparación pasada (por ejemplo, fecha, motivo y piezas sustituidas) antes de abrir los detalles completos si el mecánico necesita profundizar.
- Valiosa (V): Aporta una ayuda técnica enorme: evita diagnósticos a ciegas, permite comprobar si una pieza cambiada hace poco sigue en garantía y ayuda a resolver fallos complicados fijándose en cómo se solucionaron la última vez.
- Estimable (E): Es fácil de entender y calcular: consiste en pedir al servidor las reparaciones concluidas asociadas a la matrícula del coche y mostrarlas en una lista ordenada por fecha en la pantalla del mecánico.
- Pequeña (S): Tiene un alcance muy manejable para el sprint porque es una función de solo lectura; no permite borrar ni modificar el pasado, lo que simplifica mucho la programación.
- Testeable (T): Es muy fácil de verificar en las pruebas: seleccionamos un coche de prueba con reparaciones ya terminadas y comprobamos que aparecen en orden de la más nueva a la más vieja, y probamos con un coche nuevo para ver que avisa de que no tiene historial.

#### Criterios de Aceptación
1. Si inicio sesión como mecánico y entro a la ficha de un vehículo o avería asignada, entonces la pantalla me muestra un apartado de "Historial de reparaciones".
2. Si consulto ese historial, entonces veo la lista de todas las reparaciones pasadas que estén en estado "FINALIZADA" o "ENTREGADA", ordenadas de la más reciente a la más antigua, mostrando la fecha, el motivo de entrada y el compañero mecánico que la atendió.
3. Si pulso sobre una reparación pasada del listado, entonces la pantalla se despliega mostrando el detalle completo: el trabajo que se le hizo, las piezas del almacén que se gastaron y las notas o fotos que se guardaron en su momento.
4. Si el coche entra por primera vez al taller o no tiene arreglos terminados todavía, entonces la web me muestra un mensaje claro indicando que este vehículo no tiene reparaciones anteriores registradas.
5. Si intento editar o borrar algún dato del historial pasado, entonces el sistema me lo impide mostrando la información en modo de solo lectura para proteger los registros del taller.

- **Prioridad (Media):** Es una herramienta fantástica para facilitar el trabajo diario en el taller, pero el equipo puede seguir arreglando coches y cambiando estados sin ella durante las primeras fases de prueba.
- **Tamaño (Medio):** Consiste en diseñar la lista desplegable o en acordeón dentro del panel del mecánico con el diseño corporativo azul (modo claro/oscuro), y programar la llamada para traer juntas las averías pasadas concluidas de ese vehículo con sus piezas asociadas.

---

### HU #22 — Historial de reparaciones para clientes
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #22](https://github.com/Alvaro1331/Proyecto-IS1/issues/22)

> Como cliente con cuenta, quiero consultar el historial de reparaciones de mis vehículos y poder abrir o descargar la factura oficial en PDF desde el navegador, para llevar un control ordenado de mis gastos sin depender de papeles físicos.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a la arquitectura del proyecto:

- Independiente (I): Se centra en consultar datos cerrados de reparaciones y facturas pasadas. Funciona por sí sola en el panel del cliente sin interferir en las averías que el taller esté reparando en ese momento.
- Negociable (N): Podemos acordar entre nosotros el diseño de la plantilla de impresión de la factura (membrete del taller, logotipo, tipografía y distribución de impuestos) para que quede impecable al generarse desde el navegador.
- Valiosa (V): Proporciona al cliente total transparencia y comodidad al permitirle guardar o imprimir sus comprobantes oficiales cuando los necesite, mejorando la imagen profesional del taller y ahorrando impresiones en recepción.
- Estimable (E): Es totalmente medible para el equipo: el servidor devuelve los datos fiscales de la reparación terminada y en el navegador se genera la vista maquetada lista para guardar como PDF mediante la función de impresión nativa.
- Pequeña (S): Tiene un alcance muy manejable para el sprint: es una funcionalidad de lectura y maquetación de documento, sin alterar inventarios, estados ni registros contables en la base de datos.
- Testeable (T): Se comprueba muy fácilmente en las pruebas: iniciamos sesión como cliente, seleccionamos un vehículo con reparaciones en estado "ENTREGADA", pulsamos el botón de la factura y comprobamos que se abre la vista maquetada con los importes desglosados y la opción de guardar como PDF.

#### Criterios de Aceptación
1. Si inicio sesión como cliente y accedo al apartado de mis vehículos, entonces veo la lista de todos los coches asociados a mi cuenta.
2. Si selecciono uno de mis vehículos, entonces la pantalla me muestra el historial de sus reparaciones concluidas (en estado "ENTREGADA"), indicando la fecha, el motivo de la avería y el importe total abonado.
3. Si pulso el botón "Ver/Descargar Factura" en una reparación del listado, entonces el sistema genera y muestra la factura oficial maquetada con el membrete del taller, los datos fiscales, el desglose de piezas, mano de obra e impuestos, y abre el cuadro de diálogo del navegador para imprimirla o guardarla en PDF.
4. Si el vehículo seleccionado aún no tiene ninguna reparación terminada o entregada, entonces la web me muestra un mensaje claro indicando que aún no existen registros ni facturas para ese coche.
5. Si intento consultar las reparaciones o facturas de un vehículo que no pertenece a mi cuenta de cliente, entonces el sistema bloquea el acceso para proteger la privacidad de los demás clientes.

- **Prioridad (Media):** Aporta un gran valor percibido al cliente y moderniza el servicio del taller, pero el circuito operativo de arreglar y cobrar vehículos puede probarse antes de dejar lista la plantilla de impresión de la factura.
- **Tamaño (Medio):** Involucra diseñar la sección del historial en el panel del cliente con el diseño corporativo azul (modo claro/oscuro), maquetar la plantilla HTML/CSS de la factura con sus reglas de impresión y programar la función en JavaScript para volcar los datos desglosados y disparar la generación del PDF.

---

### HU #23 — Solicitudes de cita
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #23](https://github.com/Alvaro1331/Proyecto-IS1/issues/23)

> Como cliente (con o sin cuenta registrada), quiero solicitar una cita previa indicando mi vehículo, fecha, franja horaria, motivo y un correo de contacto, para organizar la entrega del coche sin esperas y recibir aviso cuando el taller la revise.
#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:
- Independiente (I): Se centra en el momento previo a la entrada del coche en el taller. Funciona por sí sola tanto desde la página pública de cita previa como desde el panel privado del cliente, sin interferir en las reparaciones que los mecánicos estén realizando ni en el almacén de piezas.
- Negociable (N): Podemos acordar entre nosotros si el cliente elige una hora exacta o simplemente un tramo horario (por ejemplo, turno de mañana de 8:00 a 13:00 o de tarde de 15:00 a 19:00) para simplificar la gestión de huecos en el sistema.
- Valiosa (V): Aporta comodidad al cliente al permitirle pedir fecha desde su móvil a cualquier hora —incluso sin necesidad de registrarse previamente— sabiendo que recibirá aviso por correo si su cita es confirmada o rechazada, y ayuda al recepcionista a organizar el volumen diario de entradas del taller.
- Estimable (E): Es medible y clara para el equipo: consiste en ofrecer el formulario de solicitud con calendario tanto en el panel del cliente como en una página pública enlazada desde la portada, validar los datos y el correo de contacto, y guardar la solicitud en estado "PENDIENTE" en el servidor.
- Pequeña (S): Se mantiene en un tamaño viable para el sprint al evitar algoritmos complejos de reservas cruzadas al segundo, limitándose a comprobar que la fecha sea laborable, que exista aforo disponible y que el correo de contacto sea válido antes de registrar la solicitud como "PENDIENTE".
- Testeable (T): Se comprueba con facilidad en las pruebas: solicitamos cita tanto con cuenta iniciada como desde la página pública sin sesión (indicando correo de contacto), verificamos que en ambos casos queda registrada en estado "PENDIENTE", y comprobamos que el sistema rechaza fechas pasadas, días marcados como cerrados o no laborables según el calendario del taller, o solicitudes sin correo electrónico válido.
#### Criterios de Aceptación
1. Si accedo a solicitar cita desde mi panel privado de cliente, puedo seleccionar uno de mis vehículos guardados y el motivo de la visita; y si accedo sin iniciar sesión desde la página pública de cita previa enlazada en la portada, puedo introducir mis datos, los de mi vehículo, el motivo y un correo electrónico de contacto obligatorio.
2. Si selecciono una fecha en el calendario y una franja horaria disponible en un día abierto y laborable según el calendario configurado del taller, entonces el sistema me permite avanzar hacia la confirmación.
3. Si envío la solicitud de cita con todos los datos correctos, entonces el sistema registra la reserva siempre en estado "PENDIENTE" de revisión por parte de recepción, me muestra en pantalla el resumen de la solicitud enviada (dejándola visible en mi panel si tengo cuenta) y guarda mi correo para notificarme cuando el taller la confirme o la rechace.
4. Si intento seleccionar una fecha pasada, un día cerrado según la configuración del taller (día semanal no laborable, festivo nacional si aplica o cierre puntual), dejo campos obligatorios vacíos (como vehículo o motivo) o, al pedir cita sin cuenta, omito o escribo un correo electrónico con formato no válido, entonces la web me muestra un aviso de error claro indicando el problema y no permite guardar la solicitud.
5. Si una franja horaria ya ha alcanzado el límite máximo de coches admitidos para ese día, entonces la web me muestra ese horario como no disponible e impide seleccionarlo.
6. Si solicito una cita sin iniciar sesión indicando un correo electrónico de contacto, entonces el sistema guarda ese correo exclusivamente para enviarme notificaciones sobre la cita, sin crear una cuenta automática ni impedir que pueda registrarme con ese mismo teléfono o correo más adelante.

- **Prioridad (Media):** Es muy práctica para mejorar el servicio y ordenar la entrada de vehículos, pero el taller puede seguir funcionando con normalidad atendiendo a los clientes directamente en recepción mientras se termina de afinar esta pantalla.
- **Tamaño (Medio):** Requiere diseñar el formulario con selector de fecha y horas dentro del panel del cliente con el diseño corporativo azul (modo claro/oscuro), programar las comprobaciones de días laborables en pantalla y guardar la cita asociada al cliente y a su coche en el servidor.

---

### HU #24 — Calendario organizado
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #24](https://github.com/Alvaro1331/Proyecto-IS1/issues/24)

> Como recepcionista del taller, quiero consultar un calendario con las citas programadas y el límite diario de vehículos, para organizar las entradas de trabajo sin sobrecargar a los mecánicos ni aceptar más coches de los que podemos atender.

#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:

- Independiente (I): Se enfoca exclusivamente en la planificación y visualización de las llegadas al taller. Funciona de manera autónoma conectándose a los registros de citas previas, sin interferir en el trabajo de los mecánicos ni en el almacén de piezas.
- Negociable (N): Permite pactar con el equipo el formato visual del calendario (vista por días laborables y tramos horarios) y definir el aforo máximo configurable de vehículos admitidos por franja y jornada.
- Valiosa (V): Evita cuellos de botella y desorganización en recepción: asegura que el personal conozca de antemano el volumen de coches de cada día, impide comprometer fechas de entrega irreales y distribuye la carga de trabajo de forma equilibrada.
- Estimable (E): Es totalmente medible para el equipo: consiste en consultar las citas almacenadas, agruparlas por fecha y tramo horario, y compararlas numéricamente con el límite de capacidad fijado para el taller.
- Pequeña (S): Tiene un alcance muy manejable para el sprint al centrarse en la visualización gráfica de la agenda, el control de cupo y la gestión del estado de las citas, sin incluir la gestión mecánica de las averías ni la facturación.
- Testeable (T): Se comprueba con facilidad en las pruebas: registramos citas de prueba hasta alcanzar el límite del tramo o día y verificamos que el indicador visual cambia de color (de verde a amarillo y rojo) y que el sistema bloquea nuevas reservas cuando el aforo llega al 100%.

#### Criterios de Aceptación
1. Si inicio sesión como recepcionista (o administrador) y accedo al calendario del taller, entonces la pantalla me muestra los días laborables con las citas agendadas y un indicador del volumen de ocupación respecto al tope máximo (por ejemplo: "5 de 8 plazas ocupadas").
2. Si consulto un día o franja horaria específica, entonces el sistema me muestra mediante códigos de colores el nivel de ocupación (verde con plazas libres, amarillo con ocupación media/alta y rojo cuando el cupo está completo).
3. Si selecciono una fecha concreta en el calendario, entonces veo el listado detallado de las citas programadas para ese día indicando la franja horaria, los datos del cliente, la matrícula del vehículo, el motivo de la visita y su estado ("PENDIENTE", "CONFIRMADA" o "CANCELADA").
4. Si gestiono una cita en estado "PENDIENTE" desde el panel de recepción (o administración), entonces puedo confirmarla o rechazarla/cancelarla (pudiendo indicar un motivo opcional y liberando automáticamente la plaza en el aforo), y el sistema envía automáticamente un correo electrónico de notificación al email del cliente (o al correo de contacto de la cita si no tiene cuenta) informando del resultado.
5. Si se intenta agendar una nueva cita en un tramo horario que ya ha alcanzado su límite máximo de vehículos, entonces el sistema muestra el tramo como completo y bloquea la reserva para evitar sobrecargar el taller.

- **Prioridad (Media):** Es muy importante para organizar la recepción diaria y evitar saturar a los mecánicos, aunque el taller puede registrar entradas directas en mostrador mientras se completa la vista gráfica del calendario.
- **Tamaño (Medio):** Requiere construir la vista interactiva del calendario en el panel de recepción y administración con indicadores de ocupación por colores, conectar con los endpoints de citas y aforo del servidor, y permitir confirmar o cancelar reservas.

---

### HU #25 — Generar facturas
**Estado:** `Done` · **Prioridad:** `BAJA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #25](https://github.com/Alvaro1331/Proyecto-IS1/issues/25)

> Como recepcionista del taller, quiero generar la factura oficial a partir de las piezas gastadas y las horas de trabajo registradas, para cobrar al cliente de forma rápida y sin cometer errores de cálculo a mano.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en liquidar y formalizar el cobro de un trabajo ya realizado. Funciona sobre reparaciones que han completado su intervención técnica, sin depender de pasarelas de pago externas ni de que el cliente use la web.
- Negociable (N): Podemos pactar entre nosotros el diseño del documento (membrete, logotipo del taller y orden de los conceptos) y si los datos fiscales del cliente se pueden completar en ese mismo instante si faltaba alguno.
- Valiosa (V): Elimina el riesgo de cobrar de menos o de más: toma automáticamente las piezas exactas que el mecánico descontó del almacén y las horas reales de mano de obra, calculando los impuestos al instante y generando un comprobante profesional.
- Estimable (E): Es medible y clara para el equipo: consiste en sumar el coste de materiales y mano de obra que ya están en la base de datos, aplicar el porcentaje de IVA y presentar la factura maquetada en pantalla lista para imprimir o guardar en PDF.
- Pequeña (S): Tiene un alcance muy manejable para el sprint: realiza cálculos matemáticos básicos y muestra el documento maquetado, sin meterse en integraciones bancarias complejas ni almacenamiento de archivos pesados en el servidor.
- Testeable (T): Se verifica con facilidad en las pruebas: abrimos una reparación terminada, comprobamos que el total coincide al céntimo con la suma de piezas más horas trabajadas con su IVA, y confirmamos que se abre la vista de factura con su número identificativo.

#### Criterios de Aceptación
1. Si inicio sesión como recepcionista y consulto una reparación que ya ha sido completada por el mecánico, entonces la pantalla me muestra habilitado el botón para generar la factura.
2. Si pulso en "Generar Factura", entonces el sistema reúne automáticamente los datos del cliente, los del coche, el listado de piezas utilizadas con su precio y las horas totales de mano de obra según la tarifa por hora acordada.
3. Si se genera el desglose, entonces la pantalla calcula de forma inmediata el subtotal sin impuestos, el importe correspondiente al IVA y el total final a pagar, asignando un número de factura correlativo para el registro del taller.
4. Si confirmo la factura, entonces la web abre la plantilla maquetada con los datos fiscales oficiales lista para imprimir o guardar en PDF desde el navegador, dejando la reparación lista para el cobro y entrega al cliente.
5. Si intento generar la factura de una avería que todavía no ha terminado el mecánico o a la que le faltan datos obligatorios del cliente (como DNI/CIF o teléfono), entonces el sistema bloquea la acción y me muestra un aviso señalando lo que falta completar.

- **Prioridad (Baja):** Es una gran automatización para la administración del taller, pero en una primera fase las reparaciones se pueden cerrar y cobrar revisando los datos en pantalla sin que sea obligatorio tener la plantilla de factura terminada.
- **Tamaño (Medio):** Requiere programar el cálculo de subtotales e impuestos en el sistema, maquetar la plantilla de factura en HTML y CSS con el diseño del taller y configurar la función en JavaScript para volcar los datos y permitir la descarga o impresión en PDF.

---

### HU #26 — Terminar y archivar
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #26](https://github.com/Alvaro1331/Proyecto-IS1/issues/26)

> Como recepcionista del taller, quiero marcar una reparación como cobrada y entregada para registrar el pago, sumar el dinero a la caja y retirar el vehículo de la lista de coches activos del taller.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en el cierre comercial y la entrega de llaves. Funciona de manera autónoma una vez que el trabajo técnico ha sido revisado, sin depender de pasarelas de pago telemáticas ni de dispositivos externos.
- Negociable (N): Podemos acordar entre nosotros si el método de pago se elige mediante un selector sencillo (efectivo o tarjeta) y si se permite añadir una nota breve sobre la entrega.
- Valiosa (V): Es indispensable para cerrar el ciclo del coche: asegura que no se entregue ningún vehículo sin registrar su cobro, actualiza los ingresos de la caja del taller y limpia la pantalla principal para que el equipo solo vea los coches pendientes.
- Estimable (E): Es totalmente medible y sencilla para el equipo: consiste en abrir una ventana de confirmación para elegir el tipo de pago, sumar el importe al dinero del taller y cambiar el estado de la avería a "ENTREGADA".
- Pequeña (S): Tiene un alcance muy acotado y cómodo para el sprint: actualiza el estado en el servidor y oculta el coche de las tablas activas mediante un filtro visual, sin tocar stock ni horas de trabajo.
- Testeable (T): Se comprueba muy fácilmente en las pruebas: seleccionamos un coche en estado "CONFIRMADA", pulsamos en cobrar y entregar, elegimos el método de pago y verificamos que pasa a "ENTREGADA", desaparece de la lista activa y se puede consultar en el historial.

#### Criterios de Aceptación
1. Si inicio sesión como recepcionista y accedo a una reparación que ya ha sido revisada por el taller (en estado "CONFIRMADA"), entonces la pantalla me muestra habilitado el botón "Cobrar y Entregar".
2. Si pulso en "Cobrar y Entregar", entonces se abre una ventana emergente que me pide seleccionar el método de pago (Efectivo o Tarjeta) y me permite escribir notas adicionales si fuera necesario.
3. Si confirmo la operación en la ventana emergente, entonces el sistema registra el cobro, suma el importe al saldo de la caja del taller y actualiza el estado de la reparación a "ENTREGADA" con la fecha y hora actual.
4. Si la reparación pasa a estado "ENTREGADA", entonces el vehículo desaparece de forma automática de la lista de trabajo activo de recepción y del taller, quedando disponible únicamente a través del buscador o del historial.
5. Si intento marcar como entregada una reparación que aún no ha sido revisada o que sigue en estados previos (como "PENDIENTE", "EN_PROCESO" o "FINALIZADA" sin confirmar), entonces el sistema mantiene el botón desactivado o muestra un aviso indicando que el trabajo debe ser confirmado primero.

- **Prioridad (Media):** Es fundamental para cerrar el ciclo diario y mantener el control del dinero y las listas de trabajo limpias, pero puede implementarse una vez asentado el núcleo de cambio de estados entre mecánicos y administrador.
- **Tamaño (Pequeño):** Requiere añadir en el panel de recepción el botón de acción, la ventana emergente para registrar la forma de pago y enviar la actualización al servidor para pasar la avería a estado "ENTREGADA" y sumar el importe en caja.

---

### HU #27 — Alertas por stock bajo
**Estado:** `Done` · **Prioridad:** `BAJA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #27](https://github.com/Alvaro1331/Proyecto-IS1/issues/27)

> Como administrador del taller, quiero ver alertas visuales en mi panel cuando el stock de una pieza baje de su límite mínimo, para pedir repuestos a los proveedores a tiempo y evitar que los mecánicos se queden sin materiales.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en avisar de la falta de materiales dentro del almacén. Funciona por sí sola comprobando las cantidades que quedan en el inventario, sin depender de cómo se organicen las compras con los proveedores externos.
- Negociable (N): Podemos acordar entre nosotros si el aviso se muestra como un contador en la cabecera del panel o resaltando las filas de las piezas agotadas con una etiqueta en color rojo dentro de la tabla de almacén.
- Valiosa (V): Evita que los coches se queden parados en el taller por falta de repuestos habituales (como aceites, filtros o pastillas de freno), permitiendo al responsable pedir material antes de que se agote por completo.
- Estimable (E): Es muy fácil de medir y programar: consiste en una comprobación básica de números (si la cantidad actual es menor o igual al stock mínimo) y pintar el aviso correspondiente en la pantalla del administrador.
- Pequeña (S): Tiene un alcance muy reducido y cómodo para el sprint: lee el inventario y resalta los datos visualmente, sin necesidad de crear bandejas de correo complejas ni pasarelas de pedidos automáticos.
- Testeable (T): Se comprueba muy fácilmente en las pruebas: descontamos unidades de una pieza hasta dejarla por debajo de su umbral mínimo y verificamos que en el panel del administrador aparece el aviso o la fila en color rojo.

#### Criterios de Aceptación
1. Si una pieza del almacén queda con una cantidad igual o inferior al stock mínimo configurado tras usarse en una reparación, entonces el sistema la marca internamente como material con aviso de reposición.
2. Si inicio sesión como administrador, entonces el panel me muestra un indicador de aviso en el menú o cabecera señalando el número de piezas que necesitan reposición urgente.
3. Si entro a la sección de inventario o almacén, entonces la pantalla resalta en color rojo o con una etiqueta de advertencia aquellas piezas que están por debajo del mínimo, mostrando las unidades restantes y el límite configurado.
4. Si se añaden nuevas unidades de esa pieza al inventario y el total vuelve a superar el mínimo, entonces el aviso desaparece de forma automática de la pantalla.
5. Si una persona con rol de mecánico estándar o cliente entra a la aplicación, entonces la web no le muestra estos avisos de gestión de compras para mantener limpio su entorno de trabajo.

- **Prioridad (Baja):** Es una mejora visual muy práctica para evitar despistes en el almacén, pero el taller puede seguir operando consultando la lista de piezas a mano mientras se afina el núcleo de las reparaciones.
- **Tamaño (Pequeño):** Requiere añadir en el panel del administrador la comprobación numérica entre las existencias actuales y el valor mínimo fijado, mostrando una etiqueta de advertencia o color rojo en la lista de materiales y un contador en la cabecera.

---

### HU #29 — Registro de datos y actividad
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `GRANDE` · **Enlace:** [Issue #29](https://github.com/Alvaro1331/Proyecto-IS1/issues/29)

> Como miembro del personal del taller (recepcionista, mecánico o administrador), quiero ver en mi pantalla de trabajo los datos y el estado actualizado de las reparaciones según mi puesto, para coordinarme con mis compañeros sin tener que preguntarnos las cosas en persona y evitar despistes o retrasos en el trabajo diario.

#### Justificación como Historia de Usuario
Esta historia cumple con el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra únicamente en la organización interna del equipo del taller. Los trabajadores pueden revisar sus tareas y actualizar el estado de los vehículos sin importar si los clientes usan la web o no.
- Negociable (N): Podemos acordar entre nosotros qué datos prioritarios mostrar primero en cada pantalla (por ejemplo, que el mecánico vea primero su lista de tareas pendientes y el botón para cambiar de fase, dejando otros detalles para más adelante).
- Valiosa (V): Evita pérdidas de tiempo y descontrol en el taller: el mecánico sabe exactamente qué coche le toca arreglar, el recepcionista conoce al momento el estado de cualquier vehículo para informar a los clientes, y el responsable del taller controla los gastos, los ingresos y las piezas que se están acabando.
- Estimable (E): Es fácil de calcular y repartir porque el servidor ya tiene lista toda la información; nuestro trabajo consiste en pedir esos datos desde la página web y colocarlos de forma ordenada en la pantalla que le corresponde a cada empleado.
- Pequeña (S): Al separar en otra historia independiente la consulta pública y privada de los clientes (HU #2, que unifica la antigua HU #30), esta historia queda acotada a la operativa interna del personal para completarse dentro de las dos semanas del sprint.
- Testeable (T): Es muy fácil de comprobar en las pruebas: entramos a la web con la cuenta de cada tipo de trabajador y comprobamos que cada uno ve únicamente su información y que los botones para cambiar estados o piezas funcionan como deben.

#### Criterios de Aceptación
1. Si inicio sesión como mecánico, entonces la web me muestra únicamente la lista de los coches que tengo asignados para reparar, el estado en el que se encuentran y me permite pulsar un botón para pasar de fase (de "PENDIENTE" a "EN_PROCESO" y luego a "FINALIZADA").
2. Si inicio sesión como administrador, entonces veo la lista completa de todas las reparaciones del taller, qué mecánico se encarga de cada una, el dinero disponible en la caja y un aviso en color rojo en aquellas piezas del almacén que se estén quedando sin existencias.
3. Si inicio sesión como recepcionista, entonces puedo consultar en qué punto exacto está cualquier vehículo del taller para poder informar rápidamente a quien pregunte en el mostrador o por teléfono.
4. Si un mecánico anota que ha utilizado piezas del almacén en un arreglo (por ejemplo, dos filtros de aceite), entonces el número de piezas disponibles se descuenta automáticamente para que todo el equipo vea el inventario real sin tener que contarlo a mano.

- **Prioridad (Alta):** Es imprescindible para el funcionamiento interno del taller; sin estas pantallas de trabajo el personal no sabría qué tareas realizar, qué coches faltan por arreglar ni qué materiales quedan en el almacén.
- **Tamaño (Grande):** Aunque entra dentro de un único sprint de dos semanas (cumpliendo el criterio S tras haberse dividido de la épica original HU #14), tiene una envergadura grande dentro del sprint (4–5 tardes) porque abarca el diseño y conexión con el servidor de los tres paneles internos de trabajo (`dashboard-recepcionista.html`, `dashboard-mecanico.html` y `dashboard-admin.html`).

---

### HU #30 — Muestra de datos y actividad *(Trazabilidad RTF: Unificada en HU #2)*
**Estado:** `Unificada en HU #2 (RTF)` *(excluida del cómputo de historias activas para evitar duplicidad)* · **Enlace:** [Issue #30](https://github.com/Alvaro1331/Proyecto-IS1/issues/30)

> **Nota de Trazabilidad (Acuerdo de Revisión Técnica Formal — 27/11/2026):** Esta historia recogía originalmente la consulta del avance de reparación por código localizador y desde el panel personal del cliente como desglose de la Épica `HU #14`. Durante la primera RTF recibida se detectó solapamiento funcional directo con **`HU #2` (*Vista y consulta de seguimiento del cliente*)**. En cumplimiento del acuerdo firmado, todo su alcance funcional y sus criterios de aceptación se han **integrado íntegramente dentro de `HU #2`**, retirando `HU #30` de los contadores de `Done`, prioridad y tamaño para eliminar cualquier duplicidad manteniendo la trazabilidad histórica del Product Backlog.

---
### HU #32 — Registro de piezas
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #32](https://github.com/Alvaro1331/Proyecto-IS1/issues/32)

> Como mecánico o administrador del taller, quiero consultar y mantener actualizada la lista de piezas y repuestos del almacén, para conocer los materiales disponibles y evitar que falten piezas durante las reparaciones.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en el catálogo de materiales del taller. Funciona de manera autónoma como un registro de almacén, sin depender de que haya coches en reparación en ese momento ni de la facturación.
- Negociable (N): Podemos acordar entre nosotros las categorías iniciales de repuestos (por ejemplo: filtros, frenos, motor o líquidos) y qué datos son obligatorios al dar de alta una pieza nueva.
- Valiosa (V): Es la base del control material del taller: permite a los mecánicos saber al instante si tienen la pieza para reparar un coche y da al responsable el control total de los precios y las existencias para no perder dinero.
- Estimable (E): Es totalmente medible para el equipo: consiste en una tabla de materiales donde el administrador puede añadir, modificar o consultar piezas, y el mecánico puede ver las existencias disponibles.
- Pequeña (S): Tiene un alcance bien delimitado para el sprint: gestiona la ficha de cada repuesto (nombre, referencia, cantidad y precio), sin meterse en pedidos automáticos a proveedores externos.
- Testeable (T): Se comprueba muy fácilmente en las pruebas: entramos como administrador y añadimos una pieza de prueba, comprobamos que aparece en la tabla con sus unidades, entramos como mecánico para ver que solo se puede consultar sin editar, y probamos a meter precios o cantidades negativas para verificar que el sistema lo rechaza.

#### Criterios de Aceptación
1. Si inicio sesión como mecánico o administrador y accedo a la sección de almacén, entonces la pantalla me muestra una tabla con todas las piezas registradas, indicando su código de referencia, nombre, categoría, unidades disponibles, cantidad mínima de aviso y precio unitario.
2. Si utilizo el buscador de la pantalla o el selector de categorías, entonces la tabla se actualiza de inmediato mostrando únicamente los repuestos que coinciden con el nombre, código o grupo seleccionado.
3. Si inicio sesión como administrador, entonces la pantalla me muestra los botones para dar de alta una pieza nueva, modificar sus datos o precios, y ajustar a mano la cantidad de existencias.
4. Si inicio sesión como mecánico, entonces la pantalla me permite buscar y ver las cantidades en modo de solo lectura, manteniendo ocultos o desactivados los botones de crear, editar o borrar materiales.
5. Si se intenta registrar una pieza con un código de referencia que ya existe, o con un número de existencias o precio menor que cero, entonces el sistema bloquea el guardado y muestra un aviso en pantalla señalando el error.

- **Prioridad (Media):** Es fundamental para llevar el orden del almacén y habilitar el descuento de piezas en las reparaciones, pero el registro inicial de coches y clientes puede ponerse a prueba antes de terminar de cargar todo el catálogo.
- **Tamaño (Medio):** Requiere diseñar la tabla de materiales en el panel del taller con el diseño corporativo azul (modo claro/oscuro), crear los formularios de alta y edición para el administrador, y aplicar los permisos para que el mecánico solo pueda consultar las existencias.

---

### HU #34 — Informar de piezas utilizadas
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #34](https://github.com/Alvaro1331/Proyecto-IS1/issues/34)

> Como mecánico del taller, quiero registrar las piezas y repuestos que gasto en cada reparación, para que se descuenten automáticamente del almacén y no superar el presupuesto de materiales asignado a la avería.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra en asociar materiales consumidos a una avería que ya está en marcha. Funciona por sí sola mientras el coche se encuentra en estado "EN_PROCESO", sin depender de la factura final ni de la recogida del vehículo.
- Negociable (N): Podemos acordar entre nosotros si al buscar una pieza se muestra un menú desplegable sencillo o un buscador por nombre, y qué aviso mostrar si el coste de las piezas se acerca al límite fijado por el administrador.
- Valiosa (V): Es esencial para evitar descuadres en el taller: mantiene el inventario al día al segundo, asegura que ninguna pieza gastada se quede sin cobrar y evita que el mecánico gaste más dinero en recambios del que se autorizó para ese coche.
- Estimable (E): Es totalmente medible para el equipo: consiste en seleccionar una pieza del catálogo, indicar cuántas unidades se usan, restar esa cantidad del almacén y sumar su importe al gasto acumulado de la reparación.
- Pequeña (S): Tiene un alcance muy bien acotado para el sprint: gestiona la vinculación entre piezas y averías activas, sin meterse en pedidos a distribuidores ni en el cobro en caja.
- Testeable (T): Se comprueba muy fácilmente en las pruebas: añadimos dos filtros a un coche en proceso y verificamos que el almacén tiene dos unidades menos, probamos a pedir más piezas de las que hay en stock para ver el bloqueo, y probamos a superar el límite de dinero autorizado para comprobar la alerta.

#### Criterios de Aceptación
1. Si inicio sesión como mecánico y entro al detalle de una reparación asignada en estado "EN_PROCESO", entonces veo la lista de piezas gastadas y un botón habilitado para "Añadir pieza".
2. Si pulso en "Añadir pieza", entonces la pantalla me abre un selector para buscar repuestos por nombre o referencia, mostrando las unidades disponibles en ese momento en el almacén.
3. Si elijo una pieza, indico la cantidad y confirmo, entonces el sistema descuenta esas unidades del almacén al instante, añade el concepto a la reparación y actualiza el gasto total en piezas acumulado.
4. Si intento añadir una cantidad mayor que las unidades disponibles en el almacén, entonces el sistema bloquea la acción y me muestra un aviso de existencias insuficientes.
5. Si el coste total de las piezas seleccionadas supera el límite máximo autorizado por el administrador para esa avería, entonces la web me muestra un aviso de advertencia por sobrepasar el presupuesto de materiales.
6. Si elimino una pieza que añadí por error antes de cerrar el trabajo, entonces el sistema la quita de la avería y repone de inmediato esas unidades al almacén general.
7. Si una reparación se encuentra en estado "FINALIZADA", "CONFIRMADA" o "ENTREGADA", entonces los botones para añadir o quitar piezas aparecen bloqueados para que nadie altere los materiales utilizados una vez terminado el trabajo.

- **Prioridad (Media):** Es fundamental para el control del inventario y el cálculo del coste real de las reparaciones, pero el flujo básico de cambiar estados de coches puede probarse antes de enlazar el catálogo completo de piezas.
- **Tamaño (Medio):** Comprende diseñar el selector de repuestos en el panel del mecánico con el diseño corporativo azul (modo claro/oscuro), coordinar la suma y resta de unidades con el almacén en el servidor y comprobar tanto el stock disponible como el presupuesto tope de la avería.

---

### HU #35 — Asignación de mecánicos
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #35](https://github.com/Alvaro1331/Proyecto-IS1/issues/35)

> Como administrador del taller, quiero asignar cada reparación a un mecánico disponible, para organizar el trabajo diario y que cada operario sepa qué vehículos tiene pendientes de arreglar.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- Independiente (I): Se centra únicamente en vincular a un empleado con una orden de trabajo ya registrada. Funciona de manera autónoma sin depender de los materiales del almacén ni del cobro final.
- Negociable (N): Podemos pactar entre nosotros si en el desplegable de asignación se muestra junto al nombre del mecánico el número de tareas que ya tiene asignadas, para que el administrador pueda repartir la faena de forma más equilibrada.
- Valiosa (V): Es indispensable para el orden del taller: elimina la incertidumbre entre los trabajadores, evita que dos personas toquen el mismo vehículo por error y permite al responsable saber quién responde de cada arreglo.
- Estimable (E): Es totalmente medible y sencilla para el equipo: consiste en rellenar un menú desplegable con los usuarios que tienen rol de mecánico y guardar el identificador del empleado seleccionado en la ficha de la reparación.
- Pequeña (S): Tiene un alcance muy compacto y manejable para el sprint: asocia dos registros que ya existen en el sistema (empleado y avería) sin alterar inventarios ni generar facturas.
- Testeable (T): Se verifica con facilidad en las pruebas: entramos como administrador, asignamos un coche pendiente a un mecánico concreto, y luego iniciamos sesión con la cuenta de ese mecánico para comprobar que el vehículo aparece inmediatamente en su lista de tareas.

#### Criterios de Aceptación
1. Si inicio sesión como administrador y consulto una reparación en estado "PENDIENTE" (o con presupuesto aceptado), entonces el sistema me muestra un selector con la lista de todos los mecánicos dados de alta en el taller.
2. Si selecciono a un mecánico y confirmo la asignación, entonces el sistema guarda la vinculación manteniendo la reparación en su estado actual a la espera de que el operario comience el trabajo.
3. Si el mecánico asignado inicia sesión en su cuenta y entra a su panel de trabajo, entonces ve aparecer automáticamente este nuevo vehículo en su lista de tareas pendientes.
4. Si intento asignar o cambiar de mecánico una reparación que ya se encuentra en estado "FINALIZADA", "CONFIRMADA" o "ENTREGADA", entonces el sistema mantiene el selector bloqueado o muestra un aviso impidiendo modificar los datos de un trabajo ya concluido.

- **Prioridad (Media):** Es fundamental para coordinar el trabajo del equipo, pero el sistema puede seguir recibiendo coches y registrando datos básicos mientras se programa este selector.
- **Tamaño (Pequeño):** Consiste en añadir el desplegable de mecánicos en la pantalla del administrador con el diseño corporativo azul (modo claro/oscuro), consultar los empleados con rol de mecánico y enviar la asignación al servidor para actualizar la avería.

---

### HU #36 — Log-In *(Épica)*
**Estado:** `Dividida en #4, #68, #69 y #70` *(no suma como Done independiente)* · **Enlace:** [Issue #36](https://github.com/Alvaro1331/Proyecto-IS1/issues/36)

> [ÉPICA] Como usuario del taller (administrador, recepcionista, mecánico o cliente), quiero iniciar sesión con mis credenciales, para acceder a mi panel correspondiente y gestionar las tareas o consultar los vehículos según mis permisos.

#### Justificación de División (Splitting según criterio INVEST y diferencia con HU #4)
Esta funcionalidad originalmente agrupaba a los cuatro perfiles del sistema (administrador, recepcionista, mecánico y cliente) bajo una única historia de gran tamaño, incumpliendo el criterio **Pequeña (S - Small)** de INVEST al mezclar actores con necesidades distintas (acceso corporativo interno frente al portal público de clientes con autorregistro y recuperación de clave) y permisos diferenciados por puesto.

En cumplimiento de los acuerdos de las RRTTFF, `HU #36` no se contabiliza como historia `Done` independiente, sino que actúa como **Épica** desglosada en **4 Historias de Usuario hijas** (una por rol), diferenciándose claramente de `HU #4` (que cubre en exclusiva el ciclo de cuenta, registro, auto-vinculación telefónica y recuperación de clave por código del cliente):

- **HU #68 (Inicio de sesión de administrador):** Autenticación del responsable del taller y protección exclusiva de su panel de gestión global.
- **HU #69 (Inicio de sesión de recepcionista):** Autenticación del puesto de recepción y aislamiento de su espacio de atención al público y facturación.
- **HU #70 (Inicio de sesión de mecánico):** Autenticación del operario técnico y acceso restringido a sus órdenes asignadas, tiempos e incidencias.
- **HU #4 (Inicio de sesión de clientes):** Autorregistro web, acceso por correo o teléfono, auto-vinculación inicial, recuperación de contraseña con código de 6 dígitos y aislamiento privado del cliente.

---
### HU #68 — Inicio de sesión de administrador *(Hija de Épica HU #36)*
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #68](https://github.com/Alvaro1331/Proyecto-IS1/issues/68)

> Como administrador del taller, quiero iniciar sesión con mi correo electrónico y contraseña desde el acceso de personal del taller, para entrar de forma segura a mi panel de administración y gestionar empleados, asignaciones, presupuestos, almacén y tesorería impidiendo el acceso a otros roles.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- **Independiente (I):** Se centra únicamente en autenticar al perfil de administrador y proteger el acceso a su panel de gestión, de forma autónoma respecto al inicio de sesión de clientes y al resto de módulos operativos.
- **Negociable (N):** Permite acordar con el equipo la disposición visual del acceso para personal del taller y la forma de mostrar en cabecera la identidad y el rol activo del administrador.
- **Valiosa (V):** Protege las funciones más sensibles del negocio (gestión de plantilla, tesorería y caja, configuración de márgenes y tarifas, y supervisión global), impidiendo que clientes u otros empleados sin privilegios puedan consultarlas o alterarlas.
- **Estimable (E):** Tiene un alcance funcional claro y medible: validación segura de credenciales del administrador, creación de su sesión autenticada sin exponer claves y restricción exclusiva de entrada a las vistas administrativas.
- **Pequeña (S):** Al desgajarse de la Épica `HU #36` para un único rol, queda perfectamente acotada a ~1 día de trabajo dentro de un Sprint.
- **Testeable (T):** Se verifica fácilmente iniciando sesión con credenciales válidas de administrador para comprobar el acceso a su panel, probando claves incorrectas para verificar el rechazo, intentando entrar sin sesión o con otro rol para confirmar el bloqueo y validando el cierre de sesión.

#### Criterios de Aceptación
1. Si introduzco mi correo electrónico y contraseña válidos con rol `ADMIN` en la pestaña **Personal del Taller** de `login.html`, entonces el servidor verifica la credencial contra su hash BCrypt (`POST /api/usuarios/login`), guarda la sesión en `sessionStorage` sin devolver contraseña ni hash y me redirige automáticamente a `dashboard-admin.html` mostrando mi nombre y la etiqueta `ADMINISTRADOR`.
2. Si escribo un correo inexistente o una contraseña incorrecta, entonces el servidor responde con error de autenticación (`401 Unauthorized`) y la web muestra un aviso claro en `login.html` sin iniciar sesión ni cambiar de página.
3. Si intento abrir directamente `dashboard-admin.html` en el navegador sin haber iniciado sesión previamente, entonces la guarda `requireAuth(['ADMIN'])` bloquea el acceso y me redirige a `login.html`.
4. Si un usuario autenticado con rol distinto de `ADMIN` (`RECEPCIONISTA`, `MECANICO` o `CLIENTE`) intenta acceder por URL directa a `dashboard-admin.html`, entonces el sistema bloquea el acceso y lo redirige a `login.html`, protegiendo empleados, tesorería y configuración.
5. Si pulso «Cerrar Sesión» (`logout()`), entonces el sistema elimina mi sesión de `sessionStorage` y me redirige a `login.html`, impidiendo volver a entrar sin autenticarme de nuevo.

- **Prioridad (Alta):** Imprescindible para habilitar la administración del taller y garantizar que solo el responsable autorizado acceda al control económico, la gestión de plantilla y la supervisión global.
- **Tamaño (Pequeño):** Tarea acotada (~1 día) centrada exclusivamente en la autenticación, redirección y protección de acceso por rol para el perfil de administrador.

---

### HU #69 — Inicio de sesión de recepcionista *(Hija de Épica HU #36)*
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #69](https://github.com/Alvaro1331/Proyecto-IS1/issues/69)

> Como recepcionista del taller, quiero iniciar sesión con mi correo electrónico y contraseña desde el acceso de personal del taller, para entrar a mi panel de recepción y gestionar clientes, vehículos, citas, órdenes de reparación y facturación según mis permisos.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- **Independiente (I):** Se centra exclusivamente en autenticar al perfil de recepción y restringir el acceso a su espacio de trabajo en mostrador, sin acoplarse al acceso de mecánicos ni de clientes.
- **Negociable (N):** Permite acordar la presentación de avisos ante credenciales erróneas y la identificación visual del puesto de recepción en la cabecera durante la jornada laboral.
- **Valiosa (V):** Asegura que únicamente el personal autorizado de recepción (y administración) pueda consultar fichas personales de clientes, organizar la agenda de citas y emitir facturas, protegiendo la privacidad de los datos frente a accesos no autorizados.
- **Estimable (E):** Sigue un flujo de autenticación y control de permisos por rol ya conocido por el equipo, por lo que su esfuerzo puede dimensionarse con total precisión y sin incertidumbre.
- **Pequeña (S):** Al separarse de la Épica `HU #36`, queda acotada a ~1 día de trabajo dentro de un Sprint para el acceso y aislamiento del puesto de recepción.
- **Testeable (T):** Es verificable iniciando sesión con una cuenta de recepcionista, comprobando el acceso a su panel, validando el aviso de error ante contraseñas incorrectas y confirmando tanto el bloqueo a usuarios sin permiso como la prohibición de que recepción acceda a paneles de administración o mecánica.

#### Criterios de Aceptación
1. Si introduzco mi correo electrónico y contraseña válidos con rol `RECEPCIONISTA` en la pestaña **Personal del Taller** de `login.html`, entonces el sistema valida la credencial contra su hash BCrypt (`POST /api/usuarios/login`), guarda la sesión en `sessionStorage` y me redirige automáticamente a `dashboard-recepcionista.html` mostrando mi nombre y la etiqueta `RECEPCIONISTA`.
2. Si escribo un correo inexistente o una contraseña incorrecta, entonces el sistema muestra un aviso de error claro en `login.html` (`401`) sin crear sesión ni cambiar de página.
3. Si alguien intenta abrir directamente `dashboard-recepcionista.html` sin haber iniciado sesión o con rol `MECANICO` o `CLIENTE`, entonces la guarda `requireAuth(['RECEPCIONISTA', 'ADMIN'])` bloquea el acceso y redirige a `login.html`.
4. Si estoy autenticado como `RECEPCIONISTA` e intento entrar por URL directa a `dashboard-admin.html` o `dashboard-mecanico.html`, entonces el sistema bloquea el acceso por rol insuficiente y me redirige a `login.html`.
5. Si pulso «Cerrar Sesión» (`logout()`), entonces la sesión activa se elimina de `sessionStorage` y el sistema me redirige a `login.html`.

- **Prioridad (Alta):** Es esencial para habilitar el puesto de atención al público y proteger la confidencialidad de los datos personales y de facturación de los clientes.
- **Tamaño (Pequeño):** Alcance compacto (~1 día) centrado en la validación de credenciales, redirección y control de acceso exclusivo para el rol de recepcionista.

---

### HU #70 — Inicio de sesión de mecánico *(Hija de Épica HU #36)*
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #70](https://github.com/Alvaro1331/Proyecto-IS1/issues/70)

> Como mecánico del taller, quiero iniciar sesión con mi correo electrónico y contraseña desde el acceso de personal del taller, para entrar a mi panel técnico y consultar mis reparaciones asignadas, controlar el temporizador de mano de obra, reportar incidencias y registrar piezas utilizadas.

#### Justificación como Historia de Usuario
Esta historia cumple el criterio INVEST de forma clara y adaptada a nuestro proyecto:

- **Independiente (I):** Se limita a autenticar al operario con rol de mecánico y proteger el acceso a su panel técnico de trabajo, de manera autónoma respecto a recepción, administración y área de clientes.
- **Negociable (N):** Permite acordar la identificación visual del operario en pantalla y la presentación inmediata de su cola personal de reparaciones asignadas al iniciar su turno.
- **Valiosa (V):** Permite identificar de forma inequívoca qué mecánico está trabajando en cada vehículo para mostrarle sus órdenes asignadas y registrar sus tiempos de mano de obra, impidiéndole a la vez acceder a caja, facturación o fichas administrativas ajenas a su puesto.
- **Estimable (E):** El flujo de verificación de credenciales, inicio de sesión y restricción de vistas según el rol está claramente definido y utiliza mecanismos ya dominados por el equipo.
- **Pequeña (S):** Al desgajarse de la Épica `HU #36`, queda acotada a ~1 día de desarrollo dentro de un único Sprint para el acceso y control de permisos del rol mecánico.
- **Testeable (T):** Se comprueba iniciando sesión con una cuenta de mecánico, verificando la carga de su panel técnico, probando credenciales erróneas para confirmar el rechazo y validando que ni otros perfiles no autorizados entren a su vista ni el mecánico pueda acceder a administración o recepción.

#### Criterios de Aceptación
1. Si introduzco mi correo electrónico y contraseña válidos con rol `MECANICO` en la pestaña **Personal del Taller** de `login.html`, entonces el sistema valida la credencial contra su hash BCrypt (`POST /api/usuarios/login`), guarda la sesión en `sessionStorage` y me redirige automáticamente a `dashboard-mecanico.html` mostrando mi nombre, la etiqueta `MECÁNICO` y mi lista de reparaciones asignadas.
2. Si escribo un correo inexistente o una contraseña incorrecta, entonces el sistema muestra un aviso de error claro en `login.html` (`401`) sin crear sesión ni cambiar de página.
3. Si alguien intenta acceder directamente a `dashboard-mecanico.html` sin sesión iniciada o con rol `RECEPCIONISTA` o `CLIENTE`, entonces la guarda `requireAuth(['MECANICO', 'ADMIN'])` bloquea el acceso y redirige a `login.html`.
4. Si estoy autenticado como `MECANICO` e intento entrar por URL directa a `dashboard-admin.html` o `dashboard-recepcionista.html`, entonces el sistema bloquea el acceso por falta de permisos y me redirige a `login.html`.
5. Si pulso «Cerrar Sesión» (`logout()`), entonces la sesión activa se elimina de `sessionStorage` y el sistema me redirige a `login.html`.

- **Prioridad (Alta):** Es imprescindible para que cada operario acceda únicamente a sus órdenes asignadas y registre su actividad técnica bajo su propia identidad verificada.
- **Tamaño (Pequeño):** Alcance compacto (~1 día) enfocado en el inicio de sesión, redirección y protección de permisos del perfil de mecánico.

---

### HU #58 — Recepción de un vehículo con cita previa y apertura automática de orden de reparación
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #58](https://github.com/Alvaro1331/Proyecto-IS1/issues/58)
> Como recepcionista del taller, quiero poder convertir una cita previa confirmada directamente en una nueva orden de reparación con un solo clic cuando el cliente entrega el vehículo, para agilizar la atención en mostrador, evitar volver a teclear manualmente los datos del vehículo y el motivo de la avería, y mantener la trazabilidad entre la agenda de citas y el trabajo real del taller.
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:
- **Independiente (I):** Puede desarrollarse, probarse y desplegarse de forma autónoma, sin depender de otras historias de usuario. La funcionalidad se apoya en los módulos existentes de gestión de citas y reparaciones, por lo que no requiere nuevas dependencias funcionales ni bloquea el desarrollo de otros módulos como facturación o almacén.
- **Negociable (N):** El cómo desarrollar la historia es negociable entre el equipo y el Product Owner: se puede implementar abriendo una ventana de confirmación pre-rellenada para que recepción valide la estimación inicial (€) y los días previstos antes de guardar, o bien llevando al formulario de reparaciones con los datos ya autocompletados.
- **Valiosa (V):** Aporta valor directo tanto al negocio como al usuario final: para el recepcionista, ahorra tiempo y elimina errores humanos de transcripción (el vehículo, cliente y motivo más observaciones de la cita pasan automáticamente a la avería de la reparación); para el cliente, le permite recibir al instante su resguardo con el código localizador de 8 caracteres y su notificación automática de entrada en taller sin esperas.
- **Estimable (E):** El esfuerzo puede estimarse con precisión porque afecta a componentes ya conocidos del sistema, utiliza patrones y tecnologías ya empleadas en el proyecto y no presenta incertidumbres funcionales ni técnicas relevantes.
- **Pequeña (S):** Abarca un único flujo concreto de transición desde una cita confirmada hasta su recepción y apertura de la orden de reparación pendiente, por lo que puede completarse cómodamente en 1 o 2 días de trabajo dentro de un único Sprint.
- **Testeable (T):** Es completamente verificable mediante pruebas automáticas y de aceptación comprobando que al recepcionar una cita válida su estado pasa a recepcionada, queda vinculada a la nueva reparación con su código localizador de 8 caracteres y se rechaza duplicar órdenes o recepcionar citas canceladas.
#### Criterios de Aceptación
1. **Botón de recepción directa en el calendario:** En la tabla de desglose de citas del día del panel de recepcionista, toda cita en estado `PENDIENTE` o `CONFIRMADA` debe mostrar un botón de acción directa "Recepcionar y Abrir Reparación".
2. **Autocompletado de datos de la cita:** Al iniciar la recepción de la cita, el sistema debe cargar automáticamente el vehículo asociado (`vehiculoId`) y usar el motivo y las observaciones de la cita como descripción de la avería (`descripcionAveria`), solicitando al recepcionista únicamente confirmar o ajustar la estimación inicial orientativa (€) y los días estimados de trabajo.
3. **Creación de la reparación y vinculación con la cita:** Al confirmar la operación, el sistema debe crear la orden de reparación en estado `PENDIENTE` con su código localizador único de 8 caracteres, actualizar el estado de la cita a `RECEPCIONADA` y almacenar el ID de la reparación creada en el campo `reparacionId` de la cita.
4. **Bloqueo contra duplicidad de órdenes:** Si una cita ya está en estado `RECEPCIONADA` o ya tiene un `reparacionId` asociado, el botón de apertura debe mostrarse deshabilitado (o reemplazarse por la referencia a la reparación abierta) y el backend debe rechazar cualquier intento de volver a generar una reparación para esa misma cita.
5. **Restricción en citas canceladas:** El sistema no debe permitir recepcionar ni abrir una orden de reparación a partir de una cita en estado `CANCELADA`.
6. **Notificación automática al cliente:** Al crearse la orden de reparación desde la cita, el sistema debe emitir automáticamente la notificación `ENTRADA_TALLER` al cliente (en su bandeja de avisos web y por correo/log) incluyendo el código localizador generado.
7. **Actualización en tiempo real del panel:** Tras completar la acción, la interfaz de recepción debe mostrar el código localizador generado y actualizar automáticamente la vista del calendario, la tabla de "Reparaciones en Taller" y los contadores superiores (Vehículos en Taller y Reparaciones Activas) sin necesidad de recargar la página.
- **Prioridad (Media):** No es bloqueante para el arranque porque el taller puede operar cambiando manualmente el estado de la cita en el calendario y registrando después la orden de reparación a mano, pero resulta importante porque conecta directamente la agenda de citas previas con el flujo real de trabajo en el taller.
- **Tamaño (Pequeño):** Es una tarea acotada y de baja complejidad (~1 día) porque reutiliza la información ya registrada en la cita previa para abrir la orden de trabajo e incorpora una acción directa en la vista diaria del calendario de recepción.
---
### HU #59 — Edición de datos, cambio de rol y baja de empleados del taller
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #59](https://github.com/Alvaro1331/Proyecto-IS1/issues/59)
> Como administrador del taller, quiero poder modificar los datos personales, el rol o la contraseña de un empleado registrado, así como darlo de baja del sistema, para mantener actualizada la plantilla del taller, corregir errores cometidos durante el alta y revocar el acceso a trabajadores que ya no formen parte de la empresa.
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:
- **Independiente (I):** Opera exclusivamente sobre la gestión de personal del taller, por lo que puede implementarse, probarse y desplegarse de manera autónoma sin depender del desarrollo de otras historias de inventario, citas o recepción.
- **Negociable (N):** Los detalles de interacción son flexibles y acordables con el Product Owner; por ejemplo, decidir si la edición se realiza mediante una ventana emergente o en el propio listado, o cómo gestionar las reparaciones asignadas a un mecánico cuando se le da de baja (desasignarlas automáticamente o exigir reasignarlas antes).
- **Valiosa (V):** Aporta valor directo a la gestión y seguridad del negocio, permitiendo corregir erratas administrativas cometidas durante el alta de un trabajador, actualizar su puesto y revocar de inmediato el acceso a exempleados que ya no formen parte del taller.
- **Estimable (E):** El equipo conoce perfectamente el módulo de usuarios y los mecanismos de validación ya utilizados en el sistema, por lo que el esfuerzo puede estimarse con precisión y sin incertidumbres significativas. Además, la funcionalidad sigue patrones ya implementados en otros módulos del proyecto.
- **Pequeña (S):** Se limita únicamente a las operaciones de modificación y baja dentro del apartado de gestión de plantilla del administrador, pudiendo completarse en pocas horas dentro de un mismo Sprint.
- **Testeable (T):** Se puede verificar de forma objetiva comprobando la actualización correcta de los datos del empleado, el rechazo de correos electrónicos duplicados, la desvinculación segura de sus tareas pendientes al darlo de baja y el bloqueo frente al autoborrado del propio administrador en sesión.
#### Criterios de Aceptación
1. **Botones de acción en el listado de personal:** En la tabla de Lista de Usuarios del panel de administrador (`dashboard-admin.html`), cada fila debe incluir los botones "Editar" y "Eliminar".
2. **Edición de datos y cambio de rol:** Al pulsar "Editar", se debe abrir un formulario precargado con los datos actuales del empleado que permita modificar su nombre, correo electrónico, teléfono, rol (`ADMIN`, `RECEPCIONISTA`, `MECANICO`) y, opcionalmente, establecer una nueva contraseña.
3. **Validación de correo electrónico único:** Si al editar un empleado se introduce un correo electrónico que ya pertenece a otro usuario del taller, el sistema debe rechazar el cambio y mostrar un mensaje de error claro.
4. **Protección contra autoborrado del administrador:** El sistema no debe permitir que el administrador que tiene la sesión iniciada elimine su propia cuenta ni se quite a sí mismo el rol de `ADMIN`, garantizando que el taller nunca quede sin administrador.
5. **Integridad con reparaciones al dar de baja un empleado:** Si se elimina un mecánico que tenía reparaciones pendientes o en proceso asignadas, el sistema debe desasignarlo de dichas órdenes (dejándolas en "Sin asignar") o exigir su reasignación previa para no romper el historial de reparaciones.
6. **Confirmación previa antes de eliminar:** Al pulsar "Eliminar", la interfaz debe mostrar un modal de confirmación advirtiendo de la baja antes de ejecutar la petición `DELETE /api/usuarios/{id}`.
7. **Actualización inmediata de la interfaz:** Tras guardar una edición o confirmar una baja, la tabla de usuarios, los selectores de asignación de mecánicos y el contador superior de Total Usuarios deben actualizarse automáticamente sin recargar la página.
- **Prioridad (Media):** El alta y el inicio de sesión de empleados ya permiten operar el flujo principal del taller, pero esta historia es necesaria para completar el ciclo de vida de la plantilla, subsanar errores administrativos desde la propia aplicación y garantizar la seguridad revocando accesos antiguos.
- **Tamaño (Pequeño):** Funcionalidad acotada (~1 día) centrada en incorporar las opciones de edición y baja con confirmación en el listado de personal, validando la unicidad del correo y protegiendo la integridad de las órdenes de trabajo asignadas.
---
### HU #60 — Edición de datos comerciales y baja de materiales en el inventario del almacén
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #60](https://github.com/Alvaro1331/Proyecto-IS1/issues/60)
> Como administrador del taller, quiero poder modificar el nombre, la descripción técnica y el precio unitario de los materiales del catálogo, así como dar de baja repuestos descatalogados, para mantener actualizadas las tarifas de las piezas ante cambios de precio de los proveedores, corregir errores tipográficos en el almacén y limpiar el catálogo de repuestos que ya no se utilizan.
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:
- **Independiente (I):** Se centra exclusivamente en la gestión del catálogo de almacén, por lo que puede desarrollarse, probarse y desplegarse de manera aislada sin depender de las historias de personal, clientes o citas previas.
- **Negociable (N):** Permite consensuar con el Product Owner cómo tratar la baja de un repuesto que ya fue utilizado en reparaciones anteriores (por ejemplo, impedir su borrado definitivo cuando forma parte del historial de reparaciones para preservar las facturas cerradas, permitiendo en cambio editar sus datos comerciales para futuros trabajos).
- **Valiosa (V):** Aporta un valor económico y operativo directo al taller: permite actualizar el precio de venta o la descripción de las piezas cuando cambian las tarifas de los proveedores, corregir erratas al dar de alta un material y retirar del catálogo repuestos descatalogados.
- **Estimable (E):** El equipo ya domina las reglas de negocio del inventario y su relación con la contabilidad del taller, por lo que incorporar la modificación de datos comerciales y la baja controlada tiene un alcance totalmente conocido y predecible.
- **Pequeña (S):** Amplía únicamente las acciones disponibles sobre el catálogo existente de repuestos sin alterar otros flujos del taller, pudiendo completarse en menos de una jornada dentro de un mismo Sprint.
- **Testeable (T):** Es directamente verificable comprobando que se actualizan nombre, descripción y precio, que se rechazan nombres vacíos o precios menores o iguales a cero, que editar el precio no genera cargos falsos de compra de stock en caja y que no se permite borrar piezas con historial en reparaciones.
#### Criterios de Aceptación
1. **Botones de edición y baja en el inventario:** En la tabla de Inventario Actual y Ajuste de Stock del panel de administrador (`dashboard-admin.html`), cada material debe contar con las opciones "Editar" y "Eliminar" junto al control de stock existente.
2. **Modificación de atributos del material:** Al pulsar "Editar", se debe mostrar un modal precargado con los datos actuales del repuesto que permita modificar su `nombre`, `descripcion` y `precioUnitario`.
3. **Validación de datos obligatorios y precios válidos:** El sistema debe impedir guardar los cambios si el nombre del material está vacío o si el precio unitario introducido es menor o igual a 0,00 € (o negativo), mostrando una alerta de error.
4. **Independencia entre cambio de precio y compra de stock:** Modificar el `precioUnitario`, el nombre o la descripción de un material existente no debe registrar un nuevo gasto de compra de stock en la Tesorería (los gastos en caja solo deben generarse cuando se incrementa el número de unidades de stock).
5. **Protección de integridad con reparaciones históricas:** Si el administrador intenta eliminar un material que ya ha sido consumido en alguna reparación (`reparacion_materiales`), el sistema debe impedir el borrado físico y mostrar un aviso explicativo para no corromper el desglose de piezas de reparaciones y facturas anteriores.
6. **Confirmación antes de eliminar:** Al pulsar "Eliminar" sobre un material sin usos vinculados, se debe solicitar confirmación en pantalla antes de ejecutar la petición `DELETE /api/materiales/{id}`.
7. **Sincronización automática de catálogos:** Tras editar o eliminar un material, deben actualizarse sin recargar la página la tabla de inventario del administrador, los selectores de piezas del generador de presupuestos y el catálogo de almacén visible para los mecánicos.
- **Prioridad (Media):** El taller ya puede registrar materiales, ajustar unidades de existencias y consumirlos en reparaciones, pero actualizar precios unitarios y descripciones es imprescindible para que los presupuestos y facturas reflejen las tarifas reales a lo largo del tiempo.
- **Tamaño (Pequeño):** Tarea breve y acotada (~1 día) que añade la edición de datos comerciales y el borrado con control de integridad histórica sobre el listado actual del inventario del taller.
---
### HU #61 — Edición de datos y baja de fichas de clientes y vehículos registrados
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #61](https://github.com/Alvaro1331/Proyecto-IS1/issues/61)
> Como recepcionista del taller, quiero poder modificar los datos de contacto y fiscales de un cliente, así como corregir la matrícula, marca, modelo o año de un vehículo registrado (o eliminarlo si se dio de alta por error), para subsanar erratas cometidas durante la recepción en mostrador, mantener actualizados los teléfonos y matrículas del taller y evitar registros basura en la base de datos.
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:
- **Independiente (I):** Actúa únicamente sobre la gestión de fichas de clientes y vehículos en recepción, por lo que su desarrollo no depende ni bloquea las historias de personal interno, almacén de materiales ni agenda de citas.
- **Negociable (N):** Se puede acordar con el Product Owner qué campos son editables directamente desde mostrador y cómo proteger el historial del taller cuando se intenta dar de baja un cliente o un vehículo que ya cuenta con reparaciones o facturas registradas.
- **Valiosa (V):** Resuelve un problema cotidiano en la atención presencial: si en recepción se comete un error tipográfico en el teléfono, el correo o la matrícula al dar de alta rápida un vehículo, permite subsanarlo al instante para que el cliente reciba sus notificaciones y pueda vincular su cuenta sin incidencias.
- **Estimable (E):** Las reglas de validación del dominio (unicidad de matrícula, teléfono y correo, año de fabricación coherente y campos obligatorios) ya son conocidas y están definidas en el proyecto, lo que permite estimar con precisión el esfuerzo de habilitar la edición y la baja.
- **Pequeña (S):** Se limita a operaciones de actualización y eliminación dentro de una misma sección funcional, por lo que puede completarse en un único Sprint sin necesidad de dividirse en historias adicionales.
- **Testeable (T):** Se comprueba de forma clara verificando la actualización de los datos de contacto, fiscales y del vehículo, el rechazo de matrículas o teléfonos duplicados, el bloqueo de años de fabricación inválidos y la prohibición de eliminar fichas que ya tengan historial de taller asociado.
#### Criterios de Aceptación
1. **Acciones en las tablas de clientes y vehículos:** En la pestaña Clientes y Vehículos del panel de recepcionista (`dashboard-recepcionista.html`), cada fila de la tabla de clientes y de la tabla de vehículos debe mostrar los botones "Editar" y "Eliminar".
2. **Edición de la ficha de cliente:** Al pulsar "Editar" sobre un cliente, se debe abrir un modal precargado que permita modificar su `nombre`, `telefono`, `email`, `dniCif` y `direccionFiscal`.
3. **Validación de unicidad en cliente:** Si al editar un cliente se introduce un número de teléfono o un correo electrónico que ya está registrado en la ficha de otro cliente distinto, el sistema debe rechazar la operación y mostrar un mensaje de error.
4. **Edición de la ficha de vehículo:** Al pulsar "Editar" sobre un vehículo, se debe abrir un modal precargado que permita corregir su `matricula`, `marca`, `modelo` y `ano` de fabricación.
5. **Validación de matrícula única y año válido:** El sistema debe impedir guardar la edición de un vehículo si la nueva matrícula está vacía, si ya pertenece a otro vehículo registrado o si el año de fabricación es anterior a 1900 o superior al año actual.
6. **Protección de integridad con reparaciones y citas:** Si se intenta eliminar un vehículo o un cliente que ya tiene órdenes de reparación o facturas emitidas en el sistema, el backend debe impedir el borrado físico y mostrar una alerta indicando que el registro tiene historial de taller asociado.
7. **Actualización automática de las vistas:** Tras guardar los cambios o eliminar un registro sin historial, deben refrescarse inmediatamente las tablas de Clientes y Vehículos, el selector de vehículos de "Crear Nueva Reparación" y los contadores superiores del panel sin recargar la página.
- **Prioridad (Media):** El alta inicial de clientes y vehículos ya permite operar el taller, pero en el trabajo diario de recepción es habitual corregir erratas o actualizar teléfonos y datos fiscales sin depender de intervenciones manuales externas.
- **Tamaño (Medio):** Supone un esfuerzo intermedio (2–3 días) al abarcar de forma conjunta dos registros relacionados (clientes y vehículos), sus validaciones cruzadas de unicidad y la protección de integridad frente a reparaciones, citas y facturas existentes.
---
### HU #62 — Cancelación de reparación tras rechazo de presupuesto y retirada del vehículo
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #62](https://github.com/Alvaro1331/Proyecto-IS1/issues/62)
> Como cliente o recepcionista del taller, quiero poder cancelar definitivamente una reparación tras haberse rechazado el presupuesto y conservar el registro en el historial como cancelado.
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:
- Independiente (I): Se apoya únicamente en la máquina de estados de reparación y en el estado `"RECHAZADO"` del presupuesto, sin depender de módulos de inventario o citas.
- Negociable (N): Permite acordar si al rechazar el presupuesto se mantiene la orden abierta a nuevos presupuestos antes de cancelar de forma manual, y si se incluye un campo de observaciones de devolución.
- Valiosa (V): Refleja un caso real muy frecuente en talleres mecánicos, evitando vehículos fantasma en la lista del taller, impidiendo cobros o facturas erróneas y manteniendo trazabilidad histórica.
- Estimable (E): El esfuerzo se desglosa claramente entre el nuevo estado `CANCELADA` en backend, los filtros de listas activas frente a historial y la actualización de la tesorería y todos los paneles.
- Pequeña (S): Se limita al cierre por cancelación tras rechazo de presupuesto, sin alterar el flujo normal de reparaciones completadas (`FINALIZADA` → `CONFIRMADA` → `ENTREGADA`).
- Testeable (T): Verificable comprobando que no se puede cancelar si el presupuesto no está `RECHAZADO`, que no se genera factura, que el estado es inmutable tras `CANCELADA` y que desaparece de las listas activas.
#### Criterios de Aceptación
1. Si un presupuesto es marcado como "RECHAZADO", entonces la reparación no pasa a "CANCELADA" automáticamente, sino que sigue abierta para que el taller pueda emitir un nuevo presupuesto revisado.
2. Si una reparación tiene el presupuesto en estado "RECHAZADO" y aún no está finalizada ni entregada, entonces tanto el cliente en su panel como el recepcionista/administrador ven un botón para "Cancelar reparación y retirar vehículo sin reparar".
3. Si el presupuesto está en "PENDIENTE_ACEPTACION" o "ACEPTADO", entonces el sistema bloquea la cancelación indicando que primero debe haberse rechazado el presupuesto.
4. Si el cliente o el personal confirma la cancelación, entonces el estado de la reparación cambia a "CANCELADA", se registra la fecha de salida, no se genera factura, su importe deja de computar en previsiones de tesorería y se notifica al cliente.
5. Si una reparación pasa a "CANCELADA", entonces desaparece de las listas activas del taller (Recepción, Admin, Mecánico y lista/contador de Vehículos en Taller) y pasa a mostrarse en los apartados/filtros de historial con la etiqueta "Cancelada".
6. Si se intenta modificar el estado o emitir presupuesto/factura sobre una reparación ya "CANCELADA", entonces el sistema rechaza la operación.
- **Prioridad (Alta):** Es crítica para la integridad del ciclo de vida de las reparaciones y de la contabilidad del taller: sin estado `CANCELADA`, un coche rechazado no podía salir nunca del taller sin facturarse.
- **Tamaño (Medio):** Abarca la extensión de `EstadoReparacion` (con compatibilidad de columna en MySQL), reglas de transición, exclusión en tesorería e historial de precios, botones de cancelación en tres paneles y filtros de historial y vehículos en taller en todo el frontend.
---
### HU #63 — Gestión presencial o telefónica de presupuestos para clientes sin cuenta
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #63](https://github.com/Alvaro1331/Proyecto-IS1/issues/63)
> Como recepcionista o administrador del taller, quiero poder marcar un presupuesto pendiente como aceptado o rechazado en nombre del cliente (presencialmente o por teléfono), para que los clientes que no disponen de cuenta web puedan autorizar o denegar el arreglo sin bloquear el flujo de reparación.
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:
- Independiente (I): Extiende el flujo de respuesta a presupuestos existente (`HU #17`) con un canal alternativo gestionado por personal autorizado, sin afectar a la confirmación con contraseña de los clientes registrados.
- Negociable (N): Permite acordar si el canal (presencial o telefónico) se selecciona mediante desplegable y si el motivo de rechazo es opcional.
- Valiosa (V): Desbloquea el trabajo en taller para cualquier cliente de paso o sin cuenta web, registrando además en la línea temporal qué empleado y por qué canal se confirmó la decisión.
- Estimable (E): Consiste en añadir un endpoint protegido por rol (`RECEPCIONISTA`/`ADMIN`) y un modal compartido con dos botones de acción en Recepción y Administración.
- Pequeña (S): Está acotada a registrar la respuesta presencial/telefónica sobre un presupuesto `PENDIENTE_ACEPTACION`, sin introducir cambios en facturación ni inventario.
- Testeable (T): Comprobable verificando el control de acceso RBAC (bloqueo a `MECANICO`), la aceptación sin contraseña y el rechazo manteniendo la orden abierta.
#### Criterios de Aceptación
1. Si soy recepcionista o administrador y visualizo una reparación con presupuesto en estado "PENDIENTE_ACEPTACION" (no caducado), entonces el sistema me muestra tanto en la tabla como en el detalle los botones "Aceptar (Pres./Tel.)" y "Rechazar (Pres./Tel.)", indicando además si el cliente no tiene cuenta web.
2. Si pulso "Aceptar (Pres./Tel.)" y elijo el canal (presencial en recepción o por teléfono), entonces el sistema cambia el presupuesto a "ACEPTADO" sin exigir contraseña del cliente, registra el empleado y el canal en las incidencias y habilita la reparación ("EN_PROCESO" si ya tiene mecánico asignado).
3. Si pulso "Rechazar (Pres./Tel.)" e indico un motivo opcional, entonces el presupuesto pasa a "RECHAZADO", pero la reparación permanece abierta para poder emitir un nuevo presupuesto revisado o cancelarla posteriormente.
4. Si un usuario con rol "MECANICO" intenta invocar la aceptación o rechazo presencial/telefónico, entonces el sistema bloquea la operación por control de acceso basado en roles (RBAC).
5. Si el presupuesto ya fue respondido o ha caducado, entonces el sistema impide volver a modificar su decisión presencialmente.
- **Prioridad (Alta):** Es indispensable para la operativa real del taller, ya que sin esta opción los vehículos de clientes sin cuenta web quedaban permanentemente bloqueados esperando una firma online imposible de realizar.
- **Tamaño (Pequeño):** Requiere un endpoint específico con validación de rol en `ReparacionService`, un modal reutilizable en `app.js` y la exposición de ambos botones en los paneles de Recepción y Administración.
---
### HU #64 — Seguridad en contraseñas
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #64](https://github.com/Alvaro1331/Proyecto-IS1/issues/64)
> Como usuario de la plataforma, quiero que mi contraseña esté protegida de forma segura y privada, para garantizar que nadie no autorizado pueda acceder a mi cuenta.
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST adaptado a nuestro proyecto:
- Independiente (I): Se centra exclusivamente en la capa de protección, validación y verificación de contraseñas en el servidor. Puede desarrollarse y probarse de forma autónoma sobre el sistema de cuentas ya existente sin alterar los flujos de reparaciones, citas, inventario ni facturación.
- Negociable (N): Permite acordar con el equipo el estándar criptográfico irreversible con semilla única por usuario, su factor de coste computacional y las reglas exactas de complejidad mínima de las contraseñas (longitud mínima, combinación de letras y números, etc.).
- Valiosa (V): Elimina una vulnerabilidad crítica de seguridad: protege los datos personales de clientes y empleados, evita que nadie (ni siquiera con acceso directo a la base de datos o a los logs) pueda leer las contraseñas reales y alinea la aplicación con buenas prácticas de protección de datos.
- Estimable (E): Tiene un alcance funcional claro y fácil de dimensionar: aplicar cifrado irreversible en todos los flujos donde se crea, cambia o verifica una contraseña (registro, alta de empleados, inicio de sesión, recuperación de clave y confirmación de presupuestos) junto con la validación de fortaleza mínima.
- Pequeña (S): Está bien acotada para completarse, migrarse y probarse en 2–3 días dentro de un único Sprint, sin introducir sistemas complejos como OAuth2, autenticación en dos pasos (2FA) ni gestión avanzada de certificados.
- Testeable (T): Es directamente verificable mediante pruebas unitarias y de integración comprobando que el valor persistido en base de datos nunca coincide con la contraseña en texto plano, que dos contraseñas iguales generan hashes distintos (gracias al salt), que el login y la aceptación de presupuestos siguen funcionando correctamente y que se rechazan contraseñas débiles.
#### Criterios de Aceptación
1. Si un cliente se registra o un administrador crea un nuevo empleado en el sistema, entonces la contraseña se almacena en la base de datos únicamente como un hash criptográfico irreversible con salt (BCrypt), nunca en texto plano.
2. Si dos usuarios eligen accidentalmente la misma contraseña, entonces los valores almacenados en la base de datos son diferentes entre sí debido al salt único generado en cada registro.
3. Si un cliente o empleado inicia sesión (o un cliente confirma/rechaza un presupuesto introduciendo su contraseña), entonces el sistema valida la credencial comparándola de forma segura contra el hash almacenado, permitiendo el acceso solo si coincide y rechazándolo con un error claro si es incorrecta.
4. Si un cliente restablece su contraseña mediante el flujo de recuperación por código de 6 dígitos, entonces la nueva contraseña también se guarda hasheada de forma irreversible antes de persistirse en la base de datos.
5. Si un usuario intenta registrarse, crear una cuenta o cambiar su contraseña introduciendo una clave que no cumpla la política mínima de seguridad (por ejemplo, menos de 8 caracteres o sin combinar letras y números), entonces el sistema bloquea la operación y muestra un mensaje claro indicando los requisitos necesarios.
6. Si cualquier endpoint de la API devuelve datos de clientes o empleados, entonces la respuesta JSON nunca incluye ni la contraseña en texto plano ni su hash almacenado, y tampoco se registran contraseñas en los logs del servidor.
7. Si ya existían cuentas previas o usuarios de prueba antes de activar el cifrado, entonces el arranque del sistema o el proceso de migración garantiza que todas sus contraseñas queden almacenadas en formato hash sin impedir el acceso de los usuarios legítimos.
- **Prioridad (Alta):** Es un requisito crítico de seguridad y privacidad: almacenar contraseñas en texto plano supone un riesgo grave ante cualquier fuga de base de datos o acceso indebido, afectando directamente a todas las cuentas de clientes y personal del taller.
- **Tamaño (Medio):** Supone un esfuerzo moderado (2–3 días) que incluye añadir la librería de codificación BCrypt en el backend (`spring-security-crypto`), adaptar los servicios de alta, login, recuperación de clave y confirmación de presupuestos (`UsuarioService`, `ClienteService`, `RecuperacionPasswordService`, `ReparacionService` y `DatosPrueba`), añadir la validación de fortaleza mínima y cubrir todos los casos con pruebas unitarias.
---
### HU #65 — Autenticación y control de accesos en el servidor
**Estado:** `Done` · **Prioridad:** `ALTA` · **Tamaño:** `GRANDE` · **Enlace:** [Issue #65](https://github.com/Alvaro1331/Proyecto-IS1/issues/65)
> Como usuario autenticado del taller (recepcionista, mecánico, cliente o administrador), quiero que el servidor compruebe mi identidad y mis permisos en cada consulta o cambio que solicito, para impedir que personas no autorizadas puedan espiar, descargar o borrar datos confidenciales (como fichas de clientes, facturas o gastos de reparaciones) saltándose la página web.
> 
> 
#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST con un lenguaje cercano y accesible para todo el equipo:
* Independiente (I): Se centra en colocar un control de seguridad con llave en el servidor sobre las funciones que ya tenemos operativas, sin necesidad de rehacer la lógica de trabajo de los módulos de taller, facturación ni clientes.
* Negociable (N): Permite acordar con el equipo la solución más práctica y cómoda para identificar al usuario (como sesiones de usuario o tokens de acceso tipo JWT) y acordar con claridad qué zonas son de entrada libre (como iniciar sesión o registrarse) frente a las que requieren permiso estricto.
* Valiosa (V): Resuelve un riesgo prioritario detectado en la auditoría: hasta ahora el control se apoyaba sobre todo en el navegador o en comprobaciones puntuales de identificador en las peticiones, lo que permitía que alguien con conocimientos técnicos pudiera saltarse la interfaz web y pedir directamente datos privados (clientes, facturas) o borrar gastos usando herramientas externas como Postman o curl. Con esta mejora blindamos la privacidad del taller y de los clientes.
* Estimable (E): Tiene un trabajo técnico muy bien delimitado en el servidor: añadir un filtro vigilante de seguridad que revise el rol del usuario antes de darle paso, entregar una credencial o sesión válida al entrar y adaptar la web para que la envíe automáticamente en cada acción.
* Pequeña (S): Está perfectamente acotada para completarse en un Sprint protegiendo las rutas principales de lectura, modificación y borrado, sin necesidad de montar complicados proveedores externos ni sistemas de identificación empresarial innecesarios.
* Testeable (T): Es muy fácil de verificar con pruebas de integración: intentamos solicitar datos protegidos sin haber iniciado sesión o con un perfil que no tiene permisos suficientes y comprobamos que el servidor rechaza la acción con un código de acceso denegado (401 o 403), y comprobamos que cuando entramos con una cuenta autorizada todo funciona con normalidad.
#### Criterios de Aceptación
1. Si una persona o petición sin sesión válida ni identificación intenta acceder a apartados protegidos (como consultar clientes, ver facturas o borrar gastos y reparaciones), entonces el servidor rechaza la operación al instante con un código de acceso no autorizado o prohibido (401/403) y no devuelve ni modifica ningún dato.
2. Si un usuario inicia sesión correctamente con sus credenciales, entonces el servidor genera una sesión segura o clave digital vinculada a su identidad y a su rol, que la aplicación web envía de forma transparente en las siguientes operaciones.
3. Si un usuario autenticado intenta realizar una operación fuera de sus funciones permitidas (por ejemplo, un perfil sin permiso de borrado o intentando manipular la información de otro usuario), entonces el servidor valida sus permisos reales en el backend y deniega la operación.
4. Si el usuario cierra sesión voluntariamente o su tiempo de conexión caduca, entonces cualquier llamada posterior a zonas protegidas es rechazada de inmediato por el servidor hasta que vuelva a identificarse.

* **Prioridad (Alta):** Es indispensable para la seguridad y privacidad: impide que cualquier usuario o herramienta externa pueda extraer datos sensibles o alterar registros del taller directamente a través de la API sin autorización.

* **Tamaño (Grande):** Abarca incorporar el filtro/interceptor de seguridad en el backend, blindar los endpoints sensibles (clientes, facturas y reparaciones/gastos) y adaptar la comunicación desde el frontend para transmitir las credenciales de sesión.


### HU #66 — Almacenamiento permanente de fotos de incidencias en despliegue



**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #66](https://github.com/Alvaro1331/Proyecto-IS1/issues/66)

> Como usuario del taller (mecánico, recepcionista o cliente), quiero que las fotografías de averías e incidencias subidas a la aplicación se guarden de forma duradera y permanente, para que las imágenes nunca se pierdan.
> 
> 

#### Justificación como Historia de Usuario



Esta historia de usuario cumple de forma completa y práctica con los criterios INVEST:

* Independiente (I): Aísla por completo la forma de guardar y recuperar las imágenes de averías respecto a los demás flujos y procesos del taller.


* Negociable (N): Permite acordar con el equipo la mejor estrategia de conservación (como usar un servicio de almacenamiento en la nube permanente o guardar las imágenes optimizadas en la base de datos, valorando costes y tamaño) y ajustar la configuración del servidor según convenga.


* Valiosa (V): Evita la pérdida inadvertida de las pruebas fotográficas de averías: en plataformas como Azure App Service, cada vez que se publica una actualización o se reinicia el contenedor, las carpetas locales temporales se eliminan. Con esta historia aseguramos que las evidencias visuales sigan existiendo siempre.


* Estimable (E): Su alcance está claramente acotado: revisar cómo se guardan y sirven actualmente las fotos en el código, cambiar el destino a un almacenamiento permanente y garantizar que las imágenes se muestren correctamente en la pantalla.


* Pequeña (S): Se puede completar y probar en uno o dos días dentro de un Sprint sin necesidad de alterar los módulos principales del taller.


* Testeable (T): Se comprueba de manera rápida y directa: subimos una foto de avería, forzamos un reinicio o redespliegue de la aplicación en el entorno de pruebas y verificamos que la imagen sigue intacta y visible en la ficha de la reparación.



#### Criterios de Aceptación



1. Si un usuario sube una fotografía asociada a una avería o incidencia en la aplicación en producción, entonces la imagen queda guardada en un almacenamiento permanente y seguro que no depende del disco temporal del contenedor.


2. Si se produce un redespliegue, actualización o reinicio de la aplicación en Azure App Service, entonces todas las fotografías subidas anteriormente continúan estando disponibles y se muestran correctamente al abrir la consulta de la incidencia.


3. Si se solicita una imagen que no existe o a la que el usuario no tiene permiso para acceder, entonces la aplicación responde con un aviso controlado y limpio, sin mostrar errores internos ni destapar rutas privadas del servidor.



* **Prioridad (Media):** Garantiza la fiabilidad del servicio en internet: asegura que las pruebas gráficas de averías, fundamentales para la aceptación de presupuestos y la transparencia con el cliente, no desaparezcan con el mantenimiento técnico de la nube.


* **Tamaño (Pequeño / Medio):** Requiere adaptar la configuración de almacenamiento en el backend (`WebConfig` / servicio de subidas) para dirigir las fotos al medio persistente elegido y verificar que la lectura se realice de forma fluida.

---

### HU #67 — Edición del perfil personal, contraseña y datos fiscales desde el área de cliente
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #67](https://github.com/Alvaro1331/Proyecto-IS1/issues/67)

> Como cliente registrado del taller, quiero poder editar mis datos de contacto (nombre, correo y teléfono), cambiar mi contraseña de acceso y completar mi DNI/CIF y dirección fiscal desde mi panel personal, para mantener mi información al día sin depender de recepción y dejar preparados mis datos fiscales por adelantado para agilizar la emisión de mis facturas cuando recoja el vehículo.

#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Se desarrolla íntegramente sobre el perfil personal del propio cliente registrado, sin depender de cambios ni bloquear los módulos de facturación, inventario, citas previas o trabajo mecánico.
- **Negociable (N):** Su diseño es flexible y negociable con el Product Owner: puede presentarse como una pestaña específica o mediante un formulario desplegable en el área privada del cliente, y acordarse si el cambio de contraseña se ubica junto a los datos personales o en un bloque independiente exigiendo la clave actual.
- **Valiosa (V):** Aporta autonomía directa al cliente para mantener al día su teléfono, correo y contraseña en cualquier momento, y agiliza el trabajo de recepción al dejar precargados por adelantado el DNI/CIF y la dirección fiscal necesarios para emitir la factura oficial al recoger el coche.
- **Estimable (E):** Los datos personales y fiscales del cliente, así como las reglas de formato, unicidad y seguridad mínima de contraseñas, ya forman parte del dominio conocido por el equipo, permitiendo estimar la tarea sin incertidumbre.
- **Pequeña (S):** Se acota exclusivamente a la consulta y actualización de los propios datos y credenciales desde el área privada del cliente, completándose cómodamente en pocas horas dentro de un mismo Sprint.
- **Testeable (T):** Se verifica de forma directa comprobando el guardado de los datos de contacto y fiscales, el bloqueo ante teléfonos o correos ya pertenecientes a otro cliente, y la exigencia de introducir la contraseña actual correcta y cumplir la política de seguridad antes de cambiar la clave.

#### Criterios de Aceptación
1. **Acceso a la edición del perfil en el panel de cliente:** En `dashboard-cliente.html`, el cliente debe disponer de un botón o pestaña "Mi Perfil / Datos Fiscales" que muestre un formulario precargado con su `nombre`, `email`, `telefono`, `dniCif` y `direccionFiscal` actuales.
2. **Actualización de datos de contacto y fiscales:** Al guardar los cambios del perfil, el sistema debe persistir en la base de datos los nuevos valores de contacto y facturación (`dniCif` en mayúsculas y `direccionFiscal`), de modo que aparezcan precargados automáticamente cuando recepción o administración emitan una factura para ese cliente.
3. **Validación de correo y teléfono únicos:** Si el cliente intenta cambiar su correo electrónico o su teléfono por uno que ya pertenece a otro cliente registrado en el sistema, el backend debe rechazar la actualización y mostrar un mensaje de error.
4. **Validación de campos obligatorios:** El sistema no debe permitir guardar el perfil si el nombre, el teléfono o el correo electrónico quedan vacíos o si el formato del correo no es válido.
5. **Cambio seguro de contraseña:** El cliente debe poder actualizar su contraseña desde su perfil introduciendo obligatoriamente su `passwordActual`, la `nuevaPassword` (cumpliendo la política mínima de seguridad de 8 caracteres con letras y números y almacenándola con hash BCrypt) y su confirmación; si la contraseña actual no es correcta o las nuevas no coinciden, la operación debe bloquearse con un aviso de error.
6. **Sincronización de la sesión activa:** Tras actualizar el perfil correctamente, el sistema debe actualizar los datos guardados en `sessionStorage` y refrescar de inmediato la cabecera de bienvenida (Nombre, Email y Tel) de `dashboard-cliente.html` sin obligar al cliente a cerrar sesión.

- **Prioridad (Media):** El cliente ya puede registrarse, iniciar sesión y recuperar su clave olvidada, pero gestionar por sí mismo su perfil y sus datos de facturación completa la experiencia del área privada y ahorra esperas en mostrador en el momento del cobro.
- **Tamaño (Pequeño):** Alcance muy compacto (~1 día) centrado en ofrecer el formulario de edición de datos personales/fiscales y actualización segura de contraseña dentro del panel privado del cliente.
---

### HU #71 — Configuración de calendario de apertura, festivos y cierres del taller
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #71](https://github.com/Alvaro1331/Proyecto-IS1/issues/71)

> Como administrador del taller, quiero configurar los días de apertura semanal, activar o desactivar el cierre automático en festivos nacionales y añadir fechas de cierre puntual, para adaptar la disponibilidad de citas previas al calendario real del taller.

#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Gestiona únicamente las reglas de apertura del calendario del taller, sin alterar las reparaciones en curso ni la facturación.
- **Negociable (N):** Permite acordar con el equipo qué festivos se consideran por defecto y cómo se añaden o eliminan las fechas de cierre puntual.
- **Valiosa (V):** Evita que los clientes soliciten citas en días en los que el taller permanece cerrado por puente, vacaciones o festivo, y permite habilitar nuevos días de atención como los sábados si el negocio lo requiere.
- **Estimable (E):** Tiene un alcance claro y fácil de dimensionar: ofrecer los controles de configuración en el panel de administración y validar las citas frente a esas reglas.
- **Pequeña (S):** Se puede completar en una sola iteración corta al centrarse únicamente en las reglas de días laborables y fechas no disponibles.
- **Testeable (T):** Se verifica activando un sábado o añadiendo un cierre puntual desde administración y comprobando después que el calendario de citas permite o bloquea la reserva según corresponda.

#### Criterios de Aceptación
1. Si accedo a la configuración como administrador, puedo marcar qué días de la semana abre el taller, activar o desactivar el cierre en festivos nacionales y añadir o quitar fechas de cierre puntual.
2. Si guardo una configuración válida, el sistema ordena los días y fechas sin duplicados y la aplica de inmediato.
3. Si intento guardar sin ningún día de apertura seleccionado, con un día no válido o con una fecha incorrecta, el sistema rechaza el cambio y muestra un mensaje de error claro.
4. Cuando un cliente consulta disponibilidad o solicita una cita previa, el sistema respeta automáticamente el calendario configurado.

- **Prioridad (Media):** Es muy útil para evitar citas en días no laborables reales, aunque el taller puede operar provisionalmente con un horario estándar fijo.
- **Tamaño (Pequeño):** Se limita a guardar una lista de días de apertura, un indicador de festivos y un conjunto de fechas bloqueadas dentro de la configuración general.
---

### HU #72 — Selector de tema claro y oscuro en la interfaz web
**Estado:** `Done` · **Prioridad:** `BAJA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #72](https://github.com/Alvaro1331/Proyecto-IS1/issues/72)

> Como usuario de MotorFlow (cliente o empleado), quiero alternar entre modo claro y modo oscuro desde la barra de navegación, para adaptar la interfaz a mis preferencias visuales y condiciones de iluminación.

#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Afecta únicamente a la apariencia visual de la aplicación y no depende de ninguna otra funcionalidad de negocio.
- **Negociable (N):** Permite acordar la paleta de colores de ambos modos y la ubicación del botón de cambio en la barra superior.
- **Valiosa (V):** Mejora la comodidad visual, reduce la fatiga ocular y facilita la lectura tanto en el entorno del taller como desde dispositivos personales.
- **Estimable (E):** Su esfuerzo es fácil de medir: diseñar la variante clara y oscura de la interfaz, añadir el selector visible y recordar la elección del usuario.
- **Pequeña (S):** Es una mejora acotada y rápida de implementar, sin impacto en los datos del negocio ni en los flujos de trabajo.
- **Testeable (T):** Se comprueba pulsando el selector de tema, recargando o cambiando de pantalla y verificando que la apariencia elegida se mantiene correctamente.

#### Criterios de Aceptación
1. En todas las pantallas de la aplicación aparece un botón accesible en la barra de navegación superior para alternar entre modo claro y modo oscuro.
2. Si es la primera visita del usuario sin una preferencia previa, la aplicación adopta automáticamente el modo configurado en su dispositivo o navegador.
3. Al cambiar de tema, la preferencia queda guardada y se mantiene al navegar entre páginas o recargar la web, sin parpadeos visuales.

- **Prioridad (Baja):** Es una mejora de confort visual y experiencia de uso que no bloquea ninguna operación principal del taller.
- **Tamaño (Pequeño):** Se resuelve con un único selector compartido y dos juegos de colores definidos para toda la aplicación.
---

### HU #73 — Configuración económica global del taller
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #73](https://github.com/Alvaro1331/Proyecto-IS1/issues/73)

> Como administrador del taller, quiero configurar el margen de beneficio porcentual, el precio por hora de mano de obra y el fondo inicial de tesorería, para mantener actualizadas las tarifas del negocio sin alterar las facturas ya emitidas.

#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Centraliza los parámetros económicos globales sin interferir en el registro diario de vehículos ni en el trabajo de los mecánicos.
- **Negociable (N):** Permite pactar con el equipo los valores iniciales por defecto (15% de margen, 35 €/h de mano de obra y 2.000 € de fondo inicial) y qué perfiles pueden visualizarlos.
- **Valiosa (V):** Evita depender de tarifas fijas invariables y protege la contabilidad histórica al no modificar importes de facturas ya cerradas cuando cambian los precios.
- **Estimable (E):** Tiene un alcance muy claro: habilitar un formulario de edición de estos tres parámetros en el panel del administrador y aplicarlos en los cálculos futuros.
- **Pequeña (S):** Solo gestiona tres valores numéricos con validaciones básicas de formato y rango.
- **Testeable (T):** Se verifica actualizando las tarifas como administrador y comprobando que se aplican en nuevos presupuestos y reparaciones abiertas, mientras que las facturas ya emitidas permanecen intactas.

#### Criterios de Aceptación
1. Si inicio sesión como administrador, puedo consultar y editar el margen de beneficio porcentual, el precio por hora de mano de obra y el fondo inicial de tesorería.
2. Si aún no se ha definido ninguna configuración previa, el sistema aplica automáticamente unos valores iniciales por defecto (15%, 35 €/h y 2.000 €).
3. Si intento introducir valores negativos o no numéricos, el sistema bloquea la actualización y muestra un aviso de error.
4. Al guardar nuevas tarifas, estas se aplican únicamente a reparaciones abiertas sin factura cerrada, nuevos presupuestos y futuras facturas, manteniendo inmutables las facturas ya emitidas.
5. Ningún usuario sin permisos de administrador puede modificar estos parámetros económicos.

- **Prioridad (Media):** El taller puede arrancar con las tarifas por defecto, pero en la operativa real el administrador necesita adaptar precios y márgenes cuando cambian los costes del negocio.
- **Tamaño (Pequeño):** Abarca únicamente la consulta y actualización de tres parámetros numéricos globales.
---

### HU #74 — Control de tesorería, historial de movimientos y reversión de gastos
**Estado:** `Done` · **Prioridad:** `MEDIA` · **Tamaño:** `MEDIA` · **Enlace:** [Issue #74](https://github.com/Alvaro1331/Proyecto-IS1/issues/74)

> Como administrador del taller, quiero consultar el saldo de la cuenta del taller, revisar el historial detallado de gastos de inventario y eliminar gastos registrados por error, para llevar un control fiel de la caja y corregir fallos contables sin descuadrar el almacén.

#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Se centra en la supervisión financiera y corrección de movimientos de caja, sin bloquear la recepción de coches ni la actividad del taller.
- **Negociable (N):** Permite acordar con el equipo qué resumen de cifras se muestra (fondo inicial, ingresos, gastos y saldo neto) y cómo se presenta el detalle de movimientos.
- **Valiosa (V):** Ofrece al responsable una visión real de la liquidez del negocio y evita que una compra de piezas anotada por error deje la caja y el inventario descuadrados.
- **Estimable (E):** Consiste en calcular el balance de caja, listar los movimientos de gasto y permitir anular un movimiento devolviendo el dinero a caja y restando las unidades sumadas al almacén.
- **Pequeña (S):** Se mantiene acotada al control interno de ingresos y gastos del taller, sin integraciones con bancos ni contabilidad fiscal externa.
- **Testeable (T):** Se comprueba registrando una compra de repuestos, verificando que disminuye el saldo y aumenta el inventario, y eliminando ese gasto después para confirmar que el dinero vuelve a caja y el stock se revierte.

#### Criterios de Aceptación
1. Si accedo como administrador al apartado de tesorería, visualizo el fondo inicial, los ingresos acumulados, los gastos totales y el saldo actual del taller.
2. Si consulto el historial de gastos, veo el listado detallado de las compras de reposición y consumos de materiales registrados.
3. Si elimino un gasto de compra registrado por error, el sistema reembolsa automáticamente ese importe a la caja del taller y revierte las unidades correspondientes en el inventario.
4. Solo el administrador tiene acceso para consultar la cuenta del taller, revisar los gastos o eliminarlos.

- **Prioridad (Media):** La actividad mecánica puede funcionar sin este panel, pero resulta muy importante para el control económico del dueño y para subsanar errores humanos al reponer stock.
- **Tamaño (Medio):** Requiere consolidar el cálculo del saldo global, mostrar el historial de movimientos y garantizar que al anular un gasto se ajusten de forma coherente tanto la caja como las existencias del almacén.
---

### HU #75 — Buscador de historial de precios de reparaciones similares
**Estado:** `Done` · **Prioridad:** `BAJA` · **Tamaño:** `PEQUEÑO` · **Enlace:** [Issue #75](https://github.com/Alvaro1331/Proyecto-IS1/issues/75)

> Como recepcionista (o administrador) del taller, quiero buscar reparaciones pasadas similares por modelo de vehículo o descripción de avería, para consultar qué piezas se emplearon y su coste real con el fin de orientar rápidamente al cliente en mostrador.

#### Justificación como Historia de Usuario
Esta historia cumple íntegramente con el criterio INVEST:

- **Independiente (I):** Es una herramienta de consulta sobre trabajos anteriores que no modifica órdenes activas ni interfiere en el flujo de reparación.
- **Negociable (N):** Permite pactar si la búsqueda se realiza por palabras clave libres y si los datos encontrados pueden copiarse directamente al formulario de entrada como referencia.
- **Valiosa (V):** Agiliza la atención en recepción y ayuda a dar estimaciones orientativas coherentes basadas en casos reales previos del propio taller.
- **Estimable (E):** Tiene un alcance muy definido: añadir un buscador de texto y mostrar la tabla de resultados con piezas y costes de reparaciones anteriores.
- **Pequeña (S):** Aprovecha por completo los registros históricos de reparaciones y materiales ya existentes.
- **Testeable (T):** Se verifica buscando un término como "freno" o un modelo concreto y comprobando que aparecen las reparaciones coincidentes con sus piezas y coste asociado.

#### Criterios de Aceptación
1. Desde el panel de recepción (o administración), puedo abrir el buscador de historial de precios e introducir palabras clave sobre la avería o el modelo del coche.
2. Al realizar la búsqueda, el sistema muestra las reparaciones pasadas coincidentes indicando las piezas utilizadas y el coste de materiales de cada una.
3. Si ningún trabajo anterior coincide con la búsqueda, la pantalla muestra un mensaje claro indicando que no hay referencias similares.
4. Si selecciono una de las referencias mostradas, puedo aplicarla como orientación al registrar la nueva reparación.

- **Prioridad (Baja):** Es una ayuda comercial práctica para el mostrador, pero el taller puede recibir vehículos y abrir órdenes con normalidad sin ella.
- **Tamaño (Pequeño):** Se limita a una consulta filtrada sobre el histórico ya disponible y a un panel de apoyo visual en recepción.
---

## 4. Trazabilidad de Numeración, Tareas Internas e Historias Descartadas / Absorbidas

Los saltos de numeración (`#1`, `#11`, `#28`, `#31`, `#33`, `#37–#57`) corresponden a la numeración correlativa de *GitHub Issues* del repositorio y responden a nuestra dinámica de trabajo en Scrum:

* **Tablero privado de acciones de Sprint (`#37–#57` y tareas auxiliares):** Creamos un proyecto privado en GitHub para registrar de manera informal las acciones concretas dentro de cada sprint, de forma que todo el equipo viera qué objetivos quedaban por hacer sin asignaciones rígidas. Al terminar una tarea, el compañero la pasaba a revisión para que otro miembro del equipo la revisara.
* **Historias absorbidas o descartadas:**
  * `HU #30` (*Muestra de datos y actividad*): Unificada íntegramente dentro de `HU #2` tras el acuerdo de RTF (27/11/2026).
  * `HU #31` (*Visualización de los recursos del taller*, citada en el Sprint 2): Integrada entre `HU #29` (paneles internos) y `HU #32` (catálogo e inventario).
  * `HU #1`, `#11`, `#28`, `#33`: Borradores iniciales o tareas de configuración descartadas/fusionadas durante el refinamiento temprano del Product Backlog.