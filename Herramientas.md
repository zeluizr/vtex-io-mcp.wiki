# Herramientas

Esta página es el índice de las 9 herramientas (tools) MCP que expone `vtex-io-mcp`. Aquí encuentras qué hace cada una en una línea, en qué página está su referencia completa y el comportamiento que todas comparten: validación de entrada, formato de respuesta y manejo de errores.

## Índice

| Herramienta | Qué hace | Referencia |
|---|---|---|
| `scaffold-vtex-app` | Genera `manifest.json` y los archivos iniciales de una app para los builders elegidos. | [Apps y backend](Herramientas-Apps-y-Backend#scaffold-vtex-app) |
| `scaffold-node-service` | Genera la carpeta `node/`: `service.json`, `index.ts`, clients y un middleware por ruta HTTP o evento. | [Apps y backend](Herramientas-Apps-y-Backend#scaffold-node-service) |
| `scaffold-graphql` | Genera `graphql/schema.graphql` y stubs de resolvers en TypeScript para queries y mutations. | [Apps y backend](Herramientas-Apps-y-Backend#scaffold-graphql) |
| `lookup-block-props` | Devuelve las props, variantes, ejemplos y el enlace a la documentación de un block de Store Framework. | [Store Framework](Herramientas-Store-Framework#lookup-block-props) |
| `add-block` | Genera un fragmento JSONC para `blocks.jsonc` y avisa de props desconocidas u obligatorias que faltan. | [Store Framework](Herramientas-Store-Framework#add-block) |
| `search-concepts` | Busca por palabras clave en los 391 documentos de `data/concepts` y devuelve resultados ordenados por puntaje. | [Documentación](Herramientas-Documentacion#search-concepts) |
| `explain-concept` | Devuelve el documento completo de un concepto a partir de su ID exacto. | [Documentación](Herramientas-Documentacion#explain-concept) |
| `search-courses` | Busca una frase en los 10 cursos embarcados y devuelve extractos con contexto. | [Documentación](Herramientas-Documentacion#search-courses) |
| `lookup-vtex-api` | Devuelve la referencia REST (endpoints, autenticación) de una de las 12 APIs de VTEX incluidas. | [Documentación](Herramientas-Documentacion#lookup-vtex-api) |

El registro de todas está en [`src/tools/index.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/index.ts). Cada herramienta vive en su propio archivo dentro de [`src/tools/`](https://github.com/zeluizr/vtex-io-mcp/tree/main/src/tools), que exporta un esquema zod y un handler.

## Por grupo

- **[Herramientas de apps y backend](Herramientas-Apps-y-Backend):** generan código. No escriben en disco: devuelven los archivos como texto Markdown y es el cliente (o tú) quien los crea.
- **[Herramientas de Store Framework](Herramientas-Store-Framework):** trabajan sobre el catálogo de blocks de `data/blocks`. Hoy tiene 6 nombres de block: `rich-text`, `info-card`, `flex-layout.row`, `flex-layout.col`, `shelf` e `image`.
- **[Herramientas de documentación](Herramientas-Documentacion):** consultan la documentación y los cursos que viajan en el paquete. No hacen llamadas de red.

## Comportamiento común

### Formato de la respuesta

Todas las herramientas devuelven un único bloque de texto:

```json
{ "content": [{ "type": "text", "text": "..." }] }
```

El texto es Markdown en inglés (títulos, listas y bloques de código). No hay `structuredContent`. Por eso las salidas se pensaron para que el modelo las lea y las adapte, no para parsearlas con un programa.

### Validación de entrada

La validación la hace el SDK de MCP con zod **antes** de llamar al handler. En `tools/list`, cada herramienta publica un `inputSchema` JSON Schema (draft-07) con `additionalProperties: false`.

Si un argumento tiene el tipo equivocado o falta uno obligatorio, la respuesta no es un error JSON-RPC. Es un `result` con `isError: true` y un texto como este (salida real de `lookup-block-props` sin argumentos):

```
MCP error -32602: Input validation error: Invalid arguments for tool lookup-block-props: [
  {
    "code": "invalid_type",
    "expected": "string",
    "received": "undefined",
    "path": [
      "blockName"
    ],
    "message": "Required"
  }
]
```

La validación solo cubre tipos, campos obligatorios y enums. Los límites que aparecen en las descripciones, como "kebab-case" o "max: 512", **no** se aplican. Los detalles están en cada página.

### "No encontrado" no es un error

Cuando un block, concepto, curso o API no existe, la herramienta responde con texto normal, **sin** `isError`, y en general incluye la lista de valores disponibles. Ejemplo real de `lookup-vtex-api` con `"gift card"`:

```
No API found matching "gift card".

Available APIs:
  - catalog
  - checkout
  - headless-cms
  ...
```

Un cliente que solo mira `isError` no distingue un resultado válido de un "no encontrado": hay que leer el texto.

### Herramienta inexistente

Llamar a un nombre que no está registrado devuelve `isError: true` con el texto:

```
MCP error -32602: Tool no-existe not found
```

## Combinaciones habituales

| Objetivo | Secuencia |
|---|---|
| Empezar una app con frontend y backend | `scaffold-vtex-app` → `scaffold-node-service` (rutas y eventos concretos) → `scaffold-graphql` (queries y mutations concretas) |
| Armar una sección de la home | `lookup-block-props` para ver props y ejemplos → `add-block` para cada block |
| Entender un tema | `search-concepts` para encontrar el ID → `explain-concept` con ese ID |
| Seguir un curso paso a paso | `search-courses` para ubicar el tema → leer el curso completo con el resource `vtex://courses/{id}` (ver [Resources](Resources)) |
| Integrar una API REST de VTEX | `lookup-vtex-api` con el nombre de la API |

`scaffold-vtex-app` ya genera una carpeta `node/` y una `graphql/` mínimas. `scaffold-node-service` y `scaffold-graphql` generan versiones más completas de esas mismas carpetas, a partir de rutas, eventos, queries y mutations concretos.

## Ver también

- [Uso](Uso): pedidos en lenguaje natural y qué herramienta activa cada uno.
- [Base de conocimiento](Base-de-conocimiento): de dónde salen los datos que consultan estas herramientas.
- [Añadir una herramienta](Anadir-una-herramienta): cómo registrar una nueva.
