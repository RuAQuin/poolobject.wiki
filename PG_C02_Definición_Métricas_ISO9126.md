
| Nombre medida 1      | **Lenguajes soportados**						  |
|----------------------|--------------------------|
| Propósito            | ¿Cuántos lenguajes puede analizar la herramienta?                         |
| Método de aplicación | Consultar la documentación de la herramienta y contar los lenguajes permitidos.                         |
| Medición fórmula     | X = lenguajes soportados según la documentación.                         |
| Interpretación       | X ≥ 1 (Mínimo Java). Cuánto mayor mejor -> Más versatilidad.                        |
| Tipo escala          | Absoluta.                         |
| Tipo medida          | X = count.                         |
| Fuente de medición   | Documentación oficial de la herramienta.                         |

| Nombre medida 2      | **Integración con repositorios** |
|----------------------|--------------------------|
| Propósito            | ¿Permite la herramienta conectarse de con plataformas de control de versiones? |
| Método de aplicación | Revisar la documentación oficial o la configuración de la herramienta para comprobar si existe soporte para estas plataformas |
| Medición fórmula     | X = Sí / No |
| Interpretación       | Se busca que el valor sea "Sí", la integración nativa es ideal porque permite automatizar el análisis dentro del flujo de pipelines CI/CD |
| Tipo escala          | Nominal |
| Tipo medida          | X = booleano |
| Fuente de medición   | Documentación oficial de la herramienta |


| Nombre medida 3      | **Despliegue de la herramienta**						  |
|----------------------|--------------------------|
| Propósito            | ¿Se puede utilizar la herramienta de forma local en el dispositivo, en la nube, o de ambas formas?                         |
| Método de aplicación | Consultar la documentación o la web de la herramienta y ver si es posible su descarga.                         |
| Medición fórmula     | X = local/nube/ambas. Solo puede tener uno de estos tres valores.                         |
| Interpretación       | Se busca que el despliegue sea de ambas formas para una mayor flexibilidad. Sino, es preferible en la nube para que sea más fácil acceder a ella.                          |
| Tipo escala          | Nominal.                         |
| Tipo medida          | X = categoría.                         |
| Fuente de medición   | Documentación oficial de la herramienta, página web de descarga de la herramienta.                         |

| Nombre medida 4      | **Número de métricas de código calculadas**						  |
|----------------------|--------------------------|
| Propósito            | ¿Cuántas métricas de análisis de código calcula la herramienta?                         |
| Método de aplicación | Buscar en la documentación o en la interfaz las métricas disponibles y contarlas (Lines of Code, Bugs Vulnerabilities, Code Smell, Coverage, Duplications).
| Medición fórmula     | X = métricas de código disponibles en la herramienta.                         |
| Interpretación       | X ≥ 0. Cuánto mayor mejor.                         |
| Tipo escala          | Absoluta.                         |
| Tipo medida          | X = count.                         |
| Fuente de medición   | Documentación oficial de la herramienta, interfaz de la herramienta                         |

| Nombre medida 5      | **Número de características cubiertas (Reliability, Security, Maintainability)**						|
|----------------------|--------------------------|
| Propósito            | ¿Cuántas características de calidad (Reliability, Security, Maintainability) cubre la herramienta de forma explícita mediante métricas/categorías de issues o indicadores?                         |
| Método de aplicación | Revisar la documentación oficial y/o el dashboard de resultados de la herramienta para comprobar si reporta explícitamente métricas/indicadores o categorías de issues asociables a: Reliability, Security, Maintainability                         |
| Medición fórmula     | X = nº de características cubiertas                         |
| Interpretación       | X = 0: no cubre las características objetivo. X = 1-2: cobertura parcial X = 3: cobertura completa. Cuanto mayor sea X, mejor, porque la herramienta permite evaluar más dimensiones de calidad del producto.                          |
| Tipo escala          | Absoluta                         |
| Tipo medida          | X = count                         |
| Fuente de medición   | Documentación oficial de la herramienta y evidencias en su interfaz (pantallas/informes).                         |


| Nombre medida 6      | **Configuración de reglas / issues / heurísticas de calidad**						  |
|----------------------|--------------------------|
| Propósito            | ¿Permite la herramienta configurar o personalizar el análisis de calidad (reglas, umbrales, perfiles, activación/desactivación de checks, severidades, etc.)?                         |
| Método de aplicación | Revisar la documentación oficial y/o la configuración disponible en la herramienta para verificar si se pueden: activar/desactivar reglas, ajustar severidad/umbrales, seleccionar perfiles/reglas por lenguaje, configurar exclusiones (rutas, ficheros), ajustar criterios de detección (si aplica).                         |
| Medición fórmula     | X = Sí / No                          |
| Interpretación       | Se busca que el valor sea “Sí”, porque permite adaptar la herramienta al contexto del proyecto, reducir falsos positivos y alinear el análisis con estándares internos.                         |
| Tipo escala          | Nominal                         |
| Tipo medida          | X = booleano                         |
| Fuente de medición   | Documentación oficial de la herramienta y/o pantalla de configuración.                         |

| Nombre medida 7      | **Exportación de resultados**						  |
|----------------------|--------------------------|
| Propósito            | ¿Permite la herramienta exportar los resultados del análisis en formatos reutilizables (CSV/HTML/XML/JSON) para reporting, auditoría o integración con otros sistemas?                         |
| Método de aplicación | Revisar la documentación oficial y/o la interfaz para comprobar si existe funcionalidad de exportación o descarga de reportes, indicando formatos soportados.                         |
| Medición fórmula     | X = Sí / No                          |
| Interpretación       | Se busca que el valor sea “Sí”, ya que la exportación de resultados permite guardar y compartir evidencias, generar informes y reutilizar los datos en auditorías o herramientas externas. Si el valor es “No”, se limita la trazabilidad y la automatización del reporting.                         |
| Tipo escala          | Nominal                         |
| Tipo medida          | X = booleano                         |
| Fuente de medición   | Documentación oficial de la herramienta y/o evidencia en interfaz.                         |

| Nombre medida 8      | 						  |
|----------------------|--------------------------|
| Propósito            |                          |
| Método de aplicación |                          |
| Medición fórmula     |                          |
| Interpretación       |                          |
| Tipo escala          |                          |
| Tipo medida          |                          |
| Fuente de medición   |                          |

| Nombre medida 9      | **Deuda técnica** |
|----------------------|--------------------------|
| Propósito            | ¿Es capaz la herramienta de calcular y mostrar una estimación de la deuda técnica del codigo? |
| Método de aplicación | Consultar las características de la herramienta y revisar un ejemplo de sus reportes para identificar las métricas |
| Medición fórmula     | X = Sí / No |
| Interpretación       | Se busca que el valor sea "Sí". Cuantificar la deuda técnica ayuda enormemente a los equipos a priorizar refactorizaciones y justificar tiempos de mejora |
| Tipo escala          | Nominal |
| Tipo medida          | X = booleano |
| Fuente de medición   | Documentación oficial, informes generados por la herramienta |

| Nombre medida 10     | 						  |
|----------------------|--------------------------|
| Propósito            |                          |
| Método de aplicación |                          |
| Medición fórmula     |                          |
| Interpretación       |                          |
| Tipo escala          |                          |
| Tipo medida          |                          |
| Fuente de medición   |                          |

| Nombre medida 11     | 						  |
|----------------------|--------------------------|
| Propósito            |                          |
| Método de aplicación |                          |
| Medición fórmula     |                          |
| Interpretación       |                          |
| Tipo escala          |                          |
| Tipo medida          |                          |
| Fuente de medición   |                          |