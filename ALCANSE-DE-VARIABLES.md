En ATOM, el alcance de las variables se refiere a la parte del programa en la que esa variable es accesible y puede ser utilizada. El alcance de una variable puede variar dependiendo de donde se declare. Hay varios tipos de alcance en ATOM, los cuales se describen acontinuacion:

**ALCANCE DE CLASE (Class scope) :**
Las variables declaradas a nivel de clase tienen un alcance que abarca toda la clase. Estas variables son accesibles desde cualquier metodo dentro de esa clase. Esta se declara fuera de cualquier metodo, a nivel de clase.

**EJEMPLO:**
```javascript
PLATILLA PARTIDO Ejemplo {
    DEFENSA variableClase; // Esta es una variable de clase

    PLANTILLA FORMACION metodo() {
        //La variableClase es accesible aqui
    }
}
```

