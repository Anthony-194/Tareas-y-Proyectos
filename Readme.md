# Estructura de selección simple

## __If:__

Permite ejecutar un bloque de código solo si una condición es verdadera.
El condicional if nos permite tomar cierta desicion al interior de nuestro algoritmo, es decir, nos permite determinar
que acciones tomar dada o no cierta condición.

```
#include <iostream>
usign namespace std;
int main(){
if(condition){
    // código a ejecutar si la condición es verdadera
}
}
```

*Por ejemplo:*

```
#include <iostream>
usign namespace std;
int main(){
int edad = 25;
if (edad >= 18){
    cout >> "Es mayor de edad";
}
}
```

## __If..Else__

En una sentencia, si el código en el parentesis de la resistenacia if es verdadera, el codigo dentro del bloque sera ejecutado.
Pero si la sentencia dentro del parentesis es falso, todo el código dentro del bloque en la sentencia Else es ejecutada en su lugar.
En muchas ocaciones la sentencia If...Else nos permite elegir entre dos posibilidades. Pero algunas veces necesita elegir entre tres o mas posibilidades.

*Por ejemplo:*

```
#include <iostream>
usign namespace std;
int main(){
if (x<0)
   sig in= -1;
else
    if (x==0)
        sign = 0
    else 
        sign = 1;
}
```

## __Switch__

Son una estructura de control condicional, que permite definir múltiples casos que pueden llegar a complir una variable cualquiera, y que acción tomar en cualquiera de estas situaciones, incluso es posible determinar qué acción llevar a cabo en caso de no cumplir ninguna de las condiciones dadas.

*Por ejemplo:*

```
switch (opción) // *opcion* es la variable a comparar
    case valor1 // Bloque de instrucciones 1;
    break;
    case valor2 // Bloque de instrucciones 2;
    break;
    case valor3 // Bloque de instrucciones 3;
    break; // la opción break es necesaria para no ejecutar todos los casos.
    default: // Bloque de instrucciones por defecto.
```

*Ejemplo #2:*

```
#include <iostream>
usign namespace std;
int main(){
cout << "Ingrese la opción a ejecutar: ";
int opcion = 0;
cin >> opcion;
switch (opcion)
    case 1: cout << "Usted a seleccionado la opcióin 1";
    break;
    case 2: cout << "Usted a seleccionado la opcióin 2";
    break;
    case 3: cout << "Usted a seleccionado la opcióin 3";
    break;
    default: cout << "Usted ha ingresado una opción incorrecta";
    return 0;
}
```
