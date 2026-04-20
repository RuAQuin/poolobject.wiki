

## Conclusiones aplicaciones de identificación de defectos


Tras analizar el proyecto de SparkJava con las herramientas PMD, Sourcemeter e Incode hemos podido aprender que la automatización es algo necesario pero no suficiente para garantizar un producto de calidad. Estas herramientas han actuado como filtrado de los datos mostrándonos los valores de las métricas pero en muchas se ha requerido un análisis manual para poder sacar conclusiones y ver si las métricas que marcaban los programas eran verdad.


Aparte estas aplicaciones de identificación de defectos tienen un pequeño problema y es que pueden tener falsos negativos, puede pasar que la aplicación nos muestre unas métricas de cohesión aceptables pero que realmente son falsas dado que muchas veces solo un programador con experiencia es capaz de reconocer si una interfaz o un patrón de diseño es necesario. Un ejemplo podría ser la falta de comentarios en los test de SparkJava que la herramienta PMD nos indica como defecto, pero para una persona el código puede ser lo suficientemente descriptivo para no necesitar comentarios. También nos hemos encontrado fallos de lógica que eran mentira de métodos con logs sin condiciones que sí que tenían la condición pero estaban escritos de una forma compleja, switch con falta de caso por defecto cuando no eran necesarios, etc,


Con esto quiero decir que estas herramientas son muy útiles para el desarrollador y poder encontrar defectos de una forma fácil y rápida, pero que puede suceder que no todos los datos que nos den son verdad y por ello es necesario que los desarrolladores lo revisen manualmente y que ellos tomen una decisión teniendo en cuenta tanto las herramientas como su experiencia.




## Conclusión de general convergencia


Podemos sacar la conclusión:


- Podemos ver que spark.Service tiene un tamaño desmesurado (LOC = 729, NM 115) y la revisión manual lo categoriza como cambio divergente, ya que asume responsabilidades de servidor, rutas y configuración. Por otra parte la inspección WebSockets muestra que también es víctima de Cirugía de Escopeta, por ello podemos decir que la case Service se ha convertido en un objeto altamente acoplado lo que a futuro nos puede requerir grandes cambios en el framework


- También podemos sacar como conclusión que el framework tiene duplicación de código y lógicas complejas como arroja CPD y PMD como puede ser AfterFilters, AfterAfterFilters o Routes#parseRoute


- Abuso de herencias en TemplateViewRouteImpl y ResponseTransformerRouteImpl


- También podemos ver acoplamiento excesivo en MatcherFilter con un CBO > 10 y la revisión manual muestra que RequestWrapper, ResponseWrapper y las clases WebSocketHandler como intermediarios esto genera que el código tenga diversos Lazy Class que dificultan la trazabilidad y aumentan la deuda técnica


Con estos datos podemos ver que el proyecto de tiene algunos problemas siendo posiblemente el más importante es el de una alta centralización interna en Service y Request. También cabe destacar que este proyecto lleva 4 años inactivo, pero seria interesante si se quisiera seguir con este proyecto una refactorización que llevaría tiempo para solucionar la mayoría de los problemas encontrados pero que el día de mañana en una ampliación o en nuevas herramientas podría ahorrar muchísimo tiempo.






## ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de detección puede identificar falsos positivos en las entidades de código?


La herramienta PMD trata de ser lo más objetiva posible. De hecho, para cumplir este objetivo puedes modificar las propiedades de las reglas (Windows -> Preferences -> Rule Configuration -> Properties) para que solo sean detectables si cumplen ciertos requisitos.


No obstante, coordinar estos parámetros para toda una clase o paquete es una tarea bastante difícil, sobre todo en las reglas que tienden a detectar falsos positivos.


El caso más claro son reglas del estilo ‘CommentRequired’ o ‘CommentSize’, solo siguen unos parámetros, sin seguir una lógica, por lo que podrían detectarse falsos positivos cuando verdaderamente no se necesiten comentarios o bien, que todos los que aparezcan sean necesarios para entender el código.  ‘MethodArgumentCouldBeFinal’ únicamente nos avisan de un posible “warning” para tratar de mejorar el código. Pero es el programador el que tiene la decisión final de decidir si es un problema verdadero o si únicamente se trata de un falso positivo.


## ¿Ayudan las métricas a localizar defectos de código?


Sí, permiten verlo todo de un primer vistazo. Pero como aclarábamos en el punto anterior, debemos asegurarnos de que los defectos detectados no sea falsos positivos, y eso únicamente se puede hacer mediante la comprobación de un profesional


## ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica.


No realmente, porque tenemos métricas que con cuantitativas como puede ser líneas de código o complejidad  que es algo que sí se puede medir pero que sin evaluarlo manualmente no podemos sacar la intención del diseño, unos ejemplos podrían ser: Cirugía de Escopeta (La métrica no puede indicarnos que cambiar un requisito en los WebSockets obliga a modificar más clases, aquí es donde el desarrollador se tiene que dar cuenta de que falta encapsulación), otro ejemplo podría ser el de RequestTest y la falta de comentarios pero que a ojos del desarrollador puede que el código sea lo suficientemente explicativo.




## Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?


InCode permite analizar todo el proyecto de un único vistazo, indicando los errores y guiándote a sus respectivos paquetes, clases y métodos. Su mayor problema es que es una herramienta de pago, InCode no muestra muchos defectos dado que únicamente se centra en lo que verdaderamente es un problema.


## Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?


PMD cuenta con un gran número de reglas además de poder modificar sus propiedades para poder detectar los defectos que hay en el proyecto. Se nos permite buscar y filtrar qué defectos queremos que analice en cada ejecución.


Su fortaleza puede ser también una desventaja, puesto que PMD muestra demasiados defectos detectados, bastante de esta información puede ser inncesaria, a la par que es más fácil que existan casos de falsos positivos. Además, al contrario que InCode, tienes que buscar la clase de la que desees comprobar si existen defectos. En vez de mostrarte el defecto y guiarte a la clase, PMD lo hace al revés: te muestra la clase y te enseña los defectos.





