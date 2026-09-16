# Herramientas Apps y Backend

Esta página es la referencia de las tres herramientas que generan código: `scaffold-vtex-app`, `scaffold-node-service` y `scaffold-graphql`. Para cada una se detallan los parámetros, los valores por defecto reales, los archivos que produce, un ejemplo de llamada con extractos de la salida real del servidor y las limitaciones conocidas.

Ninguna de las tres escribe en disco. Devuelven un texto Markdown con un bloque de código por archivo y unos pasos siguientes. Crear los archivos le toca al cliente MCP (por ejemplo, Claude Code con sus herramientas de edición) o a ti. Las plantillas están escritas directamente en el código TypeScript de cada herramienta: no se leen de `data/`.

Para el comportamiento común (validación, formato de respuesta, errores) ve a [Herramientas](Herramientas).

## scaffold-vtex-app

Código: [`src/tools/scaffold-vtex-app.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/scaffold-vtex-app.ts)

> Generate a complete VTEX IO app scaffold with manifest.json and all folder structures for the selected builders (store, react, node, graphql, styles, messages, admin, pixel)

Genera el `manifest.json` de una app y los archivos iniciales de cada builder elegido. Es el punto de partida cuando todavía no existe la app.

### Parámetros

| Nombre | Tipo | Obligatorio | Default | Notas |
|---|---|---|---|---|
| `appName` | string | sí | — | La descripción pide kebab-case, pero no se valida. |
| `vendor` | string | sí | — | No se valida; se acepta `""`. |
| `builders` | array de enum | sí | — | Valores: `store`, `react`, `node`, `graphql`, `styles`, `messages`, `admin`, `pixel`, `docs`. Se acepta `[]`. Cualquier otro valor (por ejemplo `dotnet`) se rechaza. |
| `version` | string | no | `"0.0.1"` | No se valida semver. |
| `description` | string | no | `"VTEX IO app: <appName>"` | |

### Qué genera

**`manifest.json`**, siempre:

| Campo | Valor |
|---|---|
| `vendor`, `name`, `version`, `description` | Los que se pasan (o sus defaults). |
| `title` | `appName` partido por `-`, con cada palabra en mayúscula inicial: `product-badge` → `Product Badge`. |
| `mustUpdateAt` | La fecha del día en que se ejecuta la herramienta (`AAAA-MM-DD`). |
| `builders` | Solo los elegidos, con versiones fijas: `store` 0.x, `react` 3.x, `node` 6.x, `graphql` 1.x, `styles` 2.x, `messages` 1.x, `admin` 0.x, `pixel` 0.x, `docs` 0.x. |
| `dependencies` | Con `store`: `vtex.store` 2.x, `vtex.store-header` 2.x y `vtex.product-price` 1.x. Con `react` y **sin** `store`: `vtex.css-handles` 0.x. En otro caso, `{}`. |
| `$schema` | `https://raw.githubusercontent.com/vtex/node-vtex-api/master/gen/manifest.schema` |
| `policies` | `[]`, solo si está el builder `node`. |

**Archivos por builder:**

| Builder | Archivos | Contenido |
|---|---|---|
| `store` | `store/blocks.jsonc`, `store/interfaces.json`, `store/routes.json` | `store.home` con un `rich-text#home-title`. Los otros dos van vacíos (`{}`). |
| `react` | `react/<AppNameEnPascalCase>.tsx`, `react/tsconfig.json` | Componente funcional con `useCssHandles` y los handles `container` y `title`. El tsconfig extiende `vtex.tsconfig/react`. |
| `node` | `node/index.ts`, `node/clients/index.ts`, `node/service.json`, `node/package.json`, `node/tsconfig.json` | `Service` con clients (`retries: 2`, `timeout: 10000`). `service.json` con `memory: 256`, `timeout: 10`, `minReplicas: 1`, `maxReplicas: 2`, `workers: 1` y sin rutas ni eventos. `@vtex/api` 6.x. |
| `graphql` | `graphql/schema.graphql`, `graphql/resolvers/Query/hello.ts` | Query `hello: String` y su resolver. |
| `styles` | `styles/configs/font-faces.json`, `styles/configs/style.json` | `font-faces.json` vacío. `style.json` con tipografía y colores semánticos básicos. |
| `messages` | `messages/en.json`, `messages/pt.json`, `messages/es.json` | Los tres vacíos (`{}`). |
| `admin`, `pixel`, `docs` | ninguno | Solo se declaran en `builders` del manifest. |

La respuesta termina con una sección "Next Steps": crear el directorio, copiar los archivos, `npm install` dentro de `node/` si corresponde, `vtex link` y `vtex browse`.

### Ejemplo

Llamada:

```json
{
  "appName": "product-badge",
  "vendor": "acme",
  "builders": ["store", "react", "node", "graphql", "messages", "admin"],
  "description": "Badge"
}
```

Extracto de la salida real (235 líneas en total):

````
# VTEX IO App Scaffold: `acme.product-badge@0.0.1`
**Builders:** store, react, node, graphql, messages, admin

## File Structure

```
acme.product-badge/
├── manifest.json
├── store/blocks.jsonc
├── store/interfaces.json
├── store/routes.json
├── react/ProductBadge.tsx
├── react/tsconfig.json
├── node/index.ts
├── node/clients/index.ts
├── node/service.json
├── node/package.json
├── node/tsconfig.json
├── graphql/schema.graphql
├── graphql/resolvers/Query/hello.ts
├── messages/en.json
├── messages/pt.json
├── messages/es.json
```

## Files

### `manifest.json`
```json
{
  "vendor": "acme",
  "name": "product-badge",
  "version": "0.0.1",
  "title": "Product Badge",
  "description": "Badge",
  "mustUpdateAt": "2026-09-16",
  "builders": {
    "store": "0.x",
    "react": "3.x",
    "node": "6.x",
    "graphql": "1.x",
    "messages": "1.x",
    "admin": "0.x"
  },
  "dependencies": {
    "vtex.store": "2.x",
    "vtex.store-header": "2.x",
    "vtex.product-price": "1.x"
  },
  "$schema": "https://raw.githubusercontent.com/vtex/node-vtex-api/master/gen/manifest.schema",
  "policies": []
}
```
````

El componente React generado para ese mismo ejemplo:

```tsx
import React from 'react'
import { useCssHandles } from 'vtex.css-handles'

const CSS_HANDLES = ['container', 'title'] as const

interface Props {
  title?: string
}

const ProductBadge: React.FC<Props> = ({ title = 'Hello VTEX IO' }) => {
  const handles = useCssHandles(CSS_HANDLES)

  return (
    <div className={handles.container}>
      <h1 className={handles.title}>{title}</h1>
    </div>
  )
}

export default ProductBadge
```

Y el esquema GraphQL:

```graphql
# GraphQL schema for product-badge
type Query {
  # Add your queries here
  hello: String
}

type Mutation {
  # Add your mutations here
}
```

### Limitaciones conocidas

- **`admin`, `pixel` y `docs` no generan archivos**, aunque la descripción de la herramienta habla de "all folder structures". Las carpetas `admin/`, `pixel/` y `docs/` se crean a mano.
- **No valida nombres.** Con `appName: "Not Kebab"` el archivo sale como `react/Not Kebab.tsx` y el componente como `const Not Kebab: React.FC<Props>`, que no es TypeScript válido. Pasa siempre un nombre en kebab-case.
- **Falta `vtex.css-handles` cuando hay `store` y `react` juntos.** El componente importa `vtex.css-handles`, pero la dependencia solo se agrega cuando está `react` sin `store`. Agrégala tú al manifest.
- **`type Mutation` vacío.** El esquema trae `type Mutation { }` con solo un comentario adentro. Si el builder de GraphQL lo rechaza, borra el bloque o agrega una mutation (no verificado contra `vtex link`).
- **`mustUpdateAt` es la fecha de hoy**, así que la salida cambia de un día a otro.
- **Con `builders: []`** se genera solo el `manifest.json` con `"builders": {}` y el paso 3 de "Next Steps" queda vacío.
- **Builders fuera del enum.** `assets`, `configuration` y `dotnet` no se aceptan: la llamada falla con `invalid_enum_value`.

## scaffold-node-service

Código: [`src/tools/scaffold-node-service.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/scaffold-node-service.ts)

> Generate a complete Node.js service scaffold for VTEX IO including index.ts, service.json, clients, and middleware handlers for specified routes and events

Genera la carpeta `node/` de un servicio con rutas HTTP y handlers de eventos concretos. Úsala cuando ya sabes qué endpoints y eventos necesita la app: es más completa que el `node/` mínimo de `scaffold-vtex-app`.

### Parámetros

| Nombre | Tipo | Obligatorio | Default | Notas |
|---|---|---|---|---|
| `appName` | string | sí | — | Se usa como `name` en `node/package.json`. |
| `vendor` | string | sí | — | Solo aparece en el título de la respuesta. |
| `routes` | array de objetos | no | `[]` | Ver la tabla siguiente. |
| `events` | array de objetos | no | `[]` | Ver la tabla siguiente. |
| `memory` | number | no | `256` | La descripción dice "max: 512", pero no se aplica: `4096` pasa. |
| `timeout` | number | no | `10` | En segundos. Sin límites: `-1` pasa. |

Cada elemento de `routes`:

| Campo | Tipo | Obligatorio | Default | Uso |
|---|---|---|---|---|
| `name` | string | sí | — | Nombre del handler (camelCase) y del archivo `node/middlewares/<name>.ts`. |
| `path` | string | sí | — | Path HTTP. Los segmentos `:param` se convierten en variables del middleware. |
| `public` | boolean | no | `false` | Se escribe en `service.json`. |
| `method` | enum `GET`, `POST`, `PUT`, `DELETE`, `PATCH` | no | `GET` | Se usa en `index.ts`; **no** se escribe en `service.json`. |

Cada elemento de `events` (los tres campos son obligatorios):

| Campo | Tipo | Uso |
|---|---|---|
| `name` | string | Nombre del handler y del archivo `node/middlewares/<name>.ts`. |
| `sender` | string | App que emite el evento, por ejemplo `vtex.orders-broadcast`. |
| `keys` | string[] | Claves del evento que se escuchan. |

### Qué genera

| Archivo | Contenido |
|---|---|
| `node/service.json` | `memory`, `timeout`, `minReplicas: 1`, `maxReplicas: 2`, `workers: 1`, `routes` (`{ path, public }` por ruta) y `events` (`{ sender, keys }` por evento). |
| `node/package.json` | `@vtex/api` 6.x y `typescript` ^4.0.0. |
| `node/tsconfig.json` | Extiende `vtex.tsconfig/node`. |
| `node/clients/index.ts` | `export class Clients extends IOClients {}` |
| `node/middlewares/<ruta>.ts` | Uno por ruta. Desestructura los `:param` desde `ctx.vtex.route.params` y responde `200` con `{ status: 'ok', route }`. |
| `node/middlewares/<evento>.ts` | Uno por evento. Recibe `EventContext<Clients>` y registra el body con `ctx.vtex.logger.info`. |
| `node/index.ts` | `Service<Clients>` con clients (`retries: 2`, `timeout` = `timeout × 1000` ms), `routes` con `method([...], [handler])` y `events` con `[handler]`. Declara el tipo global `Context`. |

Después de los archivos vienen tres secciones:

- **Setup Instructions:** builder `node` 6.x, `npm install` y `vtex link`.
- **Important: Policies:** un ejemplo de `outbound-access` y `ADMIN_DS` y una lista de policies frecuentes.
- **Routes Available:** solo si hay rutas.

### Ejemplo

Llamada:

```json
{
  "appName": "orders-hook",
  "vendor": "acme",
  "routes": [
    { "name": "getOrder", "path": "/_v/order/:orderId", "method": "GET", "public": true }
  ],
  "events": [
    { "name": "onOrderCreated", "sender": "vtex.orders-broadcast", "keys": ["order-created"] }
  ],
  "memory": 512,
  "timeout": 30
}
```

Extractos de la salida real (170 líneas en total):

`node/service.json`:

```json
{
  "memory": 512,
  "timeout": 30,
  "minReplicas": 1,
  "maxReplicas": 2,
  "workers": 1,
  "routes": {
    "getOrder": {
      "path": "/_v/order/:orderId",
      "public": true
    }
  },
  "events": {
    "onOrderCreated": {
      "sender": "vtex.orders-broadcast",
      "keys": [
        "order-created"
      ]
    }
  }
}
```

`node/middlewares/getOrder.ts`:

```typescript
import type { Context } from '..'

export async function getOrder(ctx: Context, next: () => Promise<unknown>) {
  const { orderId } = ctx.vtex.route.params

  ctx.status = 200
  ctx.body = {
    status: 'ok',
    route: 'getOrder',
  }

  await next()
}
```

`node/middlewares/onOrderCreated.ts`:

```typescript
import type { EventContext } from '@vtex/api'
import type { Clients } from '../clients'

export async function onOrderCreated(ctx: EventContext<Clients>) {
  const { body } = ctx

  ctx.vtex.logger.info({
    message: 'Event received',
    event: 'onOrderCreated',
    body,
  })
}
```

`node/index.ts`:

```typescript
import { Service, ServiceContext, method } from '@vtex/api'
import { Clients } from './clients'
import { getOrder } from './middlewares/getOrder'
import { onOrderCreated } from './middlewares/onOrderCreated'

declare global {
  type Context = ServiceContext<Clients>
}

export default new Service<Clients>({
  clients: {
    implementation: Clients,
    options: {
      default: {
        retries: 2,
        timeout: 30000,
      },
    },
  },
  routes: {
    getOrder: method(['GET'], [getOrder]),
  },
  events: {
    onOrderCreated: [onOrderCreated],
  },
})
```

Cierre de la respuesta:

```
Common policies:
- `outbound-access` — Access external HTTP endpoints (requires host and path)
- `ADMIN_DS` — Access VTEX Admin APIs
- `vbase-read-write` — Read/write to VBase storage
- `AppSettings` — Read app settings

See: https://developers.vtex.com/docs/guides/vtex-io-documentation-policies

## Routes Available
- `GET /_v/order/:orderId` → `getOrder` (public)
```

### Dónde queda el método HTTP

`service.json` solo recibe `path` y `public` de cada ruta. El `method` elegido aparece únicamente en `node/index.ts`, dentro de `method([...], [handler])`. Si cambias el método después, cámbialo ahí.

### Limitaciones conocidas

- **Import de `Context`.** Los middlewares de ruta hacen `import type { Context } from '..'`, pero `node/index.ts` no exporta `Context`: lo declara como tipo global. Lo más probable es que haya que quitar esa línea o exportar el tipo para que compile (no verificado compilando).
- **Firma de `method`.** Que `method(['GET'], [handler])` coincida con la API de `@vtex/api` 6.x no está verificado.
- **Sin límites en `memory` ni `timeout`.** Con `memory: 4096` y `timeout: -1` se genera `"memory": 4096`, `"timeout": -1` y `timeout: -1000` en los clients, sin ningún aviso.
- **Valores de réplicas.** `minReplicas: 1` y `maxReplicas: 2` están fijos. El documento `vtex-io-service-json` de la base de conocimiento (ver [Herramientas de documentación](Herramientas-Documentacion#explain-concept)) indica otros mínimos para apps instaladas. Revisa esos valores antes de publicar.
- **Imports vacíos.** Sin rutas ni eventos, `index.ts` queda con líneas en blanco sobrantes donde irían los imports.

## scaffold-graphql

Código: [`src/tools/scaffold-graphql.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/scaffold-graphql.ts)

> Generate a GraphQL schema and resolver files for a VTEX IO app, including schema.graphql and TypeScript resolver stubs for queries and mutations

Genera `graphql/schema.graphql`, un stub de resolver por query o mutation y un `index.ts` que los agrupa.

### Parámetros

| Nombre | Tipo | Obligatorio | Default |
|---|---|---|---|
| `appName` | string | sí | — |
| `vendor` | string | sí | — |
| `queries` | array de objetos | no | `[]` |
| `mutations` | array de objetos | no | `[]` |

Cada elemento de `queries` o `mutations`:

| Campo | Tipo | Obligatorio | Ejemplo |
|---|---|---|---|
| `name` | string | sí | `reviewsByProduct` |
| `args` | array de `{ name: string, type: string }` | no | `[{ "name": "productId", "type": "ID!" }]` |
| `returnType` | string | sí | `[Review!]!` |
| `description` | string | no | `List reviews` |

### Qué genera

1. **Tipos stub.** Por cada tipo de retorno no escalar (se quitan `!`, `[` y `]`, y se descartan `String`, `Int`, `Float`, `Boolean` e `ID`) agrega un `type X { id: ID! }` con un comentario para completar campos.
2. **`graphql/schema.graphql`:**
   - `type Query` con cada query, su `"""descripción"""` y sus argumentos. Sin queries, pone `hello: String`.
   - `type Mutation` con cada mutation. Sin mutations, queda vacío con solo un comentario.
3. **`graphql/resolvers/Query/<name>.ts`** y **`graphql/resolvers/Mutation/<name>.ts`**, uno por operación. Cada stub recibe `args` tipados y lanza `Error('Not implemented: <name>')`. Sin queries se genera `Query/hello.ts`, que devuelve un saludo.
4. **`graphql/resolvers/index.ts`**, que exporta `resolvers = { Query: {...}, Mutation: {...} }`.
5. **Setup Instructions:** builder `graphql` 1.x, `node` 6.x si hay servicio, `vtex link` y el playground en `/_v/graphql-ide`.

### Ejemplo

Llamada:

```json
{
  "appName": "reviews",
  "vendor": "acme",
  "queries": [
    {
      "name": "reviewsByProduct",
      "args": [{ "name": "productId", "type": "ID!" }],
      "returnType": "[Review!]!",
      "description": "List reviews"
    }
  ],
  "mutations": [
    { "name": "addReview", "args": [{ "name": "text", "type": "String!" }], "returnType": "Review" }
  ]
}
```

Extractos de la salida real (87 líneas en total):

`graphql/schema.graphql`:

```graphql
# GraphQL Schema for acme.reviews
# See: https://developers.vtex.com/docs/guides/graphql-in-vtex-io

type Review {
  id: ID!
  # Add fields here
}

type Query {
  """List reviews"""
  reviewsByProduct(productId: ID!): [Review!]!
}

type Mutation {
  addReview(text: String!): Review
}
```

`graphql/resolvers/Query/reviewsByProduct.ts`:

```typescript
// Resolver for Query.reviewsByProduct
import type { Context } from '@vtex/api'

export const reviewsByProduct = async (
  _: unknown,
  args: {
    productId: ID
  },
  ctx: Context
): Promise<Review | null> => {
  // TODO: implement resolver
  // const { clients } = ctx
  throw new Error('Not implemented: reviewsByProduct')
}
```

`graphql/resolvers/index.ts`:

```typescript
import { reviewsByProduct } from './Query/reviewsByProduct'
import { addReview } from './Mutation/addReview'

export const resolvers = {
  Query: {
    reviewsByProduct,
  },
  Mutation: {
    addReview,
  },
}
```

Sin `queries` ni `mutations` (`{ "appName": "x", "vendor": "acme" }`), el esquema real es:

```graphql
# GraphQL Schema for acme.x
# See: https://developers.vtex.com/docs/guides/graphql-in-vtex-io


type Query {
  # Add your queries here
  hello: String
}

type Mutation {
  # Add your mutations here
}
```

### Limitaciones conocidas

- **Tipos TypeScript no declarados.** Los stubs usan en TypeScript los nombres GraphQL tal cual (`productId: ID`, `Promise<Review | null>`), y ningún archivo generado declara `ID` ni `Review`. Hay que declararlos o cambiarlos por tipos TS (no verificado compilando).
- **Solo se quita el primer `!`** de los tipos de los argumentos. Las listas anidadas se aplanan: `[[Foo!]!]` genera `type Foo` y el retorno `Promise<Foo | null>`.
- **`type Mutation` vacío** cuando no se pasan mutations. Mismo caso que en `scaffold-vtex-app`.
- **No conecta los resolvers con el servicio.** No genera ni modifica `node/index.ts`: registrar `resolvers` en el `Service` lo haces tú (por ejemplo, partiendo de [`scaffold-node-service`](#scaffold-node-service)).
- **`import type { Context } from '@vtex/api'`** en cada stub. Que ese sea el tipo correcto para resolvers GraphQL no está verificado.

## Ver también

- [Herramientas de Store Framework](Herramientas-Store-Framework)
- [Herramientas de documentación](Herramientas-Documentacion): por ejemplo, `explain-concept` con `vtex-io-service-json` o `search-courses` en `service-course`.
- [Uso](Uso): pedidos típicos que activan estas herramientas.
- [Hoja de ruta](Hoja-de-ruta): herramientas planeadas como `add-route-handler`, `add-graphql-field` o `scaffold-admin-app`.
