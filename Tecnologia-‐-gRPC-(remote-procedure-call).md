gRPC (Google Remote Procedure Call) es un framework de comunicación diseñado para permitir la ejecución remota de procedimientos (RPC) entre aplicaciones distribuidas. Es altamente eficiente y escalable, ideal para arquitecturas de microservicios debido a su uso de HTTP/2 y Protocol Buffers.

### Conceptos Claves:

#### **Procedimiento y Llamadas a Procedimiento**

- **Procedimiento:** Conjunto de instrucciones que realizan una tarea específica.
- **Llamadas a Procedimiento (Procedure Call):**
    - **Local Procedure Call (LPC):** Funciones ejecutadas en la misma máquina.
    - **Remote Procedure Call (RPC):** Funciones ejecutadas en otra máquina. La máquina cliente solicita la ejecución de código alojado en una máquina remota.

### **Protocol Buffers (ProtoBuf)**

- Formato open-source para serialización de datos, eficiente y fuertemente tipado.
- Se define en archivos `.proto`, especificando:
    - La estructura de los datos.
    - Las operaciones que se pueden ejecutar.
- gRPC usa Protocol Buffers para la transmisión de datos entre cliente y servidor, optimizando la velocidad y reduciendo el tamaño del mensaje en comparación con JSON o XML.

### **Arquitectura de gRPC**

- **Cliente gRPC:** Servicio que solicita datos/procesos.
- **Servidor gRPC:** Servicio que responde a las solicitudes del cliente.

### **¿Por qué no se usa gRPC directamente en la comunicación Frontend-Backend?**

- gRPC se basa en **HTTP/2**, pero **los navegadores no lo soportan nativamente**.
- Alternativas:
    - **gRPC-Web:** Una biblioteca que permite que aplicaciones frontend en JavaScript/TypeScript se comuniquen con servidores gRPC utilizando HTTP 1.1.
    - **Proxy con Envoy:** Envoy actúa como intermediario, traduciendo solicitudes HTTP/1.1 del frontend en HTTP/2 para el backend.



---

## Formas de comunicación

#### 1. Petición-Respuesta (Unary RPC)

Es el caso más común. El cliente envía una solicitud y espera una única respuesta del servidor.

```
service MiServicio 
{
  rpc ObtenerDatos (Solicitud) returns (Respuesta);
}

message Solicitud 
{
  string id = 1;
}

message Respuesta 
{
  string mensaje = 1;
}
```

**Funcionamiento:**
- El cliente envía `Solicitud` al servidor.
- El servidor responde con `Respuesta`.

#### 2. Solo Petición (Fire-and-Forget)

En este modelo, el cliente envía una solicitud pero no espera ninguna respuesta.

```
service MiServicio 
{
  rpc EnviarLog (LogEntry) returns (google.protobuf.Empty);
}

message LogEntry 
{
  string mensaje = 1;
}

```

**Funcionamiento:**
- El cliente envía `LogEntry`.
- El servidor recibe el mensaje y no responde con datos.

#### 3. Flujo de Respuestas (Server Streaming)

El cliente envía una única solicitud, pero el servidor responde con un flujo de respuestas.

**Funcionamiento:**
- El cliente envía `Solicitud`.
- El servidor envía múltiples `Respuesta` en un flujo.

#### 4. Flujo de Peticiones (Client Streaming)

El cliente envía múltiples solicitudes en un flujo, y el servidor responde una sola vez cuando termina de recibirlas.

```
service MiServicio 
{
  rpc EnviarStreamDeDatos (stream Solicitud)   returns (Respuesta);
}
```

#### 5. Flujo Bidireccional (Bidirectional Streaming)

Tanto el cliente como el servidor envían múltiples mensajes simultáneamente a través de un stream.

```
service MiServicio 
{
  rpc ChatBidireccional (stream Mensaje) returns (stream Mensaje);
}

message Mensaje 
{
  string texto = 1;
}
```

#### Notas

* El servidor **no puede iniciar** una comunicación con el cliente.
* El cliente debe enviar la primera solicitud, incluso en los casos de **streaming**.
* Una vez iniciada la comunicación, el servidor puede responder de diferentes maneras (respuesta única, streaming, etc.).