8/10/19
***
Los estudiantes dan la clase
Cada grupo debe de explicar un tipo de RAID 
RAID 0 
Esta configuración tiene bandas, pero no redundancia de datos. Ofrece el mejor rendimiento, pero sin tolerancia a fallas.
No tiene bit de paridad

RAID 1 
Mirroring, stripping


RAID 2: calculamos la paridad, y se coloca en almenos un disco exclusivo. Existe implementacion, Bit level stripping, todos los discos deben rotar sincrinizadamente. 


RAID 3
Stripping a nivel de bit
tiene bit de paridad
Paridad dedicada
Todos los discos rotan de forma sincronizada
No es comun ver que se utilice 

RAID 4 disco exclusivo para la paridad, aseguramos el control de errores. Minimo de 3 discos, la informacion se almacena en dos volumenes dinamicos. Los procesos de escritura se hacen lentos. Especialmente cuando se guardan archivos de informacion grandes
Tiene stripping a nivel de bloque, equivalente al RAID 5. 
Toda la data estan distribuidos entre los diferentes dispositivos. Cada disco opera independiente
Las operaciones de input y output debe ser ejecutada de forma paralela. 

RAID 5 //Probablemente a utilizar en el proyecto 3
Hay paridad distribuidad
Bloques de nivel de stripping
Distribuye paridad
Si pierdo un disco mi arreglo de discos no falla. 
Requiero de almenos 2 discos. 
Tengo buen rendimiento y redundancia.
Lentas escrituras. Lecturas rapidas.
Es lenta porque tiene que calcular la paridad. La escritura el calcula la informacion de paridad. 

Distribuye la informacion de paridad entre todos los discos. Seguimos teniendo un disco completo para la informacion de paridad. 