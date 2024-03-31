Para el uso de ciclos en el lenguaje de programación "ATOM" al ser inspirado en el futbol, se les a designado a las palabras reservadas con acciones dentro del juego siendo:

|NOMBRE|ATOM|
| - | - |
|FOR|DRIBLE|
|WHILE|REGATEO|
|DO WHILE|TIRO REGATEO|

**Como usar DRIBLE**
```javascript
DRIBLE(Inicialización; Condición; Expresion_de_actualizacion){
    // cuerpo del bucle.
}
```
Ejemplo:
```javascript
DRIBLE(DEFENSA i = 1; i <= 10; i++){
    SYSTEM.OUT.DISPARO(i)
}
```

**Como usar REGATEO**
```javascript
REGATEO(Condicion){
    // cuerpo del bucle.
}
```
Ejemplo:
```javascript
DEFENSA i = 1;
REGATEO(i <= 10){
    SYSTEM.OUT.DISPARO(i);
    i++;
}
```

**Como usar TIRO RASO**
```javascript
TIRO{
    //Cuerpo del bucle.
} REGATEO (Condición);
```
Ejemplo:
```javascript
DEFENSA i = 1;
TIRO{
    SYSTEM.OUT.DISPARO(i);
    i++;
} REGATEO(i <= 10);
```
