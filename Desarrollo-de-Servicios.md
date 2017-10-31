# Desarrollo de Servicios

En la siguiente sección se explica las diferentes funcionalidades que se pedían en las consignas.

***
**A.** Para llevar a cabo este inciso colocamos una propiedad en el archivo persistence.xml para que cree la base de datos si no está creada.

**B.**  Para crear cada objeto pedido desarrollamos diferentes métodos de creación.  
**createUsuario()** : crea una instancia de la clase Usuario. Se crea un calendario por defecto **createCalendario()**: crea una instancia de la clase Calendario. Para la creación de un calendario decidimos que debe llevar un dueño, no puede ser null

**C.**  
**c.a)** Para este inciso tomamos la decisión de construir una consulta jpql para que traiga todos los usuarios de la base de datos.  
**c.b)** Para traer todas las reuniones dado un dia y un usuario, decidimos también llevarla a cabo con una consulta jqpl. Traemos todas las reuniones en la cual participe el usuario dado y que se lleven a cabo el mismo dia que te pasen por parámetro. El método que se utiliza es “**getReunionesByUserAndDay()**”.  
**c.c)** Para este inciso lo llevamos a cabo con una consulta jqpl, ya que aprovechamos el BETWEEN de la consulta para definir los parámetros del rango de fechas.  El método que se utiliza es “**getReunionesEntreFechas()**”.  
**c.d)** Para este inciso utilizamos una consulta jpql, dado el dni del usuario, la fecha de inicio y fin de la reunión por parámetros utilizamos el método "**getReunionesSuperpuestas()**". Todas las reuniones que se superpongan con las fechas dadas son retornadas en una lista.  

**D.**
Para la creación de diferentes reuniones implementamos el método **createReunion()**, en el cual crea una instancia de la clase Reunión.  
Para crear una reunión se necesita que se asocie a un calendario.  
Dado el calendario, se lleva a cabo la búsqueda de que si esa reunión no se superpone con ninguna otra reunión en ese calendario.  

**E.**
En este ítem pensamos que lo mejor era crear una consulta jpql que traiga todas las reuniones creadas. El método que devuelve todas las reuniones es el “**getAllReuniones**”.  

**F.** Este inciso vimos que se puede resolver de la misma forma que el inciso “C.c” asique podemos utilizar el método “**getReunionesEntreFechas()**”.
