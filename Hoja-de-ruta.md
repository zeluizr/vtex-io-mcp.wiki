# Hoja de ruta

Esta página compara lo que planea el [`CLAUDE.md`](https://github.com/zeluizr/vtex-io-mcp/blob/main/CLAUDE.md) del repositorio, que describe el alcance completo del proyecto, con lo que existe hoy en el código y en `data/`. Sirve para elegir en qué contribuir y para saber qué no esperar todavía del servidor. El estado se verificó el 16/09/2026 leyendo el código y llamando al servidor compilado por stdio.

## Resumen

| Área | Planeado | Existe | Pendiente |
|---|---|---|---|
| Herramientas | 23 | 7 del plan + 2 fuera del plan | 16 |
| Blocks en `data/blocks/` | 31 | 5 archivos (6 nombres) | 26 |
| Builders en `data/builders/` | 9 | 2, que nadie consume | 7 |
| Resources | cursos, builders, APIs, conceptos | cursos y conceptos | builders y APIs |
| Prompts | 4 grupos | ninguno | todos |
| Carpetas de `data/` | 8 | 4 | `apis`, `templates`, `dependencies`, `policies` |
| Scripts de ingestión | 2 | ninguno | 2 |

## MVP

El `CLAUDE.md` define una primera iteración de seis puntos:

| # | Punto | Estado |
|---|---|---|
| 1 | Setup del proyecto (`package.json`, `tsconfig`, Prettier, `CLAUDE.md`, `.gitignore`) | Hecho |
| 2 | Servidor MCP funcional con transporte stdio | Hecho: responde `initialize`, `tools/*` y `resources/*` |
| 3 | Herramientas `scaffold-vtex-app`, `lookup-block-props`, `add-block`, `scaffold-node-service`, `scaffold-graphql` | Hecho |
| 4 | Al menos 5 blocks en `data/blocks/` | Hecho: rich-text, info-card, flex-layout, shelf, image |
| 5 | Al menos 2 builders en `data/builders/` | Hecho: store y node |
| 6 | Probar con el MCP Inspector | No verificado |

El MVP está cumplido en lo que se puede comprobar desde el código. A partir de aquí, todo lo de esta página es la siguiente iteración.

## Herramientas

### Hechas

| Herramienta | Grupo en el plan | Página |
|---|---|---|
| `scaffold-vtex-app` | App / Proyecto | [Herramientas: apps y backend](Herramientas-Apps-y-Backend) |
| `scaffold-node-service` | Node / Backend | [Herramientas: apps y backend](Herramientas-Apps-y-Backend) |
| `scaffold-graphql` | GraphQL | [Herramientas: apps y backend](Herramientas-Apps-y-Backend) |
| `lookup-block-props` | Store Framework | [Herramientas: Store Framework](Herramientas-Store-Framework) |
| `add-block` | Store Framework | [Herramientas: Store Framework](Herramientas-Store-Framework) |
| `explain-concept` | Utilidades | [Herramientas: documentación](Herramientas-Documentacion) |
| `lookup-vtex-api` | Utilidades | [Herramientas: documentación](Herramientas-Documentacion) |
| `search-concepts` | *(no estaba en el plan)* | [Herramientas: documentación](Herramientas-Documentacion) |
| `search-courses` | *(no estaba en el plan)* | [Herramientas: documentación](Herramientas-Documentacion) |

`lookup-vtex-api` existe, pero no como la planeaba el `CLAUDE.md`: el plan hablaba de los clients de `@vtex/api` y `@vtex/clients` (Catalog, OMS, Checkout, MasterData) con métodos y ejemplos de setup, y lo que hay es la referencia de las APIs REST (endpoints, autenticación) servida desde los 12 archivos `data/concepts/vtex-api-*.md`.

### Pendientes

| Grupo | Herramienta | Qué debería hacer, según el plan |
|---|---|---|
| Store Framework | `scaffold-store-theme` | Generar un Store Theme completo (boilerplate). |
| Store Framework | `validate-blocks` | Validar un `blocks.jsonc`: props, interfaces y dependencias. |
| Store Framework | `create-page-template` | Generar plantillas de página: home, PDP, PLP, landing, custom. |
| React | `generate-react-component` | Scaffold de un componente React con interface y schema. |
| React | `add-css-handles` | Generar CSS Handles para un componente. |
| React | `create-graphql-query` | Generar un `.gql` para usar con `useQuery`. |
| Node | `add-route-handler` | Añadir una ruta HTTP a `service.json` más su middleware. |
| Node | `add-event-handler` | Añadir un event handler al service. |
| Node | `create-client` | Generar un client custom (`ExternalClient` / `AppClient`). |
| GraphQL | `add-graphql-field` | Añadir una query o mutation al schema, con su resolver. |
| Manifest | `add-builder` | Añadir un builder al manifest y su estructura de carpetas. |
| Manifest | `add-dependency` | Añadir una dependencia al manifest, validando que exista. |
| Manifest | `add-policy` | Añadir una policy al manifest. |
| Manifest | `generate-manifest` | Generar o actualizar un `manifest.json` completo. |
| Admin | `scaffold-admin-app` | App Admin con `navigation.json` y React. |
| Pixel | `scaffold-pixel-app` | Pixel app con `head.html` / `body.html`. |

La hoja de ruta del README agrupa estas mismas herramientas, salvo `scaffold-store-theme`, que no aparece allí.

Cómo empezar una: [Añadir una herramienta](Anadir-una-herramienta).

### Cobertura parcial de builders en `scaffold-vtex-app`

El `CLAUDE.md` enumera 12 builders. Esto es lo que hace hoy `scaffold-vtex-app` con cada uno:

| Builder | Versión planeada | Aceptado en `builders` | Genera archivos |
|---|---|---|---|
| `store` | 0.x | sí | sí |
| `react` | 3.x | sí | sí |
| `node` | 6.x | sí | sí |
| `graphql` | 1.x | sí | sí |
| `styles` | 2.x | sí | sí |
| `messages` | 1.x | sí | sí |
| `admin` | 0.x | sí | **no**, solo lo declara en el manifest |
| `pixel` | 0.x | sí | **no**, solo lo declara en el manifest |
| `docs` | 0.x | sí | **no**, solo lo declara en el manifest |
| `assets` | 0.x | no | no |
| `configuration` | 0.x | no | no |
| `dotnet` | 2.x | no (la validación lo rechaza) | no |

## Base de conocimiento

### Blocks

Existen: `rich-text`, `info-card`, `flex-layout` (con `flex-layout.row` y `flex-layout.col`), `shelf` e `image`.

Pendientes, agrupados:

| Tipo | Blocks |
|---|---|
| Layout | `slider-layout`, `tab-layout`, `responsive-layout`, `stack-layout`, `condition-layout`, `modal-layout`, `disclosure-layout` |
| Producto | `product-summary`, `product-images`, `product-price`, `product-name`, `product-quantity`, `sku-selector`, `buy-button`, `add-to-cart-button`, `product-specifications`, `product-description` |
| Búsqueda y navegación | `search-result`, `breadcrumb`, `store-link` |
| Estructura y cuenta | `header`, `footer`, `minicart`, `login` |
| Contenido | `video`, `newsletter` |

Cómo añadir uno: [Añadir conocimiento](Anadir-conocimiento#añadir-un-block).

### Builders

Existen `store.json` y `node.json`. Faltan `react`, `graphql`, `styles`, `messages`, `admin`, `pixel` y `docs`.

Antes de añadir más, hay que resolver algo previo: **ningún código lee `data/builders/`**. Las funciones `findBuilder` y `listAvailableBuilders` existen en `src/knowledge/search.ts`, pero ninguna herramienta ni resource las usa. El siguiente paso útil es conectar esos datos a una herramienta o al resource `vtex://builders/{name}`.

### Carpetas planeadas que no existen

| Carpeta | Contenido planeado | Qué hay hoy en su lugar |
|---|---|---|
| `data/apis/` | Referencia de los clients (catalog, oms, checkout, masterdata, external-client) y `_index.json` | Los 12 `data/concepts/vtex-api-*.md`, con la API REST |
| `data/templates/` | Boilerplates de store-theme, service-app, react-app, admin-app y pixel-app | Las plantillas están escritas en el código TypeScript de cada herramienta de scaffolding |
| `data/dependencies/` | `app-registry.json` con apps y versiones recomendadas | Nada. `scaffold-vtex-app` fija en el código las dependencias `vtex.store`, `vtex.store-header`, `vtex.product-price` y `vtex.css-handles` |
| `data/policies/` | `policies-catalog.json` con las policies comunes | Nada. `scaffold-node-service` lista cuatro policies como texto fijo |

### Conceptos

El plan preveía nueve conceptos con nombres cortos (`workspaces.md`, `builders.md`, `interfaces.md`, `css-handles.md`, `events.md`, `clients.md`, `master-data.md`, `vtex-cli.md`, `service-json.md`). En su lugar hay 391 documentos con IDs más largos. Para siete de ellos existe un equivalente con prefijo `vtex-io-`: `vtex-io-workspaces`, `vtex-io-builders`, `vtex-io-interfaces`, `vtex-io-css-handles`, `vtex-io-clients`, `vtex-io-vtex-cli-commands` y `vtex-io-service-json`. Para `events` y `master-data` no hay un `vtex-io-*` directo; los más cercanos son `vtex-io-events-catalog-changes`, `vtex-api-master-data` y los `helpcenter-master-data-*`.

### Cursos

El plan preveía 7 cursos y hay 10. Coinciden `basic-blocks`, `layout-blocks`, `styles-course`, `store-block`, `service-course` y `content-workflow`; `admin-course` existe como `admin`. Se añadieron `onboarding`, `calling-commerce-apis` y `store-performance`.

## Resources

| URI planeada | Estado |
|---|---|
| `vtex://courses/{id}` | Hecho, más el índice `vtex://courses` |
| `vtex://concepts/{id}` | Hecho como template `vtex://concepts/{conceptId}`, más el índice `vtex://concepts` |
| `vtex://builders/{name}` | Pendiente. El archivo planeado `src/resources/builder-docs.ts` no existe |
| `vtex://api/{client}` | Pendiente. El archivo planeado `src/resources/api-reference.ts` no existe |

Detalles en [Resources](Resources).

## Prompts

No hay nada implementado: no existe `src/prompts/`, el servidor no registra prompts y no declara la capability (`prompts/list` responde `-32601 Method not found`).

| Archivo planeado | Escenarios |
|---|---|
| `store-templates.ts` | "Crea una home page", "Crea una PDP" |
| `service-templates.ts` | "Crea un servicio REST", "Crea un middleware" |
| `fullstack-templates.ts` | App con React, Node y GraphQL (el plan incluye el ejemplo `fullstack-app`) |
| `admin-templates.ts` | "Crea una app Admin" |

## Ingestión de conocimiento

El plan describe tres vías para poblar `data/`: repositorios clonados en `.sources/` (ya está en `.gitignore`), descarga de los README de `vtex-apps` y pegado de documentación.

Los scripts `ingest:courses` e `ingest:apps` están declarados en `package.json`, pero **la carpeta `scripts/` no existe**: ejecutarlos falla. Hoy todo el contenido de `data/` se mantiene a mano, siguiendo [Añadir conocimiento](Anadir-conocimiento).

## Deuda técnica en lo que ya existe

Además de lo que falta, hay problemas verificados en las piezas actuales. Arreglarlos suele ser más barato que añadir funciones nuevas, y mejora directamente las respuestas que ya recibe quien usa el servidor. Todos se reprodujeron llamando al servidor compilado, salvo que se indique lo contrario.

### Seguridad y robustez

| Problema | Dónde | Efecto |
|---|---|---|
| `concept` no se valida contra la lista de IDs antes de construir la ruta | `explain-concept` | Debería aceptar solo IDs existentes en `data/concepts/`. |
| `maxResults` sin mínimo | `search-concepts` | Con la consulta `catalog`, `-1` devuelve 88 resultados (unos 52 KB); `0` responde "No concepts found" aunque haya coincidencias. |
| El loader de blocks no captura errores | `loadBlockIndex`, `loadBlock` | Un JSON de block inválido devuelve `isError: true` con el error de `JSON.parse` en `lookup-block-props` y `add-block` (reproducido rompiendo `shelf.json` en una copia del paquete). Un `_index.json` inválido las rompe para cualquier block (deducido del código). |
| `loadAllBuilders` puede devolver `null` en la lista | `src/knowledge/loader.ts` | Un builder con JSON inválido rompería `findBuilder`. Deducido del código; hoy no afecta porque nada lo usa. |

### Resultados incorrectos

| Problema | Dónde | Efecto |
|---|---|---|
| Elige la primera coincidencia alfabética | `lookup-vtex-api` | `"orders api"`, `"vtex"` y `""` devuelven la API de Catalog. |
| Búsqueda por subcadena sin mínimo | `lookup-block-props`, `add-block` | `""` devuelve `rich-text`; `"layout"` devuelve `flex-layout.row`. `add-block` conserva la clave escrita (`flex-layout#main`) aunque valide contra otro block. |
| Validación solo de nombres de props | `add-block` | No valida tipos ni enums, ni avisa de `children` en blocks hoja. |
| Sangría inconsistente del snippet | `add-block` | JSON válido pero con la llave de cierre desalineada. |
| Documentos ajenos a VTEX IO en `data/concepts` | `search-concepts` | `marp-sisyphus-plans-vtex-marp-template` sale segundo al buscar "css handles". |
| `steps` tipado como `number` y es un array | `CourseEntry`, `vtex://courses` | El índice imprime los pasos unidos por comas seguidos de "steps". |
| Asterisco sobrante y grupos de un segmento | `vtex://concepts` | `**authentication-*** (1 files)`: Markdown mal formado. |

### Código generado

| Problema | Dónde |
|---|---|
| `type Mutation` vacío cuando no hay mutations | `scaffold-vtex-app`, `scaffold-graphql` |
| Sin validación de kebab-case, vendor ni semver; un `appName` con espacio genera TSX inválido | `scaffold-vtex-app` |
| Con `react` y `store` falta la dependencia `vtex.css-handles` en el manifest | `scaffold-vtex-app` |
| `memory` dice "max: 512" pero acepta cualquier número; `timeout` acepta negativos | `scaffold-node-service` |
| Los middlewares importan `Context` desde `'..'`, que no lo exporta (probablemente no compila; no verificado compilando) | `scaffold-node-service` |
| Stubs con tipos no declarados (`ID`, `Review`) (probablemente no compila; no verificado compilando) | `scaffold-graphql` |
| Los valores por defecto de `service.json` (memory 256, minReplicas 1, maxReplicas 2) no coinciden con la tabla del concepto embarcado `vtex-io-service-json`; cuál es el correcto para la plataforma no está verificado | `scaffold-node-service`, `scaffold-vtex-app` |

### Descripciones que el modelo lee

| Problema | Dónde |
|---|---|
| Los ejemplos del parámetro `concept` (`workspaces`, `css-handles`...) y el tip del error no son IDs válidos | `explain-concept` |
| Un "no encontrado" vuelca los 391 IDs (unos 12,9 KB) | `explain-concept` |
| La lista de cursos de la descripción omite `onboarding` | `search-courses` |
| El total "391" está escrito a mano | `search-concepts`, `vtex://concepts` |
| Promete "all folder structures" y no genera nada para `admin`, `pixel` ni `docs` | `scaffold-vtex-app` |

### Proceso

| Problema | Dónde |
|---|---|
| No hay tests ni comprobación de formato en el CI | `.github/workflows/ci.yml` |
| El workflow de publicación no compara el tag con la versión de `package.json` | `.github/workflows/publish.yml` |
| Versiones publicadas en npm sin tag ni entrada en el CHANGELOG | ver [Ramas y publicación](Ramas-y-publicacion#estado-actual) |
| `.editorconfig` pide tabs y Prettier espacios | ver [Desarrollo](Desarrollo#estilo-de-código) |

## Cómo contribuir

1. Elige un punto de esta página. Para un primer PR, la deuda técnica es un buen punto de partida: cambios pequeños y fáciles de probar.
2. Prepara el entorno con [Desarrollo](Desarrollo).
3. Sigue [Añadir una herramienta](Anadir-una-herramienta) o [Añadir conocimiento](Anadir-conocimiento).
4. Abre el PR contra `dev`, como explica [Ramas y publicación](Ramas-y-publicacion).
5. Actualiza esta página y la hoja de ruta del README en el mismo PR.
