### ¿Qué es una librería?

Una **librería** es un conjunto de funciones, clases y otros recursos que los desarrolladores pueden usar para evitar tener que escribir código desde cero. En lugar de reinventar la rueda, los programadores pueden usar estas herramientas predefinidas para facilitar y acelerar el desarrollo de sus aplicaciones.

## Tipos de librerías

1. **Librerías estándar**: Estas vienen incluidas con el lenguaje de programación y ofrecen funcionalidades básicas. Por ejemplo, la biblioteca estándar de Python incluye funciones para manipular cadenas, realizar cálculos matemáticos, trabajar con archivos, etc.
    
2. **Librerías de terceros**: Son creadas por otros desarrolladores y están disponibles para su descarga. Ejemplos incluyen **NumPy** y **Pandas** en Python para análisis de datos, o **React** en JavaScript para construir interfaces de usuario.
    
3. **Frameworks**: Son más grandes y complejos que las librerías y proporcionan una estructura para el desarrollo de aplicaciones. Un framework puede incluir varias librerías, así como un conjunto de reglas y convenciones. Ejemplos son **Django** para Python o **Angular** para JavaScript.

### 1. Librerías Estáticas

- **Definición**: Una librería estática es un conjunto de archivos de código que se incluyen directamente en el ejecutable de un programa en el momento de la compilación. Esto significa que el código de la librería se copia al archivo final que se ejecuta.
    
- **Extensiones comunes**:
    
    - `.a` en Unix/Linux
    - `.lib` en Windows
- **Ventajas**:
    
    - **Rendimiento**: Dado que el código de la librería se incluye en el ejecutable, no se necesita carga adicional en tiempo de ejecución.
    - **Simplicidad de distribución**: Al ser un solo archivo ejecutable, es más fácil distribuir la aplicación.
- **Desventajas**:
    
    - **Tamaño del ejecutable**: Puede resultar en archivos más grandes, ya que cada programa que utiliza la librería incluye su propio código.
    - **Actualización**: Si se necesita actualizar la librería, se debe recompilar todos los programas que la utilizan.

### 2. Librerías Dinámicas

- **Definición**: Una librería dinámica se carga en memoria en tiempo de ejecución. Esto significa que el ejecutable no contiene el código de la librería, sino que hace referencia a ella.
    
- **Extensiones comunes**:
    
    - `.so` en Unix/Linux (Shared Object)
    - `.dll` en Windows (Dynamic Link Library)
- **Ventajas**:
    
    - **Menor tamaño del ejecutable**: El archivo ejecutable es más pequeño porque no incluye el código de la librería.
    - **Facilidad de actualización**: Puedes actualizar la librería sin necesidad de recompilar los programas que la utilizan, siempre que la interfaz (API) se mantenga compatible.
- **Desventajas**:
    
    - **Dependencias**: Es necesario asegurarse de que la librería esté presente en el sistema donde se ejecuta el programa. Esto puede generar problemas si no se encuentra la versión correcta.
    - **Rendimiento**: Puede haber una ligera penalización en el rendimiento debido a la carga de la librería en tiempo de ejecución.

## Prácticas diseño

### 1. **Encapsulamiento**

- Mantén la implementación interna oculta a los usuarios de la librería. Proporciona interfaces limpias y fáciles de usar a través de archivos de encabezado (`.hpp`) y evita exponer detalles innecesarios.

### 2. **Interfaz Clara y Consistente**

- Diseña una API que sea fácil de entender y usar. Utiliza nombres descriptivos para funciones y clases, y sigue un estilo de nomenclatura consistente.
- Documenta las funciones, parámetros y posibles errores en la interfaz.

### 3. **Separación de Responsabilidades**

- Aplica el principio de separación de responsabilidades (SRP) en el diseño de clases y módulos. Cada clase o módulo debe tener una única responsabilidad y hacerla bien.

### 4. **Uso de Espacios de Nombres**

- Utiliza espacios de nombres para evitar colisiones de nombres, especialmente en librerías grandes. Esto ayuda a organizar el código y a diferenciar entre diferentes componentes.

### 5. **Control de Errores**

- Implementa un manejo de errores claro y coherente. Utiliza excepciones o códigos de error según el contexto y asegúrate de documentar cómo se deben manejar.

### 6. **Pruebas Automatizadas**

- Incluye pruebas unitarias y de integración para garantizar que tu librería funcione como se espera. Esto ayuda a identificar problemas antes de que lleguen a producción.

### 7. **Evitar Efectos Secundarios**

- Diseña funciones puras que no alteren el estado del programa globalmente. Esto hace que tu código sea más predecible y fácil de depurar.

### 8. **Uso de Plantillas y Generics**

- Cuando sea apropiado, utiliza plantillas para crear funciones y clases genéricas. Esto promueve la reutilización del código y reduce la duplicación.

### 9. **Documentación**

- Mantén una documentación clara y accesible para tu librería. Incluye ejemplos de uso, descripciones de las funciones, y guía de instalación. Esto facilita el uso y la adopción de la librería por otros desarrolladores.

### 10. **Versionado de la API**

- Implementa un sistema de versionado para tu librería para manejar cambios en la API. Asegúrate de que las versiones anteriores sean compatibles, si es posible, para no romper el código existente de los usuarios.

### 11. **Optimización Razonable**

- Optimiza el rendimiento solo cuando sea necesario. La legibilidad y mantenibilidad del código son más importantes que las optimizaciones prematuras.

### 12. **Modularidad**

- Diseña tu librería de manera modular, dividiéndola en componentes independientes que puedan ser desarrollados, probados y mantenidos por separado.

### 13. **Consistencia**

- Mantén un estilo de código consistente en toda la librería. Esto incluye indentación, espaciado, uso de comentarios y estructura de archivos.

### 14. **Cuidado con las Dependencias**

- Limita las dependencias externas siempre que sea posible. Esto no solo reduce el tamaño de la librería, sino que también minimiza problemas de compatibilidad.

### 15. **Feedback de los Usuarios**

- Escucha el feedback de los usuarios de la librería. Esto te ayudará a identificar áreas de mejora y a ajustar el diseño según las necesidades reales de los desarrolladores que la usan.