# 06-reactive-forms-app

Formularios reactivos: básicos, dinámicos, switches, registro y selects dependientes de países.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- RxJS 7.8.0

## Arquitectura

- Cada feature expone su archivo de rutas, cargado lazy.
- Validaciones y mensajes de error centralizados en `FormUtils`.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/app/reactive/` | basic, dynamic, switches + `reactive.routes.ts` |
| `src/app/auth/` | Página de registro |
| `src/app/country/` | Selects en cascada (REST Countries) |
| `src/app/utils/form-utils.ts` | Helpers de validación y mensajes |
| `src/app/shared/` | side-menu |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |
