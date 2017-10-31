# Testing

Se crearon automatizaciones de test para las funcionalidades básicas de las distintas entidades y así tener un control de que todas las operaciones se realicen correctamente.

Ademas dentro de los casos de test se incluyo la validación de los servicios propios del sistema para que detecte si hay algún error durante el desarrollo de los mismos y verificar, finalizada toda la implementación, el correcto funcionamiento de todos los requerimientos.

Se utilizo la tecnología JUnit para llevar a cabo los casos de test.

Como en JUnit no se puede establecer de una manera sencilla la ejecución de los métodos de una clase de test, se tienen que ejecutar en el siguiente orden:
1. **TestUsuarioREST**
2. **TestSalaREST**
3. **TestCalendarioREST**
4. **TestReunionRest** 