En ATOM, un bloque de código es una secuencia de declaraciones encerradas entre llaves "{}". Los bloques de código se utilizan para agrupar varias declaraciones y definir un ámbito para esas declaraciones. Esto especialmente útil en estructuras de control como: 'PASE', 'DRIBLE', 'REGATEO', 'TIRO REGATEO', entre otros.

**EJEMPLO**
```javascript
PLANTILLA PARTIDO ejemploBloqueCodigo {

    PLANTILLA BLOQUEO FORMACION CHILENA(LATERAL[] args) {
        DEFENSA x = 10;

        PASE(x>5) { //Inicio del bloque de código
            DISPARO("x es mayor que 5");
            DISPARO("Esto está dentro del bloque del código del PASE");
        } // Fin del bloque de código
    }
}
```
Como se puede observar en este ejemplo "{}" encierran las dos líneas de código que serán ejecutadas si la condición 'x > 5' se evalúa como verdadera.