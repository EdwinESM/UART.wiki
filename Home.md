# UART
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







