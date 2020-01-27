# CSS Flexbox

## Introduction to the CSS Flexbox Challenges

La interfaz de usuario de un sitio web (UI)tiene dos componentes. Primero, están los elementos visuales, como colores, fuentes e imágenes. En segundo lugar, está la colocación o el posicionamiento de esos elementos. En Responsive Web Desing, un diseño de interfaz de usuario debe acomodar muchos navegadores y dispositivos diferentes que acceden al contenido.

CSS3 introdujo cajas flexibles o flexbox, para crear diseños de página para una interfaz de usuario dinámica. Es un modo de diseño que organiza los elementos de manera predecible para diferentes tamaños de pantalla y navegadores. Si bien son algo nuevo, todos los navegadores populares admiten flexbox. Esta sección cubre cómo usar flexbox y las diferentes opciones de diseño que ofrece.

### Use display: flex to Position Two Boxes

Esta sección utiliza estilos de desafío alternativos para mostrar cómo usar CSS para posicionar elementos de manera flexible. Primero, un desafío explicará la teoría, luego un desafío práctico usando un componente de tweet simple aplicará el concepto flexbox.

La propiedad de CSS ``display: flex;`` es un elemento le permite usar otras propiedades flex para crear una página adaptable.

Agregue a display a #box-container y establezcalo con un valor de flex.

El código con la solución se encuentra aquí:[Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-display-flex-to-position-two-boxes.html)

### Add Flex Superpowers to the Tweet Embed

A la derecha está el incrustado de tweet que se utilizará como un ejemplo práctico. Algunos de los elementos se verían mejor con un diseño diferente. El último desafío desmostro display: flex. Aquí lo agregará a varios componentes en la insercción del tweet para comenzar a ajustar su posición.

Agregue la display:flex a todos los siguientes elementos tenga en cuenta que los selectores ya están configurados en el CSS:

``header``, the header's ``.profile-name``, the header's ``.follow-btn``, the header's ``h3`` and ``h4``, the ``footer``, and the footer's ``.stats``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-display-flex-to-position-two-boxes.html)

### Use the flex-direction Property to Make a Row

Agregar display:flex a un elemento lo convierte en un contenedor flex. Esto hace posible alinear cualquier elemento secundario de ese elemento en filas o columnas. Para ello, agregue la propiedad ``flex-direction`` al elemento principal y configúrelo en fila o columna. Crear una fila alineará a los hijos horizontalmente, y crear una columna alineará a los hijos verticalmente.

Otra opciones para flex-direction son row-reverse y column-reverse.

Nota: El valor predeterminado para la propiedad de flex-direction es fila.

Agregue la propiedad flex-direction al elemento #box-container y dele un valor de row-reverse.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-flex-direction-property-to-make-a-row.html)

### Apply the flex-direction Property to Create Rows in the Tweet Embed

El header y footer en el ejemplo del tweet tienen elementos secundarios que podrían organizarse como filas utilizando la propiedad de dirección flexible (flex-direction). Esto le dice a CSS que alinee a los hijos horizontalmente.

Agregue la propiedad flex-direction a header y footer y establezcalo como valor en row.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/apply-the-flex-direction-property-to-create-rows-in-the-tweet-embed.html)

### Use the flex-direction Property to Make a Column

Los dos últimos desafíos utilizaron flex-direction configurada como fila. Esta propiedad también se puede configurar como column apilando verticalmente los elementos secundarios de un contenedor flexible.

Agregue flex-direction a #box-container dandole e valor de comlumn.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-flex-direction-property-to-make-a-column.html)

### Apply the flex-direction Property to Create a Column in the Tweet Embed

El header y footer del tweet utilizaban flex-direction con un valor de row. Del mismo modo, los elementos dentro del .profile-name funcionaran apilados como un columna.

Agregue la propiedad flex-direction de CSS al elemento .profile-name de header`s y establezca el valor en column.

El código con la solución se encuentra aquí:[Dowload](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/apply-the-flex-direction-property-to-create-a-column-in-the-tweet-embed.html).

### Align Elements Using the justify-content Property

A veces, los elementos flexibles dentro de un contenedor flexible no llenan todo el espacio en el contenedor. Es común alinear y espaciar los elementos flexibles de cierta manera. Afortunadamente, la propiedad ``justify-content`` tiene varias opciones para hacer esto. Pero primero, hay que entender alguna terminología importante antes de revisar esas opciones.

Aquí una imagen útil que muestra una fila para ilustrar los conceptos a continuación:
![](https://www.w3.org/TR/css-flexbox-1/images/flex-direction-terms.svg) 

Recuerde que establecer un contenedor flexible como una fila coloca los elementos flexibles uno al lado del otro de izquierda a derecha. Un contenedor flexible configurado como una columna coloca los elementos flexibles en una pila vertical de arriba a abajo. Para cada uno, la dirección en la que se disponen los elementos flexibles se denomina eje principal (main-axix). Para una fila, esta es una línea horizontal que atraviesa cada elemento. Y para una columna, el eje principal es una línea vertical a través de los elementos.

Hay varias opciones sobre cómo espaciar los elementos flexibles a lo largo de la línea que es el eje principal. Uno de los más utilizados es ``justify-content: center;`` que alinea todos los elementos flexibles al centro del contenedor flexible. Otras opciones incluyen:







