# AI4Props MCP

Servidor MCP remoto de [AI4Props](https://ai4props.com), el directorio en español de software e IA para inmobiliarias, arquitectura, interiorismo, reformas y muebles.

Conecta tu asistente (Claude, ChatGPT, Cursor, VS Code…) y pregúntale por herramientas del sector con datos comprobados: precio de lista con fuente y fecha, plan gratis, interfaz en español, IA, plataformas, integraciones y pruebas propias.

```
https://ai4props.com/mcp
```

- **Sin cuenta ni clave.** Es público y de solo lectura.
- **Transporte:** Streamable HTTP.
- **Datos:** los mismos que [ai4props.com/datos](https://ai4props.com/datos): solo fichas publicadas y revisadas por una persona.

## Conectarlo

**Claude (web y escritorio):** Ajustes → Conectores → Añadir conector personalizado → URL `https://ai4props.com/mcp`.

**Claude Code (plugin con el MCP y la skill):** dentro de Claude Code, escribe

```
/plugin install ai4props --marketplace Jorgerl02/ai4props-mcp
```

En versiones anteriores a la 2.1.275, en dos pasos desde la terminal:

```bash
claude plugin marketplace add Jorgerl02/ai4props-mcp
```

```bash
claude plugin install ai4props@ai4props
```

Si solo quieres el MCP:

```bash
claude mcp add --transport http ai4props https://ai4props.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "ai4props": { "url": "https://ai4props.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "ai4props": { "type": "http", "url": "https://ai4props.com/mcp" }
  }
}
```

**ChatGPT:** admite servidores MCP remotos (Streamable HTTP, sin autenticación) en el modo desarrollador. Los pasos y los planes o espacios de trabajo que lo permiten están en la [guía oficial de OpenAI](https://developers.openai.com/api/docs/guides/developer-mode); usa la URL `https://ai4props.com/mcp` y la opción sin autenticación.

Cualquier otro cliente compatible con MCP por HTTP funciona con la misma URL.

## Herramientas

| Herramienta | Qué hace |
| --- | --- |
| `listar_tareas` | Profesiones (inmobiliarias, arquitectura, interiorismo, reformas, muebles) y tareas (render con IA, CRM inmobiliario, presupuestos de obra…), con su slug y cuántas herramientas hay. Es el mejor punto de partida. |
| `buscar_herramientas` | Texto libre (en español) más filtros: tarea, profesión, IA, interfaz en español, plan gratis, API, modelo de precio, plataforma y precio máximo. `tarea` y `profesion` aceptan los slugs que lista el esquema. Devuelve 10 resultados (25 si filtras por tarea o profesión) y `avisos` cuando hay más o cuando un filtro deja cero. |
| `ver_herramienta` | Ficha completa: empresa, `grupoEmpresarial` y país, precio de lista con fuente y fecha, `planes`, `planGratisDetalle`, `notaPublica`, idioma, plataformas, integraciones, pruebas propias, fuentes, alternativas y comparativas. |
| `comparar_herramientas` | De 2 a 5 herramientas lado a lado: precio, `planes`, `planGratisDetalle`, `notaPublica`, empresa y `grupoEmpresarial`, si es producto propio o lleva enlace de afiliado, y las puntuaciones de las pruebas propias. |
| `listar_cursos` | Cursos sobre estas herramientas (colegios profesionales, universidades, academias, fabricantes): precio, horas, formato, certificado y `disponibilidad`. Por defecto solo los que no han terminado; `incluirPasados` añade las ediciones ya celebradas. |

Todas son de solo lectura (`readOnlyHint`).

### Ejemplos de preguntas

- «¿Qué herramientas de render con IA tienen plan gratis y están en español?»
- «Compara D5 Render y Lumion para un estudio de arquitectura pequeño.»
- «Busca un CRM inmobiliario que se integre con idealista.»
- «¿Qué cursos de IA para arquitectura hay y cuánto cuestan?»

## Cómo leer los datos

- **Precio:** el precio de lista que publica el fabricante, nunca uno de oferta, con `fuenteUrl` y `verificadoEl`. El «desde» es el plan **de pago** más barato; el gratuito, si lo hay, va en `planGratisDetalle`. `precioMaximo` compara el «desde» tal cual, sin convertir moneda ni periodo.
- **`planes[]`:** cada plan publicado con `nombre`, `importe`, `moneda`, `periodo`, `limites` (qué incluye y si exige pago anual), `enPromocion`, `fuenteUrl` y `verificadoEl`. Sirve para dar el precio del plan que cubre el caso, no solo el «desde».
- **`planGratisDetalle`:** qué incluye de verdad el plan gratis: `limites`, `marcaDeAgua`, `pideTarjeta` y `verificadoEl`.
- **`notaPublica`:** salvedad sobre el precio o el plan (pago anual obligatorio, coste aparte, prueba gratis).
- **`grupoEmpresarial`:** el grupo al que pertenece la empresa, si lo tiene (Inmovilla es de idealista).
- **Fechas:** al dar un importe, cita el `verificadoEl` del precio o del plan; el `verificadoEl` de la raíz es la fecha de revisión de la ficha.
- **`null` significa «sin comprobar»**, no «no». Si un dato es `null`, no lo des por hecho.
- **Pruebas propias:** cuando hay una, es la misma entrada pasada por cada herramienta, con fecha y firma.
- Cita la ficha (`urlFicha`) y la fecha de verificación al recomendar.

## Skill para Claude

[`skills/ai4props`](skills/ai4props) es una skill que enseña a un asistente a elegir, filtrar y comparar software e IA del sector con estos datos: entender el encargo, mirar primero lo que el usuario ya paga, comparar con los criterios de cada tarea, dar el precio del plan que cubre su caso y comprobar lo propio del mercado español (RGPD, facturación, portales, imágenes virtuales). Funciona con el MCP o, sin él, con el JSON abierto.

- **Claude Code:** viene con el plugin (ver [Conectarlo](#conectarlo)). Si prefieres solo la skill, copia la carpeta a `~/.claude/skills/` (o a `.claude/skills/` de tu proyecto).

  ```bash
  git clone https://github.com/Jorgerl02/ai4props-mcp && cp -r ai4props-mcp/skills/ai4props ~/.claude/skills/
  ```

- **Claude (web y escritorio):** comprime la carpeta `ai4props` en un .zip y súbela en Ajustes → Capacidades → Skills.

La carpeta `evals/` tiene los casos de prueba con los que se mide.

## Licencia

Este repositorio (documentación, skill, plugin y `server.json`) y los datos que sirve `https://ai4props.com/mcp` se publican con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (texto completo en [`LICENSE`](LICENSE)): puedes reutilizarlos, también con fines comerciales, citando a AI4Props con un enlace a la fuente (https://ai4props.com).

El servidor se ejecuta en ai4props.com; aquí no está su código.

---

## English

Remote, read-only MCP server for [AI4Props](https://ai4props.com), a Spanish-language directory of software and AI tools for real estate, architecture, interior design, renovation and furniture, focused on the Spanish market. No account or key needed.

- **URL:** `https://ai4props.com/mcp` (Streamable HTTP)
- **Claude Code plugin (MCP + skill):** `/plugin install ai4props --marketplace Jorgerl02/ai4props-mcp`
- **Tools:** `listar_tareas`, `buscar_herramientas`, `ver_herramienta`, `comparar_herramientas`, `listar_cursos`. Data and search are in Spanish: translate queries to Spanish.
- **ChatGPT:** remote MCP servers are supported in developer mode; see [OpenAI's guide](https://developers.openai.com/api/docs/guides/developer-mode) (no authentication).
- **Data:** human-reviewed listings with list prices (source and verification date; «desde» is the cheapest paid plan), published plans, free-plan details, Spanish UI, AI, platforms, integrations and in-house tests. Licensed CC BY 4.0.
- **Skill:** [`skills/ai4props`](skills/ai4props) teaches an assistant how to choose and compare these tools (in Spanish). Copy it to `~/.claude/skills/` in Claude Code, or zip the folder and upload it in Claude's Settings → Capabilities → Skills.
