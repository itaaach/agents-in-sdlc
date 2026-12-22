---
title: "Lección 12 - Publica el sitio con GitHub Pages"
description: "Utiliza la aplicación GitHub Copilot para configurar un flujo de Pages, revisar su solicitud de cambios y verificar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Da al Space Quiz una dirección pública mediante GitHub Pages. Copilot puede preparar el flujo de trabajo y guiar el despliegue, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté publicado.

En esta lección:

- solicitarás a Copilot que configure un despliegue con GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de cambios antes de fusionarla;
- seguirás el despliegue y verificarás el sitio publicado.

## Escenario

El Space Quiz ya está en un repositorio de GitHub, pero las personas necesitan una forma sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hace disponible desde una URL pública sin añadir un servidor ni una dependencia de ejecución.

## Solicita a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de cambios puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta solicitud. Con **Approve all**, no debes esperar un aviso de confirmación adicional.

En la sesión de la aplicación Copilot para `space-quiz`, envía esta solicitud:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la solicitud de cambios

1. Confirma que el README se añada solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud, incluidos los pasos de compilación y despliegue, los desencadenadores y los permisos del flujo de trabajo.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada, no desde una solicitud de cambios no fusionada.
4. Solicita las correcciones necesarias y revisa el nuevo diff. Espera a que superen las comprobaciones requeridas antes de autorizar la fusión.

## Autoriza la fusión y el despliegue

> [!WARNING]
> La siguiente solicitud autoriza al agente a fusionar la solicitud revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de revisar los cambios y confirmar el repositorio y la solicitud.

Sustituye `<PR_NUMBER>` por el número de la solicitud revisada y envía esta segunda solicitud:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una solicitud fusionada de space-quiz; una ejecución correcta de GitHub Actions con los pasos Build website, Upload artifact y Deploy to Pages; y el Space Quiz publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verifica el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que el Space Quiz se carga.

Si el agente no puede activar Pages o fusionar la solicitud, sigue las instrucciones específicas que proporcione. No des la tarea por completada hasta que el despliegue termine y el sitio publicado se cargue.

## Resumen y próximos pasos

Tu Space Quiz ya está disponible como sitio publicado y has comprobado el despliegue en lugar de confiar únicamente en el informe del agente. Continúa con [la Lección 13: Revisión y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
