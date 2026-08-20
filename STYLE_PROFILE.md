# Perfil de Escritura Académica de Ingeniería en Español

Perfil de estilo extraído de un corpus de trabajos universitarios de ingeniería: informes de laboratorio, monografías y papers IEEE.

---

## 1. Voz y Persona

### Patrón dominante: Pasiva impersonal con «se»

Este es el rasgo más consistente en el corpus. Cero instancias de primera persona.

- «Se implementó el módulo de adquisición de datos…»
- «Se diseñó el circuito de acondicionamiento de señal…»
- «Se montó el prototipo sobre una placa de pruebas…»
- «Se puede concluir que los resultados obtenidos…»
- «Se encontró que el error disminuye al aumentar la resolución…»
- «Se procedió a calibrar el instrumento…»
- «Se decidió utilizar una arquitectura de dos etapas…»

**Construcciones de observación frecuentes:** «Se puede ver que…», «Se observa que…», «Se puede notar que…», «Se puede apreciar…».

**Nota:** Las reglas de estilo prohíben «como se puede observar» y similares. Reemplazar por «Los resultados muestran que…», «Los datos indican que…», «En la Fig. X se presenta…».

---

## 2. Estructura de Oraciones

### En informes de laboratorio: oraciones largas, multi-cláusula
Ejemplo típico (5 cláusulas en una oración):
> «Al medir la salida del amplificador se verificó que la tensión de offset fuera menor a 5~mV, al medir se encontró que este valor era de 2~mV, por lo que se decidió que la corrección por software era innecesaria.»

### En papers: más cortas por restricción de columna
> «Los sistemas embebidos de bajo consumo se han difundido rápidamente en los últimos años como una solución que reduce el costo energético y facilita el despliegue de sensores distribuidos.»

### En monografías: longitud media, tono expositivo-técnico
> «En los últimos años, los dispositivos de Internet de las Cosas (IoT) se han vuelto herramientas muy populares tanto para aficionados como para profesionales.»

### Para documentos formales: oraciones cortas
Una idea por oración. Una oración por línea en el fuente `.tex`. Esto es un cambio respecto al estilo histórico, pero es vinculante para documentos formales.

---

## 3. Conectores y Transiciones

| Categoría | Conectores usados (alta frecuencia) |
|-----------|-------------------------------------|
| Visual/observación | «Se puede ver que», «Se observa que», «como se ve en», «se puede apreciar» |
| Causación | «por lo que», «por lo tanto», «por ello», «ya que», «esto se debe a que», «lo que provoca que» |
| Secuenciación | «En primer lugar», «Luego», «A continuación», «Finalmente», «Para comenzar» |
| Adición | «Además», «También», «Por otro lado», «Asimismo» |
| Contraste | «Sin embargo», «En cambio», «A pesar de», «No obstante», «De todas maneras» |
| Clarificación | «Es decir», «Esto es», «Cabe aclarar que», «Cabe destacar que» |
| Método/propósito | «Para ello», «Con el objetivo de», «De esta manera», «De esta forma» |
| Logro | «Se logró», «Se consiguió», «Se pudo» |
| Necesidad | «Se debe», «Es necesario», «Se necesita» |

---

## 4. Plantillas Fraseológicas Recurrentes

Estas aparecen casi textualmente en 3+ documentos del corpus:

- «Se puede concluir que…» (apertura de conclusiones)
- «Se observa que…» / «Se puede observar que…» (comentario de datos)
- «Se procedió a…» + infinitivo (método)
- «En la(s) siguiente(s) figura(s)/tabla(s) se…» (referencia cruzada)
- «…como se muestra/mencionó en…» (referencia cruzada)
- «Se encontró que…» / «se encontraron…» (hallazgos)
- «Por lo que se + [verbo en 3ra persona]» (causal)
- «A pesar de» + sustantivo/infinitivo (concesión)
- «…, lo que + [verbo]…» (cláusula de resultado)

---

## 5. Tratamiento de Términos Técnicos

### Siglas y acrónimos
Patrón: término en español primero, sigla en `\textbf{}`.
- «interfaz de usuario (\textbf{IU})»
- «sistema de adquisición de datos (\textbf{SAD})»

### Préstamos del inglés
Siempre en `\textit{}`, nunca traducidos.
- *dataset*, *framework*, *real-time*, *pipeline*, *firmware*, *gateway*
- *software*, *hardware*, *debug*, *loop*, *polling*
- *performance*, *paper*, *full bridge*, *on-board*, *layout*

### Código y registros
Siempre en `\texttt{}`.
- `\texttt{REG_CONFIG}`, `\texttt{REG_STATUS}`, `\texttt{Python}`
- `\texttt{ADC1}`, `\texttt{UART0}`

---

## 6. Figuras, Tablas y Ecuaciones

### Figuras
- Caption abajo, frase nominal corta descriptiva.
- `[H]`, `[!t]`, o `[ht]` para posicionamiento.
- `\includegraphics[width=...]` con `\centering`.
- Referencia en texto: «en la Fig. \ref{}» o `\textbf{Fig. \ref{}}`.
- Subfiguras con `subfig` o `subcaption`.

### Tablas
- Caption arriba.
- `booktabs` con `\toprule`, `\midrule`, `\bottomrule`.
- `siunitx` con columnas S cuando hay unidades.
- Referencia en texto: «en la Tabla \ref{}» o `\textbf{Tabla \ref{}}`.

### Ecuaciones
- Numeradas con `\label{}` y referenciadas con `\eqref{}`.
- Variables explicadas en prosa inmediatamente antes o después.
- `siunitx` con `\si{}` y `\SI{}{}` para unidades.

---

## 7. Estructura de Documentos

### Informes de laboratorio (patrón consistente)
1. Carátula (logo institucional, materia, autor, fecha)
2. Índice
3. Enunciado (recuadro)
4. Desarrollo / Resolución (secciones numeradas)
5. Conclusiones
6. Bibliografía / Anexos

### Paper IEEE
1. Título + Autores
2. Abstract + Keywords
3. Introducción
4. Secciones temáticas paralelas
5. Conclusión
6. Referencias

---

## 8. Fortalezas e Idiosincrasias

### Fortalezas
- Disciplina absoluta con la voz impersonal: nunca primera persona.
- Referencias cruzadas sistemáticas a figuras, tablas y ecuaciones.
- Separación clara de fases: diseño → análisis → resultados.
- Honestidad con limitaciones y resultados inesperados.

### Idiosincrasias a corregir en documentos formales
- Oraciones excesivamente largas (4-6 cláusulas). Las reglas exigen cortas.
- Uso de «se puede ver/observar» que las reglas catalogan como dirigirse al lector.
- Fuente `.tex` sin separación de oraciones por línea (corregir).
- Ocasionales errores gramaticales: «mejormente conocido» → «más conocido» (ejemplo ilustrativo del tipo de error a corregir).
- Inconsistencia en bold para referencias a figuras en el texto.

---

## 9. Alineación con las Reglas de Estilo

| Directriz | Práctica histórica | Acción para documentos formales |
|-----------|-------------------|---------------------|
| Nunca primera persona | Cumple. | Mantener. |
| No dirigirse al lector | Parcial. Usa «se puede ver». | Prohibir «se puede observar/ver». Usar alternativas. |
| Oraciones cortas | No cumple. | Dividir. Máximo 3 líneas. |
| Una oración por línea | No cumple. | Aplicar estrictamente. |
| Términos inglés en itálica | Mayormente cumple. | Ser consistente. |
| Caption tabla arriba, figura abajo | Cumple. | Mantener. |
| Referenciar antes de mostrar | Cumple. | Mantener. |