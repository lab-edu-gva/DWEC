---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S15
nombre: Módulos JavaScript:- export e import
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S15. Módulos JavaScript: ES Modules

## 1. Introducción a los módulos

Cuando desarrollamos aplicaciones pequeñas, podemos escribir todo el código JavaScript dentro de un único archivo.

Por ejemplo:

```javascript
// app.js

function sumar(a, b) {
    return a + b;
}

function restar(a, b) {
    return a - b;
}

function multiplicar(a, b) {
    return a * b;
}

console.log(sumar(10, 5));
console.log(restar(10, 5));
console.log(multiplicar(10, 5));
```

Este planteamiento puede funcionar en programas pequeños, pero cuando una aplicación crece aparecen algunos problemas:

- Los archivos contienen demasiado código.
- Es complicado localizar determinadas funciones.
- Resulta más difícil mantener el programa.
- Se dificulta la reutilización del código.
- Diferentes partes de la aplicación pueden depender unas de otras.

Para solucionar estos problemas podemos dividir nuestro programa en diferentes archivos.

JavaScript permite hacerlo mediante los **módulos ES (ECMAScript Modules)**.

Un módulo es un archivo JavaScript que permite organizar código y compartir determinadas funciones, clases o variables con otros archivos.

## 2. ¿Cómo funcionan los módulos?

Los módulos se basan principalmente en dos instrucciones:

- `export`: permite hacer público un elemento de un módulo.
- `import`: permite utilizar un elemento exportado desde otro módulo.

Imaginemos que tenemos dos archivos:

```text
proyecto/
│
├── operaciones.js
└── app.js
```

El archivo `operaciones.js` contendrá las funciones matemáticas.

El archivo `app.js` utilizará esas funciones.

De esta manera, separamos la definición de las operaciones de su utilización.

## 3. Exportación de elementos

La instrucción `export` permite que otros archivos puedan utilizar determinados elementos de un módulo.

Existen dos formas principales de exportación:

1. Exportación con nombre.
2. Exportación por defecto.

### 3.1. Exportación con nombre

Podemos exportar una función utilizando la palabra `export` delante de su declaración.

Archivo `operaciones.js`:

```javascript
export function sumar(a, b) {
    return a + b;
}

export function restar(a, b) {
    return a - b;
}
```

También podemos exportar varios elementos al final del archivo:

```javascript
function sumar(a, b) {
    return a + b;
}

function restar(a, b) {
    return a - b;
}

export { sumar, restar };
```

Ambas formas son correctas.

Podemos exportar:

- Funciones.
- Clases.
- Variables.
- Constantes.

Ejemplo:

```javascript
export const IVA = 0.21;

export class Producto {
    constructor(nombre, precio) {
        this.nombre = nombre;
        this.precio = precio;
    }
}
```

## 4. Importación de elementos

Una vez que hemos exportado elementos, podemos utilizarlos desde otro archivo mediante `import`.

Archivo `app.js`:

```javascript
import { sumar, restar } from "./operaciones.js";

console.log(sumar(10, 5));
console.log(restar(10, 5));
```

Resultado:

```text
15
5
```

Analicemos la instrucción:

```javascript
import { sumar, restar } from "./operaciones.js";
```

- `import`: indica que queremos importar elementos.
- `{ sumar, restar }`: indica qué elementos queremos utilizar.
- `from`: señala el origen de esos elementos.
- `"./operaciones.js"`: identifica el archivo desde el que importamos.

Las llaves son importantes cuando trabajamos con exportaciones con nombre.

### 4.1. Importar todos los elementos

También podemos importar todos los elementos exportados con nombre utilizando `*`.

```javascript
import * as operaciones from "./operaciones.js";

console.log(operaciones.sumar(10, 5));
console.log(operaciones.restar(10, 5));
```

En este caso, `operaciones` funciona como un objeto que agrupa los elementos importados.

## 5. Exportación por defecto

JavaScript permite definir una exportación principal mediante `export default`.

Un módulo solamente puede tener una exportación por defecto.

Archivo `saludo.js`:

```javascript
export default function saludar(nombre) {
    return `Hola, ${nombre}`;
}
```

Para importar una exportación por defecto no necesitamos utilizar llaves:

Archivo `app.js`:

```javascript
import saludar from "./saludo.js";

console.log(saludar("Ana"));
```

Resultado:

```text
Hola, Ana
```

Podemos elegir otro nombre al importar:

```javascript
import mensaje from "./saludo.js";

console.log(mensaje("Carlos"));
```

Esto es posible porque la exportación por defecto no obliga a utilizar el mismo nombre que tiene la función original.

### 5.1. Diferencias entre exportación con nombre y por defecto

| Característica | Exportación con nombre | Exportación por defecto |
|---|---|---|
| Instrucción | `export` | `export default` |
| Cantidad | Varias por módulo | Una por módulo |
| Importación | Utiliza llaves | No utiliza llaves |
| Nombre al importar | Debe coincidir, salvo alias | Puede cambiar |

## 6. Importar y exportar clases

Los módulos también permiten compartir clases entre diferentes archivos.

Imaginemos que tenemos una clase `Producto`.

Archivo `Producto.js`:

```javascript
export class Producto {

    constructor(nombre, precio) {
        this.nombre = nombre;
        this.precio = precio;
    }

    mostrarInformacion() {
        console.log(`${this.nombre}: ${this.precio} €`);
    }
}
```

Ahora podemos utilizarla desde otro archivo.

Archivo `app.js`:

```javascript
import { Producto } from "./Producto.js";

const producto1 = new Producto("Teclado", 25);
const producto2 = new Producto("Monitor", 180);

producto1.mostrarInformacion();
producto2.mostrarInformacion();
```

Resultado:

```text
Teclado: 25 €
Monitor: 180 €
```

Esto permite separar las clases de la lógica principal de nuestra aplicación.

## 7. Organización de un proyecto mediante módulos

Vamos a imaginar una pequeña aplicación de gestión de productos.

Podemos organizarla de la siguiente manera:

```text
tienda/
│
├── index.html
│
├── js/
│   ├── app.js
│   ├── Producto.js
│   └── operaciones.js
```

Cada archivo tendrá una responsabilidad concreta.

**Producto.js**

Contendrá la clase que representa los productos.

```javascript
export class Producto {

    constructor(nombre, precio) {
        this.nombre = nombre;
        this.precio = precio;
    }

    mostrarInformacion() {
        console.log(`${this.nombre}: ${this.precio} €`);
    }
}
```

**operaciones.js**

Contendrá funciones relacionadas con los cálculos.

```javascript
export function calcularIVA(precio) {
    return precio * 0.21;
}

export function calcularPrecioFinal(precio) {
    return precio + calcularIVA(precio);
}
```

**app.js**

Será el archivo principal de la aplicación.

```javascript
import { Producto } from "./Producto.js";

import {
    calcularIVA,
    calcularPrecioFinal
} from "./operaciones.js";

const producto = new Producto("Teclado", 25);

producto.mostrarInformacion();

console.log("IVA:", calcularIVA(producto.precio));
console.log("Precio final:", calcularPrecioFinal(producto.precio));
```

**index.html**

Para utilizar los módulos desde una página web debemos indicar que el archivo JavaScript es un módulo.

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tienda de informática</title>
</head>
<body>

    <h1>Gestión de productos</h1>

    <script type="module" src="./js/app.js"></script>

</body>
</html>
```

La diferencia fundamental es:

```html
<script type="module" src="./js/app.js"></script>
```

El atributo `type="module"` indica al navegador que debe interpretar el archivo como un módulo JavaScript.

## 8. Características importantes de los módulos

Los módulos ES tienen algunas características que debemos conocer.

### 8.1. Cada módulo tiene su propio ámbito

Las variables y funciones que declaramos dentro de un módulo no están disponibles automáticamente en otros archivos.

Para compartirlas debemos exportarlas.

Por ejemplo:

```javascript
const mensaje = "Hola";

export function mostrarMensaje() {
    console.log(mensaje);
}
```

Otro archivo no podrá acceder directamente a la variable `mensaje` si no está exportada.

### 8.2. Los módulos se ejecutan en modo estricto

Los módulos JavaScript funcionan automáticamente en modo estricto (*strict mode*).

Esto ayuda a detectar determinados errores y evita algunos comportamientos poco seguros del lenguaje.

No necesitamos escribir:

```javascript
"use strict";
```

porque ya se aplica automáticamente.

### 8.3. Las importaciones son estáticas

Las instrucciones normales `import` se escriben en el nivel superior del módulo, no dentro de una función o de un bloque condicional.

Ejemplo correcto:

```javascript
import { sumar } from "./operaciones.js";

function calcular() {
    console.log(sumar(5, 3));
}
```

Existe también `import()` dinámico, que permite cargar módulos bajo determinadas condiciones, pero no es el objetivo de esta sesión.

### 8.4. Los módulos se cargan de forma diferida

Los scripts con `type="module"` se comportan de forma diferida por defecto en documentos HTML.

Esto significa que el navegador procesa el módulo sin bloquear inmediatamente el análisis del HTML y lo ejecuta cuando el documento ha sido analizado.

---

# 9. Errores habituales

Cuando comenzamos a trabajar con módulos, es frecuente cometer algunos errores.

### Error 1. Olvidar exportar una función

Archivo `operaciones.js`:

```javascript
function sumar(a, b) {
    return a + b;
}
```

Archivo `app.js`:

```javascript
import { sumar } from "./operaciones.js";
```

Esto produce un error porque `sumar` no ha sido exportada.

### Error 2. Olvidar las llaves

Si utilizamos una exportación con nombre:

```javascript
export function sumar(a, b) {
    return a + b;
}
```

Debemos importarla así:

```javascript
import { sumar } from "./operaciones.js";
```

No así:

```javascript
import sumar from "./operaciones.js";
```

### Error 3. Ruta incorrecta

Si el archivo está dentro de una carpeta llamada `js`, debemos indicar correctamente su ubicación.

```javascript
import { sumar } from "./js/operaciones.js";
```

### Error 4. Olvidar type="module"

Si queremos utilizar módulos desde HTML, debemos utilizar:

```html
<script type="module" src="app.js"></script>
```

### Error 5. Abrir el HTML directamente desde el sistema de archivos

Los módulos ES utilizan mecanismos de carga que requieren un origen adecuado.

Por eso, durante el desarrollo debemos utilizar un servidor web local, como la extensión Live Server de Visual Studio Code o un servidor HTTP equivalente.

---

# 10. Ejercicios prácticos

## Ejercicio 1. Separar operaciones matemáticas

Crea dos archivos:

- `operaciones.js`
- `app.js`

En `operaciones.js` crea y exporta las siguientes funciones:

- `sumar(a, b)`.
- `restar(a, b)`.
- `multiplicar(a, b)`.
- `dividir(a, b)`.

En `app.js` importa las cuatro funciones y realiza diferentes operaciones matemáticas.

Comprueba que todas funcionan correctamente.

## Ejercicio 2. Exportar constantes

Crea un archivo `configuracion.js`.

Declara y exporta las siguientes constantes:

```javascript
export const IVA = 0.21;
export const DESCUENTO = 0.10;
export const MONEDA = "EUR";
```

Desde `app.js` importa las constantes y calcula el precio final de un producto de 100 euros aplicando un descuento del 10 % y después el IVA.

## Ejercicio 3. Exportación por defecto

Crea un archivo `saludo.js`.

Define una función que reciba un nombre y devuelva un mensaje de bienvenida.

Expórtala utilizando `export default`.

Desde `app.js` importa la función con el nombre que quieras y muestra tres mensajes diferentes.

## Ejercicio 4. Compartir una clase

Crea un archivo `Alumno.js` que contenga una clase `Alumno`.

La clase tendrá:

- Propiedad `nombre`.
- Propiedad `curso`.
- Propiedad `nota`.
- Método `mostrarDatos()`.
- Método `estaAprobado()` que devuelva `true` si la nota es igual o superior a 5.

Exporta la clase.

Desde `app.js` importa la clase, crea tres alumnos y muestra sus datos y si están aprobados.

## Ejercicio 5. Reto final: aplicación modular de una tienda

Desarrolla una pequeña aplicación dividida en varios archivos.

Estructura obligatoria:

```text
tienda/
│
├── index.html
│
└── js/
    ├── app.js
    ├── Producto.js
    └── operaciones.js
```

**Producto.js**

Crea y exporta una clase `Producto` con:

- `nombre`.
- `precio`.
- `stock`.
- Método `mostrarInformacion()`.

**operaciones.js**

Crea y exporta las siguientes funciones:

- `calcularIVA(precio)`.
- `calcularPrecioFinal(precio)`.
- `calcularValorInventario(productos)`.

La última función debe calcular el valor total del inventario utilizando el precio y el stock de cada producto.

**app.js**

1. Importa la clase `Producto`.
2. Importa las funciones de `operaciones.js`.
3. Crea al menos cuatro productos.
4. Muestra la información de cada producto.
5. Calcula el IVA de uno de ellos.
6. Calcula su precio final.
7. Calcula el valor total del inventario.

**index.html**

Crea una página HTML que cargue `app.js` utilizando `type="module"`.

Comprueba que la aplicación funciona desde un servidor web local.

---

# 11. Resumen de la sesión

Los módulos permiten dividir una aplicación JavaScript en diferentes archivos y organizar mejor el código.

Debemos recordar:

- `export` permite compartir elementos de un módulo.
- `import` permite utilizar elementos exportados.
- Las exportaciones con nombre se importan utilizando llaves.
- `export default` permite definir una exportación principal.
- Podemos exportar funciones, variables y clases.
- Para utilizar módulos desde HTML necesitamos `type="module"`.
- Las rutas de importación deben ser correctas.
- Los módulos tienen su propio ámbito.

# 12. Autoevaluación

1. ¿Qué es un módulo JavaScript?
2. ¿Para qué sirve la instrucción `export`?
3. ¿Para qué sirve `import`?
4. ¿Qué diferencia existe entre una exportación con nombre y una exportación por defecto?
5. ¿Cuántas exportaciones por defecto puede tener un módulo?
6. ¿Qué atributo debemos utilizar en la etiqueta `script` para cargar un módulo?
7. ¿Podemos importar directamente una función que no ha sido exportada?
8. ¿Qué ventajas ofrece dividir una aplicación en diferentes módulos?

