## Iniciar GDB

gdb ./program

## Comandos básicos 

* Ejecutar el programa

	run
* Establecer punto de ruptura

	break clase.cpp:nombre_funcion

	break clase.cpp:linea
* Listar código fuente (muestra código alrededor línea)

	list
* Ejecutar paso a paso

	step (entra en las funciones que se llaman en esa línea)

	next (no entra en las funciones que se llaman en esa línea)
* Ver valor variables

	print nombre_variable
* Continuar con la ejecución

	continue
* Salir de GDB

	quit
