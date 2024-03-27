Para el uso de operadores logicos en el lenguaje de programación "ATOM" son los siguientes:

```
AND = Doblete
OR = Alternativa
NOT = Recuperar
```
COMO UTILIZAR "AND"
```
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
```
// Define variables
let position = "delantero";
let nationality = "Brasil";


PASE (position === "delantero" Alternativa nationality === "Brasil") {
    console.log("This player is either a forward or from Brazil.");
} RECHAZO{
    console.log("This player does not meet the specified criteria.");
}

```
COMO UTILIZAR "NOT"
```
// Define variables
let isInjured = true;

// Check if a player is not injured
PASE (Recuperar isInjured) {
    console.log("This player is fit to play.");
} RECHAZO {
    console.log("This player is injured and cannot play.");
}

