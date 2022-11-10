### **LAB 4 COMUNICACIONES**
## MANEJO DE DATOS

Grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
Resumen: Para este informe, Se desea diseñar un sistema que posibilite monitorear el cuidado de un cultivo, donde se busca regular el suministro de agua que se le da a un cultivo por medio de un potenciómetro conectado al protocolo RS485 donde se transmite los datos del valor de voltaje que varia el potenciómetro, todo esto para lograr controlar la apertura y cierre del caudal del agua, la transmisión de datos se visualizara en la LCD. Por otro lado se hace uso de un sensor de humedad y temperatura para el reconocimiento de los valores que se presenten en tiempo real, en ese instante si la temperatura se encuentra por encima del rango especificado, o si es el caso la humedad se encuentre por debajo de los limites propuestos sé active la bomba de agua para regar el cultivo. Teniendo los datos recopilados por medio del lector tarjeta MicroSD bus SPI con esto se logra tener una bitácora o informe de dichos datos de temperatura y humedad por medio de alguna interfaz de visualización, además también nos ayudará para el control del cultivo.
Por ultimo se busca implementar una base de datos el cual se muestre la cantidad de personas autorizadas que ingresan y salgan del cultivo, para ello se hace uso del Modulo RFID el cual permite reconocer las veces que entren por medio de una tarjeta que mantiene un chip y se hace interferencia por medio de radiofrecuencia, todo esto para la apertura de la puerta de ingreso. Además cuando entren personas no autorizadas dará un alerta o aviso por medio de la plataforma Ubidots al correo electrónico.
Finalmente se busca realizar un sistema de control de riego y monitorización de cultivos inteligente a través de transmisión serial y protocolo de comunicación RS485, comunicacion Http, correo electronico y modulo RFID a través de una aplicación inteligente para facilitar tareas, ahorrar tiempo y costos dentro de la agricultura.

*********************************************************************************************
*********************************************************************************************
INTRODUCCION:
> > 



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
## PROCEDIMIENTO:
- Se debe hacer un sistema el cual realiza un conteo del ingreso de personas al cultivo, una vez la tarjeta pasa por el lector de RFID. El sistema debe consolidar el numero de entradas y notificar el numero de entradas totales diarias al correo o un mensaje de texto. Además, 
