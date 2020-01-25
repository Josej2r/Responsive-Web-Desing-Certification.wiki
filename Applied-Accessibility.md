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



