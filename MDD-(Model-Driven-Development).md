## El ciclo de vida dirigido por modelos
El ciclo de vida dirigido por modelos es similar al tradicional su diferencia radica en el tipo de artefactos(modelos formales comprendidos por el computador) que se crean el el proceso de desarrollo.
Tipo de modelos:
* CIMs.-Modelos con alto nivel de abstracción
* PMIs.-Modelos independientes de cualquier tecnología de implementación.
* PSMs.-Modelos que especifican el sistema en términos de construcciones
* IMs.- Modelos que representan el código fuente

En el MDD las transformaciones de modelo a modelo o código son siempre ejecutadas por herramientas, como ejemplos tenemos transformación de PSM a código y la transformación entre modelos por ejemplo de un PIM a PSM de manera automatizada lo que hace novedoso este tipo de desarrollo de software.
![Los tres pasos principales en el proceso de desarrollo MDD](https://github.com/edisao/wiki-clase01/blob/main/pasos%20del%20desarrollo%20MDD.png)

**Imagen 1**.- Los tres pasos principales en el proceso de desarrollo MDD
## Orígenes de MDD 
MDD define un nuevo paradigma para el desarrollo de software, sus principios fundamentales no constituyen realmente nuevas ideas sino que son reformulaciones y asociaciones de ideas anteriores.

**MDD** es la evolución natural de la ingeniería de software basada en modelos enriquecida mediante el agregado de transformaciones automáticas entre modelos.

## Beneficios de MDD
**Incremento en la productividad:** MDD reduce los costos de desarrollo de software mediante la generación automática del código y otros artefactos a partir de los modelos, incrementando asi la productividad de los desarrolladores. 

**Adaptación a los cambios tecnológicos:** El progreso de la tecnología hace que los componentes de software se vuelvan obsoletos rápidamente, MDD ayuda a solucionar este problema a través de una arquitectura fácil de mantener donde los cambios se implementan rápida y consistentemente, habilitando una migración eficiente de los componentes hacia las nuevas tecnologías. 

**Consistencia:** A través de la automatización MDD favorece la generación consistente de los artefactos, minimizando los errores frente a la  aplicación manual de las prácticas de codificación y diseño.

**Re-uso:** En MDD se invierte en el desarrollo de modelos y transformaciones.
Esta inversión se va amortizando a medida que los modelos y las transformaciones son re-usados. Por otra parte el re-uso de artefactos ya probados incrementa la confianza en el desarrollo de nuevas funcionalidades y reduce los riesgos ya que los temas técnicos han sido previamente resueltos.

**Mejoras en la comunicación con los usuarios:** los modelos omiten detalles de implementación que no son relevantes para entender el comportamiento lógico del sistema. Los modelos están más cerca del dominio del problema, reduciendo la brecha semántica entre los conceptos que son entendidos por los usuarios y el lenguaje en el cual se expresa la solución.

**Mejoras en la comunicación entre los desarrolladores:** Los modelos facilitan el entendimiento del sistema por parte de los distintos desarrolladores. Esto  da origen a discusiones más productivas y permite mejorar los diseños. 

**Captura de la experiencia:** las organizaciones y los proyectos frecuentemente dependen de expertos clave quienes toman las decisiones respecto al sistema. Al capturar su experiencia en los modelos y en las transformaciones, otros miembros del equipo pueden aprovecharla sin requerir su presencia. Además este conocimiento se mantiene aún cuando los expertos se alejen de la organización.

**Los modelos son productos de larga duración:** Con MDD los modelos son productos importantes que capturan lo que el sistema informático de la organización hace. Los modelos de alto nivel son resistentes a los cambios a nivel plataforma y sólo sufren cambios cuando lo hacen los requisitos del negocio.

**Posibilidad de demorar las decisiones tecnológicas:** En MDD las primeras etapas del desarrollo se focalizan en las actividades de modelado. Esto significa que es posible demorar la elección de una plataforma tecnológica específica o una versión de producto hasta más adelante cuando se disponga de información que permita realizar una elección más adecuada.