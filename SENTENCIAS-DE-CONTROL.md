Para el uso de sentencias de control en el lenguaje de programación "ATOM" al ser inspirado en el futbol, se les a designado a las palabras reservadas con acciones dentro del juego siendo:

|NOMBRE|ATOM|
| ---------- | ----------- |
|IF|PASE|
|ELSE|RECHAZO|
|SWITCH|PASE_FILTRADO|
|CASE|OPCION|
|BREAK|FALTA|

**Como usar PASE**
```javascript
PASE(Condicion){
    //Codigo a ejecutar si la condicion es verdadera.
}
```

Ejemplo:
```javascript
DEFENSA x = 10;
PASE (x > 5){
    SYSTEM.OUT.DISPARO("x es mayor que 5");
}
```

**Como usar RECHAZO**
```javascript
PASE(Condicion){
    //Codigo a ejecutar si la condicion es verdadera.
} RECHAZO {
    //Codigo a ejecutar si la condicion es falsa.
}
```
Ejemplo:
```javascript
DEFENSA edad = 20;
PASE(edad >= 18){
    SYSTEM.OUT.DISPARO("Eres mayor de edad");
} RECHAZO {
    SYSTEM.OUT.DISPARO("Eres menor de edad");
}
```

**Como usar PASE_FILTRADO**
```javascript
PASE_FILTRADO(Expresion){
    OPCION valor1:
        //Codigo a ejecutar si expresion == valor1
    FALTA;
    OPCION valor2:
        //Codigo a ejecutar si expresion == valor2
    FALTA;
    //Mas casos si son necesarios.
    DEFAULT:
        //Codigo a ejecutar si ninguno de los casos anteriores coincide con sus expresiones.
}
```
Ejemplo:
```javascript
DEFENSA diadelasemana = 3;
TECNICO nombredeldia;

PASE_FILTRADO(diadelasemana){
    OPCION 1:
        nombredeldia = "Lunes";
    FALTA;
    OPCION 2:
        nombredeldia = "Martes";
    FALTA;
    OPCION 3:
        nombredeldia = "Miercoles";
    FALTA;
    OPCION 4:
        nombredeldia = "Jueves";
    FALTA;
    OPCION 5:
        nombredeldia = "Viernes";
    FALTA;
    OPCION 6:
        nombredeldia = "Sabado";
    FALTA;
    OPCION 7:
        nombredeldia = "Domingo";
    FALTA;    
    DEFAULT:
        SYSTEM.OUT.DISPARO("No es dia de la semana");
}
```