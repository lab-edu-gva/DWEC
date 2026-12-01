
---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S06
nombre: Programación funcional: funciones puras e inmutabilidad
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
criterios_evaluacion:
  - "a) Se han clasificado y utilizado las funciones predefinidas del lenguaje."
  - "b) Se han creado y utilizado funciones definidas por el usuario."
---

# S06 - Programación funcional: funciones puras e inmutabilidad

## 1. Introducción a la programación funcional

La programación funcional es un paradigma de programación que se basa en utilizar funciones para organizar y resolver problemas.

En JavaScript podemos trabajar con programación funcional utilizando funciones que reciben datos, realizan operaciones y devuelven resultados.

Su objetivo es conseguir código:

- Más organizado.
- Más fácil de comprender.
- Más sencillo de probar.
- Más predecible.
- Con menos efectos secundarios.

Hasta ahora hemos trabajado con funciones que permiten ejecutar determinadas instrucciones. En esta sesión vamos a aprender a utilizar funciones siguiendo dos principios importantes:

1. Funciones puras.
2. Inmutabilidad.

## 2. Funciones puras

Una función pura es aquella que cumple dos condiciones:

- Siempre devuelve el mismo resultado cuando recibe los mismos argumentos.
- No modifica datos externos ni produce efectos secundarios.

### 2.1. Ejemplo de función pura

```javascript
function sumar(a, b) {
    return a + b;
}

console.log(sumar(5, 3)); // 8
console.log(sumar(5, 3)); // 8
console.log(sumar(5, 3)); // 8
```

Esta función es pura porque:

- Recibe dos parámetros.
- Realiza una operación matemática.
- Devuelve el resultado.
- No modifica ninguna variable externa.
- Siempre devuelve el mismo resultado para los mismos argumentos.

### 2.2. Ejemplo de función no pura

Observa el siguiente código:

```javascript
let resultado = 0;

function sumar(a, b) {
    resultado = a + b;
    return resultado;
}

console.log(sumar(5, 3));
```

Esta función modifica una variable externa llamada `resultado`.

Por tanto, tiene un efecto secundario y no es una función pura.

### 2.3. Comparación

| Función pura | Función no pura |
|---|---|
| No modifica variables externas. | Puede modificar variables externas. |
| Mismo resultado con los mismos argumentos. | Puede depender de datos externos. |
| Es más predecible. | Puede ser más difícil de comprobar. |
| No produce efectos secundarios. | Puede producir efectos secundarios. |

## 3. Los efectos secundarios

Un efecto secundario se produce cuando una función realiza alguna acción que modifica o afecta a elementos externos a ella.

Algunos ejemplos son:

- Modificar una variable global.
- Modificar directamente un array recibido.
- Modificar las propiedades de un objeto externo.
- Escribir información en el DOM.
- Mostrar mensajes mediante `alert()`.
- Escribir información en la consola mediante `console.log()`.

Ejemplo:

```javascript
let contador = 0;

function incrementar() {
    contador++;
}

incrementar();

console.log(contador); // 1
```

La función modifica una variable que se encuentra fuera de ella.

Por tanto, no es pura.

## 4. Inmutabilidad

La inmutabilidad consiste en evitar modificar directamente los datos originales.

En lugar de cambiar un dato existente, creamos uno nuevo con el resultado de la operación.

Es especialmente importante cuando trabajamos con arrays y objetos.

### 4.1. Modificación de un array

Observa este ejemplo:

```javascript
let numeros = [10, 20, 30];

numeros.push(40);

console.log(numeros);
```

Resultado:

```javascript
[10, 20, 30, 40]
```

El método `push()` modifica directamente el array original.

Por tanto, no estamos trabajando de forma inmutable.

### 4.2. Crear un nuevo array

Podemos conseguir el mismo resultado sin modificar el array original:

```javascript
let numeros = [10, 20, 30];

let nuevosNumeros = [...numeros, 40];

console.log(numeros);
console.log(nuevosNumeros);
```

Resultado:

```javascript
[10, 20, 30]
[10, 20, 30, 40]
```

El operador `...` se denomina operador de propagación o *spread operator*.

Permite copiar los elementos de un array y utilizarlos para construir otro.

De esta forma:

- `numeros` conserva sus valores originales.
- `nuevosNumeros` contiene los valores originales y el nuevo elemento.

### 4.3. Inmutabilidad en objetos

También podemos aplicar este principio a los objetos.

Ejemplo:

```javascript
let usuario = {
    nombre: "Carlos",
    edad: 25
};

let nuevoUsuario = {
    ...usuario,
    edad: 26
};

console.log(usuario);
console.log(nuevoUsuario);
```

Resultado:

```javascript
{ nombre: "Carlos", edad: 25 }
{ nombre: "Carlos", edad: 26 }
```

El objeto original no se modifica.

Se crea un nuevo objeto con los datos anteriores y la edad actualizada.

**Importante:** El operador `...` realiza una copia superficial (*shallow copy*). Si existen objetos o arrays anidados, sus referencias internas pueden seguir compartiéndose.

## 5. Relación entre funciones puras e inmutabilidad

Ambos conceptos están relacionados.

Las funciones puras evitan depender de datos externos y producir efectos secundarios.

La inmutabilidad evita modificar directamente los datos originales.

Por ejemplo:

```javascript
function aumentarEdad(usuario) {
    return {
        ...usuario,
        edad: usuario.edad + 1
    };
}

let persona = {
    nombre: "Ana",
    edad: 30
};

let personaActualizada = aumentarEdad(persona);

console.log(persona);
console.log(personaActualizada);
```

Resultado:

```javascript
{ nombre: "Ana", edad: 30 }
{ nombre: "Ana", edad: 31 }
```

La función recibe un objeto y devuelve uno nuevo sin modificar el original.

Por tanto, es una función pura siempre que no existan efectos secundarios adicionales.

## 6. Ejercicios prácticos

### Ejercicio 1. Identificar funciones puras

Indica si las siguientes funciones son puras o no puras. Justifica tu respuesta.

**A**

```javascript
function multiplicar(a, b) {
    return a * b;
}
```

**B**

```javascript
let total = 100;

function calcularPrecio(precio) {
    total = precio;
    return total;
}
```

**C**

```javascript
function obtenerDoble(numero) {
    return numero * 2;
}
```

**D**

```javascript
function mostrarMensaje() {
    alert("Hola");
}
```

### Ejercicio 2. Evitar modificar un array

Disponemos del siguiente array:

```javascript
let productos = ["Teclado", "Ratón", "Monitor"];
```

Realiza las siguientes operaciones:

1. Crea un nuevo array llamado `nuevosProductos`.
2. Añade el producto `"Impresora"` al nuevo array.
3. Muestra ambos arrays por consola.
4. Comprueba que el array original no ha cambiado.

No puedes utilizar `push()` sobre el array original.

### Ejercicio 3. Actualizar un objeto

Disponemos del siguiente objeto:

```javascript
let empleado = {
    nombre: "Laura",
    departamento: "Administración",
    salario: 1800
};
```

Crea una función llamada `actualizarSalario()` que:

1. Reciba un objeto empleado y una cantidad.
2. Devuelva un nuevo objeto.
3. Mantenga el nombre y el departamento.
4. Actualice el salario con la cantidad recibida.
5. No modifique el objeto original.

Comprueba el funcionamiento mostrando ambos objetos por consola.

### Ejercicio 4. Crear una función pura

Crea una función llamada `calcularDescuento()` que:

1. Reciba el precio de un producto.
2. Reciba el porcentaje de descuento.
3. Calcule el descuento correspondiente.
4. Devuelva el precio final.

Prueba la función con los siguientes datos:

- Precio: 100 €
- Descuento: 10 %
- Precio: 250 €
- Descuento: 20 %

Comprueba que las llamadas con los mismos argumentos siempre devuelven el mismo resultado.

## 7. Resumen de la sesión

En esta sesión hemos aprendido:

- Qué es la programación funcional.
- Qué caracteriza a una función pura.
- Qué son los efectos secundarios.
- Qué significa trabajar con inmutabilidad.
- Cómo evitar modificar arrays originales.
- Cómo crear nuevos objetos utilizando el operador `...`.
- Cómo combinar funciones puras e inmutabilidad.

## 8. Conceptos que debes recordar

| Concepto | Definición |
|---|---|
| Programación funcional | Paradigma basado en el uso de funciones. |
| Función pura | Devuelve siempre el mismo resultado para los mismos argumentos y no produce efectos secundarios. |
| Efecto secundario | Acción que modifica o afecta a elementos externos. |
| Inmutabilidad | Principio que evita modificar directamente los datos originales. |
| Spread operator | Operador `...` que permite expandir elementos de arrays u objetos. |

## 9. Autoevaluación

Antes de finalizar, comprueba que puedes responder a estas preguntas:

1. ¿Qué dos condiciones debe cumplir una función pura?
2. ¿Por qué una función que modifica una variable global no es pura?
3. ¿Qué significa trabajar con inmutabilidad?
4. ¿Qué diferencia existe entre `push()` y utilizar el operador `...` para crear un nuevo array?
5. ¿Cómo podemos actualizar un objeto sin modificar el original?