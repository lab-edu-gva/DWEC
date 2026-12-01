---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S11
nombre: Herencia en JavaScript:- extends y super
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S11. Herencia en JavaScript: `extends` y `super`

## 1. ¿Qué es la herencia?

La **herencia** es un mecanismo de la programación orientada a objetos que permite crear una clase nueva a partir de otra existente.

La clase nueva puede reutilizar:

- Propiedades de la clase original.
- Métodos de la clase original.
- Comportamientos que ya están implementados.

Además, puede incorporar sus propias propiedades y métodos o modificar el comportamiento heredado.

La herencia permite evitar repetir código y organizar mejor los programas.

### Ejemplo cotidiano

Imaginemos que estamos desarrollando un programa para gestionar un centro educativo.

Tenemos diferentes tipos de personas:

- Profesores.
- Alumnos.
- Personal administrativo.

Todas estas personas comparten información:

- Nombre.
- Edad.
- DNI.

Sin herencia, tendríamos que repetir esas propiedades en cada clase.

Con herencia podemos crear una clase general llamada `Persona` y hacer que las demás clases hereden de ella.

## 2. Clase padre y clase hija

En JavaScript podemos distinguir dos conceptos:

- **Clase padre:** clase de la que se heredan propiedades y métodos.
- **Clase hija:** clase que hereda de otra y puede añadir funcionalidades propias.

Por ejemplo:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    presentarse() {
        console.log(`Hola, soy ${this.nombre}`);
    }
}
```

Esta clase representa a cualquier persona.

Ahora podemos crear una clase `Alumno` que herede de `Persona`.

## 3. La palabra clave `extends`

Para indicar que una clase hereda de otra utilizamos `extends`.

```javascript
class Alumno extends Persona {
    
}
```

La clase `Alumno` hereda de `Persona`.

Esto significa que sus instancias pueden utilizar las propiedades y los métodos heredados.

```javascript
const alumno1 = new Alumno("Carlos", 20);

console.log(alumno1.nombre);
console.log(alumno1.edad);

alumno1.presentarse();
```

Resultado:

```text
Carlos
20
Hola, soy Carlos
```

Aunque no hemos definido un constructor en `Alumno`, JavaScript permite utilizar el constructor heredado de `Persona`.

## 4. La palabra clave `super`

Cuando una clase hija necesita definir su propio constructor, debe utilizar `super()` para llamar al constructor de la clase padre.

Observa el siguiente ejemplo:

```javascript
class Alumno extends Persona {

    constructor(nombre, edad, curso) {
        super(nombre, edad);

        this.curso = curso;
    }

    mostrarCurso() {
        console.log(`Estoy estudiando ${this.curso}`);
    }
}
```

Vamos a analizarlo:

1. `extends Persona` indica que Alumno hereda de Persona.
2. `constructor()` define el constructor de la clase hija.
3. `super(nombre, edad)` llama al constructor de la clase padre.
4. `this.curso = curso` añade una propiedad propia de Alumno.

**Importante:** en el constructor de una clase hija, debemos llamar a `super()` antes de utilizar `this`.

### Ejemplo completo

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    presentarse() {
        console.log(`Hola, soy ${this.nombre}`);
    }
}

class Alumno extends Persona {
    constructor(nombre, edad, curso) {
        super(nombre, edad);
        this.curso = curso;
    }

    mostrarCurso() {
        console.log(`Curso: ${this.curso}`);
    }
}

const alumno1 = new Alumno("Laura", 19, "2º DAW");

alumno1.presentarse();
alumno1.mostrarCurso();
```

Resultado:

```text
Hola, soy Laura
Curso: 2º DAW
```

## 5. Añadir métodos propios en una clase hija

Una clase hija no tiene que limitarse a utilizar los métodos heredados. También puede incorporar sus propios métodos.

```javascript
class Profesor extends Persona {
    constructor(nombre, edad, asignatura) {
        super(nombre, edad);
        this.asignatura = asignatura;
    }

    impartirClase() {
        console.log(
            `${this.nombre} está impartiendo ${this.asignatura}`
        );
    }
}
```

Creamos una instancia:

```javascript
const profesor1 = new Profesor(
    "Miguel",
    42,
    "Desarrollo Web"
);

profesor1.presentarse();
profesor1.impartirClase();
```

Resultado:

```text
Hola, soy Miguel
Miguel está impartiendo Desarrollo Web
```

La clase `Profesor` utiliza el método `presentarse()` heredado y añade su propio método `impartirClase()`.

## 6. Sobrescritura de métodos

Una clase hija puede redefinir un método heredado para adaptar su comportamiento.

Este mecanismo se denomina **sobrescritura de métodos** (*method overriding*).

Ejemplo:

```javascript
class Persona {
    constructor(nombre) {
        this.nombre = nombre;
    }

    presentarse() {
        console.log(`Soy una persona llamada ${this.nombre}`);
    }
}

class Alumno extends Persona {

    presentarse() {
        console.log(`Soy el alumno ${this.nombre}`);
    }
}
```

Ahora ejecutamos:

```javascript
const persona1 = new Persona("Ana");
const alumno1 = new Alumno("Carlos");

persona1.presentarse();
alumno1.presentarse();
```

Resultado:

```text
Soy una persona llamada Ana
Soy el alumno Carlos
```

Aunque ambos objetos tienen un método llamado `presentarse()`, cada uno ejecuta una versión diferente.

## 7. Utilizar `super` para llamar a un método del padre

También podemos utilizar `super` para ejecutar el método original de la clase padre.

```javascript
class Persona {
    constructor(nombre) {
        this.nombre = nombre;
    }

    presentarse() {
        console.log(`Mi nombre es ${this.nombre}`);
    }
}

class Alumno extends Persona {

    presentarse() {
        super.presentarse();
        console.log("Soy estudiante");
    }
}
```

Al ejecutar:

```javascript
const alumno1 = new Alumno("Carlos");

alumno1.presentarse();
```

Resultado:

```text
Mi nombre es Carlos
Soy estudiante
```

En este caso:

- `super.presentarse()` ejecuta el método de la clase padre.
- La segunda instrucción añade el comportamiento específico del alumno.

Así podemos ampliar un método sin tener que repetir todo su código.

## 8. Ejemplo completo: gestión de vehículos

Vamos a crear una clase general `Vehiculo` y dos clases especializadas: `Coche` y `Moto`.

```javascript
class Vehiculo {

    constructor(marca, modelo) {
        this.marca = marca;
        this.modelo = modelo;
    }

    arrancar() {
        console.log(`${this.marca} ${this.modelo} está arrancando`);
    }

    mostrarInformacion() {
        console.log(`${this.marca} ${this.modelo}`);
    }
}

class Coche extends Vehiculo {

    constructor(marca, modelo, puertas) {
        super(marca, modelo);
        this.puertas = puertas;
    }

    mostrarInformacion() {
        super.mostrarInformacion();
        console.log(`Número de puertas: ${this.puertas}`);
    }
}

class Moto extends Vehiculo {

    constructor(marca, modelo, cilindrada) {
        super(marca, modelo);
        this.cilindrada = cilindrada;
    }

    mostrarInformacion() {
        super.mostrarInformacion();
        console.log(`Cilindrada: ${this.cilindrada} cc`);
    }
}
```

Creamos diferentes objetos:

```javascript
const coche1 = new Coche("Seat", "León", 5);
const moto1 = new Moto("Yamaha", "MT-07", 689);

coche1.arrancar();
coche1.mostrarInformacion();

moto1.arrancar();
moto1.mostrarInformacion();
```

Cada clase hija reutiliza el comportamiento de `Vehiculo`, pero añade sus propias características.

## 9. Aspectos importantes que debemos recordar

| Elemento | Función |
|---|---|
| `extends` | Indica que una clase hereda de otra. |
| `super()` | Llama al constructor de la clase padre. |
| `super.metodo()` | Ejecuta un método de la clase padre. |
| Sobrescritura | Permite redefinir un método heredado. |
| Clase padre | Clase de la que se hereda. |
| Clase hija | Clase que hereda de otra. |

JavaScript utiliza internamente un sistema de herencia basado en prototipos. La sintaxis `class`, introducida en ES6, facilita trabajar con este mecanismo.

---

# 10. Ejercicios prácticos

## Ejercicio 1. Persona y alumno

Crea una clase `Persona` con:

- Propiedad `nombre`.
- Propiedad `edad`.
- Método `mostrarDatos()` que muestre ambos datos.

Después, crea una clase `Alumno` que herede de `Persona`.

La clase `Alumno` tendrá:

- Propiedad adicional `curso`.
- Método `mostrarCurso()`.

Crea dos alumnos diferentes y muestra sus datos y sus cursos.

## Ejercicio 2. Empleados

Crea una clase `Empleado` con:

- `nombre`.
- `salario`.
- Método `mostrarInformacion()`.

Crea una clase `Programador` que herede de `Empleado`.

La clase `Programador` tendrá:

- Propiedad `lenguaje`.
- Método `programar()` que muestre qué lenguaje utiliza.

Crea un programador y ejecuta todos sus métodos.

## Ejercicio 3. Sobrescritura de métodos

Utilizando las clases del ejercicio anterior:

1. Sobrescribe `mostrarInformacion()` en `Programador`.
2. Utiliza `super.mostrarInformacion()` para mostrar primero la información heredada.
3. Añade después el lenguaje de programación.

El resultado debe mostrar toda la información del empleado y su especialidad.

## Ejercicio 4. Gestión de animales

Crea una clase `Animal` con:

- Propiedad `nombre`.
- Método `hacerSonido()` que muestre un mensaje genérico.

Crea dos clases hijas:

- `Perro`.
- `Gato`.

Cada clase debe sobrescribir `hacerSonido()` para mostrar un sonido diferente.

Crea un objeto de cada clase y ejecuta el método.

## Ejercicio 5. Reto final: gestión de trabajadores

Desarrolla un pequeño programa utilizando herencia.

Crea una clase padre `Trabajador` con:

- `nombre`.
- `departamento`.
- Método `mostrarDatos()`.

Crea dos clases hijas:

**Desarrollador**

- Propiedad `lenguaje`.
- Método `desarrollar()`.

**Diseñador**

- Propiedad `herramienta`.
- Método `diseñar()`.

Requisitos:

1. Las dos clases deben heredar de `Trabajador`.
2. Deben utilizar `super()` en sus constructores.
3. Cada clase debe tener sus propiedades específicas.
4. Cada clase debe disponer de su propio método.
5. Sobrescribe `mostrarDatos()` en ambas clases utilizando `super.mostrarDatos()`.

Crea un desarrollador y un diseñador y comprueba que todos los métodos funcionan correctamente.

---

# 11. Resumen de la sesión

La herencia permite reutilizar código y crear clases especializadas a partir de otras clases.

Debemos recordar:

- `extends` establece la herencia.
- `super()` permite llamar al constructor padre.
- `super.metodo()` permite reutilizar un método del padre.
- Las clases hijas pueden incorporar propiedades y métodos propios.
- Las clases hijas pueden sobrescribir métodos heredados.

La herencia es especialmente útil cuando varias clases comparten características y comportamientos.

# 12. Autoevaluación

1. ¿Qué palabra clave utilizamos para heredar de una clase?
2. ¿Qué función tiene `super()`?
3. ¿Podemos crear métodos propios en una clase hija?
4. ¿Qué significa sobrescribir un método?
5. ¿Qué diferencia existe entre `super()` y `super.metodo()`?
6. ¿Por qué debemos llamar a `super()` antes de utilizar `this` en un constructor derivado?

