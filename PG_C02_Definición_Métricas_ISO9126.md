| Nombre medida 1      | Lenguajes de programación                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------- |
| Propósito            | Determinar la compatibilidad de la herramienta con los lenguajes utilizados en el proyecto. |
| Método de aplicación | Revisión de la documentación oficial y pruebas con código de diferentes lenguajes.          |
| Medición fórmula     | X = A, A = Número de lenguajes soportados                                                   |
| Interpretación       | X ≥ 0 Cuanto mayor sea el valor de X, mayor compatibilidad                                  |
| Tipo escala          | Absoluta                                                                                    |
| Tipo medida          | X = count, A = count                                                                        |
| Fuente de medición   | Documentación del proveedor.                                                                |



| Nombre medida 2      | Herramienta accesible desde la nube                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| Propósito            | Evaluar la flexibilidad de uso en entornos locales y en la nube.                                          |
| Método de aplicación | Análisis de la documentación del proveedor.                                                               |
| Medición fórmula     | X = 0 (solo cloud) X = 1 (independiente o híbrido)                                                        |
| Interpretación       | Las herramientas independientes ofrecen mayor control, mientras que las cloud facilitan la escalabilidad. |
| Tipo escala          | Binaria                                                                                                   |
| Tipo medida          | X = 0 o 1                                                                                                 |
| Fuente de medición   | Documentación del proveedor.                                                                              |



| Nombre medida 3      | Exportación de resultados                                                  |
| -------------------- | -------------------------------------------------------------------------- |
| Propósito            | Conocer el número de formatos a los que se pueden exportar los resultados. |
| Método de aplicación | Determinar el número de formatos a los que exporta la herramienta          |
| Medición fórmula     | NumFor = Numero de Formatos de exportación soportados For = Formatos       |
| Interpretación       | 0 <= NumFor (Cuanto más Alto NumFor Mejor)                                 |
| Tipo escala          | Absoluta                                                                   |
| Tipo medida          | Count                                                                      |
| Fuente de medición   | Documentación del proveedor.                                               |


| Nombre medida 4      | Número de métricas de código que calcula                                     |
| -------------------- | ---------------------------------------------------------------------------- |
| Propósito            | Medir cuántas métricas de calidad de código son evaluadas por la herramienta |
| Método de aplicación | Contar el número de métricas evaluadas por la herramienta.                   |
| Medición fórmula     | X = A , A = Número total de métricas de código evaluadas.                    |
| Interpretación       | 0 <= X. Cuanto mayor sea X, mayor capacidad de análisis del código.          |
| Tipo escala          | Absoluta                                                                     |
| Tipo medida          | Count                                                                        |
| Fuente de medición   | Documentación del proveedor                                                  |

| Nombre medida 5     | 	Número de caracteristicas ISO/IEC 25000					  |
|----------------------|--------------------------|
| Propósito            |Medir en qué grado la herramienta evalúa características de calidad del software recogidas en el modelo ISO/IEC 25000/SQuaRE, como mantenibilidad, fiabilidad, seguridad, eficiencia, compatibilidad, portabilidad, usabilidad o adecuación funcional.                          |
| Método de aplicación |Identificar y contar las características de calidad que son evaluadas explícitamente por la herramienta a partir de su documentación oficial, sus métricas de análisis y las funcionalidades disponibles en la plataforma.                          |
| Medición fórmula     |X = A, donde A = número de características ISO/IEC 25000 cubiertas por la herramienta.                          |
| Interpretación       | X ≥ 0. Cuanto mayor sea el valor de X, mayor será la cobertura de criterios de calidad del software ofrecida por la herramienta.                         |
| Tipo escala          |  Absoluta                        |
| Tipo medida          |  Count                        |
| Fuente de medición   |  Documentación oficial de la herramienta y especificación ISO/IEC 25000/SQuaRE.                        |

| Nombre medida 6     | Configuración de reglas/issues/heurísticas de calidad					  |
|----------------------|--------------------------|
| Propósito            | Evaluar si la herramienta permite adaptar el análisis de calidad a las necesidades concretas del proyecto mediante la configuración de reglas, issues, perfiles o heurísticas de calidad.                         |
| Método de aplicación | Revisar en la documentación y en la propia herramienta si es posible activar, desactivar, modificar o crear reglas de análisis, configurar perfiles de calidad, excluir ficheros o definir criterios personalizados de revisión.                         |
| Medición fórmula     |X = 0 si la herramienta no permite configuración de reglas, issues o heurísticas.
X = 1 si la herramienta permite configurar reglas, issues, perfiles o heurísticas de calidad.                          |
| Interpretación       |  X = 0 indica ausencia de personalización.
X = 1 indica que la herramienta puede adaptarse a las necesidades del proyecto o del equipo de desarrollo.                        |
| Tipo escala          |   Binaria                       |
| Tipo medida          |   X ∈ {0,1}                       |
| Fuente de medición   |   Documentación oficial de la herramienta y análisis de sus opciones de configuración.                       |

| Nombre medida 7      | 	Apertura y coste de la licencia de uso					  |
|----------------------|--------------------------|
| Propósito            |       Caracterizar el modelo de explotación (Open Source, Propietario, Freemium) para evaluar costes y restricciones legales.                   |
| Método de aplicación |         Análisis de los términos de servicio y página de precios de la aplicación.                 |
| Medición fórmula     |            Clasificación categórica según el modelo (Ej: 1: GPL/MIT, 2: Propietaria/Pago, 3: Freemium/SaaS limitado)              |
| Interpretación       |     Depende del presupuesto del proyecto. Generalmente se prefiere Open Source (1) para entornos académicos o Freemium para pruebas rápidas                     |
| Tipo escala          |       Nominal.                    |
| Tipo medida          |       Directa (por categorización)                   |
| Fuente de medición   |            Sección de "Pricing" o "Legal/License" en el sitio web de la herramienta              |


| Nombre medida 8      | 	Grado de integración con ecosistemas de repositorios.					  |
|----------------------|--------------------------|
| Propósito            | Determinar la compatibilidad de la herramienta con las plataformas de gestión de proyectos del equipo (GitHub, GitLab, Bitbucket).           |
| Método de aplicación | Inspección de la documentación técnica y de la interfaz de configuración de la herramienta.                         |
| Medición fórmula     |     X=Número de plataformas integradas soportadas.                     |
| Interpretación       |        Mayor es mejor. 0≤X. Se considera óptimo si X≥3 (soporta las tres principales).|
| Tipo escala          |        Ordinal o de Razón.                  |
| Tipo medida          |      Directa (basada en recuento de funcionalidades)                    |
| Fuente de medición   |        Documentación oficial de la herramienta o Marketplace de GitHub                  |




Nombre medida 9 | Número de indicadores gráficos
|----------------------|--------------------------|
| Propósito | Evaluar la capacidad de la herramienta para representar visualmente la información obtenida durante el análisis de calidad software. |
| Método de aplicación | Contar el número de indicadores gráficos diferentes proporcionados por la herramienta (gráficas, dashboards, diagramas, tendencias, etc.). |
| Medición fórmula | NumGraf = Número de indicadores gráficos disponibles |
| Interpretación | 0 <= NumGraf. Cuanto mayor sea NumGraf, mayor facilidad para interpretar visualmente los resultados obtenidos. |
| Tipo escala | Absoluta |
| Tipo medida | Count |
| Fuente de medición | Documentación oficial del proveedor y análisis de la interfaz de usuario. |


| Nombre medida 10     | 	Análisis de deuda técnica					  |
|----------------------|--------------------------|
| Propósito            | Identificar si la herramienta cuantifica el esfuerzo (tiempo o coste) necesario para corregir el código mal diseñado o con defectos.                |
| Método de aplicación | Inspección técnica de la funcionalidad de la herramienta para detectar si ofrece un valor de "Technical Debt" o "Remediation Effort".                |
| Medición fórmula     | X=1 si la herramienta calcula y muestra la deuda técnica; X=0 si no dispone de esta funcionalidad.                          |
| Interpretación       | El valor 1 es deseable, ya que permite una mejor gestión de la mantenibilidad del software a largo plazo.                          |
| Tipo escala          | Nominal (Dicotómica: Sí/No).                          |
| Tipo medida          | Directa                         |
| Fuente de medición   | Interfaz de usuario de la herramienta o documentación técnica sobre métricas de mantenibilidad.                          |

| Nombre medida 11     | Gestión de revisiones manuales y falsos positivos						  |
|----------------------|--------------------------|
| Propósito            | Evaluar la capacidad de la herramienta para gestionar manualmente los resultados del análisis, permitiendo revisar incidencias, aceptar excepciones o marcar determinados hallazgos como falsos positivos.                         |
| Método de aplicación |  Comprobar si la herramienta permite revisar issues detectados, añadir comentarios o justificaciones, ignorar incidencias, aceptar riesgos o clasificar resultados como falsos positivos desde la interfaz o mediante configuración.                        |
| Medición fórmula     | X = 0 si la herramienta no permite gestionar revisiones manuales ni falsos positivos.
X = 1 si la herramienta permite gestionar revisiones manuales, ignorar incidencias justificadas o marcar falsos positivos.                         |
| Interpretación       | X = 0 indica que todos los resultados detectados se tratan como válidos sin posibilidad clara de revisión manual.
X = 1 indica que la herramienta permite una gestión más realista de los resultados, diferenciando problemas reales de falsos positivos o excepciones justificadas.                         |
| Tipo escala          |Binaria                          |
| Tipo medida          |   X ∈ {0,1}                       |
| Fuente de medición   |   Documentación oficial de la herramienta y revisión de las funcionalidades de gestión de incidencias.                       |