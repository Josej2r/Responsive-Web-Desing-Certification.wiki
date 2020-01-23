# Applied Visual Design 

## Introduction to the Applied Visual Design Challenges

 El diseño visual en el desarrollo web es un tema amplio. Combina tipografía, teoría del color, gráficos, animación y diseño de página para ayudar a transmitir el mensaje de un sitio. La definición de buen diseño es un tema bien discutido, con muchos libros sobre el tema.

En un nivel básico, la mayoría del contenido web proporcional información al usuario. El diseño visual de la página puede influir en su presentación y en la experiencia del usuario. En el desarrollo web, HTML da estructura y semántica al contenido de una página, y CSS controla el diseño y la apariencia de la misma.

Esta sección cubre algunas de las herramientas básicas que los desarrolladores usan crear sus propios diseños visuales.


### Create Visual Balance Using the text-align Property

Esta sección del plan de estudios se centra en el diseño visual aplicado. El primer grupo de desafíos se basa en el diseño de la tarjeta dada para mostrar una serie de principios básicos.

El texto es a menudo una gran parte del contenido web. CSS tiene varias opciones cobre cómo alinearlo con la propiedad de ``text-align``.

``text-align: justify;`` hace que todas las líneas de texto, excepto la última línea, coincidan con los bordes izquierdo y derecho del cuadro de línea.

``text-align: center;`` centra el texto.

`` text-align: right; alinea el texto a la derecha.

``text-align: left;`` es el que esta por defecto, alinea el texto a la izquierda.

Alinee el texto de la etiqueta h4, que dice "Google", con el centro. Luego justifique la etiqueta de párrafo que contiene información sobre cómo se fundó Google.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-visual-balance-using-the-text-align-property.html)

### Adjust the Width of an Element Using the width Property

Tu puedes especificar el ancho de un elemento utilizando la propiedad de ancho en CSS. Los valores se pueden dar en unidades de longitud relativa (em), unidades de longitud abosoluta (px) o como un porcentaje de su elemento padre que contiene. Aquí hay un ejemplo que cambia el ancho de una imagen a 220px:

```
img {
  width: 220px;
}
```
Agregue una propiedad de ancho a toda la tarjeta y configúrela en un valor absoluto de 245px. Use la clase fullcard para seleccionar el elemento.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-width-of-an-element-using-the-width-property.html)

### Adjust the Height of an Element Using the height Property

Puede especificar la altura de un elemento utilizando la propiedad height en CSS, similar a la propiedad width. Aquí hay un ejemplo que cambia la altura de una imagen a 20px:

```
img {
  height: 20px;
}
```
Agregue una propiedad de height a la etiqueta h4 y configúrela en 25 px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-height-of-an-element-using-the-height-property.html)

### Use the strong Tag to Make Text BoldPassed

Para poner el texto en negrita , puede usar la etiqueta ``<strong>``. Esto a menudo se usa para llamar la atención sobre el texto y simbolizar que es importante. Con la etiqueta stong, el navegador aplicar el CSS de font-weight:bold; al elemento.

Envuelva "Stanford University" con la etiqueta strong, dentro de la etiqueta p.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-strong-tag-to-make-text-bold.html)

### Use the u Tag to Underline Text

Para subrayar el texto, puede usar la etiqueta u. Esto se usa a menudo para indicar que una sección de texto es importante o algo para recordar. Con la etiqueta u, el navegador aplica el CSSde text-decoration: underline; al elemento.

Envuelva el texto "Ph.D students" con la etiqueta u.

Intenta evitar usar la etiqueta u cuando pueda confundirse con un enlace. Las etiquetas de anclaje también tienen un formato subrayado predeterminado.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-u-tag-to-underline-text.html)

### Use the em Tag to Italicize Text

Para enfatizar el texto, puede usar la etiqueta ``<em>``. Esto muestra el texto en cursiva, ya que el navegador aplica el CSS font-style: italic; al elemento.

Envuelva el contenido del párrafo con la etiqueta em para darle énfasis.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-em-tag-to-italicize-text.html)

### Use the s Tag to Strikethrough Text

Para tachar texto, que es cuando una línea horizontal atraviesa los caracteres, puede usar la etiqueta ``<s>``. Muestra que una sección de texto ya no es valida. Con etiqueta s, el navegador aplica el CSS de text-decoration: line-through; al elemento.

Envuelva con la etiqueta s el texto "Google" del la etiqueta h4 y luego agregue la palabara Alphabet al lado, que no debe tener el formato tachado.

El texto con el código se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-s-tag-to-strikethrough-text.html)

### Create a Horizontal Line Using the hr Element

Puede usar la etiqueta ``<hr>`` para agregar una línea horizontal a lo ancho de su elemento contenedor. Esto se puede usar para definir un cambio en el tema o para separar visualmente grupos de contenido.

Agregue una etiqueta hr debajo del h4 que contiene el título de la tarjeta.

Nota: en HTML, hr es una etiqueta de cierre automático y por lo tanto, no necesita una etiqueta de cierre separada.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-a-horizontal-line-using-the-hr-element.html)

### Adjust the background-color Property of Text

En lugar de ajustar su fondo general o el color del texto para que el primer plano sea fácilmente legible, puede agregar un background-color al elemento que contiene el texto que desea enfatizar. Estes desafío usa rgba() en lugar de códigos hexadecimales o rgb().

```
rgba stands for:
r = red
g = green
b = blue
a = alpha/level of opacity
```
Los valores RGB pueden variar de 0 a 255. El valor alfa puede variar de 1, que es completamente opaco o color sólido, a 0, que es completamente transparente o claro. rgba() es excelente para usar en este caso, ya que le permite ajustar la opacidad. Esto significa que no tiene que bloquear completamente al fondo.

Usará background-color : rgba(45, 45, 45, 0.1) para este desafío. Produce un color gris oscuro que es casi transparente dado el bajo color de opacidad de 0.1.

Para que el texto se destaque más, ajuste el backgroun-color del h4 al valor dado rgba().

También para el h4, elimine la propiedad de height y agregue padding de 10px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-background-color-property-of-text.html)

### Adjust the Size of a Header Versus a Paragraph Tag

El tamaño de fuente de las etiquetas de encabezado (h1 a h6) generalmente debe ser mayor que el tamaño de fuente de las etiquetas de párrafo. Esto facilita que el usuario entienda visualmente el diseño y el nivel de importancia de todo en la página. Utiliza la propiedad  font-size para ajustar el tamaño del texto en un elemento.

Para hacer que el encabezado sea significativamente más grande que el párrafo cambie el tamaño de fuente de la etiqueta h4 a 27px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-size-of-a-header-versus-a-paragraph-tag.html)

### Add a box-shadow to a Card-like Element

La propiedad box-shadow aplica una o más sombras a un elemento.

La propiedad box-shadow toma valores para:

  * offset-x (qué tan lejos empujar la sombra horizontalmente).
  * offset-y (qué tan lejos empujar la sombra verticalmente).
  * blur-radius.
  * spread-radius.
  * color.
en ese orden.

Los valores de blur y spread son opcionales.

Se pueden crear varias sombras de cuadro utilizando comas para separar las propiedades de cada elemento de cuadro de sombra.

Aquí hay un ejemplo de CSS para crear múltiples sombras con algo de desenfoque (blur), en colores negros en su mayoría transparentes:

``box-shadow: 0 10px 20px rgba(0,0,0,0.19), 0 6px 6px rgba(0,0,0,0.23);`` 

El elemento ahora tiene una identificacion de thumbnail. Con este selector ,use los valores de CSS del ejemplo anterior para colocar una sombra de cuadra en la tarjeta.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/add-a-box-shadow-to-a-card-like-element.html)

### Decrease the Opacity of an Element

La propiedad opacity en CSS se utiliza para ajustar la opacidad o, por lo contrario la transparencia de un elemento.

```
*  Un valor de 1 es opaco, que no es transparente en absoluto.
*  Un valor de 0.5 es medio transparente.
*  Un valor de 0 es completamente transparente.
```

El valor dado se aplicará a todo el elemento ya sea imagen con cierta transparencia, o los colores de primer plano y fondo para un bloque de texto.

Establezca la opacidad de las etiquetas de link en 0.7 para seleccionarlas.

En código con el texto se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/decrease-the-opacity-of-an-element.html) 

### Use the text-transform Property to Make Text Uppercase

La propiedad de text-transform en CSS se usa para cambiar la apariencia del texto. Es una forma conveniente de asegurarse de que el texto en una página web aparezca de manera consistente, sin tener que cambiar el contenido de texto de los elementos HTML reales.

La siguiente tabla muestra cómo los diferentes valores de text-transform cambian el texto de ejemplo "Transform me"

| Value | Result |
| -- | -- | 
| `` lowercase``  | "transform me" |
| ``uppercase`` | "TRANSFORM ME" |
| ``capitalize`` | "Transform Me" |
| `` initial`` | Use the default value|
| ``inherit`` | Usa el valor del  text-transform padre|
| `` none`` | __Default:__ usa el texto original |

Transforme el texto h4 en mayúsculas utilizando la propiedad text-transform.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-text-transform-property-to-make-text-uppercase.html)

### Set the font-size for Multiple Heading Elements

La propiedad font-size se utiliza para especificar qué tan grande es el texto en un elemento dado. Esta regla se puede usar para múltiples elementos para crear consistencia visual del texto en una página. En este desafío, establecerá los valores para todas las etiquetas h1 a h6 para equilibrar los tamaños encabezado.
* Set the font-size of the h1 tag to 68px.
* Set the font-size of the h2 tag to 52px.
* Set the font-size of the h3 tag to 40px.
* Set the font-size of the h4 tag to 32px.
* Set the font-size of the h5 tag to 21px.
* Set the font-size of the h6 tag to 14px.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/set-the-font-size-for-multiple-heading-elements.html)

### Set the font-weight for Multiple Heading Elements

Establece el font-size de cada etiqueta de encabezado en el último desafío, aquí ajustara el font-weight.

La propiedad de font-weight  establece qué tan grueso o delgado son los caracteres en una sección de texto.

* Set the font-weight of the h1 tag to 800.
* Set the font-weight of the h2 tag to 600.
* Set the font-weight of the h3 tag to 500.
* Set the font-weight of the h4 tag to 400.
* Set the font-weight of the h5 tag to 300.
* Set the font-weight of the h6 tag to 200.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/set-the-font-weight-for-multiple-heading-elements.html)

### Set the font-size of Paragraph Text

La propiedad font-size en CSS no se limita a los encabezados, se puede aplicar a cualquier elemento que contenga texto.

Cambie el valor de propiedad font-size para el párrafo a 16px para que sea más visible.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/set-the-font-size-of-paragraph-text.html)

### Set the line-height of Paragraphs

CSS ofrece la propiedad line_height (interlineado) para cambiar la altura de cada línea en un bloque de texto. Como su nombre indica, cambia la cantidad de espacio vertical que obtiene cada línea de texto.

Agregue la propiedad line-height a la etiqueta p y configúrela en 25px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/set-the-line-height-of-paragraphs.html)

### Adjust the Hover State of an Anchor Tag

Este desafío tocará el uso de pseudo-clases. Una pseudoclase es una palabra clave que se puede agregar a los selectores para seleccionar un estado específico del elemento.

Por ejemplo, el estilo de una etiqueta de anclaje se puede cambiar para su estado de :hover pseudo-class . Aquí está el CSS para cambiar el color de la etiqueta de anclaje a rojo durante su estado de desplazamiento.

```
a:hover {
  color: red;
}
```
El editor de código tiene una regla CSS para diseñar todas las etiquetas en negro. Agregue una regla que para cuando el usuario pase el mouse sobre una etiqueta , el color sea azul.

El código con la solución esta aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-hover-state-of-an-anchor-tag.html)

### Change an Element's Relative Position

CSS trata cada elemento HTML como su propio cuadro, que generalmente se conocoe como el  CSS Box Model. Los Block-level comienzan automáticamente en una nueva línea (piense en encabezados, párrafos y divisiones) mientras que los elementos en línea se ubican dentro de contenido circundante (como imágenes o tramos). El diseño predeterminado de los elementos de esta manera se denomina normal flow de un documento, pero CSS ofrece la propiedad de position para anularlo.

Cuando la posición de un elemento se establece en ``relative``, le permite especificar cómo CSS debe moverlo en relación de la página. Se empareja con las propiedades de offset  de CSS de ``left`` or ``rigth`` y ``top`` o ``bottom``. Estos indican cuántos píxeles, porcentajes o ems alejan el elemento de donde se encuentra normalmente. El siguiente ejemplo aleja el párrafo 10px de la parte inferior:

``` 
p {
  position: relative;
  bottom: 10px;
}
```
Cambiar la posición de un elemento a relativo no lo elimina del flujo normal; otros elementos a su alrededor todavía se comportan como si ese elemento estuviera en su posición predeterminada.
Nota: El posicionamiento le brinda mucha flexibilidad y poder sobre el diseño visual de una página. Es bueno recordad que no importa la posición de los elementos, el marco HTML subyacente debe estar organizado y tener sentido cuando se lee de arria a abajo. Así es como los usuarios con discapacidad visual (que dependen de dispositivos de asistencia como lectores de pantalla) acceden a su contenido.

Cambie la position de h2 a relative, y use un desplazamiento CSS para moverlo a 15px de la parte superior de donde se encuentra en el flujo normal. Observe que no hay impacto en las posiciones de los elementos h1 y p circundantes.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/change-an-elements-relative-position.html)

### Move a Relatively Positioned Element with CSS Offsets

Los desplazamientos CSS de top, bottom, left y right, le indican al navegador que tan lejos debe desplazarse un elemento en relación con el lugar donde se ubicaría en el flujo normal del documento. Esta desplazando un elemento lejos de un punto dado, lo que lo aleja del lado referenciado (efectivamente, la dirección opuesta). Como viste en el último desafío, el uso del desplazamiento superior movió el h2 hacia abajo. Del mismo modo, el uso de un desplazamiento hacia la izquierda mueve el elemento hacia la derecha.

Use el desplazamiento CSS para mover h2 15px hacia la derecha y 10px hacia arriba.

El código se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/move-a-relatively-positioned-element-with-css-offsets.html)

### Lock an Element to its Parent with Absolute Positioning

La siguiente opción para la propiedad de position es _absolute_, lo que bloque el elemento en su lugar en relación con su contenedor principal. A diferencia de la posición relativa, esto elimina el elemento del flujo normal del documento, por lo que los elementos circundantes lo ignoran. Las propiedades de desplazamiento CSS (top, bottom, left y right) se utilizan para ajustar la posición.

Un matiz con posicionamiento absoluto es que estará bloqueado en relación con su ancestro posicionado más cercano. Si olcida agregar una regla de posición al elemento principal, (esto generalmente se hace usando position:relative,) el navegar seguirá buscando la cadena y , en última instancia, la etiqueta del cuerpo por defecto.

Bloque el elemento #searchbar en la parte superior derecha de su sección padre declarando su posición como absoluta. Déle compensaciones superior y derecha de 50px cada una.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/lock-an-element-to-its-parent-with-absolute-positioning.html)

### Lock an Element to the Browser Window with Fixed Positioning

El siguiente esquema de diseño que ofrece CSS es la posición ``fixed`` que es un tipo de posicionamiento absoluto que bloquea un elemento relativo a la ventana del navegador. Similar al posicionamiento absoluto, se usa con las propiedades de desplazamiento de CSS y también elimina el elemento del flujo normal del documento. Otros elementos ya no "se dan cuenta" de dónde está ubicado, lo que puede requerir algunos ajustes de diseño en otro lugar.

Una diferencia entre ``fixed`` y ``absolute`` es que un elemento con una posición fija no se moverá cuando el usuario se desplace.

La barra de navegación en el código está etiquetada con una identificación de navbar. Cambie su posición a fija y desplace 0 px desde la parte superior y 0px desde la izquierda. Después de agregar el código, desplace por la ventana de vista previa para ver cómo se mantiene la navegación en su lugar.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/lock-an-element-to-the-browser-window-with-fixed-positioning.html)

### Push Elements Left or Right with the float Property

La siguiente herramienta de posicionamiento en realidad no utiliza la posición, sino que establece la propiedad ``float`` de un elemento. Los elementos flotantes se eliminan del flujo normal de un documento y se empujan hacia la izquierda o hacia la derecha del elemento principal que lo contiene. Se usa comúnmente con la propiedad ``width`` para especificar cuanto espacio horizontal requiere el elemento flotante.

El marcado dado funcionará bien como un diseño de dos columnas, con la section y los aside elementos uno al lado del otro. Dale al elemento #left un item float a la izquierda y al elemento right un float a la derecha.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/push-elements-left-or-right-with-the-float-property.html)

### Change the Position of Overlapping Elements with the z-index Property

Cuando los elementos se posicionan para superponerse (es decir, usando position:absolute , relative, fixed, sticky), el elemento que aparece más adelante en el marcado HTML, por defecto, aparecerá en la parte superior de los otros elementos. Sin embargo, la propiedad z-index puede especificar el orden de cómo se apilan los elementos uno encima del otro. Debe ser un número entero, y los valores más altos para la propiedad de z-index de un elemento lo mueven más alto en la pila que aquellos con valores más bajos.

Agregue una propiedad z-index al elemento con el nombre de la clase first (el rectángulo rojo) y configúrelo en un valor de 2 para que cubra el otro elemento (rectángulo azul).

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/change-the-position-of-overlapping-elements-with-the-z-index-property.html)

### Center an Element Horizontally Using the margin Property

Otra técnica de posicionamiento es centrar un elemento de bloque horizontalmente. Una forma de hacerlo es establecer su margin en un valor de auto.

Este método también funciona para imágenes. Las imágenes son elementos en línea de forma predeterminada, pero se pueden cambiar para bloquear cuando configura la propiedad de visualización para bloquear.

Centre el div en la página agregando una propiedad de margin con un valor de auto.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/center-an-element-horizontally-using-the-margin-property.html)

### Learn about Complementary Colors

La teoría del color y su impacto en el diseño es un tema profundo y solo los aspectos básicos están cubiertos en los siguientes desafíos. En un sitio web, el color puede llamar la atención sobre el contenido, evocar emociones o crear armonía visual. El uso de diferentes combinaciones de colores realmente puede cambiar el aspecto de un sitio web, y se puede pensar mucho en elegir una paleta de colores que funcione con su contenido.
La rueda de colores es una herramienta útil para visualizar cómo los colores se relacionan entre sí: es un círculo donde los tonos similares son vecinos y los tonos diferentes están más separados. Cuando dos colores están opuestos entre sí en la rueda, se denominan colores complementarios. Tienen la característica de que si se combinan, se "cancelan" entre sí y crean un color gris. Sin embargo, cuando se colocan lado a lado, estos colores aparecen más vibrantes y producen un fuerte contraste visual.

Algunos ejemplos de colores complementarios con sus códigos hexadecimales son:

```
red (#FF0000) and cyan (#00FFFF)
green (#00FF00) and magenta (#FF00FF)
blue (#0000FF) and yellow (#FFFF00)
```
Esto es diferente al modelo de colores RYB obsoleto que a muchos de nosotros nos enseñaron en la escuela, que tienen diferentes colores primarios y complementario. La teoría moderna del color utiliza el modelo aditivo RGB (como en una pantalla de computadora) y el modelo sustractivo CMY (K) (como en la impresión) Lea [aquí](https://en.wikipedia.org/wiki/Color_model)para obtener más información sobre este tema complejo.

Hay muchas herramientas de selección de color disponibles en línea que tienen la opción de encontrar el complemento de un color.

Nota: Para todos los desafíos de color: el uso del color puede ser una forma poderosa de agregar interés visual a una página. Sin embargo, el color solo no debe usarse como la única forma de transmitir información importante porque los usuarios con discapacidad visual pueden no comprender ese contenido. Este problema se tratará con más detalle en los desafíos de Accesibilidad Aplicada.

Cambie la propiedad, background-color de las clases blue y yellow a sus respectivos colores. Observe cómo los colores se ven diferentes uno al lado del otro en comparación con el fondo blanco.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/learn-about-complementary-colors.html)

### Learn about Tertiary Colors














