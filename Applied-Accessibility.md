# Applied Accessibility

## Introduction to the Applied Accessibility Challenges

"Accesibilidad" generalmente significa tener contenido web y una interfaz de usuario que pueda ser entendida, navegada e interactuada por una amplia audiencia. Esto incluye personas con discapacidad visuales, auditivas, de movilidad o cognitivas. Los sitios web deben ser abiertos y accesibles para todos, independientemente de las capacidades o recursos de un usuario. Algunos usuarios confían en tecnologías de asistencia, como un lector de pantalla o un software de reconocimiento de voz. Otros usuarios pueden navegar por un sitio solo con un teclado. Tener en cuenta las necesidades de varios usuarios al desarrollar su proyecto puede contribuir en gran medida a crear una web abierta. Aquí hay tres conceptos generales que esta sección explorará a lo largo de los siguientes desafíos:

1. tener un código bien organizado que use el marcado apropiado.

2. asegurar que existan alternativas de texto para contenido no textual y visual.

3. crear una página de fácil navegación que sea compatible con el teclado.

Tener contenido web accesible es un desafío continuo. Un gran recurso para sus proyectos en el futuro son las Pautas de Accesabilidad al Contenido en la Web (WCAG) del consorcio W3. Establecen el estándar internacional de accesibilidad y proporcionan una serie de criterios que puede utilizar para verificar su trabajo.

### Add a Text Alternative to Images for Visually Impaired Accessibility

Es probable que hayas visto un atributo alt en un etiqueta img en otros desafíos. El texto alternativo describe el contenido de la imagen y proporciona una alternativa de texto para ella. Esto ayuda en los casos en que la imagen no se carga o un usuario no puede verla. También es utilizado por los motores de búsqueda para comprender qué contiene una imagen para incluirla en los resultados de búsqueda . Aquí hay una ejemplo:

``<img src="importantLogo.jpeg" alt="Company logo">``

Las personas con discapacidad visual confían en los lectores de pantalla para convertir el contenido web en una interfaz de audio. No obtendrán información si solo se presenta visualmente. No obtendrán información si solo se presenta visualmente. Para las imágenes, los lectores de pantalla pueden acceder al atributo alt y leer su contenido para entregar información clave.

Un buen texto alternativo proporciona al lector una breve descripción de la imagen. Siempre debe incluir un atributo alt en su imagen. Según la especificación HTML5, esto ahora se considera obligatorio.

Camper Cat resulta ser tanto un ninja codificador como un ninja real, que está construyendo un sitio web para compartir sus conocimientos. La foto de perfil que quiere usar muestra sus habilidades y debe ser apreciada por todos los visitantes del sitio. Agregue un atributo alt en la etiqueta img, que explica que Camper Cat está haciendo kartate. (La imagen src no se vincula a un archivo real, por lo que debería de ver el texto alternativo en la pantalla).

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/add-a-text-alternative-to-images-for-visually-impaired-accessibility.html)


### Know When Alt Text Should be Left Blank

En el último desafío, aprendiste que incluir una atributo alt cuando se usan etiquetas ima es obligatorio. Sin embargo, a veces las imágenes se agrupan con un título que ya las describe, o se usan solo para decoración. En esto casos, el texto alternativo puede parecer redundante o innecesario.

En estas situaciones en las que una imagen ya se explica con contenido de texto, o no agrega significado a una página, la img todavía necesita significado a una página, la img todavía necesita un atributo alt, pero se puede establecer en una cadena vacía. Aquí un ejemplo:

`` <img src="visualDecoration.jpeg" alt=""> ```

Las imágenes de fondo generalmente también caen bajo la etiqueta decorativa. Sin embargo, generalmente se aplican con reglas CSS y , por lo tanto, no forman parte del proceso de marcado de lectores de pantalla.

Nota: para las imágenes con un título, es posible que desee incluir texto alternativo, ya que ayuda a los motores de búsqueda a catalogar el contenido de la imagen.

Camper Cat ha codificado una página esqueleto para la parte del blog de su sitio web. Planea agregar un descanso visual entre sus dos artículos con una imagen decorativa de una espada de samurai. Agregue un atributo alt a la etiqueta img y configúrelo en cadena vacía. (Tenga en cuenta que la imagen src no se vincula a un archivo real, no se preocupe de que no se muestren espadas en la pantalla).

El código con la solución se muestra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/know-when-alt-text-should-be-left-blank.html)

### Use Headings to Show Hierarchical Relationships of Content

Los encabezados (elementos de h1 a h6) son etiquetas de caballo de batalla que ayudan a proporcionar estructura y etiquetando a su contenido. Los lectores de pantalla se pueden configurar para que solo lean los encabezados de una página para que el usuario obtenga un resumen. Esto significa que las etiquetas de encabezado en su marcado tengan un significado semántico y se relacionen entre sí, no que se seleccionen simplemente por sus valores de tamaño.

El significado semántico significa que la etiqueta que usa alrededor del contenido indica el tipo de información que contiene.

Si estuviera escribiendo un artículo con una introducción, un cuerpo y una conclusión, no tendría mucho sentido poner la conclusión como una subsección del cuerpo en su esquema. Debería ser su propia sección. Del mismo modo, las etiquetas de encabezado en una página web deben ir en orden e indicar las relaciones jeárquicas de su contenido.

Los encabezados con rango igual (o superior) comienzan nuevas secciones implícitas, encabezados con subsecciones de inicio de rango inferior de la anterior.

Como ejemplo, una página con un elemento h2 seguido de varias subsecciones etiquetadas con etiquetas h4 confundiría al usuario de un lector de pantalla. Con seix opciones, es tentador usar una etiqueta porque se ve mejor en un navegador, pero puede usar CSS para editar el tamaño relativo.

Un último punto, cada página siempre debe tener un elemento h1 (y uno solo), que es el tema principal de su contenido. Este y los otros encabezados son utilizados en parte por los motores de búsqueda para comprender el tema de la página.

Camper Car quiere una página en su sitio dedicada a convertirse en un ninja. Ayúdelo a arreglar los encabezados para que su marcado otorgue un significado semántico al contenido y muestre las relaciones adecuadas entre padres e hijos de sus secciones. Cambie todas las etiquetas h5 al nivel de encabezado adecuado para indicar que son subsecciones de las h2. Use etiquetas h3 para este propósito.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/use-headings-to-show-hierarchical-relationships-of-content.html) 

### Jump Straight to the Content Using the main ElementPassed

HTML5 introdujo una serie de elementos nuevos que brindan a los desarrolladores más opciones al tiempo que incorporan características de accesibilidad. Estas etiquetas incluyen main, header, footer, nav, article y section entre otro.

Por defecto, un navegador representa estos elementos de manera similar al humilde div. Sin embargo, usarlos cuando sea apropiado le da un significado adicional en su marcado. El nombre de la etiqueta solo puede indicar el tipo de información que contiene, lo que agrega un significado semántico a ese contenido. Las tecnologías de asistencia pueden acceder a esta información para proporcionar un mejor resumen de la página u opciones de navegación para sus usuarios.

El elemento ``main`` se usa para envolver el contenido principal, y solo debe haber uno por página. Está destinado a rodear la información relacionada con el tema central de su página. No esta destinado a incluir elementos que se repiten en las páginas, como enlaces de navegación o banners.

La etiqueta ``main`` principal también tiene una característica de hito incorporada que la tecnología de asistencia puede usar para navegar rápidamente al contenido principal. Si alguna vez has visto un enlace "saltar al contenido principal" en la parte superior de una página, el uso de una etiqueta principal automáticamente brinda esa funcionalidad a los dispositivos de asistencia.

Camper Cat tiene algunas grandes ideas para su página de armas ninja. Ayúdelo a configurar su marcado agregando etiquetas main, entre header y footer. Mantenga las etiquetas main vacías por ahora.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/jump-straight-to-the-content-using-the-main-element.html)

### Wrap Content in the article Element

``article`` es otro de los nuevos elementos HTML5 que agrega significado semántico a su marcado. ``Article`` es un elemento de sección y se utiliza para envolver contenido independiente y autónomo. La etiqueta funciona bien con entradas de blog, publicaciones en foros o artículos de noticias.

Determinar si el contenido puede ser independiente suele ser una decisión, pero hay un par de pruebas simples que puede usar. Pregúntese si eliminó todo el contexto circundante, ¿tendría sentido ese contenido?. De manera similar para el texto, ¿el contenido se mantendría si estuviera en una fuente RSS?.

Recuerde que las personas que utilizan tecnologías de asistencia confían en un marcado organizado y semánticamente significativo para comprender mejor su trabajo.

__Nota sobre ``section`` y ``div``__

El elemento section también es nuevo con HTML5 y tiene un significado semántico ligeramente diferente al del article. Un article es para contenido independiente, y una section es para agrupar contenido relacionado temáticamente. Se puede usar uno dentro del otro, según sea necesario. Por ejemplo, si un libro es el article, cada capítulo es una section. Cuando no haya una relación entre grupos de contenido, use un div.

```
<div> - groups content
<section> - groups related content
<article> - groups independent, self-contained content
```

Camper Car usó etiquetas de artículos par envolver las publicaciones en su página de blog, pero se olvidó de usarlas en la parte superior. Cambie la etiqueta div para usar una etiqueta de article en su lugar.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/wrap-content-in-the-article-element.html)

### Make Screen Reader Navigation Easier with the header Landmark

El siguiente elemento HTML5 que agrega significado semántico y mejora la accesibilidad es la etiqueta de ``header``. Se utiliza para envolver información introductoria o enlaces de navegación para su etiqueta y funciona bien alrededor del contenido que se repite en la parte superior en varias páginas.

``header`` comparte la función de hito incrustada que vio con main, lo que permite que las tecnologías de asistencia naveguen rápidamente a ese contenido.

Nota: El ``header`` está destinado para su uso en la etiqueta ``body`` de su documento HTML. Esto es diferente al elemento head, el cual contiene el titulo de la página, la metainformación, etc.

Camper Cat está escribiendo algunos excelentes artículos sobre entrenamiento ninja, y quiere agregar una página para ellos en su sitio. Cambie el div superior que actualmente contiene el h1 a una etiqueta de header en su lugar.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/make-screen-reader-navigation-easier-with-the-header-landmark.html)

### Make Screen Reader Navigation Easier with the nav LandmarkPassed

El elemento ``nav`` es otro elemento HTML5 con la característica de hito incrustada para facilitar la navegación 
del lector de pantalla. Esta etiqueta está diseñada para envolver los principales enlaces de navegación en su página.

Si hay enlaces de sitio repetidos en la parte inferior de la página, no es necesario marcar aquellos con una etiqueta de nav también. Usar una ``footer`` es suficiente.

Camper Cat incluyó enlaces de navegación en la parte superior de su página de entrenamiento, pero los envolvió en un div. Cambie el div a una etiqueta de navegación para mejorar la accesibilidad en su página.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/make-screen-reader-navigation-easier-with-the-nav-landmark.html)

### Make Screen Reader Navigation Easier with the footer Landmark

Similar al ``header`` y ``nav`` el ``footer`` tiene una característica de hito incorporada que permite que los dispositivos de asistencia naveguen rápidamente hacia él.Se utiliza principalmente para contener información de copyright o enlaces a documentos relacionados que generalmente se encuentran en la parte inferior de una página.

La página de entrenamiento de Caper Cat está haciendo un buen progreso. Cambie el div que utilizó para ajustar su información de copyright en la parte inferior de la página a un elemento footer.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/make-screen-reader-navigation-easier-with-the-footer-landmark.html)

### Improve Accessibility of Audio Content with the audio ElementPassed










