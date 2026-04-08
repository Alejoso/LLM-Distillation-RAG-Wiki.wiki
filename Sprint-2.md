# Sprint 2

## 5. Riesgos

### 5.1 Inventario de Riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Falla del servidor | Interrupción del servicio durante periodos de hasta 10 minutos debido a fallas en el servidor o en la infraestructura de despliegue, afectando la ejecución de procesos críticos (especialmente procesos de destilado). |
| R2 | Abandono de un colaborador clave | Salida de un integrante con conocimiento crítico del sistema durante la fase de desarrollo u operación, generando retrasos de hasta 2 semanas en la entrega o mantenimiento del servicio. |
| R3 | Filtración de información | Acceso no autorizado o fuga de información sensible (modelos, datos o lógica del negocio), generando pérdida de ventaja competitiva o incumplimiento de acuerdos de confidencialidad. |
| R4 | Baja captación de clientes | No alcanzar un mínimo de 10 clientes mensuales durante los primeros 3 meses de operación, afectando la sostenibilidad financiera del proyecto. |
| R5 | Entrada de competencia fuerte | Ingreso al mercado de empresas con mayor capacidad tecnológica o financiera que ofrezcan soluciones similares, reduciendo la participación de mercado en la fase inicial. |
| R6 | Baja generación de leads | Generación inferior a 30 leads mensuales a través de canales digitales, limitando la conversión a clientes y el crecimiento comercial. |
| R7 | Desviación en costos del proyecto | Incremento de más del 10% sobre los costos estimados debido a imprevistos técnicos u operativos, afectando la rentabilidad del negocio. |

---

### 5.2 Matriz de Probabilidad e Impacto

En la siguiente tabla se ubica cada riesgo según su probabilidad estimada de ocurrencia y su impacto potencial sobre el proyecto.

|  | **Despreciable** | **Marginal** | **Moderado** | **Crítico** | **Catastrófico** |
|---|---|---|---|---|---|
| **Seguro** | Mínimo | Moderado | Alto | Extremo | Extremo |
| **Muy Probable** | Mínimo | Bajo | Moderado | Moderado | Extremo |
| **Posible** | Mínimo | Bajo | Moderado | Moderado | Alto |
| **Poco Probable** | Mínimo | Bajo | Bajo | Moderado | Alto |
| **Raro** | Mínimo | Mínimo | Bajo | Moderado | Alto |

**Ubicación de los riesgos:**

| Código | Riesgo | Probabilidad | Impacto | Nivel |
|---|---|---|---|---|
| R1 | Falla del servidor | Posible | Moderado | **Moderado** |
| R2 | Abandono de colaborador clave | Poco Probable | Crítico | **Moderado** |
| R3 | Filtración de información | Raro | Crítico | **Moderado** |
| R4 | Baja captación de clientes | Posible | Crítico | **Moderado** |
| R5 | Entrada de competencia fuerte | Muy Probable | Moderado | **Moderado** |
| R6 | Baja generación de leads | Posible | Marginal | **Bajo** |
| R7 | Desviación en costos del proyecto | Posible | Marginal | **Bajo** |

---

### 5.3 Matriz RACI

**Roles:**
- **PO** – Mateo Ríos Querubín (Product Owner, Provectus)
- **SM** – Alejandro Tirado (Scrum Master / Arquitecto RAG)
- **TL** – Simon Garcia (Tech Lead / Ing. de Entrenamiento)
- **Dev1** – Juan Trujillo (Ingeniero de Datos)
- **Dev2** – Andrés Pérez (Especialista en Evaluación)

| Actividad de gestión de riesgos | PO | SM | TL | Dev1 | Dev2 |
|---|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | C | C |
| 2. Evaluar probabilidad e impacto | I | R | C | C | C |
| 3. Definir estrategias de mitigación | C | A | R | C | C |
| 4. Monitorear riesgos activos por sprint | I | R | C | I | I |
| 5. Escalar riesgos críticos al cliente | A | R | I | I | I |
| 6. Ejecutar plan de mitigación técnico | I | A | R | R | R |
| 7. Reportar estado de riesgos al PO | A | R | I | I | I |
| 8. Actualizar inventario de riesgos | I | A | R | C | C |

---

### 5.4 Estrategias de Mitigación

| Código | Riesgo | Estrategia de Mitigación | Responsable |
|---|---|---|---|
| R1 | Falla del servidor | Configurar reintentos automáticos en los pipelines de entrenamiento y despliegue. Documentar el procedimiento de reanudación desde checkpoint para que cualquier integrante pueda retomarlo sin pérdida de progreso. | TL |
| R2 | Abandono de un colaborador clave | Mantener documentación técnica actualizada en la wiki por rama (RAG, Distillation, Datos, Evaluación). Realizar sesiones de knowledge transfer entre sprints para que al menos dos integrantes conozcan cada componente crítico. | SM |
| R3 | Filtración de información | No versionar credenciales, API keys ni modelos entrenados en el repositorio (controlado vía `.gitignore`). Usar variables de entorno y archivos `.env` locales. Restringir acceso al repositorio solo a integrantes del equipo. | TL |
| R4 | Baja captación de clientes | Validar tempranamente la propuesta de valor con Provectus como cliente ancla antes del Sprint 3. Ajustar el pitch con base en los resultados cuantitativos del experimento (métricas de evaluación del modelo). | PO / SM |
| R5 | Entrada de competencia fuerte | Diferenciarse por el dominio específico (derecho colombiano) y la reproducibilidad del experimento. Documentar el pipeline completo como activo de conocimiento, generando evidencia que sea difícil de replicar rápidamente. | SM / TL |
| R6 | Baja generación de leads | Activar la campaña de Instagram planificada en el presupuesto desde el inicio de la operación. Complementar con participación en comunidades técnicas (LinkedIn, eventos de IA) donde se encuentran los segmentos objetivo. | PO |
| R7 | Desviación en costos del proyecto | Monitorear el consumo de cómputo (Google Colab, Apolo) semanalmente y compararlo con el presupuesto estimado. Activar el rubro de imprevistos (10% = $1.254.650) si se supera el 80% del presupuesto planeado antes de finalizar el sprint. | SM |

# Protocolo Pruebas de Usabilidad

## LLM-Distill-Rag

## Objetivo principal

Evaluar la usabilidad de la aplicación web para garantizar una experiencia eficaz, eficiente y satisfactoria para los usuarios finales.

## Logística de la prueba

Esta prueba de usabilidad tiene como objetivo evaluar la experiencia de usuario de una aplicación web que presenta los resultados de nuestro experimento comparativo. La evaluación se centra en cinco dimensiones clave: la capacidad del usuario para navegar de forma autónoma por la aplicación, comparar el rendimiento de los modelos a través del playground, interpretar correctamente las métricas presentadas, comprender el propósito del experimento a partir de la propia interfaz y valorar si la representación visual facilita la lectura de los resultados. Para ello, se plantean tareas concretas que el usuario debe realizar mientras se observa su comportamiento, seguidas de preguntas post-tarea con escalas Likert y preguntas abiertas que permiten medir tanto la eficacia como la percepción subjetiva de la experiencia.

- Lugar: Universidad EAFIT
- Fecha: 28 de abril del 2026
- Duración: 1 hora
- Personas: 
    - Mateo Querubín (usuario que realiza la prueba)
    - Simon Sloan García Villa (Contextualización al usuario)
    - Alejandro Tirado (Realización de preguntas)
    - Juan Esteban Trujillo (Observación del comportamiento del usuario y toma de notas)
    - Andrés Pérez (Observación del comportamiento del usuario y toma de notas)
- Equipos necesarios: computador

## Flujo de actividades de una sesión

Una vez se tengan definidos los parámetros de la sesión, se procederá con las siguientes actividades:
1. Adecuación de un computador que contenga la aplicación y se pueda ejecutar la prueba.
2. Contextualización del usuario sobre la prueba que se quiere realizar.
3. Ejecución de la sesión (realización de tareas y preguntas).
4. Agradecimiento al usuario por su participación en la investigación.

# Hipótesis, tareas y preguntas

## H1: El usuario puede completar los flujos principales de la aplicación sin asistencia externa.

### Tarea
El usuario debe navegar libremente por la aplicación. Cuando sienta que ya vio todo lo relevante, iniciamos con el resto de la prueba.

### Preguntas
- **Durante (observación):** Registrar si el usuario pide ayuda, se detiene confundido o hace clics erráticos.
- **Post-tarea:** "¿En algún momento no supiste hacia dónde ir o qué hacer?" *(Sí/No + explicar)*
- **Post-tarea:** "¿La navegación te pareció intuitiva?" *(Escala Likert 1-5)*

### Criterios de éxito
- El usuario no solicita ayuda en ningún momento.
- Visita al menos el 80% de las secciones principales.
- Likert promedio ≥ 4/5.

---

## H2: El usuario puede comparar el rendimiento de ambos modelos de manera rápida y sin confusión.

### Tarea
El usuario debe interactuar con el apartado de playground. Luego, explicar brevemente cuál de los dos modelos obtuvo un mejor rendimiento.

### Preguntas
- **Post-tarea:** "¿Hubo algún momento en que la comparación te resultó confusa?" *(Abierta)*
- **Post-tarea:** "¿Sentiste que la interacción con el playground fue fluida?" *(Escala Likert 1-5)*

### Criterios de éxito
- Tiempo para responder ≤ 2 minutos.
- Likert promedio ≥ 4/5.

---

## H3: El usuario puede interpretar correctamente las métricas del panel con solo observarlas.

### Tarea
El usuario debe observar el panel de métricas y explicarnos qué información le está comunicando.

### Preguntas
- **Post-tarea:** "¿Hubo alguna métrica que no entendiste o que te generó duda?" *(Abierta)*
- **Post-tarea:** "¿Las etiquetas y nombres de las métricas fueron suficientes para entenderlas?" *(Escala Likert 1-5)*

### Criterios de éxito
- No confunde el significado de ninguna métrica clave.
- Likert promedio ≥ 4/5.

---

## H4: El usuario comprende el contexto y propósito del experimento a partir de la información presentada en la interfaz.

### Tarea
El usuario debe explicarnos con sus palabras de qué trata este experimento y qué busca lograr.

### Preguntas
- **Post-tarea:** "¿Sentiste que la aplicación te dio suficiente contexto para entender el experimento?" *(Escala Likert 1-5)*
- **Post-tarea:** "¿Qué información adicional te hubiera gustado ver?" *(Abierta)*

### Criterios de éxito
- El usuario menciona correctamente al menos: qué se compara, con qué datos, y con qué fin.
- Likert promedio ≥ 4/5.

---

## H5: El usuario percibe que la representación visual facilita la lectura y comprensión de los resultados.

### Tarea
El usuario debe observar los gráficos y elementos visuales del panel. Luego, indicarnos cuál gráfico le pareció más útil y cuál menos claro.

### Preguntas
- **Post-tarea:** "¿Los colores usados te ayudaron a diferenciar los modelos?" *(Escala Likert 1-5)*
- **Post-tarea:** "¿El tipo de gráfico elegido te parece adecuado para la información mostrada?" *(Escala Likert 1-5)*
- **Post-tarea:** "¿Cambiarías algo del diseño visual? ¿Qué?" *(Abierta)*

### Criterios de éxito
- Likert promedio ≥ 4/5 en ambas preguntas cuantitativas.



