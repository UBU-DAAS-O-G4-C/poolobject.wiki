En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos dentro de clases- Complejidad innecesaria**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| God Class | Clase | org.jfree.chart.renderer.category.LayeredBarRenderer | líneas 60-400 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/LayeredBarRenderer.java)| NLOC alto, complejidad alta, baja cohesión Cumulative Severity: 22 Contains: 3 Data Clumps, 2 Internal Duplication  | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.category.StatisticalLineAndShapeRenderer | líneas 78-350 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalLineAndShapeRenderer.java)| NLOC alto, VG alto Cumulative Severity: 13 Contains: 1 Data Clumps, 1 Feature Envy, 1 External Duplication | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.category.StackedBarRenderer | líneas 70-300 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StackedBarRenderer.java)| NLOC alto, NOM alto Cumulative Severity: 12 Contains: 1 Data Clumps, 1 External Duplication | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.xy.StackedXYAreaRenderer | líneas 90-350 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/StackedXYAreaRenderer.java)| NLOC alto, LCOM alto Cumulative Severity: 10 Contains: 2 Data Clumps| Detectado con InCode |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Conditional Complexity           |  Método         | org.jfree.chart.ChartFactory.createPieChart(...)            | Línea 358  [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java)          |   Complejidad ciclomática = 19, NPath = 3760                      |     PMD CyclomaticComplexity, NPathComplexity               |
|    Confusing Conditional        |   Método        |    org.jfree.chart.ChartFactory.createPieChart(...)         | Línea 311   [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java)         |    Expresión ternaria compleja                     |           PMD ConfusingTernary         |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Speculative Generality            | Clase           |  org.jfree.chart.ChartFactory           | Línea 85 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java)         |     Clase abstracta sin métodos abstractos                      |   PMD AbstractClassWithoutAbstractMethod               | 
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| Feature Envy | Método | org.jfree.chart.renderer.category.StatisticalLineAndShapeRenderer.drawItem | líneas 120-250 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalLineAndShapeRenderer.java)| CBO alto, uso intensivo de datos externos | Detectado con InCode |
| Feature Envy | Método | org.jfree.chart.renderer.xy.ClusteredXYBarRenderer.drawItem | líneas 150-280 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/ClusteredXYBarRenderer.java)| CBO alto, acceso frecuente a datos de otras clases | Detectado con InCode |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Method Argument Could Be Final          |  Método         |   org.jfree.chart.ChartFactory.createPieChart(...)          |  Líneas aproximadas 141-150.[URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartColor.java)       |    Múltiples parámetros de entrada                     |     PMD: MethodArgumentCouldBeFinal, revisión manual               |
| Primitive Obsession           |  Método         |  org.jfree.chart.ChartColor.createDefaultPaintArray()           |  Líneas 161-188. [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartColor.java)            | Uso extensivo de constantes de colores                         |  PMD: UnnecessaryFullyQualifiedName            |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
