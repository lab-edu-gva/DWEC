---

unidad: UD4  
titulo: Estructuras definidas por el usuario, POO y programación funcional  
sesion: S02  
nombre: Creación de funciones definidas por el usuario  
duracion: 55 minutos  
tipo: material-alumnado  
estado: preparado  
criterios_evaluacion:

- "b) Se han creado y utilizado funciones definidas por el usuario."
    

---

# S02 - Creación de funciones definidas por el usuario

## 1. ¿Por qué necesitamos crear nuestras propias funciones?

En la sesión anterior hemos trabajado con funciones predefinidas de JavaScript, como `Number()`, `String()` o `console.log()`.

Sin embargo, en muchas ocasiones necesitamos realizar operaciones que el lenguaje no proporciona directamente.

Por ejemplo:

- Calcular el precio final de una compra.
    
- Comprobar si una persona es mayor de edad.
    
- Calcular la media de varias notas.
    
- Mostrar un mensaje personalizado.
    
- Calcular el área de una figura geométrica.
    

Podríamos escribir todas las instrucciones directamente en nuestro programa, pero esto provocaría que el código fuera más largo y difícil de mantener.

Para solucionar este problema podemos crear nuestras propias funciones.

Una **función definida por el usuario** es un bloque de código que programamos nosotros para realizar una tarea determinada.

## 2. Declaración de una función

Para crear una función en JavaScript utilizamos la palabra reservada `function`.

La estructura básica es:

```
function nombreFuncion() {
    // Instrucciones que realizará la función
}
```

Vamos a analizar cada elemento:

- `function`: indica que estamos declarando una función.
    
- `nombreFuncion`: identifica la función.
    
- `()`: contiene los parámetros, si los necesita.
    
- `{}`: delimita el bloque de instrucciones.
    

Ejemplo:

```
function saludar() {
    console.log("Hola, bienvenido a JavaScript");
}
```

Con este código hemos creado una función llamada `saludar`.

Pero hay algo importante: **declarar una función no significa ejecutarla**.

Para ejecutar la función debemos realizar una llamada.

```
function saludar() {
    console.log("Hola, bienvenido a JavaScript");
}

saludar();
```

Resultado:

```
Hola, bienvenido a JavaScript
```

La instrucción `saludar()` provoca que se ejecuten las instrucciones que contiene la función.

## 3. Llamar varias veces a una función

Una de las principales ventajas de las funciones es que podemos reutilizarlas tantas veces como necesitemos.

Por ejemplo:

```
function saludar() {
    console.log("Hola, bienvenido");
}

saludar();
saludar();
saludar();
```

Resultado:

```
Hola, bienvenido
Hola, bienvenido
Hola, bienvenido
```

Observa que solamente hemos escrito una vez el código de la función.

Esto permite evitar la repetición de instrucciones.

### Ventajas de utilizar funciones

1. **Reutilización:** podemos ejecutar el mismo código varias veces.
    
2. **Organización:** dividimos un programa grande en partes más pequeñas.
    
3. **Mantenimiento:** resulta más sencillo modificar una operación.
    
4. **Legibilidad:** el código se entiende mejor.
    
5. **Modularidad:** cada función puede encargarse de una tarea concreta.
    

## 4. Funciones con parámetros

Hasta ahora hemos creado funciones que siempre realizan exactamente la misma operación.

Pero podemos conseguir que una función trabaje con diferentes datos.

Para ello utilizamos los parámetros.

Un **parámetro** es una variable que aparece en la declaración de una función y permite recibir información cuando esta se ejecuta.

Ejemplo:

```
function saludar(nombre) {
    console.log("Hola " + nombre);
}

saludar("Luis");
saludar("Ana");
saludar("Carlos");
```

Resultado:

```
Hola Luis
Hola Ana
Hola Carlos
```

La función recibe un dato diferente en cada llamada.

En este ejemplo:

- `nombre` es el parámetro.
    
- `"Luis"`, `"Ana"` y `"Carlos"` son los argumentos.
    

Es importante diferenciar ambos conceptos:

|Concepto|Significado|
|---|---|
|Parámetro|Variable declarada en la función.|
|Argumento|Valor que se proporciona al llamar a la función.|

## 5. Funciones con varios parámetros

Una función puede recibir tantos parámetros como necesitemos.

Por ejemplo, podemos crear una función que calcule el precio total de una compra.

```
function calcularPrecio(precio, cantidad) {
    let total = precio * cantidad;

    console.log("Precio total: " + total);
}

calcularPrecio(15, 3);
```

Resultado:

```
Precio total: 45
```

En este caso:

- `precio` recibe el valor 15.
    
- `cantidad` recibe el valor 3.
    
- La función multiplica ambos valores.
    
- El resultado se muestra por consola.
    

También podemos llamar a la misma función con otros valores:

```
calcularPrecio(20, 2);
calcularPrecio(8, 5);
calcularPrecio(12, 4);
```

No necesitamos modificar la función para trabajar con otros datos.

## 6. Funciones sin parámetros y con parámetros

Podemos clasificar las funciones según la información que necesitan recibir.

### Funciones sin parámetros

No necesitan recibir información externa.

```
function mostrarMensaje() {
    console.log("Bienvenido al programa");
}

mostrarMensaje();
```

### Funciones con parámetros

Reciben información que utilizan para realizar su tarea.

```
function mostrarNombre(nombre) {
    console.log("Tu nombre es " + nombre);
}

mostrarNombre("María");
```

La elección dependerá de la tarea que tenga que realizar cada función.

## 7. El valor de retorno: introducción

Una función no tiene por qué limitarse a mostrar información por pantalla.

También puede devolver un resultado para que el resto del programa pueda utilizarlo.

Para ello utilizamos la palabra reservada `return`.

Ejemplo:

```
function sumar(numero1, numero2) {
    return numero1 + numero2;
}

let resultado = sumar(10, 5);

console.log(resultado);
```

Resultado:

```
15
```

En este ejemplo:

1. Declaramos una función llamada `sumar`.
    
2. Recibimos dos parámetros.
    
3. Realizamos la suma.
    
4. Devolvemos el resultado mediante `return`.
    
5. Guardamos el resultado en una variable.
    

La diferencia es importante:

```
function sumar1(a, b) {
    console.log(a + b);
}
```

Esta función muestra el resultado, pero no lo devuelve.

En cambio:

```
function sumar2(a, b) {
    return a + b;
}
```

Esta función devuelve el resultado para que podamos utilizarlo posteriormente.

Cuando JavaScript ejecuta una instrucción `return`, termina la ejecución de esa llamada a la función.

## 8. Ejemplo práctico completo

Vamos a crear un programa para calcular la nota media de un alumno.

```
function calcularMedia(nota1, nota2, nota3) {

    let media = (nota1 + nota2 + nota3) / 3;

    return media;
}

let mediaAlumno1 = calcularMedia(7, 8, 9);
let mediaAlumno2 = calcularMedia(5, 6, 4);

console.log("Media del alumno 1: " + mediaAlumno1);
console.log("Media del alumno 2: " + mediaAlumno2);
```

Resultado:

```
Media del alumno 1: 8
Media del alumno 2: 5
```

La función `calcularMedia()` puede utilizarse con diferentes alumnos sin necesidad de duplicar el código.

## 9. Ejercicios prácticos

### Ejercicio 1. Mi primera función

Crea una función llamada `mostrarMensaje()` que muestre por consola el siguiente texto:

```
Estoy aprendiendo a crear funciones en JavaScript
```

Ejecuta la función tres veces.

### Ejercicio 2. Saludar al usuario

Crea una función llamada `saludarUsuario()` que reciba un parámetro llamado `nombre`.

La función debe mostrar:

```
Hola, [nombre]. Bienvenido al programa.
```

Prueba la función con tres nombres diferentes.

### Ejercicio 3. Calcular el doble

Crea una función llamada `calcularDoble()` que:

1. Reciba un número como parámetro.
    
2. Calcule su doble.
    
3. Muestre el resultado por consola.
    

Prueba la función con los valores 5, 12 y 25.

### Ejercicio 4. Calculadora de precios

Crea una función llamada `calcularTotal()` que reciba dos parámetros:

- `precio`
    
- `cantidad`
    

La función debe calcular el importe total de la compra y devolver el resultado.

Después, utiliza el resultado para mostrar por consola el importe de tres compras diferentes.

### Ejercicio 5. Calculadora de notas

Crea una función llamada `calcularNotaMedia()` que reciba tres notas.

La función debe:

1. Calcular la media aritmética.
    
2. Devolver el resultado.
    
3. Permitir guardar el resultado en una variable.
    
4. Mostrar la nota media por consola.
    

Prueba la función con estos datos:

- Alumno 1: 7, 8 y 9.
    
- Alumno 2: 4, 5 y 6.
    
- Alumno 3: 10, 9 y 8.
    

### Ejercicio 6. Descuento comercial

Una tienda necesita calcular el precio final de sus productos.

Crea una función llamada `aplicarDescuento()` que reciba:

- El precio original.
    
- El porcentaje de descuento.
    

La función debe calcular el descuento