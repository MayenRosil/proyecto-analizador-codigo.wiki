Para el uso de sentencias de control en el lenguaje de programación "ATOM" al ser inspirado en el futbol, se les a designado a las palabras reservadas con acciones dentro del juego siendo:

|PALABRA CLAVE|ATOM|
| ---------- | ----------- |
|IF|PASE|
|ELSE|RECHAZO|
|SWITCH|PASE_FILTRADO|
|CASE|OPCION|
|BREAK|FALTA|
|DEFAULT|DEFECTO|


***


**Como usar PASE**

Permite validar una expresión, la cual ejecuta una porción de código si esta se cumple.
```javascript
PASE(Condicion){
    //Codigo a ejecutar si la condicion es verdadera.
}
```

Ejemplo:
```javascript
DEFENSA x = 10;
PASE (x > 5){
    DISPARO("x es mayor que 5");
}
```


***


**Como usar RECHAZO**

Permite ejecutar una porción de código, caso contrario la condición se cumpla. Es a donde llega cuando la condición ingresada es falsa.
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
    DISPARO("Eres mayor de edad");
} RECHAZO {
    DISPARO("Eres menor de edad");
}
```


***


**Como usar PASE_FILTRADO, OPCION, FALTA y DEFECTO**

PASE_FILTRADO permite evaluar una expresión, la cual puede tener distintos valores.
OPCION permite ejecutar cierto código si la expresión coincide con el valor definido.
FALTA permite evitar que se sigan validando las opciones restantes si ya se cumplió alguna.
DEFECTO permite tener código que se ejecutará siempre y cuando la expresión no coincida con ninguno de los valores definidos.
```javascript
PASE_FILTRADO(Expresion){
    OPCION valor1:
        //Codigo a ejecutar si expresion == valor1
    FALTA;
    OPCION valor2:
        //Codigo a ejecutar si expresion == valor2
    FALTA;
    //Mas casos si son necesarios.
    DEFECTO:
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
    DEFECTO:
        DISPARO("No es dia de la semana");
}
```