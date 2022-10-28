### **LAB 4 COMUNICACIONES**
## MANEJO DE DATOS

Grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
Resumen: Para este informe, Se desea diseñar un sistema que sea posible la compra y venta de productos agrícolas, donde se utiliza el modulo rfid, reconozca una tarjeta para la obtención de alguno de los productos a interesar, esto se logra por la tarjeta que mantiene un chip y se hace interferencia por medio de radiofrecuencia. 






*********************************************************************************************
Objetivo General: Realizar un sistema de e-commerce para el manejo de compras en línea en un almacén de cadena.
***********************************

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
