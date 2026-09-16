# Añadir una herramienta

Esta página es una guía paso a paso para añadir una herramienta MCP nueva al servidor. Sigue el mismo patrón que las 9 herramientas actuales de `src/tools/` y lo recorre con un ejemplo completo, `lookup-builder`, que se compiló y se probó por stdio en una copia del repositorio antes de escribir esta guía.

## El patrón en una frase

Cada herramienta es un archivo `src/tools/<nombre>.ts` que exporta **dos cosas**: un objeto con el esquema zod de los parámetros (`<nombre>Schema`) y una función asíncrona que recibe esos parámetros y devuelve `{ content: [{ type: 'text', text }] }`. Después se registra en `src/tools/index.ts` con `server.tool(nombre, descripción, esquema, función)`.

Separar el esquema y la función del registro tiene un motivo: `index.ts` queda como un catálogo legible de todas las herramientas con sus descripciones, y cada archivo de herramienta no depende de `McpServer`.

## Anatomía de una herramienta existente

`lookup-vtex-api` es de las más cortas y muestra todas las piezas ([código](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/lookup-vtex-api.ts)):

```ts
import { z } from 'zod'
import { listConcepts, loadConcept } from '../knowledge/index.js'

export const lookupVtexApiSchema = {
  api: z
    .string()
    .describe(
      'API name or keyword to look up (e.g. "catalog", "orders", "checkout", "master-data", "logistics", "pricing", "intelligent-search", "session", "headless-cms", "promotions", "payments")'
    ),
}

export async function lookupVtexApi({
  api,
}: {
  api: string
}): Promise<{ content: Array<{ type: 'text'; text: string }> }> {
  const concepts = listConcepts()
  // ...filtra y busca coincidencias...

  if (matches.length === 0) {
    // "no encontrado": texto normal con la lista de alternativas
    return { content: [{ type: 'text', text: `No API found matching "${api}".\n\n...` }] }
  }

  const content = loadConcept(matches[0])
  return { content: [{ type: 'text', text: content ?? `API reference for "${matches[0]}" not found.` }] }
}
```

Y su registro en [`src/tools/index.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/index.ts):

```ts
import { lookupVtexApiSchema, lookupVtexApi } from './lookup-vtex-api.js'

export function registerTools(server: McpServer) {
  // ...
  server.tool(
    'lookup-vtex-api',
    'Look up VTEX REST API reference (endpoints, auth, request/response models) for any VTEX API: catalog, orders, checkout, master-data, logistics, pricing, intelligent-search, session, headless-cms, promotions, payments-gateway, license-manager',
    lookupVtexApiSchema,
    lookupVtexApi
  )
}
```

| Pieza | Convención | Por qué |
|---|---|---|
| Nombre de la herramienta | kebab-case, verbo primero (`lookup-`, `scaffold-`, `add-`, `search-`, `explain-`) | Es lo que ve el modelo y lo que aparece en `tools/list`. |
| Nombre del archivo | igual que la herramienta, `.ts` | Encontrar el código a partir del nombre es inmediato. |
| Exports | `<camelCase>Schema` y `<camelCase>` | Así se importan en `index.ts`. |
| Esquema | objeto plano de campos zod (**no** `z.object(...)`) | Es la forma que espera `server.tool` del SDK: el SDK lo envuelve y genera el JSON Schema con `additionalProperties: false`. |
| `.describe()` | en inglés, con ejemplos | El modelo lo lee para rellenar el argumento. |
| Imports relativos | con extensión `.js` | `module: NodeNext` lo exige en ESM. |
| Retorno | un único bloque `text` | Así lo hacen las 9 herramientas actuales. |

## Ejemplo completo: `lookup-builder`

### Por qué este ejemplo

La base de conocimiento tiene `data/builders/node.json` y `data/builders/store.json`, y la capa knowledge ya ofrece `findBuilder` y `listAvailableBuilders` en [`src/knowledge/search.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/knowledge/search.ts). Pero **ninguna herramienta ni ningún resource los usa**. Una herramienta que consulte esos datos es útil de verdad y solo toca código existente. No está en el repositorio: es un ejemplo para esta guía (ver [Hoja de ruta](Hoja-de-ruta)).

### Paso 1. Decidir la interfaz

Antes de escribir código, responde tres preguntas:

1. **¿Qué parámetros necesita el modelo y cuáles son obligatorios?** Aquí, uno solo: `builder` (string, obligatorio).
2. **¿Qué pasa cuando no encuentra nada?** Devolver texto normal con la lista de builders disponibles, igual que `lookup-block-props` y `lookup-vtex-api`. Así el modelo puede reintentar con un nombre válido.
3. **¿Qué datos lee?** `BuilderData` de [`src/knowledge/loader.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/knowledge/loader.ts): `name`, `version`, `description`, `folder`, `requiredFiles`, `optionalFiles`, `keyPackages`, `examples`, `relatedBuilders`, `documentation`.

### Paso 2. Crear `src/tools/lookup-builder.ts`

```ts
import { z } from 'zod'
import { findBuilder, listAvailableBuilders } from '../knowledge/index.js'

export const lookupBuilderSchema = {
  builder: z
    .string()
    .describe('Builder name as it appears in manifest.json (e.g. "node", "store")'),
}

export async function lookupBuilder({
  builder,
}: {
  builder: string
}): Promise<{ content: Array<{ type: 'text'; text: string }> }> {
  const data = findBuilder(builder)

  if (!data) {
    const available = listAvailableBuilders()
    return {
      content: [
        {
          type: 'text',
          text: `Builder "${builder}" not found in the knowledge base.\n\nAvailable builders:\n${available.map((b) => `  - ${b}`).join('\n')}`,
        },
      ],
    }
  }

  const lines = [
    `# Builder: \`${data.name}@${data.version}\``,
    '',
    data.description,
    '',
    `**Folder:** \`${data.folder}\``,
    '',
    '## Required files',
    ...data.requiredFiles.map((f) => `- \`${f.path}\` — ${f.description}`),
    '',
    '## Optional files',
    ...data.optionalFiles.map((f) => `- \`${f.path}\` — ${f.description}`),
    '',
    '## Documentation',
    data.documentation,
  ]

  return { content: [{ type: 'text', text: lines.join('\n') }] }
}
```

Fíjate en que los ejemplos del `.describe()` (`"node"`, `"store"`) son valores que **existen** en `data/builders/`. Hoy `explain-concept` da en su parámetro ejemplos como `"css-handles"` o `"workspaces"`, que no existen como ID, y eso hace que el modelo falle la primera llamada. No repitas ese error.

### Paso 3. Registrarla en `src/tools/index.ts`

Añade el import junto a los demás:

```ts
import { lookupBuilderSchema, lookupBuilder } from './lookup-builder.js'
```

Y la llamada al final de `registerTools`:

```ts
  server.tool(
    'lookup-builder',
    'Look up the folder, required files, and optional files of a VTEX IO builder (e.g. node, store)',
    lookupBuilderSchema,
    lookupBuilder
  )
```

El orden de registro es el orden en que `tools/list` devuelve las herramientas. No hay que tocar `src/server.ts`: ya llama a `registerTools(server)`.

### Paso 4. Compilar

```bash
npm run lint
npm run build
```

### Paso 5. Probar

Con el Inspector (`npm run inspect`) o con el script de stdio de [Desarrollo](Desarrollo#por-stdio-sin-inspector). Resultado real de la prueba:

`tools/list` incluye la nueva herramienta al final:

```text
lookup-block-props,add-block,scaffold-vtex-app,scaffold-node-service,scaffold-graphql,search-courses,explain-concept,search-concepts,lookup-vtex-api,lookup-builder
```

`tools/call` con `{ "builder": "node" }`:

```text
# Builder: `node@6.x`

Build Node.js backend services that run on VTEX infrastructure. Supports HTTP routes, event handlers, scheduled tasks, and custom API clients via @vtex/api.

**Folder:** `/node`

## Required files
- `node/index.ts` — Service entry point — exports a Service instance from @vtex/api
- `node/package.json` — Node.js dependencies — must include @vtex/api
- `node/service.json` — Service configuration: routes, events, memory, timeout, replicas
- `node/tsconfig.json` — TypeScript config for the node builder

## Optional files
- `node/clients/` — Custom API clients extending ExternalClient or AppClient from @vtex/api
- `node/middlewares/` — Route and event handler middlewares (async functions)
- `node/utils/` — Utility functions and helpers
- `node/typings/` — TypeScript type definitions

## Documentation
https://developers.vtex.com/docs/guides/vtex-io-documentation-service
```

`tools/call` con `{ "builder": "dotnet" }` (no existe; respuesta sin `isError`):

```text
Builder "dotnet" not found in the knowledge base.

Available builders:
  - node
  - store
```

`tools/call` sin argumentos (lo rechaza el SDK antes de llegar al handler):

```text
[isError: true] MCP error -32602: Input validation error: Invalid arguments for tool lookup-builder: [
  {
    "code": "invalid_type",
    "expected": "string",
    "received": "undefined",
    "path": [
      "builder"
    ],
    "message": "Required"
  }
]
```

### Paso 6. Documentar

- README: tabla de herramientas.
- Wiki: [Herramientas](Herramientas) y la página del grupo que corresponda.
- `CHANGELOG.md`: una línea en `[No publicado]`, sección `Añadido`.

## Cómo validar parámetros

La validación de zod es la primera línea: todo lo que el esquema rechace llega al cliente como `isError: true` con código `-32602`, sin ejecutar el handler. Lo que el esquema acepta llega al handler **ya tipado**.

Tipos que ya usan las herramientas existentes:

| Necesidad | zod | Dónde se usa |
|---|---|---|
| Texto obligatorio | `z.string()` | `lookup-block-props.blockName` |
| Texto opcional | `z.string().optional()` | `search-courses.courseId` |
| Número opcional con default | `z.number().optional()` y default en la desestructuración | `search-concepts.maxResults` (5), `scaffold-node-service.memory` (256) |
| Lista cerrada de valores | `z.enum([...])` | `scaffold-vtex-app.builders`, `routes[].method` |
| Lista de objetos | `z.array(z.object({ ... }))` | `scaffold-node-service.routes`, `scaffold-graphql.queries` |
| Objeto libre | `z.record(z.unknown())` | `add-block.props` |

Lecciones de las herramientas actuales, verificadas llamándolas:

- **Si la descripción promete un límite, aplícalo en el esquema.** `scaffold-node-service` dice "max: 512" en `memory`, pero acepta `4096`. `search-concepts` limita `maxResults` a 10 con `Math.min`, pero `-1` devuelve 88 resultados y `0` responde "No concepts found" aunque haya coincidencias. Con `z.number().int().min(1).max(10)` el SDK habría rechazado esas entradas.
- **Valida formatos cuando el resultado se usa como código.** `scaffold-vtex-app` no valida kebab-case y con `appName: "Not Kebab"` genera `const Not Kebab: React.FC<Props>`, que no es TypeScript válido. Un `z.string().regex(/^[a-z0-9]+(-[a-z0-9]+)*$/)` lo evitaría.
- **Nunca uses un parámetro para construir una ruta de archivo sin validarlo.** Si tu herramienta lee archivos por nombre, restringe el valor (por ejemplo, `regex(/^[a-z0-9-]+$/)`) o compáralo con la lista de IDs válidos antes de leer.
- **Cuidado con la búsqueda por subcadena.** `"".includes` siempre es verdadero: en `lookup-block-props` un `blockName` vacío devuelve `rich-text`, y en `lookup-vtex-api` `""` devuelve Catalog. Si tu herramienta hace búsqueda difusa, exige `z.string().min(1)`.

## Cómo escribir la salida

- **Markdown con encabezado claro.** Las herramientas actuales empiezan con `# Block: ...`, `# VTEX IO App Scaffold: ...`, `# Search Results for ...`. El modelo usa ese texto para responder, y la persona a veces lo ve tal cual.
- **Código dentro de bloques con lenguaje** (` ```jsonc `, ` ```ts `, ` ```json `). Si el contenido puede traer sus propias cercas ```` ``` ```` (como los cursos), usa una cerca de cuatro acentos graves para no romper el Markdown; `search-courses` hoy no lo hace y sus extractos quedan mal balanceados.
- **Serializa JSON con una sola sangría.** `add-block` inserta `JSON.stringify(obj, null, 4)` dentro de una plantilla con 2 espacios y la llave de cierre queda desalineada. Construye el objeto completo y serialízalo una vez.
- **Cuando no encuentres algo, di qué sí existe**, pero sin volcar cientos de líneas: el "no encontrado" de `explain-concept` lista los 391 IDs (unos 12,9 KB). Mejor sugerir las 5 coincidencias más parecidas o remitir a una herramienta de búsqueda.
- **No inventes datos.** Si la herramienta genera código, que salga de plantillas o de `data/`, y que la descripción no prometa más de lo que genera (`scaffold-vtex-app` acepta `admin`, `pixel` y `docs`, pero no genera archivos para ellos).

## Si la herramienta necesita conocimiento nuevo

1. Añade los archivos en `data/` siguiendo [Añadir conocimiento](Anadir-conocimiento).
2. Si es un tipo de dato nuevo (por ejemplo, `data/policies/`), añade la función de carga en [`src/knowledge/loader.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/knowledge/loader.ts), resolviendo la ruta desde `DATA_DIR` y con caché en un `Map`, como las existentes. Devuelve `null` si el archivo falta en vez de lanzar: así lo hacen `loadBuilder`, `loadConcept` y `loadCourseContent`.
3. Si hace falta búsqueda, ponla en `src/knowledge/search.ts`.
4. `src/knowledge/index.ts` ya reexporta todo lo de `loader.js` y `search.js`, así que no hay que tocarlo.

`data/` ya está en `files` de `package.json`, así que cualquier carpeta nueva dentro de `data/` se publica en npm sin cambios extra.

## Lista de comprobación

- [ ] `src/tools/<nombre>.ts` exporta `<nombre>Schema` y `<nombre>`.
- [ ] Descripción de la herramienta y de cada parámetro en inglés, con ejemplos que existen.
- [ ] Límites y formatos aplicados en zod, no solo descritos.
- [ ] Nada de rutas construidas con entrada sin sanear.
- [ ] "No encontrado" devuelve texto útil, sin `isError`.
- [ ] Registrada en `src/tools/index.ts`.
- [ ] `npm run lint` y `npm run build` pasan.
- [ ] Probada en el Inspector con un caso normal, uno de borde y uno inválido.
- [ ] README, wiki y `CHANGELOG.md` actualizados.
- [ ] PR contra `dev` (ver [Ramas y publicación](Ramas-y-publicacion)).
