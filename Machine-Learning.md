## Pasos

### Pre procesado de datos
Es crucial este paso de procesar y limpiar los datos, sin limpiar los datos antes de trabajar, nuestros algoritmos de machine learning no serán capaces de hacer el trabajo de precisión correctamente.

#### Variables
Existen 2 tipos de variables:
- Dependientes: Aquellas que intentamos predecir
- No dependientes: Aquellas que suministramos al algoritmo de machine learning

### Datos faltantes
Los datos por lo general no van a llegar ni limpios, ni completos, así que en caso de datos faltantes podemos optar por ciertas opciones:
- Eliminar la fila u observación(quedamos con menos datos), es un enfoque válido pero peligroso porque estamos haciendo desaparecer datos del conjunto original y si es información crucial, se volverá un problema.
- Tomar los datos del dataset y reemplazar los valores desconocidos por la media (la más común)

### Datos categóricos
Columnas que en lugar de tener datos numéricos, cuenta con valores que sirven para clasificar o categorizar los datos, (un registro puede ser aleman, español. si compró o no. etc).

Las categorías no son datos numéricos, por lo tanto hay que tenerlos muy en cuenta al momento de usarlos en un modelo lineal, logístico. etc

Por lo tanto la primera fase de limpieza y pre procesado, incluye detectar esas columnas con datos categóricos y traducirlos a números que si se podrán usar en la ecuación.
Pero surge un problema, supongamos que tengo paises [España, Alemania, Francia] -> [0, 1, 2], para un modelo España sería menor a Alemania por sus valores numéricos. De aqui la importancia de entender sobre datos categoricos y ordinales, los ordinales si tiene orden y uno puede ser considerado mayor que otro (como tallas de ropa s, m)


### Variables dummy o one hot encoder
Es una forma de traducir una categoría que no tiene orden(puramente categorica) a un conjunto de tantas columnas como categorias existan, las filas cada columna se llenan con 0 y 1, haciendo referencia a la categoría que pertenece el dato

### Dividir dataset en entrenamiento y test
La idea es que el algorito aprenda y sea capaz de predecir mediante patrones, no que se aprendo los valores de memoria (el conocido sobre ajuste o over fiting).
Por lo tanto el 70 u 80% del conjunto de datos que tenemos se utilizará para crear un modelo (**fase de entrenamiento**), el restante se usará para evaluar (**fase de testing**)

### Escalar datos
Para saber si un dato se aproxima a otro, se usa lo que en matematicas se conoce como la distancia euclidea.
Escalar significa normalizar(para que los datos esten en el mismo rango de valores) un ejemplo es escalar entre -1 y 1, donde la edad menor va a -1 y la mayor a 1.

Hay 2 conceptos:
- Estandarización
- Normalización