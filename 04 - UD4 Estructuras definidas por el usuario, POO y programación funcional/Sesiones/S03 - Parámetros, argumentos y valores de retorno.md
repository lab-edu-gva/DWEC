---

unidad: UD4  
titulo: Estructuras definidas por el usuario, POO y programación funcional  
sesion: S03  
nombre: Parámetros, argumentos y valores de retorno  
duracion: 55 minutos  
tipo: material-alumnado  
estado: preparado  
criterios_evaluacion:

- "b) Se han creado y utilizado funciones definidas por el usuario."
    

---

# S03 - Parámetros, argumentos y valores de retorno

## 1. Introducción

En la sesión anterior aprendimos a crear nuestras propias funciones utilizando la palabra reservada `function`.

También vimos cómo pasar información a una función mediante parámetros y cómo devolver resultados utilizando `return`.

En esta sesión vamos a profundizar en estos conceptos para aprender a construir funciones más flexibles y reutilizables.

Una función bien diseñada debe realizar una tarea concreta, recibir los datos que necesita y devolver un resultado cuando sea necesario.

## 2. Diferencia entre parámetros y argumentos

Aunque son conceptos relacionados, no significan lo mismo.

Un **parámetro** es una variable que se declara dentro de los paréntesis de una función.

Un **argumento** es el valor real que se proporciona cuando llamamos a esa función.

Ejemplo:

```
function calcularSuma(numero1, numero2) {
    return numero1 + numero2;
}

let resultado = calcularSuma(10, 20);
```

En este ejemplo:

- `numero1` y `numero2` son parámetros.
    
- `10` y `20` son argumentos.
    

Cuando ejecutamos la función, JavaScript asigna los argumentos a los parámetros correspondientes.

Podemos representar el proceso así:

|Parámetro|Argumento recibido|
|---|---|
|`numero1`|10|
|`numero2`|20|

Por tanto, la operación realizada será:

```
return 10 + 20;
```

El resultado devuelto será `30`.

## 3. Funciones con diferentes cantidades de parámetros

Una función puede recibir ninguno, uno o varios parámetros.

### 3.1. Función sin parámetros

```
function mostrarFecha() {
    console.log("Bienvenido al programa");
}

mostrarFecha();
```

No necesita recibir información para realizar su tarea.

### 3.2. Función con un parámetro

```
function mostrarNombre(nombre) {
    console.log("Hola " + nombre);
}

mostrarNombre("Carlos");
```

Recibe un único dato.

### 3.3. Función con varios parámetros

```
function calcularArea(base, altura) {
    return base * altura;
}

let area = calcularArea(10, 5);

console.log(area);
```

Recibe dos valores y los utiliza para realizar una operación.

El número y el orden de los argumentos deben corresponderse con los parámetros definidos en la función.

## 4. ¿Qué ocurre si no proporcionamos todos los argumentos?

JavaScript permite llamar a una función sin proporcionar todos los argumentos que espera.

Cuando falta un argumento, el parámetro correspondiente recibe el valor `undefined`, salvo que tenga un valor predeterminado.

Ejemplo:

```
function presentarPersona(nombre, edad) {
    console.log("Nombre: " + nombre);
    console.log("Edad: " + edad);
}

presentarPersona("Ana");
```

Resultado:

```
Nombre: Ana
Edad: undefined
```

Esto ocurre porque hemos proporcionado un argumento para `nombre`, pero ninguno para `edad`.

También podemos comprobar qué ocurre cuando proporcionamos más argumentos de los que la función necesita:

```
function sumar(a, b) {
    return a + b;
}

console.log(sumar(10, 20, 30));
```

Resultado:

```
30
```

La función utiliza únicamente los parámetros declarados `a` y `b`. El argumento adicional no se utiliza en este ejemplo.

## 5. Parámetros predeterminados

Podemos establecer valores predeterminados para los parámetros de una función.

Esto permite que la función siga funcionando correctamente aunque no proporcionemos todos los argumentos.

Ejemplo:

```
function saludar(nombre = "Invitado") {
    console.log("Hola " + nombre);
}

saludar("Laura");
saludar();
```

Resultado:

```
Hola Laura
Hola Invitado
```

En este caso, si no proporcionamos un argumento, JavaScript utiliza el valor predeterminado `"Invitado"`.

Otro ejemplo:

```
function calcularPrecio(precio, descuento = 0) {
    return precio - (precio * descuento / 100);
}

console.log(calcularPrecio(100));
console.log(calcularPrecio(100, 20));
```

Resultado:

```
100
80
```

El primer caso utiliza un descuento del 0 %, mientras que el segundo utiliza un descuento del 20 %.

## 6. ¿Qué es return?

La instrucción `return` permite devolver un resultado desde una función.

Es uno de los elementos más importantes cuando trabajamos con funciones.

Ejemplo:

```
function multiplicar(a, b) {
    return a * b;
}

let resultado = multiplicar(5, 4);

console.log(resultado);
```

Resultado:

```
20
```

El valor devuelto puede:

- Guardarse en una variable.
    
- Utilizarse en una operación.
    
- Mostrarse por consola.
    
- Pasarse como argumento a otra función.
    

### 6.1. Guardar el resultado en una variable

```
function calcularDoble(numero) {
    return numero * 2;
}

let resultado = calcularDoble(8);

console.log(resultado);
```

### 6.2. Utilizar el resultado en una operación

```
function sumar(a, b) {
    return a + b;
}

let resultado = sumar(10, 5) * 2;

console.log(resultado);
```

Resultado:

```
30
```

Primero se ejecuta la función y después se multiplica el resultado por dos.

### 6.3. Utilizar el resultado como argumento de otra función

```
function sumar(a, b) {
    return a + b;
}

function multiplicar(numero) {
    return numero * 2;
}

let resultado = multiplicar(sumar(5, 3));

console.log(resultado);
```

Resultado:

```
16
```

La función `sumar()` devuelve `8`, que se utiliza como argumento de `multiplicar()`.

## 7. Diferencia entre return y console.log()

Es muy importante no confundir estas dos instrucciones.

`console.log()` muestra información en la consola.

`return` devuelve un valor para que pueda utilizarse fuera de la función.

Observa el siguiente ejemplo:

```
function calcularSuma1(a, b) {
    console.log(a + b);
}

function calcularSuma2(a, b) {
    return a + b;
}

let resultado1 = calcularSuma1(10, 5);
let resultado2 = calcularSuma2(10, 5);

console.log(resultado1);
console.log(resultado2);
```

Resultado:

```
15
undefined
15
```

¿Por qué ocurre esto?

La primera función muestra `15`, pero no devuelve ningún valor. Por eso, al guardar su resultado en `resultado1`, obtenemos `undefined`.

La segunda función devuelve `15`, que se almacena correctamente en `resultado2`.

**Recuerda:** mostrar un resultado no significa devolverlo.

## 8. La instrucción return finaliza la función

Cuando JavaScript encuentra un `return`, termina inmediatamente la ejecución de esa llamada a la función.

Ejemplo:

```
function comprobarEdad(edad) {

    if (edad >= 18) {
        return "Mayor de edad";
    }

    return "Menor de edad";
}

console.log(comprobarEdad(20));
console.log(comprobarEdad(15));
```

Resultado:

```
Mayor de edad
Menor de edad
```

Cuando se ejecuta el primer `return`, la función termina y no continúa ejecutando las instrucciones posteriores.

## 9. Devolver diferentes tipos de datos

Una función puede devolver diferentes tipos de datos.

Por ejemplo:

### Devolver un número

```
function calcularDoble(numero) {
    return numero * 2;
}
```

### Devolver un texto

```
function obtenerMensaje() {
    return "Operación realizada correctamente";
}
```

### Devolver un booleano

```
function esMayorEdad(edad) {
    return edad >= 18;
}
```

Ejemplo de utilización:

```
let resultado = esMayorEdad(20);

console.log(resultado);
```

Resultado:

```
true
```

La función devuelve un valor booleano que podemos utilizar posteriormente en condiciones.

## 10. Ejemplo práctico completo: sistema de evaluación

Vamos a crear un programa que calcule la nota media de un alumno y determine si ha aprobado.

```
function calcularMedia(nota1, nota2, nota3) {

    let media = (nota1 + nota2 + nota3) / 3;

    return media;
}

function comprobarAprobado(media) {

    return media >= 5;
}

let notaMedia = calcularMedia(7, 6, 8);

let aprobado = comprobarAprobado(notaMedia);

console.log("Nota media: " + notaMedia);
console.log("¿Ha aprobado?: " + aprobado);
```

Resultado:

```
Nota media: 7
¿Ha aprobado?: true
```

En este programa:

1. `calcularMedia()` recibe tres notas y devuelve la media.
    
2. `comprobarAprobado()` recibe la media y devuelve un booleano.
    
3. Guardamos los resultados en variables.
    
4. Mostramos la información por consola.
    

Hemos dividido el problema en dos funciones independientes.

Esta forma de programar facilita la reutilización y el mantenimiento del código.

## 11. Ejercicios prácticos

### Ejercicio 1. Identificar parámetros y argumentos

Observa el siguiente código:

```
function calcularDescuento(precio, porcentaje) {
    return precio * porcentaje / 100;
}

let descuento = calcularDescuento(200, 15);
```

Responde:

1. ¿Cómo se llama la función?
    
2. ¿Cuáles son sus parámetros?
    
3. ¿Cuáles son los argumentos?
    
4. ¿Qué valor devuelve?
    
5. ¿En qué variable se almacena el resultado?
    

### Ejercicio 2. Parámetros predeterminados

Crea una función llamada `calcularEnvio()` que reciba:

- El precio del producto.
    
- El coste del envío, cuyo valor predeterminado será 5 euros.
    

La función debe devolver el precio total.

Comprueba su funcionamiento con estas llamadas:

```
calcularEnvio(20);
calcularEnvio(20, 10);
```

### Ejercicio 3. Calcular el IVA

Crea una función llamada `calcularIVA()` que reciba:

- El precio de un producto.
    
- El porcentaje de IVA.
    

La función debe devolver únicamente el importe correspondiente al IVA.

Después, guarda el resultado en una variable y muéstralo por consola.

Prueba con un producto de 100 euros y un IVA del 21 %.

### Ejercicio 4. Comprobar una contraseña

Crea una función llamada `comprobarLongitud()` que reciba una contraseña.

La función debe devolver `true` si tiene al menos 8 caracteres y `false` en caso contrario.

Prueba con estas contraseñas:

- `"abc123"`
    
- `"informatica"`
    
- `"12345678"`
    

### Ejercicio 5. Calculadora de operaciones

Crea una función llamada `calcular()` que reciba tres parámetros:

- Un número.
    
- Otro número.
    
- El tipo de operación.
    

La función debe realizar una de estas operaciones:

- `"sumar"`
    
- `"restar"`
    
- `"multiplicar"`
    
- `"dividir"`
    

Debe devolver el resultado correspondiente.

Si la operación es una división entre cero, debe devolver un mensaje indicando que no es posible realizarla.

### Ejercicio 6. Sistema de facturación

Una empresa necesita calcular el importe final de sus facturas.

Crea una función llamada `calcularFactura()` que reciba:

- El precio del producto.
    
- La cantidad.
    
- El porcentaje de IVA.
    

La función debe:

1. Calcular el importe sin IVA.
    
2. Calcular el IVA correspondiente.
    
3. Devolver el importe total de la factura.
    

Prueba el programa con los siguientes datos:

|Producto|Precio|Cantidad|IVA|
|---|---|---|---|
|Teclado|25 €|2|21 %|
|Ratón|15 €|3|21 %|
|Monitor|150 €|1|21 %|

## 12. Resumen de la sesión

|Concepto|Descripción|
|---|---|
|Parámetro|Variable que recibe información en una función.|
|Argumento|Valor proporcionado al llamar a una función.|
|Parámetro predeterminado|Valor utilizado cuando no se proporciona un argumento.|
|`return`|Devuelve un valor y finaliza la ejecución de la función.|
|`undefined`|Valor que indica que una variable o expresión no tiene un valor definido.|
|Reutilización|Utilizar una función en diferentes partes del programa.|

## 13. Criterio de evaluación

Esta sesión trabaja el siguiente criterio:

**b) Se han creado y utilizado funciones definidas por el usuario.**

El alumnado deberá ser capaz de:

- Diferenciar parámetros y argumentos.
    
- Crear funciones con diferentes cantidades de parámetros.
    
- Utilizar parámetros predeterminados.
    
- Devolver resultados mediante `return`.
    
- Diferenciar entre mostrar y devolver información.
    
- Utilizar el resultado de una función en otras operaciones.
    
- Diseñar funciones que resuelvan problemas concretos.
    

---

**Control docente:** sesión preparada. No se considera impartida hasta su realización en el aula.