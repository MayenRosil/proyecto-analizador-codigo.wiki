En ATOM, "CAMISOLA" es una palabra clave que se utiliza para definir un tipo de dato enumerado, que es un conjunto de constantes predefinidas. Esto permite definir un conjunto fijo de valores que pueden ser utilizados en lugar de números o cadenas.

**EJEMPLO:**
```javascript
PARTIDO CAMISOLA diaSemana {
    LUNES;
    MARTES;
    MIERCOLES;
    JUEVES;
    VIERNES;
    SABADO;
    DOMINGO;
}
```

Para usar esta "CAMISOLA" se puede declarar variables de tipo "diaSemana" y asignarles uno de los valores enumerados.

**EJEMPLO:**
```javascript
PLANTILLA PARTIDO EjemploCamisola {
    PLANTILLA FORMACION JUGADOR main(String[] args) {
        diaSemana dia = diaSemana.Lunes;
        SYSTEM.OUT.DISPARO("Hoy es " + dia);
    }
}
```