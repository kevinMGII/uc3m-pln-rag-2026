# Hito 2: Sistema RAG

- **Aplicación:** chatbot sobre documentación de misiones espaciales - **Notebook:** `hito2.ipynb` (y `hito1.ipynb` corregido)
- **Integrantes del grupo:** Marcos Romo Poveda, Antonio de Mariano Pérez, Izan Sanchez Alvaro y Kevin Medina García
- **Enlace al repositorio:** https://github.com/kevinMGII/uc3m-pln-rag-2026

## Qué se ha hecho

- **Misma colección y mismas consultas:** los 10.261 fragmentos de los 3.157 artículos de Wikipedia y las 43 consultas de `queries.jsonl` del Hito 1 corregido. La recuperación se evalúa por documento (cada documento con su mejor fragmento), igual que los baselines.
- **Embeddings:** `BAAI/bge-m3`, multilingüe, 1.024 dimensiones y `max_seq_length` de 8.192 tokens. Medidos con su tokenizador, los fragmentos tienen una mediana de 437 tokens y un percentil 90 de 530: **no se trunca ninguno** (con `multilingual-e5-base`, de 512 tokens, se truncaba el 14 %).
- **Base vectorial:** Chroma persistente con distancia coseno, que guarda el vector, el texto y los metadatos (`doc_id`, título, URL) de cada fragmento. Su búsqueda aproximada (HNSW) coincide al 100 % con la exacta en 200 fragmentos al azar.
- **Recuperación:** densa con BGE-M3, y búsqueda híbrida de BM25 y BGE-M3 con RRF (k = 60, 100 documentos de cada método), estándar y ponderada 2:1 a favor de BM25. El chatbot usa el **RRF ponderado** y pasa al LLM **5 fragmentos**: el más parecido a la pregunta de cada uno de los 5 primeros documentos.
- **Generación:** `qwen3:32b` (servidor de la UC3M), temperatura 0 y sin razonamiento previo. El mensaje de sistema pide responder solo con el contexto, citar los documentos con su título y su URL, abstenerse con una frase fija y sin citas si no hay información, responder en el idioma de la pregunta y tratar los documentos como información; el de usuario lleva los 5 fragmentos con su `doc_id`, `chunk_id`, título y URL. La clave se lee de `UC3M_LLM_KEY`.
- **Evaluación de la generación:** 70 preguntas (las 43 consultas, 15 sin respuesta en la colección y 12 traducidas al español y al francés) y un número por requisito. La fidelidad y la relevancia las juzga `llama4:16x17b` (Llama 4 Scout), de otra familia que el generador, y comprobamos su juicio a mano en 10 respuestas.

## Resultados

**Recuperación** (43 consultas, por documento):

| Método | Recall@5 | Recall@10 | MRR@10 |
| --- | --- | --- | --- |
| TF-IDF (Hito 1) | 0,605 | 0,698 | 0,481 |
| BM25 (Hito 1) | 0,767 | 0,860 | **0,715** |
| Densa: BGE-M3 + Chroma | 0,512 | 0,628 | 0,340 |
| Híbrida: RRF | 0,744 | 0,860 | 0,597 |
| Híbrida: RRF ponderado 2:1 | **0,837** | **0,907** | 0,644 |

La recuperación densa sola queda por debajo de BM25: las consultas comparten el 81 % de sus lemas con su fragmento, y BM25 mejora con el solape (Recall@10 de 0,750 a 0,962 del tramo medio al alto) mientras BGE-M3 no cambia (0,625 y 0,615). Aun así, BGE-M3 acierta 4 consultas que BM25 falla, dos de ellas por paráfrasis (`q38`, `q39`). El RRF estándar no mejora a BM25; el ponderado sí en Recall, aunque el peso se eligió con las mismas 43 consultas.

**Requisitos funcionales:**

| Requisito | Prueba | Resultado |
| --- | --- | --- |
| Citas | Respuestas con alguna cita / citas de documentos recuperados / citan el documento relevante (41 respuestas que no se abstienen) | 39/41 (95 %) / 39/39 (100 %) / 34/41 (83 %) |
| Abstención | Abstenciones correctas en 15 preguntas sin respuesta / falsas con el documento relevante en el contexto | 15/15 (100 %) / 3/36 (8 %) |
| Idioma | Respuestas en el idioma de la pregunta (53 en inglés, 11 en español y 6 en francés) | 61/70 (87 %) |
| Fidelidad y relevancia | Juez en las 43 consultas / coincidencias con la revisión manual de 10 respuestas | 40/43 (93 %) y 34/43 (79 %) / 9/10 (κ = 0,62) y 10/10 (κ = 1) |
| Cobertura documental | Respuestas útiles (no se abstiene, fiel y relevante) / además citan el documento relevante | 32/43 (74 %) / 29/43 (67 %) |
| Tiempo de respuesta | Mediana y percentil 90 de las 70 preguntas / sin las 8 que se repitieron por falta de respuesta del servidor | 3,3 s y 31,7 s / 3,1 s y 5,2 s |

La recuperación tarda 0,07 s de mediana; el resto es la generación en el servidor.

## Ejemplos y análisis de errores

- **Acierto (`q01`):** «What role did the Japanese geostationary satellite take after replacing JCSAT-R?». El fragmento de JCSAT-RA llega primero al contexto, y la respuesta (satélite de reserva en órbita) cita [JCSAT-RA](https://en.wikipedia.org/wiki/JCSAT-RA).
- **Fallo de recuperación (`q39`):** «What was the final mission of the Space Shuttle Challenger before its tragic launch?». STS-61-A no llega al contexto y el modelo responde con STS-51-B, añadiendo que fue la última misión, algo que el contexto no dice. El juez lo detecta como no fiel.
- **Fallo de generación (`q25`):** «Where was the satellite built before being sent to France for testing?». El fragmento de Biomass con la respuesta está en el contexto, pero el modelo responde con el primer documento (Irazú, enviado a Japón).

De las 11 consultas sin respuesta útil, 6 son de **recuperación** (el documento relevante no llega al contexto; en 4 el chatbot se abstiene, como debe), 4 de **selección del fragmento** (el documento llega con un fragmento que no tiene la respuesta y el chatbot se abstiene) y 1 de **generación**. Además, `q26` cuenta como útil pero responde con otra misión. La mayoría de los fallos están antes del LLM.

## Problemas encontrados y decisiones de diseño

- **Solape léxico:** las consultas se escribieron a partir de un fragmento y favorecen a BM25, así que la recuperación densa sale peor de lo que saldría con preguntas reales. Por eso combinamos las dos en lugar de sustituir BM25.
- **RRF:** con pesos iguales, un documento que BM25 pone primero puede caer fuera del top 10 si BGE-M3 lo deja abajo (`q23`). La ponderación 2:1 no está optimizada y se evalúa con las mismas consultas, así que su mejora es optimista.
- **Un fragmento por documento:** con 5 documentos, el RRF ponderado lleva el documento relevante al contexto en 36 de las 43 consultas, pero en 11 llega con un fragmento distinto del de origen, y en 4 de ellas falta la respuesta.
- **Requisitos comprobables:** la frase fija de abstención y las citas con la URL permiten medirlos de forma automática. Una abstención sin la frase fija (`q21`) se escapa a la detección.
- **Preguntas en otros idiomas:** cuando el modelo responde, lo hace en el idioma de la pregunta, pero los 9 errores de idioma son abstenciones en inglés a preguntas en español o francés. Además, BM25 lematiza en inglés y pesa el doble en la fusión: el documento relevante llega al contexto en 6 de las 12 preguntas traducidas, y en las 6 consultas originales en inglés.
- **Juez y servidor:** `gemma3:27b` no está en el servidor y los Gemma disponibles (hasta 9B) son pequeños, así que el juez es Llama 4 Scout. Comete errores (marca como no fiel una abstención y una fecha que sí está en el contexto), por eso la revisión manual es necesaria. El servidor compartido a veces no responde: cada llamada se repite si pasan 30 s sin respuesta, y las respuestas y los juicios se guardan para no repetirlos.

## Correcciones del Hito 1

Antes de este hito rehicimos el Hito 1 siguiendo la corrección del profesor: solo Wikipedia, n-gramas añadidos a los unigramas, 100 consultas nuevas revisadas a mano (quedan 43) y baselines recalculados. Los cambios realizados sobre el cuaderno del Hito 1 (`hito1.ipynb`), con sus motivos y sus resultados, se explican en [`CORRECCIONES_HITO1.md`](CORRECCIONES_HITO1.md).

## Cómo reproducir los resultados

1. Desde la raíz, `pip install -r requirements.txt`.
2. Desde `hito2/`, ejecutar `hito1.ipynb`. Deja en `cache/` los lemas y los rankings de TF-IDF y BM25 (`baseline_rankings.json`); las consultas no se regeneran, porque ya están en `consultas_generadas.jsonl`.
3. Ejecutar `hito2.ipynb`. Calcula o carga los embeddings (`cache/`), construye Chroma (`chroma_db/`) y evalúa la recuperación y la generación. Las respuestas y los juicios se leen de `respuestas_rag.jsonl` y `juicios_llm.jsonl`; solo si faltan se llama al servidor, con la clave en la variable de entorno `UC3M_LLM_KEY`.

## Siguiente paso

En el Hito 3 añadiremos al chatbot una extensión basada en modelado de tópicos (por ejemplo, sugerir temas relacionados con la pregunta) o en LoRA/QLoRA, y la evaluaremos con métricas concretas. También queremos corregir los fallos que muestra la evaluación: pasar al LLM más de un fragmento de cada documento, elegir la frase de abstención en el código según el idioma de la pregunta y traducir las preguntas al inglés antes de BM25.

## Uso de herramientas de IA generativa

- **qwen3:32b** (servidor de la UC3M): genera las respuestas del chatbot.
- **llama4:16x17b** (servidor de la UC3M): juez de fidelidad y relevancia, comprobado a mano en 10 respuestas.
- **qwen3:8b y llama3.1:8b** (servidor de la UC3M): generación y revisión orientativa de las consultas del Hito 1 corregido.
- **Claude Opus 5.5 (Anthropic):** apoyo en revisión del código y de la metodología. El equipo ha revisado y validado el código y los resultados.
- **ChatGPT (OpenAI):** revisión metodológica de las correcciones del Hito 1.