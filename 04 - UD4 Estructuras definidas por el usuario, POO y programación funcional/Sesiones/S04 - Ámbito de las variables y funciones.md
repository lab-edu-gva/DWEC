---

unidad: UD4  
titulo: Estructuras definidas por el usuario, POO y programación funcional  
sesion: S04  
nombre: Ámbito de las variables y funciones  
duracion: 55 minutos  
tipo: material-alumnado  
estado: preparado  
criterios_evaluacion:

- "b) Se han creado y utilizado funciones definidas por el usuario."
    

---

# S04 - Ámbito de las variables y funciones

## 1. Introducción

En las sesiones anteriores hemos aprendido a crear funciones, utilizar parámetros y devolver resultados mediante `return`.

Sin embargo, cuando empezamos a trabajar con programas más grandes, aparece una cuestión importante:

**¿Desde qué partes de un programa podemos acceder a una variable?**

No todas las variables están disponibles en cualquier lugar del código.

JavaScript utiliza el concepto de **ámbito (scope)** para determinar dónde podemos acceder a las variables y funciones.

Comprender el ámbito es fundamental para evitar errores y organizar correctamente nuestros programas.

## 2. ¿Qué es el ámbito de una variable?

El ámbito de una variable es la zona del programa desde la que podemos acceder a ella.

Por ejemplo:

```
let nombre = "Carlos";

function saludar() {
    console.log(nombre);
}

saludar();
```

Resultado:

```
Carlos
```

La variable `nombre` está declarada fuera de la función. Por tanto, la función puede acceder a ella.

Sin embargo, si declaramos una variable dentro de una función, su acceso será diferente.

```
function saludar() {
    let nombre = "Carlos";

    console.log(nombre);
}

saludar();

console.log(nombre);
```

La última instrucción produce un error porque `nombre` solamente existe dentro de la función.

Esto ocurre porque la variable tiene un ámbito local.

## 3. Variables globales

Una variable global es aquella que se declara fuera de funciones y otros bloques de código.

Puede utilizarse desde diferentes partes del programa dentro de su ámbito.

Ejemplo:

```
let empresa = "TechSolutions";

function mostrarEmpresa() {
    console.log(empresa);
}

function cambiarEmpresa() {
    empresa = "Informática Global";
}

mostrarEmpresa();

cambiarEmpresa();

mostrarEmpresa();
```

Resultado:

```
TechSolutions
Informática Global
```

Ambas funciones pueden acceder a la variable `empresa`.

Además, la segunda función modifica su valor.

### Características de las variables globales

- Se declaran fuera de las funciones.
    
- Pueden utilizarse desde diferentes funciones.
    
- Su valor puede modificarse desde distintos lugares.
    
- Si se utilizan excesivamente, pueden dificultar el mantenimiento del programa.
    

Por este motivo, es recomendable limitar su uso cuando no sean necesarias.

## 4. Variables locales

Una variable local es aquella que se declara dentro de una función.

Solamente puede utilizarse desde el ámbito en el que ha sido declarada y los ámbitos internos que correspondan.

Ejemplo:

```
function calcularPrecio() {

    let precio = 100;
    let iva = 21;

    let total = precio + (precio * iva / 100);

    console.log(total);
}

calcularPrecio();
```

Resultado:

```
121
```

Las variables `precio`, `iva` y `total` son locales.

No podemos acceder directamente a ellas desde fuera de la función.

```
function calcularPrecio() {
    let precio = 100;
}

calcularPrecio();

console.log(precio);
```

Este código produce un error porque `precio` no existe en el ámbito global.

### Ventajas de las variables locales

- Evitan interferencias con otras partes del programa.
    
- Facilitan la reutilización de funciones.
    
- Reducen los efectos secundarios.
    
- Hacen que el código sea más fácil de mantener.
    

## 5. El ámbito de bloque: let y const

JavaScript también dispone del ámbito de bloque.

Un bloque es una sección de código delimitada por llaves `{}`.

Las variables declaradas mediante `let` y `const` tienen ámbito de bloque.

Ejemplo:

```
if (true) {

    let mensaje = "Hola";
    const numero = 10;

    console.log(mensaje);
    console.log(numero);
}
```

Resultado:

```
Hola
10
```

Sin embargo, si intentamos acceder a esas variables fuera del bloque:

```
if (true) {

    let mensaje = "Hola";
    const numero = 10;
}

console.log(mensaje);
console.log(numero);
```

Se producirán errores porque ambas variables solamente existen dentro del bloque `if`.

### Diferencia entre var, let y const

JavaScript permite declarar variables utilizando tres palabras reservadas:

|Declaración|Ámbito|¿Permite reasignación?|
|---|---|---|
|`var`|Función o global|Sí|
|`let`|Bloque|Sí|
|`const`|Bloque|No|

Ejemplo:

```
if (true) {

    var a = 10;
    let b = 20;
    const c = 30;
}

console.log(a); // 10
console.log(b); // Error
console.log(c); // Error
```

La variable `a` puede utilizarse fuera del bloque porque `var` no tiene ámbito de bloque.

En cambio, `let` y `const` sí lo tienen.

**Recomendación:** en JavaScript moderno es preferible utilizar `const` cuando no necesitamos reasignar una variable y `let` cuando necesitamos modificarla. Evitaremos `var` en el código habitual.

## 6. Ámbito dentro de funciones

Una función puede tener sus propias variables y también puede acceder a variables declaradas en ámbitos externos.

Ejemplo:

```
let descuento = 10;

function calcularPrecio(precio) {

    let precioFinal = precio - (precio * descuento / 100);

    return precioFinal;
}

console.log(calcularPrecio(100));
```

Resultado:

```
90
```

En este ejemplo:

- `descuento` es una variable global.
    
- `precio` es un parámetro de la función.
    
- `precioFinal` es una variable local.
    

La función puede utilizar `descuento` porque está declarada en un ámbito exterior.

## 7. El ámbito léxico y las funciones anidadas

Una función puede declararse dentro de otra función.

A esto lo llamamos función anidada.

Ejemplo:

```
function principal() {

    let nombre = "Laura";

    function mostrarNombre() {
        console.log(nombre);
    }

    mostrarNombre();
}

principal();
```

Resultado:

```
Laura
```

La función `mostrarNombre()` puede acceder a la variable `nombre` porque está declarada en el ámbito de la función exterior.

Esto se conoce como **ámbito léxico**.

El ámbito léxico significa que el acceso a las variables depende del lugar donde se ha escrito y declarado el código, no del lugar desde el que se ejecuta.

## 8. ¿Qué es una función anidada?

Una función anidada es una función declarada dentro de otra función.

Ejemplo:

```
function calcularFactura(precio, cantidad) {

    function calcularSubtotal() {
        return precio * cantidad;
    }

    let subtotal = calcularSubtotal();

    return subtotal;
}

console.log(calcularFactura(20, 3));
```

Resultado:

```
60
```

La función `calcularSubtotal()` solamente está disponible dentro de `calcularFactura()`.

Esto permite dividir operaciones complejas en tareas más pequeñas.

## 9. Las funciones también tienen ámbito

Las declaraciones de funciones también están sujetas a reglas de ámbito.

Ejemplo:

```
function principal() {

    function mostrarMensaje() {
        console.log("Mensaje interno");
    }

    mostrarMensaje();
}

principal();
```

La función `mostrarMensaje()` está declarada dentro de `principal()`.

Por tanto, no podemos llamarla directamente desde fuera:

```
function principal() {

    function mostrarMensaje() {
        console.log("Mensaje interno");
    }
}

principal();

mostrarMensaje();
```

La última llamada producirá un error porque la función no está disponible en el ámbito global.

## 10. Ejemplo práctico completo

Vamos a crear un programa para gestionar los precios de una tienda.

```
const nombreTienda = "Informática Express";

let descuentoGeneral = 10;

function calcularPrecioFinal(precio) {

    let descuento = precio * descuentoGeneral / 100;

    let precioFinal = precio - descuento;

    return precioFinal;
}

function mostrarProducto(nombre, precio) {

    let resultado = calcularPrecioFinal(precio);

    console.log("Tienda: " + nombreTienda);
    console.log("Producto: " + nombre);
    console.log("Precio original: " + precio);
    console.log("Precio final: " + resultado);
}

mostrarProducto("Teclado", 50);

mostrarProducto("Ratón", 25);
```

Resultado:

```
Tienda: Informática Express
Producto: Teclado
Precio original: 50
Precio final: 45

Tienda: Informática Express
Producto: Ratón
Precio original: 25
Precio final: 22.5
```

Observa cómo se combinan diferentes ámbitos:

- `nombreTienda` es una constante global.
    
- `descuentoGeneral` es una variable global.
    
- `precio` es un parámetro.
    
- `descuento` y `precioFinal` son variables locales.
    
- `resultado` es una variable local de `mostrarProducto()`.
    

Cada función utiliza las variables que necesita sin tener que compartir todas sus variables internas.

## 11. Ejercicios prácticos

### Ejercicio 1. Identificar ámbitos

Observa el siguiente código:

```
let nombre = "Ana";

function mostrarDatos() {

    let edad = 25;

    console.log(nombre);
    console.log(edad);
}

mostrarDatos();
```

Responde:

1. ¿Qué variable tiene ámbito global?
    
2. ¿Qué variable tiene ámbito local?
    
3. ¿Puede la función acceder a `nombre`?
    
4. ¿Podemos acceder a `edad` desde fuera de la función?
    
5. ¿Qué ocurriría si intentamos mostrar `edad` después de ejecutar la función?
    

### Ejercicio 2. Detectar errores

Analiza el siguiente código:

```
function calcular() {

    let numero1 = 10;
    let numero2 = 20;

    return numero1 + numero2;
}

calcular();

console.log(numero1);
```

Responde:

1. ¿Por qué se produce un error?
    
2. ¿Dónde están declaradas las variables?
    
3. ¿Cómo podríamos modificar el programa para mostrar correctamente el resultado?
    

### Ejercicio 3. Ámbito de bloque

Analiza el siguiente código:

```
if (true) {

    var numero1 = 10;
    let numero2 = 20;
    const numero3 = 30;
}

console.log(numero1);
console.log(numero2);
console.log(numero3);
```

Indica:

1. ¿Qué valor muestra la primera instrucción?
    
2. ¿Qué ocurre con la segunda?
    
3. ¿Qué ocurre con la tercera?
    
4. ¿Por qué existen estas diferencias?
    

### Ejercicio 4. Crear una función anidada

Crea una función llamada `calcularCompra()` que:

1. Reciba el precio y la cantidad de productos.
    
2. Declare una función interna llamada `calcularSubtotal()`.
    
3. Calcule el importe de la compra.
    
4. Devuelva el resultado desde la función principal.
    

Comprueba su funcionamiento con tres productos diferentes.

### Ejercicio 5. Sistema de descuentos

Desarrolla un programa que utilice:

- Una constante global llamada `IVA` con valor 21.
    
- Una variable global llamada `descuentoGeneral` con valor