* Asociación
* Herencia o Generalización
* Dependencia
* Agregación
* Composición

## Relaciones
### 1. Asociación

La **asociación** es una relación estructural que indica que un objeto de una clase está conectado a uno o más objetos de otra clase. Representa un vínculo semántico entre las clases, pero no implica propiedad ni control sobre la otra clase.

- **Cardinalidad**: la asociación puede tener cardinalidades (por ejemplo, uno a uno, uno a muchos, etc.).
- **Ejemplo**: Un objeto de la clase `Persona` puede estar asociado con varios objetos de la clase `Carro` (una persona puede poseer varios carros).

En UML se dibuja como una línea simple entre dos clases.

### 2. Herencia (Generalización)

La **herencia** o **generalización** es una relación que indica que una clase (subclase) hereda los atributos y comportamientos de otra clase (superclase). La subclase puede extender o sobrescribir el comportamiento de la superclase.

- **Ejemplo**: Una clase `Animal` puede ser la superclase de `Perro` y `Gato`. Ambas subclases heredan los atributos de `Animal`, como `nombre` y `edad`, pero pueden agregar o modificar comportamientos.

En UML se dibuja como una línea con una flecha hueca hacia la superclase.

### 3. Implementación

La **implementación** es una relación entre una clase concreta y una interfaz. Indica que la clase proporciona una implementación de los métodos definidos en la interfaz.

- **Ejemplo**: Si existe una interfaz `Volador`, una clase `Ave` puede implementar esta interfaz, lo que significa que `Ave` debe proporcionar la funcionalidad para volar definida en `Volador`.

En UML se dibuja como una línea discontinua con una flecha hueca desde la clase hacia la interfaz.

### 4. Dependencia

La **dependencia** indica que una clase utiliza o depende temporalmente de otra para llevar a cabo su funcionamiento, pero no es una relación permanente o fuerte. Suele ser una relación de corto plazo en la que un objeto usa a otro como parte de su comportamiento.

- **Ejemplo**: Una clase `Empleado` puede depender de una clase `Reporte` para generar un informe en un momento determinado, pero no tiene una relación permanente con ella.

En UML se dibuja como una línea discontinua con una flecha sólida desde la clase que depende hacia la clase de la que depende.

### 5. Agregación

La **agregación** es una forma más débil de la composición (ver abajo). Indica una relación de "todo/parte", donde una clase contiene o agrupa objetos de otra clase, pero esos objetos pueden existir independientemente del contenedor.

- **Ejemplo**: Una clase `Departamento` puede contener varios objetos `Empleado`, pero si el departamento deja de existir, los empleados continúan existiendo.

En UML se dibuja como una línea con un rombo vacío en el extremo del contenedor (el "todo").

### 6. Composición

La **composición** es una forma más fuerte de agregación. Implica una relación de "todo/parte" donde las partes no pueden existir independientemente del todo. Si el todo se destruye, las partes también se destruyen.

- **Ejemplo**: Una clase `Casa` puede contener varias instancias de `Habitación`, pero si la casa es destruida, las habitaciones no pueden existir por separado.

En UML se dibuja como una línea con un rombo sólido en el extremo del contenedor.

## Resumen

Podemos clasificar las relaciones entre las clases de en dos grandes grupos:

+ **Herencia**. Ambas clases son del mismo tipo. Responde a la pregunta "¿Soy un?".
+ **Tiempo y Visibilidad**. Tenemos dos clases diferentes que trabajan en conjunto.
	* **Uso**: corta en el tiempo, de usar y tirar. Ej: Usar un bolígrafo en un banco.
	* **Asociación**: más duradera en el tiempo y pública. Ej: la relación con el portátil del trabajo.
	* **Agregación**: relación durante todo el tiempo de vida del objeto y públicas, porque el objeto agregado se puede quitar y se puede reemplazar por otro, además de compartirse. Ej: Un jugador de un equipo de fútbol, que también puede estar en un equipo de baloncesto.
	* **Composición**: relación durante todo el tiempo de vida del objeto y privada. Usa el principio de ocultación de información. Ej: el corazón.
Para diferenciar entre Composición y Agregación me puedo hacer la pregunta:
¿Lo que tengo lo puede ver otra persona?
+ Si -> Agregación
+ No -> Composición

La mayoría de las herencias se pueden transformar en una *agregación* o *composición*.

## Extend VS Include

En UML, "extend" y "include" son relaciones utilizadas para modelar la estructura y el comportamiento de un sistema. Aquí está la diferencia entre ambas:

1. **Extend (Extender)**:
    - En UML, "extend" es una relación entre casos de uso que indica que un caso de uso (extendido) puede añadir comportamiento opcional a otro caso de uso base.
    - Se utiliza cuando un caso de uso (extendido) es una variación o una extensión del caso de uso base y solo se activa bajo ciertas condiciones.
    - Se representa con una flecha punteada que se extiende desde el caso de uso extendido hacia el caso de uso base, etiquetada con la palabra "extend" en la línea de conexión.
2. **Include (Incluir)**:
    - "Include", por otro lado, es una relación que indica que un caso de uso incluye otro caso de uso. Esto significa que el comportamiento del caso de uso incluido es necesario para la realización del caso de uso que lo incluye.
    - Se utiliza cuando hay una relación de dependencia entre dos casos de uso, donde uno es más general (caso de uso base) y el otro es más específico (caso de uso incluido).
    - Se representa con una flecha continua desde el caso de uso que incluye hacia el caso de uso incluido, etiquetada con la palabra "include" en la línea de conexión.