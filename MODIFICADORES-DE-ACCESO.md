Para el uso de los modificadores de acceso en el lenguaje de programación "ATOM" al ser inspirado en el futbol, se les a designado a las palabras reservadas con acciones dentro del juego siendo:

> |JAVA|ATOM|
> | - | - |
> |PUBLIC|PLANTILLA|
> |PRIVATE|BANCA|
> |DEFAULT|NO_CONVOCADO|
> |PROTECTED|LESIONADO|



***


**Ejemplos de PLANTILLA**

Permite definir objetos que serán de acceso público y global, podrán ser utilizados y visibles por cualquier otro objeto dentro del proyecto.
```javascript
PLANTILLA EQUIPO MiClase {
    // Variables, métodos, constructores, etc.
}
```


***


**Ejemplos de BANCA** 


Permite definir objetos que serán de acceso privado, podrán ser utilizados y visibles por cualquier otro objeto dentro de la misma clase nada más.
```javascript
PLANTILLA EQUIPO MiClase {
    BANCA DEFENSA miVariable;
    // Constructor
    
}
```


***


**Ejemplos de NO_CONVOCADO** 


Permite definir objetos que podrán ser utilizados y visibles por cualquier otro objeto dentro de la misma clase y paquete, más no por cualquier otro.
```javascript
 NO_CONVOCADO MiClase {
    // Constructor
    }
```


***


**Ejemplos de LESIONADO** 


Permite definir objetos que serán de acceso protegido, podrán ser utilizados y visibles por cualquier otro objeto dentro de la misma clase, paquete y subclases, más no por cualquier otro.
```javascript
PLANTILLA EQUIPO MiClase {
    LESIONADO DEFENSA miVariableProtegida;
}
```


