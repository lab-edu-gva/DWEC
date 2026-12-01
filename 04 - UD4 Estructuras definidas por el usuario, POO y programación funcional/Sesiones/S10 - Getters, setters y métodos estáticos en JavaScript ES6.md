---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S10
nombre: Getters, setters y métodos estáticos en JavaScript ES6
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S10 - Getters, setters y métodos estáticos en JavaScript ES6

## 1. Introducción

En la sesión anterior aprendimos a crear clases en JavaScript utilizando `class`.

Trabajamos con:

- Constructores.
- Propiedades.
- Métodos.
- Instancias.
- La palabra reservada `this`.

Sin embargo, existe una cuestión importante: hasta ahora hemos podido consultar y modificar directamente las propiedades de los objetos.

Por ejemplo:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }
}

let persona = new Persona("Laura", 25);

persona.edad = -10;

console.log(persona.edad);
```

El programa permite asignar una edad negativa, aunque no tenga sentido en una aplicación real.

JavaScript permite utilizar mecanismos para controlar el acceso y la modificación de determinadas propiedades.

Para ello disponemos de:

- Getters.
- Setters.
- Métodos estáticos.

## 2. Getters: obtener el valor de una propiedad

Un getter es un método especial que permite acceder a un valor como si fuera una propiedad.

Se declara utilizando la palabra reservada `get`.

Su sintaxis es:

```javascript
get nombrePropiedad() {
    // Instrucciones
}
```

Ejemplo:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    get obtenerNombre() {
        return this.nombre;
    }
}

let persona = new Persona("Carlos", 30);

console.log(persona.obtenerNombre);
```

Resultado:

```text
Carlos
```

Observa que no hemos utilizado paréntesis al consultar `obtenerNombre`.

Aunque internamente es un método, se utiliza como si fuera una propiedad.

### 2.1. ¿Para qué sirven los getters?

Los getters permiten:

- Consultar información de un objeto.
- Calcular valores derivados.
- Controlar cómo se presenta una propiedad.
- Ocultar detalles internos de implementación.

Ejemplo:

```javascript
class Rectangulo {
    constructor(ancho, alto) {
        this.ancho = ancho;
        this.alto = alto;
    }

    get area() {
        return this.ancho * this.alto;
    }
}

let rectangulo = new Rectangulo(5, 4);

console.log(rectangulo.area);
```

Resultado:

```text
20
```

No hemos almacenado la superficie en una propiedad independiente.

El getter calcula el resultado cada vez que consultamos `area`.

## 3. Setters: modificar el valor de una propiedad

Un setter es un método especial que permite controlar cómo se modifica una propiedad.

Se declara utilizando la palabra reservada `set`.

Su sintaxis es:

```javascript
set nombrePropiedad(valor) {
    // Instrucciones
}
```

Ejemplo:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    set cambiarEdad(nuevaEdad) {
        if (nuevaEdad >= 0) {
            this.edad = nuevaEdad;
        } else {
            console.log("La edad no puede ser negativa");
        }
    }
}

let persona = new Persona("Laura", 25);

persona.cambiarEdad = 30;

console.log(persona.edad);
```

Resultado:

```text
30
```

Ahora intentamos introducir una edad incorrecta:

```javascript
persona.cambiarEdad = -5;
```

Resultado:

```text
La edad no puede ser negativa
```

El valor anterior se conserva porque el setter no ha permitido modificarlo.

### 3.1. Diferencias entre getters y setters

| Getter | Setter |
|---|---|
| Utiliza `get`. | Utiliza `set`. |
| Permite obtener un valor. | Permite modificar un valor. |
| Devuelve un resultado. | Recibe un valor. |
| Se consulta sin paréntesis. | Se utiliza mediante una asignación. |

## 4. Utilizar getters y setters sobre una misma propiedad

Podemos definir un getter y un setter relacionados con una misma propiedad.

Es importante evitar utilizar exactamente el mismo nombre de la propiedad interna, porque podríamos provocar una llamada recursiva.

Ejemplo:

```javascript
class Producto {
    constructor(precio) {
        this._precio = precio;
    }

    get precio() {
        return this._precio;
    }

    set precio(nuevoPrecio) {
        if (nuevoPrecio > 0) {
            this._precio = nuevoPrecio;
        } else {
            console.log("El precio debe ser positivo");
        }
    }
}

let producto = new Producto(100);

console.log(producto.precio);

producto.precio = 150;

console.log(producto.precio);
```

Resultado:

```text
100
150
```

En este ejemplo utilizamos `_precio` como nombre de la propiedad interna.

El guion bajo es una convención habitual para indicar que una propiedad está destinada a un uso interno. No proporciona privacidad real.

### 4.1. Validación de datos

Uno de los usos más importantes de los setters es validar los valores antes de modificar las propiedades.

Ejemplo:

```javascript
class Alumno {
    constructor(nombre, nota) {
        this.nombre = nombre;
        this.nota = nota;
    }

    set nuevaNota(valor) {
        if (valor >= 0 && valor <= 10) {
            this.nota = valor;
        } else {
            console.log("La nota debe estar entre 0 y 10");
        }
    }
}

let alumno = new Alumno("Pedro", 7);

alumno.nuevaNota = 9;

console.log(alumno.nota);
```

De esta forma evitamos introducir valores que no cumplen las condiciones de nuestra aplicación.

## 5. Métodos estáticos

Hasta ahora hemos trabajado con métodos que pertenecen a las instancias de una clase.

Por ejemplo:

```javascript
class Persona {
    constructor(nombre) {
        this.nombre = nombre;
    }

    saludar() {
        console.log("Hola, soy " + this.nombre);
    }
}

let persona = new Persona("Ana");

persona.saludar();
```

El método `saludar()` se ejecuta sobre una instancia concreta.

Sin embargo, existen operaciones que no necesitan trabajar con una instancia.

Para estos casos podemos utilizar métodos estáticos.

Un método estático es un método que pertenece a la propia clase y no a las instancias creadas a partir de ella.

Se declara utilizando la palabra reservada `static`.

Ejemplo:

```javascript
class Calculadora {
    static sumar(a, b) {
        return a + b;
    }
}

console.log(Calculadora.sumar(5, 3));
```

Resultado:

```text
8
```

Observa que no hemos creado ningún objeto con `new`.

Hemos llamado directamente al método utilizando el nombre de la clase.

### 5.1. Diferencia entre métodos normales y estáticos

| Método normal | Método estático |
|---|---|
| Pertenece a las instancias. | Pertenece a la clase. |
| Se invoca desde un objeto. | Se invoca desde la clase. |
| Puede trabajar con las propiedades de la instancia mediante `this`. | No dispone de una instancia concreta como `this`. |
| No necesita declararse con `static`. | Utiliza la palabra reservada `static`. |

Ejemplo:

```javascript
class Usuario {
    constructor(nombre) {
        this.nombre = nombre;
    }

    mostrarNombre() {
        return this.nombre;
    }

    static tipoUsuario() {
        return "Usuario registrado";
    }
}

let usuario1 = new Usuario("Carlos");

console.log(usuario1.mostrarNombre());

console.log(Usuario.tipoUsuario());
```

Resultado:

```text
Carlos
Usuario registrado
```

No podemos llamar directamente al método estático desde la instancia:

```javascript
usuario1.tipoUsuario();
```

Esta llamada genera un error porque `tipoUsuario()` pertenece a la clase.

## 6. Métodos estáticos con utilidad práctica

Los métodos estáticos resultan especialmente útiles para operaciones generales relacionadas con una clase.

Por ejemplo:

```javascript
class Matematicas {
    static cuadrado(numero) {
        return numero * numero;
    }

    static cubo(numero) {
        return numero * numero * numero;
    }

    static esPar(numero) {
        return numero % 2 === 0;
    }
}

console.log(Matematicas.cuadrado(4));
console.log(Matematicas.cubo(3));
console.log(Matematicas.esPar(8));
```

Resultado:

```text
16
27
true
```

No necesitamos crear objetos para realizar estas operaciones.

## 7. Ejemplo completo: gestión de productos

Vamos a combinar los conceptos de esta sesión en una única clase.

```javascript
class Producto {
    constructor(nombre, precio, stock) {
        this.nombre = nombre;
        this._precio = precio;
        this.stock = stock;
    }

    get precio() {
        return this._precio;
    }

    set precio(nuevoPrecio) {
        if (nuevoPrecio > 0) {
            this._precio = nuevoPrecio;
        } else {
            console.log("El precio debe ser positivo");
        }
    }

    get valorInventario() {
        return this._precio * this.stock;
    }

    static crearProducto(nombre, precio, stock) {
        return new Producto(nombre, precio, stock);
    }

    mostrarInformacion() {
        console.log("Nombre: " + this.nombre);
        console.log("Precio: " + this.precio);
        console.log("Stock: " + this.stock);
        console.log("Valor del inventario: " + this.valorInventario);
    }
}

let producto1 = new Producto("Monitor", 150, 10);

producto1.mostrarInformacion();

producto1.precio = 180;

console.log(producto1.precio);

let producto2 = Producto.crearProducto("Teclado", 30, 20);

producto2.mostrarInformacion();
```

En este ejemplo encontramos:

- Un constructor que inicializa las propiedades.
- Un getter para consultar el precio.
- Un setter para validar el precio.
- Un getter que calcula el valor del inventario.
- Un método estático para crear productos.
- Un método normal para mostrar información.

## 8. Ejercicios prácticos

### Ejercicio 1. Control de edad

Crea una clase llamada `Persona` con las propiedades:

- nombre.
- edad.

Requisitos:

1. Inicializa las propiedades mediante el constructor.
2. Crea un getter llamado `edad` para consultar la edad.
3. Crea un setter llamado `edad` para modificarla.
4. El setter debe impedir edades negativas.
5. Crea una instancia y prueba diferentes valores.

Comprueba que una edad negativa no modifica el valor anterior.

### Ejercicio 2. Control de precios

Crea una clase llamada `Producto` con las siguientes propiedades:

- nombre.
- precio.

Requisitos:

1. Inicializa las propiedades mediante el constructor.
2. Utiliza una propiedad interna `_precio`.
3. Crea un getter llamado `precio`.
4. Crea un setter llamado `precio`.
5. El setter debe impedir precios iguales o inferiores a cero.

Prueba a asignar los valores `50`, `100` y `-20`.

### Ejercicio 3. Calculadora estática

Crea una clase llamada `Calculadora`.

Debe contener cuatro métodos estáticos:

- `sumar(a, b)`.
- `restar(a, b)`.
- `multiplicar(a, b)`.
- `dividir(a, b)`.

El método dividir debe comprobar que el divisor no sea cero.

Prueba las cuatro operaciones sin crear ninguna instancia.

### Ejercicio 4. Gestión de alumnos

Crea una clase llamada `Alumno` con las propiedades:

- nombre.
- nota.

Requisitos:

1. El constructor debe inicializar ambas propiedades.
2. Crea un getter llamado `nota`.
3. Crea un setter llamado `nota`.
4. El setter debe aceptar únicamente valores entre 0 y 10.
5. Crea un método `estaAprobado()` que devuelva `true` si la nota es igual o superior a 5.
6. Crea un método estático `notaMaxima()` que devuelva el valor máximo permitido.

Crea varios alumnos y comprueba su funcionamiento.

### Ejercicio 5. Programa integrador: gestión de cuentas

Desarrolla una clase llamada `CuentaBancaria`.

Debe contener:

- titular.
- numeroCuenta.
- saldo.

Requisitos:

1. El constructor inicializará las tres propiedades.
2. Utiliza una propiedad interna `_saldo`.
3. Crea un getter `saldo` para consultar el saldo.
4. Crea un setter `saldo` que impida valores negativos.
5. Crea un método `ingresar(cantidad)` que aumente el saldo.
6. Crea un método `retirar(cantidad)` que compruebe que existe dinero suficiente.
7. Crea un método estático `tipoCuenta()` que devuelva `"Cuenta bancaria estándar"`.

Crea dos cuentas diferentes y realiza varias operaciones.

Comprueba que cada cuenta mantiene su propio saldo y que los métodos estáticos se pueden ejecutar sin crear una instancia.

## 9. Resumen de la sesión

En esta sesión hemos aprendido:

- Qué son los getters.
- Cómo utilizar `get`.
- Qué son los setters.
- Cómo utilizar `set`.
- Cómo controlar y validar valores.
- Qué diferencia existe entre propiedades internas y accesores.
- Qué son los métodos estáticos.
- Cómo utilizar `static`.
- Qué diferencia existe entre métodos de instancia y métodos estáticos.

## 10. Autoevaluación

1. ¿Para qué sirve un getter?
2. ¿Qué palabra reservada utilizamos para declarar un setter?
3. ¿Por qué es útil utilizar setters para validar datos?
4. ¿Qué diferencia existe entre un getter y un método normal?
5. ¿Qué significa que un método sea estático?
6. ¿Cómo se llama a un método estático?
7. ¿Es necesario crear una instancia para utilizar un método estático?
8. ¿Qué diferencia existe entre `this._precio` y `this.precio` en una clase que utiliza getters y setters?
9. ¿Qué ocurre si un setter rechaza un valor?
10. ¿Podemos tener varios métodos estáticos dentro de una misma clase?
