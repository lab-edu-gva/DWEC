---
unidad: UD4
titulo: Estructuras definidas por el usuario, POO y programación funcional
sesion: S12
nombre: Colecciones avanzadas Map y Set
duracion: 55 minutos
tipo: material-alumnado
estado: preparado
---

# S12. Colecciones avanzadas: Map y Set

## 1. Introducción a las colecciones

Hasta ahora hemos trabajado con diferentes estructuras para almacenar información:

- Variables para guardar valores individuales.
- Arrays para almacenar listas de elementos.
- Objetos para agrupar propiedades relacionadas.

JavaScript también dispone de dos estructuras específicas para gestionar colecciones de datos:

- **Map:** almacena parejas de clave y valor.
- **Set:** almacena valores únicos, sin duplicados.

Ambas estructuras permiten resolver problemas habituales de una forma sencilla y eficiente.

---

## 2. La colección Map

Un objeto `Map` almacena información mediante parejas de clave y valor.

A diferencia de los objetos convencionales, en un `Map` las claves pueden ser de cualquier tipo:

- Cadenas de texto.
- Números.
- Valores booleanos.
- Objetos.
- Funciones.

### 2.1. Crear un Map

Para crear una colección `Map` utilizamos su constructor:

```javascript
const usuarios = new Map();
```

También podemos crearla directamente con datos iniciales:

```javascript
const usuarios = new Map([
    ["u001", "Ana"],
    ["u002", "Carlos"],
    ["u003", "Laura"]
]);
```

Cada elemento contiene una clave y un valor.

### 2.2. Añadir elementos con set()

El método `set()` permite añadir una pareja clave-valor.

```javascript
const usuarios = new Map();

usuarios.set("u001", "Ana");
usuarios.set("u002", "Carlos");
usuarios.set("u003", "Laura");
```

Si utilizamos una clave que ya existe, el valor anterior será sustituido.

```javascript
usuarios.set("u001", "Marta");

console.log(usuarios.get("u001"));
```

Resultado:

```text
Marta
```

### 2.3. Consultar elementos con get()

Para recuperar un valor utilizamos `get()` indicando su clave.

```javascript
const usuarios = new Map();

usuarios.set("u001", "Ana");
usuarios.set("u002", "Carlos");

console.log(usuarios.get("u001"));
```

Resultado:

```text
Ana
```

Si la clave no existe, `get()` devuelve `undefined`.

### 2.4. Comprobar si existe una clave con has()

El método `has()` permite comprobar si una clave está almacenada.

```javascript
const usuarios = new Map();

usuarios.set("u001", "Ana");

console.log(usuarios.has("u001"));
console.log(usuarios.has("u005"));
```

Resultado:

```text
true
false
```

Este método devuelve un valor booleano.

### 2.5. Eliminar elementos con delete()

Para eliminar una pareja utilizamos `delete()`.

```javascript
const usuarios = new Map();

usuarios.set("u001", "Ana");
usuarios.set("u002", "Carlos");

usuarios.delete("u001");

console.log(usuarios.has("u001"));
```

Resultado:

```text
false
```

### 2.6. Conocer el tamaño con size

La propiedad `size` indica cuántas parejas contiene el `Map`.

```javascript
const usuarios = new Map();

usuarios.set("u001", "Ana");
usuarios.set("u002", "Carlos");
usuarios.set("u003", "Laura");

console.log(usuarios.size);
```

Resultado:

```text
3
```

### 2.7. Vaciar una colección con clear()

El método `clear()` elimina todos los elementos.

```javascript
const usuarios = new Map();

usuarios.set("u001", "Ana");
usuarios.set("u002", "Carlos");

usuarios.clear();

console.log(usuarios.size);
```

Resultado:

```text
0
```

---

## 3. Recorrer un Map

Podemos recorrer una colección `Map` utilizando un bucle `for...of`.

### 3.1. Recorrer claves y valores

```javascript
const usuarios = new Map([
    ["u001", "Ana"],
    ["u002", "Carlos"],
    ["u003", "Laura"]
]);

for (const [clave, valor] of usuarios) {
    console.log(clave, valor);
}
```

Resultado:

```text
u001 Ana
u002 Carlos
u003 Laura
```

Cada elemento se obtiene como una pareja formada por clave y valor.

### 3.2. Obtener solamente las claves

El método `keys()` devuelve un iterador con las claves.

```javascript
for (const clave of usuarios.keys()) {
    console.log(clave);
}
```

### 3.3. Obtener solamente los valores

El método `values()` devuelve un iterador con los valores.

```javascript
for (const valor of usuarios.values()) {
    console.log(valor);
}
```

### 3.4. Recorrer mediante forEach()

También podemos utilizar el método `forEach()`:

```javascript
usuarios.forEach((valor, clave) => {
    console.log(clave, valor);
});
```

**Importante:** en el `forEach()` de un `Map`, el primer parámetro es el valor y el segundo es la clave.

---

## 4. La colección Set

Un `Set` es una colección que almacena valores únicos.

Esto significa que no permite duplicados.

Por ejemplo, si intentamos guardar varias veces el mismo nombre, solamente se almacenará una aparición.

### 4.1. Crear un Set

```javascript
const nombres = new Set();
```

También podemos inicializarlo con valores:

```javascript
const nombres = new Set([
    "Ana",
    "Carlos",
    "Laura"
]);
```

### 4.2. Añadir elementos con add()

El método `add()` permite introducir nuevos valores.

```javascript
const nombres = new Set();

nombres.add("Ana");
nombres.add("Carlos");
nombres.add("Laura");
```

Si añadimos un valor que ya existe, no se crea un duplicado.

```javascript
nombres.add("Ana");
nombres.add("Ana");

console.log(nombres.size);
```

Resultado:

```text
1
```

### 4.3. Consultar elementos con has()

El método `has()` permite comprobar si un valor está presente.

```javascript
const nombres = new Set([
    "Ana",
    "Carlos",
    "Laura"
]);

console.log(nombres.has("Ana"));
console.log(nombres.has("Pedro"));
```

Resultado:

```text
true
false
```

### 4.4. Eliminar elementos con delete()

```javascript
const nombres = new Set([
    "Ana",
    "Carlos",
    "Laura"
]);

nombres.delete("Carlos");

console.log(nombres.has("Carlos"));
```

Resultado:

```text
false
```

### 4.5. Conocer el tamaño con size

```javascript
const nombres = new Set([
    "Ana",
    "Carlos",
    "Laura"
]);

console.log(nombres.size);
```

Resultado:

```text
3
```

### 4.6. Vaciar un Set con clear()

```javascript
const nombres = new Set([
    "Ana",
    "Carlos",
    "Laura"
]);

nombres.clear();

console.log(nombres.size);
```

Resultado:

```text
0
```

---

## 5. Recorrer un Set

Podemos recorrer los elementos de un `Set` utilizando `for...of`.

```javascript
const nombres = new Set([
    "Ana",
    "Carlos",
    "Laura"
]);

for (const nombre of nombres) {
    console.log(nombre);
}
```

Resultado:

```text
Ana
Carlos
Laura
```

También podemos utilizar `forEach()`:

```javascript
nombres.forEach(nombre => {
    console.log(nombre);
});
```

---

## 6. Eliminar duplicados de un array utilizando Set

Una de las aplicaciones más interesantes de `Set` es eliminar elementos repetidos de un array.

Imaginemos que recibimos esta lista:

```javascript
const numeros = [1, 2, 3, 2, 4, 1, 5, 3];
```

Si queremos eliminar los duplicados, podemos convertir el array en un `Set`:

```javascript
const numerosUnicos = new Set(numeros);
```

Ahora tenemos una colección sin valores repetidos.

Si necesitamos volver a obtener un array, utilizamos el operador de propagación:

```javascript
const resultado = [...numerosUnicos];

console.log(resultado);
```

Resultado:

```text
[1, 2, 3, 4, 5]
```

El operador `...` permite expandir los elementos de la colección dentro de un nuevo array.

---

## 7. Diferencias entre Map y Set

| Característica | Map | Set |
|---|---|---|
| Almacena | Claves y valores | Valores únicos |
| Permite duplicados | No repite claves | No repite valores |
| Añadir elementos | `set()` | `add()` |
| Consultar | `get()` | `has()` |
| Eliminar | `delete()` | `delete()` |
| Número de elementos | `size` | `size` |
| Vaciar | `clear()` | `clear()` |

### ¿Cuándo debemos utilizar cada uno?

Utilizaremos `Map` cuando necesitemos relacionar una clave con un valor.

Ejemplos:

- Identificador de usuario y nombre.
- Código de producto y precio.
- Matrícula y propietario de un vehículo.

Utilizaremos `Set` cuando necesitemos almacenar valores sin repetir.

Ejemplos:

- Lista de usuarios conectados.
- Códigos de producto únicos.
- Números de teléfono sin duplicados.

---

# 8. Ejercicios prácticos

## Ejercicio 1. Registro de usuarios con Map

Crea una colección `Map` llamada `usuarios`.

Debe contener inicialmente:

- `u001` → Ana.
- `u002` → Carlos.
- `u003` → Laura.

Realiza las siguientes operaciones:

1. Añade el usuario `u004` con el nombre Pedro.
2. Muestra el nombre asociado a `u002`.
3. Comprueba si existe el usuario `u005`.
4. Modifica el nombre de `u001` por Marta.
5. Elimina el usuario `u003`.
6. Muestra el número total de usuarios.
7. Recorre la colección mostrando todas las claves y valores.

## Ejercicio 2. Control de productos con Set

Crea un `Set` llamado `productos` con los siguientes códigos:

```javascript
"PROD01"
"PROD02"
"PROD03"
"PROD01"
"PROD02"
```

Realiza las siguientes operaciones:

1. Muestra el contenido de la colección.
2. Comprueba si existe `PROD03`.
3. Añade `PROD04`.
4. Intenta añadir nuevamente `PROD01`.
5. Elimina `PROD02`.
6. Muestra el número de elementos.

## Ejercicio 3. Eliminar números repetidos

Crea un array con los siguientes valores:

```javascript
[5, 8, 3, 5, 2, 8, 9, 3, 1, 2]
```

Realiza un programa que:

1. Muestre el array original.
2. Lo convierta en un `Set`.
3. Muestre el contenido del `Set`.
4. Convierta nuevamente el resultado en un array.
5. Muestre el array definitivo.

## Ejercicio 4. Gestión de notas con Map

Crea un `Map` llamado `notas` que almacene el nombre de varios alumnos y su nota.

Datos iniciales:

- Ana: 8.
- Carlos: 6.
- Laura: 9.
- Pedro: 5.

Realiza las siguientes operaciones:

1. Añade a Marta con una nota de 7.
2. Modifica la nota de Carlos a 8.
3. Comprueba si existe el alumno Laura.
4. Muestra todas las notas.
5. Muestra cuántos alumnos hay registrados.

## Ejercicio 5. Reto final: control de participantes

Desarrolla un pequeño programa para gestionar participantes en un evento.

Utiliza un `Set` para almacenar los nombres de los participantes.

El programa debe:

1. Registrar cinco participantes.
2. Intentar registrar dos participantes que ya existan.
3. Comprobar si un participante concreto está inscrito.
4. Eliminar a un participante.
5. Mostrar todos los participantes.
6. Mostrar el número total de participantes.

**Condición:** no se deben almacenar nombres duplicados.

---

# 9. Resumen de la sesión

- `Map` almacena parejas de clave y valor.
- `set()` permite añadir o actualizar una pareja.
- `get()` permite recuperar un valor.
- `has()` comprueba si existe una clave o un valor.
- `delete()` elimina elementos.
- `size` indica el número de elementos.
- `clear()` vacía la colección.
- `Set` almacena valores únicos.
- `add()` permite añadir elementos a un `Set`.
- Podemos utilizar `for...of` para recorrer ambas colecciones.
- Podemos convertir un `Set` en un array utilizando `[...]`.

# 10. Autoevaluación

1. ¿Qué diferencia principal existe entre `Map` y `Set`?
2. ¿Qué método utilizamos para añadir elementos a un `Map`?
3. ¿Qué método permite consultar un valor mediante su clave?
4. ¿Qué ocurre si añadimos dos veces la misma clave a un `Map`?
5. ¿Qué ocurre si añadimos dos veces el mismo valor a un `Set`?
6. ¿Qué propiedad permite conocer el número de elementos?
7. ¿Cómo podemos eliminar los duplicados de un array utilizando `Set`?
8. ¿Qué diferencia existe entre `get()` y `has()`?

