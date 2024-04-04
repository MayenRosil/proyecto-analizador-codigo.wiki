### METODOS
En ATOM, los métodos son porciones de código que cumplen una función específica, y pueden ser reutilizadas cualquier cantidad de veces dentro del código. Lo que realice un método puede ser definido por el programador.

**EJEMPLO:**
```javascript
    //El metodo validarNumero permite ejecutar una porcion de codigo dentro de él, y ser llamado en otro lugar.
    PLANTILLA FORMACION validarNumero() {
        DEFENSA x = 10;
        PASE (x > 5){
            DISPARO("x es mayor que 5");
        }
    }

    validarNumero();

```

***


### PARAMETROS
En ATOM, los parámetros son enviados hacia un método para ser utilizados por el código que se encuentra definido dentro del mismo método.

**EJEMPLO:**
```javascript
    //El metodo validarNumero recibe por parámetro el valor numero1 para operarlo dentro de sí.
    PLANTILLA FORMACION validarNumero(DEFENSA numero1) {
        PASE (numero1 > 5){
            DISPARO("numero1 es mayor que 5");
        }
    }

    validarNumero(7);

```