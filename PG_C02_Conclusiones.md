## Conclusiones SonarQube
Después de la evaluación, se puede decir que SonarQube es una de las herramientas más robustas y utilizadas del mercado. A nivel técnico es capaz de 42 lenguajes de programación diferentes, aparte ofrece integración nativa con las diferentes plataformas de CI/CD más utilizadas como pueden ser : GitHub, GitLab, Bitbucket, Azure DevOps, etc. Sus 3 características principales son Reliability (fiabilidad mediante la detección de bugs), Security (seguridad frente a vulnerabilidades) y Maintainability (mantenibilidad a través de code smells).
 
Sobre las métricas posiblemente es el software que más tiene con 78 métricas diferentes esto nos permite tener un análisis muy profundo de nuestro código, aparte es capaz de gestionar la deuda técnica que tenemos, estimando el tiempo que necesitamos para remediarlo (Muy útil para tomar decisiones y decidir que tarea es importante y cuál no lo es). También nos permite una gestión avanzada utilizando Profiles para definir reglas y Quality Gates para decidir si el código es válido o no para subirlo a producción, la aplicación permite gestionar las revisiones y visualizar los resultados con diferentes gráficos para que así podamos analizar todo de una manera sencilla utilizando los 5 tipos de gráficos.
 
Es una aplicación que se puede utilizar de forma Freemium a través de <a href="https://www.sonarsource.com/?s_content=200395504064&s_category=Paid&s_source=Paid%20Search&s_origin=Google&cq_src=google_ads&cq_cmp=23600038948&cq_con=200395504064&cq_term=sonarsource&cq_med=&cq_plac=&cq_net=g&cq_pos=&cq_plt=gp&gad_campaignid=23600038948">sonarsource</a> o podemos utilizar la versión Community para desplegarlo en nuestro propio servidor, la versión Community es más compleja de utilizar ya que requiere una configuración previa.
 
En mi caso para este análisis yo ya conocía la SonarQube dado que en la actualidad lo utilizamos en la empresa que me encuentro para el análisis del código y poder estimar la deuda técnica en un desarrollo. Aparte en otra empresa en la que estuve, tuve que instalar la versión Community y la vincule frente a GitLab para que analizara el código de las diferentes aplicaciones que desarrollábamos y nos vino muy bien toda la información dado que era una empresa muy pequeña y nos sirvió para encontrar errores y ver cómo generábamos muchísima deuda técnica que ahora no era un problema pero a futuro sí que lo podía ser, con esta experiencia puedo decir que posiblemente es una de las aplicaciones más potentes que se pueden utilizar y es un software que se utiliza a nivel empresarial.

Toda la información que he utilizado tanto para el anglicismos como para la evaluación la he obtenido de: 
-<a href="https://www.sonarsource.com/open-source-editions/sonarqube-community-edition/">sonarsource.com/</a>
-<a href="https://docs.sonarsource.com/">Documentacion</a>

## Conclusiones CodeScene
CodeScene destaca como una herramienta orientada principalmente a la mantenibilidad del producto, con un enfoque muy claro en el análisis evolutivo del repositorio y la priorización del trabajo técnico. Como se ha indicado en la evaluación, soporta un conjunto amplio de lenguajes (32) y ofrece integración con repositorios en modo Cloud (GitHub, Bitbucket, GitLab y Azure DevOps), además de poder desplegarse tanto en Cloud como On-Prem, lo que le da flexibilidad en entornos con restricciones de infraestructura. En cuanto a las métricas, no hemos encontrado que la herramienta haya publicado un número total cerrado, pero sí permite evidenciar cobertura de varias: LOC, code smells y duplicación/DRY a través de Code Health, y coverage si se integra con un reporte externo. Por el contrario, no es una herramienta de seguridad, por lo que no cubre vulnerabilidades como métrica, y la parte de reliability queda cubierta de forma parcial, ya que el concepto de “bugs/defects” depende de integrar datos de incidencias y tickets. A nivel de operativa, CodeScene es fuerte en configuración y control del ruido porque permite ajustar el análisis de calidad y por tanto gestionar falsos positivos, además de incluir el modelo visual del 4 Factors Dashboard como indicador gráfico de alto nivel. Finalmente, tras la evaluación realizada, vemos que la herramienta trabaja explícitamente con deuda técnica (technical debt y su priorización), y que su modelo de licencia es comercial por suscripción basada en autores activos, lo cual es un factor a considerar frente a alternativas más “open core”. Comentar que para realizar la evaluación se ha obtenido un periodo de prueba que no permite acceso a todas las funcionalidades de la herramienta, por lo que el análisis se basa tanto en pruebas experimentales como en revisión de la documentación. En resumen: CodeScene encaja especialmente bien cuando el objetivo es priorizar mantenibilidad y reducir deuda técnica con señales accionables, pero no sustituye a herramientas centradas en seguridad o en clasificación directa de bugs y vulnerabilidades por reglas estáticas.


## Conclusiones Codacy

Despues de hacer la evaluación, podemos afirmar que Codacy es una herramienta comoda y moderna para analisar la calidad del código. Especialmente está bien por su grande soporte de lenguajes de programación que incluye más de cuarenta, lo que permite el análisis de proyectos en los lenguajes más usados ahora mismo, como Java, Python, JavaScript, PHP y otros.
En el ambiente de la funcionalidad, Codacy permite conectar directamente con varias sistemas de control de versiones y plataformas de desarrollo que tienen colaboración como GitHub, GitLab, Bitbucket y Azure DevOps, y permite así la integrar el análisis de código con los flujos de trabajo CI/CD tradicionales, y también los que se ejecutan en la nube como mismos en instalaciones on-premise.
En las métricas que ofrece, Codacy cubre las más importantes para el mantenimiento, sobre todo issues, duplicaciones y cobertura (cuando se integra con herramientas concretas de test), aunque la cobertura de métricas de seguridad o reliabilty es parcial y no es su principal objetivo, lo que si tiene diferencia en herramientas de análisis como SonarQube que contiene un conjunto de características de calidad. Codacy tiene muchas funcionalidades para visualizar, personalizar y exportar informes de calidad sin dificultad, así como gestionar issues, falsos positivos o ignorar determinadas reglas con flexibilidad, que tiene resultados muy buenas para tenerlo comodo a estándares internos o a la realidad de cada proyecto. Igualmente, Codacy determina y muestra la deuda técnica, mostrando información de una forma comprensible en dashboards gráficos como el “4 Factors Dashboard”.

Las reglas de análisis que importan personalmente son realmente extensos y bastante fácil de hacer a través de la propia interfaz que reduce ruidos en los reportes automáticos y ajusta el nivel de exigencia en el análisis según lo necesario de cada equipo de desarrollo. El modelo de licencia de Codacy es comercial basado en suscripción, garantiza soporte y actualizaciones continuas y también puede ser un inconveniente respecto a otras soluciones freemium o soluciones open core si buscas opción totalmente gratuita para un entorno empresarial.
En cuanto al análisis, la documentación y los recursos que Codacy tiene permiten mantener la curva de aprendizaje y la configuración correcta de la herramienta. Al final, Codacy es una opción equilibrada y flexible para empresas y equipos que quieren automatizar revisiones de código, tener menos de la deuda técnica y mantener la calidad alta del software sin muchos problemas de cabeza, aunque podrían tener un reporte de características más fuerte  y también la seguridad para competir con otras grandes soluciones del sector.

[codacy.com](https://www.codacy.com/)

[documentación oficial de Codacy](https://docs.codacy.com/)

## Conclusiones Qlty(antiguo Code Climate)
Ventajas:

* Gran abanico de lenguajes soportados: qlty CLI permite el uso de más de 40 lenguajes y tecnologías con más de 70 herramientas de análisis estáticas. Dentro de todos los lenguajes disponibles a analizar se encuentra Java, que es el que realmente nos interesa ya que el repositorio está programado con este lenguaje.
* Facilidad de personalización: la configuración se realiza con un simple fichero .qlty/qlty.toml que se encuentra en el repositorio. Este fichero se puede generar automáticamente según el lenguaje que se use, lo que facilita la configuración, pero también está disponible para su modificación según los gustos del usuario, facilitando su personalización.
* Se permite el despliegue tanto de forma local como en la nube. Aunque en este proyecto nos interesa sobre todo su despliegue en la nube, para ayudar a la integración continua.
* Gestiona falsos positivos: en particular, esta herramienta destaca porque en caso de que el usuario detecte una gran cantidad de falsos positivos, puede ponerse en contacto con los administradores de la herramienta para tratar de solucionar este problema.

Desventajas:
* Falta de Fiabilidad: no establece la fiabilidad dentro de sus métricas. También faltan otras características como la portabilidad o la eficiencia, por lo que se pueden encontrar herramientas con un mayor número de características cubiertas.
* Falta de exportación clara: la herramienta ofrece exportaciones de los resultados en JSON o HTML frente a exportaciones en PDF o CSV, que son formatos a mi parecer más claros para generar informes.
* Business Source License: pese a ser gratuita para su uso personal y académico, esta licencia prohíbe su uso para actividades comerciales. Por lo que para analizar este repositorio es útil dado que se trata de un uso académico, pero en contextos empresariales el uso de esta herramienta puede suponer un problema y por tanto, puede merecer más la pena aprender a usar otras herramientas que se podrán en un contexto laboral.

En resumen, Qlty es una herramienta adecuado para el análisis de calidad de un proyecto en Java, siempre y cuando se trate de un contexto académico, pero debemos evitar su uso en el contexto empresarial.

Encaja perfectamente con el proyecto “poolobject”, no solo por el análisis de java, sino por su integración con GitHub que permite continuar con el proceso de integración continua sin ninguna configuración compleja (de hecho, registrarse con una cuenta de GitHub hace esta integración más sencilla).

Para otros proyectos, esta herramienta no ha sido probada por el grupo de trabajo, por lo que no podemos confirmar si su aplicación será también útil en proyectos de mayor tamaño.

Como mayor ventaja de esta herramienta destacamos su libertad de configuración, mientras que su mayor desventaja es la falta de formatos de exportación.

Principales fuente utilizadas: 
* https://github.com/qltysh/qlty
* https://docs.qlty.sh/what-is-qlty
* https://docs.qlty.sh/cloud/maintainability/metrics#lines-of-code
* https://docs.qlty.sh/cloud/security/implementing
* Uso de la herramienta

## Conclusión de general 

Después de que cada compañero del equipo analizará una de las herramientas hemos llegado a la conclusión de que, ninguna herramienta y mejor que otra, cada herramienta puede ser utilizada dependiendo de las necesidades de nuestro proyecto.
Podemos decir que SonarQube es considerado el estándar de la industria, es la solución más completa en fiabilidad, seguridad y mantenibilidad con un volumen de métricas altísimo si se compara con el resto. Es una herramienta pensada para grandes proyectos implementando Quality Gates que aseguran que no pase código a producción si no se cumplen con los estándares mínimos.

Para el caso de CodeScene y Codecy en vez de enfocarse en encontrar errores tienen un planteamiento de herramienta diferente en el que se centra más en buscar cómo mejorar el código, permitiendo a los equipos atacar la deuda técnica que a la larga frenará el desarrollo del proyecto.

En el caso de Code Climate tiene un planteamiento parecido a CodeScene y Codecy pero siendo una opción más personalizable y accesible, lo cual puede llegar a ser muy útil para algunos desarrollos que requieran mucha personalización.
Al final para podemos ver que dependiendo de qué tipo de proyecto y que requerimientos necesitamos deberemos seleccionar una herramienta u otra, todas nos sirven para evaluar la calidad del código, pero dependiendo de cuánto de grande sea el proyecto y que personalizaciones e integraciones necesitemos elegiremos es software que mejor nos convenga.

A grandes rasgos viendo la evaluación de herramientas podemos determinar que todas soportan los lenguajes de programación más importantes, tienen integración con los repositorios más utilizados, etc, las mayores diferencias las podemos ver tanto en el número de métricas que analizan y el número de características que cubren siendo SonarQube el que más soporta de todas las herramientas a cambio es una aplicación más engorrosa de usar y difícil de utilizar.
