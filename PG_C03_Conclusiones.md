# Conclusiones: Intervalos de Medidas y Valores Anómalos

Este informe analiza los resultados obtenidos tras aplicar el proceso de medición para identificar entidades del sistema con medidas anómalas mediante el cálculo de intervalos de valores recomendables (valores umbrales). El análisis se basa en un experimento empírico colaborativo entre los integrantes del Grupo 4.

# Análisis Desglosado por Características y Autores

## Métricas de Paquetes

Estas métricas analizan la estructura y estabilidad de los paquetes a nivel general.

### NA (Número de Atributos)

Todos los participantes (Ricardo, Miguel Ángel, Zeldan y Guillermo) presentan un intervalo de (**0-0**). Este resultado indica que, a nivel de paquete, no se han identificado atributos asociados, por lo que la métrica permanece constante en todos los proyectos analizados.

### NCL (Número de Clases)

Se observa variabilidad; mientras Miguel Ángel (Broadleaf Framework) reporta un intervalo de **1-5**, Zeldan alcanza valores de hasta **11**, sugiriendo distintas estrategias de modularización de componentes.

### NM (Número de Métodos)

Existe una gran dispersión; Broadleaf presenta un rango de **2-36**, reflejando la alta densidad funcional de un framework empresarial frente a proyectos de menor escala.

### TLLOC (Tamaño del Paquete)

Miguel Ángel destaca con un rango de **65.75 - 672**, evidenciando paquetes significativamente más extensos que los de Ricardo (**2-7**).

## Métricas de Clases (Chidamber y Kemerer)

Se evalúa el diseño orientado a objetos y la complejidad de las clases.

### WMC (Complejidad)

Los intervalos varían considerablemente; se establece **15** como el umbral crítico (Q3) para Broadleaf. Cualquier clase que supere este valor se clasifica como entidad anómala.

### RFC y CBO (Acoplamiento)

Los valores se mantienen bajos en todos los casos (**0-4**), indicando un bajo acoplamiento y una interacción controlada entre objetos.

### LCOM5 (Falta de Cohesión)

Los resultados son óptimos (**0-3**), lo que sugiere una alta cohesión interna en las clases analizadas.

### DIT y NOC (Herencia)

Los valores de DIT son bajos en todos los proyectos (**0-3 en el caso más amplio**), reflejando jerarquías poco profundas. Miguel Ángel y Zeldan presentan los valores más restringidos (**0-1**), mientras que Ricardo y Guillermo alcanzan puntualmente profundidades de 2 y 3. El NOC es prácticamente nulo en todos los casos (**0-1**), lo que indica que no hay múltiples clases hijas, favoreciendo la composición sobre la herencia.

## Tamaño por Clases (Lorenz y Kidd)

Análisis del tamaño estructural para detectar posibles *God Objects*.

### NM (Número de Métodos)

Ricardo presenta el intervalo más amplio (**3-18**), seguido de Miguel Ángel (**1-12**), lo que indica que algunas clases concentran gran parte de la funcionalidad.

### NOS (Número de Sentencias)

Ricardo muestra clases más densas (**6-50**) frente a Miguel Ángel (**1-26**), reflejando lógicas internas más extensas.

### TLLOC

Los proyectos con mayor volumen de código son Enonic XP y Broadleaf Framework, con 301.221 y 169.399 líneas de código respectivamente. Estos valores reflejan la gran escala de ambos sistemas y explican que presenten métricas de tamaño superiores a las observadas en proyectos más reducidos como Shopizer (21.209 líneas) o Ecommerce Microservice Backend App (6.780 líneas). En general, se observa una correlación directa entre el volumen de código analizado y los valores obtenidos en las métricas relacionadas con el tamaño estructural del software.

## Métricas de Métodos

Evaluación de la complejidad atómica de la implementación.

### McCC (Complejidad Ciclomática de McCabe)

Tres de los cuatro integrantes (Ricardo, Miguel Ángel y Zeldan) convergen en un intervalo de 1-1, indicando que sus métodos son lineales y carecen de estructuras de control anidadas complejas. Guillermo presenta un intervalo de 1-3, lo que indica que algunos de sus métodos incorporan condicionales básicas, algo habitual en un backend de microservicios con lógica de validación.

### TLLOC

Los métodos mantienen un tamaño reducido en todos los proyectos (**2-9 líneas en total**), lo que facilita enormemente el mantenimiento y la realización de pruebas unitarias.

# Conclusión de Convergencia y Reflexión Estadística

## 1. ¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?

No necesariamente. Existe convergencia en métricas de diseño como **DIT** o **McCC** (valores bajos en todos los proyectos), pero una gran dispersión en métricas de tamaño (**TLLOC**) debido a la escala de los sistemas.

La media ponderada por **NCLOC** aplicada en esta práctica es fundamental para que los proyectos grandes no distorsionen los umbrales de los pequeños, obteniendo valores recomendados más precisos.

## 2. ¿Es posible la evaluación automatizada de un proyecto a través de sus métricas?

Sí, es posible establecer umbrales basados en percentiles (**Q1** y **Q3**) para que herramientas como SourceMeter o RefactorIt identifiquen automáticamente componentes anómalos.

No obstante, el juicio humano sigue siendo necesario para contextualizar el dominio del software analizado.

## 3. ¿Los valores de las métricas pueden depender de los tipos de software?

Totalmente. Un framework empresarial (Broadleaf) requiere mayor acoplamiento controlado y tamaño por su naturaleza de servicio, a diferencia de una aplicación simple o un sistema embebido.

## 4. ¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?

Sí, el proceso influye directamente en el producto final. Sería muy valioso incluir métricas de proceso como:

- Número de commits por desarrollador y frecuencia de commits.
- Número de issues abiertos/cerrados (gestión de tareas).
- Cobertura de tests automatizados y tiempo medio de resolución de bugs.
- Historial de revisiones por archivo o clase para correlacionar con deuda técnica.

# Identificación de Componentes Anómalos

Tras el análisis estadístico, se han detectado las siguientes anomalías basadas en la superación de los umbrales Q3 ponderados:

## Anomalía de Complejidad (WMC > 15)

Detectada en clases de lógica de negocio densa como `OrderServiceImpl`.

## Anomalía de Tamaño de Paquete (TLLOC > 672)

Identificada en el núcleo de Broadleaf, sugiriendo la necesidad de fragmentación para mejorar la mantenibilidad.


# Reflexiones adicionales sobre estadísticos y experiencia

## Sobre la mediana:

A diferencia de la media aritmética, la mediana no se ve afectada por valores extremos. En nuestro estudio, proyectos como Enonic XP (301k líneas) desplazarían la media hacia arriba, mientras que la mediana, junto con Q1 y Q3, ofrece una visión más estable de la tendencia central y la dispersión.

## Sobre la moda:

Al analizar los datos de todos los proyectos del grupo, la moda permite identificar aquellas métricas o intervalos que se repiten con mayor frecuencia entre los distintos componentes medidos. En este caso, la moda es especialmente clara en las métricas con valores bajos y estables.

Por ejemplo, en las métricas de paquetes, el intervalo **NA = 0-0** se repite en todos los proyectos, lo que indica que no se han identificado atributos a nivel de paquete. También en las métricas de métodos aparece una coincidencia muy marcada, ya que Ricardo, Miguel Ángel y Zeldan presentan **McCC = 1-1**. En el caso del proyecto analizado por Guillermo, el intervalo es **McCC = 1-3**, por lo que sigue mostrando una complejidad ciclomática baja, aunque con algún método ligeramente más complejo.

En las métricas de clases también se observan valores repetidos, especialmente en la herencia. La métrica **NOC = 0-0** aparece en la mayoría de los proyectos, lo que indica que las clases no suelen tener clases hijas. Del mismo modo, los valores de **DIT** se mantienen generalmente en rangos bajos, normalmente entre **0 y 1**, aunque existen algunos casos concretos con valores superiores, como en Shopizer o en el proyecto analizado por Guillermo. Esto permite afirmar que los proyectos analizados presentan, en general, jerarquías de herencia poco profundas.

Sin embargo, la moda resulta menos útil en métricas de tamaño como **TLLOC**, **NM** o **NOS**, ya que sus valores varían mucho entre proyectos. Esto se debe a que no todos los sistemas tienen la misma escala: proyectos como Enonic XP o Shopizer presentan un tamaño mucho mayor que otros componentes más reducidos. Por tanto, la moda ayuda a detectar patrones comunes en métricas simples y repetidas, pero no es suficiente para interpretar métricas de tamaño o complejidad estructural, donde son más útiles los cuartiles **Q1** y **Q3**.

## Dificultades encontradas: 
Ricardo tuvo que centrarse en un submódulo (sm-core) por el gran tamaño de Shopizer. Zeldan gestionó un volumen masivo de datos (301k líneas). Miguel Ángel interpretó umbrales en un framework empresarial. Guillermo trabajó con un microservicio de tamaño reducido (6780 líneas), lo que facilitó el análisis pero requirió asegurar que la muestra fuese representativa.

## Propuesta de mejora: 
En futuras ediciones, se recomienda automatizar el cálculo de percentiles (Q1, Q3, mediana) con un script en Python o R para evitar errores manuales y ahorrar tiempo.

# Reflexiones personales por autor

## Ricardo Sevilla Soba (Shopizer - sm-core):

Debido al gran tamaño de Shopizer, me centré exclusivamente en el módulo sm-core (21.209 líneas), que implementa la lógica de negocio central.

Con SourceMeter obtuve cientos de medidas (paquetes, clases y métodos), lo que demuestra que la evaluación automatizada es necesaria en proyectos reales.

Mis intervalos más relevantes:

WMC (complejidad de clase): 4-19 → el Q3=19 supera el umbral crítico de 15, identificando clases densas candidatas a God Class.

TLLOC de clase: 22-96,25 → clases grandes pero con métodos pequeños (McCC=1-1, TLLOC método=2-7), lo que indica buena descomposición.

CBO (acoplamiento): 0-4 → bajo acoplamiento, buena modularización.

DIT: 0-3 → herencia poco profunda, priorizando composición.

La principal dificultad fue seleccionar un módulo representativo para que el análisis fuese viable. Aprendí que los umbrales no son absolutos y dependen del dominio y tamaño del proyecto.

## Miguel Ángel Jódar de la Torre (Broadleaf):

Analizar un ecosistema tan robusto como Broadleaf Framework supuso el reto de enfrentarse a un software de corte puramente empresarial, caracterizado por una altísima densidad funcional. Gestionar un volumen de código de esta envergadura me demostró de forma práctica que, en el escenario laboral real, es materialmente imposible auditar la calidad del diseño o detectar flaquezas estructurales sin el soporte de herramientas automatizadas como SourceMeter, que nos permitan procesar cientos de métricas de manera simultánea.

Mis intervalos más relevantes:

WMC (complejidad de clase): Fijamos el umbral crítico en un Q 
3
​
 =15. Esto me sirvió para aislar de forma quirúrgica componentes críticos de la lógica de negocio, como OrderServiceImpl, que al superar este límite se consolidan como entidades anómalas.

TLLOC de paquete (65.75 - 672): Mis mediciones reflejan los paquetes más extensos de todo el grupo de prácticas. Este gigantismo estructural me permitió identificar picos de más de 672 líneas en el núcleo del framework, evidenciando zonas que necesitan fragmentación urgente para no comprometer su mantenibilidad.

CBO (acoplamiento: 0-4) y LCOM5 (cohesión: 0-3): A pesar de la escala masiva del proyecto, los resultados demuestran un excelente trabajo de arquitectura: las interacciones entre objetos están muy controladas y las clases retienen una alta cohesión interna.

DIT (herencia: 0-1) y McCC (complejidad de método: 1-1): Confirmé que el framework apuesta firmemente por un diseño limpio en el nivel atómico, priorizando la composición sobre la herencia profunda y manteniendo métodos lineales, cortos (3-7 líneas) y fáciles de testear.

Dificultades y aprendizaje:

El mayor desafío fue aprender a interpretar la enorme dispersión en las métricas de tamaño (como saltar de 2 a 36 métodos por paquete) sin asumir directamente que el código era defectuoso, sino entendiendo que responde a las necesidades de un framework comercial. Comprendí que los umbrales no son dogmas universales; de hecho, la decisión de aplicar la media ponderada por NCLOC fue el gran acierto de la práctica, ya que evitó que el gran tamaño de Broadleaf distorsionara los umbrales de los proyectos más acotados de mis compañeros.

## Zeldan Javier Campos (Enonic XP):

Para la realización de esta práctica he analizado el proyecto Enonic XP, una plataforma de gestión de contenidos y experiencia digital desarrollada en Java. El estudio de sus métricas me ha permitido comprender mejor cómo las características internas del código pueden evaluarse de forma objetiva mediante herramientas de análisis estático.

A partir de los resultados obtenidos, he observado que la mayoría de las clases presentan valores moderados en métricas como WMC, RFC y CBO, lo que indica una complejidad y un nivel de dependencia razonables. Asimismo, los valores bajos de DIT y NOC sugieren que el proyecto no hace un uso excesivo de jerarquías de herencia complejas, favoreciendo la mantenibilidad y la comprensión del código.

Considero que las métricas software constituyen una herramienta útil para apoyar la evaluación de la calidad del código y detectar posibles elementos susceptibles de mejora. Sin embargo, sus resultados deben complementarse con el análisis del contexto y de la arquitectura del sistema para obtener conclusiones realmente significativas.

### Guillermo Fernández Golpe — Ecommerce Microservice Backend App

Para la realización de esta práctica he seleccionado el proyecto **Ecommerce Microservice Backend App**, un backend de comercio electrónico desarrollado en Java con Spring Boot y organizado mediante una arquitectura de microservicios. El proyecto encaja con la temática general del grupo, ya que también pertenece al ámbito del comercio electrónico, al igual que otros sistemas analizados como Shopizer o Broadleaf.

El sistema está formado por distintos módulos funcionales, entre los que destacan `user-service`, `product-service`, `favourite-service`, `order-service`, `shipping-service` y `payment-service`. Cada uno de estos servicios se encarga de una parte concreta del dominio de la aplicación, como la gestión de usuarios, productos, favoritos, pedidos, envíos o pagos. Esta separación permite analizar el sistema de forma modular y facilita la identificación de métricas por paquetes, clases y métodos.

A partir de los resultados obtenidos, se observa que el proyecto presenta valores intermedios en comparación con los demás proyectos del grupo. No alcanza el tamaño de sistemas grandes como Enonic XP, pero sí resulta más representativo que una aplicación pequeña, ya que contiene varios módulos y una estructura realista basada en servicios. El TLLOC total obtenido para el análisis ha sido de 6780 líneas, lo que permite obtener intervalos más útiles para la comparación estadística.

En las métricas de paquetes se aprecia que los módulos tienen un tamaño moderado, con un intervalo TLLOC de 42-385. Esto indica que los paquetes no son excesivamente pequeños, pero tampoco llegan a concentrar cantidades extremas de código. En cuanto a las métricas de clases, el intervalo WMC de 2-13 muestra una complejidad controlada, sin superar el umbral crítico de 15 utilizado como referencia en el análisis del grupo. El acoplamiento CBO se mantiene entre 0 y 5, lo que refleja dependencias razonables entre clases.

Las métricas de herencia también muestran valores bajos, con DIT entre 0 y 2 y NOC entre 0 y 1. Esto indica que el proyecto no depende de jerarquías de herencia profundas, sino que utiliza una estructura más plana y basada en componentes, algo habitual en aplicaciones Spring Boot. En las métricas de métodos, la complejidad ciclomática McCC se sitúa entre 1 y 3, por lo que la mayoría de los métodos son sencillos y no presentan estructuras de control excesivamente complejas.

Como reflexión personal, considero que este proyecto resulta adecuado para la práctica porque tiene un tamaño suficiente para obtener métricas representativas, pero no es tan grande como para dificultar el análisis. Además, al estar dividido en microservicios, permite observar cómo una arquitectura modular puede ayudar a mantener valores razonables de tamaño, complejidad y acoplamiento. La principal conclusión es que las métricas estáticas son útiles para detectar posibles anomalías, pero deben interpretarse siempre teniendo en cuenta el tipo de sistema, su arquitectura y su finalidad.