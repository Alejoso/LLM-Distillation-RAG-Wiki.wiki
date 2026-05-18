# 3. Protocolo

Se reclutó a un estudiante de ingeniería de sistemas de EAFIT completamente ajeno al proyecto, lo cual se alinea con los perfiles anteriormente propuestos: alguien con formación técnica e interés por el machine learning pero sin conocimiento previo del experimento. Esto garantiza que la evaluación mide la capacidad real de la interfaz para comunicar su contenido sin contexto externo.

Se ejecutaron las cinco tareas correspondientes a cada hipótesis: navegación libre (H1), interacción con el playground para comparar modelos (H2), interpretación del panel de métricas (H3), explicación del propósito del experimento (H4) y evaluación de los elementos visuales (H5). El usuario completó cada una de ellas en el orden establecido.

Las preguntas post-tarea definidas en el protocolo (escalas Likert y preguntas abiertas) se aplicaron. Los hallazgos reportados corresponden directamente a las dimensiones que el protocolo buscaba medir.

# 4. Resultados

**H1: El usuario puede completar los flujos principales de la aplicación sin asistencia externa**

El usuario exploró la aplicación de manera completamente autónoma, recorriendo todas las secciones principales sin solicitar ayuda en ningún momento. No se observaron pausas prolongadas por confusión ni interacciones erráticas; la navegación fue fluida y natural de principio a fin. Al finalizar, el usuario calificó la intuitividad de la navegación con un 5/5 e indicó que en ningún momento sintió que no supiera hacia dónde ir. Con estos resultados, la hipótesis se considera validada: la estructura de navegación de la aplicación permite que un usuario nuevo complete los flujos principales sin asistencia externa.

**H2: El usuario puede comparar el rendimiento de ambos modelos de manera rápida y sin confusión**

La interacción con el playground resultó ágil y sin complicaciones. El usuario accedió a la sección, probó ambos modelos y logró formular una comparación clara sobre cuál tuvo mejor rendimiento, todo dentro del tiempo esperado. No se presentaron momentos de confusión durante el proceso y el usuario calificó la fluidez de la experiencia con un 5/5. La hipótesis queda validada, lo que indica que el diseño del playground facilita efectivamente la comparación entre modelos.

**H3: El usuario puede interpretar correctamente las métricas del panel con solo observarlas**

El usuario identificó las métricas presentes en el panel, pero tuvo dificultades para comprender su significado concreto. Las etiquetas y nombres por sí solos no fueron suficientes para transmitir con claridad qué estaba midiendo cada indicador, lo que generó dudas e interpretaciones imprecisas. La calificación obtenida fue de 3/5, por debajo del umbral de éxito definido. La hipótesis no se valida, y es ideal enriquecer el panel con descripciones más accesibles, tooltips explicativos o ejemplos interpretativos que acompañen cada métrica.

**H4: El usuario comprende el contexto y propósito del experimento a partir de la información presentada en la interfaz**

Este fue el punto más débil de la prueba. Si bien el usuario captó que se trataba de una comparación entre modelos, no logró articular los conceptos centrales del experimento: la destilación de conocimiento, la diferencia entre el modelo student y el modelo teacher, ni el papel del RAG en el proceso de entrenamiento. La calificación fue de 2/5, la más baja de toda la evaluación. La hipótesis no se valida, lo que evidencia la necesidad de reforzar la sección introductoria de la aplicación, haciendo énfasis explícito en qué es la destilación, qué rol cumple cada modelo y cuál es el objetivo final del experimento.

**H5: El usuario percibe que la representación visual facilita la lectura y comprensión de los resultados**

El usuario valoró muy positivamente el aspecto visual de la aplicación. Los colores utilizados le ayudaron a diferenciar los modelos con facilidad, y los tipos de gráficos elegidos le parecieron adecuados para la información presentada. Calificó ambas dimensiones con un 5/5 y no sugirió cambios en el diseño visual. La hipótesis se considera validada: la representación gráfica cumple su función de facilitar la lectura y comprensión de los resultados del experimento.

# 4.1 Evidencias del encuentro

<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/383ab409-16d0-4530-8f3b-0b4a7075f5d6" />
<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/4abbf2c5-13b2-49fc-aa3b-7aea22426a63" />
<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/a014c37f-f845-4949-98df-5ab3e7fcebbc" />

# 5. Manual de Usuario

**1.  Navegación Principal**
Al ingresar a la aplicación, se encuentra un menú de navegación superior que permite cambiar entre las diferentes secciones:

* **Home:** Presentación del proyecto y el contexto sobre la destilación de modelos y el uso de RAG (Retrieval-Augmented Generation).
* **News:** Sección dedicada a actualizaciones sobre los modelos o la plataforma.
* **PlayGround:** El núcleo de la aplicación. Aquí es donde se interactúa directamente con los modelos.
* **Dashboard:** Área donde se visualizan las metodologías, experimentos y detalles técnicos del sistema.

<img width="1440" height="810" alt="Screenshot 2026-05-18 at 9 56 03 AM" src="https://github.com/user-attachments/assets/9e3c5240-0700-4959-b96c-ff40ee7c4316" />

---

**2.  Uso del Playground**

El Playground es la función principal de la aplicación. Aquí se comparan dos modelos de manera simultánea. Se deben seguir estos pasos para realizar una prueba:

* **Paso 1: Ingresar la pregunta**
    En la pestaña Playground se encuentra un cuadro de texto con el título *"Write your question"* en la parte central. 
    Se hace clic en el cuadro de texto y se escribe la consulta o el prompt que se desea evaluar para que ambos modelos respondan (por ejemplo: *"¿Qué artículo de la Constitución habla sobre el derecho al buen nombre?"*).

<img width="1440" height="808" alt="Screenshot 2026-05-18 at 10 36 02 AM" src="https://github.com/user-attachments/assets/d0f40987-7536-4704-83fc-e8018eacb8c5" />

* **Paso 2: Consulta a los modelos**
    Una vez escrita la pregunta, se hace clic en el botón azul central llamado **"🚀 Ask Both Models"**. Tras unos segundos de espera, aparecerán dos recuadros en la parte inferior: **Model A** y **Model B**, cada uno mostrando la respuesta generada por su respectivo modelo.

<img width="1440" height="809" alt="Screenshot 2026-05-18 at 10 38 27 AM" src="https://github.com/user-attachments/assets/576119c0-2d6c-4428-9166-eae9b973e7cd" />

* **Paso 3: Evaluar las respuestas con el Juez LLM**
    Para evitar sesgos y obtener una calificación objetiva, la plataforma cuenta con un evaluador automático. Debajo de las respuestas de los modelos, se hace clic en el botón azul **"⚖️ Judge Both Responses"**. El sistema llamará a un LLM configurado específicamente para actuar como juez, el cual analizará ambas respuestas con base en los criterios establecidos.

---

**3.  Interpretación de Resultados de la Evaluación**

Tras ejecutar el Juez, la interfaz se actualizará para mostrar un panel de métricas detallado para cada modelo.

* **Weighted Score:** Es la calificación global del modelo sobre 5.0. El modelo con el número mayor ha entregado la mejor respuesta general.
* **Métricas Detalladas:**
    * **Accuracy (Precisión):** Muestra qué tan correcta y libre de alucinaciones es la información.
    * **Relevance (Relevancia):** Muestra qué tan bien responde directamente a lo que se le preguntó.
    * **Completeness (Completitud):** Muestra qué tan profunda y exhaustiva es la respuesta.
    * **Clarity (Claridad):** Muestra qué tan fácil de leer y comprender es la redacción.
* **Winner:** En la parte inferior central de la pantalla, aparecerá un indicador verde que declara formalmente cuál de los dos modelos fue el ganador tras evaluar de manera completa ambas respuestas brindadas.

<img width="1440" height="809" alt="Screenshot 2026-05-18 at 10 43 18 AM" src="https://github.com/user-attachments/assets/56abd889-8a90-4753-9236-47c79feebdf3" />
