# Home

Portada de la wiki de `vtex-io-mcp`: qué es el proyecto, qué puede hacer hoy, cómo instalarlo en un minuto y dónde encontrar el resto de la documentación.

## Qué es vtex-io-mcp

`vtex-io-mcp` es un servidor [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) escrito en TypeScript. Le da a tu asistente de IA (Claude Code, Claude Desktop, Cursor, VS Code, Windsurf o cualquier cliente MCP con transporte `stdio`) herramientas y documentación específicas para desarrollar en VTEX IO.

El servidor no llama a ninguna API externa ni pide credenciales. Todo el conocimiento viaja dentro del paquete npm, en la carpeta `data/`, y se lee del disco en tiempo de ejecución. Por eso funciona sin conexión a la cuenta VTEX y responde siempre lo mismo para la misma entrada.

- Paquete npm: [vtex-io-mcp](https://www.npmjs.com/package/vtex-io-mcp)
- Repositorio: [zeluizr/vtex-io-mcp](https://github.com/zeluizr/vtex-io-mcp)
- Licencia: [MIT](https://github.com/zeluizr/vtex-io-mcp/blob/main/LICENSE)

## Qué ofrece hoy

El servidor expone **9 herramientas** y **4 tipos de resources**. No registra prompts MCP.

| Área | Qué hace | Dónde se documenta |
|---|---|---|
| Scaffolding de apps y backend | Genera `manifest.json` y archivos por builder, servicios Node con `service.json`, rutas y eventos, y esquemas GraphQL con resolvers | [Herramientas-Apps-y-Backend](Herramientas-Apps-y-Backend) |
| Store Framework | Consulta props y ejemplos de blocks y genera fragmentos JSONC para `blocks.jsonc` | [Herramientas-Store-Framework](Herramientas-Store-Framework) |
| Documentación | Busca en 391 documentos y 10 cursos, devuelve un documento completo por ID y la referencia REST de 12 APIs de VTEX | [Herramientas-Documentacion](Herramientas-Documentacion) |
| Resources | `vtex://concepts`, `vtex://concepts/{conceptId}`, `vtex://courses` y `vtex://courses/{id}` | [Resources](Resources) |

Las 9 herramientas son `scaffold-vtex-app`, `scaffold-node-service`, `scaffold-graphql`, `lookup-block-props`, `add-block`, `search-concepts`, `explain-concept`, `search-courses` y `lookup-vtex-api`. El índice con una línea por herramienta está en [Herramientas](Herramientas).

### Qué hay en la base de conocimiento

| Contenido | Cantidad | Ejemplos |
|---|---|---|
| Blocks de Store Framework | 6 nombres en 5 archivos | `rich-text`, `info-card`, `flex-layout.row`, `flex-layout.col`, `shelf`, `image` |
| Documentos (concepts) | 391 archivos Markdown, 12 de ellos de referencia REST (`vtex-api-*`) | `vtex-io-css-handles`, `vtex-io-service-json`, `vtex-api-master-data` |
| Cursos | 10 | `onboarding`, `basic-blocks`, `service-course`, `store-performance` |
| Builders | 2 archivos (`store`, `node`) | Hoy ninguna herramienta ni resource los lee |

El detalle de formatos y conteos está en [Base-de-conocimiento](Base-de-conocimiento).

### Límites que conviene conocer desde el principio

- El catálogo de blocks es pequeño: si pides un block que no está (por ejemplo `slider-layout`), `lookup-block-props` responde con la lista de los disponibles y `add-block` genera el fragmento sin validar.
- `scaffold-vtex-app` acepta los builders `admin`, `pixel` y `docs`, pero para ellos solo los declara en el `manifest.json`: no genera archivos.
- El código que generan los scaffolds es un punto de partida. Nadie verificó que compile o que `vtex link` lo acepte sin cambios.

Lo pendiente está en [Hoja-de-ruta](Hoja-de-ruta).

## Instalación rápida

Requiere Node.js 18 o superior. No hace falta instalar nada: el cliente MCP ejecuta el servidor con `npx` cuando lo necesita.

En Claude Code:

```bash
claude mcp add vtex-io -- npx -y vtex-io-mcp
```

En clientes que usan un archivo JSON con `mcpServers` (Claude Desktop, Cursor, Windsurf):

```json
{
  "mcpServers": {
    "vtex-io": {
      "command": "npx",
      "args": ["-y", "vtex-io-mcp"]
    }
  }
}
```

Reinicia el cliente y pide, por ejemplo: "¿Qué props acepta el `flex-layout.row`?". La configuración de cada cliente está en [Instalacion](Instalacion) y más ejemplos de pedidos en [Uso](Uso).

## Navegación

### Empezar

- [Instalacion](Instalacion): requisitos y configuración por cliente.
- [Uso](Uso): flujo de trabajo típico y ejemplos de pedidos en lenguaje natural.
- [Solucion-de-problemas](Solucion-de-problemas): errores comunes y diagnóstico con el MCP Inspector.

### Referencia

- [Herramientas](Herramientas): índice de las 9 herramientas.
- [Herramientas-Apps-y-Backend](Herramientas-Apps-y-Backend): `scaffold-vtex-app`, `scaffold-node-service`, `scaffold-graphql`.
- [Herramientas-Store-Framework](Herramientas-Store-Framework): `lookup-block-props`, `add-block`.
- [Herramientas-Documentacion](Herramientas-Documentacion): `search-concepts`, `explain-concept`, `search-courses`, `lookup-vtex-api`.
- [Resources](Resources): URIs `vtex://`.
- [Base-de-conocimiento](Base-de-conocimiento): la carpeta `data/`.
- [Arquitectura](Arquitectura): entry point, registro de tools y resources, capa knowledge y empaquetado.

### Contribuir

- [Desarrollo](Desarrollo): clonar, compilar, probar y convenciones.
- [Anadir-una-herramienta](Anadir-una-herramienta): guía paso a paso.
- [Anadir-conocimiento](Anadir-conocimiento): blocks, builders, conceptos y cursos.
- [Ramas-y-publicacion](Ramas-y-publicacion): flujo `dev` -> `qa` -> `main` y publicación en npm.
- [Hoja-de-ruta](Hoja-de-ruta): lo planeado y aún no implementado.
