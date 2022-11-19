### **LAB 4 COMUNICACIONES**
## MANEJO DE DATOS

Grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
Resumen: Para este informe, Se desea diseñar un sistema que posibilite monitorear el cuidado de un cultivo, donde se busca regular el suministro de agua que se le da a un cultivo por medio de un potenciómetro conectado al protocolo RS485 donde se transmite los datos del valor de voltaje que varia el potenciómetro, todo esto para lograr controlar la apertura y cierre del caudal del agua, la transmisión de datos se visualizara en la LCD. Por otro lado se hace uso de un sensor de humedad y temperatura para el reconocimiento de los valores que se presenten en tiempo real, en ese instante si la temperatura se encuentra por encima del rango especificado, o si es el caso la humedad se encuentre por debajo de los limites propuestos sé active la bomba de agua para regar el cultivo. Teniendo los datos recopilados por medio del lector tarjeta MicroSD bus SPI con esto se logra tener una bitácora o informe de dichos datos de temperatura y humedad por medio de alguna interfaz de visualización, además también nos ayudará para el control del cultivo.
Por ultimo se busca implementar una base de datos el cual se muestre la cantidad de personas autorizadas que ingresan y salgan del cultivo, para ello se hace uso del Modulo RFID el cual permite reconocer las veces que entren por medio de una tarjeta que mantiene un chip y se hace interferencia por medio de radiofrecuencia, todo esto para la apertura de la puerta de ingreso. Además cuando entren personas no autorizadas dará un alerta o aviso por medio de la plataforma Ubidots al correo electrónico.
Finalmente se busca realizar un sistema de control de riego y monitorización de cultivos inteligente a través de transmisión serial y protocolo de comunicación RS485, comunicación Http, correo electrónico y modulo RFID a través de una aplicación inteligente para facilitar tareas, ahorrar tiempo y costos dentro de la agricultura.

*********************************************************************************************
*********************************************************************************************
INTRODUCCION:
> > Uno de los retos que se presentan en la actualidad es impulsar soluciones que estén alineadas con los objetivos de desarrollo sostenible, ya que estos abarcan a grandes rasgos temas económicos, sociales y ambientales, por tanto, la tecnología presenta un papel fundamental en la búsqueda y desarrollo de soluciones innovadoras que posibiliten el bienestar humano. Por ello, en el presente laboratorio se integran los objetivos relacionados con la industria, innovación, producción y consumo responsables, desde la integración de un enfoque de internet de las cosas, basado en la necesidad que presenta la agricultura en temas de tecnificación, mejora de procesos agroindustriales y aprovechamiento de territorios. 
Se toma como caso de estudio los cultivos ya que es uno de los lugares que ha tenido que migrar de los cultivos tradicionales a otros tipos de cultivos para mitigar impactos de pérdidas de cosechas, mantener la rentabilidad y mitigar los desperdicios de insumos, debido al deterioro que presentan actualmente los suelos a causa de cultivos intensivos y uso de fertilizantes.  Por lo anterior se desarrolla la investigación y el análisis de los procesos de producción para identificar los aspectos más relevantes en términos de monitoreo y control de este tipo de cultivos, con el fin de plantear una propuesta de diseño para un prototipo con un enfoque de IoT en el marco de desarrollo de soluciones tecnológicas para el mejoramiento del agro. Seguido de esto, se desarrolla la elección más adecuada de elementos tecnológicos que finalmente serán implementados en un ambiente simulado. 

*************************************
MARCO TEORICO:
Para lograr entender el objetivo de esta practica debemos definir algunos conceptos antes de seguir con el cumplimiento de cada requisito propuesto por la guía:
MODULO RFID:
La tecnología identificación por radiofrecuencia o RFID  (Radio Frequency Identification) es un sistema capaz de identificar objetos a través de un identificador único (UID) como si fuera un DNI gracias a la radiofrecuencia. El sistema RFID consta de dos componentes principales: una etiqueta RFID o transpondedor y un lector RFID o transceptor. La etiqueta RFID tiene diferentes formatos. Puede ser una pegatina como la que colocan en productos de supermercados para evitar su robo, en una tarjeta de plástico, en un llavero e incluso puede ir debajo de la piel como en los animales. Hay etiquetas RFID de solo lectura. Estas etiquetas son grabadas con el identificador en el proceso de fabricación.
Sin embargo hay otro tipo de etiquetas RFID que son de lectura y escritura. Una etiqueta de este tipo puede cambiar su información gracias a los lectores RFID como RC522 que permiten leer y escribir etiquetas RFID de este tipo. Por otro lado está el lector RFID o transceptor. En realidad este componente no solo lee información, también es capaz de emitir una señal de radiofrecuencia.
![image](https://user-images.githubusercontent.com/111610135/198721278-0af4f4e1-2452-4936-8d06-28a0b37c0206.png)
 
Figura 1. RFID

¿COMO FUNCIONA?:
La alimentación del lector RFID y de la etiqueta RFID es diferente. Un módulo como el RC522 debe estar conectado a la red eléctrica para funcionar. Es lo normal.
¿Qué pasa con las etiquetas RFID?¿cómo se alimenta este tipo de tarjetas?
Las típicas pegatinas RFID que van en muchos productos no tienen ninguna batería o fuente de alimentación. Ni tampoco las tarjetas de control de acceso basadas en RFID.

**********************************

**************
# DESARROLLO DE LA PRACTICA
## MATERIALES:
- Modulo RFID
- RS485
- I2c
- Bomba de agua (Servomotor)
- Arduino
- Lector MicroSD (SPI)
- LCD
- Potenciómetro
- DHT11 sensor de humedad y temperatura
- Sensor Sharp
- Jumpers
- Resistencias
- Ubidots
- Modulo ESP8266
****************
## PROCEDIMIENTO:
- Se quiere diseñar un sistema que nos permita monitorear el cuidado de un cultivo, Para esto se busca poder regular el suministro de agua que se le da a la planta mediante el uso de un potenciómetro, con el cual se graduara la velocidad de salida del caudal de agua, este potenciómetro estará conectado a un protocolo RS485 el cual nos permitirá transmitir los datos del valor del potenciómetro para conocer la velocidad de caudal de la bomba mediante una LCD. Por otra parte con el uso de un sensor de humedad y temperatura vamos a monitorear estas variables del sensor en el sistema, para que al momento de que la temperatura esté muy alta se active la bomba de agua para regar la planta y cuando la humedad esté muy baja, también se active esta misma bomba de agua, se van a recopilar estos datos mediante el lector tarjeta MicroSD bus SPI el cual nos permitira ademas de tener estos datos presentes para el control, poder obtener una bitácora o informe de estos datos de temperatura y humedad mediante alguna interfaz de visualización. Adicionalmente se busca proteger el cultivo de animales o roedores que quieran afectar el cultivo, para esto se colocará un buser que pite al momento de detectar la presencia de un roedor simulara algún tipo de instrumento para repeler animales que afecten al cultivo , esto mediante el uso de algún sensor sharp que detecte la presencia de un animal u objeto.

Esquema: 
![image](https://user-images.githubusercontent.com/111610135/201226073-46ddc1c5-6e60-4a49-8b6a-d267625febc9.png)

Figura 2.

## DESCRIPCION:
Para el desarrollo de esta practica, el proceso se dividió en diversas partes, para hacer uso de los diferentes protocolos, a continuación se desglosan:

***********
# A: 
> > Se realizó la toma de diferentes sensores los cuales nos ayudarán a monitorear un cultivo agrícola, uno de estos sensores es el sensor de humedad, para el cual realizamos la toma de información a través del ADC de Arduino, luego se determinó que se visualizará en una LCD con comunicación I2C, también el valor de la Humedad será enviado a través del puerto serial para su visualización en tiempo real a través de una aplicación móvil. 
* Implementación del Circuito del sensor de Humedad.

![image](https://user-images.githubusercontent.com/111610135/201227007-ce570145-66f3-4b45-9b96-5f36f965638a.png)

Figura 3.

* Valores recopilados por el sensor en la LCD.

![image](https://user-images.githubusercontent.com/111610135/201227126-26f7c05d-3dc5-41f5-ba10-5d787f006c50.png)

Figura 4.

*Datos del sensor en Ide Arduino

![image](https://user-images.githubusercontent.com/111610135/201227276-aaac8339-b0f2-4386-b090-450647f8e50e.png)

Figura 5. 

Como podemos observar el sensor de humedad nos indica que tan húmeda se encuentra la tierra, en base a esto se activa una bomba de agua que será el riego de nuestro cultivo y en nuestro montaje es simulado con el motor. 

**************
# B:
> > Por otra parte hablaremos de la comunicación SPI que utilizaremos en el proyecto y los adelantos en investigación del módulo que utilizaremos para el almacenamiento de datos de nuestro proyecto Agro tecnológico. 
 
*Lector de memoria MicroSD 

![image](https://user-images.githubusercontent.com/111610135/201227473-553eae58-b07e-44cf-88a7-f15097cd00db.png)


Figura 6.

Este módulo cuenta con una interfaz SPI que son los 4 primeros pines y alimentación a 5V. 
 
Este módulo cuenta con un Bus SPI que en 
inglés se denomina Serial Peripheral Interfaz, la comunicación por SPI y el Arduino tendremos 4 conexiones en las que el Arduino tomará el rol del maestro y un dispositivo como esclavo que sería en nuestro caso el lector MicroSD 
MOSI : Master Out Slave In es decir Maestro sale , esclavo ingresa. Esto indica el sentido de circulación de los datos que podremos observar en la Figura (6) con las flechas de color Azul. 
MISO : Master In Slave Out es decir maestro ingresa, esclavo sale. Esto indica también el sentido de la circulación de datos como lo podemos observar el la Figura (6) con las flechas de color verde. 

SCK : Reloj Serie (Serial clock) , este es el reloj serie, el cual genera los pulsos de reloj para la sincronización de los datos entre maestro y esclavo.   
SS : Selector , este nos permite habilitar al dispositivo esclavo y es necesario aunque tengamos un solo esclavo.  
Por cada dispositivo esclavo conectado se requiere un SS (Selector de esclavo) como lo podemos observar el la Figura (5) podemos observar que el mosi,miso y sck se pueden compartir entre los dispositivos conectados a diferencia del ss que tiene que ser independiente para cada dispositivo esclavo conectado. 
* Pines y Funciones SPI

![image](https://user-images.githubusercontent.com/111610135/201227933-c62b69fb-a11e-499d-a1c3-9c2abe662831.png)

Figura 7.

El hecho de tener dos líneas independientes para la recepción y envió de datos entre maestro y esclavo permite una alta velocidad de comunicación y además el envío y recepción en simultáneo que lleva el nombre de full-duplex (envio y recepcion simultanea) para alta velocidad.  Esta es una característica que hace más relevante a la comunicación SPI que es más rápida que la I2C y está en el orden de los Mbits por segundo, algunos dispositivos esclavos no tienen la necesidad de enviar y recibir datos, puede ser que solo necesite recibir del maestro o solo enviarle cómo podemos observar en la Figura (7). 

*Bus SPI

![image](https://user-images.githubusercontent.com/111610135/201228031-def40651-c7d8-4edf-a241-064a67f07051.png)

Figura 8.

Finalmente se simuló el circuito de conexión entre el Módulo MicroSD de comunicación SPI con Arduino.   
* Simulación del Montaje SPI

![image](https://user-images.githubusercontent.com/111610135/201228158-856df8e2-32e7-4c84-b3e6-f16a33ef200e.png)

Figura 9. 

*Montaje con el Protocolo RS485
![image](https://user-images.githubusercontent.com/111610135/201393204-435a3caa-4155-46f0-b4af-ebb53a22d4c3.png)

Figura 10.

***************
# C:
> > Ahora se inicia añadiendo las librerías para Arduino del modulo ESP32, teniendo esto se programa en Arduino para la comunicación y transferencia de datos con Ubidots, ya que se describe el token y pin de variables de la plataforma, logrando el intercambio de los datos propuestos por cada sensor: en el caso de del Sharp la identificación de movimiento en el huerto, se puede determinar como amenaza del cultivo y en el caso del Higrómetro reconoce la humedad de la tierra con el protocolo RS485 es capaz de transmitir estos datos a Ubidots, además se busca reconocer los limites de la variable de humedad si esta por debajo se activara la bomba de agua, como se vio en la parte A descrita anterior. También se configura un botón en Ubidots, al oprimirlo se enviara una alerta o notificación al correo. 
* Implementación del Circuito

![image](https://user-images.githubusercontent.com/111610135/201230249-d93b70c6-cc13-46c1-8ff1-42aeaf944086.png)

Figura 11.

Como se puede observar en la Fig [10] se implemento el sensor de humedad para el intercambio de datos al Ubidots en el cual se logra reflejar el comportamiento del sensor de humedad, como el del Sharp identificando una distancia, para el sensor de temperatura se dejo un potenciómetro ya que en el momento no nos había llegado.

*Variables de Ubidots = Comportamiento de los sensores.

![image](https://user-images.githubusercontent.com/111610135/197270525-f76be5cb-9eb4-4ad1-8def-c498c99ffc37.png)

Figura 11.

El comportamiento reflejado es del sensor Sharp el cual se interactuó variando la distancia, de allí se programo en Ubidots que cada vez que la distancia fuera mayor a 2000 enviara una notificación al correo, informando que habría posibilidades de que haya presencia de un animal frente al fruto del cultivo. 

Por ultimo, se deja el código usado en el panel de Code el cual se logró transferir y controlar el envió de datos de información. 
*************************
# D:
> > Se debe hacer un sistema el cual realiza un conteo del ingreso de personas al cultivo, una vez la tarjeta pasa por el lector de RFID. El sistema debe consolidar el numero de entradas totales de personas autorizadas en la plataforma Ubidots. Además, si entra personal no autorizado debe notificar de Ubidots por medio de correo electrónico dando aviso o alerta. 


*Circuito completo
![image](https://user-images.githubusercontent.com/111610135/201392785-78814009-739b-447a-a201-84654dc44892.png)

Figura 12.

*Video TikTok
https://vm.tiktok.com/ZMFmBa2sC/


## CONCLUSIONES:
*El RS485 admite varios transceptores conectados a la misma linea, es decir, permite crear una red. Además Este protocolo de comunicación permite el intercambio de datos bidireccional a través de un par de hilos trenzados.

*Se logra determinar la interferencia de datos con el módulo de wifi mediante Ubidots se alcanza a reflejar los datos como la distancia, con el sensor Sharp y se actualiza cada vez que lo requiera.

*Se utilizó el aplicativo de Ubidots para enviar una notificación o alerta de los dispositivos vinculados al programa cuando se cumplía un límite programado con antelación, recibimos esta alerta al correo electrónico, aunque también podríamos haber enviado está alerta por llamado, mensaje o algunas otras posibilidades que nos brinda la Ubidots para este tipo de notificaciones.

*Se logro la implementación del modulo RFID el cual permite la comunicación por medio de una tarjeta que mantiene un chip y se hace interferencia por medio de radiofrecuencia, para la implementación de pagos con tarjeta, o tener el control de la abertura para el ingreso a algún lugar.
