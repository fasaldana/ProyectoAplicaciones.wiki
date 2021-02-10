                                              #  Sistema de gestión de desempeño académico para colegios
## Por: Fernando Saldaña Cueva
Propuesta:
El colegio “BLE” es un colegio que está recién empezando en la prestación de servicios de educación con solo unos pocos años desde su apertura, por lo que quieren optimizar la forma en la que se puedan ingresar notas y los estudiantes las puedan visualizar en una aplicación.
•	Se utilizará una base de datos MySQL en el cual se tendrá un registro de cada docente con su nombre, apellido, correo y materia a la que está asignado.
•	También se tendrá registro de los estudiantes con su nombre, apellido, correo, y curso al que pertenece.
•	Cada curso tendrá como nombre el año académico y tendrá un listado de todos los estudiantes que existan en cada uno.
•	Cada materia tendrá un nombre, una nota y las horas que durará a la semana.
El sistema debe calcular las notas para determinar el estado del estudiante (aprobado, supletorio, remediales, no aprobado).
Los datos de ingreso de los estudiantes y docentes ya se ingresarán directamente a la base de datos por un administrador, así como a que curso pertenece cada estudiante.
Objetivo General:
•	Desarrollar un sistema para colegio, en el cual los profesores puedan realizar la gestión de notas para sus estudiantes.
Objetivo Específico:
	Brindar una forma más cómoda para los profesores de ingresar y modificar notas en el sistema.
	Almacenar las notas en una base de datos para que se la pueda visualizar en todo momento.
	Permitir a los estudiantes visualizar sus notas directamente en el sistema. 
	Calcular el estado del rendimiento académico de cada estudiante.
Requerimientos:
1.	El sistema debe permitir que al ingresar se pueda identificar si el usuario es un alumno o un docente.
2.	El docente podrá ingresar al sistema con su correo y contraseña.
3.	El sistema debe presentar al docente una lista de los cursos existentes.
4.	El sistema debe permitir al docente ingresar a un curso en el cual tenga un listado de todos los estudiantes asignados a este.
5.	El sistema debe permitir al docente escoger un estudiante para que se le presente una tabla de notas.
6.	El sistema debe permitir al docente editar las notas dentro del sistema.
7.	El sistema debe calcular las notas por quimestre, cada quimestre las notas ingresadas por el docente serán notas de 3 parciales y una nota del examen final, los 3 parciales se suman y se saca un promedio sobre 8, el examen quimestral es sobre 10, luego el examen bimestral se calcula la nota sobre 2 con una regla de 3 y se suma al promedio de los parciales.
8.	El sistema debe calcular una nota final para determinar el estado del estudiante, ambas notas se suman y si el resultado final es igual o mayor a 14 tiene un estado de aprobado, si el resultado es menor a 14 y mayor a 10 el estudiante tiene un estado de supletorio, si el resultado es menor a 10 y mayor a 5 el estudiante tiene un estado de remedial, si el estudiante tiene un resultado menor a 5 tiene un estado de no aprobado.
9.	El estudiante podrá ingresar con su correo y contraseña.
10.	El estudiante podrá ingresar a su registro de notas y observar su desempeño académico.
11.	El sistema creará un registro del estudiante con un historial de todos sus años académicos con la fecha de cada uno.
