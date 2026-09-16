# Uso

Esta página muestra cómo se trabaja con `vtex-io-mcp` en el día a día: el flujo típico, qué pedir en lenguaje natural, qué herramienta se activa en cada caso y qué conviene revisar en la respuesta.

## Cómo elige el asistente la herramienta

Tú no llamas a las herramientas directamente: escribes un pedido y el modelo decide qué herramienta usar a partir del nombre y la descripción con que cada una se registra en el servidor. Hay tres consecuencias prácticas:

- **Cuanto más concreto el pedido, mejor la elección.** Mencionar "block", "servicio Node", "esquema GraphQL", "curso" o "API REST" orienta al modelo hacia la herramienta correcta.
- **Puedes nombrar la herramienta.** "Usa `search-concepts` para buscar 'css handles'" elimina la ambigüedad.
- **Las herramientas devuelven texto, no escriben archivos.** Cada respuesta es un único bloque de texto, normalmente Markdown con el código listo para copiar. Si tu cliente tiene herramientas para editar archivos (por ejemplo Claude Code), el asistente puede crearlos a partir de ese texto; si no, los copias tú.

## Flujo de trabajo típico

Un recorrido habitual para crear una app desde cero:

1. **Entender el concepto.** Busca en la documentación con `search-concepts` y lee el documento completo con `explain-concept`.
2. **Generar la app.** `scaffold-vtex-app` produce el `manifest.json` y los archivos iniciales de los builders elegidos.
3. **Completar el backend.** `scaffold-node-service` genera rutas y eventos concretos; `scaffold-graphql` genera el esquema y los resolvers.
4. **Armar la tienda.** `lookup-block-props` muestra las props de un block y `add-block` genera el fragmento para `blocks.jsonc`.
5. **Integrar con VTEX.** `lookup-vtex-api` da los endpoints REST y la autenticación de la API que necesites.
6. **Probar en VTEX.** Fuera del MCP: `vtex link` en un workspace de desarrollo, revisar y corregir lo generado.

### De la respuesta a una app linkeada

El servidor no ejecuta la VTEX CLI ni crea archivos: lo que sigue ocurre en tu terminal. Los comandos salen del concepto embarcado `vtex-io-vtex-cli-commands` (léelo con `explain-concept`) y de la sección "Next Steps" que devuelve `scaffold-vtex-app`:

```bash
mkdir -p acme.product-badge && cd acme.product-badge
# crea aquí cada archivo con el contenido que devolvió la herramienta
cd node && npm install && cd ..   # solo si la app tiene el builder node
vtex login <cuenta>
vtex workspace use <workspace-de-desarrollo>
vtex link
vtex browse
```

- El `vendor` es la cuenta VTEX dueña de la app, y una app tiene un único vendor aunque se instale en varias cuentas (concepto embarcado `vtex-io-manifest`). `scaffold-vtex-app` no lo valida: escribe el que le pases.
- `vtex publish`, `vtex deploy` y `vtex workspace promote` ya no tienen relación con el MCP: consulta el mismo concepto para el flujo completo.
- Las respuestas de las herramientas están en inglés porque los datos y las plantillas lo están. Puedes pedirle al asistente que te las explique en español; el código generado no cambia.

## Ejemplos de pedidos

### Crear una app

> Crea una app VTEX IO llamada `product-badge` del vendor `acme` con los builders store, react, node, graphql, messages y admin.

**Herramienta:** `scaffold-vtex-app` con `appName: "product-badge"`, `vendor: "acme"` y `builders: ["store", "react", "node", "graphql", "messages", "admin"]`.

La respuesta empieza así (extracto de una salida real). Fíjate en que `admin` aparece en la lista de builders, pero no genera ningún archivo en el árbol:

```text
# VTEX IO App Scaffold: `acme.product-badge@0.0.1`
**Builders:** store, react, node, graphql, messages, admin

## File Structure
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
...
```

Qué revisar:

- `appName` debe estar en kebab-case. La herramienta no lo valida: un nombre con espacios genera un componente TSX inválido.
- `version` es `0.0.1` si no la indicas, y `mustUpdateAt` sale con la fecha del día.
- Si pides `admin`, `pixel` o `docs`, aparecen en `builders` del manifest pero no se generan archivos para ellos.
- Con `react` y `store` juntos, el componente importa `vtex.css-handles`, pero esa dependencia no se añade al manifest. Añádela tú.

Detalles completos en [Herramientas-Apps-y-Backend](Herramientas-Apps-y-Backend).

### Crear un servicio Node con rutas y eventos

> Genera un servicio Node para `acme.orders-hook` con una ruta pública `GET /_v/order/:orderId` llamada `getOrder` y un handler `onOrderCreated` para el evento `order-created` de `vtex.orders-broadcast`. Memoria 512 y timeout 30.

**Herramienta:** `scaffold-node-service`.

Extracto real del `service.json` generado:

```json
{ "memory": 512, "timeout": 30, "minReplicas": 1, "maxReplicas": 2, "workers": 1,
  "routes": { "getOrder": { "path": "/_v/order/:orderId", "public": true } },
  "events": { "onOrderCreated": { "sender": "vtex.orders-broadcast", "keys": ["order-created"] } } }
```

Qué revisar:

- El `method` de cada ruta (por defecto `GET`) se usa en `node/index.ts`, no en `service.json`.
- La respuesta incluye una sección "Important: Policies". Las policies que tu servicio necesita (`outbound-access`, `ADMIN_DS`, etc.) las añades tú al `manifest.json`.
- `memory` y `timeout` se escriben tal cual: la herramienta no rechaza valores fuera de rango. Contrasta con `explain-concept` usando `vtex-io-service-json`.

### Crear un esquema GraphQL

> Arma el esquema GraphQL de `acme.reviews` con una query `reviewsByProduct(productId: ID!): [Review!]!` descrita como "List reviews" y una mutation `addReview(text: String!): Review`.

**Herramienta:** `scaffold-graphql`.

Extracto real:

```graphql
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

Qué revisar:

- Cada tipo no escalar (`Review`) se genera como stub con solo `id`. Completa los campos.
- Si no pides mutations, `type Mutation` queda vacío (solo un comentario). Añade una mutation o elimina el bloque.
- Los resolvers son stubs que lanzan `Not implemented`. La herramienta no conecta los resolvers al `Service` de `node/index.ts`.

### Consultar un block de Store Framework

> ¿Qué props acepta el `info-card`?

**Herramienta:** `lookup-block-props` con `blockName: "info-card"`.

Extracto real:

```text
# Block: `info-card`

**App:** `vtex.store-components@3.x`
**Category:** basic
**Description:** Displays a card with an image, headline, subheadline, and a call-to-action button

**Allowed children:** none (leaf block)

## Props

- **headline** `string` — optional
  Main heading text displayed on the card
...
```

Usa el nombre exacto del block. La búsqueda aproximada devuelve el primer block cuyo nombre contenga el texto: `flex-layout` y `layout` devuelven `flex-layout.row`. Blocks disponibles: `rich-text`, `info-card`, `flex-layout.row`, `flex-layout.col`, `shelf`, `image`.

### Generar un fragmento para blocks.jsonc

> Genera un `rich-text` con id `hero`, texto "# Hola" y alineación centrada.

**Herramienta:** `add-block` con `blockName: "rich-text"`, `blockId: "hero"` y `props: { "text": "# Hola", "textAlignment": "CENTER" }`.

Extracto real:

````text
Add the following to your `blocks.jsonc` file:

```jsonc
{
  "rich-text#hero": {
    "props": {
        "text": "# Hola",
        "textAlignment": "CENTER"
    }
}
}
```
````

Qué revisar:

- La sangría del fragmento sale irregular, pero el JSON es válido. Tu formateador lo arregla.
- La validación avisa de props desconocidas y de props obligatorias ausentes, pero **no** valida tipos ni valores enum: `textAlignment: "FOO"` pasa sin aviso.
- Si el block no está en la base, la respuesta empieza con `Warning: Block "..." not found in knowledge base` y el fragmento se genera sin validar.

Detalles en [Herramientas-Store-Framework](Herramientas-Store-Framework).

### Buscar en la documentación

> Busca en la documentación cómo funcionan las CSS Handles.

**Herramienta:** `search-concepts` con `query: "css handles"`. Devuelve hasta 5 resultados por defecto (10 como máximo), ordenados por puntuación, con un extracto de cada uno.

Extracto real con `maxResults: 3`:

```text
# Search Results for "css handles"
Found 65 matching concepts. Showing top 3:

## `vtex-io-css-handles` (score: 71)
...
> To read full content: use `explain-concept` with id `vtex-io-css-handles`
```

> Muéstrame el documento completo de `vtex-io-css-handles`.

**Herramienta:** `explain-concept` con `concept: "vtex-io-css-handles"`. Devuelve el Markdown completo, frontmatter incluido.

`explain-concept` necesita el ID exacto. Los IDs de VTEX IO llevan prefijo: `vtex-io-css-handles`, `vtex-io-workspaces`, `vtex-io-builders`, `vtex-io-service-json`. Nombres cortos como `css-handles` o `workspaces` no existen. Por eso conviene buscar primero con `search-concepts`.

Algunos documentos de la base no tratan de VTEX IO (por ejemplo los `marp-*`) y pueden aparecer en los primeros puestos. Ignóralos o refina la búsqueda.

### Buscar en los cursos

> ¿Qué dice el curso de servicios sobre `service.json`?

**Herramienta:** `search-courses` con `query: "service.json"` y `courseId: "service-course"`.

La búsqueda es por la frase completa, sin separar en palabras y sin distinguir mayúsculas. Devuelve hasta 5 extractos por curso, cada uno con 2 líneas antes y 5 después de la coincidencia. Para leer un curso entero, usa el resource `vtex://courses/{id}` (ver [Resources](Resources)).

IDs de curso: `onboarding`, `basic-blocks`, `layout-blocks`, `styles-course`, `store-block`, `service-course`, `calling-commerce-apis`, `admin`, `content-workflow`, `store-performance`.

### Consultar una API REST de VTEX

> ¿Qué endpoints tiene la API de Master Data?

**Herramienta:** `lookup-vtex-api` con `api: "master data"`.

Extracto real:

```text
# VTEX Master Data API v2
...
## Authentication

| Header | Description |
|--------|-------------|
| `X-VTEX-API-AppKey` | API key identifier. |
| `X-VTEX-API-AppToken` | API key secret token. |
```

Usa el nombre de la API sin palabras de relleno: `orders` devuelve la API de Orders, pero `orders api` devuelve Catalog, porque el fragmento `api` coincide con todas y la herramienta toma la primera en orden alfabético. APIs disponibles: `catalog`, `checkout`, `headless-cms`, `intelligent-search`, `license-manager`, `logistics`, `master-data`, `orders`, `payments-gateway`, `pricing`, `promotions-taxes`, `session-manager`.

Detalles en [Herramientas-Documentacion](Herramientas-Documentacion).

## Resumen: pedido y herramienta

| Si pides... | Se activa | Parámetros clave |
|---|---|---|
| Una app nueva con ciertos builders | `scaffold-vtex-app` | `appName`, `vendor`, `builders` |
| Un servicio Node con rutas o eventos | `scaffold-node-service` | `appName`, `vendor`, `routes`, `events` |
| Un esquema GraphQL con queries o mutations | `scaffold-graphql` | `appName`, `vendor`, `queries`, `mutations` |
| Las props de un block | `lookup-block-props` | `blockName` |
| Un fragmento para `blocks.jsonc` | `add-block` | `blockName`, `blockId`, `props`, `children` |
| Buscar un tema en la documentación | `search-concepts` | `query`, `maxResults` |
| Un documento completo por ID | `explain-concept` | `concept` |
| Buscar en los cursos | `search-courses` | `query`, `courseId` |
| Endpoints de una API REST de VTEX | `lookup-vtex-api` | `api` |

## Buenas prácticas

- **Trata lo generado como borrador.** Los scaffolds son plantillas escritas en el código del servidor. No se verificó que compilen ni que `vtex link` los acepte sin cambios. Revisa imports, tipos y el `manifest.json` antes de linkear.
- **Contrasta con la documentación embarcada.** Los valores por defecto de los scaffolds (por ejemplo `memory: 256`, `minReplicas: 1`, `maxReplicas: 2`) no siempre coinciden con lo que describe `vtex-io-service-json`. Si un valor importa, léelo con `explain-concept`.
- **Busca antes de pedir un documento.** `search-concepts` y después `explain-concept` evita la respuesta de "no encontrado", que devuelve la lista completa de 391 IDs.
- **Nombra el block o la API con precisión.** Las búsquedas aproximadas toman la primera coincidencia, no la más relevante.

Si una herramienta no responde lo que esperas, revisa [Solucion-de-problemas](Solucion-de-problemas).
