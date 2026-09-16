# Desarrollo

Esta página explica cómo preparar el entorno para trabajar en el código de `vtex-io-mcp`: clonar, instalar, compilar, probar el servidor con el MCP Inspector o por stdio, qué convenciones sigue el código y qué comprueba el CI. Si solo quieres usar el servidor, ve a [Instalación](Instalacion).

## Requisitos

| Requisito | Versión | De dónde sale |
|---|---|---|
| Node.js | 18 o superior | `engines.node` en [`package.json`](https://github.com/zeluizr/vtex-io-mcp/blob/main/package.json). El CI prueba 18, 20 y 22. |
| npm | la que trae Node | El CI instala con `npm ci`, así que el `package-lock.json` manda. |
| Git | cualquiera reciente | Para el flujo de ramas descrito en [Ramas y publicación](Ramas-y-publicacion). |

No hace falta la VTEX CLI ni una cuenta VTEX: el servidor no llama a ninguna API externa. Todo el conocimiento viaja dentro del paquete, en `data/`.

## Clonar e instalar

```bash
git clone https://github.com/zeluizr/vtex-io-mcp.git
cd vtex-io-mcp
git checkout dev
npm ci
npm run build
```

- Se trabaja sobre `dev`, no sobre `main`. El porqué está en [Ramas y publicación](Ramas-y-publicacion).
- `npm run build` genera `build/`, que está en `.gitignore`. Hay que volver a compilar después de cambiar cualquier archivo de `src/`.
- Los archivos de `data/` **no** se compilan: el servidor los lee en tiempo de ejecución desde la raíz del paquete. Cambiar un JSON o un `.md` no exige build, pero en general sí reiniciar el servidor, por las cachés en memoria. La excepción son los conceptos nuevos de `data/concepts/`, que aparecen sin reiniciar (ver [Añadir conocimiento](Anadir-conocimiento)).

## Scripts de npm

Estos son todos los scripts que declara `package.json`:

| Script | Comando | Para qué sirve |
|---|---|---|
| `build` | `tsc && chmod 755 build/index.js` | Compila `src/` a `build/` y marca el entry point como ejecutable, porque es el `bin` del paquete. |
| `lint` | `tsc --noEmit` | Comprueba tipos sin escribir archivos. Es lo que corre el CI antes del build. |
| `dev` | `tsc --watch` | Recompila al guardar. El servidor que esté corriendo no se recarga solo: hay que reiniciarlo. |
| `inspect` | `npx @modelcontextprotocol/inspector build/index.js` | Abre el MCP Inspector contra la build local. |
| `ingest:courses` | `tsx scripts/ingest-vtex-courses.ts` | **No funciona hoy:** la carpeta `scripts/` no existe en el repositorio. |
| `ingest:apps` | `tsx scripts/ingest-vtex-app-docs.ts` | **No funciona hoy**, por el mismo motivo. Ver [Hoja de ruta](Hoja-de-ruta). |

No hay scripts `test`, `format`, `prepare` ni `prepublishOnly`. En particular, `npm publish` no compila por su cuenta: el workflow de publicación ejecuta `npm run build` antes.

### Dependencias

| Tipo | Paquete | Rango en `package.json` |
|---|---|---|
| dependencies | `@modelcontextprotocol/sdk` | `^1.0.0` |
| dependencies | `zod` | `^3.22.4` |
| devDependencies | `typescript` | `^5.3.0` |
| devDependencies | `tsx` | `^4.0.0` |
| devDependencies | `@types/node` | `^20.0.0` |

Con el lockfile actual quedan instalados `@modelcontextprotocol/sdk` 1.27.1 y `zod` 3.25.76. Prettier **no** está entre las dependencias: si lo usas, va por `npx prettier` o por la extensión del editor.

## Configuración de TypeScript

[`tsconfig.json`](https://github.com/zeluizr/vtex-io-mcp/blob/main/tsconfig.json):

| Opción | Valor | Consecuencia práctica |
|---|---|---|
| `target` | `ES2022` | Permite `await` de nivel superior, que usa `src/index.ts`. |
| `module` / `moduleResolution` | `NodeNext` | Los imports relativos llevan la extensión `.js` aunque el archivo fuente sea `.ts` (por ejemplo, `import { registerTools } from './tools/index.js'`). |
| `rootDir` / `outDir` | `src` / `build` | `build/` replica la estructura de `src/`. |
| `strict` | `true` | |
| `esModuleInterop`, `skipLibCheck` | `true` | |
| `declaration`, `declarationMap`, `sourceMap` | `true` | La build incluye `.d.ts` y mapas. |
| `include` | `src/**/*` | Nada fuera de `src/` se compila. |

El paquete es `"type": "module"`, así que todo es ESM. No uses `require`.

## Probar el servidor

### Con el MCP Inspector

```bash
npm run build
npm run inspect
```

El Inspector abre una interfaz web donde puedes listar las herramientas (`tools/list`), llamarlas con argumentos, leer resources y ver la respuesta JSON-RPC completa. Es la forma más rápida de comprobar:

- que una herramienta nueva aparece en la lista y con la descripción correcta;
- que el esquema zod rechaza entradas inválidas (la respuesta llega con `isError: true` y el texto `MCP error -32602: Input validation error: ...`);
- que el texto devuelto se lee bien.

Más detalles de diagnóstico en [Solución de problemas](Solucion-de-problemas).

### Por stdio, sin Inspector

El transporte es stdio: el servidor lee mensajes JSON-RPC por la entrada estándar, uno por línea, y responde por la salida estándar. Eso permite probarlo con un script de Node sin ninguna dependencia. Este es el que se usó para verificar los ejemplos de esta wiki:

```js
// rpc.mjs — ejecutar con: node rpc.mjs (desde la raíz del repo, después de npm run build)
import { spawn } from 'child_process'

const p = spawn('node', ['build/index.js'])
let buf = ''
p.stdout.on('data', (d) => {
  buf += d
  let i
  while ((i = buf.indexOf('\n')) >= 0) {
    console.log(buf.slice(0, i))
    buf = buf.slice(i + 1)
  }
})
const send = (m) => p.stdin.write(JSON.stringify(m) + '\n')

send({
  jsonrpc: '2.0',
  id: 1,
  method: 'initialize',
  params: { protocolVersion: '2025-06-18', capabilities: {}, clientInfo: { name: 'test', version: '1' } },
})
send({ jsonrpc: '2.0', method: 'notifications/initialized' })
send({ jsonrpc: '2.0', id: 2, method: 'tools/list' })
send({
  jsonrpc: '2.0',
  id: 3,
  method: 'tools/call',
  params: { name: 'lookup-block-props', arguments: { blockName: 'info-card' } },
})
setTimeout(() => p.kill(), 1500)
```

La respuesta a `initialize` tiene esta forma:

```json
{
  "protocolVersion": "2025-06-18",
  "capabilities": {
    "tools": { "listChanged": true },
    "resources": { "listChanged": true }
  },
  "serverInfo": { "name": "vtex-io-mcp", "version": "<versión de package.json>" }
}
```

`serverInfo.version` se lee de `package.json` **al arrancar** (ver `src/server.ts`). Si tienes un cambio de versión sin commit, el servidor local reporta esa versión, no la publicada.

No hay capability `prompts`: una llamada a `prompts/list` responde `-32601 Method not found`.

> No escribas nada por `console.log` dentro del servidor. En stdio, la salida estándar es el canal del protocolo: cualquier texto extra rompe el JSON-RPC del cliente. Si necesitas depurar, usa `console.error`, que va a la salida de error.

### Con un cliente real

Para probar la build local en Claude Code, Claude Desktop, Cursor u otro cliente, apunta el comando a `node` con la ruta absoluta a `build/index.js` en lugar de `npx -y vtex-io-mcp`. La configuración de cada cliente está en [Instalación](Instalacion).

## Estructura del código

```text
src/
├── index.ts            # entry point: createServer() + StdioServerTransport
├── server.ts           # McpServer, versión desde package.json, registerTools y registerResources
├── tools/
│   ├── index.ts        # registra las 9 herramientas con server.tool(...)
│   └── <herramienta>.ts  # esquema zod + handler
├── resources/
│   ├── index.ts        # registra cursos y conceptos
│   ├── courses.ts      # vtex://courses y vtex://courses/{id}
│   └── concepts.ts     # vtex://concepts y vtex://concepts/{conceptId}
└── knowledge/
    ├── index.ts        # reexporta loader y search
    ├── loader.ts       # lectura de data/ con caché en memoria
    └── search.ts       # findBlock, findBuilder, listAvailableBlocks, listAvailableBuilders
data/
├── blocks/  builders/  concepts/  courses/
```

El recorrido completo, con el porqué de cada capa, está en [Arquitectura](Arquitectura).

## Convenciones

### Estilo de código

[`.prettierrc`](https://github.com/zeluizr/vtex-io-mcp/blob/main/.prettierrc):

| Opción | Valor |
|---|---|
| `semi` | `false` (sin punto y coma) |
| `singleQuote` | `true` (comillas simples) |
| `trailingComma` | `es5` |
| `printWidth` | `100` |
| `tabWidth` | `2` |

El código TypeScript de `src/` está escrito así: 2 espacios, sin punto y coma, comillas simples.

Hay una contradicción que conviene conocer: [`.editorconfig`](https://github.com/zeluizr/vtex-io-mcp/blob/main/.editorconfig) declara `indent_style = tab` para todos los archivos, y `package.json` está indentado con tabs. Para `.ts`, sigue a Prettier (espacios). Para archivos existentes, respeta la indentación que ya tienen, así el diff solo muestra lo que cambiaste.

Otros detalles de `.editorconfig`: finales de línea `lf`, `utf-8`, se recortan espacios al final de línea, y solo los `.md` terminan con salto de línea final.

El CI **no** ejecuta Prettier: nadie va a rechazar tu PR por formato de forma automática, así que es responsabilidad de quien escribe.

### Markdown

[`.markdownlint.json`](https://github.com/zeluizr/vtex-io-mcp/blob/main/.markdownlint.json) desactiva tres reglas: `MD033` (HTML en línea), `MD041` (primera línea como encabezado) y `MD051` (fragmentos de enlace). No hay linter de Markdown en el CI.

### Mensajes de commit

Se usa [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/): `tipo(ámbito opcional): descripción`. Ejemplos reales del historial:

```text
chore(release): v0.1.5 — badges en shields.io en la página de npm
docs: estandariza README, LICENSE (MIT) y CHANGELOG (español)
fix: restore npm package name, bump to 0.1.1, add homepage and repository
ci: add CI workflow for lint and build on Node 18/20/22
```

Tipos usados en el repositorio: `feat`, `fix`, `docs`, `chore`, `ci`. El historial mezcla idiomas en la descripción (español, portugués e inglés); el tipo siempre va en inglés.

### Reglas de diseño

- **El conocimiento es de solo lectura en tiempo de ejecución.** Ninguna herramienta escribe en disco ni descarga nada. Las herramientas de scaffolding devuelven el código como texto y es el cliente (o la persona) quien crea los archivos.
- **Cada herramienta devuelve un único bloque de texto**, en general Markdown: `{ content: [{ type: 'text', text }] }`. No se usa `structuredContent`.
- **Los "no encontrado" no son errores de protocolo.** Los handlers devuelven texto normal con una lista de alternativas, para que el modelo pueda corregirse en la siguiente llamada. Los resultados con `isError: true` solo los produce el SDK: cuando falla la validación zod, cuando se llama a una herramienta que no existe o cuando el handler lanza una excepción (por ejemplo, un JSON de `data/blocks/` mal formado).
- **Las descripciones de herramientas y parámetros están en inglés**, porque las lee el modelo, y deben dar ejemplos de valores que **existen** en `data/`.

## CI

[`.github/workflows/ci.yml`](https://github.com/zeluizr/vtex-io-mcp/blob/main/.github/workflows/ci.yml):

| Aspecto | Valor |
|---|---|
| Disparadores | `push` y `pull_request` a `main`, `qa` y `dev` |
| Job | `Lint & Build`, en `ubuntu-latest` |
| Matriz | Node 18, 20 y 22 |
| Pasos | `actions/checkout@v4`, `actions/setup-node@v4` con caché de npm, `npm ci`, `npm run lint`, `npm run build` |

Lo que el CI **no** hace: no corre tests (no existen), no verifica formato, no arranca el servidor ni llama a ninguna herramienta. Un PR verde garantiza que el código compila en las tres versiones de Node, no que las herramientas respondan bien. Por eso conviene probar en el Inspector antes de abrir el PR.

Para reproducir el CI en local:

```bash
npm ci
npm run lint
npm run build
```

## Antes de abrir un PR

1. La rama sale de `dev` y el PR va contra `dev` (ver [Ramas y publicación](Ramas-y-publicacion)).
2. `npm run lint` y `npm run build` pasan.
3. Probaste en el Inspector cada herramienta o resource que tocaste, con un caso normal y uno inválido.
4. Si cambiaste comportamiento visible, añade una línea en la sección `[No publicado]` de [`CHANGELOG.md`](https://github.com/zeluizr/vtex-io-mcp/blob/main/CHANGELOG.md).
5. Si añadiste una herramienta o conocimiento, actualiza el README y las páginas de esta wiki que correspondan ([Herramientas](Herramientas), [Base de conocimiento](Base-de-conocimiento)).

## Siguientes pasos

- [Añadir una herramienta](Anadir-una-herramienta)
- [Añadir conocimiento](Anadir-conocimiento)
- [Ramas y publicación](Ramas-y-publicacion)
