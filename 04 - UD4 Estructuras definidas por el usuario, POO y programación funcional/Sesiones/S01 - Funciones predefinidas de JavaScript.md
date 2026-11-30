---

unidad: UD4  
titulo: Estructuras definidas por el usuario, POO y programación funcional  
sesion: S01  
nombre: Funciones predefinidas de JavaScript  
duracion: 55 minutos  
tipo: material-alumnado  
estado: preparado  
criterios_evaluacion:

- "a) Se han clasificado y utilizado las funciones predefinidas del lenguaje."
    

---

# S01 - Funciones predefinidas de JavaScript

## 1. ¿Qué es una función?

Una función es un bloque de código diseñado para realizar una tarea concreta.

Las funciones permiten reutilizar código, organizar programas y evitar tener que escribir las mismas instrucciones varias veces.

Por ejemplo, imaginemos que necesitamos convertir una cadena de texto en un número.

```
let edad = "25";

let edadNumerica = Number(edad);

console.log(edadNumerica);
```

En este ejemplo:

- `Number()` convierte el texto en un número.
    
- `console.log()` muestra el resultado.
    
- Ambas son funciones proporcionadas por JavaScript.
    

## 2. Funciones predefinidas

JavaScript incorpora numerosas funciones que podemos utilizar directamente sin tener que programarlas nosotros.

Se denominan **funciones predefinidas o integradas**.

Podemos clasificarlas según su utilidad.

### 2.1. Funciones de conversión

Permiten transformar valores de un tipo de dato a otro.

|Función|Utilidad|
|---|---|
|`Number()`|Convierte un valor en número.|
|`String()`|Convierte un valor en texto.|
|`Boolean()`|Convierte un valor en booleano.|
|`parseInt()`|Extrae un número entero de un texto.|
|`parseFloat()`|Extrae un número decimal de un texto.|

Ejemplos:

```
let numero = Number("45");
let texto = String(25);
let decimal = parseFloat("12.75");
let entero = parseInt("35.8");

console.log(numero);  // 45
console.log(texto);   // "25"
console.log(decimal); // 12.75
console.log(entero);  // 35
```

Es importante comprender que `parseInt()` elimina la parte decimal, mientras que `Number()` intenta convertir el valor completo.

```
console.log(Number("35.8"));   // 35.8
console.log(parseInt("35.8")); // 35
```

### 2.2. Funciones de comprobación

Permiten comprobar determinadas condiciones relacionadas con los valores.

|Función|Utilidad|
|---|---|
|`isNaN()`|Comprueba si un valor no puede interpretarse como número.|
|`isFinite()`|Comprueba si un valor es un número finito.|

Ejemplo:

```
let valor1 = "hola";
let valor2 = 25;

console.log(isNaN(valor1)); // true
console.log(isNaN(valor2)); // false
```

La función `isNaN()` devuelve un valor booleano:

- `true`: el valor no es interpretable como número.
    
- `false`: el valor puede interpretarse como número.
    

### 2.3. Funciones de interacción con el navegador

JavaScript también proporciona funciones para interactuar con el usuario cuando ejecutamos código en un navegador.

|Función|Utilidad|
|---|---|
|`alert()`|Muestra una ventana de aviso.|
|`prompt()`|Solicita información al usuario.|
|`confirm()`|Solicita una confirmación.|

Ejemplo:

```
let nombre = prompt("Introduce tu nombre");

alert("Hola " + nombre);
```

Ejemplo utilizando `confirm()`:

```
let respuesta = confirm("¿Quieres continuar?");

console.log(respuesta);
```

La función `confirm()` devuelve:

- `true` si el usuario acepta.
    
- `false` si el usuario cancela.
    

Estas funciones están disponibles en los navegadores, pero no forman parte del entorno estándar de Node.js.

### 2.4. Funciones relacionadas con la salida de información

Una de las funciones que más utilizaremos durante el desarrollo es:

```
console.log();
```

Permite mostrar información en la consola del navegador o de Node.js.

También existen otras funciones:

```
console.error("Se ha producido un error");

console.warn("Advertencia");

console.info("Información del programa");
```

Son especialmente útiles durante el desarrollo y la depuración de aplicaciones.

## 3. Diferencia entre función y método

Es importante distinguir ambos conceptos.

Una **función** es un bloque de código que podemos ejecutar mediante su nombre.

Un **método** es una función asociada a un objeto.

Ejemplo de función:

```
let numero = Number("20");
```

Ejemplo de método:

```
let nombre = "javascript";

nombre.toUpperCase();
```

En el segundo ejemplo, `toUpperCase()` es un método del objeto String.

La diferencia fundamental está en cómo se relacionan con los objetos.

## 4. ¿Cómo utilizamos una función?

Normalmente, una función se ejecuta escribiendo su nombre seguido de paréntesis.

```
funcion();
```

En ocasiones, podemos introducir información dentro de los paréntesis.

Esa información se denomina argumento.

```
Number("25");
```

En este ejemplo, `"25"` es el argumento que recibe la función `Number()`.

Una función también puede devolver un resultado.

```
let resultado = Number("25");
```

El resultado de la conversión se almacena en la variable `resultado`.

## 5. Ejemplo práctico completo

Vamos a crear un pequeño programa que solicite información al usuario y realice varias operaciones.

```
let nombre = prompt("Introduce tu nombre");

let edadTexto = prompt("Introduce tu edad");

let edad = Number(edadTexto);

let mayorEdad = edad >= 18;

console.log("Nombre:", nombre);
console.log("Edad:", edad);
console.log("¿Es mayor de edad?", mayorEdad);
```

En este programa utilizamos varias funciones predefinidas:

1. `prompt()` solicita información.
    
2. `Number()` convierte el texto en número.
    
3. `console.log()` muestra los resultados.
    

Además, utilizamos una comparación para obtener un resultado booleano.

## 6. Ejercicios prácticos

### Ejercicio 1. Conversión de datos

Crea un programa que:

1. Declare una variable con el texto `"150"`.
    
2. Convierta ese texto en un número.
    
3. Muestre el resultado.
    
4. Compruebe el tipo de dato utilizando `typeof`.
    

Resultado esperado:

```
150
number
```

### Ejercicio 2. Conversión decimal

Crea un programa que utilice el siguiente texto:

```
let precio = "19.95";
```

Realiza las siguientes operaciones:

1. Convierte el texto utilizando `Number()`.
    
2. Convierte el texto utilizando `parseInt()`.
    
3. Muestra ambos resultados.
    
4. Explica por qué son diferentes.
    

### Ejercicio 3. Comprobación numérica

Crea un programa que compruebe los siguientes valores:

```
let valor1 = "hola";
let valor2 = "125";
let valor3 = 50;
```

Utiliza `isNaN()` para comprobar cada variable y muestra los resultados por consola.

### Ejercicio 4. Interacción con el usuario

Desarrolla un programa que:

1. Solicite el nombre del usuario.
    
2. Solicite su edad.
    
3. Convierta la edad a número.
    
4. Muestre un mensaje indicando si es mayor o menor de edad.
    

### Ejercicio 5. Programa integrador

Desarrolla un programa que solicite al usuario:

- Su nombre.
    
- El precio de un producto.
    
- La cantidad de productos que desea comprar.
    

El programa debe:

1. Convertir el precio y la cantidad a números.
    
2. Calcular el importe total.
    
3. Mostrar el nombre del comprador.
    
4. Mostrar el importe total por consola.
    

## 7. Resumen de la sesión

|Concepto|Qué debemos recordar|
|---|---|
|Función|Bloque de código que realiza una tarea.|
|Función predefinida|Función que proporciona JavaScript.|
|Argumento|Información que recibe una función.|
|Valor de retorno|Resultado que devuelve una función.|
|Método|Función asociada a un objeto.|
|`Number()`|Conversión a número.|
|`String()`|Conversión a texto.|
|`parseInt()`|Conversión a entero.|
|`parseFloat()`|Conversión a decimal.|
|`isNaN()`|Comprobación numérica.|

## 8. Criterio de evaluación

Esta sesión trabaja el siguiente criterio:

**a) Se han clasificado y utilizado las funciones predefinidas del lenguaje.**

El alumnado deberá ser capaz de:

- Identificar funciones predefinidas.
    
- Diferenciar funciones y métodos.
    
- Utilizar funciones de conversión.
    
- Utilizar funciones de comprobación.
    
- Aplicar funciones de interacción y salida de información.
    

---

**Control docente:** sesión preparada. No se considera impartida hasta su realización en el aula.