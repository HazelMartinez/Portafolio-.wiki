# Martes 13 Agosto

## ¿Cúal es el objetivo de especificar un tipo de puntero?

*Para chequeo de errores
*Para saber cuantos bytes tengo que leer


![](https://github.com/HazelMartinez/Portafolio-/blob/master/Captura%20de%20pantalla%20de%202019-09-06%2012-32-51.png)




![](https://github.com/HazelMartinez/Portafolio-/blob/master/the%20%26.png)


![](https://github.com/HazelMartinez/Portafolio-/blob/master/Captura%20de%20pantalla%20de%202019-09-06%2012-36-59.png)

## Compartir Punteros

Tener más de un puntero apuntando a la misma data. 

![](https://github.com/HazelMartinez/Portafolio-/blob/master/9%20Ejemplo1%20compartirPunteros.png)

![](https://github.com/HazelMartinez/Portafolio-/blob/master/12EJemplo2CompartirPunteros.png)

NOTA: Si se cambia el valor de data (data=256).Cambiará para los demás punteros. 

Shallow Copy: Hacer una copia de la referencia, no de la data.

![](https://github.com/HazelMartinez/Portafolio-/blob/master/11%20ShallowCopy.png)

Deep Copy: 
Copia de la data

![](https://github.com/HazelMartinez/Portafolio-/blob/master/8.2%20EjemploDeepCOpy.png)

Instrucciones del Deep Copy:
	memcpy
	strcpy

NOTA: Esto lleva un poco más de trabajo en caso de ser un array.

![](https://github.com/HazelMartinez/Portafolio-/blob/master/10%20EjemploDeepCopy.png)
