---
title: "Lección 10 - Repaso y siguientes pasos"
description: "Repasa el flujo de la aplicación, los dos hitos de PR, los ejercicios de lienzo y las prácticas de calidad reutilizables; después, explora otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado la aplicación GitHub Copilot durante un flujo de trabajo continuo de Tailspin Toys. Has aprendido a:

- conectar un repositorio, explorar el espacio de trabajo y el backlog precargado de la aplicación y probar un chat rápido.
- iniciar una sesión específica para las valoraciones por estrellas, revisar el resultado en un lienzo del navegador y combinar manualmente tu primera solicitud de incorporación de cambios (PR).
- partir de la incidencia de filtrado, definir el enfoque en modo **Plan**, desarrollarlo en modo **Autopilot** y revisarlo en modo **Interactive**.
- orientar al agente con instrucciones personalizadas, personalizar la habilidad `quality-checks` existente y utilizarla para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- añadir el servidor Model Context Protocol (MCP) de Playwright y utilizarlo para explorar el filtrado en un navegador real.
- crear y seleccionar un agente personalizado de control de calidad (QA) para evaluar los requisitos, la cobertura, los resultados de la habilidad y las pruebas del navegador.
- revisar todos los cambios de filtrado y autorizar **Agent Merge** para la segunda PR.
- utilizar el lienzo Database Explorer existente y, después, crear y probar un lienzo de clasificación respaldado por el repositorio.

## Qué has publicado

El taller tiene dos hitos de PR, cada uno en su propia rama creada a partir de `main` actualizado:

1. **Valoraciones por estrellas:** mostrar el `starRating` existente y un estado explícito sin valoración en las tarjetas de juegos.
2. **Flujo de filtrado y calidad:** implementar el filtrado, actualizar las instrucciones y aplicarlas a la funcionalidad, personalizar el informe de `quality-checks`, crear un perfil QA e incluir las pruebas asociadas.

Desde que planificaste el filtrado hasta que abriste su PR, utilizaste la misma sesión, worktree y rama. Reunimos ese trabajo en una sola PR para simplificar el taller. Después, utilizaste Database Explorer y creaste un lienzo de clasificación respaldado por el repositorio sin repetir el flujo de PR.

## Diferentes tipos de validación

Has comprobado el código de varias formas: pruebas automatizadas, tu propia inspección en el navegador y la exploración de Copilot en el navegador mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y presentó los resultados con el nuevo formato. Antes de abrir la PR, QA reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas.

Las pruebas añadidas deben cubrir carencias reales; una ejecución de QA que no necesita pruebas nuevas también puede ser correcta. Las herramientas ausentes, las comprobaciones omitidas y los errores son bloqueos visibles, no resultados satisfactorios. Revisa el código y las pruebas antes de autorizar la combinación, y vuelve a recopilar las pruebas afectadas después de hacer cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas influyen en el trabajo de Copilot. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA, configurado un servidor MCP y creado un lienzo. Reutiliza estas personalizaciones entre sesiones y adáptalas a medida que cambien las necesidades del equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen roles especializados, los servidores MCP conectan herramientas externas y los lienzos proporcionan superficies interactivas compartidas. Revisa los cambios reales y los resultados de las herramientas; no te limites al resumen del agente.

Adapta el **modo y el modelo** a la tarea. Utiliza **Plan** para definir un enfoque antes de empezar, **Interactive** para seguir de cerca los cambios específicos y **Autopilot** solo para tareas aisladas y bien delimitadas. Elige un modelo más rápido para ediciones rutinarias y uno más potente, con mayor esfuerzo de razonamiento, para tareas complejas.

El contexto sigue siendo tan importante como la infraestructura. Describir con claridad *qué* quieres crear, *por qué* y *cómo* influye de forma significativa en el resultado. Los chats rápidos son un buen lugar para delimitar una idea antes de dedicarle una sesión completa.

## Más cosas que explorar

Ya has cubierto el flujo de trabajo principal. Estas funciones adicionales pueden serte útiles:

- [**Automatizaciones**][using-automations] para tareas recurrentes o bajo demanda, como resumir el trabajo reciente. Antes de adoptar una, revisa su programación, sus permisos y su alcance; crear automatizaciones es un paso posterior, no parte de este taller.
- **Rubber duck** para analizar un problema y recibir comentarios útiles antes de desarrollarlo.
- [`/chronicle`][chronicle] para generar una narración de lo ocurrido en una sesión.
- [Usar tu propia clave (BYOK)][byok] para utilizar modelos de tu propio proveedor, incluidos modelos locales mediante Ollama, Foundry Local o LM Studio.
- [Enlaces profundos][deep-links] para abrir la aplicación directamente en un repositorio, una sesión o un prompt.

## Siguientes pasos

La mejor forma de mejorar con cualquier herramienta es seguir utilizándola. Úsala con código de producción, en proyectos personales o para crear esa pequeña aplicación que llevas años pensando en hacer. Comparte lo que aprendas con el equipo y aprovecha lo que aprendan los demás. Y, como siempre, explora la documentación.

Para explorar más elementos del ecosistema de GitHub Copilot, consulta el [recorrido de VS Code][vscode-harness], el [recorrido de Copilot CLI][cli-harness] o el [recorrido del agente en la nube][cloud-harness].

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Introducción a la aplicación GitHub Copilot][getting-started]
- [Personalizar la aplicación GitHub Copilot][customize]
- [Utilizar automatizaciones][using-automations]
- [Trabajar con extensiones de lienzo][canvas-docs]

[vscode-harness]: ../../vscode/
[cli-harness]: ../../cli/
[cloud-harness]: ../../cloud/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[customize]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[using-automations]: https://docs.github.com/copilot/how-tos/github-copilot-app/using-automations
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[chronicle]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle
[byok]: https://docs.github.com/copilot/how-tos/github-copilot-app/use-byok-models
[deep-links]: https://docs.github.com/copilot/how-tos/github-copilot-app/open-with-deep-links
