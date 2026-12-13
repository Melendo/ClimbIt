# AGENTS.md — Guía de flujo de trabajo del repositorio ClimbIt

Este documento define las reglas y el flujo de trabajo obligatorio que deben seguir los agentes y desarrolladores al contribuir en este repositorio.

---

## 1. Modelo de ramas

- **`main`**: rama de producción. Solo recibe cambios mediante Pull Request desde `develop`.
- **`develop`**: rama de integración y desarrollo. Todas las ramas de trabajo deben salir de `develop` actualizada.
- **Ramas de trabajo**: siempre creadas a partir de `develop` siguiendo el prefijo acorde al tipo de cambio:
  - `feat/<nombre>` — nuevas funcionalidades
  - `fix/<nombre>` — corrección de errores
  - `refactor/<nombre>` — refactorizaciones sin cambio funcional
  - `docs/<nombre>` — documentación
  - `chore/<nombre>` — tareas de mantenimiento / CI

> **Importante:** Nunca hagas `push` directo a `develop` ni a `main`. Todos los cambios deben entrar mediante Pull Request.

---

## 2. Conventional Commits y versionado semántico

Todos los commits y los títulos de las Pull Requests a `develop` **deben seguir el estándar [Conventional Commits](https://www.conventionalcommits.org/)**:

```text
<tipo>(<ámbito opcional>): <descripción breve>
```

Tipos principales y su efecto en `semantic-release`:
- `fix:` → incrementa versión **patch** (`1.1.0` → `1.1.1`)
- `feat:` → incrementa versión **minor** (`1.1.0` → `1.2.0`)
- `feat!:` / `fix!:` o pie `BREAKING CHANGE:` → incrementa versión **major** (`1.1.0` → `2.0.0`)
- `refactor:`, `chore:`, `docs:`, `test:`, `ci:`, `style:` → no generan nueva versión por sí solos (salvo que incluyan breaking change)

> **No edites manualmente** `CHANGELOG.md` ni el campo `version` de `package.json` / `package-lock.json`. Estos archivos los actualiza automáticamente `semantic-release`.

---

## 3. Flujo de desarrollo: PR hacia `develop`

1. Asegúrate de partir de `develop` actualizado (`git checkout develop && git pull`).
2. Crea tu rama de trabajo (`feat/...`, `fix/...`, `refactor/...`, etc.).
3. Implementa los cambios y verifica localmente el linter y los tests antes de subir:
   - `npm run lint`
   - `npm run test:coverage` (requiere PostgreSQL disponible en `DATABASE_URL`)
4. Haz commits siguiendo **Conventional Commits** y sube la rama.
5. Abre una Pull Request hacia **`develop`** con un **título en formato Conventional Commits**.

### Requisitos obligatorios en PRs a `develop`
- **Tests y linter en verde:** workflow `ClimbIt-Test` (check `Run Linters & Jest Tests`).
- **Título válido con Conventional Commits:** workflow `Validate PR Title` (check `Conventional Commits PR Title`).
- **Estrategia de merge:** siempre **Squash and merge** (el título de la PR pasa a ser el commit resultante en `develop`).

### Qué ocurre automáticamente al mergear en `develop`
El workflow `ClimbIt-SemanticRelease&GitOps` se dispara en `push` a `develop` y:
1. Ejecuta `semantic-release` en modo prerelease (`X.Y.Z-dev.N`), actualizando `CHANGELOG.md`, `package.json`, `package-lock.json` y creando el commit `chore(release): ...`.
2. Construye y publica las imágenes de desarrollo en GHCR:
   - `ghcr.io/melendo/climbit-backend:<version>`
   - `ghcr.io/melendo/climbit-frontend:<version>`
3. Actualiza `charts/climbit/values-dev.yaml` en el repositorio `Melendo/ClimbIt-GitOps`.

---

## 4. Flujo de publicación: PR de `develop` hacia `main`

Para promover cambios a producción:

1. Abre una Pull Request desde **`develop`** hacia **`main`**.

### Requisitos obligatorios en PRs a `main`
- **Rama origen obligatoria:** la PR **siempre debe provenir de `develop`** — validado por el workflow `Enforce Develop to Main` (check `Require PR from develop`).
- **Tests y linter en verde:** workflow `ClimbIt-Test` (check `Run Linters & Jest Tests`).
- **Estrategia de merge:** siempre **Create a merge commit** (nunca squash, para preservar el historial de Conventional Commits que `semantic-release` analiza al calcular la versión estable).

### Qué ocurre automáticamente al mergear en `main`
El workflow `ClimbIt-SemanticRelease&GitOps` se dispara en `push` a `main` y:
1. Ejecuta `semantic-release`, calcula la versión estable (`X.Y.Z`), actualiza `CHANGELOG.md`, `package.json`, `package-lock.json` y crea el tag y GitHub Release.
2. Construye y publica las imágenes de producción en GHCR:
   - `ghcr.io/melendo/climbit-backend:<version>`
   - `ghcr.io/melendo/climbit-frontend:<version>`
3. Actualiza `charts/climbit/values-prod.yaml` en el repositorio `Melendo/ClimbIt-GitOps`.
4. Realiza un **back-merge automático de `main` hacia `develop`** para mantener `CHANGELOG.md`, `package.json` y `package-lock.json` sincronizados y evitar conflictos en futuras PRs `develop` → `main`.

---

## 5. Resumen de pipelines (`.github/workflows/`)

| Workflow | Archivo | Disparador | Responsabilidad |
| :--- | :--- | :--- | :--- |
| `ClimbIt-Test` | `ClimbIt-Test.yml` | `pull_request` y `push` (`develop`, `main`) | ESLint, migraciones y tests Jest con cobertura sobre PostgreSQL |
| `ClimbIt-SemanticRelease&GitOps` | `ClimbIt-SemanticRelease-GitOps.yml` | `push` (`develop`, `main`) | `semantic-release`, publicación de imágenes en GHCR y actualización de `ClimbIt-GitOps` |
| `Validate PR Title` | `pr-title.yml` | `pull_request` (`develop`) | Valida que el título de la PR siga Conventional Commits |
| `Enforce Develop to Main` | `enforce-develop-to-main.yml` | `pull_request` (`main`) | Garantiza que toda PR a `main` provenga exclusivamente de `develop` |
