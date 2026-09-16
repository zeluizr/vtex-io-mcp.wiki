# Añadir conocimiento

Esta página explica cómo ampliar la base de conocimiento de `data/` con un block, un builder, un concepto o un curso: qué formato debe tener cada archivo, qué índice hay que actualizar, cómo lo carga [`src/knowledge/loader.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/knowledge/loader.ts) y cuándo hace falta reiniciar el servidor. Para ver qué hay hoy en cada carpeta, consulta [Base de conocimiento](Base-de-conocimiento).

## Reglas comunes

- **`data/` no se compila.** El loader resuelve la carpeta en tiempo de ejecución con `join(dirname(fileURLToPath(import.meta.url)), '..', '..', 'data')`, es decir, `<raíz del paquete>/data` tanto desde `src/knowledge/` como desde `build/knowledge/`. Añadir o editar un archivo de `data/` no exige `npm run build`.
- **Casi todo se cachea en memoria y nada se invalida.** Si el servidor ya leyó un archivo o un índice, no verá tus cambios hasta que lo reinicies. La única lectura sin caché es el listado de `data/concepts/`, por eso los conceptos nuevos aparecen solos. En la práctica: reinicia después de tocar `data/`.
- **Se publica solo.** `files` de `package.json` incluye `data`, así que todo lo que añadas viaja en el paquete de npm.
- **No hay variable de entorno** para apuntar a otra carpeta de datos.
- **Contenido en inglés.** Los datos existentes (props, descripciones, conceptos, cursos) están en inglés, igual que las descripciones de las herramientas, porque los consume el modelo.
- **Fuentes verificables.** Cada block y builder lleva un campo `documentation` con la URL de origen, y muchos conceptos llevan `source` en el frontmatter. Añade siempre la fuente: no inventes props ni valores por defecto.

## Resumen por tipo

| Tipo | Archivo | ¿Índice? | Quién lo usa | ¿Reiniciar? |
|---|---|---|---|---|
| Block | `data/blocks/<archivo>.json` | **Sí**, `data/blocks/_index.json` | `lookup-block-props`, `add-block` | Sí, si el índice ya se había cargado |
| Builder | `data/builders/<name>.json` | No | **Nadie hoy** | Sí, si ya se había leído |
| Concepto | `data/concepts/<id>.md` | No | `search-concepts`, `explain-concept`, `lookup-vtex-api` (si empieza con `vtex-api-`), `vtex://concepts` | No para archivos nuevos; sí para editar uno ya leído |
| Curso | `data/courses/<file>.md` | **Sí**, `data/courses/_index.json` | `search-courses`, `vtex://courses`, `vtex://courses/{id}` | **Sí, siempre** |

## Añadir un block

### 1. Crear el archivo JSON

Nombre libre, por convención el nombre del app o del block: `data/blocks/<nombre>.json`. La forma está definida por la interfaz `BlockData`:

```ts
export interface BlockData {
  blockName: string
  app: string
  version: string
  description: string
  category: string
  props: Array<{
    name: string
    type: string
    description: string
    required: boolean
    default: unknown
    enum?: string[]
  }>
  allowedChildren: string[]
  interface: { component: string; composition: string }
  examples: Array<{ description: string; code: Record<string, unknown> }>
  documentation: string
  variants?: Array<{ blockName: string; description: string; props: unknown[] }>
}
```

Qué campo lee cada herramienta, y por lo tanto qué pasa si lo dejas mal:

| Campo | `lookup-block-props` | `add-block` | Notas |
|---|---|---|---|
| `blockName` | título | — | Nombre principal del block. |
| `app`, `version` | `**App:** app@version` | `**Block:** app@version` | Por ejemplo, `vtex.rich-text` y `0.x`. |
| `description` | sí | sí | |
| `category` | sí | — | Valores actuales: `basic`, `layout`, `product`. |
| `props[].name`, `type`, `description` | sí | sí | `add-block` avisa de props que no estén en esta lista. |
| `props[].required` | `required` / `optional` | sí | `add-block` avisa si falta una prop con `required: true`. |
| `props[].default` | se muestra salvo que sea `null` | — | Usa `null` cuando no hay default documentado. |
| `props[].enum` | "Allowed values" | — | `add-block` **no** valida valores contra el enum. |
| `allowedChildren` | "Allowed children" (`none (leaf block)` si está vacío) | ver abajo | `["any"]` para layouts que aceptan cualquier hijo. |
| `examples[]` | se imprimen como bloques `jsonc` | — | `code` es el objeto tal como iría en `blocks.jsonc`. |
| `documentation` | sí | — | URL de la documentación oficial. |
| `variants[]` | sección Variants | — | Los `blockName` de las variantes cuentan para la búsqueda difusa. |
| `interface` | — | — | Está en el tipo, pero ninguna herramienta lo usa. |

Detalle de `add-block` con `allowedChildren`: si la lista no está vacía, su primer elemento no es `"any"` y la llamada no trae `children`, el snippet añade `"blocks": allowedChildren`. Hoy solo ocurre con `shelf`, que añade `["product-summary.shelf"]`. Pon en primer lugar el hijo que tenga sentido como valor por defecto.

Una prop real, de `data/blocks/rich-text.json`:

```json
{
  "name": "textPosition",
  "type": "enum",
  "description": "Text horizontal alignment",
  "required": false,
  "default": "LEFT",
  "enum": ["LEFT", "CENTER", "RIGHT"]
}
```

Un ejemplo real, del mismo archivo:

```json
{
  "description": "Centered heading",
  "code": {
    "rich-text#title": {
      "props": {
        "text": "# Our Store",
        "textPosition": "CENTER",
        "textAlignment": "CENTER",
        "font": "t-heading-1"
      }
    }
  }
}
```

Y cómo se declaran variantes, de `data/blocks/flex-layout.json` (extracto):

```json
{
  "blockName": "flex-layout.row",
  "app": "vtex.flex-layout",
  "version": "0.x",
  "category": "layout",
  "allowedChildren": ["any"],
  "variants": [
    {
      "blockName": "flex-layout.col",
      "description": "Vertical column variant — arranges children in a column",
      "props": [
        {
          "name": "horizontalAlign",
          "type": "enum",
          "description": "Horizontal alignment of children within the column",
          "enum": ["left", "center", "right"]
        }
      ]
    }
  ]
}
```

Ten en cuenta que las herramientas muestran y validan solo las `props` del block principal: las `props` de una variante no se usan para validar en `add-block`.

### 2. Registrar el block en `data/blocks/_index.json`

Este paso es **obligatorio**. El índice es un mapa plano `nombre de block → archivo`, y el loader solo carga los archivos que aparecen ahí (`loadAllBlocks` recorre los valores únicos del índice). Un JSON que no esté en el índice no existe para el servidor.

Estado actual del índice:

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

Añade una entrada para el block principal y **una por cada variante** que quieras encontrar por nombre exacto. Varias claves pueden apuntar al mismo archivo, como `flex-layout.row` y `flex-layout.col`.

### 3. Validar el JSON

El loader de blocks **no tiene manejo de errores**: `loadBlockIndex` y `loadBlock` hacen `JSON.parse` sin `try/catch`. Un índice mal formado, o una entrada que apunte a un archivo inexistente o con JSON inválido, hace fallar la llamada a `lookup-block-props` o `add-block`. Antes de probar:

```bash
node -e 'for (const f of require("fs").readdirSync("data/blocks")) JSON.parse(require("fs").readFileSync("data/blocks/" + f, "utf8")); console.log("ok")'
```

### 4. Reiniciar y probar

El índice se memoiza la primera vez que se usa. Reinicia el servidor y llama a `lookup-block-props` con el nombre exacto, y a `add-block` con una prop obligatoria ausente para comprobar el aviso.

Como referencia, esta es la salida real de una prueba hecha en una copia del repositorio con un block de prueba `link` (dos props, `href` obligatoria y `label` opcional; los datos del block se escribieron solo para la prueba y **no** se verificaron contra la documentación de `vtex.store-link`):

`add-block` con `{ "blockName": "link", "blockId": "promo", "props": { "label": "Promo" } }`:

````text
Warning: Required props not provided: `href`

Add the following to your `blocks.jsonc` file:

```jsonc
{
  "link#promo": {
    "props": {
        "label": "Promo"
    }
}
}
```

**Block:** `vtex.store-link@0.x`
**Description:** Renders a link to a store page or an external URL



**Available props:**
- `href` (string) **required** — Link URL
- `label` (string) — Link text
````

### 5. Actualizar las descripciones

La descripción de `lookup-block-props` en [`src/tools/index.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/index.ts) enumera ejemplos de blocks. No hace falta cambiarla por cada block, pero sí evitar que prometa blocks que no existen. Actualiza también la [Hoja de ruta](Hoja-de-ruta) y el README.

### Cuidado con la búsqueda difusa

Si el nombre pedido no coincide exacto con una clave del índice, `findBlock` recorre los blocks **en el orden de los archivos del índice** y devuelve el primero cuyo `blockName` o variante contenga el texto buscado (sin distinguir mayúsculas). Consecuencias al añadir blocks:

- El orden de las entradas en `_index.json` importa: un block añadido antes puede "robar" búsquedas parciales. Hoy `"layout"` devuelve `flex-layout.row`; si añades `slider-layout` delante en el índice, pasaría a devolver ese.
- Nombres cortos como `link` coinciden con cualquier block que contenga esa subcadena. Pide siempre por el nombre exacto en las pruebas.

## Añadir un builder

### Formato

`data/builders/<name>.json`, con el nombre del archivo **igual** al campo `name` (`loadBuilder(name)` lee `data/builders/${name}.json`). La interfaz es `BuilderData`:

```ts
export interface BuilderData {
  name: string
  version: string
  description: string
  folder: string
  requiredFiles: Array<{ path: string; description: string }>
  optionalFiles: Array<{ path: string; description: string }>
  keyPackages: Array<{ name: string; description: string }>
  examples: Record<string, unknown>
  relatedBuilders: string[]
  documentation: string
}
```

Extracto real de `data/builders/node.json`:

```json
{
  "name": "node",
  "version": "6.x",
  "description": "Build Node.js backend services that run on VTEX infrastructure. Supports HTTP routes, event handlers, scheduled tasks, and custom API clients via @vtex/api.",
  "folder": "/node",
  "requiredFiles": [
    {
      "path": "node/index.ts",
      "description": "Service entry point — exports a Service instance from @vtex/api"
    },
    {
      "path": "node/service.json",
      "description": "Service configuration: routes, events, memory, timeout, replicas"
    }
  ]
}
```

Los archivos actuales tienen claves extra que no están en la interfaz: `store.json` añade `blocksJsoncSchema`, `interfacesSchema` y `routesSchema`, y `node.json` añade `serviceJsonSchema` y `contextType`. Se permiten (el JSON se lee sin validar), pero ningún código las lee.

### Cómo se carga

- `loadBuilder(name)` lee el archivo, lo cachea y devuelve `null` si falta o es inválido.
- `loadAllBuilders()` lista los `.json` de la carpeta y llama a `loadBuilder` para cada uno. Un JSON inválido mete un `null` en el resultado, y `findBuilder` / `listAvailableBuilders` fallarían al leer `.name` de ese `null`. Valida el JSON antes de probar.
- No hay índice: basta con dejar el archivo en la carpeta.

### Lo que hay que saber antes de invertir tiempo

**Hoy ninguna herramienta ni ningún resource lee `data/builders/`.** `findBuilder` y `listAvailableBuilders` existen en `src/knowledge/search.ts`, pero nada los importa. Un builder nuevo en `data/` no cambia ninguna respuesta del servidor hasta que se conecte a algo:

- una herramienta como el ejemplo `lookup-builder` de [Añadir una herramienta](Anadir-una-herramienta);
- o el resource planeado `vtex://builders/{name}` (ver [Hoja de ruta](Hoja-de-ruta)).

Tampoco afecta a `scaffold-vtex-app`: esa herramienta tiene su propia tabla `BUILDER_VERSIONS` y su propio `z.enum` de builders escritos en [`src/tools/scaffold-vtex-app.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/scaffold-vtex-app.ts). Para que acepte un builder nuevo hay que cambiar ese archivo.

## Añadir un concepto

### Formato

`data/concepts/<id>.md`. El **ID es el nombre del archivo** sin `.md`: es lo que se pasa a `explain-concept` y lo que aparece en `vtex://concepts/{conceptId}`.

- El frontmatter YAML es **opcional** y el loader **no lo interpreta**: el archivo se sirve tal cual, frontmatter incluido. Hoy 164 de los 391 conceptos lo tienen.
- Si lo pones, las claves más usadas son `title`, `source` y `slug`. Ejemplo real de `vtex-io-css-handles.md`:

```markdown
---
title: "CSS Handles for Store Customization"
slug: "vtex-io-documentation-using-css-handles-for-store-customization"
source: "https://developers.vtex.com/docs/guides/vtex-io-documentation-using-css-handles-for-store-customization"
---

CSS handles are unique identifiers assigned to HTML elements that allow you to target and add CSS classes to a component within your Store Theme.
```

### Cómo elegir el ID

El ID influye directamente en la búsqueda y en cómo se agrupa en el índice:

- **Usa un prefijo de área.** `vtex://concepts` agrupa por los dos primeros segmentos separados por `-` (`vtex-io`, `vtex-api`, `known-issue`, `content-portal`...). Un ID de un solo segmento queda en un grupo raro, como `authentication-`.
- **Pon las palabras clave en el ID.** `search-concepts` suma **+10** por cada término de la consulta que aparezca en el ID y solo **+1** por cada aparición en el contenido. Un concepto sobre CSS Handles con `css-handles` en el ID sale arriba.
- **Referencias de API REST: prefijo `vtex-api-`.** `lookup-vtex-api` solo considera los IDs que empiezan así, y muestra el nombre sin el prefijo (`vtex-api-master-data` → `master-data`). Como devuelve la primera coincidencia en orden alfabético, un ID nuevo puede cambiar qué API devuelve una consulta ambigua.
- **Kebab-case, sin espacios ni puntos.** El ID se usa en URIs y en rutas de archivo.

### Cómo se carga

- `listConcepts()` hace `readdirSync` en cada llamada y **no se cachea**: un archivo nuevo aparece sin reiniciar en `search-concepts`, `explain-concept`, `lookup-vtex-api`, el índice `vtex://concepts` y el listado del template `vtex://concepts/{conceptId}`.
- `loadConcept(id)` sí cachea el contenido: si editas un concepto que ya se leyó (y `search-concepts` lee **todos** en la primera búsqueda), necesitas reiniciar.

Prueba real en una copia del repositorio: con el servidor ya arrancado, `search-concepts` con `{ "query": "zzprueba" }` respondió "No concepts found". Después se creó `data/concepts/vtex-io-zzprueba.md` (un frontmatter con `title: "Prueba"` y el texto "Concepto zzprueba para la wiki.") y, sin reiniciar, la misma llamada respondió:

```text
# Search Results for "zzprueba"
Found 1 matching concepts. Showing top 1:

## `vtex-io-zzprueba` (score: 11)

---
title: "Prueba"
---

Concepto zzprueba para la wiki.

> To read full content: use `explain-concept` with id `vtex-io-zzprueba`
```

El score 11 es +10 por aparecer en el ID y +1 por aparecer una vez en el contenido.

### Qué más actualizar

El total de conceptos está **escrito a mano** en dos sitios y deja de coincidir en cuanto añades uno:

- la descripción de `search-concepts` en [`src/tools/index.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/index.ts) (`Search across 391 VTEX documentation files...`);
- la descripción del resource `vtex://concepts` en [`src/resources/concepts.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/resources/concepts.ts) (`391 files covering builders, APIs, ...`).

El texto del índice `vtex://concepts` sí calcula el total en tiempo de ejecución.

### Qué no añadir

La carpeta ya contiene documentos ajenos al desarrollo en VTEX IO (por ejemplo, `marp-sisyphus-plans-vtex-marp-template`) que aparecen en los resultados de búsqueda y desplazan a los relevantes: con "css handles" ese documento sale segundo. Antes de añadir un `.md`, comprueba que sirve para desarrollar en VTEX IO.

## Añadir un curso

### 1. Crear el Markdown

`data/courses/<file>.md`. El loader no exige estructura, pero todos los cursos actuales siguen esta convención, que conviene mantener:

```markdown
# Services

**Course ID:** service-course
**Description:** Learn how to build VTEX IO backend services using the Node.js builder.

## Overview

...

## Step 01 — Services in VTEX IO

...
```

`search-courses` busca línea por línea y devuelve de 2 líneas antes a 5 después de cada coincidencia, con un máximo de 5 extractos por curso. Párrafos cortos y encabezados descriptivos dan mejores extractos que bloques largos.

### 2. Registrar el curso en `data/courses/_index.json`

Obligatorio: sin entrada en el índice el curso no existe para el servidor. Formato real de una entrada:

```json
{
  "id": "onboarding",
  "title": "Onboarding",
  "description": "Get started with VTEX IO development — environment setup, tooling, and learning path.",
  "file": "onboarding.md",
  "order": 1,
  "steps": [
    "Introduction and Environment Setup",
    "Technical Requirements",
    "Learning Flow"
  ],
  "tags": ["setup", "cli", "getting-started"]
}
```

| Campo | ¿Lo usa el código? | Para qué |
|---|---|---|
| `id` | sí | URI `vtex://courses/{id}`, nombre del resource `vtex-course-{id}` y filtro `courseId` de `search-courses`. Kebab-case. |
| `title` | sí | Encabezados de `search-courses` y del índice `vtex://courses`. |
| `description` | sí | Índice y descripción del resource. |
| `file` | sí | Ruta relativa a `data/courses/`. |
| `steps` | sí, se imprime | La interfaz `CourseEntry` lo declara como `number`, pero los cursos actuales usan un array de strings, y el índice lo imprime unido por comas (`[Introduction and Environment Setup,Technical Requirements,Learning Flow steps]`). Mantén el array por coherencia con los demás hasta que se corrija el tipo. |
| `order`, `tags` | no | Metadatos; el orden real es el del array. |

El objeto raíz también tiene `totalCourses` y `lastUpdated`. El código no los lee, pero actualízalos para que el archivo no mienta.

El orden de los cursos en el array es el orden en que `search-courses` devuelve resultados y el orden del índice `vtex://courses`: no hay ranking.

### 3. Reiniciar el servidor

Aquí el reinicio es imprescindible por dos motivos:

- `loadCourseIndex()` memoiza el índice (y si falla al leerlo, memoiza una lista vacía).
- Los resources `vtex://courses/{id}` se registran **en un bucle al arrancar**, a partir del índice. Un curso añadido después no tiene resource hasta el siguiente arranque.

### 4. Actualizar la descripción de `search-courses`

La descripción de la herramienta en [`src/tools/index.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/index.ts) enumera los IDs de curso. La búsqueda funciona igual sin tocarla, pero el modelo usa esa lista para elegir `courseId`. Hoy ya le falta `onboarding`.

## Después de añadir conocimiento

1. Valida los JSON.
2. Reinicia el servidor y prueba en el Inspector (ver [Desarrollo](Desarrollo)).
3. Actualiza los conteos de [Base de conocimiento](Base-de-conocimiento), la [Hoja de ruta](Hoja-de-ruta) y el README.
4. Añade una línea en `[No publicado]` de `CHANGELOG.md`.
5. PR contra `dev` (ver [Ramas y publicación](Ramas-y-publicacion)).

Sobre los scripts de ingestión: `package.json` declara `ingest:courses` e `ingest:apps`, pero la carpeta `scripts/` no existe. Hoy todo el contenido de `data/` se añade a mano.
