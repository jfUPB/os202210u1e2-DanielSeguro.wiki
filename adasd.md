# **Shell Unix**

## **Problema general**
Se implementará un intérprete de línea de comandos (CLI) o, como se conoce más comúnmente, un shell. El shell debe funcionar de esta manera básica: cuando escribes un comando, el shell crea un proceso hijo que ejecuta el comando que has introducido y luego solicita más entradas del usuario cuando ha terminado.

# **Especificaciones del programa**
Shell básico: wish
Este shell es básicamente un bucle interactivo: imprime repetidamente un prompt wish> , analiza la entrada, ejecuta el comando especificado en esa línea de entrada, y espera a que el comando termine. Esto se repite hasta que el usuario escribe exit.

El shell puede ser invocado sin argumentos o con un solo argumento; cualquier otra cosa es un error. Aquí está la forma sin argumentos:

`prompt> ./deseo`
`wish> `

En este punto, wish se está ejecutando, y está listo para aceptar comandos. Escriba lo que quiera.

El modo anterior se denomina modo interactivo, y permite al usuario escribir los comandos directamente. El intérprete de comandos también admite un modo por lotes, que lee la entrada desde un archivo por lotes y ejecuta los comandos desde allí. Así es como se ejecuta el shell con un archivo por lotes llamado batch.txt:

`prompt> ./wish batch.txt`

Una diferencia entre los modos batch e interactivo: en el modo interactivo, se imprime un prompt (wish> ). En el modo por lotes, no se imprime ningún prompt.

La estructura del shell es tal que, crea un proceso para cada nuevo comando (la excepción son los comandos incorporados, discutidos más adelante). El shell es capaz de analizar un comando y ejecutar el programa correspondiente al comando.
Por ejemplo, si el usuario escribe ls -la /tmp, el shell ejecutará el programa /bin/ls con los argumentos dados -la y /tmp.

# **Estructura**
## Shell básico
El shell es muy simple (conceptualmente): se ejecuta en un bucle while, pidiendo repetidamente la entrada que le indique qué comando debe ejecutar. Luego ejecuta ese comando. El bucle continúa indefinidamente, hasta que el usuario teclea el comando incorporado exit, momento en el que sale. Y ya está.

## Rutas
El usuario debe especificar una variable path para describir el conjunto de directorios en los que buscar los ejecutables; el conjunto de directorios que componen el path se denomina a veces la ruta de búsqueda del shell. La variable path contiene la lista de todos los directorios a buscar, en orden, cuando el usuario escribe un comando.

La ruta inicial del shell contiene un directorio: /bin'.

## Comandos incorporados
Cada vez que el shell acepta un comando, debe comprobar si el comando es un comando incorporado o no. Si lo es, no debe ejecutarse como otros programas. En su lugar, su shell invocará su implementación del comando incorporado. Por ejemplo, para implementar el comando incorporado exit, simplemente llame a exit(0); en el código fuente de su deseo, que entonces saldrá del shell.

En este proyecto, debes implementar exit, cd y path como comandos integrados.

* exit: Cuando el usuario teclea exit, su shell debería simplemente llamar a la llamada del sistema exit con 0 como parámetro. Es un error pasar cualquier argumento a exit.
* cd: cd siempre toma un argumento (0 o >1 argumentos deben ser señalados como un error). Para cambiar directorios, utilice la llamada al sistema chdir() con el argumento suministrado por el usuario; si chdir falla, también es un error.
* path: El comando path toma 0 o más argumentos, con cada argumento separado por espacios en blanco de los demás. Un uso típico sería el siguiente: wish> path /bin /usr/bin, que añadiría /bin y /usr/bin a la ruta de búsqueda del shell. Si el usuario establece que la ruta esté vacía, el shell no podrá ejecutar ningún programa (excepto los comandos incorporados). El comando path siempre sobrescribe la antigua ruta con la nueva ruta especificada.

## Redirección
Muchas veces, un usuario del shell prefiere enviar la salida de un programa a un archivo en lugar de a la pantalla. Por lo general, un shell proporciona esta buena característica con el carácter >. Formalmente esto se denomina redirección de la salida estándar.

Si un usuario escribe ls -la /tmp > output, no se imprimirá nada en la pantalla. En su lugar, la salida estándar del programa ls sería redirigida a la salida del archivo. Además, la salida de error estándar del programa también se redirigirá a la salida del archivo.

Si el archivo de salida existe antes, el shell lo sobrescribiría (después de truncarlo).

El formato exacto de la redirección es un comando (y posiblemente algunos argumentos) seguido del símbolo de redirección seguido de un nombre de archivo. Los operadores de redirección múltiples o los archivos múltiples a la derecha del signo de redirección son errores.

## **Comandos paralelos**
Su shell también permitirá al usuario ejecutar comandos paralelos. Esto se logra con el operador ampersand de la siguiente manera:

wish> cmd1 & cmd2 args1 args2 & cmd3 args1
En este caso, en lugar de ejecutar cmd1y luego esperar a que finalice, su shell debe ejecutar cmd1, cmd2y cmd3(cada uno con los argumentos que el usuario le haya pasado) en paralelo, antes de esperar a que finalice cualquiera de ellos.

Luego, después de iniciar todos esos procesos, debe asegurarse de usar wait() (o waitpid) para esperar a que se completen. Una vez realizados todos los procesos, devuelva el control al usuario como de costumbre (o, si está en modo por lotes, pase a la siguiente línea).