# Coach de Escritura en Español para Ingeniería

Usar este skill al escribir o revisar documentos de ingeniería en español — tesis, informes técnicos, papers o memorandos.

## Qué hace

Aplica un estilo académico en español consistente para la escritura de ingeniería:

- **Voz impersonal** — nunca primera persona, siempre construcciones pasivas con «se».
- **Oraciones cortas** — una idea por oración, una oración por línea en fuentes LaTeX.
- **Cifras precisas** — unidades con espacio fino (`44.1~kHz`), porcentajes (`71.4~\%`), rangos con en-dash.
- **Conectores naturales** — un conjunto curado de conectores en español que hacen que el texto técnico fluya como si lo hubiera escrito un ingeniero nativo.
- **Anti-AI-isms** — detecta y reescribe patrones comunes de escritura de IA («cabe destacar que», «robust», «furthermore»).

## Instalación

```bash
npx skills add <your-username>/asistente-escritura-ingenieria
```

## Uso

Pedir al agente que escriba o revise un documento en español, y aplicará las reglas de estilo automáticamente. Para documentos LaTeX, también aplica el formato de una oración por línea, la definición correcta de siglas y las convenciones de booktabs/siunitx.

## Archivos

- `SKILL.md` — las instrucciones del skill y la lista de verificación de cumplimiento.
- `STYLE_PROFILE.md` — el perfil de escritura: conectores, plantillas fraseológicas, convenciones LaTeX.

`STYLE_PROFILE.md` se puede personalizar según los trabajos escritos del usuario. Al reemplazar los ejemplos y patrones por los propios del usuario, el asistente se ajusta con mayor precisión a su estilo de escritura.