# Estructura del sistema

***
En la siguiente pagina se mostrara como esta planteada la aplicación a través de diferentes diagramas.

## Diagrama de Paquetes
![](https://github.com/LucasPagadizabal/Arquitectura/blob/master/WebContent/images/d.pack.png)

* ### Paquete entidades
La entidades están diseñadas de la siguiente manera:

![](https://github.com/LucasPagadizabal/Arquitectura/blob/master/WebContent/images/d.entidades.png)


**Usuario**: La entidad usuario es la que gestiona la aplicación. Administra la creación, edición y borrado de reuniones, como así también puede aceptar invitaciones de otros usuarios a diferentes reuniones. Otra funcionalidad de la entidad es que puede crear diferentes calendarios.

**Calendario**: La entidad calendario es la encargada de guardar las reuniones. Cada calendario posee un usuario como dueño, pero también pueden ser compartidos a otros usuarios. Las reuniones guardadas pueden ser creadas por el usuario dueño o puede ser una reunión a la cual el dueño fue invitado.

**Reunión**: La entidad reunión guarda la información de las fechas de inicio y fin de la misma, el lugar donde se va a llevar a cabo y la lista de usuarios que fueron invitados. También posee una referencia al calendario donde fue creada.
Este elemento posee la funcionalidad de saber si se superpone con otra reunión. 

**Sala**: La entidad sala modela el lugar donde se va a llevar a cabo la reunión. Contiene la lista de reuniones en la cual se van a realizar en dicha lugar. La funcionalidad destacada de esta entidad es saber si las reuniones se superponen.

**Notificación**: La entidad notificación tiene el propósito de actuar como invitación, posee el usuario al cual invitar y la reunión a asistir. Cada usuario posee una lista de notificaciones a las cuales puede aceptar o rechazar.

* ### Paquete servicios

La aplicación permite acceso a diferentes servicios REST que implementan las funciones básicas de persistencia en la base de datos CRUD(create,read,update,delete) y funcionalidades especificas del sistema:

***UsuarioREST**

***ReunionesREST**

***CalendarioREST**

***SalaREST**

* ### Paquete Login

La aplicación cuenta con un sistema de Logeo, para realizar la autenticación y verificarla antes de realizar cualquier consulta REST. La entidad usuario posee atributos donde se especifican el nombre de usuario y contraseña, el sistema toma esta información y la verifica su autenticidad, para luego generar un token de acceso

**Más Información**: [Sistema de autenticación](https://github.com/LucasPagadizabal/Arquitectura/wiki/Autenticaci%C3%B3n)


