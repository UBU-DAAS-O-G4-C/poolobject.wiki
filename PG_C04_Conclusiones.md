## Conclusiones aplicaciones de identificación de defectos del grupo 4

En el proyecto JFreeChart se identificaron defectos utilizando **InCode** y **PMD**:

| Herramienta | Defectos detectados |
|-------------|---------------------|
| **InCode** | God Class (4), Data Class (2 - falsos positivos), Feature Envy (2), Data Clump (2), Duplicación interna/externa (4), Schizophrenic Class (1) |
| **PMD** | God Class (4),

### 2. Subjetividad de detección (falsos positivos y revisión manual)



### 3. Técnicas aplicadas
- **Detección automatizada:** Uso de InCode para defectos estructurales (God Class, Feature Envy, Data Clump).
- **Detección complementaria:** Uso de PMD para defectos locales y de buenas prácticas (complejidad condicional, parámetros excesivos, imports excesivos, código muerto).
- **Revisión manual:** Para validar o descartar falsos positivos, especialmente en Data Class y God Class.

### 4. Instrumentación (herramientas utilizadas)

| Herramienta | Uso principal | Limitaciones |
|-------------|---------------|--------------|
| **InCode** | God Class, Feature Envy, Data Clump, Schizophrenic Class, Duplicación | Falsos positivos en Data Class (problema con `this.`); versión de evaluación limitada |
| **PMD** | Conditional Complexity, Speculative Generality, Excessive Parameter List, Empty Catch Block, Excessive Imports | Produce muchos avisos de baja relevancia; requiere filtrado manual |



### 5. Fortalezas y debilidades de las herramientas utilizadas

**InCode:**

| Fortalezas | Debilidades |
|------------|-------------|
| Detecta bien defectos estructurales (God Class, Feature Envy, Data Clump, Schizophrenic Class) | Falsos positivos en Data Class (interpreta `this.atributo` como datos externos) |
| Interfaz visual clara (árbol de defectos, severidad, Cumulative Severity) | Versión de evaluación limitada (no permite analizar proyectos completos) |
| Permite navegar directamente al código problemático | No es configurable (reglas fijas) |

**PMD:**

| Fortalezas | Debilidades |
|------------|-------------|
| Gran cantidad de reglas predefinidas (calidad, mantenibilidad, complejidad, estilo) | Produce muchos avisos (más de 500 en JFreeChart) |
| Altamente configurable (se pueden activar/desactivar reglas) | Muchos avisos son de baja relevancia o falsos positivos |
| Se integra fácilmente en IDEs (Eclipse, IntelliJ) | Requiere filtrado manual para identificar defectos relevantes |

## Conclusión de general convergencia

Analizar los datos en común 


Respecto a la herramienta PMD, ¿qué fortalezas y debilidades identificas en su funcionalidad relacionada con la detección de defectos de código?

La principal fortaleza de PMD es la gran cantidad de reglas disponibles para analizar calidad, mantenibilidad, complejidad, estilo y buenas prácticas de programación. Además, permite personalizar las reglas y adaptarlas a las necesidades del proyecto. Como debilidad, produce un elevado número de avisos, muchos de ellos de baja relevancia o potencialmente falsos positivos, por lo que requiere una revisión manual para determinar cuáles representan realmente defectos de código.