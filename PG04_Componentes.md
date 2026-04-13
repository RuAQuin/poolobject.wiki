Se ha seleccionado el componente <a href=https://github.com/perwendel/spark>SparkJava</a>, un pequeño framework web para Java 8, diseñado para crear servidores web y APIs RESTful de forma sencilla, utilizando el mínimo código posible. 

La versión a analizar es la última, 2.9.4; el lenguaje utilizado es Java 8; y cuenta con licencia apache 2.0.

Sus métricas (tomadas con SourceMeter) son :
* TLLOC: 11.306
* TLOC: 21.437
* TNPKG: 33
* TNCL: 203
* TNM: 1365
* TNIN: 15

Las APIs REST permiten comunicar interfaces a través de la red utilizando el protocolo HTTP. 

Las APIs creadas con esta herramienta manejan las rutas HTTP mediante tres simples piezas:
* Verbo: (get, post, put, delete, head, trace, connect, options)
* Ruta: (/hello, /users/:name)
* Llamada: (request, response) -> { }
* Además, a las rutas se les permite añadir su ejecución before y after
* Los errores de las páginas se pueden personalizar utilizando la clase ‘CustomErrorPages’.

El componente permite la opción de iniciar Spark en un servidor ‘Jetty’ embebido o desde un Servlet, así como también proporciona herramientas auxiliares a través del paquete ‘spark.utils’.

Hemos decidido elegir este proyecto debido a que hace mucho que no sufre modificaciones (su último commit fue hace 4 años), aunque se le han realizado un gran número de commits durante su vida (1.067), además de contar con varias estrellas de valoración.

Tampoco se trata de un proyecto muy grande (menos de 100.000 líneas, para poder utilizar InCode), y cuenta con algún defecto lo que permite poder utilizar las herramientas para detectarlos. Había proyectos en los que encontrar defectos era realmente tedioso.

Además, al tener licencia de Apache 2.0, significa que está construido con Maven y por tanto será compatible con PMD e InCode.
