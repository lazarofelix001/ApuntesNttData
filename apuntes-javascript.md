# 📘 Apuntes JavaScript — Strings, Math, Números y Objetos

---

## 1. Métodos de Strings (Cadenas de texto)

### Eliminar espacios en blanco

```js
producto.trimStart()   // Elimina espacios al inicio
producto.trimEnd()     // Elimina espacios al final
producto.trim()        // Elimina espacios en ambos lados
producto.trim().length // Longitud sin contar espacios

// También se pueden encadenar métodos:
producto.trimStart().trimEnd()
// Sintaxis encadenada: nombre.metodo1().metodo2()
```

### Reemplazar texto

```js
const producto = 'Monitor 20 Pulgadas';

producto.replace("20", "24")         // → 'Monitor 24 Pulgadas'
producto.replace('Pulgadas', '"')    // → 'Monitor 20 "'
```

### Extraer parte de una cadena

```js
// slice(inicio, fin) — si inicio > fin, no funciona
producto.slice(0, 10)   // Desde posición 0 hasta la 10
producto.slice(8)       // Desde posición 8 hasta el final

// substring(inicio, fin) — si fin < inicio, los voltea automáticamente
producto.substring(0, 10)
```

### Obtener un carácter

```js
nombre.charAt(0)   // Devuelve el carácter en la posición 0
```

### Repetir una cadena

```js
const producto = 'Monitor 24 pulgadas ';
const texto = 'en Promoción '.repeat(3);

producto.repeat(3)     // Repite 3 veces
producto.repeat(2.2)   // Redondea a entero → repite 2 veces
console.log(`${producto} ${texto} !!!`);
```

### Cambiar mayúsculas / minúsculas

```js
producto.toUpperCase()   // TODO EN MAYÚSCULAS
producto.toLowerCase()   // todo en minúsculas
```

### Convertir a string

```js
const cantidad = 200;
cantidad.toString()   // Convierte el número a string
```

---

## 2. Objeto Math

`Math` es parte de la ventana global de JavaScript y ofrece operaciones matemáticas útiles.

```js
Math.PI              // Número Pi (3.14159...)
Math.round(2.5)      // Redondeo normal → 3
Math.ceil(2.2)       // Redondea hacia arriba → 3
Math.floor(2.8)      // Redondea hacia abajo → 2
Math.sqrt(144)       // Raíz cuadrada → 12
Math.abs(-300)       // Valor absoluto → 300
Math.pow(8, 3)       // Potencia: 8³ → 512
Math.min(3,5,1,2,9)  // Mínimo → 1
Math.max(4,1,21,15)  // Máximo → 21
Math.random()        // Número aleatorio entre 0 y 1

// Aleatorio dentro de un rango (ej: 0 a 29):
Math.floor(Math.random() * 30)
```

---

## 3. Números

### Convertir entre tipos

```js
Number.parseInt(numero1)    // String → Número entero
Number.parseFloat(numero2)  // String → Número con decimales
numero4.toString()          // Número → String
```

### Verificar tipo

```js
Number.isInteger(numero4)   // ¿Es entero? → true/false
typeof numero1              // Devuelve el tipo: "number", "string", etc.
```

### Comparaciones

```js
numero1 == numero3    // Igual (solo valor)
numero1 === numero2   // Estrictamente igual (valor Y tipo de dato)
numero1 != numero3    // Diferente
```

### Operadores de incremento

```js
// Postfijo: devuelve el valor ANTES de incrementar
x++

// Prefijo: devuelve el valor DESPUÉS de incrementar
++x
```

---

## 4. Objetos

### Declarar un objeto

```js
const producto = {
    nombre: "Monitor 20 pulgadas",
    precio: 30,
    disponible: true,   // La coma entre propiedades es obligatoria
}
```

### Acceder a propiedades

```js
producto.nombre        // Sintaxis de punto (la más común)
producto['nombre']     // Sintaxis de corchetes
```

### Añadir y eliminar propiedades

```js
producto.imagen = "image.jpg"   // Añadir
delete producto.nombre          // Eliminar
```

### Desestructuración (destructuring)

```js
// Forma tradicional:
const nombre = producto.nombre;

// Desestructuración (moderna):
const { nombre } = producto;

// Múltiples a la vez:
const { nombre, precio } = producto;
```

### Objetos anidados

```js
const producto = {
    nombre: "Monitor 20 pulgadas",
    precio: 30,
    disponible: true,
    informacion: {
        peso: '1kg',
        medida: '1m'
    }
}

producto.informacion         // Accede al objeto interno
producto.informacion.peso    // Accede a una propiedad del objeto interno

// Desestructuración de objetos anidados:
const { nombre, informacion, informacion: { peso, medida } } = producto;
```

### Modo estricto

```js
"use strict";   // Se coloca al inicio del archivo
// Activa reglas más estrictas de JavaScript y previene errores silenciosos
```

### Congelar y sellar objetos

```js
// freeze: no permite modificar, añadir ni eliminar propiedades
Object.freeze(producto);
Object.isFrozen(producto)   // Comprueba si está congelado → true/false

// seal: no permite añadir ni eliminar, PERO sí modificar valores
Object.seal(producto);
Object.isSealed(producto)   // Comprueba si está sellado → true/false
```

### Combinar objetos

```js
// Con assign (el primer objeto recibe las propiedades del segundo):
Object.assign(producto, medidas);

// Crear un objeto nuevo combinando dos:
const resultado = Object.assign(producto, medidas);

// Con Spread Operator (forma moderna y recomendada):
const resultado = { ...producto, ...medidas };
```

### La palabra `this`

```js
const producto = {
    nombre: "Monitor 20 pulgadas",
    precio: 30,
    mostrarInfo: function() {
        return `El Producto: ${this.nombre} tiene un precio de ${this.precio}`;
    }
}

producto.mostrarInfo();   // → "El Producto: Monitor 20 pulgadas tiene un precio de 30"
```

### Iteradores de objetos

```js
const producto = {
    nombre: "Monitor 20 pulgadas",
    precio: 30,
    disponible: true
}

Object.keys(producto)     // → ["nombre", "precio", "disponible"] (array de claves)
Object.values(producto)   // → ["Monitor 20 pulgadas", 30, true] (array de valores)
Object.entries(producto)  // → [["nombre", "Monitor..."], ["precio", 30], ...] (matriz)
```

---

> 💡 **Recuerda:** Los métodos se pueden encadenar usando la sintaxis `nombre.metodo1().metodo2()`
