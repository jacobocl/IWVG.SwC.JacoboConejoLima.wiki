# Introducción

Tenemos un proyecto formado por 4 clases:

* **DecimalCollection**: Se trata de una colección de números decimales en doble precisión. Nos permite añadir números a la colección, obtener el tamaño de la colección, sumar todos su números y obtener el mayor.

* **Fraction**: Representa una fracción. Permite obtener su numerador, su denominador y el número decimal equivalente a la misma.

* **Point**: Representa un punto en un espacio de 2 dimensiones. Podemos obtener su módulo, la fase, trasladar su origen y obtener los dos componentes del punto (_x_ e _y_).

* **User**: Almacena el nombre y apellido, junto con un número identificador. El nombre y apellido siempre se formatean para comenzar en mayúscula y tener el resto de letras en minúscula.

#Trabajo a realizar

Sobre este proyecto habrá que realizar las siguientes modificaciones:

##Feature\#01 (Modificar coordenadas)

En la clase Point tendrá que dar la posibilidad de modificar las coordenadas del mismo de forma independiente, es decir, podrá modificarse solo _x_ o solo _y_ cada vez. Para ello, se crearán los métodos **setX** y **setY**, a los que se les pasará el nuevo valor que deben tener.

##Feature\#02 (Nombre en mayúsculas)

Crear un método en la clase User que devuelva el nombre completo en mayúsculas, es decir, tanto el nombre como el apellido deberán aparecer en mayúsculas.

##Feature\#03 (Calcular la media)

Crear un método en la clase DecimalCollection que calcule la media de todos los números de la colección.

##Feature\#04 (Multiplicar)

Crear un método en la clase Fraction que devuelva el resultado multiplicar la fracción que llama al método entre otra fracción que se le pase al mismo.

##Feature\#05 (Dividir)

Crear un método en la clase Fraction que devuelva el resultado dividir la **fracción que llama al método entre otra fracción que se le pase** al mismo.

##Feature\#06 (Menor)

Crear un método en la clase Fraction que, pasada otra fracción, indique si ésta es menor que la fracción que llama al método. Si la **fracción pasada es menor**, devolverá _true_ y, en caso contrario, _false_
