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

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/align-an-item-horizontally-using-justify-self.html)

### Align an Item Vertically using align-self

Del mismo modo que puede alinear un elemento horizontalmente, también hay una manera de alinearlo verticalmente. Para hacer esto, utiliza la propiedad ``align-self`` en un elemento. Esta propiedad acepta los mismo valores que justify-self del último desafío.

Alinee el elemento con la clase del item3 verticalmente al end.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/align-an-item-vertically-using-align-self.html)

### Align All Items Horizontally using justify-items

A veces, desea que todos los elementos de su cuadrícula CSS compartan la misma alineación. Puede usar las propiedades aprendidas previamente y alinearlas individualmente, o puede alinearlas todas a la vez horizontalmente utilizando justify-items en su contenedor de cuadrícula. Esta propiedad puede aceptar los mismo valores que aprendió en los desafíos anteriores, la diferencia es que moverá todos los elementos de nuestra cuadrícula a la alineación deseada.

Use esta propiedad para centrar todos nuestros items horizontalmente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/align-all-items-horizontally-using-justify-items.html)

### Align All Items Vertically using align-items

El uso de la propiedad ``align-items`` en un contenedor de cuadrícula establecerá la alineación vertical para todos los elementos de nuestra cuadrícula. 

Úselo ahora para mover todos los elementos al final de cada celda.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/align-all-items-vertically-using-align-items.html)

### Divide the Grid Into an Area Template

Puede agrupar celdas de su cuadrícula en un área y asignarle un nombre personalizado. Haga esto usando ``grid-template-areas`` en el contenedor de esta manera:

```
grid-template-areas:
  "header header header"
  "advert content content"
  "footer footer footer";
```
El código anterior combina las tres celdas superiores en un área denominada header, las tres celdas inferiores en un área footer, y forma dos áreas en la fila central; advert y content. Nota: Cada palabra en el código representa una celda y cada par de comillas representa una fila. Además de las etiquetas personalizadas, puede usar un punto (.). Para designar una celda vacía en la cuadrícula.

Coloque la plantilla de área de modo que la celda etiquetada como advert se convierta en celda vacía.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/divide-the-grid-into-an-area-template.html)

### Place Items in Grid Areas Using the grid-area Property

Después de crear una plantilla de área para su contenedor de cuadrícula, como se muestra en el desafío anterior, puede colocar un elemento en su área personalizada haciendo referencia al nombre que le dio. Para hacer esto, use la propiedad de ``grid-area`` en un elemento como este:

```
.item1 {
  grid-area: header;
}
```
Esto permite que la cuadrícula sepa que desea que la clase item1 vaya en el área denominada header. En este caso, el elemento utilizará toda la fila superior porque esa fila completa se denomina área de encabezado.

Coloque un elemento con la clase item5 en el área de footer utilizando la propiedad grid-area.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/place-items-in-grid-areas-using-the-grid-area-property.html)

### Use grid-area Without Creating an Areas Template

La propiedad de ``grid-area`` que aprendió en el último desafío se puede usar de otra manera. Si su cuadrícula no tiene una plantilla de áreas para hacer referencia, puede crear un área sobre la marcha para que un elemento se coloque así:

`` item1 { grid-area: 1/1/2/4; }``

Esto está utilizando los números de línea que aprendió anteriormente para definir dónde estará el área para este elemento. Los números en el ejemplo anterior representa estos valores:

`` grid-area: horizontal line to start at / vertical line to start at / horizontal line to end at / vertical line to end at;``

Entonces, el elemento en el ejemplo consumirá las filas entre las líneas 1 y 2, y las columnas entre las líneas 1 y 4.

Usando la propiedad grid-area coloque el elemento item5 entre las líneas horizontales tercera y cuarta y entre las líneas verticales primera y cuarta.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/use-grid-area-without-creating-an-areas-template.html)

### Reduce Repetition Using the repeat Function

Cuando utilizó ``grid-template-columns`` y ``grid-template-rows`` para definir la estructura de una cuadrícula, ingresó un valor para cada fila o columna que creó.

Digamos que desea una cuadrícula con 100 filas de la misma altura. No es muy práctico insertar 100 valores individualmente. Afortunadamente, hay una mejor manera: mediante el uso de la función ``repeat`` para especificar la cantidad de veces que desea que se repita su columna o fila, seguido de una coma y el valor que desea repetir. 

Aquí hay un ejemplo que crearía la cuadrícula de 100 filas, cada fila de 50px de alto.

`` grid-template-rows: repeat(100, 50px);``

También puede repetir múltiples valores con la función de repetición e insertar la función entre otros valores al definir una estructura de cuadrícula. Así es como se ve:

`` grid-template-columns: repeat(2, 1fr 50px) 20px;``

Esto se traduce en:

`` grid-template-columns: 1fr 50px 1fr 50px 20px;``

Nota: el 1 fr 50px se repite dos veces seguido de 20px.

Use ``repeat`` para eliminar la propiedad grid-template-columns.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/reduce-repetition-using-the-repeat-function.html)

### Limit Item Size Using the minmax Function

Hay otra función incorporada para usar con ``grid-template-rows`` y ``grid-template-rows`` llamada ``minmax``. Se utiliza para limitar el tamaño de los elementos cuando el contenedor de cuadrícula cambia de tamaño. Para hacer esto, debe especificar el rango aceptable para su artículo. Aquí hay un ejemplo:

`` grid-template-columns: 100px minmax(50px, 200px);``

En el código anterior, grid-template-columnas está configurado para crear dos columnas; el primero tiene un ancho de 100px y el segundo tiene un ancho mínimo de 50px y un ancho máximo de 200px.

Usando la función minmax, reemplace el 1fr en la función de repetición con un tamaño de columna que tenga el ancho mínimo de 90px y el ancho máximo de 1fr, y cambie el tamaño del panel de vista previa para ver el efecto.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/limit-item-size-using-the-minmax-function.html)

### Create Flexible Layouts Using auto-fill

La función de repetición viene con una opción llamada autocompletar. Esto le permite insertar automárticamente tantas filas o columnas del tamaño deseado como sea posible, dependiendo del tamaño del contenedor. Puede crear diseños flexibles al combinar ``auto-fill`` con ``minmax`` , de esta manera:

``` repeat(auto-fill, minmax(60px, 1fr));```

Cuando el contenedor cambia de tamaño, esta configuración sigue insertando columnas de 60px y estirándolas hasta que pueda insertar otra.
Nota: Si su contenedor no puede acomodar todos sus artículos en una fila, los moverá a uno nuevo.

En la primera cuadrícula, use autocompletar con repeat para llenar la cuadrícula con columnas que tengan un ancho mínimo de 60px y un máximo de 1fr. Luego cambie el tamaño de la vista previa para ver la acción de auto-fill.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/create-flexible-layouts-using-auto-fill.html)

### Create Flexible Layouts Using auto-fit

``auto-fit`` funciona casi de manera idéntica al llenado automático. La única diferencia es que cuando el tamaño del contenedor excede el tamaño de todos los artículos combinados, el auto-fill sigue insertando filas o columnas vacías y empujan sus artículos hacia un lado, mientras que ``auto-fit`` contrae esas filas o columnas vacías y estira sus artículos para que se ajusten al tamaño del contenedor.

Nota:Si su contenedor no puede acomodar todos sus artículos en un fila, los moverá a uno nuevo.

En la segunda cuadrícula, use el auto-fit con repeat para llenar la cuadrícula con columnas que tengan un ancho mínimo de 60px y máximo de 1fr. Luego, cambie el tamaño de la vista previa para ver la diferencia.

El código con la solución se encuentra aquí:[Download]()

### Use Media Queries to Create Responsive Layouts

CSS grid puede ser una manera fácil de hacer que su sitio sea más receptivo mediante el uso de consultas de medios para reorganizar las áreas de cuadrícula, cambiar las dimensiones de una cuadrícula y reorganizar la ubicación de los elementos.

En la vista previa, cuando el ancho de la ventana gráfica es de 300px o más, el número de columnas cambia de 1 a 2. El área de publicidad ocupa la columna izquierda por completo.

Cuando el ancho de vista es de 400px o más, haga que el área del encabezado ocupe completamente la fila superior y el área de pie de página ocupe la fila inferior por completo.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/use-media-queries-to-create-responsive-layouts.html)

### Create Grids within Grids

Convertir un elemento en una cuadrícula solo afecta el comportamiento de sus descendientes directos. Entonces, al convertir un descendiente directo en una cuadrícula, tiene una cuadrícula dentro de una cuadrícula.

Por ejemplo, al establecer las propiedades de display y grid-template-columns del item3, crea una cuadrícula dentro de su cuadrícula.

Convierta el item3, en una cuadrícula de dos columnas con un ancho auto y 1fr usando display y grid-template-columns.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/Responsive-Web-Desing-Certification/blob/master/Codes_CSS_Grid/create-grids-within-grids.html)



