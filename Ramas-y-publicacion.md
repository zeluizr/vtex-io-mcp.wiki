# Ramas y publicación

Esta página describe cómo viaja un cambio desde una rama de trabajo hasta el paquete publicado en npm: el flujo de ramas `dev` → `qa` → `main`, lo que comprueba el CI en cada paso, cómo se publica una versión con un tag `v*` y el workflow `publish.yml`, y cómo se mantiene el `CHANGELOG.md`.

## Resumen

```text
rama de trabajo ──PR──> dev ──PR──> qa ──(probado)──PR──> main ──tag v*──> npm + GitHub Release
```

| Rama | Para qué sirve | Quién recibe PRs de quién |
|---|---|---|
| rama de trabajo (`feat/...`, `fix/...`, `docs/...`, `chore/...`) | Un cambio concreto | Nace de `dev` |
| `dev` | Integración de todo lo terminado | Recibe PRs de las ramas de trabajo |
| `qa` | Lo que se está probando antes de salir | Recibe **solo** la promoción de `dev` |
| `main` | Lo aprobado; de aquí salen las versiones | Recibe **solo** la promoción de `qa` |

## Reglas

- **El trabajo nace en una rama salida de `dev`, y el PR va contra `dev`.** Nunca commits directos en `main`, y nunca un PR de una rama de trabajo contra `qa` o `main`.
- **La promoción es un merge de la rama completa.** `dev` → `qa` y `qa` → `main` se hacen con un PR cuya rama de origen es la rama entera (`dev` o `qa`), no con cherry-pick de commits sueltos. Así `qa` contiene exactamente lo que se integró en `dev`, y `main` exactamente lo que se probó en `qa`: no hay forma de que llegue a `main` algo que no pasó por `qa`.
- **Se para en `qa`.** Lo que llega a `qa` se prueba antes de promoverlo a `main`. Quien promueve deja escrito qué hay que probar (qué herramienta, con qué argumentos, qué resource).
- **CI verde antes de promover.** El check `Lint & Build` tiene que estar verde en el PR.
- **Nada de publicar sin la aprobación del responsable del repositorio.** Crear un tag `v*` publica en npm de inmediato (ver abajo).

### Por qué este flujo

Los clientes arrancan el paquete con `npx -y vtex-io-mcp`, que resuelve a la última versión publicada cuando no tiene una en caché. Un error que llegue a npm llega a todas las personas que lo usan la próxima vez que su cliente arranque el servidor. La parada en `qa` existe para probar el servidor compilado de verdad (con el Inspector o con un cliente) antes de que el código pueda convertirse en una versión, porque el CI solo garantiza que compila (ver [CI](#ci)).

### Cómo se ve en el historial

Cada promoción es un PR de tipo `chore` cuya rama de origen es `dev` o `qa` completa y cuyo título resume lo que se promueve. Por ejemplo, los PRs #12 (`dev` → `qa`) y #13 (`qa` → `main`) llevaron a `main` el cambio del PR #11 (`chore/pos-0.1.6` → `dev`).

Como cada promoción crea su propio commit de merge, `qa` y `main` tienen commits que `dev` no tiene aunque el contenido sea idéntico. Es normal. Para comprobar que dos ramas tienen el mismo contenido, compara árboles, no hashes:

```bash
git fetch origin
git diff --stat origin/dev origin/qa    # vacío = mismo contenido
git diff --stat origin/qa origin/main
```

Hoy no hay nada que deba diferir a propósito entre `dev`, `qa` y `main` (ni configuración por entorno ni nombres de paquete distintos), así que antes de promover el diff debería mostrar solo los cambios que se están promoviendo.

## Paso a paso de un cambio

```bash
# 1. Rama de trabajo desde dev actualizado
git fetch origin
git checkout -b fix/descripcion-corta origin/dev

# 2. Cambios, lint y build
npm run lint
npm run build

# 3. Commit con Conventional Commits
git commit -m "fix: descripción corta"
git push -u origin fix/descripcion-corta

# 4. PR contra dev
gh pr create --base dev
```

Después de mergear en `dev`:

```bash
# 5. Promover dev a qa (merge de la rama completa)
gh pr create --base qa --head dev --title "chore: promueve dev a qa (resumen de los cambios)"
```

Después de probar lo que hay en `qa`:

```bash
# 6. Promover qa a main
gh pr create --base main --head qa --title "chore: promueve qa a main (resumen de los cambios)"
```

Las convenciones de commit y la preparación del entorno están en [Desarrollo](Desarrollo).

## CI

[`.github/workflows/ci.yml`](https://github.com/zeluizr/vtex-io-mcp/blob/main/.github/workflows/ci.yml) corre en `push` y en `pull_request` hacia `main`, `qa` y `dev`.

| Paso | Comando | Node |
|---|---|---|
| Checkout | `actions/checkout@v4` | |
| Setup | `actions/setup-node@v4` con `cache: npm` | 18, 20 y 22 (matriz) |
| Instalar | `npm ci` | |
| Lint | `npm run lint` (`tsc --noEmit`) | |
| Build | `npm run build` (`tsc && chmod 755 build/index.js`) | |

Lo que el CI no cubre: tests (no hay), formato con Prettier, arrancar el servidor o llamar a herramientas. Esas comprobaciones son manuales y se hacen en `qa` antes de promover.

## Publicación en npm

### Cómo se dispara

[`.github/workflows/publish.yml`](https://github.com/zeluizr/vtex-io-mcp/blob/main/.github/workflows/publish.yml) se ejecuta con **cualquier push de un tag que empiece por `v`**. No mira la rama: el tag publica el commit al que apunta.

| Paso | Qué hace |
|---|---|
| `actions/checkout@v4` | Descarga el commit del tag. |
| `actions/setup-node@v4` | Node 22, con `registry-url: https://registry.npmjs.org`. |
| `npm ci` | Instala dependencias desde el lockfile. |
| `npm run build` | Compila `build/`. |
| `npm publish --provenance --access public` | Publica en npm con _provenance_, autenticado con el secreto `NPM_TOKEN`. |
| `gh release create <tag> --title <tag> --generate-notes` | Crea el GitHub Release con notas generadas a partir de los PRs. |

Permisos del job: `contents: write` (para crear el Release) e `id-token: write` (para la _provenance_).

Qué se publica lo decide `files` en `package.json`: `build` y `data`, más los archivos que npm incluye siempre (`package.json`, `README.md`, `LICENSE`). Medido en local con `npm pack --dry-run` (con `build/` compilado), el paquete tiene 485 archivos, 490.3 kB comprimido y 1.7 MB descomprimido.

### Lo que el workflow no comprueba

- **No compara el tag con la versión de `package.json`.** npm publica la versión que diga `package.json`, no la del tag. Un tag `v0.2.0` sobre un commit con `"version": "0.1.7"` intenta publicar la 0.1.7.
- **No comprueba la rama.** Un tag sobre un commit de `dev` publicaría código que no pasó por `qa`.
- **No corre `lint`**, solo `build`.

Por eso los pasos de abajo verifican a mano la versión y la rama antes de crear el tag.

### Paso a paso de una versión

1. **En una rama de trabajo desde `dev`**, sube la versión en `package.json` siguiendo [Versionado Semántico](https://semver.org/lang/es/):
   - `patch` (0.1.x): correcciones y documentación.
   - `minor` (0.x.0): herramientas, resources o conocimiento nuevos.
   - En la serie 0.x, un cambio incompatible (renombrar una herramienta o un parámetro) también sube `minor`, y hay que avisarlo en el CHANGELOG.
2. **En la misma rama, actualiza `CHANGELOG.md`**: renombra `## [No publicado]` a `## [x.y.z] - AAAA-MM-DD` y abre una sección `## [No publicado]` vacía encima.
3. **PR contra `dev`**, promoción a `qa`, prueba y promoción a `main`, como cualquier cambio.
4. **Crea el tag sobre `main`** y comprueba antes que la versión coincide:

   ```bash
   git fetch origin
   git checkout main
   git pull --ff-only
   node -p "require('./package.json').version"   # debe ser x.y.z
   git tag vx.y.z
   git push origin vx.y.z
   ```

5. **Sigue el workflow** en la pestaña Actions y comprueba el resultado:

   ```bash
   npm view vtex-io-mcp dist-tags
   npx -y vtex-io-mcp@x.y.z   # debe arrancar y quedar esperando por stdio (Ctrl+C para salir)
   ```

Si `npm publish` falla porque la versión ya existe en npm, no se puede reutilizar: npm no permite volver a publicar un número de versión. Sube la versión y repite.

### La versión que reporta el servidor

`src/server.ts` lee `version` de `package.json` al arrancar y la envía en `serverInfo.version` al responder `initialize`. No hay que actualizar la versión en ningún otro archivo. Un efecto secundario: al probar en local con un `package.json` modificado sin commit, el servidor reporta esa versión, no la publicada.

## CHANGELOG

[`CHANGELOG.md`](https://github.com/zeluizr/vtex-io-mcp/blob/main/CHANGELOG.md) está en español y sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/).

- Arriba hay siempre una sección `## [No publicado]` donde se acumulan los cambios mergeados en `dev`.
- Cada versión es `## [x.y.z] - AAAA-MM-DD`.
- Dentro, subsecciones `### Añadido`, `### Modificado`, `### Corregido` (y, cuando toque, `### Eliminado`).
- Cada entrada describe el efecto para quien usa el paquete, no el detalle del commit.

Extracto real de la sección `[No publicado]` en el momento de escribir esta página:

```markdown
## [No publicado]

### Corregido
- El servidor MCP informa la versión del `package.json` en lugar de `0.1.0` fijo.

### Modificado
- El CI corre también en los _pull requests_ y _pushes_ a `dev` y `qa`.
```

Añade la entrada en el mismo PR que hace el cambio: así la promoción a `qa` y a `main` lleva el CHANGELOG al día sin trabajo extra.

## Estado actual

Verificado el 16/09/2026 con `git ls-remote --tags origin`, `npm view vtex-io-mcp time` y el `CHANGELOG.md` de `main`. Hay desajustes entre las tres fuentes que conviene conocer antes de la próxima versión:

| Versión | En npm | Tag en GitHub | En `CHANGELOG.md` |
|---|---|---|---|
| 0.1.0 | sí (14/03/2026) | no | no |
| 0.1.1 | sí (15/03/2026) | `v0.1.1` | no |
| 0.1.2 | sí (15/03/2026) | `v0.1.2` | sí, con fecha 2026-06-04 |
| 0.1.3 | no | no | no |
| 0.1.4 | sí (19/06/2026) | `v0.1.4` | sí |
| 0.1.5 | sí (20/06/2026, UTC) | `v0.1.5` | sí, con fecha 2026-06-19 |
| 0.1.6 | sí (16/09/2026) | **no** | sí |
| 0.1.7 | sí (16/09/2026), es `latest` | **no** | **no** |

- Las versiones 0.1.6 y 0.1.7 están en npm pero no tienen tag, así que no salieron del workflow `publish.yml`, que solo se dispara con tags. Tampoco tienen GitHub Release.
- La 0.1.7 no tiene entrada en el CHANGELOG, y en `main` `package.json` sigue diciendo `0.1.6`.
- La próxima versión debería partir de la 0.1.8 o superior, porque 0.1.7 ya existe en npm y no se puede reutilizar.

Ver también la [Hoja de ruta](Hoja-de-ruta).
