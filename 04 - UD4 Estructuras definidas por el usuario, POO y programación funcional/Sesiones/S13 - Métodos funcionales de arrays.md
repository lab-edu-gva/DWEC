---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S13
nombre: Métodos funcionales de arrays
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---
# S13. Métodos funcionales de arrays

## 1. Introducción

Hasta ahora hemos trabajado con arrays y diferentes formas de recorrerlos y modificarlos.

Por ejemplo, podemos utilizar un bucle `for` para recorrer una lista de productos:

```javascript
const productos = ["Teclado", "Ratón", "Monitor"];

for (let i = 0; i < productos.length; i++) {
    console.log(productos[i]);
}
```

JavaScript dispone de métodos que permiten trabajar con arrays de una forma más expresiva y funcional.

Estos métodos reciben normalmente una función como argumento. Por eso se denominan **métodos de orden superior**.

Los métodos que vamos a estudiar son:

- `map()`
- `filter()`
- `find()`
- `findIndex()`
- `reduce()`
- `some()`
- `every()`

Todos ellos permiten realizar operaciones sobre los elementos de un array sin tener que escribir manualmente un bucle para cada tarea.

## 2. ¿Qué es una función callback?

Antes de estudiar los métodos, necesitamos entender qué es una función callback.

Una *callback* es una función que se pasa como argumento a otra función para que esta pueda ejecutarla.

Ejemplo:

```javascript
function mostrarResultado(valor) {
    console.log(valor);
}

function procesarDato(callback) {
    callback("Operación completada");
}

procesarDato(mostrarResultado);
```

Resultado:

```text
Operación completada
```

En los métodos de arrays utilizaremos callbacks para indicar qué operación queremos realizar con cada elemento.

Por ejemplo:

```javascript
const numeros = [1, 2, 3, 4];

numeros.forEach(numero => {
    console.log(numero);
});
```

La función flecha es la callback que se ejecuta para cada elemento.

En estos métodos, la callback puede recibir tres parámetros:

```javascript
array.metodo((elemento, indice, arrayOriginal) => {
    // Operación
});
```

- `elemento`: valor actual que se está procesando.
- `indice`: posición del elemento.
- `arrayOriginal`: array sobre el que se ejecuta el método.

Normalmente utilizaremos solamente el primer parámetro.

---

## 3. Método map()

El método `map()` permite crear un nuevo array transformando cada uno de los elementos del array original.

**Importante:** `map()` no modifica el array original. Devuelve un nuevo array con los resultados de la transformación.

### Ejemplo 1. Duplicar números

Tenemos el siguiente array:

```javascript
const numeros = [1, 2, 3, 4, 5];
```

Queremos obtener otro array con todos los números multiplicados por dos.

```javascript
const dobles = numeros.map(numero => numero * 2);

console.log(dobles);
```

Resultado:

```text
[2, 4, 6, 8, 10]
```

El array original continúa siendo:

```javascript
[1, 2, 3, 4, 5]
```

### ¿Cómo funciona?

1. `map()` recorre todos los elementos.
2. La callback recibe cada número.
3. Multiplica el número por dos.
4. Guarda el resultado en un nuevo array.
5. Devuelve el nuevo array.

### Ejemplo 2. Transformar textos

```javascript
const nombres = ["ana", "carlos", "laura"];

const nombresMayusculas = nombres.map(nombre => {
    return nombre.toUpperCase();
});

console.log(nombresMayusculas);
```

Resultado:

```text
["ANA", "CARLOS", "LAURA"]
```

### Ejemplo 3. Trabajar con objetos

```javascript
const productos = [
    { nombre: "Teclado", precio: 25 },
    { nombre: "Ratón", precio: 15 },
    { nombre: "Monitor", precio: 180 }
];

const nombresProductos = productos.map(producto => producto.nombre);

console.log(nombresProductos);
```

Resultado:

```text
["Teclado", "Ratón", "Monitor"]
```

**¿Cuándo utilizamos map()?**

Cuando queremos transformar todos los elementos de un array y obtener otro array con los resultados.

---

## 4. Método filter()

El método `filter()` permite crear un nuevo array que contiene únicamente los elementos que cumplen una determinada condición.

La callback debe devolver un valor booleano:

- `true`: el elemento se incluye.
- `false`: el elemento se descarta.

### Ejemplo 1. Obtener números mayores que cinco

```javascript
const numeros = [2, 5, 8, 10, 3, 12];

const mayores = numeros.filter(numero => numero > 5);

console.log(mayores);
```

Resultado:

```text
[8, 10, 12]
```

### ¿Cómo funciona?

El método comprueba cada elemento:

| Número | ¿Es mayor que 5? | ¿Se incluye? |
|---:|---|---|
| 2 | No | No |
| 5 | No | No |
| 8 | Sí | Sí |
| 10 | Sí | Sí |
| 3 | No | No |
| 12 | Sí | Sí |

### Ejemplo 2. Filtrar productos

```javascript
const productos = [
    { nombre: "Teclado", precio: 25 },
    { nombre: "Ratón", precio: 15 },
    { nombre: "Monitor", precio: 180 },
    { nombre: "Portátil", precio: 900 }
];

const productosCaros = productos.filter(producto => producto.precio > 100);

console.log(productosCaros);
```

Resultado:

```text
[
    { nombre: "Monitor", precio: 180 },
    { nombre: "Portátil", precio: 900 }
]
```

El array original no se modifica.

**¿Cuándo utilizamos filter()?**

Cuando necesitamos seleccionar determinados elementos de un array según una condición.

---

## 5. Método find()

El método `find()` permite localizar el primer elemento de un array que cumple una condición.

A diferencia de `filter()`, no devuelve un array, sino el propio elemento encontrado.

Si no encuentra ningún elemento, devuelve `undefined`.

### Ejemplo 1. Buscar un número

```javascript
const numeros = [3, 7, 12, 15, 20];

const resultado = numeros.find(numero => numero > 10);

console.log(resultado);
```

Resultado:

```text
12
```

Aunque hay varios números mayores que diez, solamente devuelve el primero.

### Ejemplo 2. Buscar un producto

```javascript
const productos = [
    { id: 1, nombre: "Teclado", precio: 25 },
    { id: 2, nombre: "Ratón", precio: 15 },
    { id: 3, nombre: "Monitor", precio: 180 }
];

const producto = productos.find(producto => producto.id === 2);

console.log(producto);
```

Resultado:

```text
{ id: 2, nombre: "Ratón", precio: 15 }
```

### ¿Cuándo utilizamos find()?

Cuando queremos encontrar un único elemento que cumple una condición.

---

## 6. Método findIndex()

El método `findIndex()` funciona de forma similar a `find()`, pero devuelve la posición del primer elemento que cumple la condición.

Si no encuentra ningún elemento, devuelve `-1`.

### Ejemplo

```javascript
const numeros = [10, 20, 30, 40, 50];

const posicion = numeros.findIndex(numero => numero > 25);

console.log(posicion);
```

Resultado:

```text
2
```

El primer número mayor que 25 es el 30, que ocupa la posición 2.

Recuerda que los arrays comienzan en la posición cero.

### Diferencia entre find() y findIndex()

```javascript
const numeros = [10, 20, 30, 40];

const valor = numeros.find(numero => numero > 25);
const posicion = numeros.findIndex(numero => numero > 25);

console.log(valor);
console.log(posicion);
```

Resultado:

```text
30
2
```

- `find()` devuelve el elemento.
- `findIndex()` devuelve su posición.

---

## 7. Método reduce()

El método `reduce()` permite recorrer un array y combinar sus elementos para obtener un único resultado.

Es especialmente útil para realizar cálculos y acumulaciones.

Recibe una función callback y un valor inicial opcional.

La callback recibe:

- `acumulador`: resultado acumulado hasta el momento.
- `elementoActual`: elemento que se está procesando.
- `indice`: posición del elemento.
- `arrayOriginal`: array original.

### Ejemplo 1. Sumar números

```javascript
const numeros = [1, 2, 3, 4, 5];

const suma = numeros.reduce((acumulador, numero) => {
    return acumulador + numero;
}, 0);

console.log(suma);
```

Resultado:

```text
15
```

### ¿Cómo funciona?

El valor inicial del acumulador es `0`.

| Iteración | Acumulador anterior | Número | Resultado |
|---:|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 1 | 2 | 3 |
| 3 | 3 | 3 | 6 |
| 4 | 6 | 4 | 10 |
| 5 | 10 | 5 | 15 |

Al finalizar, `reduce()` devuelve el resultado acumulado.

### Ejemplo 2. Calcular el precio total

```javascript
const productos = [
    { nombre: "Teclado", precio: 25 },
    { nombre: "Ratón", precio: 15 },
    { nombre: "Monitor", precio: 180 }
];

const total = productos.reduce((acumulador, producto) => {
    return acumulador + producto.precio;
}, 0);

console.log(total);
```

Resultado:

```text
220
```

**Importante:** es recomendable indicar un valor inicial para el acumulador, especialmente cuando el array puede estar vacío.

**¿Cuándo utilizamos reduce()?**

Cuando necesitamos transformar todos los elementos de un array en un único resultado, como una suma, un total o un valor acumulado.

---

## 8. Método some()

El método `some()` comprueba si al menos un elemento del array cumple una condición.

Devuelve un valor booleano:

- `true`: al menos un elemento cumple la condición.
- `false`: ningún elemento la cumple.

### Ejemplo

```javascript
const edades = [15, 17, 19, 22];

const hayMayoresEdad = edades.some(edad => edad >= 18);

console.log(hayMayoresEdad);
```

Resultado:

```text
true
```

Existe al menos una persona con 18 años o más.

Otro ejemplo:

```javascript
const numeros = [1, 3, 5, 7];

const hayPares = numeros.some(numero => numero % 2 === 0);

console.log(hayPares);
```

Resultado:

```text
false
```

Ningún número es par.

---

## 9. Método every()

El método `every()` comprueba si todos los elementos de un array cumplen una condición.

También devuelve un valor booleano:

- `true`: todos los elementos cumplen la condición.
- `false`: al menos uno no la cumple.

### Ejemplo

```javascript
const notas = [6, 7, 8, 9];

const todosAprobados = notas.every(nota => nota >= 5);

console.log(todosAprobados);
```

Resultado:

```text
true
```

Todas las notas son iguales o superiores a cinco.

Otro ejemplo:

```javascript
const edades = [18, 20, 16, 25];

const todosMayores = edades.every(edad => edad >= 18);

console.log(todosMayores);
```

Resultado:

```text
false
```

Hay una persona menor de edad.

---

## 10. Comparativa de los métodos

Esta tabla es especialmente importante. Debemos saber elegir el método adecuado según el problema que queremos resolver.

| Método | ¿Para qué sirve? | ¿Qué devuelve? |
|---|---|---|
| `map()` | Transformar todos los elementos | Nuevo array |
| `filter()` | Seleccionar elementos | Nuevo array |
| `find()` | Buscar el primer elemento | Elemento o `undefined` |
| `findIndex()` | Buscar la posición del primero | Índice o `-1` |
| `reduce()` | Acumular valores | Resultado acumulado |
| `some()` | Comprobar si alguno cumple | Boolean |
| `every()` | Comprobar si todos cumplen | Boolean |

### Una forma sencilla de recordarlos

- Quiero transformar todos: `map()`.
- Quiero seleccionar algunos: `filter()`.
- Quiero encontrar uno: `find()`.
- Quiero saber dónde está: `findIndex()`.
- Quiero calcular un resultado: `reduce()`.
- Quiero saber si alguno cumple: `some()`.
- Quiero saber si todos cumplen: `every()`.

---

# 11. Ejercicios prácticos

## Ejercicio 1. Transformación de números

Disponemos del siguiente array:

```javascript
const numeros = [2, 4, 6, 8, 10];
```

Utiliza `map()` para crear un nuevo array que contenga el triple de cada número.

Muestra por consola:

1. El array original.
2. El nuevo array.
3. Comprueba que el original no ha cambiado.

## Ejercicio 2. Filtrar aprobados

Disponemos de las siguientes notas:

```javascript
const notas = [3, 7, 4, 9, 5, 2, 8, 6];
```

Utiliza `filter()` para obtener un nuevo array con las notas iguales o superiores a cinco.

Muestra el resultado.

## Ejercicio 3. Buscar un usuario

Disponemos de este array:

```javascript
const usuarios = [
    { id: 1, nombre: "Ana", edad: 22 },
    { id: 2, nombre: "Carlos", edad: 17 },
    { id: 3, nombre: "Laura", edad: 25 },
    { id: 4, nombre: "Pedro", edad: 19 }
];
```

Realiza las siguientes operaciones:

1. Utiliza `find()` para localizar al usuario con el identificador 3.
2. Utiliza `findIndex()` para localizar al usuario llamado Carlos.
3. Comprueba qué sucede cuando buscas un usuario con identificador 10.

## Ejercicio 4. Calcular el total de una compra

Disponemos de los siguientes productos:

```javascript
const compra = [
    { nombre: "Teclado", precio: 25 },
    { nombre: "Ratón", precio: 15 },
    { nombre: "Monitor", precio: 180 },
    { nombre: "Alfombrilla", precio: 10 }
];
```

Utiliza `reduce()` para calcular el precio total de la compra.

El resultado debe ser:

```text
230
```

## Ejercicio 5. Comprobar condiciones

Disponemos del siguiente array:

```javascript
const temperaturas = [18, 21, 24, 19, 27];
```

Realiza las siguientes comprobaciones:

1. Utiliza `some()` para comprobar si alguna temperatura supera los 25 grados.
2. Utiliza `every()` para comprobar si todas las temperaturas son superiores a 15 grados.
3. Utiliza `some()` para comprobar si existe alguna temperatura inferior a 10 grados.

Muestra los tres resultados.

## Ejercicio 6. Reto final: gestión de estudiantes

Disponemos de la siguiente información:

```javascript
const estudiantes = [
    { nombre: "Ana", nota: 8 },
    { nombre: "Carlos", nota: 4 },
    { nombre: "Laura", nota: 9 },
    { nombre: "Pedro", nota: 3 },
    { nombre: "Marta", nota: 7 }
];
```

Desarrolla un programa que realice las siguientes operaciones:

1. Utiliza `map()` para obtener un array con los nombres de todos los estudiantes.
2. Utiliza `filter()` para obtener los estudiantes aprobados.
3. Utiliza `find()` para localizar a Laura.
4. Utiliza `findIndex()` para localizar a Pedro.
5. Utiliza `reduce()` para calcular la suma de todas las notas.
6. Calcula la nota media utilizando el resultado anterior.
7. Utiliza `some()` para comprobar si hay algún estudiante suspenso.
8. Utiliza `every()` para comprobar si todos los estudiantes han aprobado.

Cada operación debe mostrar su resultado por consola.

---

# 12. Resumen de la sesión

Los métodos funcionales de arrays permiten procesar colecciones de datos utilizando funciones callback.

Debemos recordar:

- `map()` transforma los elementos y devuelve un nuevo array.
- `filter()` selecciona los elementos que cumplen una condición.
- `find()` devuelve el primer elemento que cumple una condición.
- `findIndex()` devuelve la posición del primer elemento que cumple una condición.
- `reduce()` combina los elementos para obtener un resultado acumulado.
- `some()` comprueba si al menos un elemento cumple una condición.
- `every()` comprueba si todos los elementos cumplen una condición.

Estos métodos permiten escribir código más claro y expresivo, y serán especialmente útiles cuando aprendamos a encadenarlos.

# 13. Autoevaluación

1. ¿Qué diferencia existe entre `map()` y `filter()`?
2. ¿Qué devuelve `find()` cuando no encuentra ningún elemento?
3. ¿Qué diferencia existe entre `find()` y `findIndex()`?
4. ¿Para qué sirve el acumulador de `reduce()`?
5. ¿Qué devuelve `some()`?
6. ¿Qué devuelve `every()`?
7. ¿Modifica `map()` el array original?
8. ¿Qué es una función callback?

