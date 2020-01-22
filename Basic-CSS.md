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

¡Nuestra clase de de "texto rosa" anuló la declaración de CSS de nuestro elemento body! 

Acabamos de demostrar que nuestras clases anularán del CSS del elemento del cuerpo. Entonces, la siguiente pregunta lógica es, ¿qué podemos hacer para anular nuestra clase de texto rosa?

Cree una clase CSS adicional llamado blue-text que le de a un elemento el color azul. Asegúrese de que esté debajo de su declaración de clase pink-text.

Aplique la clase de blue-text a su elemento h1 además de su clase pink-text y veamos cuál gana.

La aplicación de múltiples atributo de clase a un elemento HTML se realiza con un espacio entre ellos como este:
`` class="class1 class2"`` 

Nota: No importa en qué orden se enumeren las clases en el elemento HTML.

Sin embargo, el orden de las declaraciones de clase en la sección style es lo importante. La segunda declaración siempre tendrá prioridad sobre la primera. Debido a que .blue-text se declara segundo, anula los atributos de .pink-text.

El texto con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/override-styles-in-subsequent-css.html)

### Override Class Declarations by Styling ID Attributes

Acabamos de demostrar que los navegadores leen CSS de arriba a abajo en el orden de su declaración. Eso significa que, en caso de conflicto, el navegador utilizará la declaración CSS que haya pasado última. Tenga en cuenta que si incluso hubiéramos puesto blue-text antes que pink-text en la clases de nuestro elemento h1, aun se vería el orden de la declaración y no el orden de su uso.

Pero aún no hemos terminado. Hay otras formas en que puede anular CSS.¿recuerdas los atributos de identificación?

Anulemos sus clases de texto, y hagamos que su elemento h1 se naranja, dándole una identificación y luego estilizando esa identificación. 

Dele a su elemento h1 el atributo de orange-text. Recuerde, que los estilos de identificación se ven así:

```
#brown-text {
  color: brown;
}
```
Nota: No importa si declara este CSS encima o debajo de la clase de texto rosa, ya que el atributo id siempre tendrá prioridad.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/override-class-declarations-by-styling-id-attributes.html)

### Override Class Declarations with Inline Styles

Por lo tanto, hemos demostrado que las declaraciones de id anulan las declaraciones de clase, independientemente de dónde se declaren en el elemento de estilo CSS.

Hay otras formas en que puede anular CSS. ¿Recuerdas los estilos en línea?

Use un estilo en línea para tratar de hacer que nuestro elemento h1 sea blanco. Recuerde, en los estilos de línea se ve así:

``<h1 style="color: green;">``

Deje las clases de texto azul y rosa en su elemento h1.

El código con la solución esta aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/override-class-declarations-with-inline-styles.html)

### Override All Other Styles by using Important

¡Hurra! Acamos de demostrar que los elementos estilos en línea anularán todas las declaraciones CSS en su elemento de estilo.

Pero espera. Hay una ultima forma de anular CSS. Este es el método más poderos de todos. Pero antes de hacerlo, hablemos sobre por qué querrías anular CSS.

En muchas situaciones, usará bibliotecas CSS. Estos pueden anular accidentalmente su propio CSS. Por lo tanto, cuando necesite asegurarse de que un elemento tenga CSS específico, ¡puede usarlo!.

Volvamos a nuestra declaración de clase pink-text. Recuerda que nuestra clase fue anulada por las siguientes declaraciones de identificación y estilos en línea.

Agreguemos la palabra _!important_ a la declaración de color de su elemento  en pink-text, para asegurarnos al 100% de que su elemento h1 será rosa. 

Un ejemplo de cómo hacer esto es:

`` color: red !important;``

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/override-all-other-styles-by-using-important.html)

### Use Hex Code for Specific Colors

¿Sabías que hay otras formas de representar colores en CSS?. Una de estas formar se llama código hexadecimal o código hexadecimal para abreviar.

Usualmente usamos decimales, o números de base 10, que usan los símbolos de 0 a 9 para cada dígito. Los hexadecimales son número de base 16. Esto significa que usa dieciséis símbolos distintos. Al igual que los decimales, los símbolos de 0-9 representan los valores de cero a nueve. Entonces A, B, C, D, E, F representan los valores de diez a quince. En total de 0 a F puede representar un dígito hezadecimal, lo que nos da un total de 16 valore posibles. Puede encontrar más información sobre número [hexadecimales](https://en.wikipedia.org/wiki/Hexadecimal)

En CSS, podemos usar 6 dígitos hexadecimales para representar colores, dos para los componenentes rojo (R), verde(G) y azul(B). Por ejemplo, #000000 es negro y también es el valor más bajo posible. Puede encontrar más información sobre el sistema RGB de colores [aquí](https://en.wikipedia.org/wiki/RGB_color_model).

```
body {
  color: #000000;
}
```
Remplace la palabra black en el color de fondo del elemento body por su representación de código hexadecimal, #000000.

El código con la solución se encuentra aquí [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-hex-code-for-specific-colors.html)

### Use Hex Code to Mix Colors

Para revisar, los códigos hexadecimales usan 6 dígitos para representar colores, dos para rojo, dos para verde y dos para azul.

De estos tres colores puros, podemos variar las cantidades de cada uno para crear más de 16 millones de otros colores.

Por ejemplo, el naranja es rojo puro, mezclado con algo de verde y sin azul. El código sería #FFA500.

El dígito 0 es el número más bajo en el código hexadecimal y representa una ausencia total de color.

El dígito F el número más alto en el código hex y representa el máximo brillo posible.

Remplace el color en palabras de style, por sus códigos hex correctos.

* Dodger Blue -> #1E90FF
* Green -> #00FF00
* Orange -> #FFA500
* Red -> #FF0000

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-hex-code-to-mix-colors.html)

### Use Abbreviated Hex Code

Muchas personas se sientes abrumadas por las posibilidades de más de 16 millones de colores. Y es difícil recordad el código hexadecimal. Afortunadamente, puedes acortarlo.

Por ejemplo, el código hexadecimal rojo #FF00000 se puede acortar a #F00. Esta forma abreviada da un dígito para cada color principal.

Esto reduce el número total de colores posibles a alrededor de 4000. Pero los navegadores interpretarán #FF0000 y #F00 como el mismo color.

Adelante, intente usar los códigos hexadecimales abreviados para colorear los elementos correctos.
* cyan #0FF
* green #0F0
* red #F00
* fuchsia #F0F

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-abbreviated-hex-code.html)

### Use RGB values to Color Elements

Otra forma de representar colores en CSS es mediante el uso de valores RGB.

El valor RGB para el negro se ve así: `` rgb(0, 0, 0)``

El valor RGB para el blanco se ve así: `` rgb(255, 255, 255)``

En lugar de usar seis dígitos hexadecimales como lo hace con el código hexadecimal, con RGB espcifica el brillo de cada color un número entre 0 y 255.

Si hace los cálculos, los dos dígitos para un color equivalen a 16 veces 16, lo que nos da 256 valores totales. Entonces, RGB, que comienza a contar desde cero, tiene exactamente el mismo número de valore posibles que el código hexadecimal.

Aquí hay un ejemplo de cómo cambiaría el fondo del cuerpo a naranja usando su código RGB.

```
body {
  background-color: rgb(255, 165, 0);
}
```
Reemplacemos el código hexadecimal en el color de fondo de nuestro elemento del cuerpo con el valor RGB para negro: rgb(0, 0, 0).

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-rgb-values-to-color-elements.html)

### Use RGB to Mix Colors

Al igual que con el código hexadecimal, puede mezclar colores en RGB utilizando combinaciones de diferentes valores.

Reemplace los códigos hexadecimales en nuestro elemento style con sus valores RGB.

* blue -> rgb(0, 0, 255)
* red -> rgb(255, 0, 0)
* orchid -> rgb(218, 112, 214)
* sienna -> rgb (160, 82, 45)

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-rgb-to-mix-colors.html)

### Use CSS Variables to change several elements at once

Las _Variables_ CSS son una forma poderosa de cambiar muchas propiedades de estilo CSS a la vez cambiando solo un valor.

Siga las instrucciones a continuación para ver cómo cambiar solo tres valores puede cambiar el estilo de muchos elementos.

En la clase _penguin_ cambie el valor negro a gris, y el valor gris a blanco y el valor amarillo a naranja.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-css-variables-to-change-several-elements-at-once.html)

### Create a custom CSS Variable

Para crear una variable CSS, solo necesita asignarle un nombre con dos guiones y asignarle un valor como este:

``--penguin-skin: gray;``

Esto creará una variable llamada _--penguin-skin_ y le asignará el valor de gris. Ahora puede usar esa variable en otra parte de su CSS para cambiar el valor de otros elementos a gris.

En la clase penguin, cree un nombre de variable --pengiun-skin y dele un valor de gris.

El código con la solución esta aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/create-a-custom-css-variable.html)

### Use a custom CSS Variable

Después de crear su variable, puede asignar su valor a otras propiedades CSS haciendo referencia al nombre que le dio.

`` background: var(--penguin-skin);```

Esto cambiará el fondo de cualquier elemento que esté apuntado a gris porque ese es el valor de la variable --penguin-skin. Tenga en cuenta que los estilos no se aplicarán a menos que los nombres de las variables coincidan exactamente.

Aplique la variable --penguin-skin a la propiedad de background de fondo de las clases penguin-top, penguin-bottom, right-hand y left-hand.

El código con la solución se encuentra aquí:[Downloand](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-a-custom-css-variable.html)

### Attach a Fallback value to a CSS Variable

Al usar su variable como un valor de propiedad CSS, puede adjuntar un valor de reserva al que su navegador volverá si la variable dada no es válida.

Nota: este respaldo no se usa para aumentar la compatabilidad del navegador , y no funcionara en los navegadores IE. Más bien, se usa par que el navegador tenga un color para mostrar si no puede encontrar su variable.

Así es como lo haces:

`` background: var(--penguin-skin, black);``

Esto establecerá el fondo en negro si su variable  no se configuró. Tenga en cuenta que esto puede ser útil para la depuración.

Parece que hay un problema con las variables suministradas a las clases .penguin-top y .penguin-bottom. En lugar de corregir el error tipográfico, agregue un valor de reserva de negro a la propiedad de background de las clases .peguin-top y .penguin-bottom.

En código con la solución se encuentra aquí.[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/attach-a-fallback-value-to-a-css-variable.html)

### Improve Compatibility with Browser Fallbacks

Cuando trabaje con CSS, es probable que se encuentre con problemas de compatibilidad del navegador en algún momento es por eso que es importante proporcionar retrocesos del navegador para evitar posibles problemas.

Cuando su navegador analiza el CSS de una página web, ignora las propiedades que no reconoce o no admite. Por ejemplo, si usa una variable CSS para asignar un color de fondo en un sitio, Internet Explorer ignorará el color de fondo porque no admite variables CSS. En ese caso, el navegador usará cualquier valor que tenga para esa propiedad. Si no puede encontrar ningún otro valor establecido para esa propiedad, volverá al valor predeterminado, generalmente no es ideal.

Esto significa que si deseas proporcionar un respaldo del navegador, es tan fácil como proporcionar otro valor más ampliamente compatible inmediatamente antes de su declaración. De esa manera, un navegador más antiguo tendrá algo en que recurrir, mientras que un navegador más nuevo interpretará cualquier declaración que venga más tarde en la cascada.

Parece que se está utilizando una variable para establecer el color de fondo de la clase .red-box. Mejoremos la compatibilidad de nuestro navegador agregando otra declaración existente y establezcamos su valor en rojo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/improve-compatibility-with-browser-fallbacks.html)

### Inherit CSS Variables

Cuando crea una variable, está disponible para su uso dentro del selector en el que la crea. También está disponible en cualquiera de los descendientes de ese selector. Esto sucede porque las variables CSS se heredan, al igual que las propiedades ordinarias.

Para hacer uso de la herencia, las variables CSS a menudo se definen en el elemento _:root_.

_:root_ es un selector de pseudo-clase que coincide con el elemento raíz del documento, generalmente el elemento html. Al crear sus variables en :root, estarán disponibles globalmente y se puede acceder desde cualquier otro selector en la hoja de estilo.

Defina una variable llamada --penguin-belly en el :root y dele el valor de rosa. Luego puede ver que la variables se hereda y que todos los elementos secundarios que la utilizan obtienen fondos de color rosa. 

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/inherit-css-variables.html)

### Change a variable for a specific area

Cuando cree sus variables en :root, establecerán el valor de esa variable para toda la página.

Luego puedes sobrecribir estas variables configurándolas nuevamente dentro de un elemento específico.

Cambia el valor de --penguin-belly a blanco en la clase penguin.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/change-a-variable-for-a-specific-area.html)

### Use a media query to change a variable

Las variables CSS pueden simplificar la forma en que usa las consultas de medios.

Por ejemplo, cuando su pantalla es más pequeña o más grande que el punto de interrupción de la consulta de medios, puede cambiar el valor de una variable y aplicará su estilo donde sea que se use.

En el selector :root la consulta media query, cambielo para que se redefina el tamaño de la matriz y se le asigne un valor de 200px. Además, redefina --penguin-skin y dele un valor de negro. Luego, cambie el tamaño de la vista previa para ver este cambio en accion.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_CSS/use-a-media-query-to-change-a-variable.html)




















