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

### 



