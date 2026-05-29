# Selección de la herramienta
Para la solución de este trabajo se utilizó un notebook de Google Colab

# Importar herramientas y establecer rutas de archivos
Se importa Pandas para trabajar con los datasets y sqlite3 para cargar la base de datos y utilizarla. Se crean tambien las rutas de acceso a las tres fuentes, que fueron subidas a Google Drive. Finalmente se establece conexión con la base de datos y concretamente con la tabla Reviews

# Validación de la base de datos y CSV
Se realizan validaciones de prueba para la tabla cargada y se asigna en la variable que la va a contener para ser utilizada mas adelante, en este caso es _**df_base**_. Además se muestran los campos que contiene la tabla.
Para los CSV se los convierte a dataset con pandas y se asignan en variables: df_productos y df_usuarios.

# Preparación de los CSV
Para mezclar correctamente los CSV con la base de datos, se requiere primero que a los CSV se les agregue las ids respectivas de manera aleatoria pero coherente, es decir, de existir productos repetidos, que se les asigne el mismo nombre de producto a sus similares, mismo caso para los usuarios.

## Productos
Primero es necesario tomar todos los id únicos de productos del df_base. Luego se mezclan  aleatoriamente los productos que están en df_productos y se les asignan los ids únicos.

## Usuarios
Similas que con los productos se seleccionan los id unicos de usuarios que estan en df_base, luego se mezclan los usuarios para posteriormente asignar los ids únicos a los usuarios de este CSV.

# Unión del dataset final
Con los 3 datasets listos se los mezcla en uno solo (df_final), para esto primero se mezclan df_base con df_productos en df_final, con ProductId como campo de unión. Luego se mezcla df_final con df_usuarios con UserId como campo de unión. Como último paso de esta sección se convierte el dataset df_vinal a CSV y se lo deja almacenado en el drive.

# Análisis de sentimiento del comentario
Tomando la columna summary y haciendo uso de la herramienta Vader, que es parte de NLTK, se agregó una columna más al dataset, que es el resultado del análisis del resumen del comentario para determinar si es positivo, neutro o negativo.

# Gráfico 1. Distribución general de puntuación otorgada.
<img src="https://raw.githubusercontent.com/MoisesL05/taf_herramientasIA/main/images/grafico1.png" width="450"><br>
Utilizando las puntuaciones otorgadas se establecen los rangos entre 0 a 5 estrellas. Luego se cuentan para cada rango las puntuaciones otorgadas. Utilizando matplotlib se genera un gráfico tipo pastel.

# Gráfico 2. Compras realizadas por mes.
<img src="https://raw.githubusercontent.com/MoisesL05/taf_herramientasIA/main/images/grafico2.png" width="450"><br>
Para este gráfico se utilizó bokeh, primero se realizó la conversión del campo time a fecha para poder extraer correctamente el mes de cada comentario. Luego se cuentan las compras realizadas dentro de cada mes. Finalmente se arma el grafico tipo barras.

# Gráfico 3. Distribución de sentimientos.
<img src="https://raw.githubusercontent.com/MoisesL05/taf_herramientasIA/main/images/grafico4.png" width="450"><br>
Este gráfico es el resultado del análisis del sentimiento de cada comentario. Se utilizó una herramienta de PLN para determinar en una sola palabra el sentimiento expresado por los compradores.

# Gráfico 4. Compras por país.
<img src="https://raw.githubusercontent.com/MoisesL05/taf_herramientasIA/main/images/grafico3.png" width="450"><br>
Para el últimmo gráfico se utilizó pygwalker, como en esta herramienta el gráfico puede ser generado a partir de los campos, se envió solamente una parte filtrada que sirva de muestra, en este caso relacionada al resumen de compras por país.
<br><img src="https://raw.githubusercontent.com/MoisesL05/taf_herramientasIA/main/images/grafico3completo.png" width="450"><br>
En esta última imágen se evidencia todo el ambiente de pygwalker donde se pueden ir intecambiando los campos para genererar gráficos personalizados.