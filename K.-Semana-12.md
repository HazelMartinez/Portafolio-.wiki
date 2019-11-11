8/10/19
***
Los estudiantes dan la clase
Cada grupo debe de explicar un tipo de RAID 


### RAID 0 
Esta configuración tiene bandas, pero no redundancia de datos. Ofrece el mejor rendimiento, pero sin tolerancia a fallas.
No tiene bit de paridad
![](https://github.com/HazelMartinez/Portafolio-/blob/master/RAID0.png)

### RAID 1 
Mirroring, stripping
![](https://github.com/HazelMartinez/Portafolio-/blob/master/RAUID1.png)

### RAID 2: calculamos la paridad, y se coloca en almenos un disco exclusivo. Existe implementacion, Bit level stripping, todos los discos deben rotar sincrinizadamente. 
![](https://github.com/HazelMartinez/Portafolio-/blob/master/RAID2.png)

### RAID 3
Stripping a nivel de bit
tiene bit de paridad
Paridad dedicada
Todos los discos rotan de forma sincronizada
No es comun ver que se utilice 


### RAID 4
 disco exclusivo para la paridad, aseguramos el control de errores. Minimo de 3 discos, la informacion se almacena en dos volumenes dinamicos. Los procesos de escritura se hacen lentos. Especialmente cuando se guardan archivos de informacion grandes
Tiene stripping a nivel de bloque, equivalente al RAID 5. 
Toda la data estan distribuidos entre los diferentes dispositivos. Cada disco opera independiente
Las operaciones de input y output debe ser ejecutada de forma paralela. 

![](https://github.com/HazelMartinez/Portafolio-/blob/master/RAID4.png)

### RAID 5 //Probablemente a utilizar en el proyecto 3

Hay paridad distribuidad
Bloques de nivel de stripping
Distribuye paridad
Si pierdo un disco mi arreglo de discos no falla. 
Requiero de almenos 2 discos. 
Tengo buen rendimiento y redundancia.
Lentas escrituras. Lecturas rapidas.
Es lenta porque tiene que calcular la paridad. La escritura el calcula la informacion de paridad. 

Distribuye la informacion de paridad entre todos los discos. Seguimos teniendo un disco completo para la informacion de paridad. 

Total de espacio disponible es total de discos - 1 (por paridad) 
tomo el tamaño del disco con mejor capacidad de almacenamiento. 
Tomar el disco duro mas pequeño para saber que van a proveer la misma capacidad de almacenamiento. 
A mas dispositivos su sistema se vuelve mas eficiente. 
Al ser redundante es capaz de reponerse ante un fallo de un disco. Hay que reconstruir la informacion 
Mientras el disco no se reponga hay que calcular la informacion para poderla mostrar. 

Tecnica XOR se usa para reconstruir datos y crear paridad. 

![](https://github.com/HazelMartinez/Portafolio-/blob/master/RAID5.png)

### RAID 6 DOBLE DISTRIBUCION DE PARIDAD

Tolereancia de fallos
Bloques de niveles de stripping

![](https://github.com/HazelMartinez/Portafolio-/blob/master/RAID%206.png)