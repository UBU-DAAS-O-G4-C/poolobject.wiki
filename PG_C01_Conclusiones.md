## ¿Se ha realizado trabajo en equipo? Contestada por Miguel Jódar

Para demostrar de forma cuantitativa la naturaleza colaborativa de esta práctica, se presentan los siguientes indicadores extraídos de la actividad en el repositorio y las herramientas de integración continua:

A. Reparto de Contribuciones (Commits y Autores)
El desarrollo de la batería de pruebas se ha gestionado de forma distribuida. Según el panel de Contributors de GitHub, el equipo ha mantenido una actividad equitativa:  

**Número de participantes activos:** Se identifican 5 contribuidores en el historial del repositorio. Sin embargo, este valor no coincide con el número real de integrantes del equipo, ya que dos de las identidades corresponden a la misma persona, Campos Cordero, Zeldan Javier ([[zcc1001@alu.ubu.es](mailto:zcc1001@alu.ubu.es)](mailto:zcc1001@alu.ubu.es)), que aparece con distintos identificadores de usuario en GitHub. Por tanto, el número real de participantes del equipo que han realizado aportaciones durante la práctica es de **4 estudiantes**, todos ellos miembros del grupo de trabajo.

Este indicador muestra que todos los integrantes del grupo han participado en el desarrollo de la práctica mediante contribuciones al código, documentación o actividades de integración continua, evidenciando un trabajo colaborativo distribuido entre los cuatro miembros del equipo.

<img width="1592" height="365" alt="image" src="https://github.com/user-attachments/assets/ac3d205b-2261-496b-84a1-592d28e2f0ee" />


Frecuencia de commits: Se han realizado un total de 13 commits, donde cada integrante ha subido al menos un caso de prueba individualizado.  

Trazabilidad: Todos los mensajes de commit guardan una relación directa (1:1) con la anotación @DisplayName de los métodos JUnit, garantizando la autoría de cada test.  

B. Proceso de Integración Incremental
El avance hacia el objetivo del 100% de cobertura no ha sido lineal, sino fruto de integraciones sucesivas de cada miembro:  

Progreso por integrante: Cada "Push" realizado al repositorio ha activado un flujo de trabajo en GitHub Actions, validando la compatibilidad de las pruebas de cada socio con el código existente.  

Impacto en la Cobertura (Codecov): Se puede observar en el historial de Codecov cómo el porcentaje de cobertura aumentó progresivamente (ej. del 0% al 100%) tras la integración de los tests de cada participante.  

<img width="1100" height="827" alt="Captura de pantalla 2026-05-29 114033" src="https://github.com/user-attachments/assets/b629fbd9-1127-4102-8b57-9b905b336992" />
<img width="1377" height="725" alt="Captura de pantalla 2026-05-29 114238" src="https://github.com/user-attachments/assets/be2c8ad9-d289-4e9b-8cb2-f177dee4abe1" />


C. Coordinación y Comunicación
La dinámica grupal se ha apoyado en canales de comunicación externa (Telegram) para la gestión inmediata del flujo de trabajo, lo cual ha sido fundamental para:

Sincronización de tareas: Reparto de los métodos de la clase ReusablePoolTest para evitar solapamientos y conflictos en el repositorio.

Resolución de incidencias: Comunicación en tiempo real para solucionar errores en el flujo de GitHub Actions y configuración de los tokens de Codecov.

Gestión de versiones: Aviso inmediato tras cada push para que el resto del equipo realizara el pull correspondiente, manteniendo la integridad del código.

## ¿Tiene calidad el conjunto de pruebas disponibles? Contestada por Ricardo

Sí. El conjunto de pruebas presenta una calidad adecuada al haberse alcanzado una cobertura del 100% (21 de 21 líneas cubiertas), medida obtenida mediante Codecov y validada automáticamente por GitHub Actions.

Según la teoría de medición, una métrica es una medida cuantitativa de un atributo de una entidad software y un indicador es una métrica o conjunto de métricas que permiten evaluar la calidad de un producto o proceso. En este caso, la cobertura de código se ha utilizado como métrica de producto para evaluar la efectividad de las pruebas.

El resultado de cobertura del 100% indica que todos los métodos implementados en el patrón Pool Object han sido ejecutados durante las pruebas automatizadas. Esto permite caracterizar el producto software y evaluar su comportamiento de forma objetiva.  [![codecov](https://codecov.io/gh/UBU-DAAS-O-G4-C/poolobject/graph/badge.svg?token=Q81TDKXX2Y)](https://codecov.io/gh/UBU-DAAS-O-G4-C/poolobject)

<img width="1280" height="620" alt="image" src="https://github.com/user-attachments/assets/81a54d10-2495-4ddb-b2fd-602af99f4472" />


Además, la integración continua ejecutó automáticamente las pruebas tras cada commit, detectando errores de compilación y configuración durante el desarrollo propio de los test. La corrección de dichos errores permitió mantener la estabilidad del repositorio y mejorar la fiabilidad del proceso de pruebas.

Por tanto, la métrica obtenida (100% de cobertura) y el indicador derivado de ella permiten concluir que el conjunto de pruebas disponible posee una calidad adecuada para los objetivos planteados en la práctica.


## ¿Cuál es el esfuerzo invertido en realizar la actividad?

El esfuerzo invertido puede medirse como una entidad de proceso. Según el Tema 1, una métrica permite asignar valores cuantitativos a atributos de una entidad, y en este caso los atributos medidos son el número de commits, autores, archivos modificados, ejecuciones de integración continua y duración de los workflows.

El repositorio tiene 77 commits en total. De ellos, 21 están relacionados con pruebas según los mensajes de commit. Además, el fichero `ReusablePoolTest.java` ha sido modificado en 10 commits a lo largo del historial, 9 de ellos desde el 25/05/2026. También se identifican 16 identidades de autor en todo el repositorio y 5 identidades recientes relacionadas con la práctica: `RSS1013`, `zcc1001`, `zeldan campos`, `Miguel Ángel Jódar` y `Guillermo Fernández Golpe`.

En mi caso, realicé un primer commit, `91fb0e8`, que modificó 2 archivos con 35 inserciones y 2 eliminaciones. Posteriormente realicé el commit correctivo `3e547a3`, que modificó 1 archivo con 2 inserciones y dejó la integración continua en estado correcto. También se han observado 10 ejecuciones de GitHub Actions, de las cuales 8 terminaron correctamente y 2 fallaron.

| Indicador | Valor | Evidencia |
|---|---:|---|
| Total de commits | 77 | `git rev-list --count HEAD` |
| Commits relacionados con pruebas | 21 | `git log --grep='test\|JUnit\|releaseReusable'` |
| Commits sobre `ReusablePoolTest.java` | 10 | Historial de Git |
| Commits recientes sobre `ReusablePoolTest.java` | 9 | Desde 25/05/2026 |
| Identidades de autor totales | 16 | `git shortlog -sne` |
| Identidades recientes | 5 | Historial reciente |
| Workflows visibles | 10 | GitHub Actions |
| Workflows correctos | 8 | GitHub Actions |
| Workflows fallidos | 2 | GitHub Actions |
| Duración del último workflow correcto | 33 s | https://github.com//UBU-DAAS-O-G4-C/poolobject/actions/runs/26611557433 |

Estos indicadores permiten caracterizar el esfuerzo del equipo y evaluar que la actividad no se limitó a escribir código, sino que incluyó integración, corrección de errores y verificación automática.

## ¿Cuál es el número de fallos encontrados en el código original?

Se ha identificado al menos 1 fallo de producto en el código original. El fallo detectado fue que el método `releaseReusable` permitía liberar una referencia `null`. Esto era incorrecto porque el pool podía almacenar un valor inválido y, posteriormente, una llamada a `acquireReusable()` podía devolver `null`, rompiendo el comportamiento esperado del patrón Object Pool.

El fallo fue detectado mediante el test `releaseReusable no debe aceptar null - Guillermo`. La corrección consistió en añadir una comprobación al principio del método `releaseReusable`: si el parámetro recibido es `null`, se lanza una excepción `IllegalArgumentException`.

Desde el punto de vista del Tema 1, esta evidencia se relaciona con las métricas de producto vinculadas a defectos y con el objetivo de mejora del proceso de medición. La información cuantitativa permite identificar defectos y oportunidades para mejorar la calidad del producto.

| Indicador | Valor | Evidencia |
|---|---:|---|
| Fallos de producto encontrados | 1 | `releaseReusable(null)` |
| Fallos de producto corregidos | 1 | Commit `91fb0e8` |
| Fallos de integración/test corregidos | 1 | Commit `3e547a3` |
| Test que detecta el fallo | 1 | `releaseReusable no debe aceptar null - Guillermo` |
| Commit inicial | `91fb0e8` | https://github.com//UBU-DAAS-O-G4-C/poolobject/commit/91fb0e8cebd462c82546be8380d74e9872206110 |
| Commit correcto integrado | `3e547a3` | https://github.com//UBU-DAAS-O-G4-C/poolobject/commit/3e547a3f5721ad92c9a1563e738aeffc6dc7aade |
| Estado tras la corrección | Success | https://github.com//UBU-DAAS-O-G4-C/poolobject/actions/runs/26611557433 |

Por tanto, el número de fallos confirmados en el código original es 1. Además, el proceso de integración continua permitió detectar que el primer commit no estaba correctamente integrado y validar posteriormente la corrección.

## ¿El proceso de integración continua realizado ha sido de calidad?

Sí, el proceso de integración continua puede considerarse de calidad porque automatiza la compilación, ejecución de pruebas y publicación de cobertura. Desde el punto de vista del Tema 1, la integración continua es una entidad de proceso y puede evaluarse mediante métricas de control, como el número de ejecuciones, su estado, su duración y la evolución de los resultados.

El workflow utilizado es `Java CI with Maven`, definido en `.github/workflows/Java17CImaven.yml`. Se ejecuta en eventos `push` y `pull_request` sobre la rama `master`. Utiliza Temurin JDK 17 y ejecuta el comando `mvn -B package --file pom.xml`. Además, integra Codecov mediante `codecov/codecov-action@v4`, lo que permite medir la cobertura de las pruebas.

La calidad del proceso se observa especialmente en la secuencia de commits: el commit `91fb0e8` falló en GitHub Actions y el sistema detectó automáticamente el problema. Después, el commit `3e547a3` corrigió el fallo y el workflow terminó correctamente. Esto demuestra que la integración continua sirvió como mecanismo de control y retroalimentación rápida.

| Indicador | Valor | Evidencia |
|---|---:|---|
| Workflow usado | Java CI with Maven | `.github/workflows/Java17CImaven.yml` |
| Eventos configurados | `push` y `pull_request` | Workflow |
| Rama evaluada | `master` | Workflow |
| Versión Java | Temurin JDK 17 | Workflow |
| Comando Maven | `mvn -B package --file pom.xml` | Workflow |
| Codecov integrado | Sí | README + workflow |
| Workflows visibles | 10 | GitHub Actions |
| Workflows correctos | 8 | GitHub Actions |
| Workflows fallidos | 2 | GitHub Actions |
| Último estado | Success | https://github.com//UBU-DAAS-O-G4-C/poolobject/actions/runs/26611557433 |
| Checks superados | 1/1 | GitHub Actions |
| Steps superados | 9/9 | Job `build` |
| Duración último workflow | 33 s | GitHub Actions |

Por tanto, el proceso de integración continua ha sido de calidad porque ha permitido controlar automáticamente cada cambio, detectar fallos, comprobar las pruebas y validar que el producto mantiene cobertura y comportamiento correcto tras las modificaciones.