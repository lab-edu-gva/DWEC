---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S14
nombre: Encadenamiento de métodos funcionales
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S14. Encadenamiento de métodos funcionales

## 1. Introducción

En la sesión anterior aprendimos a utilizar diferentes métodos funcionales de arrays:

- `map()`
- `filter()`
- `find()`
- `findIndex()`
- `reduce()`
- `some()`
- `every()`

Cada uno permite realizar una operación concreta sobre un array.

Pero ¿qué ocurre cuando necesitamos realizar varias operaciones consecutivas?

Por ejemplo, imaginemos que tenemos una lista de productos y queremos:

1. Seleccionar solamente los productos que cuestan más de 20 euros.
2. Obtener sus nombres.
3. Calcular cuántos productos cumplen la condición.

Podríamos realizar estas operaciones utilizando varios arrays intermedios.

Sin embargo, JavaScript permite combinar métodos directamente.

Este mecanismo se denomina **encadenamiento de métodos**.

## 2. ¿Qué es el encadenamiento de métodos?

El encadenamiento consiste en ejecutar varios métodos consecutivamente sobre el resultado devuelto por el método anterior.

Por ejemplo:

```javascript
const numeros = [1, 2, 3, 4, 5, 6];

const resultado = numeros
    .filter(numero => numero > 2)
    .map(numero => numero * 2);

console.log(resultado);
```

Resultado:

```text
[6, 8, 10, 12]
```

Vamos a entender qué sucede.

**Primera operación:**

```javascript
.filter(numero => numero > 2)
```

Selecciona los números mayores que dos:

```text
[3, 4, 5, 6]
```

**Segunda operación:**

```javascript
.map(numero => numero * 2)
```

Multiplica cada número por dos:

```text
[6, 8, 10, 12]
```

El resultado de `filter()` es un nuevo array, por lo que podemos ejecutar `map()` directamente sobre él.

## 3. Orden de ejecución

El orden de los métodos es importante porque cada uno recibe el resultado del anterior.

Observa:

```javascript
const numeros = [1, 2, 3, 4, 5, 6];

const resultado = numeros
    .filter(numero => numero > 2)
    .map(numero => numero * 2);
```

El orden es:

1. Se ejecuta `filter()`.
2. Se obtiene un nuevo array.
3. Se ejecuta `map()` sobre ese nuevo array.
4. Se obtiene el resultado definitivo.

No se ejecutan todos los métodos simultáneamente. Se ejecutan de izquierda a derecha.

### ¿Podemos cambiar el orden?

Sí, pero el resultado puede ser diferente.

Ejemplo:

```javascript
const numeros = [1, 2, 3, 4, 5, 6];

const resultado1 = numeros
    .filter(numero => numero > 2)
    .map(numero => numero * 2);

const resultado2 = numeros
    .map(numero => numero * 2)
    .filter(numero => numero > 2);

console.log(resultado1);
console.log(resultado2);
```

Resultado:

```text
[6, 8, 10, 12]
[4, 6, 8, 10, 12]
```

¿Por qué son diferentes?

- En el primer caso, filtramos antes de multiplicar.
- En el segundo, multiplicamos antes de filtrar.

Por tanto, el orden de las operaciones puede cambiar completamente el resultado.

## 4. Encadenar filter() y map()

Esta es una de las combinaciones más habituales.

Imaginemos que tenemos una lista de estudiantes:

```javascript
const estudiantes = [
    { nombre: "Ana", nota: 8 },
    { nombre: "Carlos", nota: 4 },
    { nombre: "Laura", nota: 9 },
    { nombre: "Pedro", nota: 3 },
    { nombre: "Marta", nota: 7 }
];
```

Queremos obtener solamente los nombres de los estudiantes aprobados.

Podemos hacerlo de la siguiente manera:

```javascript
const aprobados = estudiantes
    .filter(estudiante => estudiante.nota >= 5)
    .map(estudiante => estudiante.nombre);

console.log(aprobados);
```

Resultado:

```text
["Ana", "Laura", "Marta"]
```

Primero seleccionamos los aprobados y después extraemos sus nombres.

No necesitamos crear un array adicional para guardar los estudiantes aprobados.

## 5. Encadenar filter() y reduce()

También podemos combinar `filter()` y `reduce()`.

Imaginemos que queremos calcular el importe total de los productos que cuestan más de 20 euros.

```javascript
const productos = [
    { nombre: "Teclado", precio: 25 },
    { nombre: "Ratón", precio: 15 },
    { nombre: "Monitor", precio: 180 },
    { nombre: "Alfombrilla", precio: 10 }
];
```

Solución:

```javascript
const total = productos
    .filter(producto => producto.precio > 20)
    .reduce((acumulador, producto) => {
        return acumulador + producto.precio;
    }, 0);

console.log(total);
```

Resultado:

```text
205
```

¿Qué hemos hecho?

1. `filter()` selecciona los productos cuyo precio supera los 20 euros.
2. `reduce()` suma sus precios.
3. El resultado final es un único número.

## 6. Encadenar map() y reduce()

Podemos transformar primero los elementos y después realizar una operación de acumulación.

Ejemplo: calcular el total de una compra.

```javascript
const productos = [
    { nombre: "Teclado", precio: 25 },
    { nombre: "Ratón", precio: 15 },
    { nombre: "Monitor", precio: 180 }
];

const total = productos
    .map(producto => producto.precio)
    .reduce((acumulador, precio) => acumulador + precio, 0);

console.log(total);
```

Resultado:

```text
220
```

Primero obtenemos un array de precios:

```text
[25, 15, 180]
```

Después sumamos todos los valores.

**Observación:** en este ejemplo podríamos utilizar directamente `reduce()` sobre los objetos. El encadenamiento permite separar las operaciones cuando mejora la claridad del código, pero no siempre es necesario utilizar más métodos.

## 7. Encadenamiento con find()

También podemos utilizar `find()` después de un filtrado o de una transformación.

Ejemplo:

```javascript
const productos = [
    { nombre: "Teclado", precio: 25 },
    { nombre: "Ratón", precio: 15 },
    { nombre: "Monitor", precio: 180 },
    { nombre: "Portátil", precio: 900 }
];

const producto = productos
    .filter(producto => producto.precio > 100)
    .find(producto => producto.nombre === "Monitor");

console.log(producto);
```

Resultado:

```text
{ nombre: "Monitor", precio: 180 }
```

Primero filtramos los productos de más de 100 euros y después buscamos el monitor.

Recuerda que `find()` devuelve un elemento, no un array.

Por eso no podemos seguir utilizando directamente métodos de arrays sobre el resultado, salvo que el elemento encontrado sea a su vez un array.

## 8. Ejemplo completo: gestión de una tienda

Vamos a trabajar con un ejemplo más completo.

Tenemos una tienda que almacena información de sus productos:

```javascript
const productos = [
    { nombre: "Teclado", precio: 25, stock: 10 },
    { nombre: "Ratón", precio: 15, stock: 0 },
    { nombre: "Monitor", precio: 180, stock: 5 },
    { nombre: "Portátil", precio: 900, stock: 2 },
    { nombre: "Alfombrilla", precio: 10, stock: 20 }
];
```

### Objetivo 1. Obtener los nombres de los productos disponibles

```javascript
const disponibles = productos
    .filter(producto => producto.stock > 0)
    .map(producto => producto.nombre);

console.log(disponibles);
```

Resultado:

```text
["Teclado", "Monitor", "Portátil", "Alfombrilla"]
```

### Objetivo 2. Calcular el valor total del inventario

El valor del inventario se calcula multiplicando el precio por las unidades disponibles.

```javascript
const valorInventario = productos
    .map(producto => producto.precio * producto.stock)
    .reduce((total, valor) => total + valor, 0);

console.log(valorInventario);
```

Resultado:

```text
2855
```

### Objetivo 3. Obtener los productos caros disponibles

Queremos seleccionar los productos que:

- Cuesten más de 100 euros.
- Tengan unidades disponibles.

```javascript
const productosCaros = productos
    .filter(producto => producto.precio > 100)
    .filter(producto => producto.stock > 0);

console.log(productosCaros);
```

Resultado: el monitor y el portátil.

Podemos agrupar ambas condiciones en un único `filter()`:

```javascript
const productosCaros = productos.filter(producto =>
    producto.precio > 100 && producto.stock > 0
);
```

Ambas soluciones son válidas. Debemos elegir la que resulte más clara.

## 9. Buenas prácticas

Cuando utilizamos encadenamiento de métodos debemos tener en cuenta:

**1. Mantener un orden lógico.**

Primero seleccionamos los datos necesarios y después realizamos las transformaciones.

**2. Utilizar nombres descriptivos.**

Es preferible utilizar nombres como `productosDisponibles` o `totalCompra` en lugar de nombres genéricos.

**3. Evitar encadenamientos excesivamente largos.**

Si una operación es demasiado compleja, podemos dividirla en varias partes.

**4. Recordar qué devuelve cada método.**

No todos los métodos devuelven un array.

Por ejemplo:

- `map()` devuelve un array.
- `filter()` devuelve un array.
- `find()` devuelve un elemento o `undefined`.
- `reduce()` devuelve el resultado acumulado.
- `some()` y `every()` devuelven un booleano.

**5. No modificar innecesariamente el array original.**

Los métodos estudiados no modifican directamente el array original. Sin embargo, debemos tener cuidado si las callbacks modifican objetos que contiene ese array.

---

# 10. Ejercicios prácticos

## Ejercicio 1. Filtrar y transformar números

Disponemos del siguiente array:

```javascript
const numeros = [3, 8, 12, 5, 20, 7, 15, 2];
```

Realiza una operación encadenada que:

1. Seleccione los números mayores o iguales a 8.
2. Multiplique los seleccionados por 2.
3. Muestre el resultado.

No crees arrays intermedios.

## Ejercicio 2. Gestión de estudiantes

Disponemos de los siguientes datos:

```javascript
const estudiantes = [
    { nombre: "Ana", nota: 8 },
    { nombre: "Carlos", nota: 4 },
    { nombre: "Laura", nota: 9 },
    { nombre: "Pedro", nota: 3 },
    { nombre: "Marta", nota: 7 },
    { nombre: "Javier", nota: 5 }
];
```

Realiza las siguientes operaciones:

1. Obtén los nombres de los estudiantes aprobados.
2. Obtén las notas de los estudiantes con una nota superior a 7.
3. Calcula la suma de las notas de los aprobados.
4. Calcula la media de las notas de los aprobados.

Utiliza encadenamiento siempre que tenga sentido.

## Ejercicio 3. Tienda de informática

Disponemos de este array:

```javascript
const productos = [
    { nombre: "Teclado", precio: 25, stock: 10 },
    { nombre: "Ratón", precio: 15, stock: 0 },
    { nombre: "Monitor", precio: 180, stock: 5 },
    { nombre: "Portátil", precio: 900, stock: 2 },
    { nombre: "Alfombrilla", precio: 10, stock: 20 },
    { nombre: "Webcam", precio: 65, stock: 0 }
];
```

Realiza las siguientes operaciones:

1. Obtén los nombres de los productos que tienen stock.
2. Obtén los nombres de los productos cuyo precio supera los 50 euros.
3. Calcula el valor total del inventario.
4. Obtén los productos disponibles cuyo precio supera los 50 euros.
5. Comprueba si existe algún producto sin stock utilizando `some()`.

## Ejercicio 4. Gestión de pedidos

Disponemos de la siguiente información:

```javascript
const pedidos = [
    { cliente: "Ana", importe: 120, estado: "pagado" },
    { cliente: "Carlos", importe: 80, estado: "pendiente" },
    { cliente: "Laura", importe: 250, estado: "pagado" },
    { cliente: "Pedro", importe: 60, estado: "cancelado" },
    { cliente: "Marta", importe: 180, estado: "pagado" }
];
```

Realiza un programa que:

1. Seleccione los pedidos pagados.
2. Obtenga los nombres de los clientes que han realizado esos pedidos.
3. Calcule el importe total de los pedidos pagados.
4. Compruebe si existe algún pedido superior a 200 euros.

## Ejercicio 5. Reto final: análisis de ventas

Disponemos de los siguientes datos:

```javascript
const ventas = [
    { vendedor: "Ana", producto: "Teclado", unidades: 5, precio: 25 },
    { vendedor: "Carlos", producto: "Ratón", unidades: 10, precio: 15 },
    { vendedor: "Laura", producto: "Monitor", unidades: 3, precio: 180 },
    { vendedor: "Pedro", producto: "Portátil", unidades: 2, precio: 900 },
    { vendedor: "Marta", producto: "Webcam", unidades: 8, precio: 65 }
];
```

Desarrolla un programa que:

1. Calcule el importe de cada venta utilizando `map()`.
2. Obtenga solamente las ventas cuyo importe supere los 200 euros.
3. Obtenga los nombres de los vendedores que han conseguido esas ventas.
4. Calcule el importe total de todas las ventas.
5. Compruebe si alguna venta supera los 1.000 euros.
6. Compruebe si todas las ventas tienen al menos una unidad.

Intenta resolverlo utilizando encadenamiento de métodos.

---

# 11. Resumen de la sesión

El encadenamiento permite combinar varios métodos funcionales sobre un mismo array.

Debemos recordar:

- Los métodos se ejecutan de izquierda a derecha.
- El resultado de un método puede convertirse en la entrada del siguiente.
- `filter()` y `map()` suelen utilizarse juntos.
- `reduce()` permite obtener resultados acumulados.
- `find()` devuelve un elemento, no un array.
- Debemos conocer qué devuelve cada método antes de encadenarlo.
- El orden de las operaciones puede modificar el resultado final.

El encadenamiento permite escribir programas más expresivos y facilita el tratamiento de colecciones de datos.

# 12. Autoevaluación

1. ¿Qué significa encadenar métodos?
2. ¿En qué orden se ejecutan los métodos encadenados?
3. ¿Qué devuelve `filter()`?
4. ¿Por qué podemos utilizar `map()` después de `filter()`?
5. ¿Podemos utilizar directamente `map()` después de `find()`? Justifica la respuesta.
6. ¿Qué diferencia existe entre encadenar dos métodos `filter()` y utilizar uno con dos condiciones?
7. ¿Qué debemos comprobar antes de encadenar dos métodos?
8. ¿Qué ventajas ofrece el encadenamiento frente a crear numerosos arrays intermedios?

