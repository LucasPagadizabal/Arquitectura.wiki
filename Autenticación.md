# Sistema de autenticación
***

El sistema verifica el nombre de usuario y contraseña de la entidad usuario, si son correctas se genera un token de acceso 
y se guarda en una estructura de Map, donde la key es el nombre de usuario y el valor el token generado.

Cuando el usuario quiera volver a consumir un servicio REST el sistema verifica si el mismo existe en el Map ya mencionado.

Con esto se logra una capa de autorización para tener mas seguridad sobre los servicios.


