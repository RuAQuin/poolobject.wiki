## Conclusiones sobre intervalos de medidas y valores anómalos

El análisis realizado sobre los cuatro proyectos ha permitido obtener intervalos de medidas útiles como referencia para la detección de valores anómalos. Los resultados muestran que las métricas más relacionadas con tamaño, número de clases, número de métodos y líneas de código presentan las mayores diferencias entre proyectos, especialmente por la distancia existente entre TaskManager y el resto de aplicaciones analizadas. TaskManager tiene un tamaño muy reducido frente a ProjectLibre, Freeplane y GanttProject, por lo que actúa como caso claramente diferenciado dentro del conjunto.

Aun así, se han podido establecer valores umbrales globales mediante media ponderada, lo que permite contar con una referencia común para identificar entidades fuera de rango. En este sentido, los intervalos obtenidos son más consistentes en métricas estructurales sencillas o relativamente estables, como DIT, NOC o McCC, donde los proyectos muestran comportamientos parecidos. Sin embargo, en métricas como WMC, RFC, NOS, TLLOC, NCL o TLOC, la dispersión es mucho mayor, por lo que la detección de anomalías debe interpretarse con cautela y siempre en función del contexto del proyecto evaluado.

En conjunto, puede concluirse que los intervalos calculados son válidos como apoyo para localizar posibles valores anómalos, pero no deben entenderse como límites absolutos de calidad. Su principal utilidad está en señalar clases, métodos o paquetes que se apartan del comportamiento habitual del grupo de proyectos analizados y que, por tanto, conviene revisar con más detalle.

## Conclusión general de convergencia

De forma general, la convergencia entre Q1 y Q3 no es alta en todas las métricas ni en todos los proyectos. Esta convergencia aparece sobre todo en métricas simples, con valores bajos o muy acotados, mientras que disminuye claramente en aquellas relacionadas con el tamaño y la complejidad estructural del software. Por eso, cuanto mayor es la diferencia de escala entre proyectos, menor es la convergencia observada.

Lo mismo ocurre al comparar media aritmética y mediana. En métricas con poca dispersión, ambos valores tienden a ser próximos. Sin embargo, cuando existen valores muy altos, la media se ve desplazada hacia arriba y deja de coincidir con la mediana. Esto confirma que en este estudio la convergencia es aceptable en métricas pequeñas y homogéneas, pero limitada en métricas de tamaño, donde las diferencias entre proyectos son mucho más marcadas.
