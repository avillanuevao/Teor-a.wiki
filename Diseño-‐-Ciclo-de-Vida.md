## Ciclo de vida

Flujo NO lineal.
{Desarrollo -> Flujo iterativo e incremental}.

```
Requisitos -> Análisis -> { Diseño -> Implementación -> Test }-> Despliegue -> Validación -> Mantenimiento del producto
```

### Requisitos

* **Requisitos del Sistema.**

INPUT: Cliente
OUTPUT: Documentos de Requisitos del Sistema, Diseño del Sistema (NAF4)

Esta fase es la toma de contacto del Jefe de SW y Analistas con el Cliente. 
Se extraen los requisitos del sistema y posteriormente se sintetizan en requisitos software. 
Estos requisitos estarán en un documento de requisitos SSS y SSDD. 
El equipo de desarrollo no suele participar en esta actividad.

* **Requisitos de Software.**

INPUT:  Documentos de Requisitos del Sistema, Diseño del Sistema
OUTPUT: Documento SRS (Software Requirements Specifications)

Se realiza el documento de Requisitos Software sintetizando los requisitos del Sistema y traduciendolo a Casos de Uso. Esta funcionalidad estará dividida en paquetes funcionales. 

Un Caso de Uso se traduce como un Input al Software a través de un actor (sea una persona, un subsistema o el propio sistema), seguido de un procesamiento de ese Input que produce un resultado observable y de interés para los actores del sistema.

### Análisis

* **De Casos de Uso.**

INPUT: Documento SRS 
OUTPUT: Especificaciones de Casos de Uso, Diagramas de Casos de Uso, Diseño HMI

Estos Casos de Uso tienen que tener una Especificación de Caso de Uso asociada la cual requiere de un Analista que redacte esas especificaciones acorde a una template que le servirá de hoja de ruta. La especificación determina el comportamiento del Caso de Uso y este puede ser reflejado en formato texto, en diagramas de Actividad, Contexto, Secuencia, etc. 
Esas especificaciones se pueden redactar en EA quedando así registradas en los comentarios de los propios Casos de Uso.

* **De Arquitectura.**

INPUT: Documento SRS, Diseño del Sistema
OUTPUT: Diseño de la Arquitectura SW, Diagramas de Procesos

En esta fase los que tienen expertis en Arquitectura y en desarrollo de proyectos deciden que arquitectura va más acorde al sistema que se quiera desarrollar viendo su naturaleza y necesidades.

El diseño y propuestas de esta arquitectura se desarrollará en EA bajo un framework de trabajo que estructurará el diseño. Este diseño se podrá ampliar en función de las necesidades del proyecto y será genérico, sin especificar componentes del propio proyecto. Esto se hace genérico por la oportunidad de poder usar la arquitectura para otro tipo de productos que surjan dentro de la empresa.

* **De Integración.**

INPUT: Subsistema, ICD (Interface Control Document)
OUTPUT: POC, Diagramas de procesos de subsistema

El objetivo en esta tarea es analizar la interfaz y el protocolo de comunicaciones de un subsistema con el propio software que se va a desarrollar. Esto puede conllevar la implementación de una POC adhoc para validar la integración, protocolos, comunicaciones, etc. Los diagramas de conectividad y secuencia irán acordes a un framework de trabajo en EA.

* **De Tecnologías.**

INPUT: Propósito de la tecnología, Arquitectura SW, Sistema
OUTPUT: POC, PPT, Pruebas de Performance

De las diversas necesidades del proyecto y de las decisiones de Arquitectura se tendrá que investigar y estudiar las tecnologías que se decidan utilizar, viendo su viabilidad, performance y una serie de directrices dependientes de la naturaleza del proyecto.

Para ello se realizará una POC (Proof of Concept) en la que se demuestre el buen funcionamiento y la viabilidad de esa tecnología, seguido de una presentación con capturas de pantalla y una explicación clara y concisa expuesta al equipo de desarrollo y al Arquitecto de SW.

* **De Diseño de Componentes.**

INPUT: Diseño del Sistema, Arquitectura SW
OUTPUT: Diagramas de Componentes SW

El diseño de Componentes está asociado al software (ejecutables, librerías, etc) que va a correr en los dispositivos hardware y cómo se van a comunicar entre ellos.

Este diseño va fuertemente acoplado al Análisis de Arquitectura realizado previamente. En esta fase se establece un diseño orientado al proyecto en si, con todas sus variantes que pueda surgir (VCI,VCZ,ATV,LAV,etc)

Este Diseño debe aportar la información necesaria para el proceso de Despliegue del Software en los equipos.

* **De Diseño de Despliegue.**

### Diseño

* **De Casos de Uso.**

INPUT: Arquitectura SW, Especificaciones CU
OUTPUT: Diagramas de Clases, Mecanismos, Patrones

En esta fase se realizan los diagramas de clases, secuencia, actividad, etc correspondientes aplicando un framework de trabajo. Estos diagramas siempre tienen una trazabilidad hacia un Caso de Uso, por lo tanto, estos diagramas estarán divididos en Casos de Uso. 

En el caso de aplicar soluciones generales que pueda afectar a N funcionalidades se tratará de un mecanismo genérico que deberá tener un diseño.

El objetivo del DIseño en todo caso es facilitar la Implementación del Caso de Uso o funcionalidades en cuestión al programador y por otro lado generar documentación del proyecto. Este diseño puede ser variable en función de la inexperiencia en el problema en cuestión. Es un proceso heurístico que debería ir necesitando menos iteraciones de diseño a medida que el proyecto avanza. Por eso el desarrollo de software debe ser iterativo e incremental, nunca lineal.

### Implementación

* **De Casos de Uso.**

INPUT: Diseño de Casos de Uso
OUTPUT: Distintas versiones del SW

Una tarea de Implementación va siempre acompañada por una acción de DISEÑO de lo que se va a hacer. Si el diseño no es correcto a la hora de implementar se ITERA y/o se INCREMENTA hasta conseguir la solución deseada.

* **De Test Unitarios.**

INPUT: Función
OUTPUT: Test Unitario

Se realizará bajo un framework de pruebas, en nuestro caso con GTEST. 

### Test

* **De Regresión.**

INPUT: Implementación de Caso de Uso, Procedimiento de Pruebas , TAG
OUTPUT: Informe de Resultados de los Tests, TAG

Los Testers desarrollan Test, Mockups o lo necesario para probar de manera AUTOMÁTICA la funcionalidad del Software. Cada Caso de Uso debe ser probado integralmente de manera individual. Este proceso puede ir acoplado a un sistema de integración continua. 

El Documento y las pruebas a realizar deberían estar procedimentadas.

* **De Integración.**

INPUT: RELEASE_CADIDATE,TAG, Procedimiento de Pruebas
OUTPUT: Informe de resultado de los Tests

El procedimiento es similar a los tests de regresión pero probando una cadena de ejecuciones de Casos de Uso que provoquen un resultado específico. Esto está próximo a las pruebas de Sistema, sin embargo, puede ser provado sin el sistema a través de pruebas automáticas, mockups, etc. También podría ir en un sistema de Integración Continua.

* **De Laboratorio.**

INPUT: RELEASE_CADIDATE, TAG, ...
OUTPUT: Informe de resultados de los Tests, performance, comunicaciones, ...

Los Tests de Laboratorio dependerán del subsistema que se quiera probar. Se desplegará una versión específica y se hará un reporte de lo que se obtenga en la prueba.

### Despliegue

* **Pruebas de Configuración.**

* **Pruebas de Comunicaciones.**

* **Despliegue de SW en Sistema.**

INPUT: Software del Sistema con versión (TAG)
OUTPUT: Sistema con software desplegado

* **Configuración de Sistemas.**

INPUT: Diseño de Componentes
OUTPUT: SIstema Configurado

En ocasiones los sistemas necesitas configuraciones a nivel de Sistema Operativo, configuración de IPs, puertos, o cualquier otro tipo de configuración que es necesario para que la aplicación funcione correctamente y se comunique con los subsistemas. 

Esta tarea normalmente implica a alguien con conocimiento de redes y del sistema software en general

* **Automatización de Despliegues.**

INPUT: Diseño de Componentes
OUTPUT: Scripts o programas de despliegue automáticos

### Validación

* **Pruebas de Integración de Sistemas.**
* **Pruebas de Campo.**
* **Demostraciones al Cliente.**

### Mantenimiento del producto

Mayor duración. Soporte de hasta 30 años.
Perdida de equipo.


