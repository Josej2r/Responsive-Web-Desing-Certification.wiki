# Basic CSS

## Introduction to Basic CSS

Las hojas de estilo de cascada (CSS) le dicen al navegador cómo mostrar el texto y otro contenido que escribe en HTML.

Tenga en cuenta que CSS distingue entre mayúsculas y minúsculas, así que tenga cuidado con su uso de mayúsculas. CSS ha sido adoptado por todos los principales navegadores y le permite controlar:
 * color
 * fuente
 * posicionamiento
 * espaciado
 * tamaño
 * decoraciones
 * transiciones

Hay tres formas principales de aplicar el estilo CSS. Puede aplicar estilos en línea directamente a elementos HTML con el atributo style. Alternativamente, puede colocar reglas CSS dentro de la etiquetas de style en un documento HTML. Aunque las dos primeras tienen sus casos donde se usan, la mayoría de los desarrolladores prefieren las hojas de estilo externas porque mantienen los estilos separados de los elementos HTML. Esto mejora la legibilidad y la reutilización de su código.La idea detrás de CSS es que puede usar un selector para apuntar a un elemento HTML en el DOM (Modelo de objeto de documento) y luego aplicar una variedad de atributos a ese elemento para cambiar la forma en que se muestra en la página.

En esta sección, verá cómo agregar estilos CSS a los elementos de su CatPhotoApp puede cambiarlo de texto simple a algo más.

### Basic CSS: Change the Color of Text

Ahora cambiemos el color de algunos de nuestros textos. Podemos hacer esto cambiando el style de su elemento h2. La propiedad responsable del color del texto es ``color`` que es una propiedad de style.

Así es como establecería el color de texto de su elemento h2 en azul:
``<h2 style="color: blue;">CatPhotoApp</h2>``

Tenga en cuenta que es una buena práctica finalizar las declaraciones de style en la linea con ;.

Cambiamos el color del elemento h2 a rojo.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/change-the-color-of-text.html)

### Use CSS Selectors to Style Elements

Con CSS, hay cientos de propiedades de CSS que puede usar para cambiar la apariencia de un elemento en su página.

Cuando ingresó ``<h2 style="color: red;">CatPhotoApp</h2>``, estaba diseñando ese elemento h2 individual con CSS en línea, que significa hojas de estilo en cascada.

Esa es un forma de especificar el estilo de un elemento, pero hay una mejor manera de aplicar CSS. En la parte superior de su código, cree un bloque de style como este:
```
<style>
</style>
```
Dentro de ese bloque de estilo, puede crear un selector CSS para todos los elementos h2. Por ejemplo, si desea que todos los elementos de h2 sean rojos, agregaría una regla de estilo similar a esta:
```
<style>
  h2 {
    color: red;
  }
</style>
```

Tenga en cuenta que es importante tener llaves de apertura y cierre alrededor de las reglas de estilo de cada elemento. También debe asegurarse de que la definición de estilo de su elemento esté entre las etiquetas de estilo de apertura y cierre.Finalmente asegúrese de agregar un punto y coma al final de cada una de las reglas de estilo de su elemento.

Eliminaremos el atributo de estilo del elemento h2 y en su lugar, crearemos un bloque de style CSS. Agregaremos lo necesario para convertir todos los elementos h2 en azules.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-css-selectors-to-style-elements.html)

### Use a CSS Class to Style an Element

Las clases son estilos reutilizables que se pueden agregar a elementos HTML.

Aquí hay un ejemplo de declaración de clase CSS:

```
<style>
  .blue-text {
    color: blue;
  }
</style>
```
Puede ver que hemos creado una clase CSS llamada texto azul dentro de la etiqueta <style>. Puede aplicar una clase a un elemento HTML como este: `` <h2 class="blue-text">CatPhotoApp</h2>``. Tenga en cuenta que en su elemento de estilo CSS, los nombres de clase comienzan con un punto. En el atributo de clase de los elementos HTML, el nombre de la clase no incluye el punto.

Dentro de su elemento de estilo, cambie el selector h2 a .red-text y actualice el valor de color azul a rojo. Dele a su elemento h2 el atributo de clase con un valor de 'red-text'.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-a-css-class-to-style-an-element.html)

### Style Multiple Elements with a CSS Class

Las clases le permiten usar los mismo estilos CSS en múltiples elementos HTML. Puede ver esto aplicando su clase de texto rojo al primer elemento p.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/style-multiple-elements-with-a-css-class.html)

### Change the Font Size of an Element

El tamaño de fuente se controla mediante la propiedad CSS de font-size, como esta:
```
h1 {
  font-size: 30px;
}
```
Dentro de la misma etiqueta <style> que contiene su clase red-text, cree una entrada para elementos p y configure el tamaños de fuente en 16px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/change-the-font-size-of-an-element.html)

### Set the Font Family of an Element

Puede establecer qué fuente deber usar un elemento, utilizando la propiedad font-family.

Por ejemplo, si deseas establecer la fuente de su elemento h2 en sans-serif, usaría el siguiente CSS:

```
h2 {
  font-family: sans-serif;
}
```

Haga que todos sus elementos p utilicen la fuente ``monospace``

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/set-the-font-family-of-an-element.html)

### Import a Google Font

Además de especificar fuentes comunes que se encuentran en la mayoría de los sistemas operativos, también podemos especificar fuentes web personalizadas no estándar para su uso en nuestro sitio web. Hay muchas fuentes en Internet. Para este ejemplo, nos centraremos en la biblioteca de fuentes de Google.
[Google Fonts](https://fonts.google.com/) es una biblioteca gratuita de fuentes web que puede usar en su CSS haciendo referencia a la URL fuente.

Entonces, sigamos importando y aplicando una fuente de Google (tenga en cuenta que si Google está bloqueado en su país, deberá de saltar este desafío).

Para importar una fuente de Google, puede copiar la URL de la fuente de la biblioteca de Google y luego pegarla en su HTML. Para este desafío, importaremos la fuente Lobster. Para hacer esto, copie el siguiente fragmento de código (antes del elemento de style de apertura):

``<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">``

Ahora puede usar la fuente Lobster en su CSS usando Lobster como FAMILY_NAME como en el siguiente ejemplo:

``font-family: FAMILY_NAME, GENERIC_NAME;.``

GENERIC_NAME es opcional y es una fuente alternativa en caso de que la otra fuente especifica no esté disponible. Esto está cubierto en el próximo desafío.

Los FAMILY_NAME distinguen entre mayúsculas y minúsculas y deben incluir entre comillas si hay un espacio en el nombre. Por ejemplo, necesita comillas para usar la fuente "Open Sans", pero o para usar la fuente Lobster.

Crearemos una regla CSS para font-family que use la fuente Lobster y asegúrese de que se aplicará a su elemento h2.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/import-a-google-font.html)

### Specify How Fonts Should Degrade

Hay varias fuentes predeterminadas que están disponibles en todos los navegadores. Estas familias de fuentes genéricas incluyen _monospace_, _serif_ y _sans-serif_.

Cuando una fuente no está disponible, puede indicarle al navegador que se "degrade" a otra fuente.

Por ejemplo, si desea que un elemento use la fuente Helvetica, pero se degrada a la fuente sans-serif cuando Helvetica no está disponible, debe especificarlo de la siguiente manera:

```
p {
  font-family: Helvetica, sans-serif;
}
```
Los nombres de familia de fuentes genéricas no distinguen entre mayúsculas y minúsculas. Además, no necesitan comillas porque son palabras clave de CSS.

Para comenzar, aplique la fuente monospace al elemento h2, de modo que ahora tenga dos fuentes: Lobster y monospace.

En el último desafío, importó la fuente Lobster usando la etiqueta de enlace. Ahora comente esa importación de la fuente Lobster (usando los comentarios HTML que aprendió antes) de Google Fonts para que ya no esté disponible. Observe cómo su elemento h2 se degrada a la fuente monospace.

Nota: Si tiene la fuente Lobster instalada en su computadora, no verá la degradación porque su navegador puede encontrar la fuente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/specify-how-fonts-should-degrade.html)

### Size Your ImagesPassed

CSS tiene una propiedad llamada width que controla el ancho de un elemento. Al igual que con las fuentes, usaremos px(píxeles) para especificar el ancho de la imagen.

Por ejemplo, si quisiéramos crear una clase CSS llamada _larger-image_ que diera a los elementos HTML un ancho de 500px, usaríamos:

```
<style>
  .larger-image {
    width: 500px;
  }
</style>
```
Crearemos una clase llamada _smaller-image_ y úsela para cambiar el tamaño de la imagen de modo que solo tenga 100px de ancho.

Nota: Debido a las diferencias de implementación del navegador, es posible que deba esta al 100% de zoom para pasar las pruebas en este desafío.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/size-your-images.html)

### Add Borders Around Your Elements 

Los bordes CSS, tienen propiedades como style, color y width.

Por ejemplo, si quisiéramos crear un borde rojo de 5px alrededor de un elemento HTML, podríamos usar esta clase:

```
<style>
  .thin-red-border {
    border-color: red;
    border-width: 5px;
    border-style: solid;
  }
</style>
```
Crea una clase llamada _thinck-gree-border_. Esta clase debe agregar un borde verde sólido de 10px alrededor de un elemento HTML. La aplicaremos a la foto del gato.

Recuerde que puede aplicar varias clases a un elemento utilizando su atributo class, separando cada nombre de clase por un espacio.Por ejemplo:

``<img class="class1 class2">`` 

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/add-borders-around-your-elements.html)

### Add Rounded Corners with border-radius

Tu foto de gato actualmente tiene las esquinas afiladas. Podemos redondear estas esquinas con la propiedad CSS llamada border-radius.

Puede especificar un radio de borde con píxeles. Dale a tu foto de gato un radio de borde de 10px.

Nota: Este desafío permite múltiples soluciones posibles. Por ejemplo, puede agregar border-radius a la clase .thick-green-border o a la clase .smaller-image.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/add-rounded-corners-with-border-radius.html)

### Make Circular Images with a border-radius

Además de los píxeles, también puede especificar el radio del borde utilizando un porcentaje.

Dale a tu foto de gato un radio de border-radius del 50%.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/make-circular-images-with-a-border-radius.html)

### Give a Background Color to a div Element

Puede establecer el color de fondo de un elemento con la propiedad de background-color.

Por ejemplo, si desea que el color de fondo de un elemento sea verde, lo colocaría dentro de su elemento style:

```
.green-background {
  background-color: green;
}
```

Crea una clase llamada _silver-background_ con el color de fondo silver. Asigna esta clase a tu elemento div.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/give-a-background-color-to-a-div-element.html)

### Set the id of an Element

Además de las clases, cada elemento HTML también puede tener un atributo id.

El uso de atributos de identificación tiene varios beneficios: puede usar una identificación para diseñar un solo elemento y luego aprenderá que puede usarlos para seleccionar y modificar elementos específicos con JavaScript.

Los atributos de identificación deben ser únicos. Los navegadores no harán cumplir esto, pero es una práctica muy recomendada ampliamente aceptada. Por lo tanto, no le dé a mas de un elemento el mismo atributo de identificación.

Aquí hay un ejemplo de cómo le da a su elemento h2 la identificación de cat-photo-app:

``<h2 id="cat-photo-app">``

Dale a su elemento form el id cat-photo-form

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/set-the-id-of-an-element.html)

### Use an id Attribute to Style an Element

Una cosa interesante sobre los atributos de identificación es que, al igual que las clases, puedes diseñarlos usando CSS.

Sin embargo, una identificación no es reutilizable y solo debe aplicarse a un elemento. Un id también tiene una especificidad (importancia) más alta que una clase, por lo que si ambos se aplican al mismo elemento y tienen estilos en conflicto, se aplicarán los estilos del id.

Aquí hay un ejemplo de cómo puede tomar su elemento con el atributo id de cat-photo-element y darle el color de fondo verde. En tu elemento de estilo:

```
#cat-photo-element {
  background-color: green;
}
```
Tenga en cuenta que dentro de su elemento de estilo, siempre hace referencia a clases poniendo un . delante de sus nombres. Siempre hace referencia a los identificadores poniendo un # delante de sus nombres.

Intenta darle a tu formulario, que ahora tiene el atributo id de cat-photo-form, un fondo verde.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-an-id-attribute-to-style-an-element.html)

### Adjust the Padding of an Element

Ahora dejemos de lado nuestra aplicación Cat Photo por un momento y aprendemos más sobre cómo diseñar HTML.

Es posible, que ya haya notado esto, pero todos los elementos HTML son esencialmente pequeños rectángulos.

Tres propiedades importantes controlan el espacio que rodea cada elemento HTML: padding(relleno), margin(margen) y border(borde).

El padding de un elemento controla la cantidad de espacio entre el contenido del elemento y border.

```
<style>
  .injected-text {
    margin-bottom: -25px;
    text-align: center;
  }

  .box {
    border-style: solid;
    border-color: black;
    border-width: 5px;
    text-align: center;
  }

  .yellow-box {
    background-color: yellow;
    padding: 10px;
  }

  .red-box {
    background-color: crimson;
    color: #fff;
    padding: 20px;
  }

  .blue-box {
    background-color: blue;
    color: #fff;
    padding: 10px;
  }
</style>
<h5 class="injected-text">margin</h5>

<div class="box yellow-box">
  <h5 class="box red-box">padding</h5>
  <h5 class="box blue-box">padding</h5>
</div>
```

Aquí, podemos ver el cuadro azul y el cuadro rojo están anidados dentro del cuadro amarillo. Tenga en cuenta que el cuadro rojo tiene más relleno que el cuadro azul.

Cuando aumenta el relleno del cuadro azul, aumentará la distancia (padding) entre el texto y el border que lo rodea.

Cambia el relleno de tu cuadro azul para que coincida con el del cuadro rojo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/adjust-the-padding-of-an-element.html)

### Adjust the Margin of an Element 

El elemento margin de un elemento controlo la cantidad de espacio entre el borde de un elemento y los elementos circundantes.

Aquí, podemos ver el cuadro azul y el cuadro rojo estan anidados dentro del cuadro amarillo. Tenga en cuenta que el cuadro rojo tiene un margen mayor que el cuadro azul, lo que hace que parezca más pequeño.

Cuando aumenta el margen del cuadro azul, aumentará la distancia entre su borde y los elemento circundantes.

Cambie el margen del cuadro azul para que coincida con el del cuadro rojo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/adjust-the-margin-of-an-element.html)

### Add a Negative Margin to an Element

El margen de un elemento controla la cantidad de espacio entre el borde de un elemento y los elementos circundantes.

Si establece el margen de un elemento en un valor negativo el elemento crecerá más.

Intente establecer el margen en un valor negativo, como el cuadro rojo. 

Cambie el margen del cuadro azul a -15px, para que ocupe todo el ancho horizontal del cuadro amarillo que lo rodea.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/add-a-negative-margin-to-an-element.html)

### Add Different Padding to Each Side of an Element

A veces querrás personalizar un elemento para que tenga diferentes cantidades de relleno en cada uno de sus lados.

CSS le permite controlar el relleno de los cuatro lados individuales de un elemento con las propiedades padding-top, padding-right, padding-bottom y padding-left.

Dale a la caja azul un padding de 40px en su lado superior e izquierdo, pero solo 20px en su lado inferior y derecho.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/add-different-padding-to-each-side-of-an-element.html)

### Add Different Margins to Each Side of an Element

A veces querrás personalizar un elemento para que tenga un margin diferente en cada uno de sus lados.

CSS le permite controlar el margin de los cuatro lados individuales de un elemento con las propiedades margin-top, margin-rigth, margin-bottom y margin-left.

Dale a la caja azul un margen de 40px en su lado superior e izquierdo, pero solo 20px en su lado inferior y derecho.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/add-different-margins-to-each-side-of-an-element.html)

### Use Clockwise Notation to Specify the Padding of an Element

En lugar de especificar individualmente las propiedades padding-top, padding-rigth, padding-bottom y padding-left de un elemento, puede especificarlas todas en una línea, de esta manera:
`` padding: 10px 20px 10px 20px;``

Estos cuatro valores funcionan como un reloj: top, right, bottom, left, y producirán el mismo resultado exacto que usar las instrucciones de relleno específicas para cada lado.

Use la notación en sentido horario para dar a la clase .blue-box un relleno de 40px arriba e izquierdo, pero solo 20px en su lado inferior y derecho.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-clockwise-notation-to-specify-the-padding-of-an-element.html)

### Use Clockwise Notation to Specify the Margin of an Element

Intentemos esto nuevamente, pero con margin esta vez.

En lugar de especificar las propiedades de margin-top, margin-right, margin-bottom y margin-left de un elemento individualmente, puede especificarlas todas en una línea, como está: `` margin: 10px 20px 10px 20px;``

Estos cuatro valores funcionan como un reloj: top, right, bottom, left y producirán exactamente el mismo resultado que usar las instrucciones de margin específicas del lado.

Use la notación en sentido horario para dar al elemento con clase blue-box un margen de 40px en su lado superior e izquierdo, pero solo 20px en su lado inferior y derecho.

El código con la solución lo encontramos aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-clockwise-notation-to-specify-the-margin-of-an-element.html)

### Use Attribute Selectors to Style Elements

Hemos estado agregando atributo de id o class a elementos que deseas diseñar especificamente. Estas se conocen como identificadores y selectores de clase. Hay otros selectores CSS que puede usar para seleccionar grupos personalizados de elementos para diseñar.

Saquemos nuevamente CatPhotoApp para practicar el uso de selectores CSS.

Para este desafío, utilizará el selector de atributos [ attr=value] para diseñar las casillas de verificación en CatPhotoApp. Este selector coincide y diseña elementos con un valor de atributo específico. Por ejemplo, el siguiente código cambia los márgenes de todos los elementos con el  atributo _type_ y el valor correspondiente de _radio_:

```
[type='radio'] {
  margin: 20px 0px 20px 0px;
}
```
Con el selector de atributo type, intente dar a las casillas de verificación en CatPhotoApp un margen superior de 10px y un margen inferior de 15px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-attribute-selectors-to-style-elements.html)

### Understand Absolute versus Relative Units

Los últimos desafíos establecen el margen o relleno de un elemento con píxeles. Los píxeles son un tipo de unidad de longitud, que es lo que le dice al navegador cómo dimensionar o espaciar un elemento. Además de px, CSS tiene varias opciones de unidades de longitud diferentes que puede usar.

Los dos tipos principales de unidades de longitud son absolutas y relativos. Las unidades absolutas se unen a las unidades físicas de longitud. Por ejemplo, in y mm que se refieren a pulgadas y milímetros, respectivamente. Las unidades de longitud absoluta se aproximan a la medición real en una pantalla, pero existen algunas diferencias según la resolución de la pantalla.

Las unidades relativas, como _em_ o _rem_ son relativas a otro valor de longitud. Por ejemplo, em se basa en el tamaño de la fuente de un elemento. Si lo usa para establecer la propiedad de tamaños de fuente en sí, es relativo al tamaño de fuente del elemento primario.

Nota: Hay varias opciones de unidades relativas que están vinculadas al tamaño de la ventana gráfica. Están cubiertos en la sección Responsive Web Desing Principles.

Agregue una propiedad de padding al elemento con el cuadro rojo de clase y configúrelo en 1.5em.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/understand-absolute-versus-relative-units.html)

### Style the HTML Body Element

Ahora comencemos de nuevo y hablemos sobre la herencia en CSS.

Cada página HTML tiene un elemento body.

Podemos demostrar que el elemento del cuerpo existe dándole un color de fondo negro.

Nosotros podemos hacer agregando lo siguiente a nuestro elemento style:

```
body {
  background-color: black;
}
```
El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/style-the-html-body-element.html)


### Inherit Styles from the Body Element

Ahora hemos demostrado que cada página HTML tiene un elemento de cuerpo, y que su elemento de body también se puede diseñar con CSS.

Recuerde, puede diseñar su elemento de cuerpo como cualquier otro elemento HTML, y todos los demás elementos heredarán los de estilos de su elemento cuerpo.

Primero, crea un elemento h1 con el texto Hello World.

Luego, demos a todos los elementos de su página el color verde agregando color:green, a la declaración de estilo de su elemento cuerpo.

Finalmente, dele a su elemento body el font-family de monospace, a la declaración de estilo de su elemento del cuerpo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/inherit-styles-from-the-body-element.html)

### Prioritize One Style Over Another

A veces, sus elementos HTML recibirán múltiples estilos que entran en conflicto entre si.

Por ejemplo, su elemento h1 no puede ser verde y rosa al mismo tiempo. 

Veamos qué sucede cuando creamos una clase que hace que el texto sea rosa y luego o aplicamos a un elemento. ¿Nuestra clase anulará el color del elemento body que es verde?

Cree una clase CSS llamada pink-text que le dé un color rosa al elemento. Dale al elemento h1 la clase pink-text.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/prioritize-one-style-over-another.html)

Sí se cambia el color, porque el orden de aplicar los estilos es en cascada, por tanto, como lo último que se encuentra antes de mostrar el texto Hello World es la llamada a la clase que pone el texto rosa, por tanto se pone rosa el texto.

### Override Styles in Subsequent CSS










