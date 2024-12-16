El modelo 4+1 es un enfoque para diseñar sistemas de software complejos, dividiendo el diseño en cinco vistas complementarias que abordan diferentes aspectos del sistema. Estas vistas están relacionadas y permiten que distintos actores se centren en los aspectos más relevantes para sus necesidades.
## Vista Casos de Uso

- **Descripción**: Representa las necesidades y expectativas del usuario, mostrando cómo interactuarán con el sistema. Es la vista que conecta el sistema con los **requisitos funcionales** descritos en documentos como el **SRS** (Software Requirements Specification).
- **Propósito**: Sirve como una guía para definir los casos de uso y validar las funcionalidades del sistema. También incluye el diseño del HMI.
- **Depende de**: Los **requisitos de software** (SRS), que establecen qué debe hacer el sistema.
## Vista Despliegue

- **Descripción**: Define cómo se distribuirán físicamente los componentes del sistema en la infraestructura. Incluye detalles sobre servidores, nodos de red y dispositivos físicos donde se ejecutará el sistema.
- **Propósito**: Proporciona una representación del entorno de ejecución, asegurando que los componentes puedan interactuar de manera eficiente.
- **Depende de**:
    - **Vista de Casos de Uso**: Para asegurar que las decisiones de despliegue soporten los escenarios definidos.
    - **Diseño del Sistema (NAFv4)**: Para usar un modelo estandarizado que conecte las decisiones de infraestructura con el diseño del sistema.
## Vista Componentes

- **Descripción**: Muestra la estructura del sistema en términos de componentes lógicos, como módulos, bibliotecas, y servicios. Define cómo se implementan las funcionalidades y cómo interactúan los componentes entre sí.
- **Propósito**: Ayuda a los desarrolladores a comprender la arquitectura lógica y facilita el desarrollo del sistema.
- **Depende de**:
    - **Vista de Casos de Uso**: Para alinear los componentes con las funcionalidades requeridas.
    - **Vista de Despliegue**: Para garantizar que los componentes sean compatibles con el entorno físico.
## Vista Diseño

- **Descripción**: Presenta los aspectos más detallados de la arquitectura, como patrones de diseño, clases, estructuras de datos y algoritmos. Proporciona una perspectiva técnica más cercana a la implementación.
	- Use Cases Analysis
	- Mechanism
- **Propósito**: Proveer detalles técnicos que guíen el desarrollo, asegurando que el sistema sea eficiente y escalable.
- **Depende de**:
    - **Vista de Casos de Uso**: Para garantizar que el diseño soporte las funcionalidades esperadas.
    - **Vista de Componentes**: Para detallar cómo se implementarán los módulos lógicos.
    - **Vista de Proceso**: Para alinear el diseño con los flujos de ejecución y concurrencia.
## Vista Proceso

- **Descripción**: Muestra el comportamiento dinámico del sistema, enfocándose en los procesos en ejecución, la concurrencia, las comunicaciones y los flujos de datos entre componentes. Diagrama de secuencia de procesos.
- **Propósito**: Garantizar que el sistema funcione de manera eficiente bajo condiciones de ejecución reales, manejando concurrencia y sincronización.
- **Depende de**:
    - **Vista de Casos de Uso**: Para identificar los flujos de interacción y las operaciones clave.
    - **Vista de Despliegue**: Para garantizar que los procesos funcionen adecuadamente en el entorno físico.