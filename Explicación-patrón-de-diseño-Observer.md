# **¿Qué es?**

Es uno de los patrones de diseño de software más populares. Esta herramienta ofrece la posibilidad de definir una dependencia uno a uno entre dos o más objetos para transmitir todos los cambios de un objeto concreto de la forma más sencilla y rápida posible. Para conseguirlo, puede registrarse en un objeto (observado) cualquier otro objeto, que funcionará como observador. El primer objeto, también llamado sujeto, informa a los observadores registrados cada vez que es modificado.

# **Usos**

El patrón Observer es útil cuando se utiliza la programación basada en eventos. Por ejemplo, supongamos que tenemos un subproceso escuchando un socket, cada vez que se proporciona un mensaje al oyente, queremos alertar a diferentes subprocesos de que se produjo un mensaje. En nuestro caso de estudio, imagina que una cámara web está conectada a la computadora. Cada vez que la webcam detecta un movimiento queremos que el ordenador esté alerta. La computadora tendrá que registrarse en la cámara web para los eventos entrantes. también podemos imaginar un servicio de verificación que recibirá una notificación en caso de que algo salga mal con una parte de la computadora.

# **Funcionamiento**

El patrón Observer trabaja con dos tipos de actores: por un lado, el sujeto, es decir, el objeto cuyo estado quiere vigilarse a largo plazo. Por otro lado, están los objetos observadores, que han de ser informados de cualquier cambio en el sujeto.

![](https://github.com/DanielSeguro/Imagenes/blob/main/Sustentacion/JEJEJE.png)


