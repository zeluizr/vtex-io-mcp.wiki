# Herramientas Documentación

Esta página es la referencia de las cuatro herramientas que consultan la documentación embarcada en el paquete: `search-concepts`, `explain-concept`, `search-courses` y `lookup-vtex-api`. Explica los parámetros, cómo busca y ordena cada una, cómo son sus salidas reales y qué resultados inesperados conviene conocer.

Ninguna hace llamadas de red. Todas leen archivos Markdown de `data/concepts/` y `data/courses/` desde el disco y los guardan en memoria después de la primera lectura. Para el origen y el formato de esos archivos ve a [Base de conocimiento](Base-de-conocimiento). Para el comportamiento común de todas las herramientas ve a [Herramientas](Herramientas).

## Resumen

| Herramienta | Fuente | Entrada | Tipo de búsqueda | Salida |
|---|---|---|---|---|
| `search-concepts` | 391 archivos de `data/concepts/` | palabras clave | por término, con puntaje | los mejores resultados con extracto |
| `explain-concept` | un archivo de `data/concepts/` | ID exacto | ninguna | el documento completo |
| `search-courses` | 10 cursos de `data/courses/` | frase | subcadena por línea, sin ranking | hasta 5 extractos por curso |
| `lookup-vtex-api` | 12 archivos `data/concepts/vtex-api-*.md` | nombre de API | subcadena en el ID | el documento de la primera coincidencia |

El flujo previsto es de dos pasos: primero **buscar** (`search-concepts`, `search-courses`) y después **leer entero** (`explain-concept`, o los resources `vtex://concepts/{conceptId}` y `vtex://courses/{id}` descritos en [Resources](Resources)). Así el modelo no carga documentos largos hasta saber cuál necesita.

## search-concepts

Código: [`src/tools/search-concepts.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/search-concepts.ts)

> Search across 391 VTEX documentation files by keywords. Returns ranked results with excerpts. Use this to find concepts before calling explain-concept.

### Parámetros

| Nombre | Tipo | Obligatorio | Default | Notas |
|---|---|---|---|---|
| `query` | string | sí | — | Palabras clave separadas por espacios. |
| `maxResults` | number | no | `5` | Techo real de 10. No tiene piso: ver [Resultados inesperados](#resultados-inesperados). |

### Cómo busca y ordena

1. Pasa `query` a minúsculas y la separa por espacios en términos.
2. Para cada uno de los 391 documentos y cada término:
   - **+10** si el término aparece en el ID del documento (el nombre del archivo);
   - **+1** por cada aparición del término en el contenido. Cuenta también apariciones solapadas y subcadenas: `handle` suma dentro de `handles`.
3. Descarta los documentos con puntaje 0.
4. Arma el extracto alrededor de la primera aparición del **primer** término: desde 100 caracteres antes hasta 400 después, con `...` en los cortes. Si el primer término no aparece en el contenido, usa los primeros 300 caracteres.
5. Ordena por puntaje descendente. En caso de empate queda el orden alfabético de los IDs.
6. Devuelve los primeros `min(maxResults, 10)`.

Por qué funciona así: el bonus de +10 por el ID premia a los documentos cuyo nombre describe el tema (por ejemplo `vtex-io-css-handles`), y el conteo de apariciones desempata entre documentos que solo lo mencionan. No hay stemming, sinónimos ni ponderación por longitud, así que un documento muy largo que repite un término puede subir mucho.

La primera llamada lee los 391 archivos. Las siguientes usan la caché en memoria.

### Ejemplo

Llamada:

```json
{ "query": "css handles", "maxResults": 3 }
```

Salida real (41 líneas, recortada):

```
# Search Results for "css handles"
Found 65 matching concepts. Showing top 3:

## `vtex-io-css-handles` (score: 71)

---
title: "CSS Handles for Store Customization"
slug: "vtex-io-documentation-using-css-handles-for-store-customization"
...
CSS handles are unique identifiers assigned to HTML elements that allow you to target and add CSS classes to a component within your Store Theme.

CSS handles can overwrite...

> To read full content: use `explain-concept` with id `vtex-io-css-handles`

## `marp-sisyphus-plans-vtex-marp-template` (score: 52)

...ixel-perfect Marp recreation of VTEX's official 45-slide PowerPoint template — producing a reusable CSS theme file ...

> To read full content: use `explain-concept` with id `marp-sisyphus-plans-vtex-marp-template`

## `vtex-io-storefront-apps-guide` (score: 26)

...terfaces.json` to map your React component to a Store Framework block.
4. **Defining styles** — Use CSS handles (`useCssHandles`) so store theme users can customize your component.
...
> To read full content: use `explain-concept` with id `vtex-io-storefront-apps-guide`
```

El segundo resultado no es documentación de VTEX IO. Ver [Resultados inesperados](#resultados-inesperados).

### Sin resultados

Salida real con `{ "query": "zzqqxx-inexistente" }`:

```
No concepts found matching "zzqqxx-inexistente".

Try different keywords. Available topic areas include: vtex-io, store-framework, builders, css-handles, master-data, catalog, orders, checkout, graphql, react, node-service, known-issues, helpcenter, education, content-portal.
```

La lista de "topic areas" está escrita a mano en el código: son sugerencias de palabras clave, no un listado generado a partir de los datos.

### Resultados inesperados

- **`maxResults` negativo esquiva el techo.** El corte se hace con `slice(0, Math.min(maxResults, 10))`. Con `-1` quedan todos los resultados menos el último: para `"catalog"` fueron 88 de 89 (unos 52 KB de texto).
- **`maxResults: 0` da un falso "No concepts found"**, aunque haya coincidencias.
- **`maxResults` decimal:** con `1.5` devuelve 1 resultado.
- **`query: ""`** no produce términos y responde "No concepts found".
- **Documentos ajenos a VTEX IO.** La carpeta incluye archivos como `marp-readme`, `marp-vtex-template` y `marp-sisyphus-*` (plantillas de presentaciones) que suben en el ranking cuando contienen muchas veces el término. Con `"css handles"`, uno de ellos quedó segundo.
- **El número 391** de la descripción está escrito a mano. Coincide con los archivos actuales, pero no se actualiza solo si se añaden documentos.

## explain-concept

Código: [`src/tools/explain-concept.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/explain-concept.ts)

> Get full documentation for a VTEX concept by exact ID (e.g. "vtex-io-builders", "vtex-io-css-handles", "vtex-io-service-json"). Use search-concepts to find the right ID first.

### Parámetros

| Nombre | Tipo | Obligatorio | Default |
|---|---|---|---|
| `concept` | string | sí | — |

El ID es el nombre del archivo en `data/concepts/` sin la extensión `.md`, y debe ser exacto.

**Atención con los ejemplos del parámetro.** La descripción de `concept` sugiere `"workspaces"`, `"css-handles"`, `"builders"`, `"events"`, `"clients"`, `"master-data"`, `"vtex-cli"`, `"service-json"` e `"interfaces"`. Esos IDs cortos no son los reales: `workspaces`, `css-handles` y `builders` devuelven "not found". Los IDs reales llevan prefijo:

| Ejemplo del parámetro | ID real |
|---|---|
| `workspaces` | `vtex-io-workspaces` |
| `css-handles` | `vtex-io-css-handles` |
| `builders` | `vtex-io-builders` |
| `clients` | `vtex-io-clients` |
| `vtex-cli` | `vtex-io-vtex-cli-commands` |
| `service-json` | `vtex-io-service-json` |
| `interfaces` | `vtex-io-interfaces` |

Los ejemplos de la descripción de la herramienta (`vtex-io-builders`, `vtex-io-css-handles`, `vtex-io-service-json`) sí son correctos. Ante la duda, usa `search-concepts` primero, como indica la propia descripción.

### Qué devuelve

- **Si el ID existe:** el archivo `.md` completo, tal cual, incluido el frontmatter YAML si lo tiene. No lo resume ni lo recorta.
- **Si no existe:** `Concept "<id>" not found in the knowledge base.`, seguido de **la lista completa de los 391 IDs** y un tip. Esa respuesta ocupa unas 396 líneas (casi 13 KB), algo a tener en cuenta por el consumo de contexto del modelo.

### Ejemplo

Llamada:

```json
{ "concept": "vtex-io-service-json" }
```

Inicio de la salida real (90 líneas en total):

```
---
title: "Service (service.json)"
slug: "vtex-io-documentation-service"
source: "https://developers.vtex.com/docs/guides/vtex-io-documentation-service"
---

In the VTEX IO ecosystem, services play a crucial role by allowing you to run .NET and Node.js code directly on VTEX servers. ...

## The `service.json` file
...
| Name | Type | Description |
|--|--|--|
| `memory` | `number` | Memory size (in MB). Default: 128, maximum: 1024. |
| `minReplicas` | `number` | Minimum number of replicas. Minimum: 2 for installed apps, 1 for linked apps. |
| `maxReplicas` | `number` | Maximum number of replicas. Minimum: 5, maximum: 60. |
| `timeout` | `number` | Timeout (in seconds) for aborting a connection. Default: 10, min: 1, max: 60. |
```

Estos valores difieren de los que escriben `scaffold-node-service` y `scaffold-vtex-app` (`memory: 256`, `minReplicas: 1`, `maxReplicas: 2`) y del "max: 512" que menciona la descripción de `memory`. Cuál corresponde hoy a la plataforma no está verificado: contrasta con la URL de `source` antes de publicar. Ver [Herramientas de apps y backend](Herramientas-Apps-y-Backend#scaffold-node-service).

### No encontrado

Salida real con `{ "concept": "css-handles" }` (recortada):

```
Concept "css-handles" not found in the knowledge base.

Available concepts:
  - admin-saml-sso
  - ai-docs-reviewer-readme
  - ai-grammar-reviewer-action
  ...
  - vtexhelp-nav-troubleshooting
  - webstore-oauth2-sso

Tip: use the exact concept ID shown above (e.g. "css-handles" not "CSS Handles").
```

El ejemplo del tip (`"css-handles"`) tampoco es un ID válido.

### Nota de seguridad

Usa solo IDs que devuelvan `search-concepts` o el resource `vtex://concepts`.

## search-courses

Código: [`src/tools/search-courses.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/search-courses.ts)

> Search for a term across all VTEX IO official courses (basic-blocks, layout-blocks, styles-course, store-block, service-course, admin, calling-commerce-apis, content-workflow, store-performance). Returns excerpts with surrounding context.

La descripción lista 9 cursos, pero la búsqueda cubre los 10: también `onboarding`.

### Parámetros

| Nombre | Tipo | Obligatorio | Default | Notas |
|---|---|---|---|---|
| `query` | string | sí | — | Se busca como frase completa. |
| `courseId` | string | no | todos los cursos | ID exacto. |

### Cursos disponibles

| ID | Título |
|---|---|
| `onboarding` | Onboarding |
| `basic-blocks` | Basic Blocks |
| `layout-blocks` | Complex Layouts |
| `styles-course` | Making Your Store Unique |
| `store-block` | Custom Blocks |
| `service-course` | Services |
| `calling-commerce-apis` | Calling Commerce APIs |
| `admin` | Admin Applications |
| `content-workflow` | Site Editor and Content |
| `store-performance` | Improving Performance |

El orden es el de `data/courses/_index.json`, que es también el orden en que aparecen los resultados.

### Cómo busca

1. Si se pasa `courseId`, filtra por ese ID exacto. Si no existe, responde con la lista de IDs.
2. Recorre cada curso **línea por línea** y marca las líneas que contienen `query` completa, sin distinguir mayúsculas. **No** separa la consulta en palabras: `"css handles"` solo coincide donde aparezca exactamente esa frase.
3. Por cada línea marcada arma un extracto de 2 líneas antes a 5 líneas después. Si el extracto anterior ya contiene esa línea, la salta para no repetir.
4. Se queda con un máximo de **5 extractos por curso**.
5. **No hay ranking:** los cursos salen en el orden del índice y los extractos en el orden del texto.

Por qué este diseño: los cursos son guías paso a paso, y lo útil es saber **dónde** aparece el tema (en qué curso y en qué paso) para después leer el curso completo con `vtex://courses/{id}`. Si la frase exacta no da resultados, prueba con una sola palabra.

### Ejemplo

Llamada:

```json
{ "query": "service.json", "courseId": "service-course" }
```

Inicio de la salida real (63 líneas en total):

````
# Search Results for `service.json`

Found in **1** course(s):

## Services (`vtex://courses/service-course`)

```
## Overview

This course covers the full lifecycle of a VTEX IO service: from the `node` builder and `service.json` configuration to event handling, custom API clients, Master Data integration, and GraphQL resolvers. You will build a service that tracks live users and exposes the data via GraphQL.

---

## Step 01 — Services in VTEX IO

```

```
- **Clients** — Typed HTTP clients for VTEX and external APIs

The `service.json` file configures the service behavior:

```json
// node/service.json
{
  "memory": 256,
```
...

---
_To read a full course, use the resource `vtex://courses/{id}` or the MCP resource list._
````

Sin `courseId`, `{ "query": "css handles" }` encontró coincidencias en 3 cursos (133 líneas de salida).

### Mensajes sin resultados

Curso inexistente:

```
Course `no-existe` not found.

Available courses: `onboarding`, `basic-blocks`, `layout-blocks`, `styles-course`, `store-block`, `service-course`, `calling-commerce-apis`, `admin`, `content-workflow`, `store-performance`
```

Frase no encontrada:

```
No results found for `zzqqxx-inexistente` in: Onboarding, Basic Blocks, Complex Layouts, Making Your Store Unique, Custom Blocks, Services, Calling Commerce APIs, Admin Applications, Site Editor and Content, Improving Performance.

Try a different term or use `vtex://courses/{id}` to read a full course.
```

### Resultados inesperados

- **Bloques de código mal cerrados.** Cada extracto va entre tres acentos graves, y los cursos también tienen bloques de código. Cuando un extracto corta un bloque por la mitad, el Markdown de la respuesta queda con las cercas desbalanceadas (se ve en el ejemplo de arriba). El contenido está completo, pero se renderiza mal.
- **`query: ""`** coincide con todas las líneas y devuelve los 5 primeros extractos de cada curso.

## lookup-vtex-api

Código: [`src/tools/lookup-vtex-api.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/lookup-vtex-api.ts)

> Look up VTEX REST API reference (endpoints, auth, request/response models) for any VTEX API: catalog, orders, checkout, master-data, logistics, pricing, intelligent-search, session, headless-cms, promotions, payments-gateway, license-manager

### Parámetros

| Nombre | Tipo | Obligatorio | Default |
|---|---|---|---|
| `api` | string | sí | — |

### APIs disponibles

Son los 12 documentos de `data/concepts/` cuyo nombre empieza con `vtex-api-`, en orden alfabético:

`catalog`, `checkout`, `headless-cms`, `intelligent-search`, `license-manager`, `logistics`, `master-data`, `orders`, `payments-gateway`, `pricing`, `promotions-taxes`, `session-manager`

Son referencias de las APIs REST (URLs base, autenticación y endpoints por tag), no de los clients del SDK `@vtex/api`. También se pueden leer con `explain-concept` usando el ID completo, por ejemplo `vtex-api-orders`.

### Cómo elige

1. Normaliza `api`: minúsculas y espacios convertidos en `-` (`"master data"` → `master-data`).
2. Un documento coincide si su ID contiene la cadena normalizada completa **o** alguno de sus fragmentos separados por `-` que tenga más de 2 caracteres.
3. Si no coincide ninguno, responde con la lista de las 12 APIs.
4. Si coinciden varios, devuelve **el primero en orden alfabético**, no el más parecido, y no avisa de los demás.

El paso 2 hace que funcionen nombres parciales (`payments`, `session`, `promotions`). El paso 4 explica los casos raros de la tabla siguiente.

| Entrada | Resultado | Por qué |
|---|---|---|
| `"master data"` | Master Data | `master-data` está en el ID |
| `"orders"` | Orders | solo `vtex-api-orders` contiene `orders` |
| `"payments"` | Payments Gateway | |
| `"session"` | Session Manager | |
| `"search"` | Intelligent Search | |
| `"orders api"` | **Catalog** | el fragmento `api` está en los 12 IDs y `catalog` es el primero alfabético |
| `"vtex"` | **Catalog** | `vtex` está en los 12 IDs |
| `""` | **Catalog** | una cadena vacía está contenida en cualquier ID |
| `"gift card"` | ninguna | no hay coincidencias |

Recomendación: pasa solo el nombre de la API, sin palabras como "api" o "vtex".

### Ejemplo

Llamada:

```json
{ "api": "master data" }
```

Inicio de la salida real (209 líneas en total):

```
# VTEX Master Data API v2

## Description

Master Data is a secure, fast, scalable, and extensible solution that allows users to create their own entities, store data, and retrieve information directly from the storefront or external integrations. ...

Master Data v2 is **not compatible** with data entities from previous versions (such as `CL` and `AD` from v1).

## Base URLs

- **External integrations:** `https://{accountName}.vtexcommercestable.com.br`
- **Storefront (avoid CORS):** Use relative paths from the storefront host

## Authentication

| Header | Description |
|--------|-------------|
| `X-VTEX-API-AppKey` | API key identifier. |
| `X-VTEX-API-AppToken` | API key secret token. |

...

## Endpoints by Tag

### Documents

| Method | Path | Summary |
|--------|------|---------|
| `POST` | `/api/dataentities/{dataEntityName}/documents` | Create new document |
| `PATCH` | `/api/dataentities/{dataEntityName}/documents` | Create partial document |
| `GET` | `/api/dataentities/{dataEntityName}/documents/{id}` | Get document |
...
```

### No encontrada

Salida real con `{ "api": "gift card" }`:

```
No API found matching "gift card".

Available APIs:
  - catalog
  - checkout
  - headless-cms
  - intelligent-search
  - license-manager
  - logistics
  - master-data
  - orders
  - payments-gateway
  - pricing
  - promotions-taxes
  - session-manager
```

## Ver también

- [Resources](Resources): leer conceptos y cursos completos por URI.
- [Base de conocimiento](Base-de-conocimiento): formato y conteos de `data/concepts` y `data/courses`.
- [Añadir conocimiento](Anadir-conocimiento): cómo sumar un concepto, un curso o una API nueva.
- [Uso](Uso): ejemplos de pedidos que activan estas herramientas.
