# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Arcade Vault** — plataforma para jugar online y competir por la mayor cantidad de puntos.

El proyecto se desarrolla con **Spec-Driven Design**: las features se especifican con el skill `/spec` y se implementan con `/spec-impl` (de [Klerith/fernando-skills](https://github.com/Klerith/fernando-skills)). Cuando se pida una nueva funcionalidad, el flujo esperado es escribir primero la especificación y luego implementarla contra esa spec, en lugar de codear directamente.

Actualmente el repo es el scaffold inicial de `create-next-app`; `app/page.tsx` y `app/layout.tsx` todavía tienen el contenido de la plantilla.

## Commands

```bash
npm run dev     # servidor de desarrollo (Next.js + Turbopack)
npm run build   # build de producción
npm run start   # servir el build de producción
npm run lint    # ESLint (eslint-config-next: core-web-vitals + typescript)
```

No hay framework de tests configurado todavía.

## Architecture

- **Next.js 16 (App Router)** con **React 19** y **TypeScript** en modo `strict`. Todo el código de la app vive bajo `app/`.
- **Tailwind CSS 4** vía Turbopack. No hay `tailwind.config`; la configuración del tema se hace en CSS dentro de `app/globals.css` usando `@import "tailwindcss"` y el bloque `@theme inline`. Las variables de color/fuente (`--background`, `--foreground`, `--font-sans`, `--font-mono`) se definen ahí y el dark mode se maneja con `prefers-color-scheme`.
- **Alias de imports:** `@/*` apunta a la raíz del proyecto (ver `tsconfig.json`).
- **next.config.ts** activa features modernas de Next 16 que conviene tener presentes: `cacheComponents`, `partialPrefetching` y `experimental.agentFeedback`. Son opt-ins que afectan el comportamiento de caché/prefetch de los componentes.

## Working conventions

Las reglas globales del usuario (en `~/.claude/CLAUDE.md`) son **obligatorias y prioritarias**: analizar primero, presentar un plan y alternativas, y **esperar aprobación explícita** antes de modificar código, instalar dependencias o ejecutar comandos de git (`add`/`commit`/`push`). Sugerir los comandos para que el usuario los ejecute, no ejecutarlos automáticamente.
