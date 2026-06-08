## Conclusiones aplicaciones de identificación de defectos del grupo 4

En el proyecto JFreeChart se identificaron defectos utilizando **InCode** y **PMD**:

| Herramienta | Defectos detectados |
|-------------|---------------------|
| **InCode** | God Class (4), Data Class (2 - falsos positivos), Feature Envy (2), Data Clump (2), Duplicación interna/externa (4), Schizophrenic Class (1) |
| **PMD** | God Class, Data Class, NPath Complexity, Cognitive Complexity, Cyclomatic Complexity, Deeply Nested If, Magic Numbers, Simplify Boolean Return, Excessive Parameter List, High Coupling, Law of Demeter, Loose Coupling Violation, Constructor Calls Overridable Method, Obsolete Date/Time API, Clone Method Rules, Duplicate Literals, Excessive Imports

### 2. Subjetividad de detección (falsos positivos y revisión manual)
Ambas herramientas requieren validación manual. InCode produjo falsos positivos principalmente en Data Class debido a su tratamiento de referencias mediante `this.atributo`, mientras que PMD genera una gran cantidad de avisos que no siempre representan defectos reales. La inspección manual permitió confirmar o descartar estos resultados y seleccionar únicamente las anomalías relevantes.


### 3. Técnicas aplicadas
- **Detección automatizada:** Uso de InCode para defectos estructurales (God Class, Feature Envy, Data Clump).
- **Detección complementaria:** Uso de PMD para defectos locales y de buenas prácticas (complejidad condicional, parámetros excesivos, imports excesivos, código muerto).
- **Revisión manual:** Para validar o descartar falsos positivos, especialmente en Data Class y God Class.

### 4. Instrumentación (herramientas utilizadas)

| Herramienta | Uso principal | Limitaciones |
|-------------|---------------|--------------|
| **InCode** | God Class, Feature Envy, Data Clump, Schizophrenic Class, Duplicación | Falsos positivos en Data Class (problema con `this.`); versión de evaluación limitada |
| **PMD** | Conditional Complexity, NPath Complexity, Cognitive Complexity, Cyclomatic Complexity, Excessive Parameter List, High Coupling, Law of Demeter, Duplicate Literals, Obsolete Date/Time API, Excessive Imports. | Produce muchos avisos de baja relevancia; requiere filtrado manual |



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
|Permite cuantificar complejidad mediante métricas objetivas| No detecta correctamente algunos problemas de diseño arquitectónico

## Conclusión de general convergencia

Existe una clara complementariedad entre InCode y PMD. InCode resulta más eficaz para detectar defectos de diseño orientado a objetos (God Class, Feature Envy, Data Clump o Schizophrenic Class), mientras que PMD destaca en la identificación de problemas locales de código, complejidad y violaciones de buenas prácticas. Ambos generan falsos positivos, por lo que la revisión manual es necesaria para obtener resultados fiables. La combinación de ambas herramientas proporciona una cobertura más completa del análisis de calidad del software.


Respecto a la herramienta PMD, ¿qué fortalezas y debilidades identificas en su funcionalidad relacionada con la detección de defectos de código?

La principal fortaleza de PMD es la gran cantidad de reglas disponibles para analizar calidad, mantenibilidad, complejidad, estilo y buenas prácticas de programación. Además, permite personalizar las reglas y adaptarlas a las necesidades del proyecto. Como debilidad, produce un elevado número de avisos, muchos de ellos de baja relevancia o potencialmente falsos positivos, por lo que requiere una revisión manual para determinar cuáles representan realmente defectos de código.

## Conclusión final del grupo sobre la detección de defectos

Como conclusión general, el análisis realizado sobre JFreeChart muestra que la identificación de defectos de código no puede depender únicamente de una herramienta automática. Tanto InCode como PMD han permitido localizar entidades sospechosas y obtener una primera aproximación objetiva mediante reglas, métricas y avisos, pero en todos los casos ha sido necesaria una revisión manual para confirmar si realmente existía un defecto.

La combinación de herramientas ha sido útil porque cada una aporta un enfoque diferente. InCode resulta más adecuado para detectar defectos estructurales y de diseño orientado a objetos, como God Class, Feature Envy o Data Clump. En cambio, PMD ha permitido localizar problemas más concretos de calidad y mantenibilidad, como alta complejidad, acoplamiento elevado, literales duplicados, bloques catch vacíos, problemas de serialización o incumplimientos de buenas prácticas.

También se ha comprobado que existen falsos positivos, especialmente en defectos como Data Class, donde la herramienta puede interpretar ciertas referencias del código como síntomas de un defecto que realmente no existe. Por este motivo, el grupo considera que las herramientas deben utilizarse como apoyo para guiar el análisis, pero no como sustituto del criterio del desarrollador.

En definitiva, la práctica ha permitido comprobar que la detección de defectos es más fiable cuando se combinan métricas, herramientas automáticas y revisión manual. Esta combinación facilita seleccionar defectos relevantes, descartar avisos poco significativos y justificar mejor las conclusiones sobre la mantenibilidad del proyecto analizado.