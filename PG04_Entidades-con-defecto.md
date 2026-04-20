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
| Cantidad excesiva de datos | Subsistema | src.test.java.spark.util | - | nº Violaciones = 167 | SourceMeter y Eclipse PMD |
| Falta de Cohesión | Subsistema | src.main.java.spark.http.matching | - | nº Violaciones = 964 | SourceMeter y Eclipse PMD |
| Empleo de clases con muchos atributos de clases externas | Subsistema | src.main.java.spark | - | nº Violaciones > 2334 | SourceMeter y Eclipse PMD |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Clase demasiado grande | Clase | Routable.java | Toda la clase | NOM > 50 (69) | PMD Rule: TooManyMethods |
| Método demasiado largo | Método | Request.java (getSplat()) | Líneas 540 - 571| NLOC > 20 (31) | Revisión manual + PMD Rule: AvoidInstantiatingObjectsInLoops && ConsecutiveAppendsShouldReuse |
| Lista de parámetros larga | Método | TypeUtil.java (toHexString()) | Líneas 234 - 250 | NP > 2 | Revisión manual + PMD Rule: AvoidLiteralsInIfCondition|
| Falta de comentarios* | Clase | RequestTest.java | Toda la clase | - | PMD Rule: CommentRequired |

***Nota**: cualquier clase relacionada con los test tiene falta de comentarios explicando los métodos, únicamente se ha puesto un ejemplo. Esto podría no ser un defecto en caso de que no se considere necesario explicar la funcionalidad de esas clases al ser usadas únicamente por los testers (aunque a mi parecer, sí que es importante documentarlas).



**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Campo no utilizado (Gancho especulativo) | Clase | MatcherFilter.java | Línea 58 | - | PMD Rule: UnusedPrivateField |
| Clase con solo constructores privados (Gancho especulativo) | Clase | CustomErrorPages.java | Líneas 30 -122 && 114 – 120 | - | PMD Rule: ClassWithOnlyPrivateConstructorsShouldBeFinal |



**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Duplicación de código	| Clase | src.main.java.spark.http.matching.AfterAfterFilters | L36-L68 | 33 líneas duplicadas / 164 tokens | PMD y CPD |
| Duplicación de código	| Clase | src.main.java.spark.http.matching.AfterFilters | L36-L68 | 33 líneas duplicadas / 164 tokens | PMD y CPD |
| Duplicación de código	| Clase | src.main.java.spark.utils.urldecoding.UrlDecode | L41-L56 / L107-L122 | 16 líneas duplicadas / 128 tokens	 | PMD y CPD |
| Duplicación de código	| Clase | src.main.java.spark.utils.urldecoding.Utf8Appendable | L52-L53 | 2 líneas duplicadas / 128 tokens	 | PMD y CPD |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Falta de caso por defecto en switch | Método | src.main.java.spark.resource.UriPath#canonical	| L42-L53 | regla SwitchStmtsShouldHaveDefault | PMD |
| if vacío | Método | src.main.java.spark.utils.StringUtils#cleanPath | L245-L247 | regla EmptyIfStmt | PMD |
| Fallo implícito en switch	| Método | src.main.java.spark.utils.urldecoding.Utf8Appendable#appendByte | L132-L153 | regla ImplicitSwitchFallThrough | PMD |
| Guardar cláusula de log sin condición	| Método | src.main.java.spark.route.Routes#add	| L191 | regla GuardLogStatement | Revisión manual + PMD |
| Guardar cláusula de log sin condición	| Método | src.main.java.spark.CustomErrorPages#getFor | L66 | regla GuardLogStatement | Revisión manual + PMD |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Uso de tipo de implementación en lugar de interfaz | Clase | src.main.java.spark.CustomErrorPages | L104-L105 | regla LooseCoupling, prioridad 3 | PMD |
| Uso de tipo de implementación en lugar de interfaz | Clase | src.main.java.spark.route.HttpMethod	| L27 | regla LooseCoupling, prioridad 3 | PMD |
| Uso de tipo de implementación en lugar de interfaz | Clase | src.main.java.spark.utils.urldecoding.TypeUtil | L35 | regla LooseCoupling, prioridad 3 | PMD |
| Uso de tipo de implementación en lugar de interfaz | Clase | src.main.java.spark.utils.urldecoding.TypeUtil | L83 | regla LooseCoupling, prioridad 3 | PMD |
| Uso de tipo de implementación en lugar de interfaz | Clase | src.main.java.spark.utils.urldecoding.TypeUtil | L110 | regla LooseCoupling, prioridad 3 | PMD |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Clase perezosa (Lazy Class)   | Clase   | spark.Access | Toda la clase  | LOC=11, NOA=0, NM=2, WMC=2 (rango bajo del proyecto)         | SourceMeter + revisión manual                        |
| Clase perezosa (Lazy Class)   | Clase   | spark.globalstate.ServletFlag | Toda la clase  | LOC=19, NOA=0, NM=2, WMC=2 (rango bajo del proyecto)         | SourceMeter + revisión manual                        |
| Clase perezosa (Lazy Class)   | Clase   | spark.route.ServletRoutes | Toda la clase | LOC=15, NOA=0, NM=2, WMC=3 (rango bajo del proyecto)         | SourceMeter + revisión manual                        |
| Legado rechazado (Refused Bequest)           | Clase          | spark.TemplateViewRouteImpl            | Toda la clase, especialmente constructor y métodos render(Object) y render(ModelAndView)         |  DIT > 1 + revisión manual                       | SourceMeter + Eclipse + revisión manual                   |
| Intimidad inapropiada en herencia (Inappropriate Intimacy)           | Clase          | spark.TemplateViewRouteImpl            | Toda la clase         | Dependencia fuerte de la superclase + redefinición de comportamiento heredado (render y handle)                        | Eclipse + revisión manual                   |
| Intimidad inapropiada en herencia (Inappropriate Intimacy)           | Clase          | spark.ResponseTransformerRouteImpl            | Toda la clase         | Dependencia fuerte de la superclase + redefinición de comportamiento heredado (render y handle)                        | Eclipse + revisión manual                   |



**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Intermediario (Middle Man) | Clase | spark.http.matching.RequestWrapper | Toda la clase | NM=46, WMC=46, NOA=1 + delegación mayoritaria a objeto delegate | SourceMeter + revisión manual |
| Intermediario (Middle Man) | Clase  | spark.http.matching.ResponseWrapper | Toda la clase| NM=36, WMC=36, NOA=1 + delegación mayoritaria a objeto delegate | SourceMeter + revisión manual     |
| Envidia de características (Feature Envy)| Método | spark.servlet.SparkFilter(getApplications(FilterConfig)) | Todo el método  |  CBO=8 (clase SparkFilter) + uso intensivo de objeto externo FilterConfig + revisión manual   | SourceMeter + revisión manual  |



**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Cambio divergente (Divergent Change) | Clase | spark.Service | Toda la clase  | LOC=729, NM=115 + clase con responsabilidades de configuración, rutas, servidor, websockets y ficheros estáticos   | SourceMeter + revisión manual |
| Cambio divergente (Divergent Change) | Clase | spark.Request | Toda la clase  | LOC=537, RFC=59 + mezcla de responsabilidades sobre rutas, body, headers, cookies y sesión   | SourceMeter + revisión manual |
| Cirugía de escopeta (Shotgun Surgery) | Clase | spark.Service | Métodos webSocket(String, Class<?>), webSocket(String, Object), addWebSocketHandler(...), webSocketIdleTimeoutMillis(...) | Un cambio en la funcionalidad de registro o configuración de WebSocket implicaría modificar varias clases relacionadas  | Revisión manual |
| Cirugía de escopeta (Shotgun Surgery) | Clase | spark.embeddedserver.jetty.websocket.WebSocketHandlerClassWrapper | Toda la clase | Cambio en la instanciación o validación de handlers WebSocket afectaría a varias clases del subsistema WebSocket    | Revisión manual |
| Cirugía de escopeta (Shotgun Surgery) | Clase | spark.embeddedserver.jetty.websocket.WebSocketHandlerInstanceWrap | Toda la clase | Cambio en la gestión de handlers WebSocket por instancia afectaría a varias clases relacionadas del subsistema    | Revisión manual  |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Uso innecesario de clase de biblioteca de utilidad | Clase | src.main.java.spark.utils.TypeUtil | L10-L15 | Reglas: UnusedImports, NoClassOrMethodShouldBeUnused | PMD y Revisión manual |
| Dependencia explícita de clase de terceros | Clase | src.main.java.spark.http.matching.MatcherFilter | L17-L21 | Reglas: CouplingBetweenObjects > 10 | SourceMeter y PMD |
| Importación redundante de clases del JDK | Clase | src.main.java.spark.route.HttpMethod | L6-L10 | Regla: UnusedImports | PMD |
| Duplicidad de importaciones internas | Clase | src.main.java.spark.CustomErrorPages | L1-L10 | - | Revisión manual |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Método sin ser utilizado | Método | src.main.java.spark.utils.TypeUtil#isEmpty | L55-L60 | Regla: UnusedPrivateMethod | PMD y revisión manual |
| Método muy complejo | Método | src.main.java.spark.route.Routes#parseRoute | L100-L150 | Ciclomática > 10 (12) | SourceMeter y PMD: CyclomaticComplexity |
| Falta de documentación de método | Método | src.main.java.spark.CustomErrorPages#notFound | L80-L90 | - | PMD: CommentRequired |
| Demasiados parámetros | Método | src.main.java.spark.http.matching.MatcherFilter#internalMatch | L50-L70 | N° parámetros > 4 (5) | PMD: ExcessiveParameterList |
| Método devuelve tipo concreto en vez de interfaz | Método | src.main.java.spark.utils.urldecoding.TypeUtil#toList | L200-L215 | Regla: LawOfDemeter | PMD |
| Invocación de método obsoleto | Método | src.main.java.spark.utils.StringUtils#cleanPath | L240-L250 | Uso de método @Deprecated | PMD: AvoidUsingDeprecatedMethod |
