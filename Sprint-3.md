

# 1. Introducción

En el presente documento se presenta el planteamiento de la sección 6: viabilidad del proyecto. Este apartado tiene como objetivo determinar si el proyecto es viable técnica, operativa y financieramente, tomando como base la información desarrollada en los sprints anteriores, especialmente el presupuesto de pre-operación, el presupuesto de operación, los costos variables, los riesgos identificados y los avances técnicos del sistema.

# 2. Viabilidad del Proyecto

## 2.1 Análisis

A partir de la información construida en los sprints anteriores, el proyecto puede considerarse viable desde tres dimensiones principales: técnica, operativa y financiera. Para sustentar esta afirmación, se parte del presupuesto de pre-operación, del presupuesto mensual de operación, de los costos variables por cliente y de una estimación conservadora de ingresos por servicio prestado.

El presupuesto de pre-operación estimado para poner en marcha el proyecto fue de **\$13.801.150**. Este valor corresponde a la inversión inicial necesaria para desarrollar el producto mínimo viable, validar el servicio, cubrir herramientas digitales, registrar la marca, construir una presencia comercial inicial y contemplar un margen de imprevistos.

En cuanto a la operación mensual, se identificaron los siguientes costos fijos:

### 2.1.1 Costos Fijos

| Rubro | Valor mensual |
|---|---:|
| Honorarios equipo base (4 personas - dedicación parcial) | \$4.000.000 |
| Plan Pro Google Colab (4 licencias) | \$168.000 |
| Servidor / Máquina de despliegue | \$45.900 |
| Dominio web | \$65.000 |
| Publicidad base continua | \$300.000 |
| **TOTAL COSTOS FIJOS** | **\$4.578.900** |

### 2.1.2 Costos Variables

| Rubro | Valor por cliente |
|---|---:|
| Transporte para adquisición de cliente (4 trayectos) | \$17.200 |
| Costo de adquisición por cliente (publicidad adicional) | \$10.000 |
| Consumo adicional de cómputo (según uso) | \$5.000 |
| Tiempo operativo por cliente (soporte y ajustes) | \$30.000 |
| **TOTAL VARIABLE POR CLIENTE** | **\$62.200** |

Con base en estos valores, se observa que la estructura de costos del proyecto es relativamente liviana. Los costos variables representan un valor bajo frente al posible ingreso por cliente, lo cual permite que el margen de contribución sea alto una vez se cubren los costos fijos. El rubro más importante corresponde a los honorarios del equipo base, que representan aproximadamente el **87,36%** de los costos fijos mensuales. Por esta razón, uno de los principales factores de viabilidad consiste en que los integrantes del equipo participen inicialmente como socios fundadores, combinando una remuneración controlada con una expectativa de retorno futuro asociada al crecimiento del negocio.

### 2.1.3 Análisis de Retorno

Para evaluar la viabilidad financiera se plantea un escenario base en el que el servicio tenga un ingreso promedio de **\$1.200.000 por cliente atendido**. Este valor se toma como una estimación inicial para un servicio especializado de destilación de modelos, análisis comparativo y acompañamiento técnico para pequeñas y medianas empresas.

El margen de contribución por cliente se calcula como la diferencia entre el ingreso promedio por cliente y el costo variable por cliente.

$$
MC = I - CV
$$

Donde:

- **MC** corresponde al margen de contribución por cliente.
- **I** corresponde al ingreso promedio por cliente.
- **CV** corresponde al costo variable por cliente.

Aplicando los valores estimados:

$$
MC = 1.200.000 - 62.200 = 1.137.800
$$

Por lo tanto, el margen de contribución estimado por cliente es de **\$1.137.800**.

El punto de equilibrio indica cuántos clientes mensuales se necesitan para cubrir los costos fijos de operación.

$$
PE = \frac{CF}{MC}
$$

Donde:

- **PE** corresponde al punto de equilibrio.
- **CF** corresponde a los costos fijos mensuales.
- **MC** corresponde al margen de contribución por cliente.

Aplicando los valores estimados:

$$
PE = \frac{4.578.900}{1.137.800} = 4,02
$$

Esto significa que el proyecto necesita aproximadamente **5 clientes mensuales** para cubrir sus costos operativos. A partir del sexto cliente, el proyecto empieza a generar utilidad operativa mensual.

| Clientes mensuales | Ingresos | Costos totales | Utilidad operativa |
|---:|---:|---:|---:|
| 5 clientes | \$6.000.000 | \$4.889.900 | \$1.110.100 |
| 6 clientes | \$7.200.000 | \$4.952.100 | \$2.247.900 |
| 8 clientes | \$9.600.000 | \$5.076.500 | \$4.523.500 |
| 10 clientes | \$12.000.000 | \$5.200.900 | \$6.799.100 |

Bajo este escenario, si el proyecto logra atender 10 clientes mensuales, generaría una utilidad operativa aproximada de **\$6.799.100 al mes**. Comparando esta utilidad con la inversión inicial de pre-operación, el tiempo estimado de recuperación sería el siguiente:

$$
TR = \frac{I_0}{UOM}
$$

Donde:

- **TR** corresponde al tiempo de recuperación de la inversión.
- **I₀** corresponde a la inversión inicial de pre-operación.
- **UOM** corresponde a la utilidad operativa mensual.

Para un escenario de 10 clientes mensuales:

$$
TR = \frac{13.801.150}{6.799.100} = 2,03
$$

Por lo tanto, en este escenario la inversión inicial podría recuperarse en aproximadamente **2 meses**. Incluso en un escenario más moderado de 6 clientes mensuales, la utilidad operativa sería de aproximadamente **\$2.247.900**, permitiendo recuperar la inversión inicial en cerca de **6 meses**.

### 2.1.4 Escenarios Financieros

Con el fin de evaluar la sensibilidad del proyecto frente al precio promedio cobrado por cliente, se presentan tres escenarios: conservador, base y favorable.

| Escenario | Ingreso por cliente | Margen por cliente | Punto de equilibrio | Utilidad con 10 clientes |
|---|---:|---:|---:|---:|
| Conservador | \$900.000 | \$837.800 | 6 clientes | \$3.799.100 |
| Base | \$1.200.000 | \$1.137.800 | 5 clientes | \$6.799.100 |
| Favorable | \$1.500.000 | \$1.437.800 | 4 clientes | \$9.799.100 |

El análisis muestra que incluso en un escenario conservador, con un ingreso promedio de **\$900.000 por cliente**, el proyecto alcanza su punto de equilibrio con aproximadamente 6 clientes mensuales. Esto indica que el modelo tiene una barrera de sostenibilidad relativamente baja, siempre que se logre una captación comercial mínima y constante.

Desde el punto de vista técnico, la viabilidad también es positiva. Durante los sprints anteriores se avanzó en componentes clave del sistema, incluyendo el procesamiento de datasets, el módulo de RAG, el sistema de evaluación mediante juez automático y el flujo de destilación. Además, se plantearon pruebas automáticas para validar funciones críticas del sistema, lo cual reduce el riesgo de fallos técnicos durante la operación.

Desde el punto de vista operativo, el proyecto no requiere infraestructura física propia ni una inversión elevada en activos fijos. La operación puede ejecutarse principalmente mediante herramientas en la nube, trabajo remoto, servidores de bajo costo y plataformas de cómputo escalables. Esto permite que el negocio crezca de manera progresiva sin asumir grandes compromisos financieros desde el inicio.

No obstante, el principal riesgo financiero se encuentra en el crecimiento de la nómina. A medida que aumente la complejidad de los proyectos y la experiencia del equipo, los honorarios podrían incrementarse. Para mitigar este riesgo, se propone que los integrantes iniciales actúen como socios fundadores, aceptando una remuneración moderada en la etapa temprana y concentrando el retorno económico en las utilidades futuras del negocio.

# 2.2 Conclusión

Se concluye que el proyecto sí es viable desde una perspectiva técnica, operativa y financiera. Técnicamente, el equipo ya cuenta con una base funcional del sistema, pruebas automáticas planteadas y una arquitectura orientada a la comparación entre modelos destilados con y sin RAG. Operativamente, el negocio puede funcionar con una estructura liviana, apoyada en herramientas digitales, trabajo remoto y servicios de cómputo escalables.

Financieramente, el proyecto muestra una relación favorable entre costos fijos, costos variables e ingresos potenciales. Con un ingreso promedio estimado de **\$1.200.000 por cliente**, el punto de equilibrio se alcanza con aproximadamente **5 clientes mensuales**. A partir de ese punto, el negocio empieza a generar utilidad operativa. En un escenario base de 10 clientes mensuales, la utilidad estimada sería de **\$6.799.100**, permitiendo recuperar la inversión inicial de pre-operación en aproximadamente **2 meses**.

Adicionalmente, el enfoque hacia pequeñas y medianas empresas representa una oportunidad importante, ya que muchas soluciones avanzadas de inteligencia artificial suelen estar dirigidas a grandes compañías. Esto deja un espacio atractivo para ofrecer servicios especializados, más accesibles y adaptados a las necesidades de empresas medianas o pequeñas que buscan incorporar inteligencia artificial sin asumir los costos de una solución corporativa de gran escala.

Por lo anterior, el proyecto se considera viable, siempre que se cumplan tres condiciones principales: mantener controlados los costos fijos, validar comercialmente el servicio con clientes reales y sostener una captación mínima de entre 5 y 6 clientes mensuales durante la etapa inicial.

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

## 4.1 Evidencias del encuentro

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


# 6. Documentación del despliegue

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentación del Despliegue: DistillRAG</h1>
<p><strong>Proyecto:</strong> LLM-Distillation-RAG
<strong>Autor:</strong> Alejo
<strong>Universidad:</strong> EAFIT
<strong>Fecha:</strong> Mayo 2026</p>
<hr>
<h2>Resumen</h2>
<p>Aqui se describe el proceso de despliegue de la aplicación <strong>DistillRAG</strong>, una solución de Retrieval-Augmented Generation (RAG) construida sobre un modelo destilado, expuesta públicamente mediante un túnel HTTPS para facilitar su demostración remota durante la presentación académica.</p>
<p>La arquitectura del despliegue consta de tres componentes principales:</p>
<ol>
<li><strong>Contenedor Docker</strong> que ejecuta la interfaz Streamlit y la lógica del pipeline RAG.</li>
<li><strong>Servicio Ollama</strong> corriendo en el host local, que provee la inferencia del modelo de lenguaje.</li>
<li><strong>Cloudflare Tunnel</strong>, que expone la aplicación local a una URL pública con HTTPS.</li>
</ol>
<hr>
<h2>Arquitectura del Despliegue</h2>
<pre><code>┌──────────────────────────────────────────────────────────┐
│                    Audiencia (Internet)                  │
└───────────────────────────┬──────────────────────────────┘
                            │ HTTPS
                            ▼
            ┌───────────────────────────────┐
            │   Cloudflare Tunnel           │
            │   *.trycloudflare.com         │
            └───────────────┬───────────────┘
                            │
                            ▼
            ┌───────────────────────────────┐
            │   PC local (host)             │
            │   localhost:8501              │
            │                               │
            │   ┌─────────────────────┐     │
            │   │ Contenedor Docker   │     │
            │   │ distillrag          │     │
            │   │ Streamlit + RAG     │     │
            │   └──────────┬──────────┘     │
            │              │                │
            │              │ host.docker    │
            │              │ .internal:11434│
            │              ▼                │
            │   ┌─────────────────────┐     │
            │   │ Ollama (host)       │     │
            │   │ 0.0.0.0:11434       │     │
            │   └─────────────────────┘     │
            └───────────────────────────────┘
</code></pre>
<hr>
<h2>Requisitos Previos</h2>
<ul>
<li>Ubuntu / WSL2 con Docker instalado y funcional.</li>
<li>Permisos de superusuario (<code>sudo</code>) para configurar servicios systemd.</li>
<li>Conexión a Internet estable.</li>
<li>Imagen Docker <code>distillrag</code> ya construida para arquitectura <code>linux/amd64</code>.</li>
<li>Archivos del modelo destilado descomprimidos en una ruta accesible.</li>
</ul>
<hr>
<h2>Preparación de Artefactos</h2>
<h3>Descompresión de archivos</h3>
<p>Los artefactos del proyecto se distribuyeron en dos archivos comprimidos:</p>
<pre><code class="language-bash"># Archivo comprimido con gzip
tar -xzvf distillrag.tar.gz

# Archivo solo empaquetado (sin compresión)
tar -xvf modelo.tar
</code></pre>
<p><strong>Notas:</strong></p>
<ul>
<li>La flag <code>-z</code> solo se usa con archivos <code>.tar.gz</code> (compresión gzip).</li>
<li><code>-x</code> extrae, <code>-v</code> muestra el progreso y <code>-f</code> indica el nombre del archivo.</li>
</ul>
<h3>Ubicación del modelo</h3>
<p>El modelo destilado quedó descomprimido en:</p>
<pre><code>/home/alejo/ServidorP2/final_model 2
</code></pre>
<p>Esta ruta es importante porque será montada como volumen dentro del contenedor.</p>
<hr>
<h2>Configuración de Ollama en el Host</h2>
<p>La aplicación dentro del contenedor consume un modelo a través de Ollama, que debe estar corriendo en el host y accesible desde la red de Docker.</p>
<h3>Verificar el estado del servicio</h3>
<pre><code class="language-bash">systemctl status ollama
</code></pre>
<h3>Exponer Ollama a la red de Docker</h3>
<p>Por defecto, Ollama solo escucha en <code>127.0.0.1:11434</code>, lo cual impide que el contenedor lo alcance a través de <code>host.docker.internal</code>. Es necesario reconfigurarlo para escuchar en todas las interfaces.</p>
<pre><code class="language-bash">sudo systemctl edit ollama
</code></pre>
<p>En el editor, agregar:</p>
<pre><code class="language-ini">[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
</code></pre>
<p>Aplicar los cambios:</p>
<pre><code class="language-bash">sudo systemctl daemon-reload
sudo systemctl restart ollama
</code></pre>
<h3>Verificar que escucha correctamente</h3>
<pre><code class="language-bash">ss -tlnp | grep 11434
</code></pre>
<p>Salida esperada:</p>
<pre><code>LISTEN 0  4096  0.0.0.0:11434  0.0.0.0:*
</code></pre>
<h3>Verificar el endpoint</h3>
<pre><code class="language-bash">curl http://localhost:11434/api/tags
</code></pre>
<p>Debe responder con un JSON listando los modelos descargados.</p>
<h3>Modelos necesarios</h3>
<p>Verificar y descargar los modelos requeridos por la aplicación:</p>
<pre><code class="language-bash">ollama list
ollama pull &lt;nombre_del_modelo&gt;
</code></pre>
<hr>
<h2>Ejecución del Contenedor Docker</h2>
<h3>Comando de ejecución</h3>
<pre><code class="language-bash">docker run -p 8501:8501 --memory=4g \
  -v "/home/alejo/ServidorP2/final_model 2:/app/final_model 2" \
  --add-host=host.docker.internal:host-gateway \
  distillrag
</code></pre>
<h3>Explicación de los parámetros</h3>

Parámetro | Función
-- | --
-p 8501:8501 | Mapea el puerto 8501 del contenedor (Streamlit) al puerto 8501 del host.
--memory=4g | Limita el uso de memoria del contenedor a 4 GB.
-v "ruta_host:ruta_contenedor" | Monta el directorio del modelo desde el host dentro del contenedor.
--add-host=host.docker.internal:host-gateway | Permite al contenedor resolver el host mediante el nombre host.docker.internal, necesario para alcanzar Ollama.
distillrag | Nombre de la imagen Docker.


<hr>
<h2>Conclusión</h2>
<p>El despliegue combina contenedorización (Docker), un servicio local de inferencia (Ollama) y un túnel HTTPS gestionado (Cloudflare Tunnel) para lograr una exposición pública rápida, segura y sin costo, adecuada para demostraciones académicas de corta duración. La arquitectura es reproducible en cualquier equipo con Docker y permite separar claramente las responsabilidades de cada componente del sistema.</p></body></html><!--EndFragment-->
</body>
</html>
