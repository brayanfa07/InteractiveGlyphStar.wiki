##Antecedentes, implementación y parámetros de configuración

**Antecedentes**: La clase GlyphStar se basa en la clase **VisualStruct**, la cual es la que se emplea como base para generar las formas, por ejemplo, círculos, líneas, etiquetas, entre otros.

**Implementación**: Se crea la clase **GlyphStar**. Como características se mencionan:

 - Ventana con un máximo de 8 glifos.
 - Cada glifo posee un área y un color definido.
 - No existe un máximo para la cantidad de rayos por glifo. Entre menos rayos se le agreguen, mejor se logran apreciar las etiquetas por rayo.
 - Un rayo representa una característica de un objeto o instancia. La proporción de cada rayo se calcula individualmente. El valor máximo de cada rayo representado por el objeto que posee mayor valor en dicha característica. 

**Parámetros de configuración**

Para ejecutar la aplicación, es necesario cambiar las líneas de código, tal y como aparece en la imagen.
Es decir, para ejecutar el ejemplo n, para n = {1, 2, 3}, hay que cambiar las líneas donde aparece

    rayos = rayos[inserte número]

    estrellas = estrellas[inserte número]

    valores = valores[inserte número]
