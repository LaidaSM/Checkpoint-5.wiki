# Condicionales en python: qué son y sintáxis

Una condicional es una estructura de programación que nos permite ejecutar uno o distintos bloques de código en base a unas condiciones.

La sintáxis básica consiste en la palabra clave **if** seguida de la condición a cumplir, y de dos puntos. La siguiente línea nos indica el código a ejecutar si la condición se cumple, y deberá estar indentada (este término hace referencia a dejar espacio al comienzo de la línea).

En este ejemplo a continuación, tenemos una variable llamada temperatura, y una condicional que comprueba si la variable es inferior a 25. Si la condición se cumple, nos imprimirá un texto advirtiéndonos de coger una chaqueta.
```
temperatura = 13

if temperatura < 25:
  print("Llévate una chaqueta que refresca")
```
```
Llévate una chaqueta que refresca
```
Dado que la condición se cumple, el programa imprimirá el texto. Si el valor de la variable temperatura fuese por ejemplo 30, el programa no imprimiría nada.

# Uso de else y elif

## Else

Puede ser que además de querer ejecutar un código si nuestra condición se cumple, también queramos ejecutar otro código cuando no se cumple. 
Para esto, utilizamos la palabra clave **else**

Siguiendo el ejemplo anterior, vamos a establecer una condición else. El programa comprobará si la primera condición se cumple, y si no es así, pasará a ejecutar el código establecido en **else**.
```
temperatura = 33

if temperatura < 25:
  print("Llévate una chaqueta que refresca")
else:
  print("Por favor llévate una botella de agua")
```
```
Por favor llévate una botella de agua
```



