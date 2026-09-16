# Solución de problemas

Esta página reúne los problemas más comunes al instalar y usar `vtex-io-mcp`, qué los causa y cómo diagnosticarlos, con el MCP Inspector o hablando con el servidor directamente por `stdio`.

## Antes de empezar: aislar el problema

Casi todos los problemas caen en una de tres capas. Conviene descartar en este orden:

| Capa | Pregunta | Cómo comprobarlo |
|---|---|---|
| Entorno | ¿Node y `npx` funcionan y la versión es 18 o superior? | `node --version` y `npx -y vtex-io-mcp` en una terminal |
| Servidor | ¿El servidor arranca y responde? | [MCP Inspector](#diagnosticar-con-el-mcp-inspector) o [prueba por stdio](#prueba-manual-por-stdio) |
| Cliente | ¿El cliente lee tu configuración y lanza el proceso? | Lista de servidores MCP del cliente (en Claude Code, `claude mcp list`) |

Si el servidor responde en el Inspector pero no en tu cliente, el problema está en la configuración del cliente, no en el paquete.

## El cliente no ve las herramientas

**Síntoma:** el servidor no aparece, aparece como desconectado o aparece sin herramientas.

Causas y soluciones:

1. **No reiniciaste el cliente.** La mayoría de los clientes leen la configuración MCP al arrancar. Ciérralo del todo y vuelve a abrirlo.
2. **El JSON es inválido o está en el archivo equivocado.** Una coma de más invalida el archivo entero. Revisa la ubicación exacta en [Instalacion](Instalacion) y valida el JSON:

   ```bash
   node -e "JSON.parse(require('fs').readFileSync(process.argv[1], 'utf8')); console.log('JSON válido')" ruta/al/archivo.json
   ```

3. **Clave de nivel superior incorrecta.** Claude Desktop, Cursor y Windsurf usan `mcpServers`. VS Code usa `servers` y necesita `"type": "stdio"`.
4. **Falta `-y` en los argumentos.** Sin `-y`, `npx` puede quedar esperando la confirmación para descargar el paquete y el cliente nunca recibe respuesta.
5. **El cliente no encuentra `npx` o `node`.** Una causa posible (no verificada) es que la aplicación de escritorio arranque con un `PATH` distinto al de tu terminal, sobre todo si instalaste Node con un gestor de versiones. Usa la ruta absoluta del comando:

   ```bash
   which npx
   ```

   ```json
   {
     "mcpServers": {
       "vtex-io": {
         "command": "/ruta/absoluta/a/npx",
         "args": ["-y", "vtex-io-mcp"]
       }
     }
   }
   ```

6. **El cliente no muestra resources.** Las herramientas y los resources son capacidades distintas, y cómo expone cada cliente los resources depende del cliente (no se probó en ninguno). El servidor declara las dos (`tools` y `resources`); no declara `prompts`, así que no vas a ver prompts de este servidor en ningún cliente.

Cuando el servidor funciona, `tools/list` devuelve exactamente 9 herramientas: `lookup-block-props`, `add-block`, `scaffold-vtex-app`, `scaffold-node-service`, `scaffold-graphql`, `search-courses`, `explain-concept`, `search-concepts` y `lookup-vtex-api`.

## Problemas con npx

**`npx` tarda mucho la primera vez.** En el primer arranque `npx` descarga el paquete y sus dependencias. Los siguientes usan la caché. Si el cliente tiene un tiempo de espera corto, ejecuta una vez `npx -y vtex-io-mcp` en la terminal para llenar la caché (el proceso queda esperando entrada; ciérralo con `Ctrl+C`), o usa la [instalación global](Instalacion#instalación-global).

**Sigue arrancando una versión vieja.** `npx` puede reutilizar una versión en caché. Pide la última explícitamente:

```json
{
  "mcpServers": {
    "vtex-io": {
      "command": "npx",
      "args": ["-y", "vtex-io-mcp@latest"]
    }
  }
}
```

Para saber qué versión está corriendo, mira `serverInfo.version` en la respuesta a `initialize`, que ves en el Inspector o con la [prueba por stdio](#prueba-manual-por-stdio). La última publicada se consulta con `npm view vtex-io-mcp version`.

**Errores de red o de registro.** Si `npx` no puede descargar el paquete (proxy, registro privado, sin conexión), el servidor ni llega a arrancar. Comprueba que `npm view vtex-io-mcp version` responde desde esa máquina.

## Versión de Node

El paquete declara `engines.node >= 18` y el CI compila en Node 18, 20 y 22.

```bash
node --version
```

Si la versión es menor que 18, actualiza Node. Qué error exacto aparece con una versión anterior no está documentado aquí: depende de la versión y de las dependencias.

Si tienes varias versiones instaladas con un gestor de versiones, recuerda que el cliente puede usar otra distinta de la de tu terminal. Apuntar a la ruta absoluta de `npx` o `node` de la versión correcta lo resuelve.

## La herramienta responde con un error de validación

**Síntoma:** la respuesta dice `MCP error -32602: Input validation error: Invalid arguments for tool ...`.

El SDK valida los argumentos contra el esquema zod de la herramienta antes de ejecutarla. Si falta un campo obligatorio o un tipo no coincide, la herramienta no se ejecuta y el error vuelve como resultado con `isError: true`. El detalle dice qué campo falló (`path`) y por qué. Ejemplo real con `scaffold-vtex-app` y un builder no soportado:

```text
MCP error -32602: Input validation error: Invalid arguments for tool scaffold-vtex-app: [
  {
    "received": "dotnet",
    "code": "invalid_enum_value",
    "options": [
      "store",
      "react",
      "node",
      "graphql",
      "styles",
      "messages",
      "admin",
      "pixel",
      "docs"
    ],
    "path": [
      "builders",
      0
    ],
    "message": "Invalid enum value. Expected 'store' | 'react' | 'node' | 'graphql' | 'styles' | 'messages' | 'admin' | 'pixel' | 'docs', received 'dotnet'"
  }
]
```

Casos frecuentes:

| Herramienta | Error | Solución |
|---|---|---|
| `scaffold-vtex-app` | `invalid_enum_value` en `builders` | Solo se aceptan `store`, `react`, `node`, `graphql`, `styles`, `messages`, `admin`, `pixel`, `docs` |
| `scaffold-node-service` | `invalid_enum_value` en `routes[n].method` | Solo `GET`, `POST`, `PUT`, `DELETE`, `PATCH` |
| `scaffold-graphql` | `Required` en `queries[n].returnType` | Cada query y mutation necesita `name` y `returnType` |
| `add-block` | `Expected object, received string` en `props` | `props` es un objeto JSON, no un texto |
| `search-concepts` | `Expected number, received string` en `maxResults` | Pasa un número, por ejemplo `5` |

Si el error es `MCP error -32602: Tool <nombre> not found`, el nombre de la herramienta no existe. Revisa la lista de 9 herramientas en [Herramientas](Herramientas).

## Block no encontrado

**Síntoma en `lookup-block-props`:**

```text
Block "slider-layout" not found in the knowledge base.

Available blocks:
  - rich-text
  - info-card
  - flex-layout.row
  - flex-layout.col
  - shelf
  - image

Tip: try the exact block name (e.g. "flex-layout.row" instead of "flex-layout").
```

**Síntoma en `add-block`:**

```text
Warning: Block "minicart.v2" not found in knowledge base — generating snippet without prop validation.
```

**Causa:** la base de conocimiento solo tiene 6 nombres de block. No es un error de instalación: el block simplemente no está catalogado.

Qué hacer:

- Usa uno de los blocks disponibles, con el nombre exacto.
- Para otros blocks, `add-block` igual genera el fragmento, pero sin validar props. Consulta las props en la documentación del block o busca con `search-concepts`.
- Para añadir un block a la base, sigue [Anadir-conocimiento](Anadir-conocimiento).

**El block que devuelve no es el que pediste.** Si el nombre no coincide exactamente, la búsqueda devuelve el primer block cuyo nombre contenga el texto, en el orden `rich-text`, `info-card`, `flex-layout`, `shelf`, `image`. Por eso `flex-layout` y `layout` devuelven `flex-layout.row`, y un texto vacío devuelve `rich-text`. En `add-block` hay un efecto adicional: la clave del fragmento usa el nombre que escribiste (`flex-layout#main`), aunque haya validado contra `flex-layout.row`. Usa siempre el nombre completo.

## Concepto no encontrado

**Síntoma en `explain-concept`:**

```text
Concept "css-handles" not found in the knowledge base.

Available concepts:
  - admin-saml-sso
  - ai-docs-reviewer-readme
  - ai-grammar-reviewer-action
  ...
```

La respuesta lista los 391 IDs, cerca de 13 KB de texto.

**Causa:** `explain-concept` busca el archivo por ID exacto, sin búsqueda aproximada. Los IDs de VTEX IO llevan prefijo (`vtex-io-css-handles`, `vtex-io-workspaces`, `vtex-io-builders`, `vtex-io-service-json`). Los ejemplos cortos que aparecen en la descripción del parámetro `concept` y en el propio tip del error (`css-handles`, `workspaces`, `builders`) no existen como ID, así que el modelo puede probarlos y fallar.

Qué hacer:

1. Busca primero con `search-concepts`. Cada resultado termina con el ID exacto: ``> To read full content: use `explain-concept` with id `vtex-io-css-handles` ``.
2. Pide el documento con ese ID.
3. Alternativa: lee `vtex://concepts`, que agrupa los IDs por prefijo, o pide directamente `vtex://concepts/{conceptId}` (ver [Resources](Resources)).

## Búsquedas que devuelven resultados raros

| Síntoma | Causa | Solución |
|---|---|---|
| `search-concepts` dice "No concepts found" aunque el tema existe | `maxResults: 0` corta todos los resultados, o la query está vacía | Usa `maxResults` entre 1 y 10, u omítelo (5 por defecto) |
| `search-concepts` devuelve decenas de resultados | Un `maxResults` negativo esquiva el tope de 10 | Usa un valor positivo |
| Aparecen documentos `marp-*` entre los primeros | La base incluye documentos que no son de VTEX IO | Ignóralos o añade términos más específicos |
| `search-courses` no encuentra nada con varias palabras | Busca la frase completa como texto, no palabra por palabra | Usa una frase más corta o un solo término |
| `lookup-vtex-api` devuelve Catalog cuando pediste otra API | Toma la primera coincidencia alfabética; `api` o `vtex` coinciden con todas | Pide solo el nombre: `orders`, `master data`, `payments` |
| `lookup-vtex-api` dice "No API found" | La API no está entre las 12 disponibles | Revisa la lista en la respuesta del error |

## El código generado no compila o `vtex link` falla

Los scaffolds son plantillas fijas escritas en el código del servidor y no se verificaron contra `vtex link`. Antes de buscar el error en tu entorno, revisa los problemas ya conocidos del código generado:

| Síntoma probable | Origen | Qué hacer |
|---|---|---|
| El componente React no encuentra `vtex.css-handles` | `scaffold-vtex-app` con `store` y `react` no añade esa dependencia | Añade `"vtex.css-handles": "0.x"` a `dependencies` del manifest |
| `type Mutation` vacío en `schema.graphql` | `scaffold-vtex-app` y `scaffold-graphql` sin mutations | Añade una mutation o borra el bloque |
| Nombre de componente o archivo TSX inválido | `appName` que no está en kebab-case | Vuelve a generar con un nombre en kebab-case |
| `Context` no exportado en los middlewares | `scaffold-node-service` importa `Context` desde `'..'` | Quita el import (el tipo es global) o expórtalo desde `node/index.ts` |
| Tipos `ID` o del retorno no declarados en los resolvers | `scaffold-graphql` usa nombres GraphQL como tipos TypeScript | Declara esos tipos o usa tipos TypeScript |
| Carpetas `admin/`, `pixel/` o `docs/` inexistentes | `scaffold-vtex-app` solo declara esos builders | Créalas a mano |

Estos casos salen de leer el código y de llamar a las herramientas; que cada uno haga fallar `vtex link` no está verificado. El detalle está en las limitaciones de [Herramientas-Apps-y-Backend](Herramientas-Apps-y-Backend) y en la deuda técnica de [Hoja-de-ruta](Hoja-de-ruta).

## Diagnosticar con el MCP Inspector

El [MCP Inspector](https://github.com/modelcontextprotocol/inspector) es una interfaz web para conectarse a un servidor MCP, listar sus herramientas y resources y llamarlos a mano, sin cliente ni modelo de por medio. Si algo funciona en el Inspector, el servidor está bien.

Con el paquete publicado:

```bash
npx @modelcontextprotocol/inspector npx -y vtex-io-mcp
```

Con una build local, desde la raíz del repositorio:

```bash
npm install
npm run build
npm run inspect
```

`npm run inspect` ejecuta `npx @modelcontextprotocol/inspector build/index.js`.

Qué comprobar en el Inspector:

1. **Conexión.** Al conectar, el servidor debe identificarse como `vtex-io-mcp` con su versión.
2. **Tools.** Lista las herramientas: deben ser 9.
3. **Llamada de prueba.** Ejecuta `lookup-block-props` con `blockName: "info-card"`. La respuesta debe empezar con ``# Block: `info-card` ``.
4. **Resources.** Lista los resources y lee `vtex://courses`, que debe listar 10 cursos.
5. **Reproducir el problema.** Llama a la herramienta con los mismos argumentos que usó tu cliente. Si el resultado es el mismo, el comportamiento viene del servidor; si es distinto, revisa qué argumentos envía realmente el modelo.

## Prueba manual por stdio

Si no puedes abrir el Inspector, habla con el servidor directamente. Guarda este script como `probe.mjs` y ejecútalo con `node probe.mjs`:

```js
import { spawn } from 'child_process'

const p = spawn('npx', ['-y', 'vtex-io-mcp'], { stdio: ['pipe', 'pipe', 'inherit'] })
let out = ''
p.stdout.on('data', (d) => {
  out += d
  if (out.includes('\n')) {
    console.log(out.trim())
    p.kill()
    process.exit(0)
  }
})
p.stdin.write(
  JSON.stringify({
    jsonrpc: '2.0',
    id: 1,
    method: 'initialize',
    params: { protocolVersion: '2025-06-18', capabilities: {}, clientInfo: { name: 'probe', version: '1' } },
  }) + '\n'
)
setTimeout(() => {
  console.log('Sin respuesta en 90 segundos')
  p.kill()
  process.exit(1)
}, 90000)
```

Respuesta esperada (en `version` aparece la versión que resolvió `npx`, o la de tu `package.json` si pruebas una build local):

```json
{"result":{"protocolVersion":"2025-06-18","capabilities":{"tools":{"listChanged":true},"resources":{"listChanged":true}},"serverInfo":{"name":"vtex-io-mcp","version":"<versión>"}},"jsonrpc":"2.0","id":1}
```

Cómo leer el resultado:

- **Hay respuesta:** el paquete y Node funcionan. El problema está en la configuración del cliente.
- **Error en la terminal:** los mensajes de `npx` o de Node salen por stderr y ahí se ve la causa (red, versión de Node, paquete no encontrado).
- **Sin respuesta:** revisa la red y la caché de npm con `npm view vtex-io-mcp version`.

El servidor no escribe logs: su salida estándar solo lleva mensajes JSON-RPC. Cualquier texto que no sea JSON en stdout vendría de otro proceso.

## Cambios en data/ que no aparecen

Si estás editando la base de conocimiento en una build local:

- **Reinicia el servidor.** El índice de blocks, el de cursos y los contenidos ya leídos quedan en caché en memoria, y los resources de cada curso se registran al arrancar.
- **Un block nuevo necesita su entrada en `data/blocks/_index.json`.** Sin ella, el archivo nunca se carga.
- **Un JSON inválido en `data/blocks/` rompe las herramientas de blocks.** La carga de blocks no captura errores de lectura ni de parseo: la llamada vuelve con `isError: true` y el mensaje de `JSON.parse`.

Más detalles en [Anadir-conocimiento](Anadir-conocimiento).

## Reportar un problema

Si nada de lo anterior lo resuelve, abre un issue en [zeluizr/vtex-io-mcp](https://github.com/zeluizr/vtex-io-mcp/issues) con:

- Cliente MCP y su versión.
- Salida de `node --version`.
- Versión del servidor (`serverInfo.version`).
- La configuración MCP que usas.
- Herramienta, argumentos exactos y respuesta recibida, idealmente reproducidos en el Inspector.
