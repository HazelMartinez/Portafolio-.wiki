Martes 13 Agosto
¿Cúal es el objetivo de especificar un tipo de puntero?
*Para chequeo de errores
*Para saber cuantos bytes tengo que leer

    • Utilizamos un puntero para gestionar variables que están en el heap o en el stack. 
    • Para asiganar un valor se usa el operador &
    • Para obtener el valor del puntero se usa *

¿Cuál es el valor por defecto de un puntero?
Bad Value    *random address.

Importante: Siempre inicializar punteros.
Null es igual a cero. Pero referenciar un puntero a Null causa un runtime error.




The * Operator
*Me da el valor de la variable.
*Va a la izquierda.
*Operador de-referencia a un puntero.
*NO dereferenciar un puntero a Nulo.


//Se realiza este ejercicio en parejas
















Compartir Punteros

Tener más de un puntero apuntando a la misma data. 

































NOTA: Si se cambia el valor de data (data=256).Cambiará para los demás punteros. 

Shallow Copy: Hacer una copia de la referencia, no de la data.





Deep Copy: Copia de la data

Instrucciones del Deep Copy:
	memcpy
	strcpy

NOTA: Esto lleva un poco más de trabajo en caso de ser un array.


