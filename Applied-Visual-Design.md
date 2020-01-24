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

Los monitores de computadores y las pantallas de dispositivos crean diferentes colores combinando cantidades de luz roja, verde y azul. Esto se conoce como el modelo de color aditivo RGB en la teoría moderna del color. El rojo, verde, y azul, se denominan colores primarios. La mezcla de dos colores primarios crean los colores secundarios cyan(G+B), magenta(R+G) y amarillo(R+G). Viste estos colores en el desafío de colores complementarios. Estos colores secundarios resultan ser el complemento del color primario no utilizado en su creación, y son opuestos a ese color primario en la rueda de colores. Por ejemplo, el magenta está hecho con ron y azul, y es complemento del verde.

Los colores terciarios son el resultado de combinar un color primario con uno de sus colores secundarios vecinos. Por ejemplo, dentro del modelo de color RGB, el rojo (primario) y el amarillo (secundario) forman el naranja (terciario). Esto agrega seis colores más a una rueda de colores simples para un total de doce.

Existen varios métodos para seleccionar diferentes colores que dan como resultado una combinación armoniosa en el diseño. Un ejemplo que puede usar colores terciarios se llama esquema de color complementario dividido. Este esquema comienza con un color base, luego lo combina con los colores adyacentes a su complemento. Los tres colores proporcionan un fuerte contraste visual en un diseño, pero son más sutiles que el uso de colores complementarios.

Aquí hay tres colores creados usando el esquema de complemento dividido:

| Color| Hex Code|
| -- | -- | 
| orange  | #FF7F00 |
| cyan | #00FFFF |
|raspberry | #FF007F |

Cambie la propiedad background-color de las clases orange, cyan y raspberry a sus colores respectivos. Asegúrese de usar los códigos hexadecimales y no los nombres de los colores.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/learn-about-tertiary-colors.html)

### Adjust the Color of Various Elements to Complementary Colors

El desafío de colores complementarios mostró que los colores opuestos en la rueda de colores pueden hacer que se vean mas vibrantes cuando se colocan lado a lado. Sin embargo, el fuerte contraste visual puede ser discordante si se usa en exceso en un sitio web, y a veces puede hacer que el texto sea más difícil de leer si se coloca en un fondo de color complementario. En la práctica, uno de los colores suele ser dominante y el complemento se utiliza para atraer la atención visual a cierto contenido de la página.

Esta página usará un tono de verde azulado (# 09A7A1) como color dominante, y su complemento naranja (# FF790E) para resaltar visualmente los botones de registro. Cambie el color de fondo del encabezado y pie de página de negro al color verde azulado. Luego cambie el color de texto h2 a verde azulado también. Finalmente, cambie el color de fondo del botón al color naranja.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-color-of-various-elements-to-complementary-colors.html)

### Adjust the Hue of a Color

Los colores tienen varias características que incluyen tono (hue), saturación (saturation) y luminosidad (lightness). CSS3 introdujo la propiedad hsl() como una forma alternativa de elegir un color al establecer directamente estas características.

__Hue__ es lo que la gente generalmente piensa como 'color'. Si imagina un espectro de colores que comienza con el rojo a la izquierda, pasando por el verde en el medio y el azul a la derecha el tono es donde se ajusta un color a lo largo de esta línea. En hsl(), hue utiliza un concepto de rueda de color en lugar del espectro, donde el ángulo del color en el círculo se da como un valor entre 0 y 360.

__Saturation__  es la cantidad de gris en un color. Un color complemente saturado no tiene gris, y un color mínimamente saturado es casi completamente gris. Esto se da como un porcentaje con 100% completamente saturado.

__Lightness__ es la cantidad de blanco o negro en un color. Se da un porcentaje que varía de 0%(negro) a 100% (blanco), donde 50% es el color normal.

Aquí hay algunos ejemplos del uso de hsl() con colores de luminosidad normal completamente saturados:

| Color| HSL|
| -- | -- | 
| red| hsl(0, 100%, 50%)|
| yellow| hsl(60, 100%, 50%) |
|green| hsl(120, 100%, 50%) |
|cyan|	hsl(180, 100%, 50%)|
|blue|hsl(240, 100%, 50%)|
|magenta|hsl(300, 100%, 50%)|

Cambie el background-color de cada elemento div en función de los nombres de la clase usando hsl(). Los tres deben tener saturación total y luminosidad normal.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-hue-of-a-color.html)

### Adjust the Tone of a Color

La opción hsl() en CSS también facilita el ajuste del tono de un color. Mezclar el blanco con un tono puro crea un tinte de ese color y agregar negro dará un tono. Alternativamente, se produce un tono al agregar gris o al teñir y sombrear. Recuerde que la 's' y la 'l' de hsl() representan saturación y luminosidad respectivamente. El porcentaje de saturación cambia la cantidad de gris y el porcentaje de luminosidad determina cuánto blanco o negro hay en el color. Esto es útil cuando tiene un tono base que le gusta, pero necesita diferentes variaciones.

Todos los elementos tiene un background-color predeterminado transparent. Nuestro elemento nav actualmente parece tener un fondo cian, porque el elemento detrás de él tiene un color de fondo establecido en cian. Agregue un color de fondo al elemento de nav para que use el mismo tono cian, pero tenga un 80% de saturación y 25% de luminosidad para cambiar su tono y sombra.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/adjust-the-tone-of-a-color.html)

### Create a Gradual CSS Linear Gradient

La aplicación de un color en elementos HTML no se limita a un tono plano. CSS proporciona la capacidad de usar transiciones de color, también conocidas como gradientes, en elementos. Se accede a esto a través de la función de linear-gradient ().

Aquí la sintaxis general:

```background: linear-gradient(gradient_direction, color 1, color 2, color 3, ...);
```
El primer argumento especifica la dirección desde la cual comienza la transición de color: puede expresar como un grado , donde 90deg hace un gradiente vertical, y 45deg está en angulo como una barra diagonal inversa. Los siguientes argumentos especifican el orden de los colores utilizados en el degrado.

Ejemplo:

```
background: linear-gradient(90deg, red, yellow, rgb(204, 204, 255));
```

Use linear-gradient() para el fondo de los elementos div y configúrelo desde una dirección de 35 grados para cambiar el color de #CCFFFF  a  #FFCCCC.

El código con la solución se encuentra aquí:[Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-a-gradual-css-linear-gradient.html)

### Use a CSS Linear Gradient to Create a Striped Element

La función repeating-linear-gradient() es muy similar a linear-gradient() con la gran diferencia de que repite el patrón de gradiente especificado repeating-linear-gradient() acepta una variedad de valores, pero para simplificar, trabajará con un valor de ángulo y valores de detención de color en este desafío.

El valor del ángulo es la dirección del gradiente. Las paradas de color son como valores de ancho que marcan dónde tienen lugar una transición, y se dan con un porcentaje o una cantidad de píxeles.

En el ejemplo mostrado en el editor de código, el gradiente comienza con el color amarillo a 0px que se combina con el segundo color azul a 40px de distancia desde el inicio. Dado que la siguiente parada de color también está en 40px, el gradiente cambia inmediatamente al tercer color verde, que a su vez se funde con el cuarto valor de color rojo, ya que está a 80px del comienzo del gradiente.

Por este ejemplo, es útil pensar que el color se detiene como pares donde cada dos colores se mezclan.

``0px [yellow -- blend -- blue] 40px [green -- blend -- red] 80px``

Si los valores de detención de cada dos colores son el mismo color, la fusión no se nota porque está entre el mismo color, seguido de una transición difícil al siguiente color, por lo que terminas con rayas.

Haga franjas cambiando el repeating-linear-gradient() para usar un ángulo de gradiente de 45 grados, luego configure las dos primeras paradas de color en amarillo y finalmente las dos paradas de segundo color en negro.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-a-css-linear-gradient-to-create-a-striped-element.html)

### Create Texture by Adding a Subtle Pattern as a Background Image

Una forma de agregar textura e interés a un fondo y hacer que se destaque más es agregar un patrón sutil. La clave es el equilibrio, ya que no desea que el fondo se destaque demasiado y se quite del primer plano. La propiedad background admite la funcion url(), para vincular una imagen de la textura o patrón elegido. La dirección del enlace está entre comillas dentro del paréntesis.

Usando la url de https://cdn-media-1.freecodecamp.org/imgr/MJAkxbh.png , configure el fondo de toda la página con el selector de cuerpo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-texture-by-adding-a-subtle-pattern-as-a-background-image.html)

### Use the CSS Transform scale Property to Change the Size of an Element

Para cambiar la escala de un elemento CSS tiene la propiedad ``transform`` , junto con su función ``scale()``. El siguiente ejemplo de código duplica el tamaños de todos los elementos de p en la página:

```
p {
  transform: scale(2);
}
```
Aumente el tamaño del elemento con la id ball2 a 1.5 veces su tamaño original.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-css-transform-scale-property-to-change-the-size-of-an-element.html)

### Use the CSS Transform scale Property to Scale an Element on Hover

La propiedad transform tiene una variedad de funciones que le permiten scale, move, rotate, skew, etc tus elementos. Cuando se usa con la pseudo-clase :hover que especifican un cierto estado de un elemento, la propiedad de transform puede agregar fácilmete interactividad a sus elemento.

Aquí hay un ejemplo para escalar los elementos del p a 2.1 veces su tamaño original cuando un usuario pasa el mouse por encima de ellos:

```
p:hover {
  transform: scale(2.1);
}
```
Nota: la aplicación de una transformación a un elemento, div también afectará a los elementos secundarios contenido en el div.

Agregue una regla CSS para el estado de desplazamiento del div y use la propiedad de transformación para escala el elemento div a 1.1 veces su tamaño original cuando un usuario se desplaza sobre él.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-css-transform-scale-property-to-scale-an-element-on-hover.html)

### Use the CSS Transform Property skewX to Skew an Element Along the X-Axis

La siguiente función de la propiedad transform es skewX(), que sesga el elemento seleccionado a lo largo de su eje X (horizontal) en un grado dado. 

El siguiente código sesga el elemento del párrafo en -32 grados a lo largo del eje X.

```
p {
  transform: skewX(-32deg);
}
```
Incline el elemento con id bottom a lo largo del ejeX con 24 grados utilizando la propiedad transform.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-css-transform-property-skewx-to-skew-an-element-along-the-x-axis.html)

### Use the CSS Transform Property skewY to Skew an Element Along the Y-AxisPassed

Dado que la función skewX() sesga el elemento seleccionado a lo largo del eje X en una grado dado, no es sorprendente que la propiedad skewY() sesgue un elemento a lo largo del eje Y (vertical).

Incline el elemento con la id top -10 grados a lo largo del eje Y utilizando la propiedad de transform.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-the-css-transform-property-skewy-to-skew-an-element-along-the-y-axis.html)

### Create a Graphic Using CSS

Al manipular diferentes selectores y propiedades, puede crear formar interesantes. Uno de los más fáciles de probar es una forma de luna creciente. Para este desafío, debe trabajar con la propiedad box-shadow que establece la sombra de un elemento, junto con la propiedad border-radius que controla la redondez de las esquina del elemento.

Creará un objeto redondo y transparente con una sombra nítida ligeramente desplazada hacia un lado: la sombra será la fomra de luna que ve.

Para crear un objeto redondo, la propiedad radio del borde debe establecerse en un valor de 50%.

Puede recordad de un desafío anterior que la propiedad de box-shadow toma valores para offset-x, offset-y, blur-radius, spread-radius y un valor de color en ese orden. Los valores de desenfoque y radio de propagación son opcionales.

Manipule el elemento cuadrado en el editor para crear la forma de luna. Primer, cambie el color de fondo a transparente, luego configura la propiedad de border-radius a 50% para hacer la forma circular. Finalmente, cambie la propiedad box-shadow para establecer el offset-x en 25px, el offset-y en 10px y el blur-radius a o y el spread-radius a 0 y color azul.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-a-graphic-using-css.html)

### Create a More Complex Shape Using CSS and HTML

Una de las formas más populares del mundo es la forma del corazón, y en este desafío crearás una usando CSS puro. Pero primero, debe comprender los pseudo-elements ::before y ::after. Estos pseudo-elements se usan para agregar algo antes o después de un elemento seleccionado. En el siguiente ejemplo, un pseudo-elements ::before se usa para agregar un rectángulo a un elemento con el corazón de la clase heart:

```
.heart::before {
  content: "";
  background-color: yellow;
  border-radius: 25%;
  position: absolute;
  height: 50px;
  width: 70px;
  top: -50px;
  left: 5px;
}
```

Para que los pseudo-elements ::before y ::after funcionen correctamente, deben tener una propiedad ``content`` definida. Esta propiedad generalmente se usa para agregar cosas como una foto o texto al elemento seleccionado. Cuando los pseudo-elements ::before y ::after se usan par hacer formas, la propiedad de content se requiere pero se establece en cadena vacía. En el ejemplo anterior, el elemento con la clase heart tiene un pseudo-element antes que produce un rectángulo amarillo con altura y ancho de 50px y 70px, respectivamente. Este rectángulo tiene esquinas redondeadas debido a su radio de borde del 25% y se coloca absolutamente a 5px desde la izquierda y 50px por encima de la parte superior del elemento.

Transforma el elemento en la pantalla en un corazón. En el heart::after del selector, cambie el background-color a rosa y el border-radius a 50%.

A continuación, oriente el elemento heart (solo heart) y complete la propiedad de transform. Use la función rotate() con -45 grados.

Finalmente, en el selector heart::before, establezca su propiedad content como una cadena vacía.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-a-more-complex-shape-using-css-and-html.html)

### Learn How the CSS @keyframes and animation Properties Work

Para animar un elemento, debe conocer las propiedades de animación y la regla @keyframe. Las propiedades de animación controlan cómo debe comportarse la animación y la regla @keyframes controla lo que sucede durante esa animación. Hay ocho propiedades de animación en total. Este desafío lo mantendrá simple y cubrirá los dos más importantes, primero:

``animation-name`` establece el nombre de la animación, que luego es utilizada por ``@keyframes`` para indicarle a CSS qué reglas van con qué animaciones.

``animation-duration`` establece el periodo de tiempo para la animación.

``@keyframes`` es cómo especificar exactamente qué sucede dentro de la animación a lo largo de la duración. Esto se hace dando propiedades CSS a "frames" durante la animación, con porcentajes que van del 0% al 100%. Si compara esto con una película, las propiedades CSS para 0% es cómo se muestra el elemento en la escena de apertura. Las propiedades CSS para el 100% es cómo aparece el elemento al final, justo antes de que se acumulen los créditos. Luego, CSS aplica la magia para hacer la transición del elemento durante la duración dada para representar la escena. Aquí hay un ejemplo para ilustrar el uso de @keyframes y las propiedades de animación:

```
#anim {
  animation-name: colorful;
  animation-duration: 3s;
}

@keyframes colorful {
  0% {
    background-color: blue;
  }
  100% {
    background-color: yellow;
  }
}
```
Para el elemento con la id anima, el fragmento de código anterior establece el nombre de la animación en colorful y establece la duración de la animación en 3 segundos. Luego, la regla @keyframes se vincula a las propiedades de animación con el nombre colorful. Establece el color en azul al comienzo de la animación (0%) que pasará a amarillo al final de la animación (100%). No está limitado a solo las transiciones de principio a fin, puede establecer propiedades para el elemento para cualquier porcentaje entre 0% y 100%.

Cree una animación para el elemento con la id rect, estableciendo el nombre de la animación en rainboe y animation-duration en 4 segundos. A continuación, declare una regla @keyframes y establezca el background-color al principio en azul, la mitad de la animación en verde y el final de la animación en amarillo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/learn-how-the-css-keyframes-and-animation-properties-work.html)

### Use CSS Animation to Change the Hover State of a Button

Puede usar CSS @keyframes para cambiar el color de un botón en su estado de desplazamiento.

Aquí hay un ejemplo de cómo cambiar el ancho de una imagen al pasar el raton:

```
<style>
  img:hover {
    animation-name: width;
    animation-duration: 500ms;
  }

  @keyframes width {
    100% {
      width: 40px;
    }
  }
</style>

<img src="https://bit.ly/smallgooglelogo" alt="Google's Logo" />
```
Tenga en cuenta que ms significa milisegundos, donde 1000ms es igual a 1s.

Use CSS @keyframes para cambiar el backgroud-color del elemento botón para que se convierta en # 4791d0 cuando un usuario se desplaza sobre él. La regla @keyframes solo debe tener una entrada para el 100%.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-css-animation-to-change-the-hover-state-of-a-button.html)

### Modify Fill Mode of an Animation

Eso es genial, pero aún no funciona bien. Observe cómo se restablece la animación después de que hayan pasado 500ms, lo que hace que el botón vuelva al color original. Desea que el botón permanezca resaltado.

Esto se puede hacer configurando la propiedad ``animation-fill-mode`` en ``forward``. El modo ``animation-fill-mode`` especifica el estilo aplicado a un elemento cuando la animación ha finalizado. Puedes configurarlo así:

`` animation-fill-mode: forwards;``

Establezca la propiedad animation-fill-mode del button:hover a forward para que el botón permanezca resaltado cuando un usuario pase el mouse sobre él.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/modify-fill-mode-of-an-animation.html)

### Create Movement Using CSS Animation

Cuando los elementos tienen una position, fixed (específica) o relative, las propiedades de desplazamiento CSS right, left, top y bottom se pueden usar en las reglas de animación para crear movimiento.

Como se muestra en ejemplo a continuación, puede empujar el elemento de arriba a abajo configurando la propiedad top a 50% y keyframe a 50px, pero configurándolo en 0px para el primer frame 0% y el ultimo 100%.

```
@keyframes rainbow {
  0% {
    background-color: blue;
    top: 0px;
  }
  50% {
    background-color: green;
    top: 50px;
  }
  100% {
    background-color: yellow;
    top: 0px;
  }
}
```

Agregue un movimiento horizontal a la animación div. Usando la propiedad left, y agregue a la regla @keyframes para que empiece a 0px en 0%, se mueva 25px para 50% y acabe en -25px para 100%. No reemplace la propiedad top en el editor, la animación debe tener movimiento vertical y horizontal.

El código con la animación se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-movement-using-css-animation.html)

### Create Visual Direction by Fading an Element from Left to Right

Para este desafío, cambiará la opacidad de un elemento animado para que se desvanezca gradualmente a medida que llega al lado derecho de la pantalla.

En la animación mostrada, el elemento redondo con el el fondo degrado se mueve hacia la derecha por la marca del 50% de la animación según la regla @keyframes.

Apunte el elemento con id ball y agregue la propiedad opacity establecida 0.1 al 50%, para que el elemento se desvanezca a medida que se mueve hacia la derecha.

El código con la solución se encuentra aquí:[Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/create-visual-direction-by-fading-an-element-from-left-to-right.html)

### Animate Elements Continually Using an Infinite Animation Count

Los desafíos anteriores cubrían cómo usar algunas de las propiedades de animación y la regla de @keyframes. Otra propiedad de animación es el animation-iteration-count , que le permite controlar cuantas veces le gustaría recorrer la animación. Aquí un ejemplo:

``animation-iteration-count: 3;``

En este caso, la animación se detendrá después de ejecutarse 3 veces, pero es posible hacer que la animación se ejecute continuamente estableciendo ese valor en infinito.

Para mantener la bola rebotando a la derecha en bucle continuo, cambie la propiedad animation-iteration-count a infinite.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/animate-elements-continually-using-an-infinite-animation-count.html)

### Make a CSS Heartbeat using an Infinite Animation Count

Aquí hay un ejemplo más de animación continua con la propiedad animation-iteration-count que usa el corazón que diseño en un desafío anterior.

La animación de un segundo de latidos consta de dos piezas animadas. Los elementos de heart (incluidos :before y :after ) se animan para cambiar el tamaño utilizando la propiedad de transform y el fondo de div para cambiar su color utilizando la propiedad background.

Mantenga el corazón latiendo agregando la propiedad animation-iteration-count tanto para la clase back como la clase heart y establezca el valor en infinito. Los selectores heart:before y heart:after no necesita ninguna propiedad de animación.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/make-a-css-heartbeat-using-an-infinite-animation-count.html)

### Animate Elements at Variable Rates

Hay una variedad de formas de alternar las tasas de animación de elementos animados de manera similar. Hasta ahora, esto se ha logrado aplicando una propiedad de animation-iteration-count y estableciendo reglas @keyframes.

Para ilustrar, la animación de la derecha consta de dos estrellas que disminuyen en tamaño y opacidad en la marca del 20% en la regla @keyframes, que crea la animación centelleante. Puede cambiar la regla @keyframes para uno de los elementos para que las estrellas parpadeen a diferentes velocidades.

Modifique la tasa de animación para el elemento de clase llamado star-1 cambiando su regla @keyframes al 50%.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/animate-elements-at-variable-rates.html)

### Animate Multiple Elements at Variable Rates

En el desafío anterior, cambió las tasas de animación para dos elementos animados de manera similar al modificar sus reglas de @keyframes. Puede lograr el mismo objetivo manipulando la animation-duration de varios elementos.

En la animación que se ejecuta en el editor de código, hay tres estrellas en el cielo que parpadean a la misma velocidad en un bucle continuo. Para que parpadeen a diferentes velocidades, puede establecer la propiedad de animation-duration en diferente valores para cada elemento.

Establezca la animation-duration de los elementos con las clases star-1, star-2 star-3 en 1s, 0.9s y 1.1s respectivamente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/animate-multiple-elements-at-variable-rates.html)

### Change Animation Timing with Keywords

En las animaciones CSS, la propiedad animation-timing-function controla la rapidez con que un elemento animado cambia durante la duración de la animación. Si la animación es un automóvil que se mueve desde el punto A al punto B en un tiempo determinado (tu animation-duration), la animation-timing-function dice cómo el automóvil acelera y desacelera en el transcurso de la conducción.

Hay varias palabras clave predefinidas disponibles para opciones populares. Por ejemplo, el valor predeterminado _ease_, que comienza lento se acelera en el medio y luego se desacelera nuevamente al final. Otras opciones incluyen _ease-out_, que es rápida el principio y luego se relentiza, la _ease-in_ que es lenta al principio, luego se acelera al final o _linear_  que aplica una velocidad de animación constante en todo momento.

Para los elementos con id ball1 y ball2 agregue una animation-timing-function a cada uno, y establezca #ball1 para linear y #ball2 para ease_out. Observe la diferencia entre cómo se mueven los elementos durante la animación pero terminan juntos ya que comparten la misma animation-duration de 2 segundos.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/change-animation-timing-with-keywords.html)

### Learn How Bezier Curves Work

El último desafío introdujo la propiedad animation-timing-function y algunas palabras clave que cambian la velocidad de una animación durante su duración. CSS ofrece una opción diferente a las palabras clave que proporciona un control aún más fino sobre cómo se desarrolla la animación mediante el uso de curvas Bezier.

En las animaciones CSS, las curvas Bezier se usan con la función cubic-bezier. La forma de la curva representa cómo se desarrolla la animación. La curva vive en un sistema de coordenadas 1 por 1. El eje X de este sistema de coordenadas es la duración de la animación (piense en ella como una escala de tiempo), y el eje Y es el cambio en la animación.

La función cubic-bezier consta de cuatro puntos principales que se encuentran en esta cuadricula 1 por 1: p0, p1, p2 y p3. p0 y p3 están configurados para usted : son los puntos iniciales y final que siempre se ubican respectivamente en el origen (0,0) y (1,1). Establece los valores x e y para los otros dos puntos, y donde los coloca en la cuadrícula dicta la forma de la curva para que la animación siga. Esto se hace en CSS declarando los valores x e y de los puntos "ancho" p1 y p2 en la forma: (x1, y1, x2, y2). Reuniendo todo esto, aquí hay un ejemplo de una curva Bezier en código CSS:

``animation-timing-function: cubic-bezier(0.25, 0.25, 0.75, 0.75);``

En el ejemplo anterior, los valores x e y son equivalentes para cada punto (x1=0.25=y1 y x2=0.75=y2), que si recuerda de la clase de geometría , da como resultado una línea que se extiende desde el origen hasta el punto (1, 1). Esta animación es un cambio lineal de un elemento durante la duración de una animación, y es lo mismo que usar la palabra clave linear. En otras palabras, cambia a una velocidad constante.

Para el elemento con la id ball1, cambie el valor de la propiedad de timing-function de linear a su valor equivalente con la función cubic-bezier. Use los valores de puntos dados en el ejemplo anterior.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/learn-how-bezier-curves-work.html)

### Use a Bezier Curve to Move a Graphic

Un desafío anterior discutió la palabra clave ease-out que describe un cambio de animación que se acelera primero y luego se ralentiza al final de la animación. A la derecha, se demuestra que la diferencia entre la palabra clave ease-out y la palabra clave linear. Se pueden lograr progresiones de animación similares a ease-out mediante el uso de una función de curva Bezier cúbica personalizada.

En general, cambiar los puntos de anclaje p1 y p2 impulsa la creación de diferentes curvas de Bezier, que controlan cómo progresa la animación a través del tiempo. Aquí hay un ejemplo de una curva de Bezier que usa valore para imitar el estilo de ease-out.

`` animation-timing-function: cubic-bezier(0, 0, 0.58, 1);``

Recuerde que todas las funciones cubic-bezier comienzan con p0 en (0,0) y terminan con p3 en (1,1). En este ejemplo, la curva se mueve más rápido a través del eje Y (comienza en 0, va al valor p1 y de 0, luego va al valor p2 y de 1) que se mueve a través del X (0 para comenzar, luego 0 para p1, hasta 0.58 para p2). Como resultado, el cambio en el elemento animado progresa más rápido que el tiempo de la animación para ese segmento. Hacia el final de la curva, la relación entre el cambio en los valores x e y se invierte: el valor y se muve de 1 a 1 (sin cambio), y los valores x se mueven de 0.58 a 1, haciendo que los cambios de animación avancen más lentamente en comparación con la duración de la animación.

Para ver el efecto de esta curva de Bezier en acción, cambie la animation-timing-function de la animación con id red a cubic-bezier con valores de x1, y1, x2, y2 establecidos respectivamente a 0, 0, 0.58, 1. Esto hará que ambos elementos progresen a través de la animación de manera similar.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/use-a-bezier-curve-to-move-a-graphic.html)

### Make Motion More Natural Using a Bezier Curve

Este desafío anima un elemento para replicar el movimiento de una pelota que esta siendo malabarizada. Los desafíos anteriores cubrían las curvas Bezier, linear y ease-out,  sin embargo ninguna de ellas representa el movimiento de malabarismo con precisión. Necesita personalizar una curva de Bezier para esto.

La animation-timing-function se repite automáticamente en cada fotograma clave cuando animation-iteration-count se establece en infinito. Dado que hay una regla de fotogramas establecida en la mitad de la duración de la animación (al 50%), da como resultado dos progresiones de animación idénticas en el movimiento hacia arriba y hacia abajo de la pelota.

La siguiente curva cubica de Bezier simula un movimiento de malabarismo:

`` cubic-bezier(0.3, 0.4, 0.5, 1.6);`` 

Observe que el valor de y2 es mayor que 1. Aunque la curva de Bezier cúbica está asignada en un sistema de coordenadas 1 por 1 , y solo puede aceptar valores x de 0 a 1, el valor y se puede establecer en números mayores que uno. Esto da como resultado un movimiento de rebote que es ideal para simular la bola de malabarismo.

Cambie el valor de animation-timing-function del elemento con id green a una cubic-bezier con los valores de x1, y1, x2, y2 establecidos respectivamente en 0.311, 0.441, 0.444, 1.649.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Visual_Design/make-motion-more-natural-using-a-bezier-curve.html)






























