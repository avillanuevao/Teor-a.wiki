
* Motor open source que **automatiza** una gran cantidad de procesos informáticos.

## ¿Qué es Ansible?

Plataforma que ayuda a las organizaciones y a los equipos IT a automatizar tareas en computadoras, servidores o cualquier dispositivo conectado, conocidos técnicamente como **nodos** o **hosts**.

En lugar de hacer todas estas tareas manualmente, Ansible te permite escribir instrucciones —llamadas **Playbooks**— en un lenguaje muy fácil de entender. Luego, Ansible sigue esas instrucciones y realiza las tareas en todos tus **nodos** de manera automática.

### Sin necesidad de instalación

Ansible no necesita que instales nada en esos dispositivos para funcionar. Es decir, **funciona sin agentes**, lo que significa que **no necesitas instalar software adicional en los nodos**. Ansible se conecta a ellos **usando SSH** (o WinRM en sistemas Windows) y realiza las tareas de manera directa.

## ¿Cómo funciona?

### Nodos de control y nodos gestionados

Hay dos tipos de dispositivos importantes. Los **nodos de control** y los **nodos gestinados** o **nodos clientes**.

* Los **nodos de control** son las máquinas **donde instalas y ejecutas Ansible**. Desde aquí **se coordinan las tareas de automatización** que Ansible lleva a cabo.
* Los **nodos gestionados** son los **dispositivos que Ansible va a gestionar o configurar.** Estos nodos pueden ser servidores, computadoras o cualquier otro dispositivo. A estos nodos es a los que Ansible envía las instrucciones para realizar las tareas.

### Módulos

Los **módulos** en Ansible son como pequeñas herramientas o scripts que ejecutan tareas específicas en los nodos gestionados. **Cada tarea que Ansible realiza en un nodo se ejecuta mediante uno o más módulos.** Piensa en los módulos como las "piezas de trabajo" que le dicen a Ansible qué hacer en cada nodo.

Cuando Ansible se conecta a un nodo gestionado, usa estos módulos para realizar las tareas que hayas definido. Los módulos son lo que realmente hacen el trabajo en cada nodo.

### Plays y Playbooks

Un **Playbook** **de Ansible** es un archivo donde escribes todas las tareas que quieres que Ansible realice. Este archivo está escrito en un formato muy fácil de entender llamado **YAML**.
Dentro del Playbook, las tareas se agrupan en **plays**. Un **play** define las tareas que deben realizarse en un grupo de nodos. Cada play tiene una lista de tareas que serán ejecutadas en los nodos gestionados.

### Yet Another Markup Language (YALM)

Los **Playbooks** están escritos en un formato llamado Yet Another Markup Language (YALM).

### Conexión sin agentes

Uno de los aspectos más convenientes de Ansible es que funciona sin la necesidad de instalar software adicional en los **nodos gestionados**. Esto se conoce como **arquitectura sin agentes**.

A diferencia de otras herramientas que requieren la instalación de un agente en cada nodo gestionado, Ansible se conecta directamente a los nodos mediante protocolos seguros como SSH o WinRM.

### Flujos de trabajo de Ansible

Los procesos para utilizar Ansible pueden variar de persona a persona, pero en términos generales, se ve de la siguiente manera:

1. **Escribes el Playbook**: Definir qué tareas quieres que Ansible realice.
2. **Define los nodos gestionados**: Usas un archivo de inventario para decirle a Ansible en qué nodos realizar las tareas. Por ejemplo, podrías tener un inventario que agrupa los servidores por roles: servidores web, servidores de base de datos, etc.
3. **Ansible se conecta a los nodos gestionados**: Usando SSH o WinRM, Ansible se conecta a cada nodo en el inventario.
4. **Ejecuta los módulos en los nodos**: Ansible usa los módulos especificados en el Playbook para realizar las tareas.
5. **Verifica el estado**: Ansible verifica que las tareas se hayan realizado correctamente. Si algo falla, te notificará para que puedas revisar qué ocurrió.

## Alternativas a Ansible

### Ansible vs. Puppet

Puppet: 
* Agente necesario en equipo destino.
* Lenguaje declarativo llamado Puppet DSL.
* Buena interfaz gráfica.

### Ansible vs. Terraform

Terraform:
* No agente necesario en equipo destino.
* Archivos de configuración se escriben en sintaxis HCL (Hashicorp Configuration Language).
* Aborda el panorama general y reemplaza los elementos cuando no funcionan.

### Ansible vs. Chef

Chef:
* Agente necesario en equipo destino.
* Archivos de configuración se denominan Cookbooks.
* Lenguaje declarativo llamado Ruby DSL.

### Ansible vs. Jenkins

Jenkins:
* Jenkins se ve más como una herramienta de integración continua.

## ¿Qué es SSH?

Es un protocolo de administración remota que le permite a los usuarios controlar y modificar sus servidores remotos a través de Internet a través de un mecanismo de autentificación.

Proporciona un mecanismo para autenticar un usuario remoto, transferir entradas desde el cliente al host y retransmitir la salida de vuelta al cliente.

