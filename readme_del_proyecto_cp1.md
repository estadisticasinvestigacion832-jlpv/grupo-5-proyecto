# Pronóstico de la Carga Procesal y Asistente de Consulta para la Gestión Judicial

**Integrantes del grupo:**
* Andrés Marcelo Yauricasa Céspedes
* Jorge Luis Padilla Vento
* Patricia Padilla Vento

**Curso:** Inteligencia Artificial — Especialización en Ciencia de Datos (UPeU)  
**Etapa:** CP1 — Definición del Proyecto

---

## 1. ¿Cuál es el problema y a quién ayudamos?

* **¿Quién tiene el problema?** Las oficinas de Planeamiento y Presupuesto de las Cortes Superiores de Justicia del Poder Judicial del Perú (y los equipos que gestionan los Programas Presupuestales por Resultados).
* **¿Cómo trabajan hoy?** Actualmente, cuando toca proyectar cuántos expedientes van a ingresar o quedar pendientes en los próximos meses, se suele hacer con hojas de Excel y promedios históricos básicos. Esto trae tres dolores de cabeza en el día a día:
  1. **Los números no cuadran entre niveles:** Si sumas lo que se proyecta por cada juzgado o especialidad, no coincide con el total proyectado para todo el Distrito Judicial.
  2. **No se ven bien los picos ni las caídas del año:** Los promedios simples no captan bien meses atípicos, como febrero por las vacaciones judiciales o los cierres de año.
  3. **Falta contexto para decidir:** Quien toma decisiones presupuestales recibe tablas gigantes llenas de números, pero sin una explicación clara que le ayude a sustentar por qué necesita reforzar un juzgado o pedir más recursos.
* **Evidencia:** En la elaboración real de los boletines estadísticos y reportes de gestión en sedes como Lima, cuadrar manualmente estas cifras entre áreas toma mucho tiempo y deja margen para errores al repartir el presupuesto.
* **¿Qué ganamos con este proyecto?** Tener pronósticos ordenados donde la suma de las partes sí coincida con el total general, acompañados de un asistente al que se le pueda preguntar en español sencillo qué va a pasar con la carga y qué dicen las normas al respecto.

---

## 2. ¿Qué vamos a construir y hasta dónde llegaremos?

* **¿Cómo funcionará en la práctica?**
  1. **Lo que ingresa el usuario:** El gestor entra a una pantalla web sencilla, elige qué quiere ver (por ejemplo: Distrito Judicial de Lima, especialidad Familia, próximos 6 meses) o escribe una pregunta directa como: *"¿Cuánto va a subir la carga pendiente en Familia el próximo trimestre y qué medidas de gestión aplican?"*.
  2. **Lo que hace el sistema por dentro:**
     * Primero, nuestro modelo de series de tiempo calcula cuántos expedientes habrá y ajusta los números para que cuadren tanto por juzgado como a nivel general.
     * Segundo, un asistente inteligente revisa esos resultados y busca en los documentos y directivas del Poder Judicial para redactar una respuesta clara y con sustento.
  3. **Lo que recibe el usuario:** Un gráfico fácil de leer con el historial y la proyección, una tabla ordenada por niveles y un resumen ejecutivo listo para usar en informes.
* **Arquitectura de la parte generativa:** Usaremos un esquema de **Agente con búsqueda en documentos (RAG)**:
  * El agente tendrá acceso directo a las tablas de datos y a los resultados del pronóstico (para que no invente cifras).
  * Consultará una base de documentos con directivas de descarga procesal y lineamientos presupuestales del Poder Judicial.
  * Para redactar las respuestas usaremos modelos abiertos como `Qwen2.5-7B-Instruct` o `Llama-3.1-8B-Instruct` (vía entornos gratuitos como Colab o APIs sin costo).
* **Alcance hasta el final del curso:**
  * **Sí haremos:** Limpiar la base de datos, entrenar y ajustar el modelo de pronóstico con los datos del Poder Judicial, lograr que las proyecciones cuadren por niveles, conectar el asistente con los documentos normativos y montar una aplicación web funcional (en Streamlit o Gradio).
  * **No haremos:** Conectarnos en vivo a los sistemas internos del Poder Judicial (como el SIJ) ni instalar la aplicación en servidores oficiales de la institución.

---

## 3. Artículo científico que respalda nuestro trabajo

* **Título:** *Chronos: Learning the Language of Time Series*
* **Autores:** Abdul Fatir Ansari, Lorenzo Stella, Caner Turkmen, Xiyuan Zhang, Pedro Mercado, Huibin Shen, Oleksandr Shchur, Syama Sundar Rangapuram, Sebastian Pineda Arango, Shubham Kapoor, Jasper Zschiegner, Danielle C. Maddix, Hao Wang, Michael W. Mahoney, Kari Torkkola, Andrew Gordon Wilson, Michael Bohlke-Schneider y Yuyang Wang.
* **Año:** 2024
* **Enlace:** https://arxiv.org/abs/2403.07815
* **¿De qué trata y qué usaremos?** Los autores descubrieron que se pueden usar modelos diseñados originalmente para entender texto (como T5) para predecir series de tiempo, convirtiendo los números en "tokens" o piezas de información. Nosotros tomaremos ese modelo ya preentrenado, lo reentrenaremos (ajuste fino) con la historia de expedientes del Poder Judicial y luego aplicaremos una regla matemática (reconciliación jerárquica) para que la suma de las especialidades cuadre con el total de cada distrito.

---

## 4. Modelos que utilizaremos

* **Modelo de pronóstico:** `amazon/chronos-t5-small` (46 millones de parámetros, ligero y rápido).
* **Origen y licencia:** Publicado por Amazon Science en Hugging Face bajo licencia Apache 2.0 (permite uso académico, modificación y ajuste fino libre).
* **Modelo para el asistente (LLM):** `Qwen/Qwen2.5-7B-Instruct` o `Llama-3.1-8B-Instruct`, apoyados en `BAAI/bge-m3` y `FAISS` para buscar dentro de los documentos normativos.

---

## 5. Nuestros datos (`Data_Carga_Procesal.csv`)

* **Origen:** Registro histórico abierto de la carga procesal del Poder Judicial del Perú.
* **Tamaño y estructura:** Archivo CSV con **554,876 filas** y **9 columnas** (`PERIODO`, `NRO_MES`, `DISTRITO_JUDICIAL`, `ETAPA`, `TIPO_VARIABLE`, `ESPECIALIDAD`, `TIPO_ORGANO`, `TIPO_DE_PROCESO`, `CARGA`).
* **Cobertura:**
  * **Fechas:** Desde enero de 2012 hasta octubre de 2026 (178 meses continuos).
  * **Niveles:** Abarca los **38 Distritos Judiciales** del país (liderados por Lima, Lambayeque y Arequipa), **6 especialidades** (Familia, Penal, Laboral, Civil, Constitucional y Extinción de Dominio), **3 tipos de órgano jurisdiccional**, **2 etapas** (Trámite y Ejecución) y **3 variables** (Ingresos, Pendientes y Resueltos).
  * **Hallazgo inicial de calidad de datos:** Al explorar el archivo identificamos **4,239 series** en total, de las cuales **2,894** tienen movimiento real en `INGRESOS` y `PENDIENTES`. La variable `RESUELTOS` aparece en `0` en todo el archivo, por lo que en el CP2 será filtrada antes del entrenamiento.

---

## 6. Viabilidad técnica del entrenamiento

* **Entorno de ejecución:** Google Colab con GPU NVIDIA T4 (16 GB VRAM).
* **Consumo y tiempos estimados:**
  * El modelo `chronos-t5-small` pesa menos de 200 MB y utiliza alrededor de 4 GB de memoria gráfica durante el entrenamiento, operando con holgura dentro del límite gratuito de Colab.
  * El ajuste fino sobre las 2,894 series activas tomará aproximadamente entre **15 y 30 minutos**.
* **Plan alternativo:** En caso de limitaciones de cuota de GPU, se utilizará `chronos-t5-tiny` (8M parámetros) o un subconjunto con los 10 distritos judiciales de mayor carga (que concentran más del 65% del volumen nacional).

---

## 7. Plan de trabajo, pruebas y reparto de tareas

* **Protocolo sin fuga de datos (Temporal Split):**
  * **Entrenamiento:** Enero 2012 – Diciembre 2024.
  * **Validación:** Enero 2025 – Diciembre 2025.
  * **Prueba (Test):** Enero 2026 – Octubre 2026 (datos aislados que el modelo no verá durante el ajuste).
* **Líneas base de comparación:** Pronóstico estacional ingenuo (*Seasonal Naive*, $y_t = y_{t-12}$) y `Chronos-T5-Small` sin ajuste fino (*Zero-Shot*).
* **Métricas de evaluación:** **WAPE** y **MASE** para el pronóstico (adecuadas para series con ceros intermitentes), y evaluación de fidelidad de citas para el asistente RAG.
* **División de responsabilidades:**

| Integrante | Tarea principal | Responsabilidades en el proyecto |
| :--- | :--- | :--- |
| **Andrés Marcelo Yauricasa Céspedes** | Modelado y ajuste fino | Entrenar el modelo `Chronos` con los datos judiciales y aplicar la reconciliación para que las sumas cuadren entre niveles. |
| **Jorge Luis Padilla Vento** | Datos y pruebas de comparación | Limpiar el CSV, separar los años de entrenamiento y prueba sin fuga de datos, correr los modelos base y medir los errores. |
| **Patricia Padilla Vento** | Asistente inteligente y pantalla web | Reunir las directivas del Poder Judicial, armar el buscador de documentos (RAG), conectar el asistente y diseñar la app web. |