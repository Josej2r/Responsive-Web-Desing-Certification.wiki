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

El elemento HTML5 ``audio`` da un significado semántico cuando envuelve el sonido o el contenido de transmisión de audio en su marcado. El contenido de audio también necesita una alternativa de texto para que sea accesible a las personas sordas o con problemas de audición. Esto se puede hacer con texto cercano en la página o un enlace a una transcripción.

La etiqueta ``audio`` admite el atributo de controles. Esto muestra los controles predeterminados de reproducción, pausa, y otros controles del navegador y admite la funcionalidad del teclado. Este un atributo booleano,lo que significa que no necesita un valor, su presencia en la etiqueta activa la configuración.

Aquí un ejemplo:

```
<audio id="meowClip" controls>
  <source src="audio/meow.mp3" type="audio/mpeg" />
  <source src="audio/meow.ogg" type="audio/ogg" />
</audio>
```

Nota: El contenido multimedia generalmente tiene componentes visuales y auditivos. Necesita subtítulos sincronizados y una transcripción para que los usuarios con discapacidad visual y/o auditiva puedan acceder a ella. Generalmente, un desarrollador web no es responsable de crear subtítulos o la transcripción, pero necesita saber para incluirlos.

Es hora de tomar un descanso de Camper Cat y conocer a su compañero campista Zersiax, un defensor de la accesibilidad y un usuario de lector de pantalla. Para escuchar un clip de su lector de pantalla en acción, agregue un elemento de audio después de la p. Incluir el atributo controls. Luego coloque una etiqueta source dentro las etiquetas de audio con el atributo src establecido en "https://s3.amazonaws.com/freecodecamp/screen-reader.mp3" y escriba el atributo type como "audio/mpeg".

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/improve-accessibility-of-audio-content-with-the-audio-element.html).

###  Improve Chart Accessibility with the figure Element

HTML5 introdujo el elemento ``figure`` junto con ``figcamption`` relacionada. Usados juntos, estos elementos envuelven una representación visual (como una imagen, diagrama o gráfico) junto con su título. Esto proporciona un aumento de accesibilidad doble al agrupar semánticamente el contenido relacionado y al proporcionar una alternativa de texto que explica la figura.

Para visualizaciones de datos como grádicos, el subtítulo se puede usar para observar brevemente las tendendencías o conclusiones para usuarios con discapacidades visuales.Otro desafío cubre como mover una versión de tabla de los datos del gráfico fuera de la pantalla (usando CSS) para los usuarios de lectores de pantalla.

Aquí hay un ejemplo: tenga en cuenta que la figcaption va dentro de las etiquetas de figure y se puede combinar con otros elementos:

```<figure>
  <img src="roundhouseDestruction.jpeg" alt="Photo of Camper Cat executing a roundhouse kick">
  <br>
  <figcaption>
    Master Camper Cat demonstrates proper form of a roundhouse kick.
  </figcaption>
</figure>
```
Camper Cat está trabajando arduamente para crear un gráfico de barras apiladas que muestra la cantidad de tiempo por semana para pasar el entrenamiento en sigilo, combate y armas. Ayúdelo a estructurar mejor su página cambiando la etiqueta div que usó por una etiqueta de figure y la etiqueta p que rodea el título a una etiqueta de figcaption.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/improve-chart-accessibility-with-the-figure-element.html).

### Improve Form Field Accessibility with the label Element

Mejorar la accesibilidad con el marcado semántico HTML se aplica al uso de nombre de etiquetas y atributos apropiados. Los siguientes desafíos cubren algunos escenarios importantes utilizando atributos en formularios.

La ``label`` envuelve el texto para un elemento de control de formulario específico, generalmente el nombre o la etiqueta para una opción. Esto vincula el significado al elemento y hace que el formulario sea más legible. El atributo for en un label asocia explícitamente esa etiqueta con el control de formulario y lo utilizan los lectores de pantalla.

Aprendiste sobre los botones de radio y sus etiquetas en una lección pasada. En esa lección, envolvimos el elemento de entrada del botón radio dentro de un elemento label junto con el texto para poder hacer clic. Otra forma de lograr esto es mediante el uso del atributo for como se explica en esta lección.

El valor de for debe ser el mismo que el valor del atributo id del control de formulario. Aquí hay un ejemplo:

```
<form>
  <label for="name">Name:</label>
  <input type="text" id="name" name="name">
</form>
```
Camper Cat espera con mucho interés en sus reflexivas publicaciones en el blog y quiere incluir un formulario de registro por correo electrónico. Agregue un atributo for en label email que coincida con la id en su campo de entrada.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/improve-form-field-accessibility-with-the-label-element.html).  

###  Wrap Radio Buttons in a fieldset Element for Better AccessibilityPassed

El siguiente tema del formulario cubre la accesibilidad de los radio botones de opción. Cada opción recibe una etiqueta con un atributo for que se vincula con la id del elemento correspondiente como se cubrió en el último desafío. Dado que los botones de radio a menudo vienen en un grupo donde el usuario debe elegir uno, hay una manera de mostrar semánticamente que  las opciones son parte de un conjunto.

La etiqueta ``fieldset`` rodea toda la agrupación de botones de radio para lograr esto. A menudo utiliza una etiqueta de ``legend`` para proporcionar una descripción de la agrupación, que los lectores de pantalla leen para cada opción en el elemento del conjunto de campos.

El ``fielset`` envuelve ``legend`` pero no son necesarias cuando las opciones se explican por sí mismas, como una selección de género. Usar una label con el atributo for para cada radio botón es suficiente.

Aquí un ejemplo:

```
<form>
  <fieldset>
    <legend>Choose one of these three items:</legend>
    <input id="one" type="radio" name="items" value="one">
    <label for="one">Choice One</label><br>
    <input id="two" type="radio" name="items" value="two">
    <label for="two">Choice Two</label><br>
    <input id="three" type="radio" name="items" value="three">
    <label for="three">Choice Three</label>
  </fieldset>
</form>
```
Camper Cat quiere información sobre el nivel ninja de sus usuarios cuando se registran en su lista de correo. Agregó un conjunto de radio botones y aprendió de nuestra última lección a usar etiquetas for para cada una de las elecciones. Sin embargo su código todavía necesita algo de ayuda. Cambie la etiqueta div que rodea los botones por una fielset y cambie la etiquera p dentro de ela por una legend.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/wrap-radio-buttons-in-a-fieldset-element-for-better-accessibility.html)

### Add an Accessible Date Picker

Los form a menudo incluyen el campo input, que se puede usar para crear varios controles de formulario diferentes. El atributo type en este elemento indica que tipo de entrada se creara. 

Puede que haya nota que text y submit los tipos de entrada en desafíos anteriores, y HTML5 introdujo una opción para especificar un campo de date. Dependiendo del soporte del navegador, aparece un selector de fecha en el campo de entrada cuando está enfocado, lo que facilita el llenado de un formulario para todos los usuarios.

Para los navegadores más antiguos, el tipo predeterminado será texto, por lo que ayuda a mostrar a los usuarios el formato de fecha esperado en la etiqueta o como texto de marcado de posición por si acaso.

Aquí un ejemplo:

```
<label for="input1">Enter a date:</label>
<input type="date" id="input1" name="input1">
``
Camper Cat está organizando un torneo de Mortal Kombat y quiere preguntar a sus competidores para ver qué fechas funcionan mejor. Agregue una etiqueta de entrada con un atributo de tipo date, un atributo de id llamado pickdate y un atributo de name llamado fecha.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/add-an-accessible-date-picker.html)

### Standardize Times with the HTML5 datetime Attribute

Continuando con el tema de la fecha, HTML5, también introdujo el elemento ``time`` con un atributo ``datetime`` para estandarizar las horas. Este un elemento inline que puede ajustar una fecha u hora en na página. El atributo datetime conserva el fórmato válido de esa fecha. Este es el valor al que acceden los dispositivos de asistencia. Ayuda a evitar confusiones al indicar una versión estandarizada de una época, incluso si está escrita de manera informal o coloquial en el texto.

Aquí hay un ejemplo:

```
<p>Master Camper Cat officiated the cage match between Goro and Scorpion <time datetime="2013-02-13">last Wednesday</time>, which ended in a draw.</p>
```
¡Ya están disponibles los resultados de la encuesta!. Coloque una etiqueta de time alrededor del texto "Thursday, September 15<sup>th</sup>" y añada el atributo datatime configurado como "2016-09-15".

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/standardize-times-with-the-html5-datetime-attribute.html)

### Make Elements Only Visible to a Screen Reader by Using Custom CSS

¿Te has dado cuenta que de todos los desafíos de accesibilidad aplicados hasta ahora ninguno ha utilizado CSS?. Esto es para mostrar la importancia de un esquema de documento lógico y el uso de etiquetas semánticas significativas alrededor de su contenido antes de presentar el aspecto del diseño visual.

Sin embargo, la magia de CSS también puede mejorar la accesibilidad en su página cuando desea ocultar visualmente contenido solo para lectores de pantalla. Esto sucede cuando la información está en un formato visual (como gráfico), pero los usuarios de lectores de pantalla necesitan una presentación alternativa (como una tabla) para acceder a los datos. CSS utiliza para colocar los elementos solo del lector de pantalla fuera del área visual de la ventana principal del navegador.

Aquí hay un ejemplo de las reglas CSS que logran esto:

```
.sr-only {
  position: absolute;
  left: -10000px;
  width: 1px;
  height: 1px;
  top: auto;
  overflow: hidden;
}
```
Nota: los siguientes enfoques CSS NO harán lo mismo:

* ``display: none;`` o `` visibility: hidden;`` oculta contenido para todos, incluidos los usuarios de lectores de pantalla.

* Valores de 0 px para tamaño como width: 0px; height: 0px; elimina ese elemento del flujo de su documento, lo que significa que los lectores de pantalla lo ignorarán.

Camper Cat creó un gráfico de barras apiladas realmente genial para su página de entrenamiento y puso los datos en una tabla para sus usuarios con discapacidad visual. La tabla ya tiene una clase ``sr-only`` pero las reglas CSS aún no se han completado. Dé a position un valor absoluto y un left de  -10000px, y el width y height un valor de 1px para ambos.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/make-elements-only-visible-to-a-screen-reader-by-using-custom-css.html)

### Improve Readability with High Contrast Text

El bajo contraste entre los colores de primer plano y fondo puede dificultar la lectura el texto. Un contraste suficiente mejora la legibilidad de su contenido, pero ¿qué significa exactamente "suficiente"?

Las Pautas de Accesibilidad al Contenido en la Web (WCAG) recomiendan al menos una relación de contraste de 4.1 a 1 para texto normal. La relación se calcula comparando los valores de luminancia relativos de dos colores. Esto varía de 1:1 para el mismo color, o sin contraste, a 21:1 para blanco contra negro, el contraste más fuerte. Hay muchas herramientas de verificación de contraste disponibles en línea que calculan esta relación por usted. 

La elección de Camper Cat de texto gris claro sobre fondo blanco para su reciente publicación en el blog tiene una relación de contraste de 1.5:1, lo que dificulta su lectura. Cambie el color del texto del gris actual a un gris más oscuro (# 636363) para mejorar la relación de contraste a 6:1.

El código con la solución se encuentra aquí:[Donwload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/improve-readability-with-high-contrast-text.html)

### Avoid Colorblindness Issues by Using Sufficient Contrast

El color es una gran parte del diseño visual, pero su uso presenta dos problemas de accesibilidad. Primero, el color solo no debe usarse como la única forma de transmitir información importante porque los usuarios de lectores de pantalla no la verán. Segundo, los colores de primer plano y de fondo necesitan suficiente contraste para que los usuarios daltónicos puedan distinguirlos.

Los desafíos anteriores cubrían tener alternativas de texto para abordar el primer problema.El último desafío introdujo herramientas de verificación de contraste para ayudar con el segundo. La relación de contraste recomendada por WCAG de 4.5:1 se aplica para el uso del color y las combinaciones de escala de grises.

Los usuarios dáltonicos tienen problemas para distinguir algunos colores de otros, generalmente en tono, pero a veces también en luminosidad. Puede recordad que la relación de contraste se calcula utilizando los valores de luminancia relativa o luminosidad de los colores de primer plano y de fondo.

En la práctica, se puede alcanzar la relación de contraste 4.5:1 sombreando (agregando negro) el color más oscuro y teñiendo (agregando blanco) el color más claro. Los tonos mas oscuros en la rueda de colores se consideran tonos azules, violetas, magentas y rojos, mientras que los colores más claros son naranjas, amarillos, verdes y verdes azulados.

Camper Cat está experimentando con el uso del color para el texto y el fondo de su blog, pero su combinación actual de un fondo verdoso con un texto marrón tiene un relación de contraste de 2.5:1. Puede ajustar fácilmente la claridad de los colores ya que los declaró usando la propiedad CSS hsl()( que significa matiz, saturación, claridad) cambiando el tercer argumento. Incremente el  valor de claridad de background-color del 35% al 55% y disminuya el valor de claridad de color del 20% al 15%. Esto mejorara el contrastes a 5.9:1.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/avoid-colorblindness-issues-by-using-sufficient-contrast.html)


### Avoid Colorblindness Issues by Carefully Choosing Colors that Convey Information

Hay varias formas de daltonismo. Estos pueden variar desde una sensibilidad reducida hasta una determinada longitud de onda de luz hasta la incapacidad de ver el color. La forma más común es una sensibilidad reducida para detectar verdes.

Por ejemplo, si dos colores verdes similares son el color de primer plano y de fondo de su contenido, es posible que un usuario datltónico no pueda distinguirlos. los colores pueden considerarse vecinos en la rueda de colores, y esas combinaciones deben evitarse al transmitir información importante.

Nota: Algunas herramientas de selección de color en línea incluyen simulaciones visuales de cómo aparecen los colores para diferentes tipos de daltonismo. Estos son excelentes recursos además de las calculadoras de verificación de contraste en línea.

Camper Cat está probando diferentes estilos para un botón importante, pero el background-color amarillo (#FFFF33) y el color de texto verde (#33FF33) son matices contiguos en la rueda de colores y son prácticamente indistinguibles para algunos usuarios daltónicos. Su luminosidad es similar también falla la comprobación de la relación de contraste. Cambien el color de texto a azul oscuro (# 003366) para resolver ambos problemas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/avoid-colorblindness-issues-by-carefully-choosing-colors-that-convey-information.html)

### Give Links Meaning by Using Descriptive Link Text

Los usuarios de lectores de pantalla tienen diferentes opciones para el tipo de contenido que lee su dispositivo. Esto incluye saltar a (o sobre) elementos de referencia, saltar al contenido principal u obtener un resumen de la página de los encabezados. Otra opción es escuchar solo los enlaces disponibles en una página.

Los lectores de pantalla hacen esto leyendo el texto del enlace, o lo que hay entre las etiquetas de a. Tener una lista de enlaces "Haga clic aquí" o "leer más" no es útil. En su lugar, debe usar texto breve pero descriptivo dentro de las etiquetas <a> para proporcionar más significado a estos usuarios.

El texto del enlace que Camper Cat está utilizando no es muy descriptivo sin el contexto circundante. Mueva la estiquetas de anclaje(a) para que envuelvan el texto "information about batteries" en lugar de "click here".

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/give-links-meaning-by-using-descriptive-link-text.html)

### Make Links Navigable with HTML Access Keys

HTML ofreces el atributo de acceskey para especificar un tecla de acceso directo para activar o enfocar un elemento. Esto puede hacer que la navegación sea más eficiente para los usuarios que solo usan el teclado.

HTML5 permite que este atributo se use en cualquier elemento, pero es particularmente útil cuando se usa con los interactivos. Esto incluye enlaces, botones y controles de formulario.

Aquí hay un ejemplo: `` <button accesskey="b">Important Button</button>``

Camper Cat quiere que los enlaces alrededor de los dos títulos de artículos del blog tengan atajos de teclado para que los usuarios de su sitio puedan navegar rápidamente a la historia completa. Agregue un atributo de ```accesskey`` y configure el primero en "g" (para Garfield) y el segundo en "c" (para Chuck Norris).

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/make-links-navigable-with-html-access-keys.html)

### Use tabindex to Add Keyboard Focus to an Element

El atributo HTML ``tabindex`` tiene tres funciones distintas relacionadas con el foco del teclado de un elemento. Cuando está es un etiqueta, indica que ese elemento puede enfocarse. El valor (un número entero que es positivo, negativo o cero) determina el comportamiento.

Ciertos elementos, como los enlaces y los controles de formulario, reciben automáticamente el foco del teclado cuando un usuario recorre un página. Está en el mismo orden en que los elementos vienen en el marcado de origen HTML. Esta misma funcionalidad se puede dar a otros elementos, como div, span y p , colocando un atributo tabindex="0" en ellos. Aquí hay un elemento ejemplo:

``  <div tabindex="0">I need keyboard focus!</div>``

Nota: Un valor de índice de tabulación  negativo (típicamente -1) indica que un elemento es enfocable, pero el teclado no puede acceder a él. Este método generalmente se usa para enfocar el contenido mediante programación (como cuando se activa un div utilizando para una ventana emergente), y está más allá del alcance de estos desafíos.

Camper Cat creó una nueva encuesta para recopilar información sobre sus usuarios. Sabe que los campos de entrada obtienen automáticamente el foco del teclado, pero quiere asegurarse de que los usuarios de su teclado pausen las instrucciones mientras presionan los elementos. Agregue un atributo ``tabindex`` a la etiqueta p y establezca su valor en "0". Bonificación: el uso de tabindex también permite que la pseudoclase CSS :focus funcione en la etiqueta p.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/use-tabindex-to-add-keyboard-focus-to-an-element.html)

### Use tabindex to Specify the Order of Keyboard Focus for Several Elements

El atributo ``tabindex`` también especifica el orden exacto de tabulación de los elementos. Esto se logra cuando el valor del atributo se establece en un número positivo de 1 o superior. 

Establecer el tabindex="1" traerá el foco del teclado a ese elemento primero. Luego, recorre la secuencia de valores de tabindex especificados (2, 3, etc), antes de pasar a los elementos predeterminados y tabindex="0".

Es importante tener en cuenta que cuando el orden de tabulación se establece de esta manera, anula el orden predeterminado (que usa la fuente HTML). Esto puede confundir a los usuarios que esperan comenzar la navegación desde la parte superior de la página. Esta técnica puede ser necesaria en algunas circunstancias, pero en términos de accesibilidad, tenga cuidado antes de aplicarla.

Aquí un ejemplo:
```
<div tabindex="1">I get keyboard focus, and I get it first!</div>

<div tabindex="2">I get keyboard focus, and I get it second!</div>
```

Camper Cat tiene un campo de búsqueda en su página de Quotes Inspirational que planea colocar en la esquina superior derecha con CSS. Quiere que los controles del formulario de entrada y búsqueda de entrada sean los dos primeros elementos en el orden de tabulación. Agregue un atributo tabindex establecido en "1" a la entrada de búsqueda, y un atributo tabindex establecido en "2" a la entrada de envío.

El código con la solución se encuentra aquí:[Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_Accessibility/use-tabindex-to-specify-the-order-of-keyboard-focus-for-several-elements.html)























