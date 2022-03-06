# **Observables y observadores**

En ambos se deben seguir los siguientes pasos:
* Se requiere crear dos archivos, un archivo `"nombre".h` y un archivo `"nombre".c`
* El archivo .h tendrá la declaración de la estructura de la clase. 
* Se requiere incluir los archivos `observer.h` y `observable.h`. Estos archivos son en los que se crearon las estructuras como interfaces con los métodos necesarios para el correcto funcionamiento del patrón observer.
* En el archivo .c se escribe toda la lógica de los métodos del archivo .h

# **¿Cómo usar?**

1. Clonamos el repositorio localmente.

1. Se utiliza el comando `gcc -Wall -c "nombre".c -o "nombre".o` para cada uno de los archivos .c del repositorio.

1. Luego de ejecutar este comando para todos los archivos .c, tendremos todos los archivos .o

1. Por ultimo se utiliza el comando `gcc -Wall "Todos los archivos .o" -o "ejecutable"`, y asi se genera el ejecutable del programa.

1. Para ejecutar el programa usamos el comando `./"ejecutable"`


