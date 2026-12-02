---
title: "Lección 8 - Crea y combina la PR de la función"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización de la skill, el perfil de QA y las pruebas; después, crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las instrucciones actualizadas, la actualización de la skill, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es hora de revisar los cambios en conjunto y abrir una solicitud de incorporación de cambios. Combinaste manualmente la PR de las valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la skill y el agente de QA en varias PR. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una sesión y una rama.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- inspeccionarás todos los cambios de la función y las evidencias de verificación;
- autorizarás Agent Merge solo después de revisarlos y confirmarás que la PR se ha combinado.

## Escenario

A lo largo del trabajo de filtrado, has utilizado Copilot para planificar, implementar y comprobar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR, pero mantener bajo el control del desarrollador la autorización para combinarla.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Al activarlo, la sesión de la aplicación lee la solicitud y resuelve lo que la bloquea: corrige las comprobaciones de integración continua (CI) que fallan, responde a los comentarios de revisión y vuelve a aplicar la base cuando hace falta. Después, la combina en cuanto GitHub lo permite. Se ejecuta en segundo plano, sigue funcionando aunque reinicies la aplicación y se desactiva cuando la PR se ha combinado.

Hasta ahora has seleccionado manualmente **Merge pull request**. Agent Merge puede encargarse de esa tarea, pero su capacidad para editar código y combinar sigue necesitando tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de conceder permiso para combinar.

## Utiliza Agent Merge para gestionar la PR

Con todo el código creado y revisado, dejemos que Agent Merge gestione el proceso de la PR.

1. Utiliza el selector de agentes para elegir **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable no lo inicia por sí solo.

El proceso de Agent Merge comenzará. Hará lo siguiente:

- crear la solicitud de incorporación de cambios con un título y una descripción;
- si has iniciado la sesión desde una incidencia, incluir una referencia a ella en el cuerpo de la descripción;
- volver a aplicar la base o resolver posibles conflictos con la rama de destino;
- supervisar el proceso de CI para comprobar que se superen todas las comprobaciones;
- supervisar la PR por si otros desarrolladores o la revisión de código de Copilot aportan comentarios, y realizar cambios para responder a ellos;
- combinar automáticamente la PR cuando se haya completado todo correctamente, si autorizas esa acción.

Permitamos que Agent Merge combine la PR cuando todo se haya superado.

5. Revisa el diff de la PR y las evidencias de verificación antes de conceder permiso para combinarla.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que **Merge pull request** esté marcado.
8. Pide explícitamente al agente que combine la PR:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el proceso y resuelve los bloqueos que se indiquen. Antes de continuar, confirma que el estado de la PR sea **Merged**. Que se haya habilitado el permiso de combinación o que el agente esté ejecutándose no significa que la PR ya se haya combinado.

> [!IMPORTANT]
> Agent Merge no elude las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del desarrollo: la generación de código, las pruebas y la validación, y ahora también el proceso de la solicitud de incorporación de cambios. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- has inspeccionado todos los cambios de la función y las evidencias de verificación;
- has autorizado Agent Merge solo después de revisarlos y has confirmado que la PR se ha combinado.

A continuación, [utilizarás un canvas existente y crearás uno de clasificación][next-lesson] para explorar una forma más completa de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
