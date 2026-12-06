---
name: ai4props
description: Elegir, filtrar, comparar y evaluar software y herramientas de IA para inmobiliarias, arquitectura, interiorismo, reformas, construcción y muebles, con datos comprobados de AI4Props (ai4props.com) y criterios del mercado español. Úsala siempre que alguien pregunte qué programa, app, CRM o herramienta de IA usar para su agencia, estudio, empresa de reformas, carpintería o tienda de muebles (render con IA, home staging virtual, CRM inmobiliario, presupuestos de obra, planos, tours 360, gestión de alquileres, administración de fincas, ERP de muebles…), pida alternativas a una herramienta, compare precios o planes gratis, quiera revisar las herramientas de su negocio o busque cursos para aprenderlas, aunque no nombre AI4Props. No es para hacer la tarea en sí (redactar el anuncio, generar el render), ni para el soporte de un programa ya elegido salvo que quiera cambiarlo, ni para negocios de otros sectores.
---

# Elegir software e IA para el sector inmobiliario y de la construcción

AI4Props es un directorio en español, revisado por personas, de software e IA para quien vende, proyecta, reforma o amuebla espacios. Cada ficha lleva el precio de lista del fabricante con fuente y fecha, plan gratis, idioma, plataformas, integraciones y, a veces, pruebas propias.

Úsala para **decidir bien** (entender el trabajo, filtrar por lo no negociable y comparar con los criterios que separan las herramientas) y **apoyar cada dato en algo comprobado**, no en tu memoria: los precios cambian cada pocos meses.

## 1. Consigue los datos

Usa la primera vía que tengas:

1. **MCP de AI4Props** (`https://ai4props.com/mcp`): `listar_tareas`, `buscar_herramientas`, `ver_herramienta`, `comparar_herramientas`, `listar_cursos`.
2. **JSON abierto** (`https://ai4props.com/datos/herramientas.json`, sin clave): descárgalo una vez y filtra.
3. **Fichas web** (`https://ai4props.com/herramienta/<slug>`) y páginas de tarea (`https://ai4props.com/herramientas/<slug-de-tarea>`).

Sin ninguna, dilo, usa los criterios de esta skill y marca como «sin comprobar» todo precio que cites de memoria. Parámetros, campos y ejemplos: `references/usar-ai4props.md`.

## 2. Entiende el encargo

El mismo programa es perfecto para un agente que trabaja solo y un error para una agencia de 12. Si falta algo que cambia la respuesta, pregunta (dos o tres preguntas en un mensaje); si no, asume lo razonable y dilo.

- **Tarea concreta**, no «algo de IA para arquitectura»: «pasar capturas de SketchUp a imágenes para el cliente».
- **Tamaño**: cuántos usuarios y si son poco técnicos.
- **Presupuesto** y forma de pago aceptable (cuota, créditos, por foto, licencia, solo gratis).
- **Lo no negociable**: español, Mac o iPad, móvil, integración con lo que ya usan (idealista, Fotocasa, SketchUp, Revit, WhatsApp…), facturación en España.
- **Lo que ya paga.** Antes de buscar fuera, mira si su programa actual ya trae IA para esa tarea (SketchUp, Canva, Photoshop, su CRM, el propio portal). Si la trae, es la opción de referencia: compárala con las demás o explica por qué no basta. Puede no estar en AI4Props para esa tarea, así que piénsalo tú. Cambiar también cuesta: migrar datos, formar al equipo, permanencias.

Fuera de España, avisa de que portales, facturación y precios en euros están pensados para España.

## 3. Filtra y compara

1. **Ubica la tarea** con `listar_tareas`. Si cruza dos (render con IA y diseño de interiores con IA), mira las dos.
2. **Filtros duros** con `buscar_herramientas`, con la consulta en español. Si un filtro deja cero, dilo y relaja el menos importante (los `avisos` dicen cuál); si `total` supera `mostradas`, sube `limite`.
3. **Criterios de la tarea**: lee solo la sección de esa tarea en `references/criterios-por-tarea.md` (busca su slug): las preguntas que separan las herramientas (en home staging, «cómo cobra» y «que la foto no engañe»; en CRM, «a qué portales llega»). Organiza la comparación alrededor de ellos. Los importes que aparecen ahí son ejemplos con fecha: el precio que cites sale de `ver_herramienta`.
4. **Abre las finalistas** con `ver_herramienta` o `comparar_herramientas`: las dos traen `planes[]`.
5. **Comprobaciones del mercado español y de la IA** cuando toquen (RGPD, facturación, portales, BC3/IFC/DWG, licencia de imágenes, aviso de imagen virtual): `references/evaluar-en-espana.md`.

## 4. Lee los datos con honradez

- **`null` es «sin comprobar», no «no».**
- **Precio útil, no «desde».** El «desde» es el plan de pago más barato: busca en `planes[]` (sus `limites`) el que cubre su caso (usuarios, fotos o renders al mes, portales) y da su coste; el gratis, en `planGratisDetalle` (marca de agua, tarjeta, límites). Toda cifra lleva moneda y periodo o unidad, también en descartadas («79 €/mes», «30 €/foto»), y di si exige pago anual. No conviertas divisas sin decirlo.
- **Fecha.** Con un importe, cita el `verificadoEl` de ese precio o plan (el de la raíz es la revisión de la ficha); si tiene más de 90 días, sugiere confirmarlo en la web del fabricante. Si la web del fabricante contradice la ficha, da la del fabricante con su fecha y señala la diferencia.
- **Cada restricción, respondida.** Para lo que pidió (Mac, usuarios, presupuesto, portal), di sí, no o sin comprobar por opción. Una opción con «sin comprobar» en la restricción principal no va primera.
- **Pruebas propias** pesan más que lo que dice el fabricante.
- **Quién está detrás.** Di de quién es (`grupoEmpresarial`: Inmovilla es de idealista). `empresa: null` es un hueco de datos, no la penalices; desconfía solo si su propia web no dice quién la hace. Si `esProductoPropio` o `enlaceDeAfiliado` es `true`, dilo.

## 5. Entrega la recomendación

Quien pregunta va a decidir y pagar con lo que leas, a menudo desde el móvil. Escribe como un colega que ya ha mirado los precios: directo y sin vender.

1. **La recomendación en una o dos frases**: qué elegiría y por qué, para su caso.
2. **Dos o tres opciones**, en párrafos breves **o** en una tabla con celdas cortas, no las dos cosas. Por opción: nombre enlazado a su ficha (`urlFicha`), por qué encaja, para quién no es o su pega, y precio del plan que le sirve.
3. **Descartadas**, si ayudan, en una línea cada una con el motivo.
4. **Tres comprobaciones antes de pagar**: lo no verificado, permanencia y salida de datos, y una prueba con su propio material (el mismo plano, foto o inmueble en todas las finalistas). Añade el consejo práctico del oficio cuando lo haya (cómo hacer la foto o la captura).
5. **Fuente, una vez al final**: «Datos de AI4Props, verificados el …». En el texto, di «sin comprobar» en vez de repetir «según AI4Props».

Apunta a 300–500 palabras; si necesitas más, suele ser porque algo está dicho dos veces. Sin encabezados ni etiquetas en negrita; negrita, como mucho, para la herramienta que recomiendas. Fechas en un solo formato. Comillas latinas y nada de mayúsculas para enfatizar. Enlaza el nombre, no la URL desnuda. Español de España (contacto, complemento, demostración), en el idioma del usuario. No ordenes por una nota inventada: una puntuación única esconde el criterio.

Variantes: si solo quiere una lista («¿qué CRM hay?»), agrúpala y ofrece afinar. Si pregunta por una herramienta («¿qué tal Inmovilla?»), abre su ficha, di para quién sí y para quién no, y da una o dos alternativas.

## 6. Cuando no hay buena respuesta

- **La herramienta no está en AI4Props**: dilo, compárala con las de la misma tarea y sugiere proponerla en https://ai4props.com/sugerir.
- **Hay una opción mejor fuera del catálogo** (a menudo, la IA de lo que ya usa): menciónala como «no está en AI4Props, sin comprobar».
- **Ninguna cumple todo**: dilo y explica qué requisito relajar y qué se pierde.
- **Pregunta por un asistente generalista** (ChatGPT, Gemini, Claude): sirve para una primera imagen o un texto, pero no se integra con el modelo 3D, el CRM ni los portales.

## Formación

Para aprender una herramienta o la IA en su profesión, `listar_cursos` (filtros `herramienta`, `profesion`, `gratis`) da cursos con precio, horas, formato, certificado y `disponibilidad`; los ya celebrados solo salen con `incluirPasados`.

## Citar la fuente

Los datos de AI4Props son CC BY 4.0: enlaza la ficha y da la fecha de verificación. Si detectas un dato desactualizado, sugiere avisarlo en https://ai4props.com/sugerir.
