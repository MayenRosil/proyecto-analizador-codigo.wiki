Para el uso de ciclos en el lenguaje de programación "ATOM" al ser inspirado en el futbol, se les a designado a las palabras reservadas con acciones dentro del juego siendo:

|PALABRA CLAVE|ATOM|
| - | - |
|FOR|DRIBLE|
|WHILE|REGATEO|
|DO WHILE|TIRO REGATEO|


***


**Como usar DRIBLE**

Permite ejecutar un ciclo dentro de un rango numérico de iteraciones, hasta que se ejecute una condición.
```javascript
DRIBLE(Inicialización; Condición; Expresion_de_actualizacion){
    // cuerpo del bucle.
}
```
Ejemplo:
```javascript
DRIBLE(DEFENSA i = 1; i <= 10; i++){
    DISPARO(i)
}
```


***


**Como usar REGATEO**

Permite ejecutar una porción de código repetidamente mientras se cumpla con la condición dada.
```javascript
REGATEO(Condicion){
    // cuerpo del bucle.
}
```
Ejemplo:
```javascript
DEFENSA i = 1;
REGATEO(i <= 10){
    DISPARO(i);
    i++;
}
```


***


**Como usar TIRO RASO**

Permite ejecutar 1 primera vez una porción de código, y luego N cantidad de veces mientras se cumpla la condición.
```javascript
TIRO{
    //Cuerpo del bucle.
} REGATEO (Condición);
```
Ejemplo:
```javascript
DEFENSA i = 1;
TIRO{
    DISPARO(i);
    i++;
} REGATEO(i <= 10);
```
