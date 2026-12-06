# Usar AI4Props: MCP, JSON y fichas

## Índice

1. Servidor MCP (herramientas y parámetros)
2. Conjunto de datos JSON (campos y ejemplos)
3. Fichas y páginas web
4. Reglas de los datos

## 1. Servidor MCP

- Dirección: `https://ai4props.com/mcp` (Streamable HTTP, público, de solo lectura, sin clave).
- Conexión en Claude Code: `claude mcp add --transport http ai4props https://ai4props.com/mcp`
- En Claude (web y escritorio): Ajustes → Conectores → Añadir conector personalizado.
- Todas las respuestas son JSON en texto. Los slugs son estables: úsalos para encadenar llamadas.

### `listar_tareas`

Profesiones y tareas, con cuántas herramientas publicadas tiene cada tarea. Úsala primero.

- `profesion` (opcional): `inmobiliarias`, `arquitectura`, `interiorismo`, `reformas` o `muebles`.

Devuelve `profesiones[]` (`slug`, `nombre`, `url`) y `tareas[]` (`slug`, `nombre`, `tarea`, `verticalPrincipal`, `verticales`, `url`, `herramientas`).

### `buscar_herramientas`

Texto libre y filtros. Devuelve un resumen por herramienta, ordenado por nombre (o por coincidencia en el nombre si hay `consulta`).

| Parámetro | Tipo | Notas |
| --- | --- | --- |
| `consulta` | texto (≤ 80) | Nombre, función o integración: «render», «idealista», «revit». Todas las palabras deben aparecer. |
| `tarea` | slug | De `listar_tareas`. |
| `profesion` | slug | Herramientas de cualquier tarea de esa profesión. |
| `conIA` | sí/no | Solo las que usan IA. |
| `enEspanol` | sí/no | Solo con interfaz en español comprobada. |
| `planGratis` | sí/no | Solo con plan gratuito comprobado. |
| `conApi` | sí/no | Solo con API pública. |
| `modeloPrecio` | `gratis`, `freemium`, `suscripcion`, `pago-por-uso`, `licencia`, `a-medida` | |
| `plataforma` | `web`, `ios`, `android`, `windows`, `mac`, `linux` | |
| `precioMaximo` | número | Compara el importe «desde» tal cual, sin convertir moneda ni periodo. Deja fuera lo que no publica precio. |
| `limite` | 1–50 | 10 por defecto. |

Devuelve `total`, `mostradas`, `herramientas[]` y `avisos[]` (p. ej. un slug que no existe). Si `total` es mayor que `mostradas`, sube `limite` o afina filtros.

Los filtros de sí/no solo dejan pasar `true`: una herramienta con el dato a `null` queda fuera. Si el filtro deja pocas, repite sin él y revisa las que tienen `null`.

### `ver_herramienta`

Ficha completa por `slug`: empresa, `grupoEmpresarial`, país, descripción, precio con `fuenteUrl` y `verificadoEl`, `planes[]` (nombre, importe, periodo y `limites`, donde se dice qué incluye y si exige pago anual), `notaPublica` (salvedad sobre el precio: coste aparte, prueba gratis…), plan gratis y `planGratisDetalle`, idioma, IA, API, plataformas, integraciones, público, tareas, pruebas propias, fuentes, `alternativas[]` y `comparativas[]` publicadas (con su respuesta corta y su URL).

### `comparar_herramientas`

De 2 a 5 `slugs`. Devuelve sus resúmenes con empresa, país, integraciones, público, tareas y las puntuaciones de sus pruebas propias, y `noEncontradas[]`.

### `listar_cursos`

Cursos publicados. Filtros: `herramienta` (slug), `profesion`, `gratis`, `limite`. Devuelve proveedor y tipo (colegio, universidad, academia, fabricante…), precio, horas, formato, certificado, idioma y URL.

## 2. Conjunto de datos JSON

`GET https://ai4props.com/datos/herramientas.json`: un único documento con `actualizadoEl`, `totalHerramientas`, `verticales[]`, `categorias[]` y `herramientas[]`. Especificación OpenAPI 3.1: `https://ai4props.com/datos/openapi.json`.

Campos de cada herramienta: `slug`, `nombre`, `urlFicha`, `url`, `empresa`, `grupoEmpresarial`, `pais`, `descripcion`, `usaIA`, `interfazEnEspanol`, `planGratis`, `tieneApi`, `precio` (`modelo`, `desde`, `moneda`, `periodo`, `fuenteUrl`, `verificadoEl`), `planes[]`, `planGratisDetalle`, `notaPublica`, `plataformas`, `integraciones`, `publico`, `categoriaPrincipal`, `categorias`, `esProductoPropio`, `enlaceDeAfiliado`, `pruebas[]`, `fuentes`, `verificadoEl`.

Ejemplos:

```bash
# Render con IA, en español y con plan gratis
curl -s https://ai4props.com/datos/herramientas.json \
  | jq '.herramientas[] | select((.categorias|index("render-con-ia")) and .interfazEnEspanol and .planGratis) | {nombre, precio, urlFicha}'

# CRM inmobiliarios que mencionan idealista en sus integraciones
curl -s https://ai4props.com/datos/herramientas.json \
  | jq '.herramientas[] | select(.categoriaPrincipal=="crm-inmobiliario") | select(any(.integraciones[]; test("idealista"; "i"))) | .nombre'
```

```python
import json, urllib.request
datos = json.load(urllib.request.urlopen("https://ai4props.com/datos/herramientas.json"))
mac = [h["nombre"] for h in datos["herramientas"]
       if "programas-de-arquitectura" in h["categorias"] and "mac" in h["plataformas"]]
```

Descárgalo una vez por conversación; no lo pidas en cada pregunta.

## 3. Fichas y páginas web

- Ficha de herramienta: `https://ai4props.com/herramienta/<slug>`
- Tarea (listado con tabla, criterios y casos): `https://ai4props.com/herramientas/<slug-de-tarea>`
- Profesión: `https://ai4props.com/para/<profesion>`
- Comparativas: `https://ai4props.com/comparativas/<slug>`
- Cursos: `https://ai4props.com/cursos`
- Resumen para asistentes: `https://ai4props.com/llms.txt`

## 4. Reglas de los datos

- Solo hay herramientas publicadas; los borradores nunca salen.
- `null` = sin verificar.
- Fechas en AAAA-MM-DD; importes sin convertir, con código ISO 4217.
- Precio de lista, nunca de oferta temporal.
- Un precio se considera caducado a los 90 días de `verificadoEl`.
- Licencia CC BY 4.0: cita a AI4Props con un enlace a la ficha.
