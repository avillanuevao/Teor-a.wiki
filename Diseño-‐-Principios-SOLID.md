* S: Single Responsability
* O: Open Close
* L: Liskov Substitution
* I: Interface Segregation
* D: Dependency Inversion

## Single Responsability

- **Cada clase tiene solo una función** o propósito. Si algo cambia, debe ser porque **su única responsabilidad** ha cambiado.
- Ejemplo: Un cajero en una tienda puede hacer varias tareas, pero todas están relacionadas con **atender al cliente**, no con otras áreas de la tienda como podría ser coser la ropa.
## Open Close

- **No modifiques** una clase existente. Si necesitas agregar algo nuevo, **extiéndela**.
	Modificación significa cambiar el código de una clase existente y extensión significa agregar una nueva funcionalidad.
- Ejemplo: En lugar de cambiar cómo funciona una clase, creamos una nueva parte que **se añade** a lo ya hecho.
	¿Cómo vamos a agregar una nueva funcionalidad sin tocar la clase? Por lo general, se hace con la ayuda de **interfaces, clases abstractas y herencia**. 
## Liskov Substitution

- Las clases hijas deben poder ser **sustituidas** por las clases padres sin romper el código.
- Ejemplo: Si tienes una clase "Animal" y una clase hija "Perro", **"Perro" debe funcionar como "Animal"** sin problemas.
- La clase **hija extiende el comportamiento** pero nunca lo reduce ni lo modifica.  

## Interface Segregation

- Es mejor tener **interfaces pequeñas y específicas** que una grande que haga de todo.
- Ejemplo: No hagas que una clase implemente cosas que **no va a usar**. No se debe obligar a los clientes a implementar una función que no necesitan. 
* De abajo a arriba -> a partir de la concreta.

## Dependency Inversion

- Las clases deben depender de **interfaces** o **abstracciones**, no de detalles concretos.
- Ejemplo: Esto hace que sea más fácil **cambiar o mejorar** partes del sistema sin romper otras. **Aumenta la escalabilidad de la aplicación**.