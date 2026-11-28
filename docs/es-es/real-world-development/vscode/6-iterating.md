---
title: "Ejercicio 6: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
| :-- |

## Revisa el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo de agente para añadir el filtrado en el cliente y el servidor, el servidor MCP de Playwright para probarlo manualmente en un navegador y, después, un agente personalizado para implementar funciones de accesibilidad —los modos de alto contraste y claro— y has orientado la sesión en curso para ampliar el trabajo. Ahora publicarás los cambios locales y los revisarás como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian con la IA generativa. Sigue siendo necesario revisar el trabajo que produce Copilot. Vamos a subir los cambios de accesibilidad desde el codespace, abrir una solicitud de incorporación de cambios y revisar las diferencias antes de incorporar al resto del equipo.

## Publica las funciones de accesibilidad

Los modos de alto contraste y claro que has implementado con el agente personalizado de accesibilidad en el [Ejercicio 4][exercise-4] y el [Ejercicio 5][exercise-5] están guardados en el codespace como cambios confirmados. Vamos a subirlos a una rama y abrir una solicitud de incorporación de cambios para que el resto del equipo los revise.

1. Vuelve al codespace.
2. Abre la vista **Source Control** de VS Code.
3. Confirma que los cambios de accesibilidad estén confirmados. Si tienes cambios sin confirmar del Ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** (o abre el menú **...** y selecciona **Push**).
5. VS Code te ofrecerá abrir la nueva rama en github.com. Acepta la propuesta o ve manualmente al repositorio y selecciona **Compare & pull request** en el aviso de la rama.
6. Elige un título claro, como `Add high-contrast and light-mode toggles`, y escribe una descripción breve que resuma qué has hecho y por qué.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona la pestaña **Files changed** para revisar todo el trabajo. Presta especial atención a:
   - los componentes de interfaz que permiten alternar entre los modos;
   - el uso del almacenamiento local para conservar las preferencias del usuario;
   - los cambios de CSS o de estilo para los modos de alto contraste y claro;
   - los atributos de accesibilidad (etiquetas ARIA, navegación con el teclado, etc.);
   - el código JavaScript o TypeScript que gestiona los cambios de modo.

9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo con Approve and run workflows](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían superarse.

> [!TIP]
> ¿Quieres una segunda opinión sobre los cambios de accesibilidad? Menciona a `@copilot` en un comentario de la PR con una petición como «revisa esta PR para detectar otros problemas de WCAG» o «sugiere mejoras en la navegación con el teclado». Copilot iniciará una sesión para atender el comentario.

## Ejercicio opcional: sigue explorando localmente

Trabajar de forma iterativa con un agente en el IDE es una habilidad que solo se adquiere con la práctica. Puedes probar estas ideas en otras sesiones desde VS Code:

- Añadir un formulario para que las personas interesadas en financiar un juego se registren desde su página de detalles.
- Implementar la paginación en la página de la lista de juegos.
- Añadir validación de entradas y gestión de errores a los helpers de acceso a datos de `src/lib/`.
- Ampliar el alcance del agente de accesibilidad; por ejemplo, revisar el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el entorno de VS Code. Durante el taller:

- **Has usado Playwright MCP para probar manualmente la funcionalidad.** Has añadido el servidor MCP de Playwright y has dejado que Copilot use un navegador para verificar el filtrado antes de abrir una solicitud de incorporación de cambios.
- **Has dirigido el modo de agente para realizar cambios coordinados en toda la pila.** Has añadido una función de filtrado que afecta al cliente, al servidor y a las pruebas en una sola sesión.
- **Has usado un agente personalizado.** Has seleccionado el agente de accesibilidad en el selector de agentes y has visto cómo implementaba el modo de alto contraste en el repositorio.
- **Has gestionado y orientado una sesión de agente.** Has revisado las modificaciones propuestas en línea, aceptado las que querías e indicado una petición de seguimiento para ampliar el trabajo con el modo claro.
- **Has completado el ciclo con una solicitud de incorporación de cambios.** Has publicado el trabajo local y lo has revisado de principio a fin, como lo haría tu equipo.

## Repaso y pasos siguientes

Aquí termina el entorno obligatorio de VS Code. Puedes detenerte aquí; ya has completado el taller.

Si quieres ampliar tu perspectiva sobre las capacidades de agentes de Copilot, los otros entornos presentan escenarios relacionados en distintas superficies:

- 💻 **[Entorno de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, skills, un agente de QA personalizado, Playwright MCP, Agent Merge y transferencias con contexto.
- ☁️ **[Entorno del agente en la nube](../../cloud/)**: céntrate en asignar incidencias al agente en la nube, supervisar sesiones desde la página de agentes e iterar de forma asíncrona sobre las solicitudes de incorporación de cambios.

También puedes seguir ampliando lo que has empezado aquí. [awesome-copilot][awesome-copilot] es una buena fuente de archivos de instrucciones, agentes personalizados y skills que puedes adaptar a tus proyectos.

Como ampliación opcional, [Opcional: integrar Foundry][exercise-7] utiliza VS Code y Microsoft Foundry Toolkit para preparar un modelo, implementar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo de agente][agent-mode]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
