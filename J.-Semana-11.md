***
01/10/19
***
Jugamos papa caliente

# **Estructuras de almacenamiento externo**
Se clasifican en primarios y secundarios. 
Tambien en dispositivos perifericos

Almacenamiento secundario: Disco Duro, Dispositivos USB, llaves maya. 

_Diferencia entre almacenamiento primario y almacenamiento secundario_

![](https://github.com/HazelMartinez/Portafolio-/blob/master/almacenamiento.jpg)

El almacenamiento primario se refiere al almacenamiento principal de la computadora o memoria principal, que es la memoria de acceso aleatorio o RAM.

El almacenamiento secundario, por otro lado, se refiere a los dispositivos de almacenamiento externos utilizados para almacenar datos a largo plazo.

**Jerarquia de memoria**
![](https://github.com/HazelMartinez/Portafolio-/blob/master/Jerarquia%20memoria%202.jpg)

Hard Disk Drive (Hard Disk HDD): Unidad d ealmacenamiento no volatil. 

La informaciòn que se esta almacenando es persistente.
Los diskos duros almacenan informacion en platos rigidos que flotan rapidamente y tienen superficies magneticas.
Es una unidad sellada que contiene cierta cantidad de platos acomodados como si fueran una pila. Tienen cabezas de lecturas electromagneticas que permiten la lectura y la escritura. 

Los discos duros estan asociados al concepto de acceso directo. 

Un dispositivo tenga acceso directo: Se puede acceder a cualquier campo tardando el mismo tiempo. 
A diferencias de las cintas magentica. 

Los platos son circulares. Son discos metalicos dentro del disco hay varios platos. Tiene un eje fijo, crea diferentes superficies de escritura.Se puede almacenar informaciòn tanto como por arriba como por abajo. 

Se puede leer y escribir en ambas partes del plato. Permite grabar en las superficies pulsos electromagneticos. 
Cada plato esta dividido en miles de circulos concentricos. 
Estan almacenados en las pistas. La psita cero es la de afuera. 
Las pistas almacenan una gran cantidad de informaciòn. 
Pista cero de la parte de arriba y de abajo.
Las pistas se dividen en pequeñas unidades llamadas sectores. Cada sector almacena alrededor de 512 bytes.
Gaps para mantener una estructura de control y correcion de erorres, determinar donde inicia y donde termina otro sector. 
Estan agrupados en clusters. 
 
Son una interfaz entre las superficies magneticas y los componentes electronicos del disco duro. Convierten bits en pulsos magneticos cuando se quieren almecenar datos. Hacen el proceso reverso. 
![](https://github.com/HazelMartinez/Portafolio-/blob/master/discp.jpg)

Cilindro cero: todas las pistas cero de todos los platos. 



***
04/10/19
***
*Hacemos quiz 
*Dibujo del disco

IDE =  Integrated Development Environment incluye ATA y PATA uno es serial y otro paralelo

SCSI significa small computer system interface, conjunto de estandares para conectar un computador con un dispositivo. 

SAS serial ataje version serial del SCSI, se sigue utilizando 

**Arreglos de discos** Trabajo como si estuvieran dentro de un mismo computador. 
Poder las 16 maquinas a trabajar como una sola. Cada uno me permite la capacidad de almacenamiento. 
Puedo reducir el tiempo de guardado y de lectura. 

# Arreglos de discos: 

##  Data Striping
Tecnica para dividir logicamente datos secuenciales como un archivo. 
Dividir un archivo en varias partes. 

## Mirroring
Accion de replicar discos duros en espacios fisicos diferentes para garantizar la continuidad de un sistema. 

Difernecia 1 toma un archivo y hace un division logica para guardarla en otras  partes, replicar la informacion y tenerla en otro lugar. 

## Bit de Paridad (bit de chequeo)
Es un bit que se agrega al final de una cadena binaria. Indica si el numero de bits en el string es par o impar. 
Tecnica sencilla que permite chequeo de errores.

## Bit de paridad par. 

Coloca un 1 si el numero de 1s es impar.

Coloca un 0 si el numero de 0s es par.


## Bit de paridad impar.

Coloca un 1 si el numero de 1s es par.

Coloca un 0 si el numero de 0s es impar.





