---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S09
nombre: Clases en JavaScript ES6 constructores, propiedades y métodos
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S09 - Clases en JavaScript ES6: constructores, propiedades y métodos

## 1. Introducción a la programación orientada a objetos

La programación orientada a objetos (POO) es un paradigma de programación que organiza el código mediante objetos.

Un objeto permite agrupar:

- **Propiedades:** almacenan información o características.
- **Métodos:** son funciones asociadas al objeto que permiten realizar operaciones.

Por ejemplo, en una aplicación de gestión de vehículos podemos representar cada vehículo mediante un objeto que contenga:

- Marca.
- Modelo.
- Color.
- Velocidad.

También podemos definir operaciones como:

- Arrancar.
- Acelerar.
- Frenar.

De esta manera, los datos y las operaciones relacionadas quedan agrupados.

## 2. ¿Qué es una clase?

Una clase es una estructura que define cómo serán los objetos que creemos a partir de ella.

Podemos entenderla como una plantilla o modelo.

Por ejemplo, podemos crear una clase `Coche` que establezca qué propiedades y métodos tendrán los coches de nuestra aplicación.

A partir de esa clase podemos crear diferentes objetos:

- Un Seat Ibiza.
- Un Toyota Corolla.
- Un Renault Clio.

Todos compartirán una estructura común, pero podrán tener valores diferentes.

## 3. Declaración de una clase en JavaScript

En JavaScript ES6 podemos declarar clases utilizando la palabra reservada `class`.

Ejemplo:

```javascript
class Coche {

}
```

La clase se ha declarado, pero todavía no contiene propiedades ni métodos.

Por convención, los nombres de las clases comienzan con letra mayúscula.

## 4. El constructor

El constructor es un método especial que se ejecuta automáticamente cuando creamos una instancia de una clase.

Se declara utilizando la palabra reservada `constructor`.

Su función principal es inicializar las propiedades del objeto.

Ejemplo:

```javascript
class Coche {
    constructor(marca, modelo, color) {
        this.marca = marca;
        this.modelo = modelo;
        this.color = color;
    }
}
```

En este ejemplo:

- `constructor` define el método constructor.
- `marca`, `modelo` y `color` son parámetros.
- `this` hace referencia a la instancia actual.
- `this.marca = marca` asigna el valor recibido a la propiedad del objeto.

### 4.1. ¿Qué significa this?

La palabra reservada `this` hace referencia al objeto asociado al contexto de ejecución actual.

Dentro del constructor, permite acceder a las propiedades de la instancia que se está creando.

Por ejemplo:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }
}
```

Cuando creamos una persona, `this.nombre` y `this.edad` representan las propiedades de esa instancia concreta.

## 5. Crear objetos a partir de una clase

Para crear un objeto a partir de una clase utilizamos la palabra reservada `new`.

Ejemplo:

```javascript
class Coche {
    constructor(marca, modelo, color) {
        this.marca = marca;
        this.modelo = modelo;
        this.color = color;
    }
}

let coche1 = new Coche("Seat", "Ibiza", "Rojo");
let coche2 = new Coche("Toyota", "Corolla", "Blanco");
```

Hemos creado dos instancias diferentes de la misma clase.

Cada instancia tiene sus propios valores.

Podemos comprobarlo:

```javascript
console.log(coche1.marca);
console.log(coche2.marca);
```

Resultado:

```text
Seat
Toyota
```

### 5.1. ¿Qué es una instancia?

Una instancia es un objeto creado a partir de una clase.

La clase define su estructura y cada instancia representa un objeto concreto.

Por ejemplo:

```javascript
let persona1 = new Persona("Ana", 25);
let persona2 = new Persona("Carlos", 30);
```

Ambos objetos pertenecen a la misma clase, pero contienen información diferente.

## 6. Propiedades de una clase

Las propiedades representan los datos o características de los objetos.

En los ejemplos anteriores hemos inicializado las propiedades dentro del constructor.

Ejemplo:

```javascript
class Producto {
    constructor(nombre, precio, stock) {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }
}

let producto1 = new Producto("Teclado", 25, 10);
```

Podemos consultar sus propiedades:

```javascript
console.log(producto1.nombre);
console.log(producto1.precio);
console.log(producto1.stock);
```

También podemos modificar sus valores:

```javascript
producto1.precio = 30;

console.log(producto1.precio);
```

Resultado:

```text
30
```

En JavaScript las propiedades de instancia pueden añadirse y modificarse dinámicamente.

## 7. Métodos de una clase

Los métodos son funciones que pertenecen a una clase y permiten realizar operaciones relacionadas con sus objetos.

Se declaran directamente dentro de la clase.

Ejemplo:

```javascript
class Coche {
    constructor(marca, modelo) {
        this.marca = marca;
        this.modelo = modelo;
        this.velocidad = 0;
    }

    acelerar() {
        this.velocidad += 10;
    }

    frenar() {
        this.velocidad -= 10;
    }

    mostrarVelocidad() {
        console.log(this.velocidad);
    }
}
```

Creamos una instancia:

```javascript
let coche1 = new Coche("Seat", "Ibiza");

coche1.acelerar();
coche1.acelerar();

coche1.mostrarVelocidad();
```

Resultado:

```text
20
```

El método `acelerar()` modifica la propiedad `velocidad` del objeto.

### 7.1. Métodos con parámetros

Los métodos también pueden recibir parámetros.

Ejemplo:

```javascript
class CuentaBancaria {
    constructor(titular, saldo) {
        this.titular = titular;
        this.saldo = saldo;
    }

    ingresar(cantidad) {
        this.saldo += cantidad;
    }

    consultarSaldo() {
        console.log(this.saldo);
    }
}

let cuenta = new CuentaBancaria("Laura", 500);

cuenta.ingresar(200);
cuenta.consultarSaldo();
```

Resultado:

```text
700
```

El método `ingresar()` recibe una cantidad y actualiza el saldo de la cuenta.

## 8. Diferencia entre propiedades y métodos

Es importante distinguir ambos conceptos.

| Propiedades | Métodos |
|---|---|
| Almacenan información. | Ejecutan operaciones. |
| Representan características. | Representan comportamientos. |
| Se consultan mediante su nombre. | Se ejecutan utilizando paréntesis. |
| Ejemplo: `this.nombre`. | Ejemplo: `this.saludar()`. |

Ejemplo:

```javascript
class Alumno {
    constructor(nombre, nota) {
        this.nombre = nombre;
        this.nota = nota;
    }

    mostrarDatos() {
        console.log(this.nombre);
        console.log(this.nota);
    }
}
```

En este caso:

- `nombre` y `nota` son propiedades.
- `mostrarDatos()` es un método.

## 9. Método constructor y métodos normales

No debemos confundir el constructor con los métodos normales.

| Constructor | Método normal |
|---|---|
| Se llama `constructor`. | Puede tener cualquier nombre válido. |
| Se ejecuta al crear una instancia. | Se ejecuta cuando lo invocamos. |
| Inicializa el objeto. | Realiza operaciones. |
| Solo puede existir un constructor por clase. | Puede haber varios métodos. |

Ejemplo:

```javascript
class Alumno {
    constructor(nombre) {
        this.nombre = nombre;
    }

    saludar() {
        console.log("Hola, soy " + this.nombre);
    }
}

let alumno = new Alumno("Pedro");

alumno.saludar();
```

## 10. Ejemplo completo: gestión de productos

Vamos a crear una clase que represente productos de una tienda.

```javascript
class Producto {
    constructor(nombre, precio, stock) {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }

    mostrarInformacion() {
        console.log("Producto: " + this.nombre);
        console.log("Precio: " + this.precio + " euros");
        console.log("Stock: " + this.stock);
    }

    vender(cantidad) {
        if (cantidad <= this.stock) {
            this.stock -= cantidad;
            console.log("Venta realizada");
        } else {
            console.log("No hay stock suficiente");
        }
    }

    reponer(cantidad) {
        this.stock += cantidad;
    }
}

let producto1 = new Producto("Monitor", 150, 10);

producto1.mostrarInformacion();

producto1.vender(3);

producto1.reponer(5);

producto1.mostrarInformacion();
```

Este ejemplo reúne los conceptos principales:

- Declaración de una clase.
- Constructor.
- Propiedades.
- Creación de instancias.
- Métodos.
- Utilización de `this`.
- Modificación del estado de un objeto.

## 11. Ejercicios prácticos

### Ejercicio 1. Crear una clase Persona

Crea una clase llamada `Persona` que tenga:

- nombre.
- apellidos.
- edad.

El constructor debe inicializar todas las propiedades.

Después:

1. Crea dos instancias diferentes.
2. Muestra el nombre de cada persona.
3. Modifica la edad de una de ellas.
4. Muestra todos los datos de ambas instancias.

### Ejercicio 2. Crear una clase CuentaBancaria

Crea una clase llamada `CuentaBancaria` con las propiedades:

- titular.
- numeroCuenta.
- saldo.

Debe contener los siguientes métodos:

- `ingresar(cantidad)`: incrementa el saldo.
- `retirar(cantidad)`: disminuye el saldo si existe dinero suficiente.
- `mostrarSaldo()`: muestra el saldo actual.

Crea una cuenta con un saldo inicial de 500 euros.

Realiza estas operaciones:

1. Ingresa 200 euros.
2. Retira 150 euros.
3. Intenta retirar 700 euros.
4. Muestra el saldo final.

### Ejercicio 3. Crear una clase Vehiculo

Crea una clase llamada `Vehiculo` con:

- marca.
- modelo.
- velocidad.

Inicializa la velocidad a cero.

Añade los siguientes métodos:

- `acelerar(cantidad)`: aumenta la velocidad.
- `frenar(cantidad)`: reduce la velocidad, sin permitir valores negativos.
- `mostrarVelocidad()`: muestra la velocidad actual.

Crea dos vehículos diferentes y realiza varias operaciones con ellos.

Comprueba que cada instancia mantiene su propia velocidad.

### Ejercicio 4. Gestión de alumnos

Crea una clase llamada `Alumno` con las propiedades:

- nombre.
- curso.
- nota.

Añade los siguientes métodos:

- `mostrarDatos()`: muestra toda la información del alumno.
- `aprobar()`: devuelve `true` si la nota es igual o superior a 5 y `false` en caso contrario.
- `actualizarNota(nuevaNota)`: modifica la nota del alumno.

Crea tres alumnos con notas diferentes.

Comprueba cuáles han aprobado.

### Ejercicio 5. Programa integrador: tienda

Desarrolla un pequeño programa para gestionar una tienda.

Crea una clase `Producto` que contenga:

- nombre.
- precio.
- stock.

Debe incorporar los siguientes métodos:

1. `mostrarInformacion()`: muestra los datos del producto.
2. `vender(cantidad)`: reduce el stock si hay unidades suficientes.
3. `reponer(cantidad)`: incrementa el stock.
4. `actualizarPrecio(nuevoPrecio)`: modifica el precio.

Crea tres productos diferentes.

Realiza varias operaciones de venta, reposición y modificación de precios.

Finalmente, muestra el estado actualizado de los tres productos.

## 12. Resumen de la sesión

En esta sesión hemos aprendido:

- Qué es la programación orientada a objetos.
- Qué es una clase.
- Cómo declarar clases utilizando `class`.
- Qué función tiene el constructor.
- Cómo utilizar `this`.
- Qué es una instancia.
- Cómo crear objetos utilizando `new`.
- Qué son las propiedades.
- Qué son los métodos.
- Cómo trabajar con varias instancias de una misma clase.

## 13. Autoevaluación

1. ¿Qué es una clase?
2. ¿Qué diferencia existe entre una clase y una instancia?
3. ¿Para qué sirve el constructor?
4. ¿Qué función tiene la palabra reservada `this`?
5. ¿Cómo se crea una instancia?
6. ¿Qué diferencia existe entre una propiedad y un método?
7. ¿Cuándo se ejecuta el constructor?
8. ¿Pueden existir varios métodos dentro de una misma clase?
9. ¿Cada instancia tiene sus propias propiedades?
10. ¿Qué ocurre cuando modificamos una propiedad de una instancia?
