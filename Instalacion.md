# Instalación

Esta página explica qué necesitas para usar `vtex-io-mcp` y cómo configurarlo en cada cliente MCP. También cubre la instalación global y cómo apuntar un cliente a una build local.

## Requisitos

| Requisito | Detalle |
|---|---|
| Node.js | 18 o superior. Es lo que declara `engines.node` en `package.json` y lo que prueba el CI (Node 18, 20 y 22). |
| npm / npx | El que viene con Node. `npx` descarga y ejecuta el paquete bajo demanda. |
| Cliente MCP | Cualquiera que soporte transporte `stdio`. |
| Cuenta VTEX o credenciales | No hacen falta. El servidor no llama a APIs externas: todo el conocimiento está en la carpeta `data/` del paquete. |

Comprueba tu versión de Node antes de configurar nada:

```bash
node --version
```

## Cómo funciona la instalación

El paquete publica un binario llamado `vtex-io-mcp` (campo `bin` de `package.json`, que apunta a `build/index.js`). Ese binario arranca un servidor MCP que habla JSON-RPC por la entrada y salida estándar (`StdioServerTransport`).

Por eso en todos los clientes la configuración es la misma idea:

- **Comando:** `npx`
- **Argumentos:** `-y vtex-io-mcp`

El `-y` evita que `npx` pregunte si quieres descargar el paquete. Sin él, esa pregunta podría quedar esperando una respuesta que el cliente no puede dar (comportamiento no probado en cada cliente).

El nombre `vtex-io` que aparece en los ejemplos es solo la etiqueta del servidor dentro de tu cliente. Puedes cambiarlo.

## Claude Code

Registra el servidor con la CLI:

```bash
claude mcp add vtex-io -- npx -y vtex-io-mcp
```

Todo lo que va después de `--` es el comando que Claude Code va a ejecutar.

Para compartir la configuración con el equipo en un repositorio, añade `--scope project`. La configuración queda en `.mcp.json`, en la raíz del proyecto, y se puede versionar:

```bash
claude mcp add --scope project vtex-io -- npx -y vtex-io-mcp
```

Para comprobar que quedó registrado:

```bash
claude mcp list
```

## Claude Desktop

Edita `claude_desktop_config.json`:

| Sistema | Ubicación |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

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

Si el archivo ya tiene otros servidores, añade la entrada `vtex-io` dentro del objeto `mcpServers` existente. Después cierra y vuelve a abrir Claude Desktop.

## Cursor

Usa `~/.cursor/mcp.json` para que esté disponible en todos los proyectos, o `.cursor/mcp.json` dentro del proyecto para que solo aplique ahí:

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

## VS Code

Crea `.vscode/mcp.json` en el proyecto. Fíjate en que VS Code usa la clave `servers`, no `mcpServers`, y pide el campo `type`:

```json
{
  "servers": {
    "vtex-io": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "vtex-io-mcp"]
    }
  }
}
```

## Windsurf

Edita `~/.codeium/windsurf/mcp_config.json`:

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

## Otros clientes stdio

Cualquier cliente con transporte `stdio` sirve. Configura:

| Campo | Valor |
|---|---|
| Transporte | `stdio` |
| Comando | `npx` |
| Argumentos | `-y`, `vtex-io-mcp` |
| Variables de entorno | Ninguna. El servidor no lee variables de entorno. |

## Fijar una versión

Con `npx -y vtex-io-mcp` el cliente usa la versión que `npx` resuelva, normalmente la última publicada o la que ya tenga en caché. Si quieres que todo el equipo use exactamente la misma, fija la versión en los argumentos:

```json
{
  "mcpServers": {
    "vtex-io": {
      "command": "npx",
      "args": ["-y", "vtex-io-mcp@0.1.6"]
    }
  }
}
```

Las versiones publicadas se consultan con `npm view vtex-io-mcp versions`.

## Instalación global

Si prefieres no depender de `npx` en cada arranque, instala el paquete de forma global:

```bash
npm install -g vtex-io-mcp
```

Después usa `vtex-io-mcp` como comando, sin argumentos:

```bash
claude mcp add vtex-io -- vtex-io-mcp
```

```json
{
  "mcpServers": {
    "vtex-io": {
      "command": "vtex-io-mcp"
    }
  }
}
```

Con la instalación global, actualizar es responsabilidad tuya (`npm install -g vtex-io-mcp@latest`). Si el cliente no encuentra el binario (una causa posible, no verificada, es que la aplicación arranque con un `PATH` distinto al de tu terminal), usa la ruta absoluta que devuelve `which vtex-io-mcp`.

## Probar la build local

Para probar cambios del repositorio antes de publicarlos, compila y apunta el cliente a `build/index.js` con `node`:

```bash
git clone https://github.com/zeluizr/vtex-io-mcp.git
cd vtex-io-mcp
npm install
npm run build
```

```bash
claude mcp add vtex-io-local -- node /ruta/a/vtex-io-mcp/build/index.js
```

Usa una ruta absoluta: el cliente no arranca el proceso desde la carpeta del repositorio. Un nombre distinto (`vtex-io-local`) evita confundirlo con la versión de npm si tienes las dos configuradas.

El servidor lee su versión de `package.json` al arrancar, así que la build local informa en `serverInfo.version` la versión que tenga tu `package.json` en ese momento, aunque no se haya publicado.

Sin un cliente, puedes llamar a las herramientas desde el MCP Inspector:

```bash
npm run inspect
```

Más detalles en [Desarrollo](Desarrollo).

## Verificar que funciona

1. Reinicia el cliente después de cambiar la configuración.
2. Revisa la lista de herramientas del cliente: deben aparecer 9 (`lookup-block-props`, `add-block`, `scaffold-vtex-app`, `scaffold-node-service`, `scaffold-graphql`, `search-courses`, `explain-concept`, `search-concepts`, `lookup-vtex-api`).
3. Pide algo que active una herramienta sin ambigüedad, por ejemplo: "Usa lookup-block-props para ver las props de `info-card`". La respuesta debe empezar con ``# Block: `info-card` ``.

Si algo falla, sigue [Solucion-de-problemas](Solucion-de-problemas). Para empezar a trabajar, ve a [Uso](Uso).
