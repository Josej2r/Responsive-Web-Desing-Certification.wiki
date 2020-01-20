# Basic HTML and HTML5

## Introducción a HTML y HTML 5
HTML o HyperText Markup Language, es un lenguaje de marcas usado para describir la estructura de una página web.Utiliza una sintaxis o notación especial para organizar y proporcionar información sobre la página al navegador. Los elementos generalmente tienen etiquetas de apertura y cierre que rodean y dan significado al contenido.Por ejemplo, hay diferentes opciones de etiqueta para colocar alrededor del texto para mostrar si es un encabezado, un párrafo o una lista

Por ejemplo:
```
<h1>Top level heading: Maybe a page title</h1>

<p>A paragraph of text. Some information we would like to communicate to the viewer. This can be as long or short as we would like.</p>

<ol>
  <li>Number one on the list</li>
  <li>Number two</li>
  <li>A third item</li>
</ol>
```
Se convierte en:
<h1>Top level heading: Maybe a page title</h1>

<p>A paragraph of text. Some information we would like to communicate to the viewer. This can be as long or short as we would like.</p>

<ol>
  <li>Number one on the list</li>
  <li>Number two</li>
  <li>A third item</li>
</ol>

La parte de hipertexto de HTLM proviene de los primeros días de la Web y su caso de uso original. Las páginas generalmente contenían documentos estáticos que contenían referencia a otros documentos.Estas referencias contenían enlaces de hipertexto utilizados por el navegador para navegar al documento de referencia para que el usuario pudiera leer el documento de referencia sin tener que buscarlo manualmente.

A medida que las páginas web y las aplicaciones web se vuelven más complejas, el Consorcio W3 actualiza la especificación HTML para garantizar que una página web se pueda mostrar de manera mas confiable en cualquier navegador. La última versión de HTML es HTML5.

En esta sección presenta cómo usar elementos HTML para dar estructura y significado a su contenido web.

Primero, comenzará creando una página web simple usando HTML. Puede editar el código es su editor de texto.

Tenemos el siguiente código: 
```
<h1>Hello</h1>
```
¿Qué es un elemento HTML?
La mayoría de elementos HTML tienen una etiqueta de apertura y una etiqueta de cierre. Las etiquetas de apertura son así:
```<h1>``` y la de cierre ```</h1>```.
La única diferencia entre las etiquetas de apertura y cierre es la barra diagonal después del corchete de apertura de una etiqueta de cierre.

### Say Hello to HTML Elements

La salida de este código sería [Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/say-hello-to-html-elements.html):
<h1>Hello World</h1>

### Headline with the h2 Element

En las próximas lecciones, crearemos una aplicación web de fotos de gatos HTML5 pieza por pieza.
El elemento h2 que agregaremos, se traduce como un encabezado de nivel dos.
Este elemento le dice al navegador sobre la estructura de su sitio web. Los elementos h1 a menudo se usan para los encabezados principales, mientras que los elementos h2 generalmente se usan para los subtítulos. También hay elementos h3,h4,h5 y h6 para indicar diferentes niveles de subtítulos.

El código sería [Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/headline-with-the-h2-element.html):
```
<h1>Hello World</h1>
<h2> CatPhotoApp </h2>
```
### Inform with the Paragraph Element
Los elementos p son el elemento predefinido para el texto en párrafo en los sitios web, p es la abreviatura de párrafo.

Creamos un elemento p tal que: ```<p>I'm a p tag!</p>```
El código sería:

Y su salida [Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/inform-with-the-paragraph-element.html):
<h1>Hello World</h1>
<h2>CatPhotoApp</h2>
<p>Hello Paragraph</p>

### Fill in the Blank with Placeholder Text

Los desarrolladore web usan tradicionalmente el texto _lorem ipsum text_ como texto de marcador de posición. Este texto se extrae de un famoso pasaje de Cicerón de la antigua Roma.
El texto _Lorem ipsum_ ha sido utilizado como texto de marcador de posición por las máquinas de escribir desde el siglo XVI, y esta tradición continúa en la web.
Bueno, cinco siglos es lo suficientemente largo. Como estamos contruyendo una CatPhotoApp, usemos algo llamado _" texto de kitty ipsum"_
Vamos a sustituir el código que teníamos en el elemento párrafo, quedando tal que así:
```<h1>Hello World</h1>

<h2>CatPhotoApp</h2>

<p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>
```
El código se encuentra aquí -> [Donwload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/fill-in-the-blank-with-placeholder-text.html)

### Uncomment HTML
Comentar es una forma de dejar comentarios para otros desarrolladores dentro de su código sin afectar el resultado resultante que se muestra al usuario final.
Comentar también es una forma conveniente de hacer que el código esté inactivo sin tener que eliminarlo por completo.
Los comentarios en HTML se abre con ```<!--``` y se cierra con ```-->```
Disponemos des este código al que le tenemos que quitar la parte comentada.[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/uncomment-html.html)
```<!--
<h1>Hello World</h1>

<h2>CatPhotoApp</h2>

<p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>
-->
```
### Comment out HTML
Recuerde que para comenzar un comentario, debe usar ``` <!--```y para finalizar ```-->```

Ahora vamos a comentar los elementos h1 y p mientras que vamos a dejar sin comentar el elemento h2.

El código lo podemos encontrar aquí [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/comment-out-html.html)

### Delete HTML Elements 

Nuestro teléfono no tiene mucho espacio vertical. Eliminemos los elementos innecesarios para que podamos comenzar a construir nuestra CatPhotoApp. 
Así que vamos a eliminar el elemento h1.

El código lo podemos encontrar aquí [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/delete-html-elements.html)

### Introduction to HTML5 Elements

HTML presenta etiquetas HTML más descriptivas. Estas incluyen: main, footer, nav, vide, article, section y otras.
Estas etiquetas dan una estructura descriptiva a su HTML, hacen que su HTML sea más fácil de leer y ayuda con la optimización del motor de búsqueda (SEO) y accesibilidad. La etiqueta HTML5 principal ayuda a los motores de búsqueda y a otros desarrolladores a encontrar el contenido principal de su página.
Ejemplo de uso de un elemento main, con dos elementos secundarios anidados en su interior:

```
<main> 
  <h1>Hello World</h1>
  <p>Hello Paragraph</p>
</main>
```

Vamos a crear un segundo elemento p después del ya existente con el siguiente texto _Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched._
A continuación, crearemos un elemento main y anidaremos los dos elementos p dentro.

El código de solución lo podemos encontrar aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/introduction-to-html5-elements.html)

### Add Images to Your Website 
Puede agregar imágenes a su sitio web utilizando el elemento img y señalar la URL de una imagen específica utilizando el atributo src.

Un ejemplo de esto sería:
```<img src="https://www.your-image-source.com/your-image.jpg">```

Tenga en cuenta que los elementos img se autocierran.

Todos los elementos img deben tener un atributo alt. El texto dentro de un atributo alt se utiliza para lectores de pantalla para mejorar la accesibilidad y se muestra si la imagen no se carga.
Sí la imagen es puramente decorativa, se recomienda utilizar un atributo alt vacío.
Idealmente, el atributo alt no debe contener caracteres especiales a menos que sea necesario.

Agreguemos un atributo alt a nuestro ejemplo img anterior.

```
<img src="https://www.your-image-source.com/your-image.jpg" alt="Author standing on a beach with two thumbs up.">
```

Intentemos agregar una imagen a nuestro sitio web:

Inserte una etiqueta img, después del elemento main. Ahora configure el atributo src para que apunte a esta url: https://bit.ly/fcc-relaxing-cat

Finalmente, no olvide dar a su imagen un texto alternativo.

El código de solución lo podemos encontrar aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/add-images-to-your-website.html)

### Link to External Pages with Anchor Elements

Puedes usar elementos a (anchor ancla) para vincular a contenido fuera de su página web.

Un elemento a necesita un dirección de destino llamada atributo href. También necesitan texto de anclaje. Aquí un ejemplo.

``` <a href="https://freecodecamp.org">this links to freecodecamp.org</a> ```

Luego, su navegador mostraré el texto _this links to freecodecamp.org_ como un enlace en el que puede hacer clic. Y ese enlace lo llevará a la dirección web  https://www.freecodecamp.org 

Vamos a crear un elemento a que se vincule a http://freecatphotoapp.com y que tengo como texto de anclaje "cat photos".

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/link-to-external-pages-with-anchor-elements.html)

### Link to Internal Sections of a Page with Anchor Elements

Los elementos a (anchor) también se pueden usar para crear enlaces internos para saltar a diferentes secciones dentro de una página web.
Para crear un enlace interno, asigne el atributo href un símbolo # más el valor del atributo id para el elemento al que se desea vincular internamente, generalmente más abajo en la página.Luego debe agregar el mismo atributo de identificación al elemento al que se está vinculando. Una identificación es un atributo que describe de forma exclusiva un elemento.

A continuación se muestra un ejemplo de un enlace de anclaje interno y su elemento de destino:

```
<a href="#contacts-header">Contacts</a>
...
<h2 id="contacts-header">Contacts</h2>
```

Cuando los usuarios hacen clic en el enlace Contactos, serán llevados a la sección de la página web con el elemento del encabezado Contactos.

Ahora vamos a trabajar con el siguiente código:
```
<h2>CatPhotoApp</h2>
<main>

  <a href="http://freecatphotoapp.com" target="_blank">cat photos</a>

  <img src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back.">

  <p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff. Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched. Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>
  <p>Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched. Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff. Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>
  <p>Meowwww loved it, hated it, loved it, hated it yet spill litter box, scratch at owner, destroy all furniture, especially couch or lay on arms while you're using the keyboard. Missing until dinner time toy mouse squeak roll over. With tail in the air lounge in doorway. Man running from cops stops to pet cats, goes to jail.</p>
  <p>Intently stare at the same spot poop in the plant pot but kitten is playing with dead mouse. Get video posted to internet for chasing red dot leave fur on owners clothes meow to be let out and mesmerizing birds leave fur on owners clothes or favor packaging over toy so purr for no reason. Meow to be let out play time intently sniff hand run outside as soon as door open yet destroy couch.</p>

</main>

<footer>Copyright Cat Photo App</footer>
```

Vamos a cambiar nuestro enlace externo a un enlace interno, cambiando el atributo href a "#footer" y el texto de "cat photos" a "Jump to Bottom"
Eliminamos el atributo target="_blank" de la etiqueta de a, ya que esto hace que el documento vinculado se abra en una nueva pestaña.
Luego agregue un atributo de identificación con un valor de "footer" al elemento <footer> en la parte inferior de la página.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/link-to-internal-sections-of-a-page-with-anchor-elements.html)

### Nest an Anchor Element within a Paragraph

Puedes anidar enlaces dentro de otros elementos de texto

```<p>
  Here's a <a target="_blank" href="http://freecodecamp.org"> link to freecodecamp.org</a> for you to follow.
</p> 
```

Analicemos el ejemplo: el texto normal está envuelto en el elemento p: `` <p> Here's a ... for you to follow. </p> `` Lo siguiente es el elemento de anclaje a que requiere etiqueta de cierre: `` <a> ... </a> `` target es un atributo de etiqueta de anclaje que especifica dónde abrir el enlace y el valor "_blank" especifica para abrir el enlace en una nueva pestaña, href es un atributo que contiene la dirección URL del enlace:
`` <a href="http://freecodecamp.org"> ... </a> `` El texto, "link to freecodecamp.org", dentro del elemento llamado anchor text, mostrará un enlace para hacer clic:
``<a href=" ... ">link to freecodecamp.org</a>`` El resultado final del ejemplo se verá así:
<p>
  Here's a <a target="_blank" href="http://freecodecamp.org"> link to freecodecamp.org</a> for you to follow.
</p>

Ahora anide el elemento a existente dentro de un nuevo elemento p (justo después del elemento principal). El nuevo párrafo debe tener un texto que diga "View more cat photos", donde "cat photos" es un enlace, y el resto del texto es sin formato.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/nest-an-anchor-element-within-a-paragraph.html)

### Make Dead Links Using the Hash Symbol

A veces, desea agregar elementos a , a su sitio web antes de saber dónde se vincularán.
Esto también es útil cuando está cambiando el comportamiento de un enlace usando JavaScript, del cual aprenderemos más adelante.

Lo que vamos a hacer es: el valor actual del atributo href es un enlace que apunta a "http://freecatphotoapp.com" Reemplazamos el valor del atributo href con un #, también conocido como símbolo hash para crear un enlace muerto. Por ejemplo: `` href="#"``

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/make-dead-links-using-the-hash-symbol.html)

### Turn an Image into a Link

Puedes convertir elementos en enlaces al anidarlos dentro de un elemento a.

Anidemos la imagen del gato dentro de un elemento a. Un ejemplo sería este: `` <a href="#"><img src="https://bit.ly/fcc-running-cats" alt="Three kittens running towards the camera."></a> `` 

Recuerde usar # como su propiedad href de un elemento para convertirlo en un enlace muerto.
Coloque la imagen dentro de un elemento a.
Una vez que hayas hecho esto, coloca el cursor sobre tu imagen con el cursor. El puntero normal del cursor debe convertirse en el puntero de hacer clic en el enlace. La foto ahora es un enlace.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/turn-an-image-into-a-link.html)

### Create a Bulleted Unordered List

HTML tiene un elemento especial para crear listas ordenadas o listas de estilo de viñetas.

Las listas desordenadas comienzan con un elemento <ul> de apertura, seguido de cualquier número de elementos <li>. Finalmente, las listas se cierran con un </ul>.
Por ejemplo:
```
<ul>
  <li>milk</li>
  <li>cheese</li>
</ul>
```
Crearía una lista de estilo viñeta con "leche" y "queso".

En el último código que teníamos eliminaremos los dos elementos p y crearemos  una lista con tres puntos, de tres cosas que los gatos adoran al final de la página.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/create-a-bulleted-unordered-list.html)

### Create an Ordered List

HTML tiene otro elemento especial para crear listas ordenadas o listas numeradas.
Las listas ordenadas comienzan con un elemento ``<ol>`` de apertura seguido de cualquier número de elementos ``<li>``. Finalmente, las listas ordenadas se cierran con la etiqueta ``</ol>``
Por ejemplo:
```
<ol>
  <li>Garfield</li>
  <li>Sylvester</li>
</ol>
```
Este código crearía una lista numerada de "Garfield" y "Sylvester".

Ahora crearemos una lista ordena, con tres cosas que los gatos odian.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/create-an-ordered-list.html)

### Create a Text Field

Ahora creemos un formulario web.

Los elementos input son una forma conveniente de obtener información del usuario. Puede crear una entrada de texto como esta:
``<input type="text">``

Tenga en cuenta que los elementos input se auto cierran.

Creemos un elementos de entrada de texto debajo de las listas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/create-a-text-field.html)

### Add Placeholder Text to a Text Field

El texto de marcador de posición en lo que se muestra en su elemento de entrada antes de que su usuario haya ingresado algo.
Puede crear texto de marcado de posición de esta manera:
`` <input type="text" placeholder="this is placeholder text">`` 

Establezca el valor del marcado de posición de su entrada de texto como "cat photo URL".

El código con la solución lo podemos encontrar aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/add-placeholder-text-to-a-text-field.html)

### Create a Form Element

Puede crear formulario web que realmente envíen datos a un servidor utilizando nada mas que HTML puro. Puede hacer esto especificando una acción en su elemento form.
Por ejemplo:
``<form action="/url-where-you-want-to-submit-form-data"></form>``


Anide su campo de texto dentro de un elemento form, y agregue el atributo ``action="/submit-cat-photo"`` al elemento de formulario.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/create-a-form-element.html)

### Add a Submit Button to a Form

Agreguemos un botón de sumbit al formulario. Al hacer clic en ese botón, se enviarán los datos de su formulario a la URL que especificó con el atributo de acción de su formulario.

Aquí hay un ejemplo de botón de envío:

`` <button type="submit">this button submits the form</button>``

Agreguemos un botón como el último elemento del formulario con el texto "Submit"

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/add-a-submit-button-to-a-form.html)

### Use HTML5 to Require a Field

Puede requerir campos de formulario específicos para que su usuario no pueda enviar su formulario hasta que no los haya completado.
Por ejemplo, si desea que se requiera un campo de entrada de texto, puede agregar al atributo ``required`` dentro de su elemento input, de esta manera: ``<input type="text" required>``


Haga que su input, sea una campo obligatorio, de modo que su usuario no pueda enviar el formulario sin completar este campo. Luego intente enviar el formulario sin ingresar ningún texto. ?Ves cómo tu formulario de HTML5 te notifica que el campo es obligatorio?

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/use-html5-to-require-a-field.html)

### Create a Set of Radio Buttons

Puede usar los botones radio buttons para las preguntas en las que desea que el usuario solo le dé una respuesta entre varias opciones.

Los radio buttons son un tipo de input.

Cada uno de los botones radio se pueden anidar dentro de su propio elemento label. Al envolver un elemento de entrada dentro de un elemento label, asociará automáticamente la entrada del botón de radio con el elemento de label que lo rodea.

Todos los botones de radio deben ir relacionados con el mismo atributo de name para crear un grupo de botones de radio. Al crear un grupo de radio, la selección de cualquier botón de radio deseleccionará automáticamente los otros botones dentro del mismo grupo asegurando que el usuario proporcione una sola respuesta.

Aquí un ejemplo de un radio botón:

```
<label> 
  <input type="radio" name="indoor-outdoor">Indoor 
</label>
```
Se considera una mejor práctica establecer un atributo ``for`` en el elemento ``label``, con un valor que coincida con el valor del atributo ``id`` del elemento ``inut``. Esto permite que las tecnologías de asistencia creen una relación vinculada entre la etiqueta y el elemento de entrada secundario. Por ejemplo:

```
<label for="indoor"> 
  <input id="indoor" type="radio" name="indoor-outdoor">Indoor 
</label>
```

Agregue un par de botones de radio a su formulario, cada uno anidado en su propio elemento de label. Uno debe tener la opción de interior y el otro debe tener la opción de exterior. Ambos deber compartir el atributo de name de indoor-outdoor para crear un grupo de radio.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/create-a-set-of-radio-buttons.html)

### Create a Set of Checkboxes

Los formularios suelen usar casillas de verificación para las preguntas que pueden tener más de una respuesta.

Las casillas de verificación son un tipo de input.
Cada una de las casillas de verificación puede anidarse dentro de su propio elemento de label. Al envolver un elemento de entrada dentro de label, asociará automáticamente la entrada de la casilla de verificación con el elemento de label que lo rodea.

Todas las input de las casillas de verificación relacionadas deben tener el mismo atributo de nombre.

Se considera la una buena práctica definir explícitamente la relación entre una imput y su correspondiente label configurando el atributo for en el elemento de label para que coincida con el atributo id del elemento de input asociado.

Aquí hay un ejemplo de una casilla de verificación:
```
<label for="loving"><input id="loving" type="checkbox" name="personality"> Loving</label>
```

Agregamos a nuestro formulario un conjunto de tres casillas de verificación. Cada casilla de verificación debe estar anidada dentro de su propio elemento de label. Los tres deberían de compartir el atributo de name de personality.

El código se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/create-a-set-of-checkboxes.html)


### Use the value attribute with Radio Buttons and Checkboxes

Cuando se envía un formulario, los datos se envían al servidor e incluyen entradas para las opciones seleccionadas. Las entradas de tipo radio bottom y casilla de verificación informan del atributo de valor.

Por ejemplo:

```
<label for="indoor"> 
  <input id="indoor" value="indoor" type="radio" name="indoor-outdoor">Indoor 
</label>
<label for="outdoor"> 
  <input id="outdoor" value="outdoor" type="radio" name="indoor-outdoor">Outdoor 
</label>
```
Aquí tienes dos entradas de radio. Cuando el usuario envía el formulario con la opción de _indoor_ seleccionada, los datos del formulario incluirán la línea: _indoor-outdoor=indoor_. Esto proviene de los atributos name y value de la input _outoor_.

Si omite el atributo de _value_, los datos del formulario enviado utilizan el valor predeterminado, que está activado. En este escenario, si el usuario hizo clic en la opción _indoor_ y envió el formulario, los datos del formulario resultante serían _indoor-outdoor=on_ lo que no es útil. Así el atributo _value_ debe establecerse en algo para identificar la opción.

Le vamos a dar a cada una de las entradas de radio buttons y casilla de verificación el atributo valor. Use el texto de la etiqueta de entrada, en minúscula como el valor del atributo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/use-the-value-attribute-with-radio-buttons-and-checkboxes.html)

### Check Radio Buttons and Checkboxes by Default

Puede configurar una casilla de verificación o un botón de opción marcada de manera por defecto, utilizando el atributo _checked_.

Para hacer esto, simplemente agregue la palabra _checked_ al interior de un elemento de entrada. Por ejemplo: 
``<input type="radio" name="test-name" checked>``

Configuraremos el primer botón y la primera casilla de verificación para que ambos estén marcado de forma predeterminada.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/check-radio-buttons-and-checkboxes-by-default.html)

### Nest Many Elements within a Single div Element

El elemento ``div`` también conocido como elemento de división, es un contenedor de propósito general para otros elementos.

El elemento ``div`` es probablemente el elemento HTML más usado de todos.

Al igual que cualquier otro elemento que no se auto cierra, puede abrir un elemento div con ``<div>`` y cerrarlo con ``</div>.


Vamos a anidar "Things cats love" y "Things cats hate", en un sólo elemento div.

Sugerencia: intente colocar su etiqueta div de apertura sobre su elemento p "Things cats love" y su etiqueta de cierre después de la etiqueta ol de cierre para que ambas listas estén dentro de un div.

El código con la solución lo puedes encontrar aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/nest-many-elements-within-a-single-div-element.html)


### Declare the Doctype of an HTML Document 

Los desafíos hasta ahora han cubierto elementos HTML específicos y sus usos. Sin embargo, hay algunos elementos que le dan estructura general a su página y deben incluirse en cada documento HTML.

En la parte superior de su documento, debe decirle al navegador qué versión de HTML está utilizando su página. HTML es un lenguaje en evolución y se actualiza regularmente. La mayoría de los principales navegadores admiten la última especificación, que es HTML5. Sin embargo, las páginas web más antiguas pueden usar versiones anteriores del idioma.

Le proporciona esta información al navegador agregando la etiqueta ``<!DOCTYPE ...>`` en la primera línea, donde la parte ``...`` es la versión de HTML. Para HTML5, utiliza `` <!DOCTYPE html>``.

El ``!`` y ``DOCTYPE`` en mayúscula es importante, especialmente para navegadores antiguos. El ``html`` no distingue entre mayúsculas y minúsculas.


A partir de ahora, el resto de su código HTML debe estar envuelto en etiquetas html. La apertura ``<html>`` va directamente debajo de de la línea `` <!DOCTYPE html>``, y el cierre ``</html>`` va al final de página.

Aquí hay un ejemplo de la estructura de una página:

```
<!DOCTYPE html>
<html>
  <!-- Your HTML code goes here -->
</html>
```

Agregaremos una etiqueta DOCTYPE para HTML5 en la parte superior del documento HTML en blanco en el editor de código. Debajo de él, agregue etiquetas html de apertura y cierre, que se envuelven alrededor de un elemento h1. El encabezado puede incluir cualquier texto.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/declare-the-doctype-of-an-html-document.html)

### Define the Head and Body of an HTML Document

Puede agregar otro nivel de organización en su documento HTML dentro de las etiquetas html con los elementos `` head`` y `` body``. Cualquier marcado con información sobre su página iría a la etiqueta ``head``.Luego cualquier marcado con el contenido de la página (lo que se muestra para un usuario) iría a la etiqueta del cuerpo.

Los elementos de metadatos, como ``link``, ``meta` y ``style`` generalmente van dentro del elemento de ``head``.

Aquí un ejemplo del diseño de una página:

```
<!DOCTYPE html>
<html>
  <head>
    <!-- metadata elements -->
  </head>
  <body>
    <!-- page contents -->
  </body>
</html>
```

Editaremos el marcado para que haya una ``head`` y un ``body``. El elemento ``head`` solo debe incluir el ``title``, y el ``body`` los elementos ``h1`` y ``p``.

El código con la solución lo encontramos aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Basic_HTML/define-the-head-and-body-of-an-html-document.html)



