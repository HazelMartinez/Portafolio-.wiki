
***

# Calidad en el software
***

Calidad en el proceso.
Calidad en el producto.

QA, QC, Testing

## QA: 
**Aseguramiento de la calidad**
Asegurar que el proceso de desarrollo o de mantenimiento es adecuado y con objetivo de garantizar que se cumplan los objetivos del producto. 
Aplicar calidad (Auditoria)


## QC: 
**Control de calidad**
Evaluar el producto que se está desarrollando, 

## Testing
Actividades para el control de calidad. 
Evaluar si el producto se esta elaborando en el proceso. 
Ejecuto pruebas para encontrar defectos. 

El problema de no hacer pruebas es que mi producto se ve afectado. 
QA y QC son esenciales para encontrar calidad en el software.

Sí solo tengo QA me puedo afectar. 
Que es calidad:ISO da características si esta desacuerdo es porque cumple con ellas. 

### Requerimiento funcional

Algo que pueda realizar el producto que hacemos.


### Requerimiento no funcional

Archivos de calidad, atributos de calidad. Describe como debe de hacerlo. 

### ISO
Se divide en metricas extremas, internas, modelo calidad, calidad de las métricas. 

Enfocado en el producto no en el proceso. 

El modelo define atributos internos y externos de calidad (atributos estáticos).

Los atributos externos relacionados a como el software se comporta ante ciertas circunstancias. 


### External and internal quality

Atributos relacionados con funcionalidad. 
Confiabilidad, usabilidad, eficiencia, mantenibilidad, portabilidad. 
Confiabilidad = Como el software mantiene cierto comportamiento aun sin condiciones adecuadas.
Usabilidad = Que tan difícil es entender un sistema. 
Eficiencia = Cuantos recursos utiliza y si sucede de forma adecuada. 
Portabilidad = Como el sistema se traslada de ambiente (linux a windows).

### ¿Cuando me doy cuenta que se cumplen las características?
Por los atributos, serie de métricas. 

Mantenibilidad = Se debe seguir dando mantenimiento. 

_Un nuevo sistema:_
Fácil de controlar.
Los colaboradores conocen el código. 
_Pero con el tiempo el sistema tendrá:_
Muchos issues. Falsas estimaciones. El software se vuelve complejo, los cambios son riesgosos y lentos.
### **Podemos evitar que se vuelva un monstruo con la mantenibilidad**
El softwar empieza a apestar.

## Testing: 
Intenta a identificar errores. 
A veces se deja de ultimo. 
Si no pruebo el código se puede volver más caro. 
Invertir ahora en testing para ahorrar dolores de cabeza más adelante.
Gente perezosa encuentra ayuda en Test - Driven Design. 
Codificar las pruebas y luego establecer el código que quiero elaborar. 

###  Pruebas de caja negra: 
No vemos lo que hay dentro ante un conjunto de entradas me da un conjunto de salida. 

¿Si no se lo que hay dentro como lo pruebo?

### Pruebas de caja blanca:
Aunque no se como está conectado me dan pruebas. 

Encontramos la cantidad justa de casos de prueba que me brinden. La mayor cantidad de errores posibles. 

### Testing de caja blanca: 
"Abrimos e inspeccionamos". Casos de prueba para ver que falla en la caja negra. 
Intento probar el código al menos una vez.

La prueba compleja alta se hace casi imposible. Existen pruebas de instalación, funcionalidad, seguridad.

Existen diferentes niveles para esas pruebas. Pruebas unitarias, Pruebas de integración, Pruebas del sistema. 
A veces la línea entre ellas puede ser borrosa. 
### Pruebas unitarias son las pruebas de caja blanca. 

## Unit test
Una pieza de código que asegura que sirven bien. 
Si la prueba unitaria falla. Debe revisar. 

Una buena prueba unitaria debe ser automatizada y repetible. Debe ser fácil de implementar y ejecutar fácil como darle clic a un botón. 

Unit collection de frameworks podría ser cppUnit.

## Mantenibilidad
Software apesta. Hay olores que muestra que se desgasta el software. 
Ej.
**Rigidez** : Dificultad que tiene un software para implementar cambios. 
**Fragilidad** : Tiende a dañarse con solo un cambio. 
**Inmovilidad** : Parte de un sistema podría ser reutilizado pero puede ser riesgoso y complicado. 
**Viscosidad** : Hacer las cosas correctas es más dificil.
-Sentirse mejor hackeando codificando. 
**Complejidad ineccesaria** : Contiene elementos que no son necesarios. 
**Repetición ineccesaria** : Montón de código que se puede centralizar en un solo lugar. 
****
 
 





