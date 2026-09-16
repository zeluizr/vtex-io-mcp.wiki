# Herramientas Store Framework

Esta página es la referencia de las dos herramientas de Store Framework: `lookup-block-props`, que consulta el catálogo de blocks, y `add-block`, que genera fragmentos JSONC para `blocks.jsonc`. Se explica cómo encuentran un block, qué validan y qué no, qué blocks hay disponibles y cómo son sus salidas reales.

Para el comportamiento común de todas las herramientas ve a [Herramientas](Herramientas).

## Blocks disponibles

Las dos herramientas leen el catálogo de `data/blocks/`. Hoy tiene 5 archivos y 6 nombres de block:

| Block | App | Categoría | Hijos permitidos | Props |
|---|---|---|---|---|
| `rich-text` | `vtex.rich-text@0.x` | basic | ninguno (hoja) | 6 |
| `info-card` | `vtex.store-components@3.x` | basic | ninguno (hoja) | 11 |
| `flex-layout.row` | `vtex.flex-layout@0.x` | layout | `any` | 9 |
| `flex-layout.col` | variante de `flex-layout.row` (mismo archivo) | layout | `any` | 9 (las de `flex-layout.row`) |
| `shelf` | `vtex.shelf@1.x` | product | `product-summary.shelf` | 11 |
| `image` | `vtex.store-components@3.x` | basic | ninguno (hoja) | 11 |

<details>
<summary>Props de cada block (nombre, tipo, default y valores permitidos)</summary>

**`rich-text`**

| Prop | Tipo | Default | Valores |
|---|---|---|---|
| `text` | string | `""` | |
| `textPosition` | enum | `"LEFT"` | `LEFT`, `CENTER`, `RIGHT` |
| `textAlignment` | enum | `"LEFT"` | `LEFT`, `CENTER`, `RIGHT`, `JUSTIFY` |
| `blockClass` | string \| string[] | — | |
| `font` | enum | `"t-body"` | `t-heading-1` a `t-heading-5`, `t-body`, `t-small`, `t-mini` |
| `textColor` | string | `"c-on-base"` | |

**`info-card`**

| Prop | Tipo | Default | Valores |
|---|---|---|---|
| `headline` | string | — | |
| `subhead` | string | — | |
| `imageUrl` | string | — | |
| `imageActionUrl` | string | — | |
| `callToActionMode` | enum | `"button"` | `none`, `button`, `link` |
| `callToActionText` | string | — | |
| `callToActionUrl` | string | — | |
| `textPosition` | enum | `"left"` | `left`, `center`, `right` |
| `textAlignment` | enum | `"left"` | `left`, `center`, `right` |
| `isFullModeStyle` | boolean | `false` | |
| `blockClass` | string \| string[] | — | |

**`flex-layout.row` / `flex-layout.col`**

| Prop | Tipo | Default | Valores |
|---|---|---|---|
| `blockClass` | string \| string[] | — | |
| `horizontalAlign` | enum | `"left"` | `left`, `center`, `right`, `between`, `around` |
| `verticalAlign` | enum | `"top"` | `top`, `middle`, `bottom` |
| `preventVerticalStretch` | boolean | `false` | |
| `rowGap` | number | `0` | |
| `colGap` | number | `0` | |
| `preserveLayoutOnMobile` | boolean | `false` | |
| `experimentalHideChildren` | boolean | `false` | |
| `fullWidth` | boolean | `false` | |

**`shelf`**

| Prop | Tipo | Default | Valores |
|---|---|---|---|
| `category` | number | — | |
| `collection` | number | — | |
| `orderBy` | enum | `"OrderByTopSaleDESC"` | `OrderByTopSaleDESC`, `OrderByReleaseDateDESC`, `OrderByBestDiscountDESC`, `OrderByPriceDESC`, `OrderByPriceASC`, `OrderByNameASC`, `OrderByNameDESC` |
| `maxItems` | number | `10` | |
| `minItemsPerPage` | number | `1` | |
| `itemsPerPage` | number | `5` | |
| `scroll` | enum | `"BY_PAGE"` | `BY_PAGE`, `ONE_BY_ONE` |
| `arrows` | boolean | `true` | |
| `showTitle` | boolean | `true` | |
| `title` | string | — | |
| `paginationDotsVisibility` | enum | `"visible"` | `visible`, `hidden`, `desktopOnly`, `mobileOnly` |

**`image`**

| Prop | Tipo | Default | Obligatoria |
|---|---|---|---|
| `src` | string | — | **sí** |
| `alt` | string | `""` | |
| `href` | string | — | |
| `link` | object | — | |
| `maxWidth`, `maxHeight`, `minWidth`, `minHeight` | number \| string | — | |
| `width`, `height` | number \| string | — | |
| `blockClass` | string \| string[] | — | |

`src` de `image` es la única prop obligatoria de todo el catálogo.

La variante `flex-layout.col` declara en `flex-layout.json` su propia lista de 3 props (`horizontalAlign`, `verticalAlign` y `width`), pero ninguna de las dos herramientas la usa: `lookup-block-props` y `add-block` muestran y validan siempre las 9 props de `flex-layout.row`. Por eso `width` en un `flex-layout.col` genera el aviso de prop desconocida.

</details>

El catálogo es pequeño y no se sincroniza automáticamente con la documentación oficial, así que puede estar incompleto o desactualizado: la URL que aparece en el campo "Documentation" de cada salida es la referencia final. Para añadir un block ve a [Añadir conocimiento](Anadir-conocimiento).

## Cómo se encuentra un block

Las dos herramientas usan la misma función, `findBlock` ([`src/knowledge/search.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/knowledge/search.ts)):

1. **Coincidencia exacta.** Busca el nombre en `data/blocks/_index.json`, distinguiendo mayúsculas. `flex-layout.col` está en el índice y apunta a `flex-layout.json`, así que devuelve el block `flex-layout.row` (con `flex-layout.col` como variante).
2. **Coincidencia parcial.** Si no hay exacta, recorre los blocks en el orden del índice (`rich-text`, `info-card`, `flex-layout`, `shelf`, `image`) y devuelve **el primero** cuyo `blockName`, o el de alguna de sus variantes, contenga el texto buscado. Esta comparación no distingue mayúsculas.

Por qué importa: la coincidencia parcial ayuda cuando el modelo escribe un nombre incompleto, pero puede devolver un block distinto del esperado. Casos verificados:

| Entrada | Block devuelto |
|---|---|
| `"flex-layout"` | `flex-layout.row` |
| `"layout"` | `flex-layout.row` |
| `"Rich-Text"` | `rich-text` |
| `""` | `rich-text` (una cadena vacía está contenida en cualquier nombre) |
| `"slider-layout"` | ninguno: mensaje "not found" |

Revisa siempre el título de la respuesta (`# Block: ...`) para confirmar qué block se encontró.

## lookup-block-props

Código: [`src/tools/lookup-block-props.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/lookup-block-props.ts)

> Look up the props, description, and usage examples for any VTEX IO Store Framework block (e.g. rich-text, flex-layout.row, shelf, image, info-card)

Pese al "any" de la descripción, solo responde por los 6 nombres del catálogo.

### Parámetros

| Nombre | Tipo | Obligatorio | Default | Notas |
|---|---|---|---|---|
| `blockName` | string | sí | — | Se acepta `""`, que devuelve `rich-text`. |

### Qué devuelve

Un documento Markdown con:

1. Título `# Block: \`<blockName>\``, app y versión, categoría y descripción.
2. **Allowed children:** la lista, o `none (leaf block)` si está vacía.
3. **Props:** una entrada por prop con tipo, `**required**` u `optional`, el default (se omite si es `null`) y los valores permitidos si es un enum.
4. **Variants:** solo si el block tiene variantes (hoy, `flex-layout.row`).
5. **Examples:** cada ejemplo del archivo de datos como bloque `jsonc`.
6. **Documentation:** la URL de la documentación oficial.

### Ejemplo

Llamada:

```json
{ "blockName": "info-card" }
```

Salida real (84 líneas, recortada):

````
# Block: `info-card`

**App:** `vtex.store-components@3.x`
**Category:** basic
**Description:** Displays a card with an image, headline, subheadline, and a call-to-action button

**Allowed children:** none (leaf block)

## Props

- **headline** `string` — optional
  Main heading text displayed on the card

- **subhead** `string` — optional
  Secondary text displayed below the headline

...

- **callToActionMode** `enum` — optional (default: `"button"`)
  CTA display mode
    Allowed values: `none`, `button`, `link`

...

- **isFullModeStyle** `boolean` — optional (default: `false`)
  If true, text overlaps the image (full image mode)

- **blockClass** `string | string[]` — optional
  Block container class(es) for CSS targeting


## Examples

#### Promotional banner with CTA
```jsonc
{
  "info-card#promo": {
    "props": {
      "headline": "Summer Sale",
      "subhead": "Up to 50% off on selected items",
      "imageUrl": "https://storecomponents.vtexassets.com/assets/banner.png",
      "callToActionMode": "button",
      "callToActionText": "Shop Now",
      "callToActionUrl": "/sale",
      "textPosition": "left",
      "isFullModeStyle": true
    }
  }
}
```

#### Simple card with link
...

## Documentation
https://developers.vtex.com/docs/apps/vtex.store-components/infocard
````

Con `{ "blockName": "flex-layout" }` la coincidencia es parcial y la salida empieza así:

```
# Block: `flex-layout.row`

**App:** `vtex.flex-layout@0.x`
**Category:** layout
**Description:** Flexible row layout block. Use flex-layout.row for horizontal arrangements and flex-layout.col for vertical (column) arrangements. Children blocks are placed inside.

**Allowed children:** any
```

### Block no encontrado

Salida real con `{ "blockName": "slider-layout" }` (sin `isError`):

```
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

## add-block

Código: [`src/tools/add-block.ts`](https://github.com/zeluizr/vtex-io-mcp/blob/main/src/tools/add-block.ts)

> Generate a JSONC snippet for a VTEX IO block ready to paste into blocks.jsonc. Validates props against the block schema.

### Parámetros

| Nombre | Tipo | Obligatorio | Default real | Notas |
|---|---|---|---|---|
| `blockName` | string | sí | — | |
| `blockId` | string | no | ninguno | Si se pasa, la clave es `<blockName>#<blockId>`. Si no, la clave es solo `<blockName>`. |
| `props` | objeto (claves string, valores libres) | no | ninguno | |
| `children` | string[] | no | ninguno | Se escriben bajo la clave `children`. |

La descripción de `blockId` dice "Defaults to the blockName". En la práctica, sin `blockId` la clave queda sin sufijo `#`: por ejemplo, `"shelf"`, no `"shelf#shelf"`.

### Qué hace

1. Busca el block con `findBlock` (ver [Cómo se encuentra un block](#cómo-se-encuentra-un-block)).
2. Arma la clave con **el nombre que escribiste**, no con el del block encontrado.
3. **Si el block no existe**, devuelve un aviso y un snippet con `props` y `children` tal como llegaron, sin validar.
4. **Si el block existe**, valida y agrega avisos:
   - `Warning: Unknown props (not in schema): ...` por cada clave de `props` que no está en el catálogo.
   - `Warning: Required props not provided: ...` por cada prop obligatoria ausente (hoy solo `src` de `image`).
5. Arma el snippet:
   - `props` si se pasaron y no están vacías.
   - `children` si se pasaron y no están vacíos.
   - `blocks` con los hijos permitidos cuando el block los define, el primero no es `any` y no pasaste `children`. Hoy solo ocurre con `shelf`, que agrega `"blocks": ["product-summary.shelf"]`.
6. Devuelve los avisos, el snippet en un bloque `jsonc`, la app y la versión, la descripción, los hijos permitidos (si los hay) y la lista de props disponibles.

Los avisos no impiden generar el snippet: siempre sale, y decidir si se corrige queda en manos del modelo o de ti.

### Qué no valida

- **Tipos:** `text: 123` en `rich-text` pasa sin aviso.
- **Valores de enum:** `textAlignment: "FOO"` pasa sin aviso.
- **Hijos en blocks hoja:** `children` en `image` pasa sin aviso.
- **Nombre de la clave:** `blockName: "flex-layout"` con `blockId: "main"` valida contra `flex-layout.row`, pero genera la clave `"flex-layout#main"`, que no es un block real. Usa el nombre exacto.

Para comprobar tipos y valores permitidos, consulta antes `lookup-block-props`.

### Ejemplo con props válidas

Llamada:

```json
{
  "blockName": "rich-text",
  "blockId": "hero",
  "props": { "text": "# Hola", "textAlignment": "CENTER" }
}
```

Salida real:

````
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

**Block:** `vtex.rich-text@0.x`
**Description:** Renders text content using Markdown syntax, supporting headings, bold, italic, links, and more



**Available props:**
- `text` (string) — Text written in Markdown
- `textPosition` (enum) — Text horizontal alignment
- `textAlignment` (enum) — Text alignment (CSS text-align)
- `blockClass` (string | string[]) — Block container class(es) for CSS targeting
- `font` (enum) — Typography token for the text font
- `textColor` (string) — CSS color variable or token for text color (e.g. 'c-on-base', 'c-emphasis')
````

La sangría del snippet es irregular (4 espacios dentro de las props y la llave de cierre desalineada) porque el objeto se serializa con `JSON.stringify(snippet, null, 4)` dentro de una plantilla con 2 espacios. El JSON es válido; un formateador lo deja limpio.

### Ejemplo con avisos

Llamada con una prop inexistente y sin la obligatoria `src`:

```json
{ "blockName": "image", "blockId": "banner", "props": { "foo": 1 } }
```

Inicio de la salida real:

````
Warning: Unknown props (not in schema): `foo`
Warning: Required props not provided: `src`

Add the following to your `blocks.jsonc` file:

```jsonc
{
  "image#banner": {
    "props": {
        "foo": 1
    }
}
}
```
````

### Ejemplo con hijos automáticos

Llamada:

```json
{ "blockName": "shelf" }
```

Inicio de la salida real:

````
Add the following to your `blocks.jsonc` file:

```jsonc
{
  "shelf": {
    "blocks": [
        "product-summary.shelf"
    ]
}
}
```

**Block:** `vtex.shelf@1.x`
**Description:** Displays a horizontal shelf (carousel) of products fetched from a collection, category, or search query

**Allowed children:** product-summary.shelf
````

### Block fuera del catálogo

Llamada:

```json
{ "blockName": "minicart.v2", "props": { "x": 1 } }
```

Salida real completa:

````
Warning: Block "minicart.v2" not found in knowledge base — generating snippet without prop validation.

```jsonc
{
  "minicart.v2": {
    "props": {
        "x": 1
    }
}
}
```
````

### Error de validación de entrada

Si `props` no es un objeto (por ejemplo, `"props": "texto"`), el SDK rechaza la llamada antes de ejecutarla: `isError: true` con `MCP error -32602: Input validation error` y el detalle `"expected": "object", "received": "string", "path": ["props"]`.

## Flujo recomendado

1. `lookup-block-props` para ver props, valores permitidos y ejemplos.
2. `add-block` por cada block de la composición, con `blockId` para distinguir instancias (`rich-text#title`, `rich-text#subtitle`).
3. Un `flex-layout.row` o `flex-layout.col` con `children` que referencien esos IDs.
4. Pegar los fragmentos dentro del objeto raíz de `store/blocks.jsonc` y formatear el archivo.

## Ver también

- [Herramientas de apps y backend](Herramientas-Apps-y-Backend): `scaffold-vtex-app` con el builder `store` genera un `blocks.jsonc` inicial.
- [Herramientas de documentación](Herramientas-Documentacion): `search-courses` con `basic-blocks` o `layout-blocks`.
- [Base de conocimiento](Base-de-conocimiento): el esquema de los archivos de `data/blocks`.
- [Hoja de ruta](Hoja-de-ruta): blocks y herramientas planeados, como `validate-blocks`.
