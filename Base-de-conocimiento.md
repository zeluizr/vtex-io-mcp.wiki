# Base de conocimiento

Esta página describe la carpeta `data/`, la base de conocimiento que va dentro del paquete npm: qué contiene cada subcarpeta, el esquema de sus archivos, cuántos hay y qué parte del servidor los usa. Si lo que quieres es añadir contenido, la guía paso a paso está en [Añadir conocimiento](Anadir-conocimiento).

## Por qué el conocimiento va embarcado

`vtex-io-mcp` no tiene base de datos ni llama a APIs externas. Todo lo que responde sale de archivos JSON y Markdown que se publican junto al código compilado (`"files": ["build", "data"]` en [package.json](https://github.com/zeluizr/vtex-io-mcp/blob/main/package.json)). Esto trae tres consecuencias prácticas:

- Funciona sin conexión y sin credenciales.
- Las respuestas son deterministas: la misma consulta devuelve lo mismo en cualquier máquina con la misma versión.
- Actualizar el conocimiento implica publicar una versión nueva del paquete.

Los archivos se leen **en tiempo de ejecución**, no se compilan. Cambiar algo en `data/` no requiere `npm run build`, aunque puede requerir reiniciar el servidor por la caché (ver [Carga y caché](#carga-y-caché)).

## Resumen

| Carpeta | Contenido | Tamaño en disco | Quién la usa |
|---|---|---|---|
| `data/blocks/` | `_index.json` y 5 archivos de block (6 nombres de block) | 24K | `lookup-block-props`, `add-block` |
| `data/builders/` | 2 archivos (`node.json`, `store.json`) | 12K | Nadie por ahora (ver [Builders](#databuilders)) |
| `data/concepts/` | 391 archivos `.md` | 2,1M | `search-concepts`, `explain-concept`, `lookup-vtex-api`, resources `vtex://concepts` |
| `data/courses/` | `_index.json` y 10 archivos `.md` | 132K | `search-courses`, resources `vtex://courses` |

Con `npm pack --dry-run`, el paquete completo tiene 485 archivos, 490.3 kB comprimido y 1.7 MB descomprimido.

El plan original del proyecto también incluía `data/apis/`, `data/templates/`, `data/dependencies/` y `data/policies/`. **Ninguna de esas carpetas existe.** Lo que existe en su lugar:

- La referencia de APIs sale de los 12 conceptos `vtex-api-*`.
- Las plantillas de los scaffolds están escritas directamente en el código TypeScript de cada herramienta.

Ver [Hoja de ruta](Hoja-de-ruta).

## `data/blocks/`

Catálogo de blocks nativos de Store Framework, con sus props y ejemplos.

### El índice `_index.json`

Es un mapa plano de nombre de block a archivo. Varios nombres pueden apuntar al mismo archivo, que es como se representan las variantes:

```json
{
  "rich-text": "rich-text.json",
  "info-card": "info-card.json",
  "flex-layout.row": "flex-layout.json",
  "flex-layout.col": "flex-layout.json",
  "shelf": "shelf.json",
  "image": "image.json"
}
```

El índice es la **única** puerta de entrada: el loader solo carga los archivos que aparecen ahí. Un JSON que esté en la carpeta sin entrada en el índice nunca se lee.

### Blocks disponibles

| Archivo | `blockName` | `app` | `version` | `category` | Props | `allowedChildren` | Ejemplos |
|---|---|---|---|---|---|---|---|
| `rich-text.json` | `rich-text` | `vtex.rich-text` | `0.x` | basic | 6 | `[]` | 2 |
| `info-card.json` | `info-card` | `vtex.store-components` | `3.x` | basic | 11 | `[]` | 2 |
| `flex-layout.json` | `flex-layout.row` (variante `flex-layout.col`) | `vtex.flex-layout` | `0.x` | layout | 9 | `["any"]` | 2 |
| `shelf.json` | `shelf` | `vtex.shelf` | `1.x` | product | 11 | `["product-summary.shelf"]` | 2 |
| `image.json` | `image` | `vtex.store-components` | `3.x` | basic | 11 | `[]` | 2 |

### Esquema de un block

Corresponde a la interfaz `BlockData` de [src/knowledge/loader.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/knowledge/loader.ts).

| Campo | Tipo | Uso real |
|---|---|---|
| `blockName` | string | Nombre principal. Se usa en la búsqueda difusa y en los títulos. |
| `app` | string | App de VTEX que provee el block, por ejemplo `vtex.rich-text`. |
| `version` | string | Rango de versión mayor, por ejemplo `0.x`. |
| `description` | string | Texto descriptivo. |
| `category` | string | `basic`, `layout` o `product` en los datos actuales. |
| `props` | array | Ver la tabla siguiente. |
| `allowedChildren` | string[] | `[]` para blocks hoja, `["any"]` o una lista concreta. `add-block` copia la lista completa a `blocks` cuando no se pasan children y el primer valor no es `any`. |
| `interface` | `{ component, composition }` | Está en el tipo y en los datos, pero ninguna herramienta lo lee. |
| `examples` | `{ description, code }[]` | `code` es un objeto JSONC listo para `blocks.jsonc`. |
| `documentation` | string | URL de la documentación oficial. |
| `variants` | `{ blockName, description, props }[]` | Opcional. Solo lo usa `flex-layout.json`. |

Cada elemento de `props`:

| Campo | Tipo | Notas |
|---|---|---|
| `name` | string | Nombre de la prop. `add-block` lo usa para avisar de props desconocidas. |
| `type` | string | Texto libre: `string`, `enum`, `string \| string[]`, etc. No se valida. |
| `description` | string | |
| `required` | boolean | `add-block` avisa si falta una prop obligatoria. |
| `default` | cualquiera | `lookup-block-props` omite el default cuando vale `null`. |
| `enum` | string[] | Opcional. Se muestra como "Allowed values", pero no se valida. |

Ejemplo real, fragmento de `data/blocks/rich-text.json`:

```json
{
  "blockName": "rich-text",
  "app": "vtex.rich-text",
  "version": "0.x",
  "description": "Renders text content using Markdown syntax, supporting headings, bold, italic, links, and more",
  "category": "basic",
  "props": [
    {
      "name": "text",
      "type": "string",
      "description": "Text written in Markdown",
      "required": false,
      "default": ""
    },
    {
      "name": "textPosition",
      "type": "enum",
      "description": "Text horizontal alignment",
      "required": false,
      "default": "LEFT",
      "enum": ["LEFT", "CENTER", "RIGHT"]
    }
  ],
  "allowedChildren": [],
  "interface": {
    "component": "RichText",
    "composition": "blocks"
  },
  "documentation": "https://developers.vtex.com/docs/apps/vtex.rich-text"
}
```

(Se omitieron 4 props y los `examples`.)

Así se ve un ejemplo con varios blocks encadenados, del inicio del primer ejemplo de `flex-layout.json`:

```json
{
  "description": "Two-column layout with rich text and image",
  "code": {
    "flex-layout.row#hero": {
      "children": ["flex-layout.col#text", "flex-layout.col#image"]
    },
    "flex-layout.col#text": {
      "props": { "width": "50%" },
      "children": ["rich-text#headline"]
    }
  }
}
```

Cómo aprovechan estos datos las herramientas está en [Herramientas de Store Framework](Herramientas-Store-Framework).

## `data/builders/`

Referencia de los builders de VTEX IO. Hay dos archivos: `store.json` (versión `0.x`, carpeta `/store`) y `node.json` (versión `6.x`, carpeta `/node`).

**Hoy ninguna herramienta ni resource consume estos archivos.** El loader tiene `loadBuilder`, `loadAllBuilders`, `findBuilder` y `listAvailableBuilders`, pero nada fuera de `src/knowledge/` las importa. `scaffold-vtex-app` tampoco los usa: tiene su propia tabla de versiones de builders en el código. Los archivos existen como base para funciones planeadas, por ejemplo un resource `vtex://builders/{name}` (ver [Hoja de ruta](Hoja-de-ruta)).

### Esquema de un builder

La interfaz `BuilderData` define los campos comunes:

| Campo | Tipo | Ejemplo en `node.json` |
|---|---|---|
| `name` | string | `node` |
| `version` | string | `6.x` |
| `description` | string | |
| `folder` | string | `/node` |
| `requiredFiles` | `{ path, description }[]` | `node/index.ts`, `node/package.json`, `node/service.json`, `node/tsconfig.json` |
| `optionalFiles` | `{ path, description }[]` | |
| `keyPackages` | `{ name, description }[]` | `@vtex/api` |
| `examples` | objeto | claves `minimalService`, `serviceWithRoutes` |
| `relatedBuilders` | string[] | `["graphql"]` |
| `documentation` | string | `https://developers.vtex.com/docs/guides/vtex-io-documentation-service` |

Cada archivo también trae claves propias que **no** están en la interfaz:

- `store.json`: `blocksJsoncSchema`, `interfacesSchema`, `routesSchema`.
- `node.json`: `serviceJsonSchema`, `contextType`.

Fragmento real de `serviceJsonSchema` en `node.json`:

```json
{
  "description": "service.json configures routes, events, memory, timeout, and replica settings",
  "fields": {
    "memory": "Memory in MB. Default: 256. Max: 512.",
    "timeout": "Request timeout in seconds. Default: 10."
  }
}
```

Estos valores no coinciden con el concepto `vtex-io-service-json`, que habla de "Default: 128, maximum: 1024" para `memory`. Cuál de los dos es correcto para la plataforma no se verificó en este proyecto. Mientras no se aclare, conviene tomar la documentación oficial enlazada en `source` como referencia.

## `data/concepts/`

Es la parte más grande de la base: 391 documentos Markdown con guías de VTEX IO, referencias de APIs REST, known issues, contenido del help center y otros materiales.

### Formato

- **El ID es el nombre del archivo sin `.md`.** No hay índice: el loader lista el directorio.
- **Frontmatter opcional.** 164 archivos empiezan con un bloque `---`; los otros 227 no lo tienen. El servidor **no lo interpreta**: lo entrega junto con el resto del texto.
- Las claves de frontmatter más frecuentes son `title`, `source`, `slug`, `createdAt`, `updatedAt`, `category`, `hidden`, `status`, `originalPath` e `id`.

Ejemplo real, inicio de `data/concepts/vtex-io-css-handles.md`:

```markdown
---
title: "CSS Handles for Store Customization"
slug: "vtex-io-documentation-using-css-handles-for-store-customization"
source: "https://developers.vtex.com/docs/guides/vtex-io-documentation-using-css-handles-for-store-customization"
---

CSS handles are unique identifiers assigned to HTML elements that allow you to target and add CSS classes to a component within your Store Theme.
```

### Distribución por prefijo

Los prefijos de dos segmentos son los mismos que usa el resource `vtex://concepts` para agrupar (ver [Resources](Resources)). En total hay 165 grupos distintos.

| Prefijo | Archivos |
|---|---|
| `vtex-io` | 68 |
| `content-portal` | 33 |
| `known-issue` | 30 |
| `external-marketplace` | 15 |
| `vtex-api` | 12 |
| `brand-ui` | 12 |
| `erp-integration` | 10 |
| `helpcenter-site` | 9 |
| `tax-services` | 6 |
| `search-protocol` | 5 |

### Los conceptos `vtex-api-*`

`lookup-vtex-api` solo usa los archivos cuyo ID empieza con `vtex-api-`. Hay 12:

`vtex-api-catalog`, `vtex-api-checkout`, `vtex-api-headless-cms`, `vtex-api-intelligent-search`, `vtex-api-license-manager`, `vtex-api-logistics`, `vtex-api-master-data`, `vtex-api-orders`, `vtex-api-payments-gateway`, `vtex-api-pricing`, `vtex-api-promotions-taxes`, `vtex-api-session-manager`.

Son referencias REST: URLs base, autenticación y tablas de endpoints por tag. No describen clients de `@vtex/api`.

### IDs reales frente a nombres cortos

Los conceptos centrales de VTEX IO llevan el prefijo `vtex-io-`: `vtex-io-builders`, `vtex-io-css-handles`, `vtex-io-workspaces`, `vtex-io-service-json`, `vtex-io-interfaces`, `vtex-io-clients`, `vtex-io-vtex-cli-commands`. Los nombres cortos del plan original (`css-handles`, `workspaces`, `builders`) **no existen** como archivos. Si `explain-concept` responde "not found", el problema suele ser ese: busca primero con `search-concepts` para dar con el ID exacto.

### Contenido ajeno a VTEX IO

Algunos archivos no son documentación de VTEX IO y aparecen en los resultados de búsqueda:

- `marp-readme`, `marp-vtex-template`, `marp-sisyphus-drafts-vtex-marp-template`, `marp-sisyphus-plans-vtex-marp-template`
- `docsearch-scraper-*`
- `ai-docs-reviewer-readme`, `ai-grammar-reviewer-action`, `docs-in-tickets-readme`

Hacen ruido en el ranking. Por ejemplo, con la consulta `css handles`, `marp-sisyphus-plans-vtex-marp-template` sale en segundo lugar (score 52), detrás de `vtex-io-css-handles` (score 71). Tamaños extremos: el más pequeño es `docsearch-scraper-deployer-readme.md` (107 bytes) y el mayor `marp-sisyphus-plans-vtex-marp-template.md` (54324 bytes).

## `data/courses/`

Diez cursos oficiales de VTEX IO convertidos a Markdown, más un índice.

### El índice `_index.json`

```json
{
  "courses": [ ... ],
  "totalCourses": 10,
  "lastUpdated": "2026-03-14"
}
```

Cada curso tiene esta forma (entrada real de `service-course`):

```json
{
  "id": "service-course",
  "title": "Services",
  "description": "Learn how to build VTEX IO backend services using the Node.js builder.",
  "file": "service-course.md",
  "order": 6,
  "steps": [
    "Services in VTEX IO",
    "Boilerplate Overview",
    "Event Handling",
    "Custom Clients (Analytics)",
    "Using Clients in Event Handlers",
    "Master Data Client",
    "GraphQL Implementation",
    "Testing with GraphiQL"
  ],
  "tags": ["node", "backend", "service", "events", "clients", "master-data", "graphql", "resolvers"]
}
```

| Campo | ¿Lo lee el código? | Notas |
|---|---|---|
| `id` | Sí | Forma la URI `vtex://courses/<id>` y se usa como filtro `courseId` de `search-courses`. |
| `title` | Sí | |
| `description` | Sí | |
| `file` | Sí | Nombre del `.md` dentro de `data/courses/`. |
| `steps` | Sí, en el índice de cursos | El tipo `CourseEntry` lo declara como `number`, pero en los datos es `string[]`. Por eso el resource `vtex://courses` imprime los pasos unidos por comas. |
| `order`, `tags` | No | Los cursos salen en el orden del array, no en el de `order`. |
| `totalCourses`, `lastUpdated` | No | Informativos. |

### Cursos disponibles

| `id` | `title` | Archivo |
|---|---|---|
| `onboarding` | Onboarding | `onboarding.md` |
| `basic-blocks` | Basic Blocks | `basic-blocks.md` |
| `layout-blocks` | Complex Layouts | `layout-blocks.md` |
| `styles-course` | Making Your Store Unique | `styles-course.md` |
| `store-block` | Custom Blocks | `store-block.md` |
| `service-course` | Services | `service-course.md` |
| `calling-commerce-apis` | Calling Commerce APIs | `calling-commerce-apis.md` |
| `admin` | Admin Applications | `admin.md` |
| `content-workflow` | Site Editor and Content | `content-workflow.md` |
| `store-performance` | Improving Performance | `store-performance.md` |

Los `.md` suman 4310 líneas. Siguen una convención común que el loader **no exige**: `# Título`, `**Course ID:**`, `**Description:**` y secciones `## Step NN — ...`.

## Carga y caché

La capa `knowledge` (ver [Arquitectura](Arquitectura)) resuelve la carpeta con `join(__dirname, '..', '..', 'data')`, donde `__dirname` sale de `dirname(fileURLToPath(import.meta.url))`. Desde `build/knowledge/loader.js` eso apunta a la raíz del paquete, tanto en el repositorio como instalado con npm o `npx`. No hay variable de entorno para usar otra carpeta.

| Tipo | Función | Caché | Errores |
|---|---|---|---|
| Índice de blocks | `loadBlockIndex` | Memoizado para siempre | **Lanza excepción** si falta o es JSON inválido |
| Block | `loadBlock`, `loadAllBlocks` | Por nombre de archivo | **Lanza excepción** si falta o es JSON inválido |
| Builder | `loadBuilder` | Por nombre | Devuelve `null` |
| Índice de cursos | `loadCourseIndex` | Memoizado, incluso si falló (queda vacío) | Usa `{ courses: [] }` |
| Curso | `loadCourseContent` | Por ID | Devuelve `null` |
| Lista de conceptos | `listConcepts` | **Sin caché**: lee el directorio en cada llamada | Devuelve `[]` |
| Concepto | `loadConcept` | Por ID, sin invalidación | Devuelve `null` |

En la práctica:

- **Conceptos nuevos** aparecen solos, sin reiniciar.
- **Blocks, cursos y archivos ya leídos** requieren reiniciar el servidor para ver cambios.
- **Un JSON de block roto** hace que la excepción escape del handler. El SDK la atrapa y devuelve un resultado con `isError: true` y el mensaje del error de parseo (por ejemplo `Expected property name or '}' in JSON at position 2 (line 1 column 3)`). Se probó rompiendo `shelf.json` en una copia del paquete: fallan la búsqueda de ese block y toda búsqueda que pase por la coincidencia parcial o termine en "not found" (porque `loadAllBlocks` lee todos los archivos), mientras que los nombres exactos de los demás blocks siguen funcionando. Si el roto es `_index.json`, fallan las dos herramientas para cualquier block. Valida el JSON antes de publicar.

## Números escritos a mano

El total de conceptos (391) aparece escrito en dos textos del código:

- La descripción del resource `vtex://concepts`, en [src/resources/concepts.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/resources/concepts.ts).
- La descripción de la herramienta `search-concepts`, en [src/tools/index.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/index.ts).

La descripción de `search-courses` también enumera los cursos a mano y omite `onboarding`. Si cambias la cantidad de archivos en `data/`, actualiza esos textos.

## Ver también

- [Añadir conocimiento](Anadir-conocimiento): paso a paso para añadir blocks, builders, conceptos y cursos.
- [Resources](Resources): cómo se exponen conceptos y cursos por URI.
- [Herramientas](Herramientas): qué herramienta consulta cada parte de la base.
