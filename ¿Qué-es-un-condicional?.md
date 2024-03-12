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

## Elif

Podemos añadir condiciones adicionales a través de la palabra clave **elif**, diminutivo de else if.

En nuestro ejemplo, podemos añadir una condición que compruebe que el valor de la variable es superior a 40. El programa comprobará primero la primera condición, si no se cumple pasará a la segunda, y si tampoco se cumple pasará al apartado else.
```
if temperatura < 25:
  print("Llévate una chaqueta que refresca")
elif temperatura > 40:
  print("Tú no sales, que te da una insolación")
else:
  print("Por favor llévate una botella de agua")
```
# Operadores de comparación

Los operadores de comparación se introducen dentro de una condición para hacer las comparaciones entre los valores de la misma.
La lista es la siguiente: 
```
 == Igual a 
 != Diferente a
 <> Expresa inequalidad pero está obsoleto
 > Mayor que
 >= Mayor o igual que
 < Menor que
 <= Menor o igual que
```
Los últimos cuatro operadores no podrán utilizarse para strings. A continuación un ejemplo sencillo de la utilización de cada uno.
```
if beneficios == 0:
  print("Hemos llegado al punto de equilibrio")
elif beneficios != 0:
  print("Sabemos que no estamos en el punto de equilibrio")
elif beneficios >= 0: 
  print("Estamos al menos en el punto de equilibrio")
elif beneficios > 0:
  print("Estamos teniendo beneficios")
elif beneficios <= 0:
  print("Estamos como mucho en el punto de equilibrio")
elif beneficios < 0:
  print("Tenemos pérdidas")
```
La realidad es que técnicamente este ejemplo no funcionará correctamente, ya que todo valor diferente a 0 caerá en la segunda condición, y no pasará a comprobar las siguientes. Por eso es importante asegurarse de que las condiciones no se solaparán. O si queremos que se solapen, procurar que el orden de la condición que queramos priorizar sea anterior.

## Operadores in y not in

Los operadores **in** y **not in** ter permiten si un valor es o no parte de una colección. Estos operadores se conocen también como operadores de membresía.

Vamos a verlo con un ejemplo muy sencillo:

```
letters = ["a", "b", "c", "d"]

if "a" in letters:
  print("There is an a")
```
Esto funcionaría también si la variable letters fuese un string:
```
letters = "abcd"

if "a" in letters:
  print("There is an a")
```
Ahora vamos a verlo con otro ejemplo. Este es el club de no Homers, y si no has crecido con los Simpson deberías saber que club de no HomerS significa que solo puede haber un Homer
```
#The no Homers club

members = ['Lenny', 'Carl', 'Barney']
new_member = 'Homer'

if new_member != 'Homer':
  members.append(new_member)
  print('You are in, welcome to the club')
elif new_member == 'Homer':
  if 'Homer' in members:
    print('Get out, we already have a Homer!')
  elif 'Homer' not in members:
    members.append(new_member)
    print('Ok you are in, first Homer')

print(members)
```
Así, tenemos una primera condición con la que cualquiera que no se llame Homer podrá entrar en el club, y su nombre será incluido en la lista de miembros.

Pero si el nombre del nuevo miembro es Homer, el programa comprobará primero si ya hay un Homer en la lista de miembros. Si lo hay, este segundo Homer ya no podrá entrar en el club. Si no hay ningún Homer en la lista, significa que es el primero y sí puede pertenecer al club.

En este ejemplo podemos ver además que podemos tener condiciones anidadas dentro de otra condición.

Un aspecto importante a tener en cuenta es que en las condiciones se diferencia entre mayúsculas y minúsculas. Por lo tanto, si el nuevo miembro escribiese su nombre como 'homer' en lugar de 'Homer' podría saltarse nuestros filtros de seguridad.

Existe una solución para esto, y es que podemos transformar en minúscula o mayúscula ambos valores a comparar:
```
if new_member.lower() != 'Homer'.lower():
```

# Condicionales compuestos

Los condicionales compuestos consisten en condiciones múltiples dentro de una clave if. La sintáxis consiste en unir las condiciones mediante las palabras clave **and** (ambas condiciones deben cumplirse) u **or** (basta con que se cumpla solo una de las condiciones).

En el siguiente ejemplo tenemos un programa de log-in en el que es necesario que tanto el usuario/email como la contraseña sean correctos.
Envolvemos la condición or entre paréntesis para que se ejecute primero. Así, basta con que uno entre username y email sean correctos para pasar a la comprobación de la contraseña.
```
username = "Bluey"
email = "bluey@heeler.com"
password = "heelerbluey"

if (username == "Bluey" or email == "bluey@heeler.com") and password == 'heelerbluey':
  print("Access Granted")
else:
  print("Access Denied")
```
```
Access Granted
```

# Operador ternario

El operador ternario o ternary operator es una declaración if-else que se define en una sola línea.

Es recomendable usarlo para condiciones cortas, y es especialmente útil para almacenar el output de la condicional en una variable.

Veamos el ejemplo de esta condicional con sintaxis clásica:
```
num = 5

if num % 2 == 0:
  print("Even")
else:
  print("Odd")

#Odd
```

Y este sería el operador ternario equivalente:
```
print("Even") if num % 2 == 0 else print("Odd")
```

Como podréis ver la estructura es la siguiente:
```
# [código si se cumple] if [condición] else [código si no se cumple]

```

A continuación podemos ver cómo guardar el resultado en una variable en lugar de imprimirlo, para poder utilizarlo en otro punto del programa:
```
result = "Even" if num % 2 == 0 else "Odd"

print(result)
```
##¿Cuando usar el operador ternario

Si tu operador ternario es tan largo que comienza a requerir múltiples líneas, lo más recomendable será que utilices la sintaxis tradicional. Asimismo, es importante comprobar que el operador ternario sea legible.

# Fuentes

Fuentes utilizadas:

Guías Devcamp

https://ellibrodepython.com/if-python

https://www.w3schools.com/python/python_conditions.asp

https://realpython.com/python-in-operator/



