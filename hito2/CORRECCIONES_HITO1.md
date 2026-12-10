# Correcciones del Hito 1 respecto a la entrega original

**Proyecto:** chatbot RAG sobre misiones espaciales (PLN, UC3M, 2026/27). Este documento complementa `hito1.ipynb` corregido y `MILESTONE_2.md`, sin sustituir sus resultados ni sus instrucciones de reproducción. La comparación se ha hecho entre el notebook original adjuntado (`hito1/hito1.ipynb`, 29 celdas) y el revisado (`hito2/hito1.ipynb`, 39 celdas).

## 1. Resumen cuantitativo

| Elemento | Hito 1 original | Hito 1 corregido |
|---|---|---|
| Corpus indexado | 3.314 documentos (3.157 Wikipedia + 157 PDF) | **3.157 documentos de Wikipedia** |
| Unidad | Fragmentos | **Misma unidad de indexación:** fragmentos |
| Fragmentos | 19.620 (9.359 procedentes de PDF) | **10.261** |
| Lematización | spaCy y filtrado por frecuencia | **Mismo esquema**, aplicado al corpus filtrado |
| N-gramas | Sustituían unigramas | **Se añaden a los unigramas**, sin sustituirlos |
| Términos después del filtrado | 57.422 | **30.723** |
| Generador de consultas | `llama3.1:8b` | **`qwen3:8b`**, prompt más controlado y hasta 4 intentos |
| Verificaciones adicionales | Regeneración básica si aparece el título | **Reglas heurísticas, evidencia, NER, coincidencias léxicas y juez orientativo** |
| Consultas generadas | 100 | **100 (nuevo conjunto generado)** |
| Consultas revisadas manualmente | 40 (10 por integrante) | **100 (25 por integrante)** |
| Consultas conservadas en `queries.jsonl` | 82 | **43** |
| Descartes | 18 (16 dato erróneo, 1 trivial, 1 ambigua) | **57 (37 ambiguas, 10 erróneas, 8 triviales, 2 copia literal)** |

**Atención:** las 100 preguntas de la versión corregida se generaron de nuevo a partir del corpus modificado; no debe interpretarse la diferencia "82 a 43" como si fueran exactamente las mismas 100 consultas.

## 2. Motivos de las correcciones

### Colección y fragmentación

Se excluyeron los **157 PDF** procedentes de NTRS, JPL y los *press kits* del Apolo. Representaban aproximadamente el **5 % de los documentos**, pero generaban **9.359 de 19.620 fragmentos (casi el 48 %)**; un PDF tenía 1.244 fragmentos. Esto hacía muy heterogéneo el índice y podía favorecer a documentos largos al conservar la puntuación del mejor fragmento. Se mantienen los identificadores, la longitud objetivo (300 palabras), los documentos cortos completos (hasta 400 palabras) y el solapamiento de 45 palabras; ahora hay 10.261 fragmentos. El Hito 2 **debe usar estos mismos fragmentos**.

Tras excluir los PDF, el máximo de fragmentos por documento se reduce de 1.244 a 78, con una mediana de 2. Además, se incorpora una evaluación secundaria a nivel del fragmento de origen y se analiza la longitud de los documentos recuperados incorrectamente frente a la de los relevantes. Se observa una posible tendencia de TF-IDF a favorecer documentos largos, pero no se confirma un sesgo sistemático.

### Preprocesado y n-gramas

Se mantiene spaCy (`en_core_web_sm`), limpieza, lematización, selección de categorías gramaticales, stopwords y filtrado por frecuencia documental, con **la misma función para consultas y documentos**. El cambio principal es conservar tokens individuales y añadir expresiones compuestas (`space`, `station`, `space_station`) en lugar de reemplazarlos. Se comparó esta decisión mediante BM25: sustitución frente a adición, Recall@5 **0,8140 frente a 0,7674**, Recall@10 **0,8140 frente a 0,8605** y MRR@10 **0,6702 frente a 0,7150**. El resultado es mixto y McNemar no detecta diferencias significativas (p = 0,5).

### Consultas *known-item* y control de generación

En lugar de utilizar el conjunto original de `llama3.1:8b`, se generaron **100 nuevas preguntas** con `qwen3:8b`, mediante selección reproducible de documentos/fragmentos y ocultación del nombre de la misión. Para evitar preguntas demasiado obvias se ocultan las fichas técnicas al generador (no se eliminan del índice) y se exige suficiente texto narrativo. Se añaden prompt estructurado, evidencia, reglas heurísticas de verificación, hasta **4 intentos** y un juez `llama3.1:8b` para **avisos orientativos**. Los avisos no son decisiones automáticas: también pueden ser falsos positivos o pasar por alto errores.

### Revisión manual completa

Los cuatro integrantes revisaron las **100 consultas**, 25 por persona, con una segunda pasada más rápida sobre las conservadas. Se evalúa **la calidad de la pregunta**, no la validez de la respuesta generada como referencia definitiva del Hito 2. Para decidir un descarte se comprueba el fragmento, el artículo completo y, cuando es necesario, otros documentos relacionados. Cada descarte tiene **un motivo principal**: ambigua, dato erróneo, trivial o copia literal (5 o más palabras consecutivas reformulables; con excepciones justificadas). En lugar de ampliar `relevant_ids` ante una pregunta ambigua, se descarta para evitar etiquetar como fallo la recuperación de otro documento igualmente válido. Se conservan 43 preguntas, incluidas 21 con avisos que no justificaron descartarlas.

### Solape léxico

Se modificó el prompt para evitar fechas concretas, favorecer las paráfrasis y reducir la copia literal del fragmento. Mientras que en el conjunto original 72 de 82 consultas incluían un año y 13 copiaban cinco o más palabras consecutivas, en el nuevo conjunto ninguna de las 43 consultas incluye un año y solo 3 presentan dichas coincidencias consecutivas, consideradas aceptables durante la revisión manual.

El solape medio de lemas sigue siendo elevado (81 % frente al 83 % original). Se almacena el solape de cada consulta y se evalúa la recuperación en tres tramos: bajo (1 consulta), medio (16) y alto (26). Esto permite analizar su influencia y comparar posteriormente los métodos dispersos con la recuperación densa del Hito 2, aunque la escasez de consultas con solape bajo limita las conclusiones.

### Longitud de los fragmentos y modelo de embeddings

La corrección advertía de que un fragmento de 300 palabras tiene unos 400 tokens, más de los 256 que admite `all-MiniLM-L6-v2`. Se resuelve en el Hito 2: se usa `BAAI/bge-m3`, con un máximo de 8.192 tokens, y ningún fragmento se trunca (mediana de 437 tokens, medida con su tokenizador).

### Nuevos baselines y evaluación

Se reconstruyeron **TF-IDF + coseno** (Gensim) y **BM25 Lucene** (`bm25s`, `k1=1,5`, `b=0,75`) sobre los 10.261 fragmentos y se evaluó el **documento** de referencia, agrupando fragmentos por mejor puntuación y eliminando duplicados antes del top 5/10. Las consultas reciben idéntico preprocesado. Se documentan métricas, fallos comunes, McNemar exacto, evaluación secundaria del fragmento de origen, solape léxico y efecto de los n-gramas.

**Exportación de rankings para el Hito 2.** Se añadió una celda que guarda los 100 primeros documentos recuperados por TF-IDF y BM25 para cada consulta en `cache/baseline_rankings.json`. Este archivo permite reutilizar los rankings en el Hito 2 para analizar aciertos y fallos y realizar la búsqueda híbrida, sin reconstruir los índices dispersos. Se comprobó que los 10 primeros documentos coinciden con los rankings originales, por lo que las métricas del Hito 1 no se modifican.

| Versión y método | Recall@5 | Recall@10 | MRR@10 |
|---|---:|---:|---:|
| Original: TF-IDF (82 consultas) | 0,7927 | 0,8780 | 0,6759 |
| Original: BM25 (82 consultas) | 0,9146 | 0,9634 | 0,8813 |
| **Corregido: TF-IDF (43 consultas)** | **0,6047** | **0,6977** | **0,4812** |
| **Corregido: BM25 (43 consultas)** | **0,7674** | **0,8605** | **0,7150** |

**No es una comparación experimental del antes/después**: cambiaron corpus, preprocesado y conjunto de consultas. En la versión corregida BM25 supera a TF-IDF (McNemar exacto: p = 0,0156 con K=5 y p = 0,0391 con K=10). El análisis examina 10 fallos comunes en top 5, de los que 5 siguen fuera del top 10, y las dificultades asociadas a descripciones poco específicas, documentos de la misma familia y paráfrasis. El elevado solape medio de lemas (81 %) se declara como limitación posible de un conjunto generado a partir de fragmentos.

## 3. Transparencia y límites

La corrección se diseñó para reducir consultas inválidas y reforzar la evaluación, **no para elevar artificialmente los resultados del baseline**. Las 43 consultas siguen teniendo distintos niveles de especificidad y el análisis de errores forma parte del resultado. La revisión manual reduce errores conocidos, pero no garantiza que todas las preguntas sean inequívocas. El segundo LLM no sustituyó la revisión humana. Las respuestas preliminares del Hito 1 no se consideran referencias validadas. En el Hito 2 se han usado solo como orientación en la revisión manual de 10 respuestas del chatbot evaluadas por el LLM juez, contrastándolas siempre con los fragmentos que recibió el chatbot.

