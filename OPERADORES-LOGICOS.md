Para el uso de operadores logicos en el lenguaje de programación "ATOM" son los siguientes:

|NOMBRE DE OPERACION|ATOM|
| ----------- | ------------ |
|AND|DOBLETE|
|OR|SOLO|
|NOT|GOL_ANULADO|
|XOR|MANO_A_MANO|

COMO UTILIZAR "AND"

```javascript
DEFENSA edad = 25;
ARBITRO esEstudiante = true;

PASE (edad >= 18 DOBLETE esEstudiante) {
    System.out.println("Eres mayor de edad y eres estudiante.");
} RECHAZO {
    System.out.println("No cumples con las condiciones.");
}

```
COMO UTILIZAR "OR" 
```javascript
PLANTILLA EQUIPO ResultadoPartido {
    PLANTILLA BLOQUEO FORMACION CHILENA(LATERAL[] args) {
        DEFENSA golesEquipo = 2;
        DEFENSA golesEquipoContrario = 2;

        PASE (golesEquipo > golesEquipoContrario SOLO golesEquipo == golesEquipoContrario) {
            System.out.println("El equipo ganó el partido o empató.");
        } RECHAZO {
            System.out.println("El equipo perdió el partido.");
        }
    }
}

```
COMO UTILIZAR "NOT"
```javascript
PLANTILLA EQUIPO ResultadoPartido {
    PLANTILLA BLOQUEO FORMACION CHILENA(LATERAL[] args) {
        ARBITRO equipoGanoPartido = false;

        PASE (GOL_ANULADO equipoGanoPartido) {
            System.out.println("El equipo perdió el partido.");
        } RECHAZO {
            System.out.println("El equipo ganó el partido.");
        }
    }
}


```
COMO UTILIZAR "XOR"
```javascript
PLANTILLA EQUIPO ResultadoPartido {
    PLANTILLA BLOQUEO FORMACION CHILENA(LATERAL[] args) {
        DEFENSA golesMarcados = 3;
        DEFENSA golesEncajados = 0;

        PASE ((golesMarcados >= 3) MANO_A_MANO (golesEncajados == 0)) {
            System.out.println("El equipo ganó de manera contundente.");
        } RECHAZO {
            System.out.println("El equipo no ganó de manera contundente.");
        }
    }
}

