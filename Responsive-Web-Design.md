# Responsive Web Design

## Introduction to the Responsive Web Design Challenges

Hoy en día, hay muchos tipos de dispositivos que pueden acceder a la web. Van desde grandes computadoras de escritorio hasta pequeños teléfonos móviles. Estos dispositivos tienen diferentes tamaños de pantalla, resoluciones y potencia de procesamiento. Reponsive web desing es un enfoque para diseñar contenido web responde a las restricciones de diferentes dispositivos. La estructura de la página y las reglas CSS deben ser flexibles para acomodar estas diferencias. En general, diseñe el CSS de la página para su público objetivo. Si espera que la mayor parte de su tráfico provenga de usuarios móviles, adopte un enfoque de "móvil primero". Luego agregue reglas condiciones para tamaños de pantalla más grandes. Si sus visitantes son usuarios de escritorio, diseñe para pantallas más grandes con reglas condicionales para tamaños más pequeños. CSS le brinda las herramientas para escribir diferentes reglas de estilo y luego aplicarlas según el dispositivo que muestre la página. Esta sección cubrirá las formas básicas de usar CSS para el diseño web receptivo.

### Create a Media Query

Las consultas de medios son una nueva técnica introducida en CSS3 que cambia la presentación del contenido en función de diferentes tamaños de ventana gráfica. La ventana gráfica es el área visible del usuario de una página web y es diferentes según el dispositivo utilizado para acceder al sitio.

Las consultas de medios consisten en un tipo de medio, y si ese tipo de medio coincide con el tipo de dispositivo en el que se muestra el documento, se aplican los estilos. Puede tener tantos selectores y estilo dentro de su consulta de medios como desee.

Aquí hay un ejemplo de una consulta de medios que devuelve el contenido cuando el ancho del dispositivo es menor o igual a 100px:

``@media (max-width: 100px) { /* CSS Rules */ }``

 y la siguiente consulta de medios devuelve el contenido cuando la altura del dispositivo es mayor o igual a 350px:

`` @media (min-height: 350px) { /* CSS Rules */ }´´

Recuerde, el CSS dentro de la consulta de medios se aplica solo si el tipo de medio coincide con el del dispositivo que se está utilizando.

Agregue una consulta de medios, de modo que la etiqueta p tenga un font-size de 10px cuando la altura del dispositivo sea menor o igual a 800px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/tree/master/Codes_Desing_Principles).

### Make an Image Responsive

Hacer que las imágenes respondan con CSS es realmente muy simple. En lugar de aplicar un ancho absoluto a un elemento:

`` img { width: 720px; }``

Tu puedes usar:

```
img {
  max-width: 100%;
  display: block;
  height: auto;
}
```
La propiedad ``max-width`` del 100% escala la imagen para que se ajuste al ancho de su contenedor, pero la imagen no se extenderá más que su ancho original. La configuración de la propiedad de ``display`` bloquear cambia la imagen de un elemento en línea. La propiedad de ``height`` auto mantiene la relación de aspecto original de la imagen.

Agregue reglas de estilo para la etiqueta ``img`` para que responda al tamaño de su contenedor. Debería mostrarse como un block-level, debería ajustarse al ancho total de su contenedor sin estirarse, debería mantener su relación de aspecto original.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/tree/master/Codes_Desing_Principles)

### Use a Retina Image for Higher Resolution Displays

Con el aumento de los dispositivos conectados a Internet, sus tamaños y especificaciones varían, y las pantallas que usan podrían ser diferentes externa e internamente. La densidad de píxeles es un aspecto que podría ser diferente en un dispositivo de otros y esta densidad se conoce como Pixel por pulgada (PPI) o Puntos por pulgada (DPI). La pantalla más famosa es la que se conoce como "Pantalla Retina" en la últimas computadoras portátiles Apple MacBook Pro y recientemente en las computadoras iMac. Debido a la diferencia en la densidad de píxeles entre las pantallas "Retina" y "No retina", algunas imágenes que no se han hecho con una pantalla de alta resolución en mente podrían verse "Pixeladas" cuando se muestran en una pantalla de alta resolución. La forma más simple de hacer que sus imágenes aparezcan correctamente en pantallas de alta resolución, como la "pantalla retina" de MacBook Pros es definir sus valore de ancho y alto como solo la mitad de lo que es el archivo original. Aquí hay un ejemplo de una imagen que solo usa la mitad de la altura y el ancho originales:

```
<style>
  img { height: 250px; width: 250px; }
</style>
<img src="coolPic500x500" alt="A most excellent picture">
```
Establezca el ``width`` y el ``height`` de ``img`` a la mitad de sus valores originales. En este caso, tanto la altura original como el ancho original son 200px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Desing_Principles/use-a-retina-image-for-higher-resolution-displays.html)

### Make Typography Responsive

En lugar de usar em o px para ajustar el tamaño del texto, puede usar unidades de ventana gráfica para una tipografía receptiva. Las unidades de ventana gráfica, como los porcentajes, son unidades relativas, pero se basan en elementos diferentes. Las unidades de la venta gráfica son relativas a las dimensiones de la ventana gráfica (ancho o alto) de un dispositivo, y los porcentajes son relativos al tamaño del elemento contenedor principal.

Las cuatro unidades de ventana gráfica diferentes son:

* ``vw`` ( viewport width): 10wv sería el 10% del ancho de la ventana gráfica.
* ``vh`` (viewport height): 3vh sería el 3% de la altura de la ventana gráfica.
* ``vmin`` (viewport minimum): 70vmin sería el 70% de la dimensión  más pequeña de la ventana gráfica (height o width).
* ``vmas`` (viewport maximum): 100vmax sería el 100% de la dimensión más grande de la ventana gráfica (heigth o width).

Aquí hay un ejemplo que establece una etiqueta de cuerpo al 30% del ancho de la ventana gráfica.

`` body { width: 30vw; }`` 

Establezca el width de h2 en el 80% del ancho de la vista y el ancho del párrafo como el 75% de la dimensión más pequeña de la vista.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Desing_Principles/make-typography-responsive.html)


