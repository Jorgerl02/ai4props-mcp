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

**Claude Code:**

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

Cualquier otro cliente compatible con MCP por HTTP funciona con la misma URL.

## Herramientas

| Herramienta | Qué hace |
| --- | --- |
| `listar_tareas` | Profesiones (inmobiliarias, arquitectura, interiorismo, reformas, muebles) y tareas (render con IA, CRM inmobiliario, presupuestos de obra…), con su slug y cuántas herramientas hay. Es el mejor punto de partida. |
| `buscar_herramientas` | Texto libre más filtros: tarea, profesión, IA, interfaz en español, plan gratis, API, modelo de precio, plataforma y precio máximo. |
| `ver_herramienta` | Ficha completa: empresa y país, precio de lista con fuente y fecha, plan gratis, idioma, plataformas, integraciones, pruebas propias, fuentes, alternativas y comparativas. |
| `comparar_herramientas` | De 2 a 5 herramientas lado a lado, con las puntuaciones de las pruebas propias. |
| `listar_cursos` | Cursos sobre estas herramientas (colegios profesionales, universidades, academias, fabricantes): precio, horas, formato y certificado. |

Todas son de solo lectura (`readOnlyHint`).

### Ejemplos de preguntas

- «¿Qué herramientas de render con IA tienen plan gratis y están en español?»
- «Compara D5 Render y Lumion para un estudio de arquitectura pequeño.»
- «Busca un CRM inmobiliario que se integre con idealista.»
- «¿Qué cursos de IA para arquitectura hay y cuánto cuestan?»

## Cómo leer los datos

- **Precio:** el precio de lista que publica el fabricante, nunca uno de oferta, con `fuenteUrl` y `verificadoEl`. `precioMaximo` compara el importe «desde» tal cual, sin convertir moneda ni periodo.
- **Planes:** el «desde» es el plan más barato. `planes[]` dice qué incluye cada uno y si exige pago anual, y `notaPublica` avisa de costes aparte o de pruebas gratis.
- **`null` significa «sin comprobar»**, no «no». Si un dato es `null`, no lo des por hecho.
- **Pruebas propias:** cuando hay una, es la misma entrada pasada por cada herramienta, con fecha y firma.
- Cita la ficha (`urlFicha`) y la fecha de verificación al recomendar.

## Skill para Claude

[`skills/ai4props`](skills/ai4props) es una skill que enseña a un asistente a elegir, filtrar y comparar software e IA del sector con estos datos: entender el encargo, mirar primero lo que el usuario ya paga, comparar con los criterios de cada tarea, dar el precio del plan que cubre su caso y comprobar lo propio del mercado español (RGPD, facturación, portales, imágenes virtuales). Funciona con el MCP o, sin él, con el JSON abierto.

- **Claude Code:** copia la carpeta a `~/.claude/skills/` (o a `.claude/skills/` de tu proyecto).

  ```bash
  git clone https://github.com/Jorgerl02/ai4props-mcp && cp -r ai4props-mcp/skills/ai4props ~/.claude/skills/
  ```

- **Claude (web y escritorio):** comprime la carpeta `ai4props` en un .zip y súbela en Ajustes → Capacidades → Skills.

La carpeta `evals/` tiene los casos de prueba con los que se mide.

## Licencia

Los datos se publican con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): puedes reutilizarlos, también con fines comerciales, citando a AI4Props con un enlace a la fuente.

Este repositorio solo contiene la documentación y la ficha del servidor (`server.json`). El servidor se ejecuta en ai4props.com.

---

## English

Remote, read-only MCP server for [AI4Props](https://ai4props.com), a Spanish-language directory of software and AI tools for real estate, architecture, interior design, renovation and furniture, focused on the Spanish market. No account or key needed.

- **URL:** `https://ai4props.com/mcp` (Streamable HTTP)
- **Tools:** `listar_tareas`, `buscar_herramientas`, `ver_herramienta`, `comparar_herramientas`, `listar_cursos`
- **Data:** human-reviewed listings with list prices (source and verification date), free plan, Spanish UI, AI, platforms, integrations and in-house tests. Licensed CC BY 4.0.
- **Skill:** [`skills/ai4props`](skills/ai4props) teaches an assistant how to choose and compare these tools (in Spanish). Copy it to `~/.claude/skills/` in Claude Code, or zip the folder and upload it in Claude's Settings → Capabilities → Skills.
