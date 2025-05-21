# Introducción
La comunicación entre una placa de desarrollo como el Arduino y una Raspberry Pi es una herramienta útil para comprender los principios de transmisión de datos entre dispositivos a través del puerto serial. Este trabajo tiene como propósito establecer una conexión básica entre ambos sistemas mediante un canal serial USB, permitiendo el envío y recepción de mensajes de forma controlada.

# Descripción
En este trabajo se establece una comunicación entre una placa Arduino y una Raspberry Pi mediante un canal serial USB, con el objetivo de enviar una secuencia de mensajes desde el Arduino y recibirlos e imprimirlos en tiempo real desde la Raspberry.

**Se emplean las siguientes herramientas:**
* Arduino UNO. 
* Raspberry Pi. (con sistema Linux)
* Lenguaje C++ en el entorno de Arduino.
* Python 3 con la librería pyserial.
* Puerto serial (/dev/ttyACM0) como medio de comunicación.

**Los siguientes elementos garantizan el correcto funcionamiento del sistema:**
* La velocidad de transmisión serial. (9600 baudios)
* La sincronización entre los mensajes enviados y el buffer de recepción.
* El uso de Serial.println() en Arduino y readline() en Python para una interpretación clara de losq datos.

# Metodología
Se codificó un programa en Arduino que envía 7 mensajes de texto por el puerto serial, uno cada segundo. En paralelo, se programó un script en Python que detecta y muestra cada mensaje recibido por el puerto /dev/ttyACM0.

**Entradas:**
* Programa en Arduino con los mensajes predefinidos.
* Señales USB transmitidas hacia la Raspberry Pi.

**Salidas:**
* Mensajes impresos en consola mediante Python.
* Flujo visual en tiempo real de la transmisión.

**Condiciones de operación del experimento::**
* Comunicación estable y sin errores en el puerto serial.
* Energía suficiente para ambos dispositivos.
* Prueba realizada en entorno controlado sin interferencias en el puerto USB.


# Explicación de los codigos
## Codigo de Arduino
![image](https://github.com/user-attachments/assets/a5df354e-e09c-409e-9c43-c0fce46f88ce)
* Aqui declaramos un arreglo de cadenas de texto, al cual llamamos "mensajes".
* Siendo que cada elemento sería un mensaje enviado por serial.

![image](https://github.com/user-attachments/assets/3a7be847-9be4-4af1-b0e5-17afad36f626)
* Establece cuantos mensajes hay en total.
* Se crea un contador para llevar el control del número de mensajes enviados.

![image](https://github.com/user-attachments/assets/92123207-ad99-4092-886d-468c89a4b4eb)}
* La funciíon que solo se ejecuta una vez al iniciar el Arduino.
* Inicia y establece la comunicación serial a 9600 baudios. 

**NOTA: Esta velocidad debe coincidir con la del receptorr**

![image](https://github.com/user-attachments/assets/01c76e4a-dd96-44f7-9535-de685e11e848)
* Ahora empieza el loop, el cual se estara ejecuntando una y otra vez de manera infinita.
> *  Dentro del if  se estara comprobando si aun hay mensajes por enviarse, en el caso de que si, se enviara el mensaje actual por el puerto seria con "Serial.println()".
> * Se incrementara el contador para enviar el siguiente en el siguiente ciclo.
> * Y esperara un segundo por el delay establecido.

* Una vez enviado los 7 mensajes, no entrara al if, por lo cual no hara nada más.

## Codigo de Python (Raspberry)
![image](https://github.com/user-attachments/assets/2d3a8e51-6aee-4d73-8bef-b9990ff2715f)
* Esta es una linea especial llamada shebang, usada en Linuxx para decir que este script debera ejecutarse en python 3.

![image](https://github.com/user-attachments/assets/1195e2e6-e5c0-4a67-9b92-ad9cd53bbef4)
* Se importa el módulo serial de PySeria, el cual nos permite comunicaarnos con puertos seriales.

![image](https://github.com/user-attachments/assets/4361b711-78d8-4b1a-be5f-42bf7860aa1a)
* Aqui se indica el punto de entrada del programa.

![image](https://github.com/user-attachments/assets/9213407e-1676-4407-931f-1b8429c44674)
* La primera linea abra una conexión serial en el puerto "/dev/ttyACM0" a 9600 baudios y tambien se declara "timeout=1", que nos permite tener una espera de 1 segundo entre mensaje.
* La segunda linea limpia el buffer de entrada, lo que descarta cualquier dato viejo que haya quedado antes de iniciar.

![image](https://github.com/user-attachments/assets/5e60b522-4512-49ed-9fff-e5ad05497cfc)
* Dentro del bucle se establece un if el cual estara revisando si hay datos esperando a ser leidos en el puerto serial.
> * La funcion ser.in_waiting te dice cuántos bytes hay listos para leer.
* En la siguiente linea, se lee la linea completa hasta encontrar un salto de línea "\n"
> * dedode ('utf-8') convierte los bytes a texto.
> * rstrip() elimina los espacios y saltos de línea del final.
* Y por ultimo se imprime la línea recibida en la terminal de la Raspberry Pi.

# Resultados
En la siguiente liga hay un video donde se aprecia los resultados de la practica.
* https://drive.google.com/file/d/1FYjT17MZqxm31dWAINwMR5mn7JN5JJ5Y/view?usp=sharing

# Conlusión
La correcta configuración del puerto serial y la coincidencia en los parámetros de comunicación (baudios, codificación de caracteres) son cruciales para obtener resultados fiables, en estos entornos como es el de Arduino, Python los cuales nos permitieron una comunicación efectiva entre microcontroladores. Pero este tipo de configuración puede ser utilizada para sistemas más complejos como el monitoreo de sensores, transmisión de datos IoT, etc.

* Para mejorar o modificar la respuesta del sistema se pueden ajustar:
> * El tiempo entre envíos (delay())
> * La capacidad de respuesta del script Python (agregando logs, interfaz gráfica, etc.)












