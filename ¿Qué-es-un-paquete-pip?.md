# PIP: qué es

PIP es un gestor de paquetes para paquetes o módulos Python. Los módulos son bibliotecas de código Python que puedes incluir en tu proyecto.

# Instalar PIP

Para instalar PIP, debemos seguir las instrucciones del siguiente enlace:

https://pip.pypa.io/en/stable/installation/#get-pip-py

Tal y como se indica, PIP estará automáticamente instalado si estas trabajando en un entorno virtual, utilizando Python descargado desde python.org o utilizando Python que no haya sido modificado por un redistribuidor para eliminar ensurepip.

Si no tienes PIP instalado, existen dos mecanismos apoyados directamente por los mantenedores de PIP, hacerlo mediante el módulo ensurepip o mediante el script get-pip.py.

Lo recomendable será comprobar primero que tengamos PIP instalado, y si no, elegir el método que prefiramos y seguir las indicaciones del link arriba mencionado.

## Comprobar que PIP esté instalado

Puedes ejecutar el siguiente código en la línea de comando para comprobar que tengas PIP instalado:
```
pip –version
```

Si te indica la versión disponible, es que está correctamente instalado.

# Python Package Index (PyPI)

PyPI o the Python Package Index es una herramienta de Python que funciona como un centro de paquetes de dependencias y otras herramientas para Python.

CheeseShop es un nombre clave secreto para PyPI (es secreto, pero podéis contarlo), y hace referencia a un sketch de los Monty Python.

La URL por la que se accede es la siguiente:

http://pypi.org/

PyPI te perminte también tener una cuenta de usuario para poder agregar nuevos paquetes, buscarlos o guardarlos para utilizarlos en tus programas.

# Instalar un paquete

Para instalar un paquete podemos acceder a http://pypi.org/ e introducir en el buscador el nombre del paquete. 

Por ejemplo, si buscamos numpy, podemos acceder al primer resultado (numpy 1.26.4). En la parte superior izquierda PyPI nos da el código que debemos introducir en la línea de comando, e incluso la opción de copiarlo directamente al portapapeles.

Para instalarlo debemos simplemente pegar la línea de código en la línea de comando:
```
pip install numpy
```
Si se instala correctamente, obtendremos un mensaje de confirmación. Asimismo, si ya está instalado en nuestro sistema, obtendremos un mensaje informándonos.

# Usar un paquete

Para usar un paquete en tu programa, deberás primero importarlo en la parte superior de tu código.

Puedes importar el paquete completo:
```
import numpy
```

Recuerda que si lo importas así, cuando en tu código quieras usar las funciones del paquete tendrás que escribir primero su nombre:
```
numpy.arange()
```
E incluso puedes darle un alias, para que cuando tengas que llamar las funciones, no tengas que escribir el nombre completo
```
import numpy as np
```

También puedes importar solo una función en concreto del paquete. En este caso no tendrás que usar ni el nombre ni el alias para llamarla.
```
from numpy import arange

arange()
```

# Desinstalar un paquete

Para desinstalar un paquete, simplemente podemos teclar pip uninstall seguido del nombre del paquete en la línea de comando, y responder a las preguntas Y/N que nos hace. Para desinstalar numpy deberíamos introducir la siguiente línea:
```
pip uninstall numpy
```

# Algunos paquetes interesantes

Aquí están algunos de los nombres de paquetes que pueden resultar interesantes, para que puedas buscarlos en PyPI:
* Dash: Nos permite construir apps de visualización de datos en Python
* Colorama: te permite añadir color a tu terminal
* Requests: permite enviar peticiones HTTP utilizando Python
* Flask: permite crear un servicio web rápido o un sitio web sencillo

# Fuentes

Agradecimientos a:
* Guías Devcamp
* https://pip.pypa.io/en/stable/
* https://keepcoding.io/blog/que-es-pypi/
* https://wiki.python.org/moin/CheeseShop
* https://pypistats.org/top
* https://python.land/top-15-python-packages



