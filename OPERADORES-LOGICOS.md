Para el uso de operadores logicos en el lenguaje de programación "ATOM" son los siguientes:

|NOMBRE|ATOM|
| ----------- | ------------ |
|AND|DOBLETE|
|OR|SOLO|
|NOT|GOL_ANULADO|
|XOR|MANO_A_MANO|

COMO UTILIZAR "AND"

```javascript
// Define variables
let age = 20;
let hasExperience = true;

pase (age < 25 Doblete hasExperience) {
    console.log("This person is eligible for the football team!");
} rechazo {
    console.log("This person does not meet the requirements for the football team.");
}
```
COMO UTILIZAR "OR" 
```javascript
// Define variables
let position = "delantero";
let nationality = "Brasil";


PASE (position === "delantero" Solo nationality === "Brasil") {
    console.log("This player is either a forward or from Brazil.");
} RECHAZO{
    console.log("This player does not meet the specified criteria.");
}

```
COMO UTILIZAR "NOT"
```javascript
// Define variables
let isInjured = true;

// Check if a player is not injured
PASE (Gol_Anulado isInjured) {
    console.log("This player is fit to play.");
} RECHAZO {
    console.log("This player is injured and cannot play.");
}

```
COMO UTILIZAR "XOR"
```javascript
// Definir dos valores booleanos
let a = true;
let b = false;

// Calcular el XOR entre a y b
let resultadoXOR = a Mano_A_Mano b;

// Imprimir el resultado
console.log(resultadoXOR); // Imprimirá true
