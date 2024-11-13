No basta con escribir código correctamente. El código debe limpiarse con el
tiempo.
**Norma:** Entregar el código más limpio de lo que lo hemos recibido.
## Funciones

1. **Funciones de Tamaño Reducido:**  
    La primera regla de las funciones es que deben ser de tamaño reducido. Las funciones deben tener una longitud aproximada de 20 líneas.
    
2. **Simplicidad en la Funcionalidad:**  
    Las funciones sólo deben hacer una cosa. Las funciones que hacen una sola cosa no se pueden dividir en secciones.
    
3. **Nombres Descriptivos para Funciones Concretas:**  
    Cuanto más reducida y concreta sea una función, más sencillo será elegir un nombre descriptivo.
    
4. **Limitar el Número de Argumentos:**  
    Las funciones que aceptan argumentos variables pueden ser monádicas, diádicas o incluso triádicas, pero sería un error asignar más argumentos.
    
5. **Funciones con Responsabilidades Claras:**  
    Las funciones deben hacer algo o responder a algo, pero no ambas cosas. Los efectos secundarios son mentiras. Su función promete hacer una cosa, pero también hace otras cosas ocultas.
    
6. **Evitar Argumentos de Salida:**  
    Por lo general, los argumentos de salida deben evitarse. Si su función tiene que cambiar el estado de un elemento, haga que cambie el estado de su objeto contenedor.
    
7. **Separar el Manejo de Errores:**  
    Los bloques try/catch no son atractivos por naturaleza. Confunden la estructura del código y mezclan el procesamiento de errores con el normal. Por ello, conviene extraer el cuerpo de los bloques try y catch en funciones individuales. Las funciones sólo deben hacer una cosa y el procesamiento de errores es un ejemplo.
    
8. **Uso Restringido de Instrucciones de Control:**  
    Sólo debe haber una instrucción return en una función, que no debe haber instrucciones break o continue en un bucle y nunca, bajo ningún concepto, debe haber instrucciones goto.
    
9. **Ventajas de las Excepciones sobre Códigos de Error:**  
    Al usar excepciones en lugar de códigos de error, las nuevas excepciones son derivaciones de la clase de la excepción. Se pueden añadir sin necesidad de volver a compilar o implementar.
    
10. **Problemas de la Duplicación de Código:**  
    La duplicación es un problema ya que aumenta el tamaño del código y requerirá una modificación cuádruple si alguna vez cambia el algoritmo. También se cuadriplica el riesgo de errores.

## Comentarios 
Siempre que escriba un comentario, debe hacer un gesto de desaprobación y sentir su incapacidad para expresarse. **Sólo el código puede contar lo que hace.**

1. **Comentarios de calidad**
	- **Legales:** Comentarios de derechos de autor son necesarios y deben incluirse al inicio de cada archivo.
	- **Informativos:** El comentario nos indica que hace la expresión regular. Hubiera resultado mejor y más claro si el código se hubiera cambiado a una clase especial. De ese modo el comentario habría sido superfluo.
	- **Intención:** En ocasiones, un comentario es algo más que información útil sobre la implementación y proporciona la intención de una decisión.
	- **Clarificación:** Cuando forma parte de una biblioteca estándar o de código que no se puede alterar, un comentario aclarativo puede ser muy útil.
	- **TODO:** Son tareas que el programador piensa que debería haber hecho pero que no es así.
	- **Amplificación:** Se puede usar un comentario para amplificar la importancia de algo que, en caso contrario, parecería irrelevante.
1. **Comentarios incorrectos**
	- **Balbucear:** Si decide escribir un comentario, tómese el tiempo necesario para asegurarse de que sea el mejor que puede redactar.
	- **Redudante:** Comentario de encabezado totalmente redundante. Seguramente se tarde más en leer que el propio código.
	- **Confusos:** En ocasiones, a pesar de las buenas intenciones, un programador realiza una afirmación en sus comentarios que no es del todo precisa.
	- **Obligatorios:** Es una locura tener una regla que afirme que todas las funciones deben tener un javadoc o que todas las variables deben tener un comentario. Este tipo de comentarios ensucian el código y generan confusión y desorganización.
	- **Periódicos:** En ocasiones, se añade un comentario al inicio de un módulo cada vez que se edita. Estos comentarios acumulan una especie de registro de todos los cambios realizados. He visto módulos con decenas de páginas con estas entradas.
	- **Sobrantes:** En ocasiones vemos comentarios que simplemente sobran. Restan importancia a lo evidente y no ofrecen información nueva.
	- **Llave de cierre:** Aunque pueda tener sentido en funciones extensas con estructuras anidadas, únicamente estorba a las funciones encapsuladas y de pequeño tamaño que nos gustan. Por ello, si siente el deseo de marcar sus llaves de cierre, pruebe a reducir el tamaño de sus funciones.
	- **Asignaciones y menciones:** Los sistemas de control de código fuente recuerdan a la perfección quién ha añadido qué y cuándo. No es necesario plagar el código con menciones.
	- **Código comentado:** No hay nada más odioso que el código comentado. ¡No lo haga!
	- **Información no local:** Si tiene que escribir un comentario, asegúrese de que describa el código que le rodea. No ofrezca información global del sistema en el contexto de un comentario local.
	- **Demasiada información:** No incluya en sus comentarios interesantes reflexiones históricas ni irrelevantes descripciones de detalles.
	- **Conexiones no evidentes:** La conexión entre un comentario y el código que describe debe ser evidente. Es una lástima que un comentario requiera su propia explicación.
	- **Encabezados de función:** Las funciones breves apenas requieren explicación. Un nombre bien elegido para una función que hace una cosa suele ser mejor que un encabezado de comentario.
	
## Formato

1. **Establecimiento de Reglas en el Trabajo en Equipo:**  
    Si trabaja en equipo, debe acordar una serie de reglas que todos los miembros deben cumplir. También es muy útil usar una herramienta automatizada que se encargue de aplicar las reglas.
    
2. **Separación de Pensamientos con Líneas en Blanco:**  
    Cada grupo de líneas representa un pensamiento completo. Estos pensamientos deben separarse mediante líneas en blanco. Hay líneas en blanco que separan la declaración del paquete, las importaciones y las funciones. Cada línea en blanco es una pista visual que identifica un nuevo concepto independiente.
    
3. **Declaración Aproximada de Variables:**  
    Las variables deben declararse de la forma más aproximada a su uso.
    
4. **Regla de las Tijeras en C++:**  
    En C++ suele aplicarse la denominada regla de las tijeras, que sitúa todas las variables de instancia en la parte inferior.
    
5. **Proximidad Vertical de Funciones Relacionadas:**  
    Si una función invoca otra, deben estar verticalmente próximas, y la función de invocación debe estar por encima de la invocada siempre que sea posible.
    
6. **Afinidad entre Conceptos de Código:**  
    Determinados conceptos de código deben estar próximos a otros. Esta afinidad se puede basar en una dependencia directa, como cuando una función invoca a otra, o cuando usa una variable. Pero hay otras causas de afinidad. Puede generarse porque un grupo de funciones realice una operación similar.
    
7. **Jerarquía de Importancia en la Presentación de Conceptos:**  
    Esperamos que los conceptos más importantes aparezcan antes y que se expresen con la menor cantidad de detalles sobrantes. Esperamos que los detalles de nivel inferior sean los últimos. De este modo, podemos ojear los archivos de código y captar el mensaje en las primeras funciones sin necesidad de sumergirnos en los detalles.
    
8. **Límites de Longitud de Línea:**  
    El antiguo límite Hollerith de 80 es un tanto arbitrario y no me opongo a líneas que tienen 100 o incluso 120, pero no más.


## Objetos y estructuras de datos

1. **Privacidad de las Variables:**  
    Hay una razón para que las variables sean privadas. ¿Por qué tantos programadores añaden automáticamente métodos de establecimiento y recuperación que muestran sus variables privadas como si fueran públicas?
    
2. **Interfaces Abstractas en Clases:**  
    Una clase no fuerza sus variables a través de métodos de establecimiento y recuperación. Por el contrario, muestra interfaces abstractas que permiten a sus usuarios manipular la esencia de los datos sin necesidad de conocer su implementación.
    
3. **Abstracción de Datos en Objetos:**  
    Los objetos ocultan sus datos tras abstracciones y muestran funciones que operan en dichos datos. La estructura de datos muestra sus datos y carece de funciones con significado.
    
4. **Ley de Demeter:**  
    La Ley de Demeter sugiere que un método de una clase debería llamar solo a métodos de:
    
    1. La misma clase.
    2. Los objetos pasados como parámetros a ese método.
    3. Los objetos que son creados dentro de ese método.
    4. Los objetos que son variables de instancia de la clase.
5. **Confusión entre Objetos y Estructuras de Datos:**  
    Si incumple o no la Ley de Demeter depende de si son objetos o estructuras de datos. Esta confusión genera ocasionalmente desafortunadas estructuras híbridas mitad objeto y mitad estructura de datos.

## Procesar errores

1. **Importancia del Control de Errores sin Oscurecer la Lógica:**  
    El control de errores es importante, pero si oscurece la lógica, es incorrecto.
    
2. **Generación de Excepciones para un Código Más Limpio:**  
    Es recomendable generar una excepción al detectar un error. El código de invocación es más limpio. Su lógica no se oscurece por el control de errores.
    
3. **Bloques Try/Catch como Transacciones:**  
    Los bloques try son como las transacciones, catch debe salir del programa en un estado coherente, independientemente de lo que suceda en try. Intente crear pruebas que fuercen las excepciones, para después añadir al controlador un comportamiento que satisfaga dichas pruebas. De este modo primero creará el ámbito de transacción del bloque try y podrá mantener la naturaleza de transacción del ámbito.
    
4. **Contexto y Mensajes en Excepciones:**  
    Las excepciones que genere deben proporcionar el contexto adecuado para determinar el origen y la ubicación de un error. Redacte mensajes de error informativos y páselos junto a sus excepciones. Mencione la operación fallida y el tipo de fallo.
    
5. **Clasificación de Errores:**  
    Existen varias formas de clasificar los errores.
    
    - Por origen (¿provienen de uno u otro componente?)
    - Por tipo (¿son fallos del dispositivo, de la red o errores de programación?)



## Límites

1. **Pruebas para Paquetes de Terceros:**  
    ¿Por dónde empezamos cuando queremos utilizar un paquete de terceros? Nuestra labor no es probar el código, pero sí crear pruebas para el código de terceros que utilicemos. Las pruebas no sólo son gratuitas, sino también rentables. Cuando aparezcan nuevas versiones del paquete de terceros, ejecutamos las pruebas de aprendizaje para comprobar si hay diferencias de comportamiento.
    
2. **Límites del Conocimiento en el Código:**  
    Existe otro tipo de límite, que separa lo conocido de lo desconocido. En ocasiones, nuestro conocimiento del código parece desvanecerse. Lo que hay al otro lado del límite es desconocido (al menos por el momento).
    
3. **Definición de Propias Interfaces:**  
    Para no quedarnos bloqueados, definimos nuestra propia interfaz. Lo mejor de escribir la interfaz que deseábamos haber tenido era que la controlábamos. Esto hace que el código cliente sea más legible y se ciña a los objetivos previstos.
    
4. **Protección de la Inversión en Código Externo:**  
    Cuando usamos código que no controlamos, hay que prestar especial atención a proteger nuestra inversión y asegurarnos de que los cambios futuros no son demasiado costosos.
    Uso del **patrón de diseño Adapter.**
    




## Pruebas de unidad

1. **Desarrollo guiado por pruebas (DGP).**
	- Primera ley: No debe crear código de producción hasta que haya creado una prueba de unidad que falle.
	- Segunda ley: No debe crear más de una prueba de unidad que baste como fallida, y no compilar se considera un fallo.
	- Tercera ley: No debe crear más código de producción que el necesario para superar la prueba de fallo actual.
2. **Importancia de la Limpieza en las Pruebas:**  
    Las pruebas deben cambiar de acuerdo a la evolución del código. Cuanto menos limpias sean, más difícil es cambiarlas. El código de prueba es tan importante como el de producción.
    
3. **Flexibilidad y Mantenibilidad del Código con Pruebas de Unidad:**  
    Las pruebas de unidad hacen que el código sea flexible y se pueda mantener y reutilizar. Si tiene pruebas, no tendrá miedo a realizar cambios en el código. Sin pruebas, cada cambio es un posible error.
    
4. **Elementos de una Prueba Limpia:**  
    Legibilidad, legibilidad y legibilidad. Claridad, simplicidad y densidad de expresión son esenciales para la legibilidad.



## Clases

1. **Tamaño Reducido de las Clases:**  
    Las clases es que deben ser de tamaño reducido. Cuanto más ambiguo sea el nombre de la clase, más probabilidades hay de que tenga demasiadas responsabilidades.
    
2. **Responsabilidad Única de las Clases:**  
    Las clases sólo deben tener una responsabilidad, un motivo para cambiar. Sin embargo, un sistema con muchas clases reducidas no tiene más elementos móviles que un sistema con algunas clases enormes. En ambos hay que entender lo mismo. La pregunta es si quiere organizar sus herramientas en cajas con muchos pequeños cajones que contengan componentes bien definidos y etiquetados, o usar varios cajones grandes en los que mezcle todo.
    
3. **Variables de Instancia en las Clases:**  
    Las clases deben tener un número reducido de variables de instancia. Los métodos de una clase deben manipular una o varias de dichas variables. Por lo general, cuantas más variables manipule un método, más cohesión tendrá con su clase. Una clase en la que cada variable se usa en cada método tiene una cohesión máxima.
    
4. **División de Funciones y Clases:**  
    Dividir una gran función en otras más reducidas también nos permite dividir varias clases más reducidas. De este modo mejora la organización del programa y su estructura resulta más transparente.
    
5. **Reducción de Riesgos con una Buena Organización de Clases:**  
    En muchos sistemas, el cambio es continuo. Cada cambio supone un riesgo de que el resto del sistema no funcione de la forma esperada. En un sistema limpio organizamos las clases para reducir los riesgos de los cambios.






## Sistema

1. **Separación del Inicio y la Lógica de Ejecución:**  
    Los sistemas de software deben separar el proceso de inicio, en el que se crean los objetos de la aplicación y se conectan las dependencias, de la lógica de ejecución que toma el testigo tras el inicio.
    
2. **Construcción de Objetos en el Punto de Entrada:**  
    Una forma de separar la construcción del uso consiste en trasladar todos los aspectos de la construcción a main o a módulos invocados por main, y diseñar el resto del sistema suponiendo que todos los objetos se han creado y conectado correctamente. El uso de factorías permite mantener los detalles de la construcción separados del código de la aplicación.
    
3. **Inversión de Control y Responsabilidad Única:**  
    La Inversión de control pasa responsabilidades secundarias de un objeto a otros dedicados a ese cometido, por lo que admite el principio de responsabilidad única. Un objeto no debe ser responsable de instanciar dependencias, sino que debe delegar esta responsabilidad en otro mecanismo autorizado, de modo que se invierte el control.
    
4. **Incrementalidad en la Arquitectura del Software:**  
    Los sistemas de software son únicos si los comparamos con los sistemas físicos. Sus arquitecturas pueden crecer incrementalmente, si mantenemos la correcta separación de los aspectos. Los arquitectos deben realizar BDUF (Big Design Up Front) ya que no resulta factible aplicar cambios arquitectónicos radicales a una estructura física una vez avanzada la construcción.
    
5. **Programación Orientada a Aspectos (AOP):**  
    La Programación Orientada a Aspectos (AOP) es un enfoque general para modularizar aspectos transversales. AOP permite especificar qué puntos del sistema deben modificar su comportamiento de manera coherente para soportar un determinado aspecto mediante declaraciones.
    
6. **Modularidad y Descentralización en la Toma de Decisiones:**  
    La modularidad y separación de aspectos permite la descentralización de la administración y la toma de decisiones. En un sistema suficientemente amplio no debe haber una sola persona que adopte todas las decisiones.
    
7. **Ventajas y Desafíos de los Estándares:**  
    Los estándares facilitan la reutilización de ideas y componentes, reclutan individuos con experiencia, encapsulan buenas ideas y conectan componentes. Sin embargo, el proceso de creación de estándares puede tardar demasiado para el sector, y algunos pierden el contacto con las verdaderas necesidades de aquello para los que están dirigidos.
    
8. **Ventajas de los Lenguajes Específicos de Dominio (DSL):**  
    Los DSL, si se usan de forma eficaz, aumentan el nivel de abstracción por encima del código y los patrones de diseño. Permiten al desarrollador revelar la intención del código en el nivel de abstracción adecuado.

## Emergencia

1. **Reglas para un Diseño Sencillo:**  
    Según Kent, un diseño es sencillo si cumple estas cuatro reglas:
    - Ejecuta todas las pruebas.
    - No contiene duplicados.
    - Expresa la intención del programador.
    - Minimiza el número de clases y métodos.
2. **Patrón Método Plantilla:**  
    Patrón método plantilla: Técnica muy utilizada para eliminar duplicados de nivel superior. El patrón método plantilla (Template Method Pattern) es un patrón de diseño de comportamiento que define la estructura de un algoritmo en una superclase (clase abstracta) pero permite que las subclases implementen detalles específicos de ciertos pasos del algoritmo.
    
3. **Claridad y Expresividad en el Código:**  
    Cuando más claro sea el código, menos tiempo perderán otros en intentar comprenderlo. Esto reduce los defectos y el coste de mantenimiento. Formas de expresar:
    1. Nombres adecuados.
    2. Tamaño reducido de funciones y clases.
    3. Usar nomenclatura estándar.
    4. Las pruebas de unidad bien escritas también son expresivas.
    5. A menudo, conseguimos que el código funcione y pasamos al siguiente problema sin detenernos en facilitar la lectura del código para otros.
4. **Prioridades en la Reducción del Tamaño del Sistema:**  
    Nuestro objetivo es reducir el tamaño general del sistema además del tamaño de clases y funciones, pero recuerde que esta regla es la de menor prioridad de las cuatro. Por ello, aunque sea importante reducir la cantidad de clases y funciones, es más importante contar con pruebas, eliminar duplicados y expresarse correctamente.

## Concurrencia

**Concurrencia** es una técnica de diseño que permite desvincular lo que se hace de dónde se hace, facilitando la realización de tareas simultáneamente. Aunque es compleja, la concurrencia puede mejorar el rendimiento bajo ciertas condiciones y requiere un diseño diferente respecto a programas secuenciales.

La programación concurrente es compleja debido a que sin control adecuado, puede producir resultados inconsistentes.

1. **Principios de defensa de la concurrencia:**
	1. Principio de responsabilidad única.
	2. Encapsule y limite el acceso a datos compartidos para evitar interferencias entre procesos.
	3. Evite compartir datos creando copias, lo que puede reducir problemas de sincronización y sobrecarga.
	4. Diseñe procesos que no compartan datos, permitiendo que funcionen sin necesidad de sincronización.
	5. Es fundamental revisar y conocer las clases de las bibliotecas disponibles para aprovechar sus funcionalidades en programación concurrente.

2. **Modelos de ejecución:**

|                     |                                                                                                                                                                                                                                                                            |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Recursos Vinculados | Recursos de tamaño o número fijo usados en un entorno concurrente, como por ejemplo conexiones de base de datos y búfer de lectura/escritura de tamaño fijo.                                                                                                               |
| Exclusión Mutua     | Sólo un proceso puede acceder a datos o a un recurso compartido por vez.                                                                                                                                                                                                   |
| Inanición           | Se impide que un proceso o grupo de procesos continúen demasiado tiempo o indefinidamente. Por ejemplo, si permite primero la ejecución de los procesos más rápidos, los que se ejecutan durante más tiempo pueden perecer de inanición si los primeros no terminan nunca. |
| Bloqueo             | Dos o más procesos esperan a que ambos terminen. Cada proceso tiene un recurso y ninguno puede terminar hasta que obtenga el otro recurso.                                                                                                                                 |
| Bloqueo Activo      | Procesos bloqueados, intentando realizar su labor pero estorbándose unos a otros. Por motivos de resonancia, los procesos siguen intentando avanzar pero no pueden durante demasiado tiempo, o de forma indefinida.                                                        |
3. **Consideraciones prácticas**
	1. Considere todos los fallos como problemas potenciales de concurrencia, incluso si son raros.
	2. El código debe ser adaptable para funcionar en diferentes configuraciones de procesos y pruebas.
	3. Permita la modificación del número de procesos y la configuración durante la ejecución para encontrar el equilibrio adecuado.
	4. Ejecute con más procesos que procesadores para promover el intercambio de tareas y detectar problemas.
	5. Pruebe el código concurrente en todas las plataformas objetivo desde las fases iniciales.
	6. Diseñe el código para ejecutar en diferentes órdenes usando métodos como wait(), sleep(), yield() y priority() para aumentar la detección de errores.

## Refinamiento sucesivo

1. **Importancia de la Disciplina en el Desarrollo de Software:**  
	Muchos programadores noveles (como sucede con los alumnos) no siguen este consejo. Creen que el objetivo principal es que el programa funcione. Una vez que lo consiguen, pasan a la siguiente tarea, y conservan el estado funcional del programa, sea cual sea. Los programadores experimentados saben que esto es un suicidio profesional.

2. **Riesgos de Cambios Masivos en el Código:**  
	Una de las mejores formas de acabar con un programa es realizar cambios masivos con la intención de mejorarlo. Algunos programas nunca se recuperan de estas mejoras.

3. **El Papel Fundamental de TDD en el Desarrollo:**  
	Para evitarlo, recurro a la disciplina TDD (Test-Driven Development o Desarrollo guiado por pruebas). Una de las doctrinas centrales de este enfoque es mantener la ejecución del sistema en todo momento. Es decir, con TDD no puedo realizar cambios que afecten al funcionamiento del sistema. Todos los cambios deben mantenerlo como antes de los cambios. Para lograrlo, necesito una serie de pruebas automatizadas que ejecutar rápidamente y que verifiquen que el comportamiento del sistema no ha variado.


****

## Síntomas y heurística

1. **Comentarios**
	C1: Los comentarios no deben contener información que pueda almacenarse en sistemas como control de código fuente o seguimiento de problemas. **Deben limitarse a notas técnicas sobre el código y el diseño.**
	
	C2: Los **comentarios obsoletos, irrelevantes o incorrectos** envejecen rápidamente y pueden alejarse del código relevante. **Deben actualizarse o eliminarse para evitar confusiones.**
	
	C3: Los comentarios son redundantes si describen algo que ya se define claramente en el código. **Deben comunicar información que el código por sí mismo no pueda expresar**.
	
	C4: Los comentarios **deben estar bien escritos**, usando palabras cuidadosamente elegidas, gramática y puntuación correctas, y **siendo breves y claros en su mensaje**.
	
	C5: El **código comentado es una práctica desaconsejada**, ya que puede volverse obsoleto, confuso y contaminar los módulos donde aparece. Se recomienda eliminarlo para mantener el código limpio y relevante.

2. **Entorno**
	E1: **La generación de un proyecto debe ser simple**, sin necesidad de comprobar múltiples elementos en el control de código fuente ni depender de secuencias complejas de comandos. **Debería finalizar con un comando fácil de ejecutar.**
	
	E2: **La ejecución de pruebas de unidad debería ser igualmente sencilla**, permitiendo ejecutarlas con un solo comando o con un clic en el IDE. Es fundamental que esta capacidad sea rápida, fácil y clara.

3. **Funciones**

	F1: Demasiados argumentos: **Las funciones deben mantener un número limitado de argumentos** para mantener la simplicidad y la legibilidad del código. Se recomienda evitar tener más de tres argumentos para mejorar la claridad y la mantenibilidad del código.
	
	F2: Argumentos de salida: Los argumentos de salida en funciones pueden dificultar la comprensión del código, ya que confunden la expectativa de que los argumentos sean principalmente entradas, no salidas. **Se sugiere cambiar el estado del objeto en lugar de pasar argumentos de salida.**
	
	F3: Argumentos de indicador: **Los argumentos booleanos en funciones indican que la función realiza más de una tarea, lo que puede generar confusión y dificultar el mantenimiento del código.** Se recomienda eliminar estos indicadores booleanos y **dividir la función en múltiples funciones más específicas**.
	
	F4: Función muerta: Los **métodos que nunca se invocan deben ser eliminados del código**, ya que constituyen una presencia innecesaria y pueden confundir a los desarrolladores que revisan el código. Es importante mantener el código limpio y libre de funciones no utilizadas para mejorar su mantenibilidad y comprensión.

4. **General**
	G1: Varios lenguajes en un archivo de código Los archivos de código en entornos modernos a menudo contienen múltiples lenguajes, lo que puede ser confuso y desordenado. **Idealmente, un archivo debería incluir un solo lenguaje, pero en la práctica se deben minimizar y gestionar los lenguajes adicionales presentes.**
	
	G2: Comportamiento evidente no implementado **Según el Principio de la Mínima Sorpresa, las funciones y clases deben comportarse como se espera intuitivamente.** Si un comportamiento obvio no está implementado, los programadores pierden confianza y se ven obligados a leer detalles innecesarios del código.
	
	G3: Comportamiento incorrecto en los límites **El código debe manejar correctamente todas las condiciones límite y casos extremos.** Confiar en la intuición es insuficiente; es necesario ser meticuloso y crear pruebas para todas las posibles condiciones de límite para garantizar un comportamiento correcto.
	
	G4: Medidas de seguridad canceladas **Anular las medidas de seguridad es arriesgado y puede llevar a desastres**, como el accidente de Chernobyl. Desactivar advertencias del compilador o pruebas que fallan puede facilitar la generación de código, pero aumenta el riesgo de errores graves.
	
	G5: **Duplicación Evitar la duplicación de código es fundamental y se conoce como el principio DRY (Don't Repeat Yourself)**. La duplicación indica oportunidades de abstracción fallidas, y eliminarla mediante subrutinas, clases o patrones de diseño mejora la eficiencia y reduce errores.
	
	G6: Código en un nivel de abstracción incorrecto Es crucial separar claramente los conceptos de nivel superior e inferior. **Los detalles de implementación no deben aparecer en las clases base, y se debe asegurar una separación completa para mantener un diseño limpio y manejable.**
	
	G7: Clases base que dependen de sus variantes Las clases base deben ser independientes de sus variantes. Si una clase base menciona a sus variantes, hay un problema de diseño. **Las variantes y la clase base deben implementarse en archivos separados para mantener la independencia y facilitar el mantenimiento.**
	
	G8: Exceso de información **Las interfaces de los módulos deben ser reducidas y concisas.** Las clases y funciones deben limitar la información expuesta para reducir conexiones y mantener la simplicidad, evitando métodos y variables innecesarios.
	
	G9: Código muerto El **código muerto es aquel que no se ejecuta y con el tiempo se vuelve obsoleto**, acumulando problemas. **Debe ser eliminado** del sistema para evitar que se convierta en una fuente de errores y confusión.
	
	G10: Separación vertical **Variables y funciones deben definirse cerca de donde se utilizan para mejorar la legibilidad y el mantenimiento del código.** Las funciones privadas deben colocarse justo debajo de su primer uso para facilitar su localización y comprensión.
	
	G11: Incoherencia Para mejorar la legibilidad y mantenibilidad del código, es crucial aplicar técnicas y convenciones coherentes en operaciones similares. **Mantener una coherencia constante en el estilo de codificación facilita la comprensión y modificación del código.**
	
	G12: Desorden Eliminar elementos innecesarios como variables no utilizadas, funciones sin invocar y comentarios irrelevantes es esencial para mantener el código limpio y organizado. **Evitar el desorden mejora la claridad y facilita el mantenimiento del código.**
	
	G13: Conexiones artificiales Evitar conectar artificialmente elementos que no dependen directamente entre sí ayuda a mantener una estructura de código clara y coherente. **Es importante colocar las funciones, variables y constantes en lugares intuitivos y adecuados para evitar confusiones y mejorar la comprensión del código.**
	
	G14: Envidia de las características Reducir la dependencia de una clase respecto a los detalles internos de otra clase ayuda a mantener una estructura de código más modular y flexible. **Evitar la "envidia de características" entre clases mejora la encapsulación y facilita futuras modificaciones del código.**
	
	G15: Argumentos de selector Los argumentos de selector, especialmente los booleanos, pueden hacer que las funciones sean difíciles de entender y mantener. **Dividir las funciones complejas en métodos más pequeños con nombres descriptivos es preferible a utilizar argumentos de selector confusos.**
	
	G16: Intención desconocida Es importante **escribir código que exprese claramente la intención del autor para mejorar la comprensión y mantenibilidad**. Utilizar nombres descriptivos y evitar expresiones confusas ayuda a que el código sea más legible y fácil de entender.
	
	G17: Responsabilidad desubicada Colocar el código en lugares intuitivos y coherentes según su función ayuda a mejorar la comprensión del mismo. **Mantener la coherencia con las convenciones de ubicación de código facilita la navegación y mantenimiento del sistema.**
	
	G18: Elementos estáticos incorrectos **Es crucial distinguir entre métodos estáticos que son apropiados y aquellos que deberían ser miembros de instancia.** Evitar la creación de métodos estáticos incorrectos ayuda a mantener la coherencia y flexibilidad del diseño del código.
	
	G19: Usar variables explicativas **Utilizar nombres descriptivos para las variables intermedias ayuda a mejorar la comprensión del código**. Dividir los cálculos en valores intermedios con nombres adecuados facilita la lectura y mantenimiento del código.
	
	G20: Los nombres de función deben indicar lo que hacen **Los nombres de las funciones deben reflejar claramente su propósito y comportamiento** para mejorar la comprensión del código. Utilizar nombres descriptivos ayuda a que el código sea más legible y fácil de entender.
	
	G21: Comprender el algoritmo **Es fundamental comprender completamente el algoritmo implementado en una función para asegurar su correctitud y eficacia**. Refactorizar el código para hacerlo más claro y expresivo puede ayudar a mejorar la comprensión del algoritmo y evitar errores futuros.
	
	G22: Convertir dependencias lógicas en físicas: P**ara mejorar la claridad y la flexibilidad del código, las dependencias entre módulos deben ser explícitas y físicas en lugar de implícitas y lógicas**. Por ejemplo, eliminar constantes como PAGE_SIZE y convertirlas en métodos físicos en lugar de dependencias lógicas.
	
	G23: Polimorfismo antes que If/Else o Switch/Case: **Es preferible utilizar el polimorfismo en lugar de instrucciones switch o if/else cuando sea posible, ya que promueve un diseño más flexible y extensible del código, reduciendo el acoplamiento entre componentes.**
	
	G24: Seguir las convenciones estándar: Para mantener la coherencia y la legibilidad del código, **es fundamental que todos los miembros del equipo sigan un estándar de diseño de código común, que especifique convenciones para nombres de clases, métodos y variables**, así como otras prácticas de codificación.
	
	G25: Sustituir números mágicos por constantes con nombre: Para mejorar la mantenibilidad y comprensión del código, **se deben reemplazar los números "mágicos" con constantes descriptivas que proporcionen un contexto claro sobre su significado y propósito en el código.**
	
	G26: Precisión: Es importante tomar decisiones precisas en el código, **evitando ambigüedades y asegurándose de manejar adecuadamente situaciones** como valores nulos, actualizaciones concurrentes y operaciones con números de punto flotante, para garantizar un comportamiento predecible y correcto del programa.
	
	G27: Estructura sobre convención: Es preferible diseñar el código con estructuras que refuercen la compatibilidad y la coherencia, en lugar de depender exclusivamente de convenciones de nomenclatura, ya que las estructuras proporcionan una base más sólida para la comprensión y mantenimiento del código a largo plazo.
	
	G28: Encapsular condicionales: Para mejorar la legibilidad y mantenibilidad del código, **es recomendable encapsular la lógica booleana en funciones con nombres descriptivos, en lugar de utilizar condicionales complejas directamente en las instrucciones if o while.**
	
	G29: Evitar condicionales negativas: **Las condicionales negativas pueden ser difíciles de entender y propensas a errores, por lo que es preferible expresar las condiciones de manera positiva para mejorar la claridad y comprensión del código.**
	
	G30: Las funciones sólo deben hacer una cosa: Es importante que las funciones se centren en realizar una única tarea específica, en lugar de intentar abarcar múltiples operaciones. **Dividir las funciones en unidades más pequeñas mejora la modularidad y facilita la comprensión y el mantenimiento del código.**
	
	G31: Conexiones temporales ocultas: Las dependencias temporales entre funciones deben ser explícitas en el código para evitar errores y mejorar la comprensión del flujo de ejecución. **Estructurar los argumentos de las funciones de manera que el orden de invocación sea evidente ayuda a clarificar las relaciones temporales entre ellas.**
	
	G32: Evitar la arbitrariedad: Es fundamental argumentar la estructura del código y asegurarse de que sea coherente y justificada. **Evitar estructuras arbitrarias promueve la comprensión y el mantenimiento del código por parte de otros desarrolladores.**
	
	G33: Encapsular condiciones de límite: **Es recomendable aislar y encapsular el procesamiento de condiciones de límite en variables con nombres descriptivos, en lugar de repetir expresiones como +1 o -1 en todo el código, lo que mejora la legibilidad y mantenibilidad.**
	
	G34: Las funciones sólo deben descender un nivel de abstracción: Las instrucciones en una función deben mantener el mismo nivel de abstracción, un nivel por debajo de la operación descrita por el nombre de la función. **Separar niveles de abstracción mejora la claridad y facilita la refactorización del código.**
	
	G35: Mantener los datos configurables en los niveles superiores: **Las constantes y valores predeterminados de configuración deben mantenerse en niveles superiores de abstracción y pasarse como argumentos a funciones de niveles inferiores, evitando enterrar esta información dentro del código de nivel inferior y facilitando su modificación.**
	
	G36: Evitar desplazamientos transitivos: **Es importante evitar que un módulo tenga conocimiento excesivo sobre sus colaboradores indirectos, siguiendo el principio de la Ley de Demeter.** Esto se logra al limitar la interacción de un módulo solo a sus colaboradores inmediatos, evitando dependencias excesivas entre módulos y permitiendo una mayor flexibilidad en el diseño y la arquitectura del sistema.