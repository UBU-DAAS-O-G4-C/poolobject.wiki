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
| Alta dependencia | Paquete | org.jfree.chart | Múltiples clases [URL Github](https://github.com/jfree/jfreechart/tree/master/src/main/java/org/jfree/chart) | Exceso de imports (Ej: `JFreeChart` con 57, `ChartFactory` con 33) | Detectado por PMD (`ExcessiveImports`) indicando alto nivel de acoplamiento del paquete principal |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| Data Class | Clase | org.jfree.chart.renderer.xy.GradientXYBarPainter | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/GradientXYBarPainter.java) | NOA alto, baja lógica propia | Detectado con InCode; clase centrada principalmente en datos y comportamiento simple |
| Data Class | Clase | org.jfree.chart.renderer.category.GradientBarPainter | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/GradientBarPainter.java) | NOA alto, baja complejidad funcional | Detectado con InCode; predominan atributos y comportamiento poco complejo |
| Data Class | Clase | org.jfree.chart.annotations.CategoryPointerAnnotation | Línea 80 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/annotations/CategoryPointerAnnotation.java) | WOC=20.0%, NOPA=5, NOAM=16, WMC=35 | PMD: Se sospecha que es una Data Class con getters/setters y comportamiento funcional pobre |
| Data Class | Clase | org.jfree.chart.axis.AxisCollection | Línea 49 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/AxisCollection.java) | WOC=20.0%, NOPA=0, NOAM=4, WMC=10 | PMD: Se sospecha que es una Data Class |
| Data Class | Clase | org.jfree.chart.annotations.TextAnnotation | Línea 60 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/annotations/TextAnnotation.java) | WOC=14.286%, NOPA=5, NOAM=12, WMC=25 | PMD: Comportamiento principalmente limitado a almacenar y proveer atributos |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos dentro de clases- Complejidad innecesaria**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| God Class | Clase | org.jfree.chart.renderer.category.LayeredBarRenderer | líneas 60-400 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/LayeredBarRenderer.java)| NLOC alto, complejidad alta, baja cohesión | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.category.StatisticalLineAndShapeRenderer | líneas 78-350 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalLineAndShapeRenderer.java)| NLOC alto, VG alto | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.category.StackedBarRenderer | líneas 70-300 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StackedBarRenderer.java)| NLOC alto, NOM alto | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.xy.StackedXYAreaRenderer | líneas 90-350 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/StackedXYAreaRenderer.java)| NLOC alto, LCOM alto | Detectado con InCode |
| God Class | Clase | org.jfree.chart.JFreeChart | líneas 120-160 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/JFreeChart.java#L120-L160) | WMC=162, ATFD=72, TCC=10.8% | PMD: posible God Class por alta complejidad y acoplamiento |
| God Class | Clase | org.jfree.chart.StandardChartTheme | líneas 90-110 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/StandardChartTheme.java#L90-L110) | WMC=201, ATFD=116, TCC=13.8% | PMD: posible God Class por exceso de métodos y atributos |
| God Class | Clase | org.jfree.chart.plot.CategoryPlot | líneas 110-130 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/plot/CategoryPlot.java#L110-L130) | WMC=586, ATFD=156, TCC=3.3% | PMD: God Class con complejidad extremadamente alta |
| God Class | Clase | org.jfree.chart.plot.XYPlot | líneas 100-120 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/plot/XYPlot.java#L100-L120) | WMC=681, ATFD=195, TCC=3.3% | PMD: la clase más compleja del proyecto |
| God Class / Alta Complejidad | Clase | org.jfree.chart.ChartFactory | Línea 85 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | WMC=137, Public Count=50 | PMD: ExcessivePublicCount y Cyclomatic Complexity de 137 |
| God Class | Clase | org.jfree.chart.axis.Axis | Línea 90 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/Axis.java) | WMC=164, ATFD=125, TCC=5.1% | PMD: Demasiados métodos y variables de instancia |
| God Class | Clase | org.jfree.chart.axis.CategoryAxis | Línea 79 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/CategoryAxis.java) | WMC=146, ATFD=91, TCC=6.5% | PMD: Complejidad alta y múltiples responsabilidades |
| God Class | Clase | org.jfree.chart.axis.DateAxis | Línea 91 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/DateAxis.java) | WMC=161, ATFD=122, TCC=8.1% | PMD: Posible God Class por exceso de lógica |
| God Class | Clase | org.jfree.chart.axis.LogarithmicAxis | Línea 57 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/LogarithmicAxis.java) | WMC=151, ATFD=27, TCC=16.2% | PMD: Demasiadas responsabilidades acumuladas |
| High Coupling (CBO) | Clase | org.jfree.chart.ChartFactory | Línea 85 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | CBO = 59 (umbral 20) | PMD: "A value of 59 may denote a high amount of coupling" |
| High Coupling (CBO) | Clase | org.jfree.chart.JFreeChart | Línea 129 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/JFreeChart.java) | CBO = 41 (umbral 20) | PMD: "A value of 41 may denote a high amount of coupling" |
|            |           |             |          |                         |                    |

					

**Defectos dentro de clases -  Duplicación**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| Internal Duplication | Clase | org.jfree.chart.renderer.xy.XYLineAndShapeRenderer | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/XYLineAndShapeRenderer.java) | Bloques de código similares | Detectado con InCode como duplicación interna |
| External Duplication | Clase | org.jfree.chart.renderer.category.StatisticalBarRenderer | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalBarRenderer.java) | Similitud con otras clases del paquete renderer | Detectado con InCode como duplicación externa |
| External Duplication | Clase | org.jfree.chart.renderer.category.LineAndShapeRenderer| [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/LineAndShapeRenderer.java) | Similitud con otras clases del paquete renderer | Detectado con InCode como duplicación externa |
| External Duplication | Clase | org.jfree.chart.renderer.category.GradientBarPainter| [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/GradientBarPainter.java) | Similitud con otras clases del paquete renderer | Detectado con InCode como duplicación externa |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Deeply Nested If | Clase | org.jfree.chart.axis.LogarithmicAxis | Líneas 484, 510, 542 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/LogarithmicAxis.java) | Nivel de anidamiento | PMD: Sentencias "If" muy profundas que dificultan la mantenibilidad |
| Deeply Nested If | Clase | org.jfree.chart.axis.CyclicNumberAxis | Línea 606 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/CyclicNumberAxis.java) | Nivel de anidamiento | PMD: Sentencias de condición altamente anidadas |
| Deeply Nested If | Clase | org.jfree.chart.axis.DateAxis | Líneas 1507, 1622 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/DateAxis.java) | Nivel de anidamiento | PMD: `AvoidDeeplyNestedIfStmts` |
| Deeply Nested If | Clase | org.jfree.chart.axis.ExtendedCategoryAxis | Línea 173 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/ExtendedCategoryAxis.java) | Nivel de anidamiento | PMD: Alta profundidad de if anidados |
| Magic Numbers in If | Clase | org.jfree.chart.JFreeChart | Líneas 1200, 1204 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/JFreeChart.java) | Literal | PMD: Uso del literal numérico "0.0" dentro de los if |
| Simplify Boolean Return | Método | org.jfree.chart.annotations.XYBoxAnnotation | Línea 307 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/annotations/XYBoxAnnotation.java) | N/A | PMD: Bloques if-else que pueden simplificarse a retornos directos |
| Duplicate Literals | Clase | org.jfree.chart.ChartFactory | Línea 310 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | String "red" aparece 4 veces | PMD: "The String literal 'red' appears 4 times in this file" |
| Duplicate Literals | Clase | org.jfree.chart.StandardChartTheme | Línea 443 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/StandardChartTheme.java) | String "paint" aparece 20 veces | PMD: "The String literal 'paint' appears 20 times in this file" |
| Conditional Complexity | Método | org.jfree.chart.ChartFactory.createPieChart(...) | Línea 358 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | Complejidad ciclomática = 19, NPath = 3760 | PMD CyclomaticComplexity, NPathComplexity |
| Conditional Complexity | Método | org.jfree.chart.ChartFactory.createPieChart(...) | Línea 311 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | Expresión ternaria compleja | PMD ConfusingTernary |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


### Defectos dentro de clases - Calidad/Mantenibilidad

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| Empty Catch Block | Clase | org.jfree.chart.ChartUtils | Línea 88. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartUtils.java | Código vacío | PMD: "Avoid empty catch blocks" |
| Speculative Generality | Clase | org.jfree.chart.ChartFactory | Línea 85 https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartUtils.java | Clase abstracta sin métodos abstractos | PMD AbstractClassWithoutAbstractMethod |



**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Data Clump | Método|org.jfree.chart.renderer.category.GanttRenderer.drawTask|Líneas 377 - 506 [GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/GanttRenderer.java)| NP = 9 (Número de parámetros).VG ≈ 17 NLOC ≈ 110 |Se confirma el diagnóstico de inCode: los parámetros plot, domainAxis, rangeAxis, dataset, row y column se pasan juntos sistemáticamente, lo que indica una falta de abstracción de "Contexto de Dibujo"|
|Data Clump | Método| org.jfree.chart.renderer.xy.SamplingXYLineRenderer.startSeriesPass|Líneas 159 - 166 [GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/SamplingXYLineRenderer.java)| NP = 6 (Número de parámetros) |Se confirma el diagnóstico de inCode: con los parámetros dataset, series, firstItem, lastItem, pass, passCount|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Constructor Calls Overridable Method | Método | org.jfree.chart.axis.LogarithmicAxis.setupNumberFmtObj | Línea 100 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/LogarithmicAxis.java) | N/A | PMD: Llamar a métodos sobreescribibles desde constructores puede causar problemas |
| Constructor Calls Overridable Method | Método | org.jfree.chart.axis.DateAxis.setRange | Línea 280 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/DateAxis.java) | N/A | PMD: El objeto llama en su creación a métodos que pueden ser sobrescritos |
| Constructor Calls Overridable Method | Método | org.jfree.chart.axis.CyclicNumberAxis.setFixedAutoRange | Línea 185 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/CyclicNumberAxis.java) | N/A | PMD: Problema clásico de fragilidad estructural con superclases |
|            |           |             |          |                         |                    |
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
|   Schizophrenic Class         |      Clase     |      org.jfree.chart.axis.NumberAxis       |  Líneas 1 - 855 [GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/NumberAxis.java)      |TCC (Tight Class Cohesion) < 0.2: Cohesión extremadamente baja. WMC (Weighted Method Count) > 100: Elevada complejidad acumulada. ATFD (Access to Foreign Data) = Alto: Manipula datos de Plot, Range, AxisState, etc. | inCode confirma que la interfaz pública es excesiva y fragmentada. La clase sufre una crisis de identidad al gestionar simultáneamente: 1) Cálculo de rangos, 2) Formateo de etiquetas, 3) Lógica de renderizado de marcas (ticks) y 4) Notificación de eventos. Viola el Principio de Responsabilidad Única (SRP).          |
| Law of Demeter | Clase | org.jfree.chart.ChartFactory | Línea 598 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | Acceso a campo HORIZONTAL | PMD: "Access to field HORIZONTAL on foreign value" |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Loose Coupling Violation | Clase | org.jfree.chart.JFreeChart | Líneas 169, 389, 402 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/JFreeChart.java) | N/A | PMD: Evitar utilizar implementaciones concretas como `RenderingHints`. Se deben usar interfaces |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Obsolete Date/Time API | Clase | org.jfree.chart.axis.DateAxis | Línea 104 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/DateAxis.java) | N/A | PMD: El uso de APIs antiguas (`java.util.Date`) es inseguro. Deben reemplazarse con `java.time` |
| Obsolete Date/Time API | Clase | org.jfree.chart.axis.DateTickUnit | Líneas 172-233 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/DateTickUnit.java) | N/A | PMD: Sustituir `java.util.Date` y `java.util.Calendar` por `java.time` |
| Clone Method Rules | Clase | org.jfree.chart.ChartRenderingInfo | Línea 215 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartRenderingInfo.java) | N/A | PMD: `CloneMethodReturnTypeMustMatchClassName`. Rompe contratos esperados |
| Missing SerialVersionUID | Clase | org.jfree.chart.StandardChartTheme | Línea 100 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/StandardChartTheme.java) | Serializable sin UID | PMD: "Classes implementing Serializable should set a serialVersionUID" |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

### Defectos añadidos - PMD y revisión manual

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| High Coupling (CBO) | Clase | org.jfree.chart.ChartFactory | Línea 85. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java | CBO = 59, superior al umbral 20 | PMD: "A value of 59 may denote a high amount of coupling" |
| High Coupling (CBO) | Clase | org.jfree.chart.JFreeChart | Línea 129. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/JFreeChart.java | CBO = 41, superior al umbral 20 | PMD: "A value of 41 may denote a high amount of coupling" |
| Large Class | Clase | org.jfree.chart.ChartFactory | Clase completa. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java | NLOC elevado y número alto de métodos de creación de gráficos | Revisión manual + métricas de tamaño de clase |
| Duplicate Literals | Clase | org.jfree.chart.ChartFactory | Línea 310. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java | El literal "red" aparece 4 veces | PMD: "The String literal 'red' appears 4 times in this file" |
| Duplicate Literals | Clase | org.jfree.chart.StandardChartTheme | Línea 443. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/StandardChartTheme.java | El literal "paint" aparece 20 veces | PMD: "The String literal 'paint' appears 20 times in this file" |
| Empty Catch Block | Clase | org.jfree.chart.ChartUtils | Línea 88. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartUtils.java | Bloque catch vacío | PMD: "Avoid empty catch blocks" |
| Missing SerialVersionUID | Clase | org.jfree.chart.StandardChartTheme | Línea 100. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/StandardChartTheme.java | Clase Serializable sin serialVersionUID declarado | PMD: "Classes implementing Serializable should set a serialVersionUID" |
| Law of Demeter | Clase | org.jfree.chart.ChartFactory | Línea 598. https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java | Acceso a campo de una entidad externa | PMD: "Access to field HORIZONTAL on foreign value" |


### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| NPath Complexity | Método | org.jfree.chart.axis.LogarithmicAxis.autoAdjustRange | Línea 450 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/LogarithmicAxis.java) | NPath = 20483, VG = 27 | PMD: La complejidad de caminos excede masivamente el umbral de 200 |
| NPath Complexity | Método | org.jfree.chart.JFreeChart.draw | Línea 1023 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/JFreeChart.java) | NPath = 19200, VG = 20 | PMD: Método con inmensa cantidad de caminos de bifurcación lógicos |
| Cognitive Complexity | Método | org.jfree.chart.axis.CyclicNumberAxis.refreshVerticalTicks | Línea 550 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/CyclicNumberAxis.java) | CogC = 86, VG = 33 | PMD: Complejidad cognitiva excesiva (Umbral 15) |
| Cognitive Complexity | Método | org.jfree.chart.axis.LogarithmicAxis.refreshTicksVertical | Línea 827 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/LogarithmicAxis.java) | CogC = 142, VG = 32 | PMD: Requiere refactorización (Extract Method) con urgencia |
| Cyclomatic Complexity | Método | org.jfree.chart.axis.DateAxis.previousStandardDate | Línea 777 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/axis/DateAxis.java) | VG = 26, CogC = 74 | PMD: Exceso de estructuras de control (if, switch, for) concentradas |
| Excessive Parameter List | Método | org.jfree.chart.ChartFactory.createPieChart | Línea 242 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | 10 parámetros | PMD: Evitar listas largas de parámetros (10 parámetros - umbral es 10) |
| Excessive Parameter List | Método | org.jfree.chart.ChartFactory.createPieChart | Línea 358 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/ChartFactory.java) | 10 parámetros | PMD: Evitar listas largas de parámetros (10 parámetros - umbral es 10) |
| Excessive Parameter List | Método | org.jfree.chart.renderer.category.BarRenderer.drawItem | Línea 882 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/BarRenderer.java) | 10 parámetros | PMD: Evitar listas largas de parámetros (10 parámetros - umbral es 10) |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

				
