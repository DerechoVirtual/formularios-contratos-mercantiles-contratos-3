---
name: indice
description: "Índice de los 26 formularios de Contratos mercantiles: compraventa, suministro, transporte y servicios — Contratos y pactos III. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos mercantiles: compraventa, suministro, transporte y servicios — Contratos y pactos III: índice de formularios

> Plugin `formularios-contratos-mercantiles-contratos-3` · 26 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre empresas del día a día: compraventa mercantil e internacional, suministro, transporte terrestre, marítimo y aéreo, logística, obra y servicios profesionales, consultoría, publicidad, eventos y turismo, condiciones generales de venta y cláusulas especiales.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-mercantiles-contratos-3:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-mercantiles`: Escritos de trámite y Comunicaciones y cartas
- `formularios-contratos-mercantiles-contratos-1`: Contratos y pactos I
- `formularios-contratos-mercantiles-contratos-2`: Contratos y pactos II

### Contratos, pactos y cláusulas (26)

| Código | Formulario | Skill |
|---|---|---|
| MER-0514 | Contrato de transporte de mercancías de ejecución continuada | `contrato-transporte-mercancias-ejecucion-continuada-mer-0514` |
| MER-0523 | Contrato de transporte marítimo de mercancías por fletamento o conocimiento de embarque | `contrato-transporte-maritimo-mercancias-fletamento-mer-0523` |
| MER-0525 | Contrato de transporte terrestre de mercancías por carretera | `contrato-transporte-terrestre-mercancias-carretera-mer-0525` |
| MER-0541 | Contrato de subcontratación entre contratista y subcontratista | `contrato-subcontratacion-entre-contratista-mer-0541` |
| MER-0557 | Contrato de suministro de productos alimentarios | `contrato-suministro-productos-alimentarios-mer-0557` |
| MER-0560 | Contrato de suministro de gasóleo | `contrato-suministro-gasoleo-mer-0560` |
| MER-0577 | Contrato de viaje combinado para incorporar a los bonos o billetes | `contrato-viaje-combinado-incorporar-bonos-billetes-mer-0577` |
| MER-0579 | Contrato de venta a plazos de bienes muebles | `contrato-venta-plazos-bienes-muebles-mer-0579` |
| MER-0581 | Contrato de transporte marítimo internacional de mercancías | `contrato-transporte-maritimo-internacional-mercancias-mer-0581` |
| MER-0582 | Contrato internacional de permuta de bienes | `contrato-internacional-permuta-bienes-mer-0582` |
| MER-0583 | Contrato de transporte de mercancías por carretera en ámbito internacional | `contrato-transporte-mercancias-carretera-ambito-mer-0583` |
| MER-0584 | Contrato de transporte de mercancías por carretera en ámbito nacional | `contrato-transporte-mercancias-carretera-ambito-mer-0584` |
| MER-0588 | Contrato de venta de un buque | `contrato-venta-buque-mer-0588` |
| MER-0595 | Contrato de venta de maquinaria industrial | `contrato-venta-maquinaria-industrial-mer-0595` |
| MER-0596 | Contrato general de compraventa mercantil | `contrato-general-compraventa-mercantil-mer-0596` |
| MER-0597 | Contrato de suministro periódico de bienes | `contrato-suministro-periodico-bienes-mer-0597` |
| MER-0598 | Contrato de venta internacional de mercaderías | `contrato-venta-internacional-mercaderias-mer-0598` |
| MER-0602 | Contrato de subcontratación de una obra | `contrato-subcontratacion-obra-mer-0602` |
| MER-0603 | Contrato de suministro de alimentos y servicio de catering | `contrato-suministro-alimentos-servicio-catering-mer-0603` |
| MER-0606 | Contrato mercantil de un actor para interpretar un personaje en una película | `contrato-mercantil-actor-interpretar-personaje-pelicula-mer-0606` |
| MER-0607 | Contrato mercantil de obra o servicios prestados en régimen de teletrabajo | `contrato-mercantil-obra-servicios-prestados-regimen-mer-0607` |
| MER-0609 | Contrato internacional para fabricar y suministrar materiales y equipos | `contrato-internacional-fabricar-suministrar-materiales-mer-0609` |
| MER-0610 | Contrato internacional para transportar mercancías por ferrocarril | `contrato-internacional-transportar-mercancias-mer-0610` |
| MER-0611 | Contrato internacional de suministro en régimen de exclusividad | `contrato-internacional-suministro-regimen-exclusividad-mer-0611` |
| MER-0613 | Contrato internacional de servicios logísticos para transporte por carretera | `contrato-internacional-servicios-logisticos-transporte-mer-0613` |
| MER-0616 | Contrato mercantil de arrendamiento de servicios profesionales | `contrato-mercantil-arrendamiento-servicios-mer-0616` |
