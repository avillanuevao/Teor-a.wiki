### Cohesión y Acoplamiento

- **Cohesión**: Alta cohesión significa que los elementos dentro de un módulo están estrechamente relacionados.
- **Acoplamiento**: Bajo acoplamiento significa que los módulos tienen pocas dependencias entre sí.

## Diseño Modular

No abiertos a la extensibilidad.

### Singleton

- **Motivación**: Compartir entre clases una única instancia en el sistema.
- **Intención**: Asegurar que una clase tenga una única instancia y proveer un punto de acceso global.
- **Problema que soluciona**: Evitar la creación de múltiples instancias de una clase, lo que puede llevar a inconsistencias y uso innecesario de recursos.

### Facade

- **Motivación**: Reducir el número de responsabilidades, reducir el acoplamiento.
- **Intención**: Proveer una interfaz unificada a un conjunto de interfaces de un subsistema definiendo una interfaz de más alto nivel que hace más fácil de usar el subsistema.
- **Problema que soluciona**: Simplificar la interacción con un sistema complejo, reduciendo el acoplamiento entre el sistema y sus clientes.

### Flyweight

- **Motivación**: Aumentar rendimiento, reducir memoria utilizada.
- **Intención**: Promocionar la compartición para soportar un gran número de objetos de grano fino eficientemente.
- **Problema que soluciona**: Reducir el uso de memoria cuando se manejan grandes cantidades de objetos similares.

### Adapter

- **Motivación**: Compatibilidad entre elementos incompatibles.
- **Intención**: Convertir la interfaz de una clase en otra interfaz que el cliente espera permitiendo trabajar clases conjuntamente que no podrían de otra manera por incompatibilidad de sus interfaces.
- **Problema que soluciona**: Permitir que clases con interfaces incompatibles trabajen juntas.

### Memento

- **Motivación**: Permite la existencia de versiones sin la necesidad de registrarlo.
- **Intención**: Sin violar la encapsulación capturar y externalizar el estado interno de un objeto de tal forma que el objeto puede ser restaurado a este estado después.
- **Problema que soluciona**: Permitir la restauración del estado de un objeto sin violar su encapsulación.

## Diseño Orientado a Objetos

Abiertos a la extensibilidad.

### Template Method

- **Intención**: Definir la estructura de un algoritmo en una operación, dejando que las subclases redefinan ciertos pasos del algoritmo sin cambiar su estructura.
- **Problema que soluciona**: Permitir la reutilización de la estructura de un algoritmo mientras se permite la personalización de ciertos pasos.

### Factory Method

- **Intención**: Particularización del método plantilla, con el objetivo de creación. Proporcionar una interfaz para crear familias de objetos.
- **Problema que soluciona**: Facilitar la creación de objetos sin especificar la clase concreta del objeto a crear.

### Composite

- **Intención**: Componer objetos en estructuras arbóreas para representar las jerarquías de todo-parte y permitir a los clientes tratar con objetos individuales y objetos compuestos uniformemente.
- **Problema que soluciona**: Facilitar el tratamiento uniforme de objetos individuales y compuestos.

### Proxy

- **Intención**: Proporcionar un sustituto o representante de otro objeto para controlar el acceso al mismo.
- **Problema que soluciona**: Controlar el acceso a un objeto, permitiendo realizar operaciones adicionales antes o después de acceder al objeto real.

### Iterator

- **Intención**: Proporcionar una forma de acceder secuencialmente a los elementos de una colección sin exponer su representación interna.
- **Problema que soluciona**: Facilitar la iteración sobre una colección sin exponer su estructura interna.

### State

- **Intención**: Permitir que un objeto altere su comportamiento cuando su estado interno cambia, pareciendo que el objeto ha cambiado su clase, pero es la misma clase y no desaparece su referencia, como pasaría con la herencia.
- **Problema que soluciona**: Facilitar el cambio de comportamiento de un objeto basado en su estado interno.

### Strategy

- **Intención**: Definir una familia de algoritmos, encapsulando cada uno y haciéndolos intercambiables, permitiendo al algoritmo variar de manera independiente del cliente que lo utilice.
- **Problema que soluciona**: Permitir la selección dinámica de algoritmos en tiempo de ejecución.

### Bridge

- **Intención**: Desacoplar una abstracción de su implementación de tal forma que las dos pueden variar independientemente.
- **Problema que soluciona**: Facilitar la evolución independiente de abstracciones e implementaciones.

### Visitor

- **Intención**: Representar operación a realizar sobre los elementos de una estructura de objetos, permitiendo definir nuevas operaciones sin cambiar las clases de los elementos sobre los que opera.
- **Problema que soluciona**: Facilitar la adición de nuevas operaciones a estructuras de objetos sin modificar sus clases.

### Observer

- **Intención**: Definir dependencia una a muchos, en ocasiones, entre objetos de tal forma que cuando un objeto cambia su estado, todos los objetos dependientes son notificados y actualizados automáticamente.
- **Problema que soluciona**: Facilitar la comunicación entre objetos cuando el estado de uno cambia.

### Decorator

- **Intención**: Agregar responsabilidades adicionales a un objeto dinámicamente, proveyendo una alternativa flexible a la subclasificación para extender la funcionalidad.
- **Problema que soluciona**: Permitir la adición dinámica de responsabilidades a objetos.

### Chain of Responsibility

- **Intención**: Evitar acoplar al emisor de una petición a su receptor, dando a más de un objeto la posibilidad de responder la petición. Se basa en encadenar los objetos receptores y pasar la petición a lo largo de la cadena hasta que es procesada por algún objeto.
- **Problema que soluciona**: Facilitar la gestión de peticiones sin acoplar el emisor a un receptor específico.

### Command

- **Intención**: Encapsular una petición como un objeto, permitiendo de este modo parametrizar clientes con diferentes peticiones, colas o solicitudes registradas, y apoyar las operaciones de hacer y deshacer.
- **Problema que soluciona**: Facilitar la parametrización de clientes con diferentes peticiones y la gestión de operaciones de hacer y deshacer.

### Interpreter

- **Intención**: Dado un lenguaje definir una representación de su gramática junto con un intérprete que utiliza la representación para interpretar secuencias del lenguaje.
- **Problema que soluciona**: Facilitar la interpretación de lenguajes definidos por gramáticas.

### Abstract Factory

- **Intención**: Proporcionar una interfaz para crear familias de objetos relacionados o dependientes entre sí sin tener que especificar su clase concreta.
- **Problema que soluciona**: Facilitar la creación de familias de objetos relacionados sin especificar sus clases concretas.

### Prototype

- **Intención**: Especificar las clases de los objetos a crear usando una instancia prototípica y crear nuevos objetos por copias de este prototipo. Alternativa al Abstract Factory.
- **Problema que soluciona**: Facilitar la creación de nuevos objetos mediante la clonación de prototipos.

### Builder

- **Intención**: Facilitar la construcción de objetos complejos paso a paso.
- **Problema que soluciona**: Permitir la creación de objetos complejos de manera controlada y flexible.

### Mediator

- **Intención**: Encapsular en un único objeto la manera en la que interactúan un conjunto de objetos. De esta manera se consigue promover un menor acoplamiento al evitar a los objetos referirse explícitamente unos a otros, así como permitir variar su interacción de forma independiente.
- **Problema que soluciona**: Facilitar la gestión de interacciones entre objetos, reduciendo el acoplamiento entre ellos.