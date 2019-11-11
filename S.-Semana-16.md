### Martes 05 / 11 / 19

Seguímos utlizando el SQL
### Algunos comandos:


INSERT INTO Curso
(nombre, creditos, fecha_Nacimiento, profesor)
VALUES
("","")

DELETE FROM Estudiante
WHERE nombre = 'Haze'

SELECT * FROM Curso

SELECT * FROM Notas

UPDATE Curso
Set nombre = 'Intro a la progra'
WHERE idCurso = 'CE102'


SELECT * FROM Estudiante
SELECT * FROM Estudiante WHERE nombre = 'Hazel'
SELECT nombre, edad FROM Estudiante WHERE nombre = 'Hazel'

SELECT *
FROM Estudiante Persona

WHERE Persona.nombre LIKE '%A%'

SELECT *
FROM Estudiante E
INNER JOIN Notas N on E.carne = N.carne
WHERE E.carne IN (2018002084,2017002084)

SELECT E.carne, N.id_Curso, N.nota
From Estudiante E
INNER JOIN Notas N ON E.carne = N.carne
WHERE E.carne IN(2018002084,2017002084)


Jueves 07/ 11 /19

Hacemos quiz de huffman code y LZ77

También fiesta de la alegría.
![](https://github.com/HazelMartinez/Portafolio-/blob/master/how-to-make-heart-shaped-pizzas-featured-660x430.jpg)