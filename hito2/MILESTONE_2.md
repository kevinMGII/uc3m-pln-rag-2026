# Hito 2: Sistema RAG

**Aplicación:** chatbot sobre misiones espaciales · **Notebook:** `hito2.ipynb`

**Integrantes:** Marcos Romo Poveda, Antonio de Mariano Pérez, Izan Sanchez Alvaro y Kevin Medina García. [Repositorio](https://github.com/kevinMGII/uc3m-pln-rag-2026).

## Metodología

- **Colección:** 10.261 fragmentos de 3.157 artículos de Wikipedia y 43 consultas del Hito 1 corregido. Evaluación por documento, tomando su mejor fragmento.
- **Recuperación:** BGE-M3 (`BAAI/bge-m3`, multilingüe, 1.024 dimensiones, máximo de 8.192 tokens; fragmentos con mediana de 437 y P90 de 530 tokens, 0 % truncados) y Chroma persistente con distancia coseno. HNSW recupera los mismos 10 vecinos que la búsqueda exacta en 200 pruebas. Fusión BM25 y BGE-M3 mediante RRF (k = 60, top 100 por método), estándar y ponderado 2:1 a favor de BM25.
- **Generación:** `qwen3:32b` (UC3M, temperatura 0, sin razonamiento previo) recibe el fragmento más similar a la pregunta según BGE-M3 de cada uno de los 5 primeros documentos del RRF ponderado, con sus identificadores (`doc_id`, `chunk_id`), título y URL. Debe responder únicamente con el contexto, citar las fuentes, abstenerse con una frase fija si falta información y respetar el idioma de la pregunta.
- **Evaluación:** 70 preguntas (43 originales, 15 sin respuesta (10 del dominio y 5 externas, con ausencia de nombres clave comprobada automáticamente) y 12 traducciones al español y francés de 6 consultas). `llama4:16x17b` evalúa fidelidad al contexto y relevancia mediante llamadas independientes (temperatura 0); se valida manualmente en 10 respuestas sin ver sus veredictos, combinando casos problemáticos y aleatorios.

## Resultados

**Recuperación** (43 consultas):

| Método | Recall@5 | Recall@10 | MRR@10 |
| --- | ---: | ---: | ---: |
| TF-IDF | 0,605 | 0,698 | 0,481 |
| BM25 | 0,767 | 0,860 | **0,715** |
| BGE-M3 + Chroma | 0,512 | 0,628 | 0,340 |
| RRF estándar | 0,744 | 0,860 | 0,597 |
| RRF ponderado | **0,837** | **0,907** | 0,644 |

BM25 se beneficia del solape léxico medio (81 %): su Recall@10 aumenta de 0,750 a 0,962 entre los tramos medio y alto. BGE-M3 recupera 4 consultas que BM25 falla, incluidas paráfrasis. La ponderación mejora el Recall, aunque se eligió sobre las mismas consultas. El carácter aproximado de HNSW puede introducir pequeñas variaciones en los rankings y las métricas al reconstruir el índice.

**Requisitos funcionales:**

| Requisito | Resultado |
| --- | --- |
| Citas | Alguna: 39/41 (95 %); válidas: 39/39 (100 %); documento relevante: 34/41 (83 %) |
| Abstención | Correctas: 15/15 (100 %); falsas: 3/36 (8 %) automáticamente, 4/36 (11 %) tras revisar `q21` |
| Idioma | 61/70 (87 %); los 9 fallos son abstenciones en inglés |
| Fidelidad y relevancia según el juez | 40/43 (93 %) y 34/43 (79 %) |
| Validación manual del juez | Fidelidad: 9/10 (κ = 0,62); relevancia: 10/10 (κ = 1) |
| Cobertura | Útiles: 32/43 (74 %); útiles con cita relevante: 29/43 (67 %) |
| Tiempo | Mediana/P90: 3,3/31,7 s; sin las 8 respuestas de más de 30 s: 3,1/5,2 s. Recuperación: mediana 0,07 s |

El desacuerdo manual (`q14`) se debe a una fecha que sí aparece en el contexto. En `q15` se consideran respaldadas las fechas y la deriva de DSP-23; se acepta la atribución del objetivo principal como una inferencia, no como un dato explícitamente confirmado. Es un caso límite de fidelidad. La muestra reducida limita la estabilidad de κ.

## Análisis de errores y mejoras

De las 11 consultas sin respuesta útil, 6 fallan en recuperación, 4 en selección del fragmento y 1 en generación. Ejemplos:

- **Acierto (`q01`):** responde "took on the role of an on-orbit spare satellite", identificando correctamente JCSAT-RA y citando su documento.
- **Fallo de recuperación (`q39`):** STS-61-A no llega al contexto y el modelo afirma "The final mission of the Space Shuttle Challenger before its tragic launch was the STS-51-B mission", sin respaldo para dicha afirmación.
- **Fallo de generación (`q25`):** responde "The satellite Irazú was built in Costa Rica before being sent to Japan for further testing", pese a tener el fragmento correcto de Biomass y a que la pregunta habla de Francia. Es fiel según la revisión manual, pero no relevante.

Además, `q26` cuenta como útil aunque responde sobre otra misión. El documento relevante llega al contexto en 36/43 consultas y en 6/12 traducidas, frente a 6/6 originales.

Para el Hito 3 se plantea modelado de tópicos o LoRA/QLoRA con evaluación específica, además de recuperar más fragmentos por documento, traducir las consultas antes de BM25 y elegir la abstención según el idioma.

## Correcciones, reproducción y uso de IA

Correcciones del Hito 1: Wikipedia, n-gramas, revisión de 100 consultas (43 aceptadas) y nuevos baselines; véase [CORRECCIONES_HITO1.md](CORRECCIONES_HITO1.md).

Desde la raíz, ejecutar `pip install -r requirements.txt`. Desde `hito2/`, ejecutar `hito1.ipynb` para generar los rankings de los baselines y después `hito2.ipynb`, que calcula o carga los embeddings, construye o carga el índice Chroma (`chroma_db/`) y ejecuta las evaluaciones. Se reutilizan `respuestas_rag.jsonl` y `juicios_llm.jsonl`; las llamadas pendientes requieren `UC3M_LLM_KEY` (hasta 3 intentos; 30/60 s para generador/juez).


## Uso de herramientas de IA generativa

- **qwen3:32b** (servidor de la UC3M): genera las respuestas del chatbot.
- **llama4:16x17b** (servidor de la UC3M): juez de fidelidad y relevancia, comprobado a mano en 10 respuestas.
- **qwen3:8b y llama3.1:8b** (servidor de la UC3M): generación y revisión orientativa de las consultas del Hito 1 corregido.
- **Claude Opus 5.5 (Anthropic):** apoyo en revisión del código y de la metodología. El equipo ha revisado y validado el código y los resultados.
- **ChatGPT (OpenAI):** revisión metodológica de las correcciones del Hito 1 y del Hito 2.
