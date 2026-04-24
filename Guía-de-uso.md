# Manual de Usuario
Bienvenido al manual del usuario para el uso del programa.

Aquí se explican las funciones del programa

-------

## 1. Listar alumnos inscritos
Muestra una lista de todos los estudiantes registrados.
* **Resultado:** Nombre, DNI y asignaturas con sus respectivas notas.
* **Nota:** En caso de no tener alumnos la lista se mostrará vacía.
<br>

## 2. Inscribir nuevo alumno
Permite dar de alta a un estudiante.
* **Proceso:** El sistema pedirá un Nombre y un DNI.
* **Validación del DNI:** Se revisa el DNI y se comprueba que tenga **8 números y 1 letra** . En caso incorrecto se le pondrá por defecto el DNI '00000000X'.
* **Duplicados:** No se puede inscribir dos alumnos con el mismo DNI.
<br>

## 3. Asignar o modificar calificación
* **Proceso:** 
1. Primero introducimos el DNI.
2. Escribimos el nombre del módulo tal cual está guardado ya que en caso contrario creará otro módulo con ese nombre. En caso de querer crear otro módulo pues si podemos poner el nombre del módulo que queramos.
3. Introducimos la nota.
* **Rango de nota:** Solo valores entre **0 y 10**. En caso de poner una nota fuera de ese rango no la guardará.
<br>

## 4. Calcular media de un módulo
Calcula la media de todos los alumnos de una asignatura.
* **Importante:** Igual que en el caso anterior es importante escribir el nombre del módulo exactamente como lo registramos ya que en caso contrario el sistema informará de que el módulo no existe y volveremos al menú.
<br>

## 5. Salir
Se cierra la aplicación.

-------

## Postdata
* El programa usa un bucle infinito volviendo siempre al menú hasta que elijas la opción 5.
* En caso de elegir una opción que no esta dentro del menú, el sistema te avisará para que elijas uno válido.
* El código tiene varios ejemplos para mostrar la correcta función de las clases y métodos para ver como funciona de visual y no por código. Se pueden borrar sin problema ya que no afecta al código.
<br>
[[Resultados de cada función|Resultados esperados]]