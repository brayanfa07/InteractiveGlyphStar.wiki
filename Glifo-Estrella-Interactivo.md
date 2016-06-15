![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/369ed0b06f1ae86ec8ae7bfd9769215co.png)

[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/369ed0b06f1ae86ec8ae7bfd9769215co.png)

##Antecedentes, implementación y parámetros de configuración

**Antecedentes**: El diagrama de Glifo Estrella Interactivo se basa en la clase **VisualStruct** y en la clase **GlyphStar**, la cual son las que se emplean como base para generar las formas, por ejemplo, círculos, líneas, y etiquetas utilizados para la creación de los gráficos.

**Implementación**: Se crea la clase **GlyphStar**, con modificaciones de _Detalle en demanda_, _Filtrado_, _Acercamiento_ y _Corrimiento_. Como características se mencionan:

 - Ventana con un máximo de 8 glifos.
 - Cada glifo posee un área y un color definido.
 - No existe un máximo para la cantidad de rayos por glifo. Entre menos rayos se le agreguen, mejor se logran apreciar las etiquetas por rayo.
 - Un rayo representa una característica de un objeto o instancia. La proporción de cada rayo se calcula individualmente. El valor máximo de cada rayo representado por el objeto que posee mayor valor en dicha característica. 
 - Panel donde se muestra información acerca de un glifo seleccionado.
 - Panel donde se pueden realizar consultas de datos relevantes en el glifo mediante filtrado de elementos en un determinado rango, que permite realizar consultas predefinidas de una manera más rápida.

**Parámetros de configuración**

Para ejecutar la aplicación, es necesario cambiar la línea de código, tal y como aparece en la imagen.
Es decir, para ejecutar el ejemplo n, para n = {1, 2, 3}, hay que cambiar la **línea 6** en el archivo **main.pde** donde aparece

    nEjemplo = [inserte número]

![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/508010a7b3aa25c80ddf76047cc93b9eo.png)
[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/508010a7b3aa25c80ddf76047cc93b9eo.png)






[Acceso al Proyecto en *bl.ocks.org*](http://bl.ocks.org/brayanfa07/66c54eca377566390255189c96ce7f08)

[Para acceder directamente al gráfico generado para el proyecto, dar clic aquí](http://bl.ocks.org/brayanfa07/raw/66c54eca377566390255189c96ce7f08/)

**Se recomienda ejecutar la aplicación en el escritorio, debido a posibles problemas de incompatibilidad según el navegador que se utilice. En el escritorio, para la opción de seleccionar los glifos, espere 3 segundos para volver a seleccionar otro glifo y ver su detalle en demanda. En caso de tener problemas con la aplicación en el escritorio, vuelva a ejecutar el programa.**

##Para ejecutar la aplicación en el escritorio, siga los siguientes pasos:

## 1
Acceda a _bl.ocks.org_, en el enlace indicado anteriormente.

![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/e337a604db978b0564344ccf21bac7a9o.png)

[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/e337a604db978b0564344ccf21bac7a9o.png)

## 2
Descargue el proyecto en un archivo ZIP.

![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/797896ea0b24500a471dbd747dd1e473o.png)

[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/797896ea0b24500a471dbd747dd1e473o.png)

## 3
Extraiga el archivo descomprimido en una carpeta fácil de accesar o buscar en la computadora.

![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/2dff8357eeb0d544a937bb91a944655bo.png)

[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/2dff8357eeb0d544a937bb91a944655bo.png)

## 4
Cambie el nombre de la carpeta extraida por el nombre **main**.

![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/858eb3c125f012d1dcb2bab3348e14c5o.png)

[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/858eb3c125f012d1dcb2bab3348e14c5o.png)

## 5
Abra el archivo **main.pde** con el programa de Processing 3 para Windows.

![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/7ccd729e3268c08f7a5b5fc76dc207b9o.png)

[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/7ccd729e3268c08f7a5b5fc76dc207b9o.png)

## 6
Ejecute la aplicación en el botón **Sketch** -> **Ejecutar**, o click en el botón con forma de triángulo.


![Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/a536ac92de57e1ee9db9c0b6e39bdd0eo.png)

[Acceso a la imagen ampliada *aquí*](http://fotos.subefotos.com/a536ac92de57e1ee9db9c0b6e39bdd0eo.png)
