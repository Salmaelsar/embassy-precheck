# embassy-precheck

Monorepo con npm workspaces.

## Requisitos

- Node.js >= 20
- npm (workspaces)

## Comandos (raíz)

| Comando                         | Descripción                                                         |
| ------------------------------- | ------------------------------------------------------------------- |
| `npm install`                   | Instala y enlaza los workspaces                                     |
| `npm ls --workspaces --depth=0` | Lista los paquetes del monorepo                                     |
| `npm run dev`                   | Arranca web + api en paralelo (requiere scripts en workspaces)      |
| `npm run lint`                  | ESLint en todos los workspaces (requiere scripts en workspaces)     |
| `npm run typecheck`             | TypeScript en todos los workspaces (requiere scripts en workspaces) |
| `npm run format`                | Formatea con Prettier                                               |
| `npm run format:check`          | Comprueba formato con Prettier                                      |

## Estructura

```
embassy-precheck/
├── apps/
│   ├── api/          # @embassy-precheck/api
│   └── web/          # @embassy-precheck/web
├── packages/
│   └── shared/       # @embassy-precheck/shared
└── package.json
```
# embassy-precheck
