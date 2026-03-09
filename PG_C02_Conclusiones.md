## Conclusiones SonarQube


## Conclusiones CodeScene
CodeScene destaca como una herramienta orientada principalmente a la mantenibilidad del producto, con un enfoque muy claro en el análisis evolutivo del repositorio y la priorización del trabajo técnico. Como se ha indicado en la evaluación, soporta un conjunto amplio de lenguajes (32) y ofrece integración con repositorios en modo Cloud (GitHub, Bitbucket, GitLab y Azure DevOps), además de poder desplegarse tanto en Cloud como On-Prem, lo que le da flexibilidad en entornos con restricciones de infraestructura. En cuanto a las métricas, no hemos encontrado que la herramienta haya publicado un número total cerrado, pero sí permite evidenciar cobertura de varias: LOC, code smells y duplicación/DRY a través de Code Health, y coverage si se integra con un reporte externo. Por el contrario, no es una herramienta de seguridad, por lo que no cubre vulnerabilidades como métrica, y la parte de reliability queda cubierta de forma parcial, ya que el concepto de “bugs/defects” depende de integrar datos de incidencias y tickets. A nivel de operativa, CodeScene es fuerte en configuración y control del ruido porque permite ajustar el análisis de calidad y por tanto gestionar falsos positivos, además de incluir el modelo visual del 4 Factors Dashboard como indicador gráfico de alto nivel. Finalmente, tras la evaluación realizada, vemos que la herramienta trabaja explícitamente con deuda técnica (technical debt y su priorización), y que su modelo de licencia es comercial por suscripción basada en autores activos, lo cual es un factor a considerar frente a alternativas más “open core”. Comentar que para realizar la evaluación se ha obtenido un periodo de prueba que no permite acceso a todas las funcionalidades de la herramienta, por lo que el análisis se basa tanto en pruebas experimentales como en revisión de la documentación. En resumen: CodeScene encaja especialmente bien cuando el objetivo es priorizar mantenibilidad y reducir deuda técnica con señales accionables, pero no sustituye a herramientas centradas en seguridad o en clasificación directa de bugs y vulnerabilidades por reglas estáticas.


## Conclusiones Codacy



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