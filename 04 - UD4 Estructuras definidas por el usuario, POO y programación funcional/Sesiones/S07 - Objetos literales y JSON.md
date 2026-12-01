---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S07
nombre: Objetos literales y notación JSON
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S07 - Objetos literales y notación JSON

## 1. Introducción a los objetos en JavaScript

Hasta ahora hemos trabajado principalmente con variables, estructuras de control y funciones.

Sin embargo, cuando desarrollamos aplicaciones necesitamos representar información más compleja.

Por ejemplo, si queremos almacenar los datos de una persona, podríamos utilizar diferentes variables:

```javascript
let nombre = "Laura";
let edad = 25;
let ciudad = "Valencia";
```

El problema es que los datos están separados y resulta complicado gestionarlos cuando una aplicación crece.

JavaScript permite agrupar información relacionada mediante **objetos**.

Un objeto es una estructura de datos que permite almacenar diferentes valores mediante propiedades identificadas por un nombre.

## 2. Creación de objetos literales

Un objeto literal es una forma de crear un objeto directamente utilizando llaves `{}`.

Cada propiedad está formada por un nombre y un valor, separados por dos puntos.

Ejemplo:

```javascript
let persona = {
    nombre: "Laura",
    edad: 25,
    ciudad: "Valencia"
};
```

En este ejemplo:

- `persona` es el nombre de la variable.
- `nombre`, `edad` y `ciudad` son propiedades.
- `"Laura"`, `25` y `"Valencia"` son los valores de esas propiedades.

Los objetos pueden almacenar diferentes tipos de datos:

```javascript
let producto = {
    nombre: "Teclado",
    precio: 29.99,
    disponible: true,
    categoria: "Informática"
};
```

También pueden contener arrays, funciones e incluso otros objetos.

## 3. Acceder a las propiedades de un objeto

JavaScript permite acceder a las propiedades de un objeto de dos formas.

### 3.1. Notación con punto

Es la forma más habitual.

```javascript
let persona = {
    nombre: "Carlos",
    edad: 30
};

console.log(persona.nombre);
console.log(persona.edad);
```

Resultado:

```text
Carlos
30
```

### 3.2. Notación con corchetes

También podemos utilizar corchetes indicando el nombre de la propiedad como una cadena de texto.

```javascript
console.log(persona["nombre"]);
console.log(persona["edad"]);
```

Esta notación resulta especialmente útil cuando el nombre de la propiedad está almacenado en una variable.

Ejemplo:

```javascript
let propiedad = "nombre";

console.log(persona[propiedad]);
```

Resultado:

```text
Carlos
```

**Importante:** No es lo mismo `persona.propiedad` que `persona[propiedad]`.

En el primer caso buscamos una propiedad llamada literalmente `propiedad`. En el segundo, buscamos la propiedad cuyo nombre contiene la variable.

## 4. Modificar y añadir propiedades

Podemos modificar los valores de un objeto utilizando la notación con punto o con corchetes.

Ejemplo:

```javascript
let persona = {
    nombre: "Ana",
    edad: 25
};

// Modificar una propiedad
persona.edad = 26;

// Añadir una nueva propiedad
persona.ciudad = "Madrid";

console.log(persona);
```

Resultado:

```javascript
{
    nombre: "Ana",
    edad: 26,
    ciudad: "Madrid"
}
```

No es necesario declarar previamente todas las propiedades de un objeto.

## 5. Eliminar propiedades

Para eliminar una propiedad utilizamos el operador `delete`.

Ejemplo:

```javascript
let producto = {
    nombre: "Ratón",
    precio: 15,
    color: "Negro"
};

delete producto.color;

console.log(producto);
```

Resultado:

```javascript
{
    nombre: "Ratón",
    precio: 15
}
```

La propiedad `color` ha desaparecido del objeto.

## 6. Objetos dentro de otros objetos

Una propiedad de un objeto puede contener otro objeto.

Esto permite representar información más compleja y organizada.

Ejemplo:

```javascript
let alumno = {
    nombre: "María",
    edad: 20,
    direccion: {
        calle: "Mayor",
        ciudad: "Valencia",
        codigoPostal: 46001
    }
};
```

Para acceder a las propiedades internas utilizamos varios puntos:

```javascript
console.log(alumno.nombre);
console.log(alumno.direccion.ciudad);
console.log(alumno.direccion.codigoPostal);
```

Resultado:

```text
María
Valencia
46001
```

Esta estructura se conoce como objeto anidado.

Es habitual encontrarla en aplicaciones que trabajan con información de usuarios, clientes, pedidos o productos.

## 7. ¿Qué es JSON?

JSON significa *JavaScript Object Notation*.

Es un formato de texto utilizado para almacenar e intercambiar información entre aplicaciones.

Aunque su sintaxis está basada en la notación de objetos de JavaScript, JSON no es exactamente lo mismo que un objeto de JavaScript.

Sus principales características son:

- Utiliza pares de clave y valor.
- Las claves siempre deben escribirse entre comillas dobles.
- Las cadenas de texto utilizan comillas dobles.
- No permite funciones.
- No permite comentarios.
- No admite valores `undefined`.
- No admite comas finales.

Ejemplo de un documento JSON:

```json
{
    "nombre": "Laura",
    "edad": 25,
    "ciudad": "Valencia",
    "activo": true
}
```

Este formato resulta muy habitual cuando dos aplicaciones necesitan intercambiar información.

Por ejemplo:

- Una aplicación web obtiene información de un servidor.
- Una aplicación móvil envía los datos de un usuario.
- Un servicio web devuelve los productos de una tienda.
- Una aplicación guarda información en un archivo JSON.

## 8. Diferencias entre un objeto JavaScript y JSON

Aunque visualmente pueden parecer iguales, existen diferencias importantes.

| Objeto JavaScript | JSON |
|---|---|
| Es una estructura de datos de JavaScript. | Es un formato de texto. |
| Las propiedades pueden escribirse sin comillas. | Las claves necesitan comillas dobles. |
| Puede contener funciones. | No admite funciones. |
| Puede contener `undefined`. | No admite `undefined`. |
| Puede modificarse directamente. | Es necesario convertirlo a un objeto para manipularlo como tal. |

Ejemplo de objeto JavaScript:

```javascript
let persona = {
    nombre: "Carlos",
    edad: 30,
    saludar: function() {
        console.log("Hola");
    }
};
```

Este objeto contiene una función, por lo que no representa un documento JSON válido con todas sus características.

## 9. Conversión entre objetos JavaScript y JSON

JavaScript incorpora un objeto predefinido llamado `JSON` que proporciona dos métodos especialmente importantes:

- `JSON.stringify()`
- `JSON.parse()`

Estos métodos permiten convertir información entre objetos JavaScript y cadenas de texto JSON.

### 9.1. JSON.stringify()

El método `JSON.stringify()` convierte un valor de JavaScript en una cadena de texto con formato JSON.

Ejemplo:

```javascript
let persona = {
    nombre: "Laura",
    edad: 25,
    ciudad: "Valencia"
};

let textoJSON = JSON.stringify(persona);

console.log(textoJSON);
console.log(typeof textoJSON);
```

Resultado:

```text
{"nombre":"Laura","edad":25,"ciudad":"Valencia"}
string
```

Observa que el resultado es una cadena de texto, no un objeto JavaScript.

Podemos utilizar este método cuando necesitamos enviar información a un servidor o almacenarla como texto.

### 9.2. JSON.parse()

El método `JSON.parse()` realiza la operación inversa.

Convierte una cadena de texto con formato JSON en un valor JavaScript.

Ejemplo:

```javascript
let textoJSON = '{"nombre":"Laura","edad":25}';

let persona = JSON.parse(textoJSON);

console.log(persona.nombre);
console.log(persona.edad);
console.log(typeof persona);
```

Resultado:

```text
Laura
25
object
```

Ahora tenemos un objeto JavaScript con el que podemos trabajar normalmente.

### 9.3. Comparación de ambos métodos

| Método | Operación | Resultado |
|---|---|---|
| JSON.stringify() | JavaScript → JSON | Cadena de texto |
| JSON.parse() | JSON → JavaScript | Valor JavaScript |

Una forma sencilla de recordarlo:

- `stringify`: convierte en texto.
- `parse`: interpreta un texto JSON.

## 10. Ejemplo práctico completo

Vamos a crear un pequeño programa que gestione la información de un producto.

Primero creamos un objeto:

```javascript
let producto = {
    nombre: "Monitor",
    precio: 150,
    disponible: true
};
```

Convertimos el objeto en JSON:

```javascript
let productoJSON = JSON.stringify(producto);

console.log(productoJSON);
```

Imaginemos que ese texto se ha recibido desde un servidor.

Lo convertimos nuevamente en un objeto:

```javascript
let productoRecibido = JSON.parse(productoJSON);

console.log(productoRecibido.nombre);
console.log(productoRecibido.precio);
console.log(productoRecibido.disponible);
```

Resultado:

```text
Monitor
150
true
```

Hemos realizado una conversión completa entre un objeto JavaScript y una cadena JSON.

**Importante:** Si intentamos utilizar `JSON.parse()` con una cadena que no contiene JSON válido, JavaScript generará un error `SyntaxError`.

## 11. Ejercicios prácticos

### Ejercicio 1. Crear un objeto

Crea un objeto llamado `vehiculo` que contenga las siguientes propiedades:

- marca: `"Toyota"`.
- modelo: `"Corolla"`.
- año: `2022`.
- electrico: `false`.

Realiza las siguientes operaciones:

1. Muestra la marca por consola.
2. Muestra el modelo utilizando corchetes.
3. Modifica el año a `2024`.
4. Añade una propiedad llamada `color` con el valor `"Blanco"`.
5. Elimina la propiedad `electrico`.
6. Muestra el objeto completo.

### Ejercicio 2. Objetos anidados

Crea un objeto llamado `empresa` con las siguientes propiedades:

- nombre: `"TechSolutions"`.
- empleados: `15`.
- direccion:
  - calle: `"Avenida Principal"`.
  - ciudad: `"Valencia"`.
  - codigoPostal: `46001`.

Realiza las siguientes operaciones:

1. Muestra el nombre de la empresa.
2. Muestra la ciudad.
3. Modifica el número de empleados a `20`.
4. Modifica la ciudad a `"Madrid"`.
5. Muestra el objeto completo.

### Ejercicio 3. Convertir objetos en JSON

Crea un objeto llamado `usuario` con los siguientes datos:

- nombre: `"Pedro"`.
- edad: `28`.
- email: `"pedro@email.com"`.
- activo: `true`.

Realiza las siguientes operaciones:

1. Convierte el objeto en una cadena JSON.
2. Guarda el resultado en una variable llamada `usuarioJSON`.
3. Muestra el contenido de `usuarioJSON`.
4. Comprueba el tipo de dato utilizando `typeof`.

### Ejercicio 4. Convertir JSON en objetos

Disponemos de la siguiente cadena:

```javascript
let datosJSON = '{"producto":"Teclado","precio":35,"stock":10}';
```

Realiza las siguientes operaciones:

1. Convierte la cadena JSON en un objeto JavaScript.
2. Guarda el resultado en una variable llamada `producto`.
3. Muestra el nombre del producto.
4. Muestra el precio.
5. Modifica el stock a `5`.
6. Muestra el objeto completo.

### Ejercicio 5. Ejercicio integrador

Desarrolla un pequeño programa de gestión de alumnos.

Crea un objeto llamado `alumno` que contenga:

- nombre.
- apellidos.
- edad.
- curso.
- notas, que será un array con tres calificaciones.

A continuación:

1. Muestra el nombre y los apellidos.
2. Muestra la segunda nota.
3. Añade una propiedad llamada `aprobado` con el valor `true`.
4. Convierte el objeto en una cadena JSON.
5. Convierte nuevamente esa cadena en un objeto JavaScript.
6. Muestra el resultado final.

## 12. Resumen de la sesión

En esta sesión hemos aprendido:

- Qué son los objetos literales.
- Cómo crear objetos utilizando llaves.
- Cómo acceder a las propiedades mediante punto y corchetes.
- Cómo modificar, añadir y eliminar propiedades.
- Cómo trabajar con objetos anidados.
- Qué es el formato JSON.
- Las diferencias entre objetos JavaScript y JSON.
- Cómo utilizar `JSON.stringify()`.
- Cómo utilizar `JSON.parse()`.

## 13. Autoevaluación

Comprueba que puedes responder a estas preguntas:

1. ¿Qué es un objeto literal?
2. ¿Qué diferencia existe entre acceder a una propiedad con punto y con corchetes?
3. ¿Qué operador permite eliminar una propiedad?
4. ¿Qué significa JSON?
5. ¿Por qué JSON no es exactamente lo mismo que un objeto JavaScript?
6. ¿Qué hace `JSON.stringify()`?
7. ¿Qué hace `JSON.parse()`?
8. ¿Qué ocurre si intentamos interpretar una cadena JSON incorrecta?

