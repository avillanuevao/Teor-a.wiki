### ¿Qué es un **Caso de Uso**? 
Secuencia de acciones con resultado observable de interés para el usuario. 
### ¿Qué hace un **controlador**? 
Se encarga de ejecutar el caso de uso.
### ¿Qué pasos se han de seguir para realizar un correcto diseño?

1. Identificar casos de uso existentes.
2. Evitar pensar en la implementación, tecnología, etc.
3. Rellenar la plantilla de especificaciones, con el objetivo de desgranar la secuencia de acciones.
4. Implementar el diagrama de casos de uso.
5. Implementar el diagrama de arquitectura.
6. Implementar el diagrama de secuencia.

#### Plantilla de especificaciones

|                                              |                                              |
| -------------------------------------------- | -------------------------------------------- |
| Identificador del Caso de Uso                |                                              |
| Nombre                                       | Registrarse                                  |
| Descripción                                  |                                              |
| Actores                                      | Usuario                                      |
| Secuencia Normal                             |                                              |
| Actor                                        | Software                                     |
| 1.  El usuario indica que quiere registrarse |                                              |
|                                              | 2. Solicita al usuario los siguientes datos… |
| 3. El usuario provee los datos               |                                              |
|                                              | 4. Valida la información ingresada.          |
|                                              | 5. Almacena los datos.                       |
|                                              | 6. Muestra un mensaje.                       |
| Excepciones                                  | Software                                     |
|                                              |                                              |
| Casos de Uso relacionados                    |                                              |
| Precondición                                 |                                              |
| Post condición                               |                                              |
#### Diagrama de casos de uso

![](https://raw.githubusercontent.com/avillanuevao/Teor-a/refs/heads/main/Imagen/Pasted%20image%2020240802090928.png)

include: Implica que siempre que se ejecuta un caso de uso otro también como consecuencia.

extend: Implica que siempre que se hace ejecuta un caso de uso puede que se ejecute o no otro como consecuencia.

#### Diagrama de arquitectura

![](https://raw.githubusercontent.com/avillanuevao/Teor-a/refs/heads/main/Imagen/Pasted%20image%2020240802091033.png)


En las vistas conviene hacer interfaces, para evitar que el controlador contenga la tecnología.


#### Diagrama de secuencia

![](https://raw.githubusercontent.com/avillanuevao/Teor-a/refs/heads/main/Imagen/Pasted%20image%2020240802091806.png)