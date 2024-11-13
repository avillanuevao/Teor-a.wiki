# Patrones Creacionales

## Factory Method 

  

+ **Proposito:** Proporcionar una interfaz para crear objetos en una superclase que permite a las subclases alterar el tipo de objetos creados. 

+ **Problema:** Tenemos en un principio una clase que solo iba a tener ese tipo y ahora nos encontramos con que queremos dar más tipos de esa clase (ej, al principio tengo una logistica terrestre y ahora quiero aumentarla con aerea y naval). 

+ **Solucion:** Crear una clase que sera la encargada de crear (a traves del *new*) mis objetos. 

  

NOTA: Tengo varios obj que hereden de una clase y quiero relevar la creacion de dichos objetos a una clase externa para relevar la logistica. Ej, tengo tres bbdd con las mismas tablas, entonces dichas clases, las que se conectan con la bbdd, tendran el mismo codigo pero la conexion con la bbdd es diferente.<br> 

NOTA: Podemos crear la *fabrica* dentro de la clase que queremos crear el objeto, de esta forma tendríamos una *fábrica interna*. 

  

## Abstract Factory 

  

+ **Proposito:** Producir familias de objetos sin especificar sus clases concretas. 

+ **Problema:** Necesito crear objetos individuales que combinen con objetos de una misma familia. 

+ **Solucion:** Lo primero es crear una interfaz de dichos objetos y luego crear una *Fabrica abstracta* que será la que devuelva la interfaz de dichos objetos y los organizara en familias. 

  

NOTA: El codigo del cliente lo que recibira sera la interfaz de la "Fabrica" y trabajara con eso, abstrayendose de los diferentes tipos de familias que hayan implementadas.  

 

 

## Builder 

  

+ **Proposito:** Construir objetos complejos paso a paso. Construir diferentes tipos y representaciones de un mismo objeto usando el mismo codigo de construcción. 

+ **Problema:** Tener un constructor demasiado grande o disperso en diferentes métodos de la clase. Tener un constructor que reciba demasiados parametros que no se usan para determinados tipos de objetos. 

+ **Solucion:** Crear diferentes constructores para cada parte de mi objeto (así llamare desde el constructor al que me haga falta). 

  

NOTA: También se puede agregar una clase *directora* que defina el orden en el que se tienen que llamar a los metodos del constructor.  

 

## Object Pool 

  

+ **Proposito:** Mejorar la instanciacion de objetos costosos. 

+ **Problema:** Cuando instanciar un objeto es demasiado pesado. 

+ **Solucion:** Tener una *piscina de objetos* y cuando alguien quiera instanciar un objeto lo buscara aquí, que ya habrá objetos instanciados. 

  

NOTA: Los contructores de las instancias son privados, con esto se obliga a llamar al *object pool* para poder tener una instanscia de dicho objeto.<br> 

NOTA: Normalmente se implementa como un [Singleton](#singleton). 

  

## Prototype 

  

Otros nombres: Prototipo, Clon, Clone 

  

+ **Proposito:** Permitir copiar objetos existentes sin que el codigo depende de sus clases. 

+ **Problema:** Queremos copiar un objeto pero no siempre tendremos acceso a todas sus varibles para copiarlo, o bien solo tenemos una interfaz de dicho objeto. Tambien puede que queramos tener un prototipo de un objeto con determinados campos ya rellenos y terminar de rellenar los demás nosotros. 

+ **Solucion:** Tenemos una interfaz cuyo unico trabajo será copiar el objeto que le pasemos. Pero es el propio objeto el que nos tiene que proporcionar su copia. 

  

NOTA: Un objeto que soporta la *clonación* le denominamos **prototipo**.<br> 

NOTA: También podemos tener un registro de prototipos para acceder a prototipos de uso frecuente.(? Object Pool)<br> 

(?) Esto no se podría hacer con el constructor de copia -> También puedo hacer más cosas como deshacer dependencias recursivas.<br> 

NOTA: Es como en el resto de ingenierias, que cuando se crea algo (ej, un coche) no siempre se empieza de cero, también se puede hacer mejorando un objeto existente.<br> 

NOTA: También podemos construir una fabrica de prototipo, que sería algo como el [Object Pool](#object_pool)<br> 

NOTA: C++: Hay que tener cuidado con los punteros, crear uno nuevo porque sino ambos objetos apuntarán al mismo puntero. 

  

## Singleton 

  

+ **Proposito:** Que una clase solo tenga una única instancia. 

+ **Problema:** Queremos que una clase tenga una única instancia (ej, controlar algun recurso compartido) y queremos proporcionar un punto de acceso global a dicha instancia. 

+ **Solucion:** Hacer privado el constructor de la clase y crear un método estático que actue como constructor. 

  

NOTA: Puedo tener varias instancias Singleton, no tengo porque tener una única sola intancia.<br> 

NOTA: Puedo usar el patrón cuando solo tenga que tener una instancia de una clase (ej, una base de datos) o cuando necesite tener un control estricto sobre sus variables globales. También cuando la incializacion de un constructor sea demasiado costosa y entonces solo se quiera hacer una vez.<br> 

NOTA: Este patrón puede complicar el hacer test unitarios por el fuerte acoplamiento que tiene el objeto singlenton y el de los métodos que lo usan. Se puede arreglar creando una interfaz para el Singleton y meter ahí los métodos necesarios, luego creo un objeto Dummy que tendrá la información que yo quiera para hacer los test unitarios.<br> 

NOTA: C++: Eliminar el constructor de copia y el =. 

## Patrones Estructurales

Como ensamblar objetos y clases en estructuras mas grandes manteniendo la flexibilidad y la eficiencia de la estructura. 

  

## Adapter 

  

Otros nombres: Envoltorio, Wrapper 

  

+ **Proposito:** Colaborar entre objetos e interfaces compatibles. 

+ **Problema:** Querer transformar informacion entre diferentes tipos. 

+ **Solucion:** Crear un *adaptador* que transformara mi objeto A en un objeto B de forma totalmete transparente al usuario. 

  

USOS: 

  

+ Reutilización de codigo heredado. 

+ Usar librerías de terceros en mi cosdigo con una salida que necesito... 

  

NOTA: Este patron se puede implementar con **herencia** o con **agregación**.<br> 

NOTA: Se usa con una aplicacion existente. 

  

## Bridge 

  

+ **Proposito:** Dividir una clase grande o grupo de clases estrechamente relacionadas en abstraccion e implementacion que se pueden desarrollar de forma independiente. 

+ **Problema:** Quiero tener una dependencia entre dos clases pero esta dependencia me queda de forma exponencial con la implementacion. Ejemplo: Tengo una interfaz que es formas geometricas (Circulo, Triangulo, Rectangulo... N) y tengo otra interfaz que son Colores (Azul, Rojo, Blanco...M) Entonces tendría que generar NxM combinaciones -> Esto es inviable. 

+ **Solucion:** En vez de usar la herencia usar la **agregacion** en una de las dos interfaces componiendo la otra interfaz. 

  

NOTA: Se suele diseñar por anticipado. 

NOTA: Yo realmente no soy un rojo, tengo un rojo. El color se convierte en una propiedad. 

  

## Composite 

  

Otros nombres: Objeto compuesto, Object Tree 

  

+ **Proposito:** Permite componer objetos en estructuras de arbol 

+ **Problema:** Tengo una estructura en arbol y tengo que llamar a todos los hijos para calcular algun metodo 

+ **Solucion:** Trabajar con una interfaz y un elemento basico y un elemento compuesto que tendra tanto elementos simples como complejos 

  

NOTA: La idea es tener en el padre toda la informacion. El indivio es el arbol por completo, no quiero conocer cada uno de sus elementos sino solo un elemento. Lo tengo que ver como un conjunto, no como cada uno de los elementos del arbol 

  

## Decorator 

  

Otros nombres: Decorador, Envoltorio, Wrapper 

  

+ **Proposito:** Añadir funcionalidades a objetos envolviendolos dentro de otros objetos. 

+ **Problema:** Quiero añadir nuevas funcionalidades que a priori son independendientes entre si pero que puede que se quieran usar juntas. Quiero añadir algo de quita y pon (ej, diferentes pies de una batidora). 

+ **Solucion:** Implementar la interfaz (A) que tengamos con una nueva clase (B) y en dicha clase (B) se usara la composición o agregación para tener un elemento de dicha interfaz (A) que estamos implementando. Luego ya cada una de las funcionalidades que agregemos lo haremos heredando de esta nueva clase (B) que implementa mi interfaz. La nueva clase (B) para implementar los metodos de la interfaz lo que hara sera llamar a dicho metodo con el objeto de la interfaz que implementa. 

  

[Ejemplo de codigo del patron](https://refactoring.guru/es/design-patterns/decorator/cpp/example) 

  

NOTA: La interfaz es la misma de cara al usuario porque se usa igual, pero luego es el objeto el que agrega nuevas funcionalidades.<br> 

NOTA: Estas capas extienden el comportamiento básico de la interfaz pero no son parte de la interfaz.<br> 

NOTA: Se suele usar cuando se necesiten asignar funcionalidades a objetos en tiempo de ejecución.<br> 

NOTA: Se suele usar cuando necesito seguir heredando una clase que no se puede heredar más (final). 

  

## Facade 

  

Otros nombres: Fachada 

  

+ **Proposito:** Proporcionar una interfaz simplificada a una biblioteca, framework u otro grupo complejo de clases. 

+ **Problema:** Conectar mi codigo con diferentes grupos de objetos que trabajan para una bibioteca. 

+ **Solucion:** Dar una interfaz simple a los diferentes grupos de objetos para simplificar la relacion (Ej, Cuando haces un pedido online tu solo lo añades al carrito y lo pagas, pero por dentro se mueven muchos sitemas para encontrar el producto, recogerlo, enviarlo, etc). 

  

NOTA: A cada objeto le doy un juego de funciones en función de lo que necesite cada objeto. Ej: lo que hacemos con las personas, a cada persona le hablo de una forma diferente. 

  

## Flyweight 

  

Otros nombres: Cache, Peso mosca, Peso ligero. 

  

+ **Proposito:** Permite mantener más objetos con la misma cantidad de RAM al compartir las partes comunes de los objetos. 

+ **Problema:** Optimizar tu codigo para equipos de bajos recursos o porque consume demasiada RAM. Sobrecarga de memoria por un objeto muy pesado. 

+ **Solucion:** Aquellos datos van a ser comunes para todos los objetos de un mismo tipo de dato sacarlo en comun (*estado intrinseco*) y los datos propios de cada objeto van en otro objeto que tiene un objeto del estado intrinseco (*estado extrinseco*) 

  

NOTA: La idea es que el objeto que contiene el estado intrinseco solo se inicialice una unica vez.<br> 

NOTA: Yo lo veo más util en videojuegos, el estado intrinseco almacenaría la textura del objeto, y sus cualidades (ej, velocidad, posicion, tamaño...) lo almacenamos en el estado extrinseco. Ejemplo: ArbolType (tiene textura, color) y Arbol (tiene posicion y ArbolType).<br> 

NOTA: El **estado intrinseco** contendrá los datos **invariables** del objeto y el **estado extrinseco** los datos **contextuales** del objeto. 

  

## Private Class Data 

  

+ **Proposito:** Separar los datos de las clases 

+ **Problema:** No queremos que una clase exponga sus atributos 

+ **Solucion:** Llevar esos atributos a otra clase y acceder a ellos mediante getter y setter 

  

## Proxy 

  

+ **Proposito:** Controlar el acceso a otro objeto permitiendo hacer algo antes y despues de que la solicitud pase por el objeto original. 

+ **Problema:** El acceso a un objeto muy pesado que tarda en dar respuesta (ej, una base de datos). 

+ **Solucion:** Crear una interfaz con el objeto del servicio que al recibir una solicitud creara un objeto del servicio real y le delegará el trabajo. 

  

NOTA: Quiero simular elementos que no estan dentro de mi software dentro de mi software.<br> 

NOTA: Un ejemplo de proxy es una tarjeta de credito, que es un proxy de una cuenta del banco, que a su vez es un proxy de dinero.<br> 

NOTA: Otro ejemplo, tenemos una aplicación dividida en dos, tengo una base de datos y un objeto que simula esa base de datos; el proxy simula que el cliente habla con el objeto real pero relamente habla con el proxy.<br> 

# Patrones Comportamiento

Comunicación entre objetos. 

## Chain of responsibility 

Otros nombres: Chain of Command, CoR. 

    + **Proposito:** Tener una cadena de manejadores que decidiran si la solicitud que les ha llegado la procesan ellos o se la mandan al siguiente. 

    + **Problema:** Tenemos una cadena secuencial de código que dependiendo de las solicitudes se continua o no con dicho procesamiento. 

    + **Solucion:** Tener una clase para cada parte del codigo secuencial, manejador, que solo se encargue de hacer una cosa y además contenga un elemento al siguiente elemento de la cadena. Cada manejador podra decidir si se continua o no con la secuencia. 

NOTA: Un manejador solo tendrá un método que será el que ejecute su parte secuencial del código. 
NOTA: Estoy diviendo el trabajo en diferentes fases y cada fase 

 

## Command 

Otros nombres: Orden, Action, Transaction 

    + **Proposito:** Convertir una solicitud en un objeto independiente que contenga toda la información de dicha solicitud. 

    + **Problema: **Tengo una interfaz de la cual tengo diferentes implementaciones que solo se diferencian en una única cosa (ej, interfaz boton, boton OK, Cancel, Apply, Save...). 

    + **Solucion:** Crear una interfaz que sea el comando, tendrá diferentes implementaciones dependiendo de lo que quiera realizar. 

USOS: 

    Implementar operaciones reversibles. 

    Tener operaciones en cola, programar su ejecución o ejecutarlas de forma remota. 

NOTA: Con este patrón se quiere hacer una separación de la parte lógica de la aplicación frente a la parte de la interfaz gráfica (GUI - Graphical User Interface). 
 
NOTA: Tengo una conexión unidireccional (Objeto con comando -> Comando). 
 
NOTA: Puedo juntar varios comandos simples para hacer uno más complejo. 

 

## Interpreter 

    + **Proposito:** Definir la representación de un lenguaje. 

    + **Problema:** Un tipo de problema ocurre mucho en un dominio bien entendido. 

    + **Solucion:** Definir el dominio como un lenguaje. Representar las reglas del dominio como oraciones del lenguaje, para poder interpretar dichas oraciones y resolver el problema. Cada regla se representará como una clase. 

NOTA: Pasamos de un modelo de datos a otro (de un lenguaje a otro). Ej: lo que haciamos en SENSIA con coger los bits y transformarlos para hacer el getShutterState. 

 

## Iterator 

    + **Proposito:** Recorrer una colección sin exponer su representación. 

    + **Problema:** Querer extarer el comportamiento de recorrer una colección de la propia colección. 

    + **Solucion:** Crear una interfaz que sea la que defina el comportamiento del iterador. 

 

## Mediator 

Otros nombres: Intermediary, Controller 

    + **Proposito:** Controlar la comunicación entre objetos mediantte un objeto mediador. 

    + **Problema:** Muchas clases pueden comunicarse entre sí y con otras con una gran dependencia entre sí, complicando la comunicación en muchos casos. 

    + **Solucion:** Crear un objeto mediador que sera el que se encargue de comunicar las diferentes clases entre sí desacoplando dichas clases y haciendolas más independientes. 

USOS: Se puede usar el patrón mediator cuando no se pueda reutilizar un componente de n programa porque es demasiado dependiende de otros componentes. 

NOTA: Un ejemplo de mediator es un controlador aereo. Hace que diferentes aviones (que serían objetos) puedan llegar a aterrizar sin tener que comunicarse entre todos ellos. 
 
NOTA: Con el tiempo puede convertirse en un Objeto Todopoderoso, que es un antipatrón, que es un objeto que hace demasiadas cosas o conoce demasiado del codigo. 

 

## Memento 

    + **Proposito:** Guardar y restaurar el estado previo de un objeto. 

    + **Problema:** Cuando debemos hacer la copia para poder restaurarla y desde que objeto deberíamos hacerla. 

    + **Solucion:** La copia la originará el propietario del estado, objeto oriinador, y se almacenará en un objeto especial al que se llamara memento. Este objeto memento tendrá una interfaz que para los demás objetos solo podrán ver los metadatos de la instantanea pero el originador podrá acceder a todos los datos. También podremos almacenar estos mementos en unos objetos a los que llamaremos cuidadores quienes se encagará de mantener el historial del objeto y le devuelve el memento a la clase originadora para que pueda restaurar su estado (esta clase cuidadora trabajara con la interfaz, por lo que no podrá acceder a todos los datos). 

NOTA: Tiene el mecanismo para restaurar el objeto en cada estado. Ej: cualquier programa de edición que tenga Ctrl+Z. 

 

## Null Object 

    + **Proposito:** Encapsular la no instancia de un objeto. 

    + **Problema:** Tratar con un objeto null puede dar problemas por no tener ciertos elementos. 

    + **Solucion:** Crear un objeto heredado de la clase que quiero tener un objeto null que sustituirá al objeto null y será un objeto vacío que no hará nada (sus variables tendran valor por defecto y los métodos no haran nada). 

 

## Observer 

Otros nombres: Event-subscriber, Listener. 

    + **Proposito:** Notificar a varios objetos sobre cualquier evento que le suceda a un objeto al que estan suscrito. 

    + **Problema:** Un objeto quiere recibir una notificación cuando a un objeto le ocurra un evento. 

    + **Solucion:** Crear una interfaz subscriber que tendrán que implementar todos aquellos objetos que quieran recibir una notificación de un objeto. De esta forma si tengo varias formas de notificar serán compatibles entre sí. 

 

## Strategy 

    + **Proposito:** Definir una familia de algoritmos en clases separadas y hacer sus objetos intercambiables. 

    + **Problema:** Hay una clase que puede aplicar diferentes algoritmos pero esta clase ya es demasiado grande y hay problemas para agregar nuevos algoritmos ya que al cambiar alguno se rompen los demás. 

    + **Solucion:** Sacar cada algoritmo a una clase propia, estrategia, y en la clase original, contexto, tener una variable para almacenar cada una de las estategias. La clase estrategia implementará una interfaz comun a todas, de esta forma separar el contexto de las estrategias. 

USOS: 

    Cuando quiera tener diferentes variantes de un algoritmo en un objeto (me permite cambiarlo en tiempo de ejecución). 

    Cuando tenga un switch-case / if-else, muy grande para cambiar entre diferentes variantes de un algoritmo. 

NOTA: Aplicar el patrón cuando tenga un gran volumen de algoritmo, para un par no merece la pena porque el código se complica. 
 
NOTA: Las diferentes estrategias no se conocen entre sí. 
 
NOTA: Todas las estrategias resuelven el mismo problema. 
 
NOTA: El que me usa no sabe que estrategia se esta aplicando. 
 

## State 

    + **Proposito:** Alterar su comportamiento cuando cambie su estado interno. 

    + **Problema:** La implementación de maquinas de estado finitas como if-else o como switch-case (cuando son maquinas de estados finitas con muchos estados, si tienen pocos no merece la pena). 

    + **Solucion:** Implementar cada uno de los estado como objetos independientes que implementen una interfaz común, State (dichos states pueden conocerse y transicionar de unos a otros). Tendre una clase que sea la encargada de tener el estado actual de la máquina. 

NOTA: Cada estrategia resuelve un problema diferente. 

 

## Template Method 

    + **Proposito:** Define el esqueleto de un algoritmo en la superclase y en la subclase sobreescribe los pasos sin cambiar la estructura. 

    + **Problema:** Tengo código duplicado en diferentes implementaciones de una misma cosa (ej, hacer minería de datos con archivos pdf, doc, csv...). 

    + **Solucion:** Dividir el algoritmo en diferentes métodos que serán los pasos a seguir, algunos de estos pasos son los que se deberan implementar en la sub clase. Y tener un método que sea el que aplica el algoritmo al completo. 

 

## Visitor 

    + **Proposito:** Separar los algoritmos de los objetos sobre los que operan. 

    + **Problema:** Querer agregar nuevas funcionalidades a una clase que ya esta hecha y que no tendría sentido su implementar dicha funcionalidad en la clase. 

    + **Solucion:** Colocar la nueva funcionalidad en una clase separada, visitante, y cada objeto que tenga que implementar la funcionalidad se le pasara como parametro a una función que hará dicha funcionalidad. 

USOS: Cuando tenemos una jerarquía de clases y quiero realizar operaciones sobre todos los elementos de la jerarquía. 
 
USO: Recibiendo una clase padre tengo que tratar diferente a cada hijo. Llamo a un método del hijo y en función de la respuesta se que trato le tengo que dar al objeto. 

NOTA: Viene a solucionar los static_cast. 