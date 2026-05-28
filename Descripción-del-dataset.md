El dataset se obtuvo de Kaggle, en la siguiente URL:

[Base de datos de revisiones en Amazon](https://www.kaggle.com/datasets/joychakraborty2000/amazon-customers-data)

Se trata de una tabla que contiene las revisiones en puntuación (Score) y en un comentario redactado por el usuario, acerca de la satisfacción de los clientes en su experiencia de compra utilizando el servicio de Amazon. Otros campos relevantes para este trabajo son los id de producto y de usuario, y la fecha, que esta almacenado en formato de tiempo UNIX. Existen otros campos como id de la revision o nombre de perfil, que no se utilizan dentro de la solución de este trabajo.

Por otro lado se utilizan 2 archivos CSV, los cuales son generados dinámicamente utilizando Python y Faker, la idea es crear nombres de productos y nombres de usuario, ya que esto no existe en la base de datos.

El archivo _productos.py_, permite crear dentro de la carpeta data, el archivo _productos.csv_, que contiene 75.000 registros de nombres de productos con su respectiva categoría. Se consideró también que no se repitan nombres dentro de este archivo.

De la misma manera el archivo _usuarios.py_, permite crear el archivo __usuarios.csv__ dentro de la carpeta data. Contiene 260.000 registro de nombres de usuario con país de origen, los nombres no se repiten pero los países si.