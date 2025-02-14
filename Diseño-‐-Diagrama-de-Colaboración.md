El **diagrama de colaboración** es un tipo de diagrama de interacción en UML que muestra cómo los objetos dentro de un sistema interactúan entre sí a través del intercambio de mensajes. Se centra en la estructura organizativa de los objetos y en la comunicación entre ellos para lograr un objetivo específico.

## **¿Qué modelan los diagramas de colaboración?**

Estos diagramas modelan el **comportamiento dinámico** de un sistema, resaltando el flujo de mensajes intercambiados entre los objetos que participan en un caso de uso en particular. De esta manera, permiten visualizar la relación entre los objetos y la secuencia en la que ocurre la comunicación.

## **¿Qué expresan los diagramas de colaboración?**

Expresan la forma en que los objetos colaboran para realizar una función específica dentro del sistema. Para ello, incluyen:

- **Roles de objetos**: Representan los participantes de la comunicación.
- **Asociaciones**: Describen cómo los objetos están conectados entre sí y qué tipo de relación mantienen durante la ejecución del sistema.

De esta manera, estos diagramas permiten comprender cómo los objetos se organizan y colaboran para ejecutar una determinada funcionalidad.

## **Elementos del Diagrama de Colaboración**

### **1. Instancias (Objetos)**

Representan una entidad específica dentro del sistema, perteneciente a una clase determinada.

- Se representan con un **rectángulo** que contiene el nombre del objeto y su clase en el formato:  
    **nombreObjeto:nombreClase**

### **2. Enlaces**

Indican una relación entre las instancias, especificando su **navegabilidad y visibilidad**.

- Pueden representar una **relación cliente-servidor**, donde un objeto solicita una acción a otro.

### **3. Mensajes**

Representan la comunicación entre los objetos y se ilustran con **flechas etiquetadas**.

- Cada mensaje está vinculado a un enlace y tiene un **número secuencial**, que indica el orden en el que deben ejecutarse las interacciones.

## **Ejemplo: Agregar Registro de Persona**

### Ejemplo Agregar Registro de Persona

![](https://raw.githubusercontent.com/avillanuevao/Teor-a/refs/heads/main/Imagen/DiagramaColaboracion.png)