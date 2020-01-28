# CSS Grid

## Introduction to the CSS Grid Challenges

CSS grid te ayuda a crear fácilmente diseños web complejos. Funciona convirtiendo un elemento HTML en un contenedor de cuadrícula con filas y columnas para que coloque los elementos secundarios donde desee dentro de la cuadrícula.

### Create Your First CSS Grid

Convierta cualquier elemento HTML en un contenedor de cuadrícula estableciendo su propiedad de ``display`` en ``grid``. Esto le brinda la capacidad de utilizar todas las demás propiedades asociadas con CSS Grid.

Nota: En CSS grid, el elemento primario se denomina contenedor y sus elementos secundarios se denominan elementos.

Cambie el display de div con la calase ``container`` a ``grid``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/create-your-first-css-grid.html)

### Add Columns with grid-template-columns

Simplemente crear un elemento de cuadrícula no te lleva muy lejos. También debe definir la estructura de la cuadrícula. Para agregar algunas columnas a la cuadrícula, use la propiedad ``grid-template-columns`` en un contenedor de cuadrícula como se muestra a continuación:

```
.container {
  display: grid;
  grid-template-columns: 50px 50px;
}
```
Esto le dará a su cuadrícula dos columnas que tienen cada una 50px de ancho. El número de parámetros dados a la propiedad grid-template-colums indica el número de columnas en la cuadricula, y el valor de cada parámetro indica el ancho de cada columna.

Dela al contenedor de cuadrícula tres columnas de 100px cada una.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/add-columns-with-grid-template-columns.html)

### Add Rows with grid-template-rows

La cuadrícula que creó en el último desafío establecerá el número de filas automáticamente. Para ajustar las filas manualmente, use la propiedad ``grid-template-rows`` de las misma manera que usó ``grid-template-colums`` en el desafío anterior.

Agregue dos filas a la cuadrícula que tengan 50px aproximadamente cada una.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/add-rows-with-grid-template-rows.html)

### Use CSS Grid units to Change the Size of Columns and Rows

Puede usar unidades absolutas y relativas com px y em en CSS Grid para definir el tamaño de filas y columnas. También puedes usar estos:

``fr``: establezca la columna o fila en una fracción del espacio disponible.

``auto``: establece la columna o fila al ancho o alto de su contenido automáticamente.

``%``: ajusta la columna o fila al ancho porcentual de su contenedor.

Aquí está el código que genera la salida en la vista previa:

```
grid-template-columns: auto 50px 10% 2fr 1fr;
```
Este fragmento crea cinco columnas. La primera columna es tan ancha como su contenido, la segunda columna es de 50px , la tercera columna es el 10% de su contenedor, y para las dos últimas columnas; el espacio restante se divide en tres secciones, dos se asignan para la cuarta columna y una para la quinta.

Haga una cuadrícula con tres columnas cuyos anchos sean los siguientes: 1fr, 100px y 2fr.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/use-css-grid-units-to-change-the-size-of-columns-and-rows.html)

### Create a Column Gap Using grid-column-gap

Hasta ahora, en las cuadrículas que ha creado, las columnas se han ajustado entre sí. A veces quieres un espacio entres las columnas. Para agregar un espacio entre las columnas, use la propiedad ``grid-column-gap`` de esta manera:

```
grid-column-gap: 10px;
```
Esto crea 10px de espacio vació entre todas nuestras columnas.

Dé a las columnas en la cuadrícula un espacio de 20px.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/create-a-column-gap-using-grid-column-gap.html)

### Create a Row Gap using grid-row-gap

Puede agregar un espacio entre las filas de una cuadrícula utilizando ``grid-row-gap`` de la misma manera que agregó un espacio entre columnas en el desafío anterior.

Crea un espacio para las filas de 5px de altura.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/create-a-row-gap-using-grid-row-gap.html)

### Add Gaps Faster with grid-gap

``grid-gap`` es una propiedad abreviada para grid-row-gap y grid-column-gap de los dos desafíos anteriores que es más conveniente de usar. Si grid-gap tiene un valor, creará un espacio entre todas las filas y columnas. Sin embargo, si hay dos valores, usará el primero para establecer el espacio entre las filas y el segundo valor para las columnas. 

Use el grid-gap para introducir un espacio de 10px entre las filas y un espacio de 20px entre las columnas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/add-gaps-faster-with-grid-gap.html)

### Use grid-column to Control Spacing

Hasta este punto, todas las propiedades que se han discutido son para contenedores de cuadrícula. La propiedad de ``grid-column`` es la primera que se usa en los elementos de cuadrícula.

Las líneas horizontales y verticales hipotéticas que crean la cuadrícula se denominan _lines_. Estas líneas están numeradas comenzando con 1 en la esquina superior izquierda de la cuadrícula y se mueven hacia la derecha para columnas y hacia abajo para filas.

Para controlar la cantidad de columnas que consumirá un elemento, puede usar la propiedad de columna de cuadrícula junto con los números de línea en los que desea que el elemento comience y se detenga.

Aquí hay un ejemplo:

```
grid-column: 1 / 3;
```
Esto hará que el elemento comience en la primera línea vertical de la cuadrícula a la izquierda y se extienda hasta la tercera línea de la cuadrícula, consumiendo dos columnas.

haga que el elemento con la clase item5 consuma las dos últimas columnas de las cuadrícula.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/use-grid-column-to-control-spacing.html)

### Use grid-row to Control Spacing

Por supuesto, puede hacer que los elementos consuman varias filas al igual que con las columnas. Defina las líneas horizontales en las que desea que comience un elemento y se detenga al usar la propiedad ``grid-row`` en un elemento de cuadrícula.

Haga que el elemento con la clase item5 consuma las dos últimas filas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/use-grid-row-to-control-spacing.html)

### Align an Item Horizontally using justify-self

En CSS grid, el contenido de cada elemento se encuentra en un cuadro que se denomina celda. Puede alinear la posición del contenido dentro de su celda horizontalmente utilizando la propiedad ``justify-self`` en un elemento de la cuadricula. Por defecto, esta propiedad tiene un valor de ``strech``, lo que hará que el contenido llene todo el ancho de la celda. Esta propiedad CSS Grid también acepta otros valores:

``start``:  alinea el contenido a la izquierda de la celda.

``center``: alinea el contenido en el centro de la celda.

``end``: alinea el contenido  a la derecha de la celda.


Use la propiedad ``justify-self`` para centrar el elemento con la clase ``item2``.

El código con la solución se encuentra aquí:[Download]()




