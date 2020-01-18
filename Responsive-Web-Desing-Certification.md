El objetivo de esta wiki es traducir los contenidos que encontramos en [freeCodeCamp.org](https://www.freecodecamp.org/learn) para obtener la certificación Responsive Web Desing. Y tener estos contenidos a forma de apuntes para consultar en un futuro además de tener archivados los códigos utilizados para la obtención de la misma.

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
