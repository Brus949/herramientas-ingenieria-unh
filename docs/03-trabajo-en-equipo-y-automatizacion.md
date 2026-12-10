# 03. Trabajo en equipo y automatización en Trello

> **Autor:** `@Anderson50452`

## Invitar miembros al tablero
Para trabajar de forma colaborativa en un proyecto de ingeniería, el primer paso es agregar a todos los integrantes del equipo al tablero:

1. Abre el tablero del proyecto y haz clic en el botón **Compartir** (en la parte superior derecha) o ingresa al **Menú del tablero**.
2. Introduce el correo electrónico o nombre de usuario de tus compañeros.
3. También puedes generar un **enlace de invitación** para enviarlo directamente por un grupo de mensajería y definir si tendrán permisos de *Miembro* (editar) o *Observador* (solo lectura).

---

## Colaboración en las tarjetas
Una vez dentro del tablero, Trello centraliza la comunicación alrededor de cada tarea para evitar confusiones:

* **Asignación de responsables:** Cada tarjeta puede asignarse a uno o varios miembros del equipo, dejando claro quién se encarga de cada entregable.
* **Comentarios contextuales:** La sección de actividad dentro de la tarjeta permite debatir avances, compartir enlaces y registrar acuerdos sin salir de la tarea.
* **Menciones directas (`@`):** Al escribir `@usuario` en un comentario o descripción, esa persona recibe una notificación inmediata.

---

## Power-Ups (Integraciones)
Los **Power-Ups** son complementos que amplían las capacidades del tablero y lo conectan con otras herramientas utilizadas en ingeniería:

| Power-Up | Utilidad en proyectos de ingeniería |
| :--- | :--- |
| **Google Drive / OneDrive** | Adjuntar planos, informes, hojas de cálculo y carpetas directamente en las tarjetas. |
| **GitHub / GitLab** | Vincular *commits*, *branches* y *Pull Requests* a las tarjetas de desarrollo de software. |
| **Calendario** | Visualizar las fechas límite de todas las tarjetas en formato mensual o semanal. |
| **Slack / Microsoft Teams** | Recibir alertas automáticas en canales de equipo cuando se actualiza una tarjeta. |

---

## Automatización con Butler
**Butler** es el motor de automatización integrado en Trello que permite ahorrar tiempo en tareas repetitivas sin necesidad de programar. Funciona mediante reglas simples de causa y efecto (*cuando ocurre X, hacer Y*):

* **Reglas:** Se ejecutan automáticamente ante una acción.
  * *Ejemplo:* Cuando la fecha límite de una tarjeta se marca como **completada**, mover automáticamente la tarjeta a la lista **"Hecho"**.
* **Botones personalizados:** Crean accesos directos dentro de las tarjetas o el tablero para ejecutar varias acciones con un solo clic (como
