---

unidad: UD4  
titulo: Estructuras definidas por el usuario, POO y programación funcional  
sesion: S05  
nombre: Funciones flecha y funciones como valores  
duracion: 55 minutos  
tipo: material-alumnado  
estado: preparado  
criterios_evaluacion:

- "a) Se han clasificado y utilizado las funciones predefinidas del lenguaje."
    
- "b) Se han creado y utilizado funciones definidas por el usuario."
    

---

# S05 - Funciones flecha y funciones como valores

## 1. Introducción

Hasta ahora hemos creado funciones utilizando la palabra reservada `function`.

Por ejemplo:

```
function sumar(a, b) {
    return a + b;
}

console.log(sumar(5, 3));
```

JavaScript dispone de otra forma de crear funciones: las **funciones flecha**.

Las funciones flecha permiten escribir determinadas funciones de una manera más compacta y son especialmente utilizadas en el desarrollo web moderno.

Además, en JavaScript las funciones pueden almacenarse en variables, pasarse como argumentos a otras funciones y utilizarse como cualquier otro valor.

Estos conceptos serán importantes para comprender la programación funcional y trabajar posteriormente con métodos de arrays como `map()`, `filter()` y `reduce()`.

## 2. ¿Qué es una función flecha?

Una función flecha es una forma de definir funciones utilizando el operador `=>`.

Su estructura básica es:

```
const nombreFuncion = (parametros) => {
    // Instrucciones
};
```

Ejemplo:

```
const saludar = () => {
    console.log("Hola, bienvenido");
};

saludar();
```

Resultado:

```
Hola, bienvenido
```

Observa las diferencias con una función tradicional:

```
function saludar() {
    console.log("Hola, bienvenido");
}
```

```
const saludar = () => {
    console.log("Hola, bienvenido");
};
```

Ambas pueden realizar la misma tarea, pero utilizan una sintaxis diferente.

En el segundo caso:

- `const` declara una variable.
    
- `saludar` es el nombre de la variable.
    
- `()` contiene los parámetros.
    
- `=>` identifica la función flecha.
    
- `{}` contiene las instrucciones.
    

## 3. Funciones flecha con parámetros

Las funciones flecha pueden recibir parámetros igual que las funciones tradicionales.

Ejemplo:

```
const saludar = (nombre) => {
    console.log("Hola " + nombre);
};

saludar("Laura");
saludar("Carlos");
```

Resultado:

```
Hola Laura
Hola Carlos
```

También podemos utilizar varios parámetros:

```
const sumar = (numero1, numero2) => {
    return numero1 + numero2;
};

let resultado = sumar(10, 20);

console.log(resultado);
```

Resultado:

```
30
```

El funcionamiento es equivalente al de una función tradicional.

## 4. Funciones flecha con retorno implícito

Una de las características más interesantes de las funciones flecha es que podemos simplificar su escritura cuando solamente contienen una expresión.

Por ejemplo:

```
const sumar = (a, b) => {
    return a + b;
};
```

Podemos escribirla de forma más sencilla:

```
const sumar = (a, b) => a + b;
```

En este caso, JavaScript devuelve automáticamente el resultado de la expresión.

Esto se denomina **retorno implícito**.

Otro ejemplo:

```
const calcularDoble = numero => numero * 2;

console.log(calcularDoble(5));
```

Resultado:

```
10
```

Cuando una función flecha tiene un único parámetro, podemos omitir los paréntesis.

Estas simplificaciones tienen algunas reglas:

|Situación|Sintaxis|
|---|---|
|Sin parámetros|`() => expresión`|
|Un parámetro|`numero => expresión`|
|Varios parámetros|`(a, b) => expresión`|
|Una expresión|Retorno implícito|
|Varias instrucciones|Se utilizan `{}` y normalmente `return`|

**Importante:** si utilizamos llaves `{}`, necesitamos escribir `return` cuando queremos devolver un resultado.

Ejemplo:

```
const multiplicar = (a, b) => {
    return a * b;
};
```

Si escribimos:

```
const multiplicar = (a, b) => {
    a * b;
};
```

La función no devuelve el resultado, porque no hemos utilizado `return`.

## 5. Comparación entre funciones tradicionales y funciones flecha

Observa las siguientes equivalencias:

### Ejemplo 1. Saludar

Función tradicional:

```
function saludar(nombre) {
    return "Hola " + nombre;
}
```

Función flecha:

```
const saludar = nombre => "Hola " + nombre;
```

### Ejemplo 2. Calcular una suma

Función tradicional:

```
function sumar(a, b) {
    return a + b;
}
```

Función flecha:

```
const sumar = (a, b) => a + b;
```

### Ejemplo 3. Comprobar mayoría de edad

Función tradicional:

```
function esMayorEdad(edad) {
    return edad >= 18;
}
```

Función flecha:

```
const esMayorEdad = edad => edad >= 18;
```

Ambas formas son válidas.

Las funciones flecha son especialmente cómodas cuando necesitamos funciones pequeñas que realizan operaciones concretas.

## 6. Las funciones son valores en JavaScript

Una característica importante de JavaScript es que las funciones son **objetos de primera clase**.

Esto significa que podemos tratarlas como valores.

Por ejemplo, podemos almacenar una función en una variable:

```
const saludar = function() {
    console.log("Hola");
};

saludar();
```

En este ejemplo no hemos declarado una función utilizando un nombre directamente después de `function`.

Hemos creado una expresión de función y la hemos asignado a una variable.

También podemos utilizar una función flecha:

```
const saludar = () => {
    console.log("Hola");
};

saludar();
```

Ambas formas permiten almacenar una función en una variable.

## 7. Pasar una función como argumento

Podemos pasar una función como argumento de otra función.

Esto permite crear programas más flexibles.

Ejemplo:

```
function ejecutarOperacion(funcion) {
    funcion();
}

function mostrarMensaje() {
    console.log("Ejecutando una función");
}

ejecutarOperacion(mostrarMensaje);
```

Resultado:

```
Ejecutando una función
```

Observa que al llamar a `ejecutarOperacion()` hemos escrito:

```
ejecutarOperacion(mostrarMensaje);
```

No hemos escrito `mostrarMensaje()`.

Esto es importante:

- `mostrarMensaje` representa la función.
    
- `mostrarMensaje()` ejecuta la función.
    

Al pasar una función como argumento, normalmente escribimos su nombre sin paréntesis.

## 8. Funciones callback

Una función callback es una función que se pasa como argumento a otra función para que sea ejecutada posteriormente.

Ejemplo:

```
function procesarUsuario(nombre, callback) {

    console.log("Procesando usuario: " + nombre);

    callback();
}

function mostrarMensaje() {
    console.log("Proceso finalizado");
}

procesarUsuario("Ana", mostrarMensaje);
```

Resultado:

```
Procesando usuario: Ana
Proceso finalizado
```

La función `mostrarMensaje` se pasa como argumento y se ejecuta desde dentro de `procesarUsuario`.

También podemos utilizar una función flecha directamente:

```
procesarUsuario("Carlos", () => {
    console.log("Proceso finalizado");
});
```

Esto es muy habitual en JavaScript.

Por ejemplo, cuando utilizamos eventos:

```
document.querySelector("button").addEventListener("click", () => {
    console.log("Has pulsado el botón");
});
```

En este caso, la función flecha es un callback que se ejecuta cuando el usuario hace clic en el botón.

## 9. Diferencia entre pasar una función y ejecutar una función

Es importante comprender esta diferencia:

```
function saludar() {
    console.log("Hola");
}
```

Pasar la función:

```
ejecutarOperacion(saludar);
```

Ejecutar la función:

```
saludar();
```

Si escribimos:

```
ejecutarOperacion(saludar());
```

Primero se ejecutará `saludar()` y su resultado será el argumento enviado a `ejecutarOperacion`.

Esto puede provocar resultados diferentes a los esperados.

## 10. Ejemplo práctico completo

Vamos a crear una pequeña calculadora utilizando funciones flecha y callbacks.

```
const sumar = (a, b) => a + b;

const restar = (a, b) => a - b;

const multiplicar = (a, b) => a * b;

function ejecutarOperacion(a, b, operacion) {

    let resultado = operacion(a, b);

    console.log("Resultado: " + resultado);
}

ejecutarOperacion(10, 5, sumar);

ejecutarOperacion(10, 5, restar);

ejecutarOperacion(10, 5, multiplicar);
```

Resultado:

```
Resultado: 15
Resultado: 5
Resultado: 50
```

La función `ejecutarOperacion()` recibe:

- El primer número.
    
- El segundo número.
    
- Una función que indica qué operación debe realizarse.
    

De esta manera, podemos reutilizar la misma función principal con diferentes operaciones.

## 11. Ejercicios prácticos

### Ejercicio 1. Primera función flecha

Crea una función flecha llamada `mostrarMensaje` que muestre por consola:

```
Estoy aprendiendo funciones flecha
```

Ejecuta la función dos veces.

### Ejercicio 2. Calcular el cuadrado

Crea una función flecha llamada `calcularCuadrado` que reciba un número y devuelva su cuadrado.

Utiliza retorno implícito.

Prueba con los valores 4, 7 y 10.

### Ejercicio 3. Comprobar una edad

Crea una función flecha llamada `esMayorEdad` que reciba una edad y devuelva:

- `true` si la edad es igual o superior a 18.
    
- `false` si es inferior a 18.
    

Prueba con tres edades diferentes.

### Ejercicio 4. Funciones como argumentos

Crea dos funciones flecha:

- `sumar(a, b)`.
    
- `multiplicar(a, b)`.
    

Después, crea una función llamada `ejecutarOperacion()` que reciba dos números y una función como tercer argumento.

La función debe ejecutar la operación recibida y mostrar el resultado.

### Ejercicio 5. Sistema de mensajes

Crea una función llamada `procesarMensaje()` que reciba:

- Un nombre.
    
- Una función callback.
    

La función debe mostrar un mensaje indicando que está procesando al usuario y después ejecutar el callback.

Utiliza una función flecha como callback para mostrar:

```
Usuario procesado correctamente
```

### Ejercicio 6. Calculadora flexible

Desarrolla una calculadora que utilice funciones flecha para realizar:

- Suma.
    
- Resta.
    
- Multiplicación.
    
- División.
    

Crea una función principal llamada `calculadora()` que reciba dos números y una función de operación.

La calculadora debe ejecutar la operación recibida y devolver el resultado.

Incluye una comprobación para evitar dividir entre cero.

## 12. Resumen de la sesión

|Concepto|Descripción|
|---|---|
|Función flecha|Forma alternativa de declarar funciones utilizando `=>`.|
|`=>`|Operador utilizado para definir una función flecha.|
|Retorno implícito|Devolución automática de una expresión cuando se omiten las llaves.|
|Función como valor|Posibilidad de almacenar una función en una variable.|
|Callback|Función que se pasa como argumento a otra función.|
|Función de primera clase|Función que puede tratarse como un valor.|

## 13. Criterios de evaluación

Esta sesión trabaja los siguientes criterios:

**a) Se han clasificado y utilizado las funciones predefinidas del lenguaje.**

**b) Se han creado y utilizado funciones definidas por el usuario.**

El alumnado deberá ser capaz de:

- Crear funciones utilizando la sintaxis tradicional.
    
- Crear funciones flecha.
    
- Diferenciar retorno explícito e implícito.
    
- Almacenar funciones en variables.
    
- Pasar funciones como argumentos.
    
- Comprender el funcionamiento de los callbacks.
    
- Utilizar funciones como elementos reutilizables dentro de un programa.
    

---

**Control docente:** sesión preparada. No se considera impartida hasta su realización en el aula.