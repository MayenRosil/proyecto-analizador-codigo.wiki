En ATOM, las clases son los bloques fundamentales para la programación orientada a Objetos, y se definen con la clave "PARTIDO". Aqui se podra encontrar el resumen de como se definen las clases, atributos, constructores e instancias en ATOM.

### CLASES

Una clase en ATOM se define con la palabra clave "PARTIDO" seguida del nombre de la clase, siendo su estructura:

```javascript
PLANTILLA PARTIDO nombre_de_la_clase {
    //Cuerpo de la clase
}
```
**EJEMPLO:**
```javascript
PLANTILLA PARTIDO miclase{
    //cuerpo de la clase
}
```


***


### ATRIBUTOS
Los atributos son variables que pertenecen a la clase. Se definen en el cuerpo de la clase y especifican las caracteristicas que tienen los objetos de esa clase y su estructura es:

```javascript
PLANTILLA PARTIDO nombre_de_la_clase {
    //Atributos
    TECNICO atributo1;
    DEFENSA atributo2;
}
```
**EJEMPLO:**
```javascript
PLANTILLA PARTIDO persona{
    TECNICO nombre;
    DEFENSA edad;
    VOLANTE altura;
}
```


***


### CONSTRUCTORES
Un constructor es un metodo especial que se llama automaticamente cuando se crea una instancia en su clase. Se utiliza para inicializar los objetos de la clase. En java un constructor tiene el mismo nombre que la clase y no tiene un tipo de retorno explicito, su estructura es:

```javascript
PLANTILLA PARTIDO nombre_clase {
    //Atributos
    TECNICO atributo1;
    DEFENSA atributo2;
    
    //Constructor
    PLANTILLA nombre_clase(TECNICO atributo1, DEFENSA atributo2){
        PELOTA.atributo1 = atributo1;
        PELOTA.atributo2 = atributo2;
    }
}
``` 
**EJEMPLO:**
```javascript
PLANTILLA PARTIDO persona{
    TECNICO nombre;
    DEFENSA edad;
    VOLANTE altura;
    PLANTILLA persona(TECNICO nombre, DEFENSA edad, VOLANTE altura){
        PELOTA.nombre = nombre;
        PELOTA.edad = edad;
        PELOTA.altura = altura;
    }
}
```


***


### INSTANCIAS
Una instancia de una clase es un objeto creado a partir de esa clase. Para crear una instancia en ATOM, utilizamos el operador "CONTRATACION", seguido del nombre del constructor de la clase, a continuación su estructura.

```javascript
NombreDeLaClase nombreDeLaInstancia = CONTRATACION NombreDeLaClase(argumentosDelConstructor);
```
**EJEMPLO:**
```javascript
Persona persona1 = CONTRATACION Persona("Juan", 25, 1.75);
```
