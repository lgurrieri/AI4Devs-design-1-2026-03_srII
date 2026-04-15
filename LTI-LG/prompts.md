# Tool 
MS Copilot configurando con la opción de Razonamiento profundo. 

# Investigación y análisis


## Primer prompt
>Eres un experto en producto, con gran experiencia en ATS (Applicant-Tracking System).
>Dame un listado de las funcionalidades básicas de un ATS ordenándolas de mayor a menor priroridad. 
>

## Segundo prompt
>¿Qué integraciones son esenciales desde el inicio? ¿Qué opciones comerciales y open source son las más populares y que características valoran más los recruiters?
>

## Tercer prompt (creación de un PRD)
> Actúa como un Product Manager senior. Necesito un PRD para un ATS cuyo segmento objetivo son empresas medianas y organizaciones con fuerte compliance. Da un paso más allá y haz propuestas funcionales que hagan que el producto tenga características diferenciales de las opciones comerciales y Open Source para facilitar la implementación de un caso dos casos exitosos (pyme y corporación). 
>Dame el PRD en un archivo en formato markdown. 


## Cuarto prompt (descripción breve del software)
>Ahora tomando como base el PRD, elabora una descripción breve del software ATS, indicando valor añadido y ventajas competitivas. También indica cuales son sus funciones principales. 
>El nombre elegido para el producto es LTI, ten esto en cuenta en adelante. 
>Recuerda que tenemos como objetivo lograr dos casos de implementación exitosa para facilitar la penetración y posicionamiento en el mercado de ATS. )

## Quinto prompt (Refinamiento de la salida anterior y mejora de la memoria de trabajo)
>Dame el contenido en formato One-Pager comercial, pero lo que te comenté de los dos casos faro o de implementación exitosa es solo para que actualices tu memoria y lo tengas en cuenta en cada propuesta posterior que elabores. No lo pongas como parte del contenido. 

## Prmpts 6 - 12 (se intwentó genera el gráfico con mermaid, pero viendo las limitaciones, se descarta y se opta por una tabla con formato markdown)

>En base a las respuestas anteriores, elabora un diagrama lean canvas para LTI (en formato markdown) que permita entender el modelo de negocio.

>Dame el mismo contenido anterior Lean Canvas pero formateado como gráfico (estilo mermaid o similares)  que pueda insertar en un archivo markdown. 

>Reordénalo en formato canvas clásico

>Lo voy a renderizar en Github. Agrega colores tipo bloque.

>Ajusta el layout para que se pueda ver en una pantalla como la imagen que te compartí. 

>Ignora el formato mermaid y dame el contenido del lean canvas en formato markdown tabular, juega con los espacios de las filas y las columnas para asemejar el gráfico al layout que te facilité. 

>Dame todo en una sola tabla en formato markdown para pegar.

## Prompt 13 (casos de uso)
>Tomando lo elaborado en el documento PRD, selecciona los 3 casos de uso más significativos y documentalos. Además de esto, elabora un diagrama de casos de uso usando mermaid para los tres casos de uso.

## Prompt 14 (cambio al modelo planUML para casos de uso)
>Cambia el gráfico a sintaxis plantUML 

## Prompt 15 (modelo de datos)
>Eres un arquitecto con experiencia en el desarrollo y la implementación de sistemas ATS y amplios conocimientos en el modelado de datos. Elabora un DER (Diagram Entidad Relación) para el sistema LTI considerando todas para todas las entidades de negocio los atributos y relaciones. Utiliza sintaxis mermaid.

## Prompt 16 (arquitectura de alto nivel)
>Elabora un diagrama de la arquitectura para LTI considerando: 
>1.  Azure como cloud provider
>2. El patrón arquitectónico elegido es un monolito modular. 
>3. Los módulos están altamente desacoplados y cada uno cuenta con su propio esquema de base de datos 
>4. Considera y optimiza la seguridad, balanceo de carga y aprovisionamiento de contenido estático.

## Prompt 17 (diagrama C4)
>Elabora un diagrama de Arquitectura C4 de tres niveles: contexto, contenedores y componentes. Para el nivel de componente, entra en detalle solo para el monolito modular.

## Prompt 18 (refinamiento del diagrama C4)
>Reelabora los diagramas considerando esta sintaxis: https://mermaid.js.org/syntax/c4.html