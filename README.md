# Proyecto Integrador: RAG y Agente Autónomo para Gestión Académica (ISY0101)
**Integrante:** [Pablo Valdivia]

📌 **Descripción General**
Este repositorio contiene el desarrollo completo para las Evaluaciones Parciales 1, 2 y 3 de la asignatura *Ingeniería de Soluciones con IA*.

*   **EP1:** Construcción de un sistema RAG (Retrieval-Augmented Generation) para consultar normativas académicas.
*   **EP2:** Evolución hacia un Agente Funcional Autónomo que integra el RAG anterior como una herramienta de consulta, sumando herramientas de razonamiento y escritura, junto con sistemas de memoria y planificación.
*   **EP3:** Implementación de métricas de observabilidad, herramientas de trazabilidad (logs), construcción de dashboards y aplicación de protocolos de seguridad y ética en el diseño del agente.

🏗️ **Arquitectura y Orquestación**
*   **Framework:** LangChain (utilizando `create_tool_calling_agent`). Se seleccionó por su capacidad para integrar herramientas modulares mediante el decorador `@tool`.
*   **Modelo LLM:** Google Gemini (`gemini-3.1-flash-lite`).
*   **Integración entre módulos:** 
    *   *Consulta:* El agente se conecta a la base de datos vectorial FAISS (creada en la EP1).
    *   *Razonamiento:* Función lógica que evalúa notas contra prerrequisitos.
    *   *Escritura:* Herramienta para redactar correos formales.
*   **Diagrama de Orquestación:** ![Diagrama](docs/diagrama_ep2.png)

📊 **EP3: Observabilidad, Trazabilidad y Ética**
Para garantizar la sostenibilidad y escalabilidad del agente, se implementó lo siguiente:
*   **Métricas implementadas (IE1, IE2):** Latencia (tiempo de respuesta), Precisión (evaluación de respuestas correctas), Consistencia y Uso de Recursos (consumo de RAM mediante `psutil`).
*   **Trazabilidad y Logs (IE3):** Registro detallado de la ejecución en el archivo `ep3_observabilidad_agente.log` para identificar cuellos de botella y errores.
*   **Dashboard de Monitoreo (IE4):** Visualización gráfica de las métricas (Latencia, Precisión y RAM) generada con Matplotlib.
*   **Seguridad y Ética (IE8):** 
    *   Mitigación de **Prompt Injection** (separación de contextos).
    *   Prevención de **DoS** (límites de iteraciones en el AgentExecutor).
    *   Auditoría de sesgos en la validación de prerrequisitos.

🧠 **Sistema de Memoria y Recuperación de Contexto**
*   **Memoria a Corto Plazo:** `ConversationBufferMemory` para mantener el hilo de la conversación.
*   **Memoria a Largo Plazo:** Archivo de persistencia (`memoria_largo_plazo.txt` en Google Drive) para retomar contexto en futuras sesiones.

⚙️ **Planificación y Toma de Decisiones**
El agente opera bajo un patrón Plan-and-Execute / ReAct:
1.  **Análisis:** Evalúa la consulta.
2.  **Planificación:** Si el usuario pide inscribir un ramo, consulta el reglamento y valida las notas.
3.  **Decisión Adaptativa:** Si la validación arroja "RECHAZADO", el agente cambia su comportamiento y utiliza la herramienta de escritura para generar una solicitud de excepción.

🚀 **Instrucciones para Ejecutar el Sistema**
El proyecto está diseñado para ejecutarse en Google Colab.
1.  Abrir el archivo `notebooks/EP2_Agente_Autonomo.ipynb` o `notebooks/EP3_Observabilidad.ipynb` en Colab.
2.  En la barra lateral izquierda de Colab (🔑), agregar un secreto llamado `GOOGLE_API_KEY` con tu clave.
3.  Ejecutar las celdas en orden. Para la EP3, la celda final generará el dashboard y los logs de observabilidad.

🛠️ **Tecnologías Utilizadas**
*   **Lenguaje:** Python 3.10+
*   **Framework:** LangChain
*   **LLM:** Google Gemini
*   **Base de Datos Vectorial:** FAISS
*   **Observabilidad:** Psutil, Logging, Matplotlib, Pandas
*   **Entorno:** Google Colab

📝 **Declaración de Uso de IA**
Este proyecto utilizó herramientas de IA (Gemini y ChatGPT) como apoyo para la estructuración y depuración de código técnico, y redacción de la documentación. Las conclusiones, justificaciones de diseño y reflexiones personales en el informe escrito fueron redactadas sin apoyo de IA, validando cada uno de los contenidos generados.

📚 **Referencias (Formato APA)**
*   LangChain. (2024). *LangChain Documentation*. https://python.langchain.com/
*   Google. (2025). *Gemini API Documentation*. https://ai.google.dev/gemini-api/docs
*   DuocUC. (2023). *Protocolos de Seguridad y Consideraciones Éticas*. ISY0101.
