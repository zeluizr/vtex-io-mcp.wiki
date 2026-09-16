# Arquitectura

Esta página explica cómo está construido `vtex-io-mcp` por dentro: desde el arranque del proceso hasta la lectura de un archivo de `data/`, pasando por el registro de herramientas y resources y el empaquetado npm. Está pensada para quien va a modificar el código o quiere entender por qué el servidor responde como responde.

## Vista general

```
cliente MCP (Claude Code, Cursor, ...)
        │  JSON-RPC por stdin/stdout
        ▼
build/index.js ── StdioServerTransport
        │
        ▼
build/server.js ── McpServer { name: 'vtex-io-mcp', version: <package.json> }
        │
        ├── registerTools(server)      ── src/tools/*.ts       (9 herramientas)
        └── registerResources(server)  ── src/resources/*.ts   (cursos y conceptos)
                         │
                         ▼
                 src/knowledge/  (loader + search)
                         │
                         ▼
                      data/  (JSON y Markdown leídos en tiempo de ejecución)
```

El diseño tiene tres capas bien separadas:

1. **Protocolo:** el SDK oficial `@modelcontextprotocol/sdk` resuelve JSON-RPC, validación de entrada y capabilities.
2. **Herramientas y resources:** funciones puras que reciben argumentos ya validados y devuelven texto.
3. **Conocimiento:** una capa pequeña que lee `data/` y guarda en memoria lo que ya leyó.

No hay base de datos, red ni estado persistente. Todo el estado es la caché en memoria del proceso.

## Estructura de `src/`

```
src/
├── index.ts               # entry point con shebang
├── server.ts              # crea el McpServer y registra todo
├── tools/
│   ├── index.ts           # registerTools: nombre, descripción, schema y handler de las 9 herramientas
│   ├── lookup-block-props.ts
│   ├── add-block.ts
│   ├── scaffold-vtex-app.ts
│   ├── scaffold-node-service.ts
│   ├── scaffold-graphql.ts
│   ├── search-courses.ts
│   ├── explain-concept.ts
│   ├── search-concepts.ts
│   └── lookup-vtex-api.ts
├── resources/
│   ├── index.ts           # registerResources
│   ├── courses.ts         # vtex://courses y vtex://courses/{id}
│   └── concepts.ts        # vtex://concepts y vtex://concepts/{conceptId}
└── knowledge/
    ├── index.ts           # reexporta loader y search
    ├── loader.ts          # lectura de data/ y caché
    └── search.ts          # findBlock, findBuilder, listAvailableBlocks, listAvailableBuilders
```

No existe `src/prompts/`: el servidor no registra prompts (ver [Hoja de ruta](Hoja-de-ruta)).

## Entry point: `src/index.ts`

[src/index.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/index.ts) tiene cuatro líneas útiles:

```typescript
#!/usr/bin/env node
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'
import { createServer } from './server.js'

const server = createServer()
const transport = new StdioServerTransport()
await server.connect(transport)
```

- **El shebang** permite que `build/index.js` funcione como ejecutable. El script `build` le da permisos con `chmod 755 build/index.js`, y `package.json` lo declara en `bin` como `vtex-io-mcp`. Por eso `npx -y vtex-io-mcp` funciona sin más configuración.
- **`await` de nivel superior:** es válido porque el proyecto es ESM (`"type": "module"`, `module: NodeNext`, `target: ES2022`).
- **Las importaciones terminan en `.js`** aunque el código fuente sea `.ts`. Es un requisito de `moduleResolution: NodeNext`: las rutas deben apuntar al archivo compilado.

### Transporte stdio

`StdioServerTransport` lee mensajes JSON-RPC por `stdin`, uno por línea, y escribe las respuestas en `stdout`. Esto tiene dos implicaciones:

- **El cliente lanza el proceso.** No hay puerto ni URL: cada cliente MCP arranca su propia instancia y la cierra al terminar. Ver [Instalación](Instalacion).
- **`stdout` está reservado al protocolo.** Cualquier `console.log` rompería la comunicación. Hoy el código no escribe nada por consola; si hace falta depurar, usa `console.error`, que va a `stderr`.

## Servidor: `src/server.ts`

[src/server.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/server.ts) crea la instancia y conecta las dos familias de registro:

```typescript
const __dirname = dirname(fileURLToPath(import.meta.url))
const { version } = JSON.parse(
  readFileSync(join(__dirname, '..', 'package.json'), 'utf-8')
) as { version: string }

export function createServer(): McpServer {
  const server = new McpServer({
    name: 'vtex-io-mcp',
    version,
  })

  registerTools(server)
  registerResources(server)

  return server
}
```

**Por qué la versión se lee en tiempo de ejecución:** así `serverInfo.version` siempre coincide con el `package.json` que acompaña al código, sin duplicar el número en TypeScript. Desde `build/server.js`, `..` es la raíz del paquete, y `package.json` siempre viaja en el tarball de npm.

Hay un efecto secundario al trabajar en local: el servidor reporta la versión del `package.json` de tu copia de trabajo, aunque ese cambio no tenga commit.

Respuesta real a `initialize` (con la versión sustituida por un marcador):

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

En `main`, `package.json` dice `0.1.6`. Qué versiones hay publicadas en npm y sus desajustes con los tags está en [Ramas y publicación](Ramas-y-publicacion#estado-actual).

El SDK declara las capabilities automáticamente según lo que se registra. Como no hay prompts, no aparece `prompts`, y `prompts/list` responde `-32601 Method not found`.

## Registro de herramientas

### Patrón de cada herramienta

Cada archivo de `src/tools/` exporta dos cosas:

1. **Un schema:** un objeto plano cuyos valores son validadores de `zod`, con `.describe()` para que el cliente muestre una descripción por parámetro.
2. **Un handler `async`:** recibe los argumentos ya tipados y devuelve `{ content: [{ type: 'text', text }] }`.

Ejemplo real, inicio de [src/tools/lookup-block-props.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/lookup-block-props.ts):

```typescript
import { z } from 'zod'
import { findBlock, listAvailableBlocks } from '../knowledge/index.js'

export const lookupBlockPropsSchema = {
  blockName: z
    .string()
    .describe(
      'Name of the VTEX IO block to look up (e.g. "rich-text", "flex-layout.row", "shelf", "image")'
    ),
}

export async function lookupBlockProps({
  blockName,
}: {
  blockName: string
}): Promise<{ content: Array<{ type: 'text'; text: string }> }> {
  const block = findBlock(blockName)
  // ...
}
```

### `registerTools`

[src/tools/index.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/index.ts) junta las 9 herramientas y les asigna nombre y descripción:

```typescript
server.tool(
  'lookup-block-props',
  'Look up the props, description, and usage examples for any VTEX IO Store Framework block (e.g. rich-text, flex-layout.row, shelf, image, info-card)',
  lookupBlockPropsSchema,
  lookupBlockProps
)
```

**Por qué la descripción vive en `index.ts` y no junto al handler:** así el catálogo que ve el modelo (nombres y descripciones) queda en un solo archivo. Tiene un coste: los datos que cambian con el tiempo, como el "391" de `search-concepts` o la lista de cursos de `search-courses`, están escritos a mano y hay que mantenerlos (ver [Base de conocimiento](Base-de-conocimiento)).

La guía para crear una herramienta nueva con este patrón está en [Añadir una herramienta](Anadir-una-herramienta).

### Qué hace el SDK por las herramientas

- **Convierte el schema de zod en JSON Schema** para `tools/list`. En la salida real, cada `inputSchema` es draft-07 con `additionalProperties: false`, y cada herramienta lleva `"execution": { "taskSupport": "forbidden" }`.
- **Valida los argumentos antes de llamar al handler.** Si no son válidos, el handler no se ejecuta, y la respuesta **no** es un error JSON-RPC: es un resultado con `isError: true` y el texto `MCP error -32602: Input validation error: Invalid arguments for tool <nombre>: [...]`.
- **Atrapa las excepciones del handler** y las convierte en un resultado con `isError: true` y el mensaje de la excepción.
- **Responde a herramientas inexistentes** con `isError: true` y el texto `MCP error -32602: Tool <nombre> not found`.

Los handlers no marcan `isError` por su cuenta. Un "no encontrado" (block, concepto, curso, API) se devuelve como texto normal que incluye las alternativas disponibles, para que el modelo pueda corregir la consulta en el siguiente intento.

### Dos familias de herramientas

| Familia | Herramientas | ¿Usa `knowledge`? |
|---|---|---|
| Generadores | `scaffold-vtex-app`, `scaffold-node-service`, `scaffold-graphql` | No. Las plantillas y las versiones de builders están en el propio `.ts`. |
| Consultas | `lookup-block-props`, `add-block`, `search-courses`, `explain-concept`, `search-concepts`, `lookup-vtex-api` | Sí, importan de `../knowledge/index.js`. |

Esta separación explica por qué añadir un archivo en `data/builders/` no cambia la salida de `scaffold-vtex-app`. Los detalles de cada herramienta están en [Herramientas](Herramientas).

### API del SDK usada

El código usa `server.tool(...)` y `server.resource(...)`. En la versión instalada del SDK (1.27.1; el rango en `package.json` es `^1.0.0`), esos métodos están marcados como `@deprecated` en favor de `registerTool` y `registerResource`. Siguen funcionando. Migrar es un cambio pendiente, no un requisito para el funcionamiento actual.

## Registro de resources

[src/resources/index.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/resources/index.ts) llama primero a `registerCourseResources` y después a `registerConceptResources`. Usan dos estrategias distintas a propósito:

| Resource | Estrategia | Consecuencia |
|---|---|---|
| `vtex://courses` | URI fija | |
| `vtex://courses/{id}` | Un `server.resource` por curso, en un bucle **al arrancar** | Hay pocos cursos (10) y cada uno aparece con título y descripción propios en el listado. Un curso nuevo exige reiniciar, y un ID desconocido da error `-32602` del SDK. |
| `vtex://concepts` | URI fija | |
| `vtex://concepts/{conceptId}` | Una `ResourceTemplate` con callback `list` | Con 391 documentos, registrar uno por uno no escala. La plantilla lista y resuelve bajo demanda, los conceptos nuevos aparecen sin reiniciar, y un ID desconocido devuelve un texto de "not found". |

Formato de cada respuesta y ejemplos reales en [Resources](Resources).

## Capa `knowledge`

Es la única parte del código que toca el sistema de archivos para leer datos. [src/knowledge/index.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/knowledge/index.ts) reexporta `loader.js` y `search.js`, así que herramientas y resources importan siempre desde `../knowledge/index.js`.

### Resolución de `data/`

```typescript
const __filename = fileURLToPath(import.meta.url)
const __dirname = dirname(__filename)
const DATA_DIR = join(__dirname, '..', '..', 'data')
```

La ruta es relativa al propio módulo, no al directorio de trabajo. Desde `build/knowledge/loader.js`, dos niveles arriba está la raíz del paquete. Por eso funciona igual:

- en el repositorio clonado;
- instalado globalmente;
- ejecutado con `npx`, que descarga el paquete en una caché y lo lanza desde cualquier directorio.

No hay variable de entorno para apuntar a otra carpeta de datos.

### `loader.ts`

Define los tipos `BlockData`, `BuilderData`, `CourseEntry` y `CourseIndex`, y las funciones de carga:

| Función | Lee | Caché | Si falla |
|---|---|---|---|
| `loadBlockIndex()` | `data/blocks/_index.json` | Memoizado | Lanza excepción |
| `loadBlock(name)` | El archivo que indica el índice | `Map` por nombre de archivo | Lanza excepción (devuelve `null` si el nombre no está en el índice) |
| `loadAllBlocks()` | Todos los archivos únicos del índice | Comparte la caché anterior | Lanza excepción |
| `loadBuilder(name)` | `data/builders/<name>.json` | `Map` por nombre | `null` |
| `loadAllBuilders()` | Todos los `.json` de `data/builders/` | Vía `loadBuilder` | Mete `null` en el array |
| `loadCourseIndex()` | `data/courses/_index.json` | Memoizado, incluso vacío | `{ courses: [] }` |
| `loadCourseContent(id)` | `data/courses/<entry.file>` | `Map` por ID | `null` |
| `listCourses()` | Índice de cursos | Vía `loadCourseIndex` | `[]` |
| `loadConcept(id)` | `data/concepts/<id>.md` | `Map` por ID | `null` |
| `listConcepts()` | Listado de `data/concepts/` | **Ninguna** | `[]` |

Todas las lecturas son **síncronas** (`readFileSync`, `readdirSync`). En un servidor stdio que atiende a un solo cliente, esto simplifica el código sin un coste apreciable. La excepción es la primera llamada a `search-concepts`, que lee los 391 archivos de una vez; las siguientes usan la caché.

**Ninguna caché se invalida.** Editar un archivo que ya se leyó requiere reiniciar el proceso. El detalle de qué se recarga solo está en [Base de conocimiento](Base-de-conocimiento#carga-y-caché).

### `search.ts`

| Función | Qué hace | Quién la usa |
|---|---|---|
| `findBlock(name)` | Primero busca exacto en el índice (distingue mayúsculas). Si no, devuelve el **primer** block cuyo `blockName` o variante contenga la consulta en minúsculas. | `lookup-block-props`, `add-block` |
| `listAvailableBlocks()` | Nombres principales más variantes | `lookup-block-props` |
| `findBuilder(name)` | Igual que `findBlock` pero para builders | Nadie |
| `listAvailableBuilders()` | Nombres de builders | Nadie |

La búsqueda difusa por subcadena es permisiva: `flex-layout` resuelve a `flex-layout.row`, y una cadena vacía resuelve al primer block, `rich-text`.

Los algoritmos de búsqueda de conceptos y cursos **no** están en `search.ts`. Están dentro de cada herramienta (`search-concepts.ts`, `search-courses.ts`, `lookup-vtex-api.ts`), que usa `listConcepts`, `loadConcept`, `listCourses` y `loadCourseContent` como primitivas. Cómo puntúan y ordenan se explica en [Herramientas de documentación](Herramientas-Documentacion).

## Flujo de una llamada, de punta a punta

Ejemplo con `lookup-block-props` y `{ "blockName": "flex-layout" }`:

1. El cliente escribe en `stdin` un `tools/call` con nombre `lookup-block-props`.
2. `StdioServerTransport` lo parsea y se lo pasa al `McpServer`.
3. El SDK valida `{ blockName: "flex-layout" }` contra el schema de zod.
4. Llama a `lookupBlockProps`, que llama a `findBlock("flex-layout")`.
5. `loadBlock` no encuentra `flex-layout` en `_index.json`, así que `findBlock` recorre `loadAllBlocks()` y encuentra `flex-layout.row`.
6. El handler arma Markdown con props, variantes y ejemplos, y lo devuelve como un único bloque `text`.
7. El SDK serializa la respuesta y el transporte la escribe en `stdout`. El resultado empieza con `` # Block: `flex-layout.row` ``.

## Compilación

[tsconfig.json](https://github.com/zeluizr/vtex-io-mcp/blob/main/tsconfig.json):

| Opción | Valor | Por qué importa |
|---|---|---|
| `target` | `ES2022` | Permite `await` de nivel superior en el entry point. |
| `module` / `moduleResolution` | `NodeNext` | ESM nativo de Node. Exige extensión `.js` en las importaciones relativas. |
| `rootDir` / `outDir` | `src` → `build` | `build/` replica la estructura de `src/`, y por eso las rutas relativas a `data/` y `package.json` funcionan igual. |
| `strict` | `true` | |
| `declaration`, `declarationMap`, `sourceMap` | `true` | `build/` incluye `.d.ts` y `.map` junto a cada `.js`. |

`npm run build` ejecuta `tsc && chmod 755 build/index.js`. `build/` está en `.gitignore`: no se versiona, se genera en CI y al publicar (ver [Desarrollo](Desarrollo) y [Ramas y publicación](Ramas-y-publicacion)).

## Empaquetado npm

Campos relevantes de [package.json](https://github.com/zeluizr/vtex-io-mcp/blob/main/package.json):

```json
{
  "name": "vtex-io-mcp",
  "type": "module",
  "bin": { "vtex-io-mcp": "build/index.js" },
  "files": ["build", "data"],
  "engines": { "node": ">=18" },
  "publishConfig": { "access": "public" }
}
```

- **`files`** limita el tarball a `build/` y `data/`, además de lo que npm incluye siempre (`package.json`, `README.md` y `LICENSE`). El código fuente `src/` no se publica.
- **`bin`** registra el comando `vtex-io-mcp`, que es lo que ejecuta `npx`.
- **`engines`** declara Node 18 o superior. El CI compila con Node 18, 20 y 22.
- **Dependencias en tiempo de ejecución:** solo `@modelcontextprotocol/sdk` y `zod`. `typescript`, `tsx` y `@types/node` son `devDependencies`.

Resultado real de `npm pack --dry-run`: 485 archivos, 490.3 kB comprimido y 1.7 MB descomprimido. Casi todo el peso está en `data/concepts/` (2,1M en disco).

Como `package.json` viaja en el paquete, la lectura de la versión en `server.ts` funciona igual instalado que en local.

## Decisiones y limitaciones conocidas

| Decisión | Beneficio | Coste actual |
|---|---|---|
| Conocimiento embarcado en `data/` | Sin red ni credenciales, respuestas deterministas | Actualizar contenido implica publicar una versión nueva |
| Lecturas síncronas con caché sin invalidación | Código simple | Editar datos ya leídos exige reiniciar |
| Plantillas de scaffolding dentro del código | Cada generador es autocontenido | `data/builders/` queda sin uso |
| Descripciones de herramientas escritas a mano | Catálogo legible en un solo archivo | Números y listas que se desactualizan (391, cursos) |
| ID de concepto igual al nombre de archivo, sin sanear | Añadir un concepto es copiar un `.md` | `explain-concept` no valida el ID contra la lista de conceptos |
| Resources por curso registrados al arrancar | Listado con metadatos ricos | Cursos nuevos solo aparecen tras reiniciar |

## Ver también

- [Herramientas](Herramientas) y [Resources](Resources): la superficie pública del servidor.
- [Base de conocimiento](Base-de-conocimiento): formato de `data/`.
- [Desarrollo](Desarrollo): cómo compilar y probar con el MCP Inspector.
- [Añadir una herramienta](Anadir-una-herramienta) y [Añadir conocimiento](Anadir-conocimiento): cómo extender el servidor.
