---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S08
nombre: Conversión, almacenamiento e intercambio de datos JSON
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S08 - Conversión, almacenamiento e intercambio de datos JSON

## 1. Introducción

En la sesión anterior aprendimos qué son los objetos literales y el formato JSON.

También conocimos dos métodos fundamentales de JavaScript:

- `JSON.stringify()`: convierte un valor JavaScript en una cadena JSON.
- `JSON.parse()`: convierte una cadena JSON válida en un valor JavaScript.

En esta sesión vamos a profundizar en su utilización y aprenderemos cómo se emplean para intercambiar y almacenar información.

JSON es uno de los formatos más utilizados en el desarrollo web, especialmente cuando una aplicación necesita comunicarse con un servidor.

## 2. Conversión de objetos a cadenas JSON

El método `JSON.stringify()` permite transformar un objeto JavaScript en una cadena de texto con formato JSON.

Su sintaxis es:

```javascript
JSON.stringify(valor);
```

Ejemplo:

```javascript
let alumno = {
    nombre: "Carlos",
    edad: 22,
    curso: "DAW"
};

let datos = JSON.stringify(alumno);

console.log(datos);
console.log(typeof datos);
```

Resultado:

```text
{"nombre":"Carlos","edad":22,"curso":"DAW"}
string
```

Es importante recordar que el resultado es una cadena de texto.

No podemos acceder directamente a sus propiedades como si todavía fuera un objeto.

## 3. Formatear cadenas JSON

Cuando utilizamos `JSON.stringify()`, podemos indicar parámetros adicionales para controlar el resultado.

Su sintaxis completa es:

```javascript
JSON.stringify(valor, replacer, space);
```

Sus parámetros son:

- `valor`: dato que queremos convertir.
- `replacer`: permite seleccionar o transformar los valores que se incluyen.
- `space`: indica cómo queremos aplicar la indentación.

### 3.1. Utilizar el parámetro space

Podemos indicar el número de espacios que queremos utilizar para organizar el resultado.

Ejemplo:

```javascript
let producto = {
    nombre: "Monitor",
    precio: 150,
    disponible: true
};

let datos = JSON.stringify(producto, null, 2);

console.log(datos);
```

Resultado:

```json
{
  "nombre": "Monitor",
  "precio": 150,
  "disponible": true
}
```

El valor `2` indica que se utilizarán dos espacios de indentación.

También podemos utilizar una cadena de texto:

```javascript
JSON.stringify(producto, null, "\t");
```

En este caso se utiliza una tabulación.

Esta opción facilita la lectura de los documentos JSON, especialmente cuando contienen muchos datos.

### 3.2. Utilizar el parámetro replacer

El parámetro `replacer` permite seleccionar las propiedades que queremos incluir en la conversión.

Ejemplo:

```javascript
let usuario = {
    nombre: "Laura",
    edad: 25,
    ciudad: "Valencia",
    email: "laura@email.com"
};

let datos = JSON.stringify(usuario, ["nombre", "edad"], 2);

console.log(datos);
```

Resultado:

```json
{
  "nombre": "Laura",
  "edad": 25
}
```

En este ejemplo solamente se han incluido las propiedades `nombre` y `edad`.

## 4. Conversión de cadenas JSON a objetos

El método `JSON.parse()` permite interpretar una cadena de texto que contiene JSON válido y convertirla en un valor JavaScript.

Su sintaxis es:

```javascript
JSON.parse(texto);
```

Ejemplo:

```javascript
let datosJSON = '{"nombre":"Ana","edad":30,"ciudad":"Madrid"}';

let persona = JSON.parse(datosJSON);

console.log(persona.nombre);
console.log(persona.edad);
console.log(persona.ciudad);
```

Resultado:

```text
Ana
30
Madrid
```

Una vez convertido, podemos modificar el objeto, consultar sus propiedades o utilizarlo en cualquier operación de JavaScript.

## 5. Errores al interpretar JSON

Uno de los problemas más habituales al utilizar `JSON.parse()` aparece cuando la cadena recibida no contiene JSON válido.

Ejemplo incorrecto:

```javascript
let datos = "{nombre: 'Carlos', edad: 25}";

let persona = JSON.parse(datos);
```

Este código genera un error porque:

- Las claves no están entre comillas dobles.
- Las cadenas de texto utilizan comillas simples.

La forma correcta sería:

```javascript
let datos = '{"nombre":"Carlos","edad":25}';

let persona = JSON.parse(datos);
```

### 5.1. Controlar errores con try...catch

Podemos utilizar una estructura `try...catch` para evitar que un error de interpretación interrumpa inesperadamente la ejecución del programa.

Ejemplo:

```javascript
let datos = "{nombre: 'Carlos', edad: 25}";

try {
    let persona = JSON.parse(datos);

    console.log(persona);
} catch (error) {
    console.log("Error al interpretar el JSON");
}
```

Resultado:

```text
Error al interpretar el JSON
```

El funcionamiento es el siguiente:

- `try`: contiene el código que puede generar un error.
- `catch`: captura el error si se produce.
- `error`: contiene información sobre el error generado.

Esta técnica es especialmente útil cuando recibimos datos externos y no podemos garantizar que siempre sean correctos.

## 6. JSON y almacenamiento de información

JSON también se utiliza para almacenar información.

Una aplicación puede convertir un objeto en una cadena JSON y guardar esa cadena para recuperarla posteriormente.

JavaScript dispone de mecanismos de almacenamiento en el navegador, como `localStorage` y `sessionStorage`.

Estos mecanismos pertenecen al entorno del navegador y se estudiarán en profundidad cuando corresponda.

Por ahora, vamos a conocer cómo se relacionan con JSON.

### 6.1. Guardar información

Ejemplo:

```javascript
let usuario = {
    nombre: "Pedro",
    edad: 28,
    ciudad: "Valencia"
};

let usuarioJSON = JSON.stringify(usuario);

localStorage.setItem("usuario", usuarioJSON);
```

El método `setItem()` permite guardar información mediante una clave y un valor.

En este ejemplo:

- Clave: `"usuario"`.
- Valor: cadena JSON con los datos del usuario.

### 6.2. Recuperar información

Para recuperar los datos utilizamos `getItem()`.

```javascript
let datosGuardados = localStorage.getItem("usuario");

let usuarioRecuperado = JSON.parse(datosGuardados);

console.log(usuarioRecuperado.nombre);
console.log(usuarioRecuperado.edad);
```

Primero recuperamos una cadena de texto y después la convertimos en un objeto JavaScript.

**Importante:** `localStorage` almacena cadenas de texto. Por eso necesitamos `JSON.stringify()` para guardar objetos y `JSON.parse()` para recuperarlos.

## 7. Intercambio de información entre aplicaciones

JSON es especialmente importante en las aplicaciones web modernas porque permite intercambiar información entre diferentes sistemas.

Por ejemplo, imaginemos una tienda online.

El navegador solicita los datos de un producto a un servidor.

El servidor podría devolver una respuesta como esta:

```json
{
    "id": 15,
    "nombre": "Portátil",
    "precio": 799,
    "disponible": true
}
```

El navegador recibe esa información y puede convertirla en un objeto JavaScript para trabajar con ella.

Este mecanismo se utiliza habitualmente en las API REST.

Una API permite que diferentes aplicaciones intercambien información siguiendo unas reglas determinadas.

No es necesario que ambas aplicaciones estén desarrolladas con JavaScript. JSON es un formato independiente del lenguaje de programación.

## 8. Ejemplo práctico completo

Vamos a desarrollar un pequeño programa que permita guardar y recuperar información de un alumno.

### Paso 1. Crear el objeto

```javascript
let alumno = {
    nombre: "Marta",
    edad: 21,
    curso: "DAW",
    notas: [7, 8, 9]
};
```

### Paso 2. Convertir el objeto en JSON

```javascript
let alumnoJSON = JSON.stringify(alumno, null, 2);

console.log(alumnoJSON);
```

### Paso 3. Guardar la información

```javascript
localStorage.setItem("alumno", alumnoJSON);
```

### Paso 4. Recuperar la información

```javascript
let datos = localStorage.getItem("alumno");
```

### Paso 5. Convertir nuevamente en objeto

```javascript
let alumnoRecuperado = JSON.parse(datos);
```

### Paso 6. Consultar los datos

```javascript
console.log(alumnoRecuperado.nombre);
console.log(alumnoRecuperado.notas);
```

Con estos pasos hemos realizado un proceso completo de creación, conversión, almacenamiento y recuperación de información.

## 9. Ejercicios prácticos

### Ejercicio 1. Conversión y formato

Crea un objeto llamado `ordenador` con las siguientes propiedades:

- marca: `"Lenovo"`.
- modelo: `"ThinkPad"`.
- ram: `16`.
- precio: `950`.
- disponible: `true`.

Realiza las siguientes operaciones:

1. Convierte el objeto en una cadena JSON.
2. Guarda el resultado en `ordenadorJSON`.
3. Muestra el resultado con una indentación de cuatro espacios.
4. Comprueba el tipo de dato resultante.
5. Convierte nuevamente la cadena en un objeto.

### Ejercicio 2. Seleccionar propiedades

Disponemos del siguiente objeto:

```javascript
let cliente = {
    nombre: "Antonio",
    apellidos: "García López",
    edad: 35,
    email: "antonio@email.com",
    telefono: "600123456"
};
```

Realiza las siguientes operaciones:

1. Convierte el objeto a JSON incluyendo solamente `nombre`, `apellidos` y `email`.
2. Guarda el resultado en una variable.
3. Muestra el resultado por consola.
4. Explica qué propiedades han desaparecido y por qué.

### Ejercicio 3. Control de errores

Crea un programa que intente interpretar la siguiente cadena:

```javascript
let datos = '{"nombre":"Elena","edad":27}';
```

Realiza las siguientes operaciones:

1. Utiliza `JSON.parse()` dentro de un bloque `try...catch`.
2. Muestra el nombre y la edad si la conversión es correcta.
3. Cambia la cadena por otra incorrecta.
4. Comprueba que se ejecuta el bloque `catch`.
5. Muestra un mensaje indicando que los datos recibidos no son válidos.

### Ejercicio 4. Guardar y recuperar información

Crea un objeto llamado `configuracion` con estas propiedades:

- tema: `"oscuro"`.
- idioma: `"es"`.
- notificaciones: `true`.

Realiza las siguientes operaciones:

1. Convierte el objeto en JSON.
2. Guarda la cadena utilizando `localStorage.setItem()`.
3. Recupera la información utilizando `localStorage.getItem()`.
4. Convierte los datos recuperados en un objeto.
5. Muestra todas sus propiedades.
6. Cambia el tema a `"claro"` y vuelve a guardar la información.

### Ejercicio 5. Programa integrador

Desarrolla un pequeño programa para gestionar los datos de un pedido.

El objeto inicial debe contener:

- numeroPedido: `1001`.
- cliente: `"María López"`.
- productos: un array con tres productos.
- total: `150`.
- pagado: `false`.

El programa debe:

1. Crear el objeto.
2. Convertirlo en una cadena JSON.
3. Mostrar la cadena con una indentación de dos espacios.
4. Guardar la información en `localStorage`.
5. Recuperar la información.
6. Convertirla nuevamente en un objeto.
7. Modificar la propiedad `pagado` a `true`.
8. Volver a convertir el objeto en JSON y guardar la información actualizada.

Comprueba que los datos recuperados son correctos.

## 10. Resumen de la sesión

En esta sesión hemos aprendido:

- Cómo utilizar los parámetros de `JSON.stringify()`.
- Cómo seleccionar propiedades mediante `replacer`.
- Cómo aplicar indentación mediante `space`.
- Cómo interpretar cadenas JSON con `JSON.parse()`.
- Cómo controlar errores de interpretación utilizando `try...catch`.
- Cómo relacionar JSON con el almacenamiento del navegador.
- Cómo utilizar JSON para intercambiar información entre aplicaciones.

## 11. Autoevaluación

1. ¿Qué diferencia existe entre un objeto JavaScript y una cadena JSON?
2. ¿Para qué sirve el tercer parámetro de `JSON.stringify()`?
3. ¿Qué función cumple el parámetro `replacer`?
4. ¿Qué ocurre si `JSON.parse()` recibe una cadena incorrecta?
5. ¿Para qué sirve `try...catch`?
6. ¿Por qué necesitamos `JSON.stringify()` antes de guardar un objeto en `localStorage`?
7. ¿Qué debemos hacer después de recuperar una cadena JSON almacenada?

