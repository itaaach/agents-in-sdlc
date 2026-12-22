---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las instrucciones personalizadas proporcionan a Copilot el contexto y los estándares del proyecto.

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards** y **Repository Structure**.
3. Abre los archivos de `.github/instructions` y observa cómo se aplica cada uno mediante `applyTo`.

## Añade un estándar

Añade debajo de los estándares existentes una regla que exija comentarios TSDoc y bloques de descripción al inicio de los archivos.

> [!CAUTION]
> El código generado puede variar. El objetivo es observar cómo cambia el comportamiento después de actualizar las instrucciones.
