# AGENTS.md — 04-multiplication

CLI de tablas de multiplicar con argumentos y escritura a archivo.

## Stack

- TypeScript 5.8.3
- Jest 29.7.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm test` | `jest` |
| `pnpm run test:watch` | `jest --watchAll` |
| `pnpm run test:coverage` | `jest --coverage` |
| `pnpm run dev` | `ts-node src/app.ts -b 7 -s` |
| `pnpm run dev:nodemon` | `nodemon -b 7` |
| `pnpm run build` | `rimraf ./dist && tsc` |
| `pnpm start` | `npm run build && node dist/app.js` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/config/plugins/` | Parseo de argumentos (yargs) |
| `src/domain/use-cases/` | Crear tabla, guardar archivo |
| `src/presentation/` | `ServerApp` orquesta |

## Arquitectura

- Arquitectura limpia: presentation → use-cases; config aislada.

## Convenciones

- Un caso de uso por clase, inyectable y testeado.

## Precauciones

- Flags: `-b` base, `-l` límite, `-s` mostrar, `-n` nombre, `-d` destino.

Más detalle en [README.md](./README.md).
