En ATOM, la impresión de información se realiza mendiante la instrucción DISPARO, la cual recibe como parámetro un texto o expresión, y muestra en pantalla la información obtenida.

**EJEMPLO:**
```javascript
PLATILLA PARTIDO Ejemplo {
    DEFENSA edad= 18; // Esta es una variable de clase

    PASE (edad >= 18){
        DISPARO("Eres mayor de edad");
    }RECHAZO{
        DISPARO("Eres menor de edad");
    }
}
```