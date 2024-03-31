Para el uso de ciclos en el lenguaje de programación "ATOM" al ser inspirado en el futbol, se les a designado a las palabras reservadas con acciones dentro del juego siendo:

|NOMBRE|ATOM|
| - | - |
|FOR|DRIBLE|
|WHILE|REGATEO|
|DO WHILE|TIRO RASO|

**Como usar DRIBLE**
```
DRIBLE(Inicialización; Condición; Expresion_de_actualizacion){
    // cuerpo del bucle.
}
```
Ejemplo:
```
DRIBLE(DEFENSA i = 1; i <= 10; i++){
    SYSTEM.OUT.DISPARO(i)
}
```

**Como usar REGATEO**
```
REGATEO(Condicion){
    // cuerpo del bucle.
}
```
Ejemplo:
```
DEFENSA i = 1;
REGATEO(i <= 10){
    SYSTEM.OUT.DISPARO(i);
    i++;
}
```

**Como usar TIRO RASO**
```
TIRO{
    //Cuerpo del bucle.
} RASO (Condición);
```
Ejemplo:
```
DEFENSA i = 1;
TIRO{
    SYSTEM.OUT.DISPARO(i);
    i++;
} RASO(i <= 10);
```
