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