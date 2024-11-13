## **Modelo**: 
Representa los **datos y la lógica de negocio de la aplicación**. Es la capa **encargada de manejar la información, procesarla y actualizarla según sea necesario**. El Modelo no sabe nada acerca de la interfaz de usuario o cómo se presenta la información.
## **Vista**: 
Es la capa encargada de **mostrar la información al usuario**. En este componente se encuentra toda la interfaz de usuario, incluyendo elementos visuales como botones, campos de texto, etc. **No contiene lógica de negocio alguna.** 
	**¿Qué sabe la vista? Nada.** Lo único que sabe es que se ha **pulsado un botón**.  
	En función del botón presionado por el usuario **la vista hará uso de una u otra función del presentador.**
## **Controlador**: 
Actúa como **intermediario entre el Modelo y la Vista.** Se encarga de **manejar las solicitudes del usuario, procesar la entrada, interactuar con el Modelo según sea necesario y actualizar la Vista en consecuencia.** El Controlador **interpreta las acciones del usuario y coordina la respuesta adecuada del Modelo y la Vista.**
	El controlador **será el encargado de observar las condiciones de la acción indicada por el presentador**. Por ejemplo, usuario comanda la orden 1, pero ya se esta ejecutando. El controlador observaría que ya se esta haciendo uso de la orden.
## **Presentador**: 
Capa encargada de **otorgar datos a la vista, permitiendo que la tecnología de pintado se aislé lo máximo posible.** Interfaz entre la vista y el resto, es decir, contiene la lógica. 
	Cuando se pulsa un botón en la vista, esta solo sabe que ha ocurrido esa acción, pero no tiene acceso a los datos que puedan ser necesarios para continuar. En este caso, es **el presentador el que debe encargarse de obtener esos datos.** No obstante, la arquitectura requiere que **el presentador lo haga a través de señales**, lo cual puede ser un desafío. **Si la arquitectura es inversa, el presentador tendría que manejar también QML**, lo que implica que estaría involucrado directamente con la tecnología de la interfaz.
## **Señales**
Las señales no tienen porque llevar datos. En ocasiones podría suponer que al crecer la aplicación la señal tuviera que ser modificada, incumpliendo el principio SOLID de abierto y cerrado. Por tanto, **cuando el modelo avise de un cambio es preferente que el individuo avisado revise el modelo**, si necesita los datos y envíe una señal por elemento modificado.