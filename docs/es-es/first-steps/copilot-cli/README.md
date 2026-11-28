---
title: "Primeros pasos con GitHub Copilot CLI"
description: "Haz un recorrido guiado desde el terminal por GitHub Copilot CLI mientras creas y publicas un Space Quiz."
slug: es-es/first-steps/copilot-cli
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Haz un recorrido práctico y accesible para principiantes por GitHub Copilot CLI. Crearás un Space Quiz lleno de color desde una carpeta vacía y aprenderás el flujo de trabajo desde el terminal: crear y revisar las diferencias antes de que Git escriba nada, ejecutar sesiones en paralelo, planificar antes de editar y, después, crear y combinar la solicitud de incorporación de cambios sin salir del shell.

El taller dura aproximadamente entre 60 y 90 minutos. El proyecto utiliza un único archivo HTML sin dependencias de runtime, para que puedas centrarte en aprender a usar la CLI y sus flujos de trabajo con agentes.

> [!NOTE]
> Este taller fue creado por [James Montemagno][james] y adaptado de [First Steps with GitHub Copilot][source-lab]. El contenido original está disponible bajo la [licencia MIT][source-license].

## Lecciones

| Lección | Tema | Qué harás |
| ------ | ----- | ---------------- |
| [0. Requisitos previos y configuración][lesson-0] | Configuración | Comprueba los requisitos previos, instala Copilot CLI, inicia sesión y elige un modelo |
| [1. Crear el cuestionario][lesson-1] | Crear | Crea el cuestionario desde el terminal y haz un cambio específico |
| [2. Preparar las instrucciones del proyecto][lesson-2] | Instrucciones | Genera y adapta las instrucciones del agente con `/init` |
| [3. Publicar el proyecto][lesson-3] | Publicar | Inicializa, confirma y publica mediante un prompt o manualmente |
| [4. Trabajar con incidencias en paralelo][lesson-4] | Implementar | Crea un backlog, añade una incidencia al chat, revisa con `/diff` e inicia otra sesión en un worktree |
| [5. Planificar antes de editar][lesson-5] | Planificación | Usa `/plan` para acordar cómo abordar la segunda incidencia |
| [6. Saber qué puede ver el agente][lesson-6] | Contexto | Inspecciona y restablece el contexto con `/context` y `/clear` |
| [7. Reanudar y trabajar de forma remota][lesson-7] | Reanudar | Sal de las sesiones y vuelve a ellas con `/resume`; si quieres, sigue una sesión local desde otro dispositivo con `/remote` |
| [8. Crear, revisar y combinar][lesson-8] | Revisión | Crea y combina una solicitud de incorporación de cambios con `/pr create` y `/pr agentmerge` |
| [9. Delegar trabajo][lesson-9] | Delegar | Asigna una funcionalidad nueva con `/delegate` y sigue una sesión en la nube |
| [10. Repaso y pasos siguientes][lesson-10] | Revisión | Repasa el flujo de trabajo y continúa aprendiendo |

## Empezar

[Empieza por la Lección 0: Requisitos previos y configuración][lesson-0].

[james]: https://github.com/jamesmontemagno
[source-lab]: https://github.com/jamesmontemagno/first-steps-with-github-copilot
[source-license]: https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE
[lesson-0]: 0-prerequisites/
[lesson-1]: 1-build/
[lesson-2]: 2-project-instructions/
[lesson-3]: 3-publish/
[lesson-4]: 4-issues-and-sessions/
[lesson-5]: 5-plan-mode/
[lesson-6]: 6-context/
[lesson-7]: 7-resume-and-remote/
[lesson-8]: 8-pull-request/
[lesson-9]: 9-delegate/
[lesson-10]: 10-review/
