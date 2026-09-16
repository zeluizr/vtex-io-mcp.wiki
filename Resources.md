# Resources

Esta página describe los resources MCP que expone `vtex-io-mcp`: qué URIs existen, qué devuelve cada una, con qué `mimeType` y qué pasa cuando el identificador no existe. Sirve para quien quiere leer la base de conocimiento directamente desde el cliente MCP, sin pasar por las [herramientas](Herramientas).

## Qué es un resource y cuándo usarlo

En MCP, las herramientas se ejecutan con parámetros y los resources se leen por URI. Aquí los resources dan acceso de solo lectura al mismo contenido que usan las herramientas de documentación ([search-concepts, explain-concept y search-courses](Herramientas-Documentacion)):

- **Herramienta**: sirve para buscar cuando todavía no sabes qué documento necesitas.
- **Resource**: sirve para leer entero un documento cuyo ID ya conoces, o para adjuntarlo como contexto si tu cliente permite elegir resources a mano.

Cómo se muestran los resources depende de cada cliente. Algunos los listan en un panel, otros solo los usan si el modelo los pide. Ese comportamiento no forma parte de este proyecto.

## Resumen

El servidor declara la capability `resources` con `listChanged: true`. Lo registra `registerResources` en [src/resources/index.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/resources/index.ts): primero los cursos y después los conceptos.

| URI | Nombre registrado | Tipo | mimeType | Contenido |
|---|---|---|---|---|
| `vtex://courses` | `vtex-courses-index` | fijo | `text/plain` | Índice de los 10 cursos |
| `vtex://courses/{id}` | `vtex-course-{id}` | fijo, uno por curso | `text/markdown` | El `.md` completo del curso |
| `vtex://concepts` | `vtex-concepts-index` | fijo | `text/plain` | Índice de los 391 conceptos agrupados por prefijo |
| `vtex://concepts/{conceptId}` | `vtex-concept` | plantilla (`ResourceTemplate`) | `text/plain` | El `.md` completo del concepto |

Resultado real contra el servidor compilado:

- `resources/list` devuelve **403 resources**:
  - 11 de cursos: el índice y los 10 cursos.
  - 392 de conceptos: el índice y los 391 que devuelve el callback `list` de la plantilla.
- `resources/templates/list` devuelve una sola plantilla:

```json
{
  "resourceTemplates": [
    {
      "name": "vtex-concept",
      "uriTemplate": "vtex://concepts/{conceptId}",
      "description": "Full content of a specific VTEX IO documentation concept by ID",
      "mimeType": "text/plain"
    }
  ]
}
```

Todas las lecturas devuelven un único elemento en `contents`, con `uri`, `mimeType` y `text`.

## `vtex://courses`

Es el índice de los cursos oficiales de VTEX IO que vienen en el paquete. Lo arma [src/resources/courses.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/resources/courses.ts) a partir de `data/courses/_index.json`.

**Formato:** un título, una línea de instrucciones y una línea por curso con el patrón `- **Título** (`vtex://courses/<id>`) — descripción [steps steps]`.

Extracto real (`text/plain`, 2677 caracteres):

```
# VTEX IO Courses

Available courses (use vtex://courses/{id} to read the full content):

- **Onboarding** (`vtex://courses/onboarding`) — Get started with VTEX IO development — environment setup, tooling, and learning path. [Introduction and Environment Setup,Technical Requirements,Learning Flow steps]
- **Basic Blocks** (`vtex://courses/basic-blocks`) — Learn how to use the basic blocks of Store Framework. [Setup,Introduction,Rich Text,Info Card,Product Detail Page,Product Detail Page Part 2,Search Result Page steps]
- **Services** (`vtex://courses/service-course`) — Learn how to build VTEX IO backend services using the Node.js builder. [Services in VTEX IO,Boilerplate Overview,Event Handling,Custom Clients (Analytics),Using Clients in Event Handlers,Master Data Client,GraphQL Implementation,Testing with GraphiQL steps]
...
```

**Por qué los pasos salen entre corchetes y separados por comas:** el código espera que `steps` sea un número y escribe `[${c.steps} steps]`. En `_index.json`, en cambio, `steps` es un array con los títulos de los pasos, y al meterlo en el texto queda unido por comas. Es un desajuste conocido entre el tipo `CourseEntry` y los datos (ver [Base de conocimiento](Base-de-conocimiento)).

**Sin cursos:** si el índice está vacío o no se puede leer, el texto es `No courses available yet. Run the ingest script to populate courses.` El script de ingestión que menciona ese mensaje todavía no existe en el repositorio (ver [Hoja de ruta](Hoja-de-ruta)).

## `vtex://courses/{id}`

Hay un resource fijo por curso. **No es una plantilla**: el servidor recorre `listCourses()` al arrancar y registra una URI por cada entrada del índice. En consecuencia:

- Un curso nuevo en `data/courses/_index.json` solo aparece después de reiniciar el servidor.
- Un ID que no está registrado no llega al handler. El SDK responde con un error JSON-RPC:

```json
{ "code": -32602, "message": "MCP error -32602: Resource vtex://courses/no-existe not found" }
```

IDs disponibles, en el orden del índice:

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

La descripción de cada resource sigue el patrón `Full content of VTEX IO course: <título> — <descripción>`.

**Formato:** el archivo Markdown del curso, sin cambios, con `mimeType` `text/markdown`. Extracto real de `vtex://courses/service-course` (11745 caracteres):

```markdown
# Services

**Course ID:** service-course
**Description:** Learn how to build VTEX IO backend services using the Node.js builder.

## Overview

This course covers the full lifecycle of a VTEX IO service: from the `node` builder and `service.json` configuration to event handling, custom API clients, Master Data integration, and GraphQL resolvers. You will build a service that tracks live users and exposes the data via GraphQL.

---

## Step 01 — Services in VTEX IO
```

**Si falta el archivo:** si el curso está en el índice pero su `.md` no se puede leer, el texto pasa a ser `# <título>` seguido de `Course content not available. The file may not have been generated yet.`

Para buscar un término dentro de los cursos sin leerlos enteros, usa `search-courses` ([Herramientas de documentación](Herramientas-Documentacion)).

## `vtex://concepts`

Es el índice de los documentos de `data/concepts/`. Lo arma [src/resources/concepts.ts](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/resources/concepts.ts).

**Formato:**

1. Encabezado con el total real de archivos, calculado con `listConcepts()` en cada lectura.
2. Dos líneas que remiten a `search-concepts` y `explain-concept`.
3. Grupos por prefijo, ordenados alfabéticamente. Cada grupo muestra sus 3 primeros IDs y `... and N more` si tiene más.

Extracto real (`text/plain`, 12667 caracteres):

```
# VTEX IO Knowledge Base
391 documentation files available via vtex://concepts/{id}

Use the `search-concepts` tool to find relevant concepts by keyword.
Use the `explain-concept` tool to read a concept by exact ID.

## Available concepts (grouped by prefix):

**admin-saml*** (1 files)
  - admin-saml-sso

**ai-docs*** (1 files)
  - ai-docs-reviewer-readme

**ai-grammar*** (1 files)
  - ai-grammar-reviewer-action
```

**Cómo se agrupa:** el prefijo son los dos primeros segmentos del ID separados por `-` (`parts[0] + '-' + (parts[1] ?? '')`). Por eso `vtex-io-css-handles` cae en el grupo `vtex-io` y `vtex-api-catalog` en `vtex-api`. Hay dos detalles de formato conocidos:

- Un ID de un solo segmento, como `authentication`, genera el grupo `authentication-`, con guion final.
- La plantilla escribe `**${prefix}***`. El tercer asterisco pretendía indicar "prefijo seguido de cualquier cosa", pero rompe el negrita de Markdown. Por eso se ve `**admin-saml***` literal.

**Sobre el número 391:** en el texto del índice sale de contar archivos, así que siempre es real. En cambio, la **descripción** del resource dice "391 files" porque está escrito a mano en el código, y deja de coincidir si se añaden o quitan conceptos.

## `vtex://concepts/{conceptId}`

Es una `ResourceTemplate` del SDK. Con eso tiene dos comportamientos:

- **Listado:** el callback `list` devuelve un resource por cada concepto, con `name` igual al ID, `description` igual a `VTEX IO documentation: <id>` y `mimeType` `text/plain`. Como llama a `listConcepts()` en cada petición, un `.md` nuevo en `data/concepts/` aparece en el listado sin reiniciar.
- **Lectura:** cualquier URI que encaje en la plantilla llega al handler, exista o no el concepto. El handler llama a `loadConcept(conceptId)`, que lee `data/concepts/<conceptId>.md`.

**Formato:** el archivo tal cual, frontmatter YAML incluido cuando lo tiene (164 de los 391 archivos lo tienen). No se interpreta ni se limpia. Extracto real de `vtex://concepts/vtex-io-css-handles` (3388 caracteres):

```markdown
---
title: "CSS Handles for Store Customization"
slug: "vtex-io-documentation-using-css-handles-for-store-customization"
source: "https://developers.vtex.com/docs/guides/vtex-io-documentation-using-css-handles-for-store-customization"
---

CSS handles are unique identifiers assigned to HTML elements that allow you to target and add CSS classes to a component within your Store Theme.
```

**Concepto inexistente:** no es un error JSON-RPC. Es una lectura normal con este texto:

```
Concept "css-handles" not found. Use vtex://concepts to see all available concepts.
```

Esto se diferencia de los cursos, donde un ID desconocido sí da error `-32602`. La diferencia viene de que los cursos son resources fijos y los conceptos son una plantilla.

**IDs válidos:** usa solo los IDs que lista `vtex://concepts`; cualquier otro responde `Concept "..." not found`.

## Caché y recarga

| Qué cambia | ¿Se ve sin reiniciar? | Por qué |
|---|---|---|
| Nuevo `.md` en `data/concepts/` | Sí, en el índice, el listado y la lectura | `listConcepts()` lee el directorio en cada llamada |
| `.md` de concepto ya leído y luego editado | No | `loadConcept` guarda el contenido en memoria y nunca lo invalida |
| Nuevo curso en `data/courses/_index.json` | No | El índice se memoiza y los resources por curso se registran al arrancar |
| `.md` de curso ya leído y luego editado | No | `loadCourseContent` lo guarda en memoria |

Aunque la capability declara `listChanged: true`, el código no emite notificaciones de cambio cuando cambian los archivos de `data/`.

## Ejemplo de uso con JSON-RPC

Si depuras con el MCP Inspector (ver [Solución de problemas](Solucion-de-problemas)) o con un cliente propio por stdio, las peticiones tienen esta forma:

```json
{ "jsonrpc": "2.0", "id": 2, "method": "resources/read", "params": { "uri": "vtex://concepts/vtex-io-css-handles" } }
```

Y la respuesta:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "contents": [
      {
        "uri": "vtex://concepts/vtex-io-css-handles",
        "mimeType": "text/plain",
        "text": "---\ntitle: \"CSS Handles for Store Customization\"\n..."
      }
    ]
  }
}
```

(El valor de `text` está recortado en el ejemplo.)

## Lo que todavía no existe

El plan del proyecto también incluía `vtex://builders/{name}` y `vtex://api/{client}`. Ninguno de los dos está implementado, y los archivos de `data/builders/` no se exponen hoy por ningún resource. Ver [Hoja de ruta](Hoja-de-ruta).

## Ver también

- [Base de conocimiento](Base-de-conocimiento): formato de los archivos que sirven estos resources.
- [Arquitectura](Arquitectura): cómo se registran los resources y cómo resuelve rutas la capa `knowledge`.
- [Añadir conocimiento](Anadir-conocimiento): cómo añadir cursos y conceptos.
