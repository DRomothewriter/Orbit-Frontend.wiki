# Contributing and Local Workflow

Guía práctica para trabajar diariamente en `Orbit-Frontend`, ejecutar pruebas y validar los gates antes de abrir un PR.

---

## Estrategia de Ramas

El desarrollo fluye siempre de ramas de trabajo hacia `dev`, y de `dev` hacia `main`.

```mermaid
gitGraph
    commit id: "v1.0.1"
    branch dev
    checkout dev
    branch feature/chat-ui
    checkout feature/chat-ui
    commit id: "feat: chat component"
    checkout dev
    merge feature/chat-ui id: "PR -> dev (ci-dev.yml)"
    checkout main
    merge dev id: "PR dev -> main (security-main.yml)" tag: "v1.0.2"
```

- **Prefijos permitidos:** `feature/*`, `fix/*`, `bug/*`, `docs/*`, `chore/*`, `refactor/*`, `test/*`, `dependabot/*`.
- **Bloqueos:** `ci-dev.yml` rechaza PRs directos `main -> dev`; `security-main.yml` rechaza PRs hacia `main` que no vengan de `dev`.
- **Convención de commits:** `#### <Tipo>: <descripción concisa>` (ej. `0008 Perf: mitigate memory leak in SocketService with socket.off teardown`).

---

## Setup Local Rápido

### Prerrequisitos
- Node.js `22+` y `npm`.
- `Orbit-Backend` corriendo localmente en `http://localhost:3000`.
- Chrome o Brave instalado para pruebas Karma headless.

### Entornos (`src/environments/`)
| Archivo | Cuándo se usa | `apiUrl` |
|---|---|---|
| `environment.development.ts` | `npm start` (`ng serve`, usa `fileReplacements`) | `http://localhost:3000/` |
| `environment.ts` | `npm run build` (producción + SRI) | `https://api.orbit.diego-romo-dev.com/` |

### Arranque Local
```bash
# 1. Instalar dependencias exactas
npm ci

# 2. Levantar servidor de desarrollo en http://localhost:4200
npm start
```

---

## Checklist Obligatorio Antes de Abrir un PR

Comandos verificados contra `package.json` y `.github/workflows/`:

| Comando | Qué valida | Cuándo correrlo |
|---|---|---|
| `npm run lint:security` | ESLint de seguridad en `src/**/*.ts` y `src/**/*.html` | Antes de cada PR a `dev` |
| `npm run build` | Compilación de producción + presupuestos (`1MB` / `8kB`) + SRI | Antes de cada PR a `dev` |
| `npm run test:unit` | Karma/Jasmine headless + generación de `coverage/lcov.info` | Antes de cada PR / promoción a `main` |
| `node --test tests/*.test.js` | Tests de contrato de workflows, rulesets y seguridad | Al modificar `.github/`, `angular.json` o configs |
| `npm run audit:ci` | `npm audit --omit=dev --audit-level=high` | Al agregar o actualizar paquetes npm |
| `npm run cypress:run` | Suite E2E en `cypress/e2e/**/*.cy.ts` (requiere `localhost:4200`) | Al modificar flujos de auth o navegación |

> [!TIP]
> En macOS sin Google Chrome instalado, antepone `CHROME_BIN` al ejecutar Karma:
> ```bash
> CHROME_BIN="/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" npm run test:unit
> ```
