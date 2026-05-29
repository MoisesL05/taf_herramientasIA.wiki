Para formar el dataset final que se utilizará en la solución de este trabajo se consideraron tres fuentes:

1. Base de datos SQLite: database.sqlite
1. CSV de productos: productos.csv
1. CSV de usuarios:: usuarios.csv

La base de datos se obtuvo de Kaggle en el siguiente link: [Base de datos de revisiones en Amazon](https://www.kaggle.com/datasets/joychakraborty2000/amazon-customers-data), fue también subida a Google Drive por las limitaciones de tamaño que el repositorio permite subir directamente, el link de descarga esta en README.md.

Se trata de una tabla que contiene las revisiones en puntuación (Score) y un comentario redactado por el usuario, acerca de la satisfacción de los clientes en su experiencia de compra utilizando el servicio de Amazon. Otros campos relevantes para este trabajo son: el resumen del comentario, id de producto, id de usuario y la fecha, que esta almacenada en formato de tiempo UNIX. Existen otros campos como id de la revision o nombre de perfil, que no se utilizan dentro de la solución de este trabajo.

Por otro lado se utilizan 2 archivos CSV, los cuales son generados dinámicamente utilizando Python y Faker, la idea es crear nombres de productos y nombres de usuario, ya que esto no existe en la base de datos.

El archivo _productos.py_, permite crear dentro de la carpeta data el archivo _productos.csv_, que contiene 75.000 registros de nombres de productos con su respectiva categoría. Se consideró también que no se repitan nombres dentro de este archivo.

De la misma manera el archivo _usuarios.py_, permite crear el archivo _usuarios.csv_ dentro de la carpeta data. Contiene 260.000 registro de nombres de usuario con país de origen y edad, los nombres no se repiten pero los países si, la edad fue tomada aleatoriamente.