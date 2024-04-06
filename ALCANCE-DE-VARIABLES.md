En ATOM, el alcance de las variables se refiere a la parte del programa en la que esa variable es accesible y puede ser utilizada. El alcance de una variable puede variar dependiendo de donde se declare. Hay varios tipos de alcance en ATOM, los cuales se describen a continuación:

#### ALCANCE DE CLASE (Class scope) :
Las variables declaradas a nivel de clase tienen un alcance que abarca toda la clase. Estas variables son accesibles desde cualquier método dentro de esa clase. Esta se declara fuera de cualquier método, a nivel de clase.

**EJEMPLO:**
```javascript
PLATILLA PARTIDO Ejemplo {
    DEFENSA variableClase; // Esta es una variable de clase

    PLANTILLA FORMACION método() {
        //La variableClase es accesible aquí
    }
}
```


***


#### ALCANCE DE METODO (Method scope):
Las variables declaradas dentro de un método solo son accesibles dentro de ese método.

**EJEMPLO:**
```javascript
PLANTILLA PARTIDO Ejemplo {
    PLANTILLA FORMACION método() {
        DEFENSA variableMetodo; //Esta es una variable de método
        // La variableMetodo solo es accesible dentro de este método
    }
}
```


***


### ALCANCE DE BLOQUE (Block scope):
Las variables declaradas dentro de bloques de código (como bucles "DRIBLE" y "REGATEO", o bloques "PASE") solo son accesibles dentro de ese bloque.

**EJEMPLO:**
```javascript
PLANTILLA PARTIDO Ejemplo {
    PLANTILLA FORMACION metodo() {
        PASE (condicion) {
            DEFENSA variableBloque; // Esta es una variable de bloque
            // La variableBloque solo es accesible dentro de este bloque
        }
    }
}
```


***

### ALCANCE DE PARAMETROS (Parameter scope):
Las variables que actúan como parámetros de un método solo son accesibles dentro de ese método.

**EJEMPLO:**
```javascript
PLANTILLA PARTIDO Ejemplo {
    PLANTILLA FORMACION método(DEFENSA parámetro) {
        // El parámetro solo es accesible dentro de este método
    }
}
```