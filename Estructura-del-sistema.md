# Estructura del sistema

***
En la siguiente pagina se mostrara como esta planteada la aplicación a través de diferentes diagramas.

## Diagrama de Paquetes
![](https://github.com/LucasPagadizabal/Arquitectura/blob/master/WebContent/images/d.pack.png)

### Paquete entidades

![imagen de diagrama entre entidades](url de imagen)

La entidades están diseñadas de la siguiente manera:


**Usuario**: La entidad usuario es la que gestiona la aplicación. Administra la creación, edición y borrado de reuniones, como así también puede aceptar invitaciones de otros usuarios a diferentes reuniones. Otra funcionalidad de la entidad es que puede crear diferentes calendarios.

**Calendario**: La entidad calendario es la encargada de guardar las reuniones. Cada calendario posee un usuario como dueño, pero también pueden ser compartidos a otros usuarios. Las reuniones guardadas pueden ser creadas por el usuario dueño o puede ser una reunión a la cual el dueño fue invitado.

**Reunión**: La entidad reunión guarda la información de las fechas de inicio y fin de la misma, el lugar donde se va a llevar a cabo y la lista de usuarios que fueron invitados. También posee una referencia al calendario donde fue creada.
Este elemento posee la funcionalidad de saber si se superpone con otra reunión. 

**Sala**: La entidad sala modela el lugar donde se va a llevar a cabo la reunión. Contiene la lista de reuniones en la cual se van a realizar en dicha lugar. La funcionalidad destacada de esta entidad es saber si las reuniones se superponen.

**Notificación**: La entidad notificación tiene el propósito de actuar como invitación, posee el usuario al cual invitar y la reunión a asistir. Cada usuario posee una lista de notificaciones a las cuales puede aceptar o rechazar.

### Paquete servicios

