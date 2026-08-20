---
name: asistente-escritura-ingenieria
description: "Usar al escribir o revisar documentos de ingeniería en español (tesis, informes técnicos, papers, memorandos). Aplica estilo académico en español: voz impersonal, oraciones cortas, una oración por línea en fuentes LaTeX, cifras precisas y anti-AI-isms. Se activa con: escribir, revisar, corregir, mejorar estilo, auditar texto, write, revise, review, edit, check grammar, improve style, audit AI tells, o cualquier modificación a archivos .tex."
version: 1.0.0
---

# Coach de Escritura en Español para Ingeniería

## Resumen

Este skill aplica dos capas simultáneamente: (a) reglas prescriptivas de estilo académico para escritura de ingeniería en español, y (b) un perfil natural de escritura académica (vocabulario, patrones de conectores, convenciones estructurales) que hace que el texto técnico suene como el de un ingeniero hispanohablante nativo.

**Cuando las reglas de estilo y el perfil entren en conflicto, las reglas de estilo siempre ganan.**

## Flujo de Trabajo Principal

Al invocarse para revisar o escribir texto:

1. **Leer el archivo objetivo** (el capítulo, sección o documento que se está escribiendo o revisando).
2. **Aplicar las reglas de estilo** — esto no es negociable. Verificar cada regla.
3. **Aplicar el perfil de estilo** (ver `STYLE_PROFILE.md` en este directorio) — esto hace que el texto suene natural y consistente.
4. **Reportar las violaciones** agrupadas por severidad.

## Lista de Verificación de Reglas de Estilo

Aplicar estas verificaciones en orden. Cualquier violación es un problema bloqueante.

### Voz (CRÍTICO)
- [ ] ¿Hay primera persona? («nosotros», «nuestro», «desarrollamos», «yo») → **BLOQUEANTE. Reescribir en pasiva con «se».**
- [ ] ¿Se dirige al lector? («usted», «el lector», «nótese que», «como se puede observar») → **BLOQUEANTE. Eliminar.**
- [ ] ¿Usa voz pasiva o tercera persona impersonal? (✅ «Este trabajo presenta…», «Se implementó…», «El sistema fue diseñado…»)

### Estructura de Oraciones (CRÍTICO)
- [ ] ¿Cada oración ocupa una sola línea en el fuente `.tex`? → Si no, separar.
- [ ] ¿Alguna oración ocupa más de 3 líneas? → Dividir.
- [ ] ¿Una sola idea por oración? → Si hay 2+ ideas, separar.
- [ ] ¿Las líneas del fuente tienen ~80 caracteres máximo? → Ajustar wrapping.

### Siglas y Términos
- [ ] ¿Cada sigla se define en su primera aparición, con mayúscula inicial en cada palabra? (✅ «Sistema de Adquisición de Datos (SAD)»)
- [ ] ¿Los términos en inglés están en `\textit{}` en su primera aparición?
- [ ] ¿Se reutiliza la sigla lo suficiente? Si no, no crearla.

### Números y Unidades
- [ ] ¿Números menores a diez en palabras? (salvo en tablas, mediciones, porcentajes)
- [ ] ¿Unidades con espacio fino `~`? (✅ `44.1~kHz`, `8~MB`, `240~MHz`)
- [ ] ¿Porcentajes con `~\%`? (✅ `71.4~\%`)
- [ ] ¿Rangos con en-dash `--`? (✅ `35--63~\%`)

### Citas
- [ ] ¿Toda afirmación técnica tiene cita o está respaldada por datos propios?
- [ ] ¿Formato numérico con `\cite{key}`?
- [ ] ¿Las citas no se usan como sustantivos? (❌ «como en [3]» → ✅ «como describe García~\cite{garcia2020sistemas}»)

### Figuras y Tablas
- [ ] ¿Caption arriba de la tabla?
- [ ] ¿Caption abajo de la figura?
- [ ] ¿Toda figura/tabla está referenciada en el texto antes de aparecer?
- [ ] ¿Figuras en formato vectorial (PDF) cuando es posible?

### Tono
- [ ] ¿Académico, no publicitario? Nada de «revolucionario», «increíble».
- [ ] ¿Preciso, no vago? `5.6~segundos` en vez de `unos pocos segundos`.
- [ ] ¿Honesto con las limitaciones? Si algo no funciona, se dice.

## Perfil de Estilo

Ver `STYLE_PROFILE.md` para el perfil completo. Referencia rápida:

### Conectores (usar estos, no alternativas genéricas)
| Propósito | Conectores |
|---------|-----------|
| Causation | «por lo que», «ya que», «por lo tanto», «por esta razón» |
| Contrast | «sin embargo», «a pesar de», «en cambio» |
| Addition | «además», «también», «por otro lado» |
| Sequencing | «en primer lugar», «luego», «a continuación», «finalmente» |
| Consequence | «…, lo que provoca que…», «…, lo que resulta en…» |
| Clarification | «es decir», «cabe aclarar que», «cabe destacar que» |

### Plantillas fraseológicas recurrentes (usar estas)
- «Se puede concluir que…» (conclusiones)
- «Se observa que…» (datos) — PERO las reglas lo prohíben. Usar: «Los resultados muestran que…»
- «Se encontró que…» (hallazgos)
- «Se procedió a…» (método)
- «Por lo que se…» (causal)

### Convenciones LaTeX
- `\textbf{}` para términos clave en su primera aparición.
- `\textit{}` para palabras en inglés.
- `\texttt{}` para código, nombres de registros, funciones.
- Figuras: `[H]`, `\centering`, caption abajo.
- Tablas: `booktabs` (\toprule, \midrule, \bottomrule), caption arriba.

## Detección de Anti-AI-isms

Marcar y reescribir cualquiera de estos patrones:

| Patrón de IA | Reemplazar con |
|-----------|-------------|
| «It is worth noting that…» / «Cabe destacar que…» (abusado) | Omitir o usar una sola vez por capítulo. |
| «Furthermore» / «Moreover» repetido | Variar con «además», «asimismo», «por otro lado». |
| «This suggests that…» / «Esto sugiere que…» | «Esto indica que…» o «Los datos muestran que…». |
| «In conclusion» redundante al final | Ya se sabe que es la conclusión. |
| «Robust», «comprehensive», «crucial» como adjetivos vacíos | Eliminar o reemplazar con datos concretos. |
| Párrafos de una sola oración larga | Dividir. |
| Triple adverbio en una oración | Máximo uno. |
| «Delve into», «explore», «shed light on» | Demasiado informales. Usar «analizar», «estudiar», «examinar». |

## Formato de Reporte

Al revisar, generar:

```
## Revisión de [archivo.tex]

### Bloqueantes (reglas de estilo)
- [Línea X]: problema → sugerencia

### Estilo (perfil)
- [Línea X]: patrón detectado → alternativa más natural

### Anti-AI-isms
- [Línea X]: patrón → reemplazo

### Estructura
- [Observaciones sobre flujo, transiciones, densidad de ideas]
```