# **Contexto**

Para este ejercicio, se ideo un problema en el que tenemos un computador que es el observador, y una impresora que se "suscribe" al computador, al computador se le notifica cuando la impresora realiza una impresión.

# **Solucion**
* Se implementa las estructuras en C como interfaces para el observable y para el observador, con los métodos requeridos por el patrón de diseño.
* En la carpeta ejemplo, se encuentran las estructuras en C de computador e impresora, en las cuales se implementan los métodos establecidos.
* En la carpeta pruebas se encuentra el archivo prueba.c , el cual se encargará de instanciar las clases y de ejecutar el ejemplo del patrón de diseño en funcionamiento.

# **Ejemplo**
* Se crea una instancia de la impresora.
* Se crea una instancia del computador.
* Se hace una impresión, asociando con el método a las dos instancias
* Se destruye la instancia de impresora
* Se destruye la instancia de computador