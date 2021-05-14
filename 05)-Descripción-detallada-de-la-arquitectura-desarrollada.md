## Comunicación PostgreSQL con la aplicación web:

La aplicación web se comunica con su API la cual se comunica con la base de datos para obtener, editar , eliminar o crear información según sea necesario para cumplir con las especificaciones del proyecto, esto lo realiza mediante servicios que se encuentran en la aplicación WEB, estos servicios están comunicados mediante la librería HTTP 

## Comunicación SQLite con la aplicación web:

La aplicación movil se comunica con su API la cual se comunica con la base de datos en SQL Lite para obtener, editar , eliminar o crear información según sea necesario para cumplir con las especificaciones del proyecto, esto lo realiza mediante servicios que se encuentran en la aplicación movil, estos servicios están comunicados mediante la librería HTTP 

### Comunicación SQLite y PostgreSQL:

Mediante una función a la hora de hacer login y un botón para subir los nuevos datos SQLite actualiza su tabla cada ves que el usuario hace login y recibe los datos a PostgreSQL y actualiza su base de datos de forma contraria si el usuario quiere enviar sus nuevos datos toca un boton para enviarlo y la base de datos que se actualizara sera la de PostgresSQL 