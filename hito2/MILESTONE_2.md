# Hito 2 · Chatbot RAG sobre misiones espaciales

**PLN — UC3M (2026/27)** · **Entrega:** 11/12/2026, 23:59  
**Repositorio:** https://github.com/kevinMGII/uc3m-pln-rag-2026 · **Commit:** `[HASH DE ENTREGA]`

> **Borrador para completar:** `[PENDIENTE]` indica resultados o decisiones aún no verificados. El informe definitivo debe contener las salidas ejecutadas del Hito 2 y no conservar estos marcadores.

## Decisiones de diseño

**Colección y evaluación.** Se mantienen los **3.157 artículos de Wikipedia**, sus **10.261 fragmentos** (documentos de hasta 400 palabras completos; los demás, 200–300 palabras y 45 de solapamiento) y las **43 consultas** del `queries.jsonl` del Hito 1 corregido. Se recuperan fragmentos, se puntúa cada documento por su mejor fragmento, se eliminan duplicados y se calculan Recall@5, Recall@10 y MRR@10 **a nivel de documento**. Los baselines se recalcularon tras las correcciones.

**Reutilización de los baselines.** Los rankings de TF-IDF y BM25 del Hito 1 corregido se exportaron a `cache/baseline_rankings.json`, con los 100 primeros documentos por consulta. Los utilizaremos para comparar los aciertos y fallos de los métodos y, posteriormente, implementar la búsqueda híbrida RRF. Se verificó que el top 10 es idéntico al evaluado originalmente en el Hito 1.

**Embeddings:** `[MODELO MULTILINGÜE]`, `model.max_seq_length = [N]` tokens, `[D]` dimensiones; **[X] %** de fragmentos truncados (medidos con el tokenizador del modelo elegido). `[PREFIJOS DE CONSULTA/DOCUMENTO, SI PROCEDEN]` (por ejemplo, E5 usa `query: ` / `passage: `). El experimento previo con `BAAI/bge-small-en-v1.5` (solo inglés: 512 tokens, 384 dimensiones, **4,1 %** truncado) es **provisional**: las nuevas instrucciones requieren elegir y evaluar un modelo **multilingüe** y reconstruir sus embeddings.

**Base vectorial y recuperación:** **Chroma**, persistente, **distancia coseno**, con vector, texto, `chunk_id`, `doc_id`, título y URL de cada fragmento. Ya se comprobó la integridad del índice exploratorio (10.261 entradas). Con el modelo definitivo: `[N FRAGMENTOS CANDIDATOS]`; agrupar por documento antes del top K. **Opcional:** `[RRF / RERANKER / NO IMPLEMENTADO]`.

**Generación:** `[LLM OPEN-WEIGHT Y VERSIÓN]`, `temperature=0`; prompt con **fragmentos recuperados e identificadores**, que obliga a **responder solo según el contexto**, **citar fuentes**, **abstenerse** cuando falte información y **respetar el idioma de la pregunta**. Clave del servidor mediante variable de entorno **`UC3M_LLM_KEY`**, nunca en el repositorio.

## Recuperación: una misma prueba de 43 consultas

| Método | Recall@5 | Recall@10 | MRR@10 |
|---|---:|---:|---:|
| TF-IDF + coseno (H1 corregido) | 0,6047 | 0,6977 | 0,4812 |
| **BM25 Lucene** (`k1=1,5`, `b=0,75`) | **0,7674** | **0,8605** | **0,7150** |
| Densa: `[MODELO]` + Chroma | `[X]` | `[X]` | `[X]` |
| Híbrida / reranking (**solo si se implementa**) | `[X]` | `[X]` | `[X]` |

**Análisis:** `[VENTAJAS/DESVENTAJAS FRENTE A BM25; CASOS CONCRETOS Y POSIBLES CAUSAS]`. **No usar** las salidas preliminares del Hito 2 con 64 consultas.

## Evaluación de la generación y requisitos funcionales

| Requisito | Prueba cuantitativa | Resultado |
|---|---|---|
| Citas válidas | % de respuestas cuyas citas pertenecen a los documentos recuperados; comprobación automática | `[A/N; %]` |
| Abstención | **10–20** preguntas sin respuesta en el corpus; % de abstenciones correctas | `[A/N; %]` |
| Fidelidad y relevancia | `[N]` respuestas calificadas con rúbrica por LLM juez; `[M]` juicios comprobados a mano | `[NOTA; ACUERDO A/M]` |
| Idioma | `[N]` preguntas en español e inglés; % respondidas en el idioma de la pregunta | `[A/N; %]` |
| Tiempo de respuesta | Mediana de latencia por consulta para el RAG completo | `[X s]` |

**Revisión manual del LLM juez.** Se contrastarán manualmente sus valoraciones en una muestra de 10 respuestas. Como orientación, podrán consultarse las respuestas preliminares (`answer`) y los fragmentos de origen (`source_chunk`) del Hito 1. Estas respuestas no fueron validadas, por lo que la revisión se basará en comprobar directamente la información de los documentos y los fragmentos proporcionados al chatbot.

**Ejemplos y errores:** `[1 ACIERTO: consulta, evidencia, respuesta y citas]`; `[1 FALLO DE RECUPERACIÓN: el documento necesario no estaba entre los recuperados]`; `[1 FALLO DE GENERACIÓN: había evidencia, pero la respuesta/cita fue incorrecta]`. **Limitaciones:** `[ALUCINACIONES, CONSULTAS POCO ESPECÍFICAS, PARÁFRASIS, TIEMPO DE RESPUESTA Y DEMÁS ERRORES OBSERVADOS]`.

## Correcciones del Hito 1 y decisiones pendientes

Respecto al cuaderno original: **3.314 → 3.157 documentos** (se excluyen 157 PDF), **19.620 → 10.261 fragmentos**; los n-gramas se **añaden** a los unigramas; la generación pasa a `qwen3:8b` con verificaciones, reintentos y juez orientativo. Se revisan **100/100 consultas** (antes 40), con **57 descartes** (37 ambiguas, 10 erróneas, 8 triviales, 2 copias literales) y **43 conservadas** (antes 82). Se regenera `queries.jsonl` y se recalcula la evaluación. **Las métricas de antes y después no son directamente comparables**, porque cambian corpus y consultas. Detalle en [`CORRECCIONES_HITO1.md`](CORRECCIONES_HITO1.md).

## Reproducción, siguiente paso y uso de IA

1. Instalar dependencias desde la raíz: `pip install -r requirements.txt`. Ejecutar notebooks desde **`hito2/`**, junto a `corpus/` y el `queries.jsonl` definitivo de **43 consultas**; ejecutar `hito1.ipynb` para reproducir los baselines.
2. Ejecutar `hito2.ipynb`: medir truncamiento del modelo final, generar/cargar embeddings, reconstruir Chroma (10.261 fragmentos), recuperar y evaluar. Las carpetas `cache/` y `chroma_db/` se regeneran; no subirlas. `[COMPLETAR PASOS DE GENERACIÓN/EVALUACIÓN IMPLEMENTADOS]`.
3. Configurar `UC3M_LLM_KEY` fuera del código, lanzar las pruebas con antelación para evitar la saturación del servidor y conservar **notebook ejecutado con salidas visibles**.

**Siguiente paso:** `[EXTENSIÓN DEL HITO 3 Y PLAN DE EVALUACIÓN]`. **Uso de IA:** `qwen3:8b` (preguntas del Hito 1), `llama3.1:8b` (avisos) y ChatGPT (revisión metodológica y borrador de este texto); `[AÑADIR USOS REALES DEL HITO 2]`.
