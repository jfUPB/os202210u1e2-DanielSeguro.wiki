# **Shell Unix**

## **Problema general**
Se implementará un intérprete de línea de comandos (CLI) o, como se conoce más comúnmente, un shell. El shell debe funcionar de esta manera básica: cuando escribes un comando, el shell crea un proceso hijo que ejecuta el comando que has introducido y luego solicita más entradas del usuario cuando ha terminado.

# **Especificaciones del programa**
Shell básico: wish
Este shell es básicamente un bucle interactivo: imprime repetidamente un prompt wish> , analiza la entrada, ejecuta el comando especificado en esa línea de entrada, y espera a que el comando termine. Esto se repite hasta que el usuario escribe exit.

El shell puede ser invocado sin argumentos o con un solo argumento; cualquier otra cosa es un error. Ejemplo sin argumentos:

`prompt> ./deseo`
`wish> `

El modo anterior se denomina modo interactivo, y permite al usuario escribir los comandos directamente. El intérprete de comandos también admite un modo batch, que lee la entrada desde un archivo batch y ejecuta los comandos desde allí. Así seria un ejemplo con archivo batch.txt:

`prompt> ./wish batch.txt`

Una diferencia entre los modos batch e interactivo: en el modo interactivo, se imprime un prompt (wish> ). En el modo batch, no se imprime ningún prompt.

La estructura del shell crea un proceso para cada nuevo comando (la excepción son los comandos incorporados). El shell es capaz de analizar un comando y ejecutar el programa correspondiente al comando.
Por ejemplo, si el usuario escribe ls -la /tmp, el shell ejecutará el programa /bin/ls con los argumentos dados -la y /tmp.

# **Estructura**
## Shell básico
Se ejecuta en un bucle while, pidiendo repetidamente la entrada que le indique qué comando debe ejecutar. Luego ejecuta ese comando. El bucle continúa indefinidamente, hasta que el usuario teclea el comando incorporado exit, momento en el que sale y termina.

## Rutas
El usuario debe especificar una variable path para describir el conjunto de directorios en los que buscar los ejecutables; el conjunto de directorios que componen el path se denomina a veces la ruta de búsqueda del shell. La variable path contiene la lista de todos los directorios a buscar, en orden, cuando el usuario escribe un comando.

La ruta inicial del shell contiene un directorio: /bin'.

## Comandos incorporados
Cada vez que el shell acepta un comando, debe comprobar si el comando es un comando incorporado o no. Si lo es, no debe ejecutarse como otros programas. En su lugar, su shell invocará su implementación del comando incorporado.

En este proyecto, se debe implementar exit, cd y path como comandos integrados.

* exit: Cuando el usuario teclea exit, su shell debería simplemente llamar a la llamada del sistema exit con 0 como parámetro. Es un error pasar cualquier argumento a exit.
* cd: cd siempre toma un argumento (0 o >1 argumentos deben ser señalados como un error). Para cambiar directorios, utilice la llamada al sistema chdir() con el argumento suministrado por el usuario; si chdir falla, también es un error.
* path: El comando path toma 0 o más argumentos, con cada argumento separado por espacios en blanco de los demás. Un uso típico sería el siguiente: wish> path /bin /usr/bin, que añadiría /bin y /usr/bin a la ruta de búsqueda del shell. Si el usuario establece que la ruta esté vacía, el shell no podrá ejecutar ningún programa (excepto los comandos incorporados). El comando path siempre sobrescribe la antigua ruta con la nueva ruta especificada.

## Redirección
Muchas veces, un usuario del shell prefiere enviar la salida de un programa a un archivo en lugar de a la pantalla. 

Si un usuario escribe ls -la /tmp > output, no se imprimirá nada en la pantalla. En su lugar, la salida estándar del programa ls sería redirigida a la salida del archivo. 

Si el archivo de salida existe antes, el shell lo sobrescribiría.

El formato exacto de la redirección es un comando seguido del símbolo de redirección seguido de un nombre de archivo. Los operadores de redirección múltiples o los archivos múltiples a la derecha del signo de redirección son errores.

## **Comandos paralelos**
La shell también permitirá ejecutar comandos paralelos. Esto se logra con el operador ampersand:

wish> cmd1 & cmd2 args1 args2 & cmd3 args1
En este caso, en lugar de ejecutar cmd1 y luego esperar a que finalice, la shell debe ejecutar cmd1, cmd2y cmd3 en paralelo, antes de esperar a que finalice cualquiera de ellos.

Luego, después de iniciar todos esos procesos, se debe usar wait() (o waitpid) para esperar a que se completen. 