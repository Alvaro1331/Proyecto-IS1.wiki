# Sprint 1 (Semanas 1–2 · Duración estándar: 2 semanas)

> **Unidad de estimación del equipo:** `1 tarde de trabajo ≈ 3–4 horas efectivas por integrante` (capacidad orientativa del equipo de 5 personas en un Sprint de 2 semanas: ~30–35 tardes-persona descontando clases y coordinación).

| Métrica del Sprint 1 | Planificado | Coste Real | Velocidad Entregada |
| :--- | :---: | :---: | :---: |
| **Historias de Usuario de código (`Done`)** | 0 HU *(fase conceptual)* | 0 HU | **0 HU (0 tardes de código)** |
| **Tareas de concepción, Backlog inicial y entorno GitHub** | ~15 tardes-persona | ~18 tardes-persona | Base conceptual + Backlog v1 validado |

---

## Sprint Planning:
Para este primer sprint de arranque (2 semanas) nuestros objetivos medibles son:
1. Fijar y validar con el Product Owner (profesor) el alcance definitivo de **MotorFlow** asegurando que cumpla el requisito obligatorio de funcionamiento multiusuario en red.
2. Redactar el catálogo inicial de Historias de Usuario en GitHub Issues y configurar el repositorio común y el tablero de GitHub Projects.
3. Familiarizar a los 5 miembros del equipo con Git/GitHub y el entorno tecnológico base (Java 17 + Spring Boot + HTML/CSS/JS).

## Sprint:
Nuestra primera propuesta conceptual no satisfacía por completo los requisitos que nos exigía el cliente (profesor) acerca de la interacción concurrente en red entre distintos roles, aunque ya nos había servido para esbozar gran parte de las necesidades del dominio.

Reorientamos el enfoque hacia una plataforma web integral en red para la gestión de un taller mecánico (**MotorFlow** con 4 perfiles diferenciados: Cliente, Recepcionista, Mecánico y Administrador/Mecánico Jefe) y redactamos las Historias de Usuario iniciales del Product Backlog. Al mismo tiempo, pusimos en marcha la organización en GitHub (cuentas, repositorio, tablero Kanban e Issues iniciales).

## Sprint Review:
Al tratarse del sprint de conceptualización y puesta en marcha metodológica, la velocidad en historias implementadas fue de **0 HU**, cumpliéndose en cambio el objetivo de validar la visión del producto con el Product Owner y dejar preparado el Product Backlog inicial y el repositorio en GitHub para comenzar la programación en el Sprint 2.

## Sprint Retrospective:
* **Lo que salió bien:** Reaccionamos a tiempo tras el *feedback* del Product Owner para pivotar la idea hacia una arquitectura cliente-servidor real antes de escribir código que hubiera habido que descartar.
* **Qué mejorar:** Invertimos más tardes de las previstas (~18 frente a ~15 estimadas) por falta de soltura inicial con GitHub Issues/Projects y por haber redactado algunas historias demasiado amplias (como el acceso general `HU #36` o la sincronización en vivo `HU #14`).
* **Acciones de mejora para el Sprint 2:** Dividir las épicas grandes antes de programar (*Splitting*), organizar el trabajo en paralelo entre backend y frontend sobre contratos claros y comenzar a medir el esfuerzo real en **tardes de trabajo (~3–4 h)** por historia.
