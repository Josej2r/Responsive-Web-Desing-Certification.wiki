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