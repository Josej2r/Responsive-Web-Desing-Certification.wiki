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

* ``flex_start``: alinea los elementos al inicio del contenedor flexible. Por una fila, esto empuja los artículos a la izquierda del contenedor. Para una columna, esto empuja los elementos a la parte superior del contenedor. Esta es la alineación predeterminada si no se especifica justify-content.

* `` flex-row``: alinea los elementos al final del contenedor flexible. Por una fila, esto empuja los artículos a la derecha del contenedor. Para una columna, esto empuja los artículos al fondo del contenedor.

* ``space-between``: alinea los elementos al centro del eje principal, con espacio adicional colocado entre los elementos. El primer y el último artículo se empujan hasta el borde del contenedor flexible. Por ejemplo, en una fila, el primer elemento está colocado contra el lado izquierdo del contenedor, el último elemento está contra el lado derecho del contenedor, luego el espacio restante se distribuye uniformemente entre los otros elementos.

* ``space-around``: similar a space-between, pero el primer y el último elemento no están bloqueados en los bordes del contenedor, el espacio se distribuye alrededor de todos los elementos con medio espacio en cada extremo del contenedor flexible.

* ``space-evely``: distribuye el espacio de manera uniforme entre los elementos flexibles con espacio completo en cada extremo del contenedor flexible.

Un ejemplo ayuda a mostrar esta propiedad en acción. Agregue la propiedad CSS justify-content al elemento #box-container y asígnele un valor de center.

__Bonus__

Pruebe las otras opciones para la propiedad justify-content en el editor de código para ver su diferencias. Pero tenga en cuenta que un valor de center es el único que superará este desafío.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/align-elements-using-the-justify-content-property.html)

### Use the justify-content Property in the Tweet Embed

En el último desafío mostró un ejemplo de la propiedad justify-content. Para la inserción de tweets, esta propiedad se puede aplicar para alinear los elementos en el elemento .profile.name.

Agregue la propiedad CSS justify-content al elemento .profile-name del encabezado y establezca el valor en cualquiera de las opciones del último desafío.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-justify-content-property-in-the-tweet-embed.html)

### Align Elements Using the align-items Property

La propiedad ``align-items`` es similar a ``justify-content``. Recuerde que la propiedad justify-content alineó los elementos flexibles a lo largo del eje principal. Para las filas, el eje principal es una línea horizontal y para las columnas es una línea vertical. 

Los contenedores flexibles también tienen un cross axis (eje transversal) que es el opuesto del eje principal. Para las filas, el eje transversal es vertical y para las columnas, el eje transversal es horizontal. 

CSS ofrece la propiedad de align-items para alinear los elementos flexibles a lo largo del eje transversal. Para una fila, le dice a CSS cómo empujar los elementos en toda la fila hacia arriba o hacia abajo dentro del contenedor. Y para una columna, cómo empujar todos los elementos hacia la izquierda o hacia la derecha dentro del contenedor.

Los diferentes valores disponibles para align-items incluyen:

* ``flex-start``: alinea los elementos al inicio del contenedor flexible. Para las filas, esto alinea los elementos a la parte superior del contenedor. Para las columnas, esto alinea los elementos a la izquierda del contenedor.

* ``flex-end``: alinea los elementos al final del contenedor flexible. Para las filas, esto alinea los elementos al fondo del contenedor. Para las columnas, esto alinea los elementos a la derecha del contenedor.

* ``center``: alinear elementos al centro. Para las filas, esto alinea verticalmente los elementos (igual espacio encima y debajo de los elementos). Para las columnas, esto los alinea horizontalmente (igual espacio a la izquierda y a la derecha de los elementos).
* ``strech``: estirar los artículos para llenar el contenedor flexible. Por ejemplo, los elementos de las filas se estiran para llenar el contenedor flexible de arriba a abajo. Este es el valor predeterminado si no se especifica ningún valor de elementos de alineación.

* ``baseline``: alinear elementos a sus líneas de base. La línea base es un concepto de texto, piense en ella como la línea en la que se ubican las letras.

Un ejemplo ayuda a mostrar esta propiedad en acción. Agregue la propiedad CSS align-items al elemento #box-container y asígnele un valor de centro.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/align-elements-using-the-align-items-property.html)

### Use the align-items Property in the Tweet Embed

El último desafío introdujo la propiedad align-items y dio un ejemplo. Esta propiedad se puede aplicar a algunos elementos del tweet para alinear los elementos flexibles dentro de ellos. 

Agregue la propiedad CSS align-items al elemento .follow-btn del encabezado. Establecer el valor al centro.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/tree/master/Codes_CSS_Flexbox)

### Use the flex-wrap Property to Wrap a Row or Column

CSS flexbox tiene un función para dividir un elemento flexible en varias filas o columnas. Por defecto, un contenedor flexible se ajustará a todos los elementos flexibles. Por ejemplo, una fila estará en una sola línea.

Sin embargo, el uso de la propiedad ``flex-wrap`` le dice a CSS que ajuste los elementos. Esto significa que los elementos adicionales se mueven a una nueva fila o columna. El punto de ruptura de dónde ocurre el envoltorio depende del tamaño de los artículos y del tamaño del contenedor.

CSS también tiene opciones para la dirección del ajuste:

* ``nowrap``: esta es la configuración predeterminada y no ajusta los elementos.

* ``wrap``: ajusta los elementos de izquierda a derecha si están en una fila, o de arriba a abajo si están en una columna.

* `` wrap-reverse``: ajusta los elementos de derecha a izquierda si están en una fila, o de abajo hacia arriba si están en una columna.

El diseño actual tiene demasiados cuadros para una fila. Agregue la propiedad CSS flex-box al elemento #box-container y dele un valor de wrap.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-flex-wrap-property-to-wrap-a-row-or-column.html)

### Use the flex-shrink Property to Shrink Items

Hasta ahora, todas las propiedades en los desafíos se aplican al contenedor flexible (el padre de los elementos flexibles). Sin embargo, hay varias propiedades útiles para los elementos flexibles.

El primero es la propiedad ``flex-shrink``. Cuando se usa, permite que un articulo se encoja si el contenedor flexible es demasiado pequeño. Los elementos se reducen cuando el ancho del contenedor principal es menor que el ancho combinado de todos los elementos flexibles dentro de el.

La propiedad flex-shrink toma números como valores. Cuanto mayor sea el número, mas se reducirá en comparación con los otros elementos en el contenedor. Por ejemplo, si un articulo tiene un valor de contracción flexible de 1 y el otro tiene un valor de contracción flexible de 3, el que tiene el valor de 3 se reducirá tres veces más que el otro.

Agregue la propiedad CSS flex-shrink a #box-1 y #box-2. De a #box-1 un valor de 1 y #box-2 un valor de 2.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-flex-shrink-property-to-shrink-items.html)

### Use the flex-grow Property to Expand Items

Lo opuesto a flex-shrink es la propiedad flex-grow. Recuerde que el encogimiento flexible controla el tamaño de los artículos cuando contenedor se encoge. La propiedad ``flex-grow`` controla el tamaño de los elementos cuando se expande el contenedor principal.

Usando un ejemplo similar del último desafío, si un articulo tiene un valor de flex-grow de 1 y el otro tiene un valor de 3, el que tiene el valor 3 crecerá tres veces más que el otro.

Agregue la propiedad CSS flex-grow a #box-1 y #box-2. De un valor de 1 y 2 respectivamente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-flex-grow-property-to-expand-items.html)

### Use the flex-basis Property to Set the Initial Size of an Item

La propiedad ``flex-basis`` especifica el tamaño inicial del elemento antes de que CSS realice ajustes con flex-shrink o flex-grow.

Las unidades utilizadas por la propiedad de flex-basis son las mismas que otras propiedades de tamaño (px, em, %, etc). El valor auto dimensiona los elementos según el contenido.

Establezca el tamaño inicial de los flex-basic. Agregue la propiedad CSS de flex-basic tanto a #box-1 y #box-2. Dé a #box-1 un valor de 10em y #box-2 un valor de 20em.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-flex-basis-property-to-set-the-initial-size-of-an-item.html)

### Use the flex Shorthand Property

Hay un acceso directo disponible para establecer varias propiedades flex a la vez. Las propiedades de flex-grow y flex-shrink y flex-basis se pueden configurar juntas mediante la propiedad ``flex``;

Por ejemplo, ``flex: 1 0 10px;`` configúra el elemento para  flex-grow:1, flex-shrink:0, y flex-basis:10px;.

La configuración predeterminada de la propiedad es: `` flex: 0 1 auto;``.

Agregue la propiedad CSS flex a #box-1 y #box-2. Dé a #box-1 los valores de flex-grow:2 , flex-shrink:2 y flex-basis: 150px. Dé a #box-2 los valores de flex-grow:1, flex-shrink:1 y flex-basis:150px.

Estos valores harán que #box-1 crezca para llenar el espacio extra al doble de la tasa de #box-2 cuando el contenedor es mayor a 300px y se contrae al doble de la tasa de #box-2 cuando el contenedor tiene menos de 300px. 300px es el tamaño combinado de los valores de flex-basis de los dos cuadros.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-flex-shorthand-property.html)

### Use the order Property to Rearrange Items

La propiedad de ``order`` se usa para indicarle a CSS el orden de cómo apareceran los elementos flexibles en el contenedor flexible. Por defecto, los elementos aparecerán en el mismo orden en que vienen en el código fuente HTML. La propiedad toma números como valores y se pueden usar números negativos.

Agregue la propiedad order a #box-1 y #box-2. De un valor de 2 y 1 respectivamente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-order-property-to-rearrange-items.html)

### Use the align-self Property

La propiedad final para los elementos flexibles es ``align-self``. Esta propiedad le permite ajustar la alineación de cada elemento individualmente, en lugar de configurarlos todos a la vez. Esto es útil ya que otras técnicas de ajuste comunes que utilizan las propiedades CSS, ``float``, ``clear`` y ``vertical-align`` no funcionan en elementos flexibles.

`` align-self`` acepta los mismos valores que ``align-items`` y anulará cualquier valor establecido por la propiedad align-items.

Agregue la propiedad CSS align-self a ambas #box-1 y #box-2, con un valor de center y flex-end respectivamente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Flexbox/use-the-align-self-property.html)














