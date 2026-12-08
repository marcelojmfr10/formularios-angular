# AGENTS.md — 06-reactive-forms-app

Formularios reactivos: básicos, dinámicos, switches, registro y selects dependientes de países.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- RxJS 7.8.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/reactive/` | basic, dynamic, switches + `reactive.routes.ts` |
| `src/app/auth/` | Página de registro |
| `src/app/country/` | Selects en cascada (REST Countries) |
| `src/app/utils/form-utils.ts` | Helpers de validación y mensajes |
| `src/app/shared/` | side-menu |

## Arquitectura

- Cada feature expone su archivo de rutas, cargado lazy.
- Validaciones y mensajes de error centralizados en `FormUtils`.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.
- Validador nuevo → `utils/form-utils.ts`.

Más detalle en [README.md](./README.md).
