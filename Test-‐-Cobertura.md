El concepto de cobertura en el contexto de los test unitarios hace referencia a la medida en que el código de un programa ha sido ejecutado durante las pruebas. Es un indicador de la efectividad y alcance de los tests unitarios en asegurar que el software funciona como se espera.
Tipos de cobertura

Existen varias métricas y tipos de cobertura que ayudan a evaluar cuánto del código se está probando:

    Cobertura de líneas:
        Mide el porcentaje de líneas de código ejecutadas al menos una vez durante los tests.
        Ejemplo: Si el código tiene 100 líneas y los tests ejecutan 80, la cobertura es del 80%.

    Cobertura de ramas:
        Evalúa si todas las ramas de las estructuras de control (como if, else, switch, etc.) han sido ejecutadas.
        Ejemplo: Si un if tiene dos ramas (true y false) y solo se ejecuta una de ellas, no hay cobertura completa de ramas.

    Cobertura de funciones/métodos:
        Mide qué porcentaje de las funciones o métodos han sido llamados durante los tests.

    Cobertura de condiciones:
        Verifica que todas las condiciones dentro de expresiones complejas (como en un if (a && b)) han sido evaluadas en todas sus combinaciones posibles.

    Cobertura de bloques:
        Considera bloques básicos de código, es decir, secuencias continuas de instrucciones sin bifurcaciones.

Importancia de la cobertura

    Garantía de calidad: A mayor cobertura, mayor confianza en que el código ha sido probado y tiene menos riesgo de contener errores.
    Facilidad de mantenimiento: Código bien cubierto es más fácil de modificar, ya que los tests ayudarán a identificar si los cambios rompen algo.
    Prevención de regresiones: Una alta cobertura reduce el riesgo de introducir errores en áreas ya probadas.

Limitaciones de la cobertura

Es importante entender que alta cobertura no garantiza un software sin errores. La cobertura mide qué partes del código han sido ejecutadas, pero no evalúa si los tests son efectivos o si prueban casos relevantes. Algunas limitaciones incluyen:

    La cobertura no evalúa la calidad de las aserciones de los tests.
    Puede haber casos límite o interacciones entre componentes no cubiertos.