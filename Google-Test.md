## Introducción
### Tipos de testeo

1. Test Unitario
Evalúa componentes individuales del software, como funciones, clases o módulos, para verificar que sus estructuras básicas y lógica interna funcionen correctamente.

2. Test de Integración
Comprueba la interacción entre módulos o componentes individuales, asegurando que funcionen correctamente en conjunto. También incluye la verificación de aplicaciones que deben trabajar en sincronía.

3. Test de Sistema
Realiza un análisis completo del sistema de extremo a extremo (end-to-end), verificando el comportamiento general del software en su entorno real. Este tipo de prueba no requiere acceso al código fuente.

### Definición Test Unitario

**Testeo Automatizado**
* Facilita la verificación automática del código existente cada vez que se realizan cambios, garantizando que no se introduzcan errores.
* Resulta especialmente útil en proyectos de gran escala, donde realizar pruebas manuales sería inviable o poco eficiente.
* Se enfoca en evaluar unidades específicas de código, como clases o funciones individuales, asegurando que cumplan con su propósito.

### Características Test Unitario

* Ejecución independiente: Cada test debe funcionar de manera autónoma, teniendo en cuenta las variables afectadas por diferentes componentes. Los cambios en una unidad no deben influir en otras.
* Alta velocidad: Su ejecución es extremadamente rápida, generalmente en cuestión de milisegundos.
* Independencia de datos externos: No deben depender de datos proporcionados por el usuario u otras fuentes externas, garantizando un entorno controlado.
* Aislamiento completo: Los test unitarios son pruebas completamente aisladas, enfocadas en evaluar exclusivamente la funcionalidad de una unidad específica.

### Estructura Test Unitario

- Estructura básica dividida en: 
    - Arrange 
        - Configuración del test. 
        - Configurar datos y precondiciones. 
    - Act 
        - Llamada al método que se ha de testear. 
    - Replay  
        - Comprobar que los resultados son correctos.

```
TEST(Nombre_Conjunto_Pruebas, Nombre_Prueba_Actual) 
{ 
//Arrange 
std::vector<int> inputVector{1, -2, -4, 5}; 

//Act 
int count = countPositives(inputVector); 

//Assert 
ASSERT_EQ(3, count); 
}
```

### Afirmaciones

- Existen dos posibles resultados:  
    - Exito  
    - Fracaso 
        - Fatal -> Si condición no satisfecha el test finaliza. 
            - **ASSERT** 
        - No Fatal -> Si condición no satisfecha el test no finaliza. 
            - **EXPECT** 
- **Tipos de Afirmaciones:** 
    -  TRUE: Esta afirmación verifica que la condición proporcionada sea verdadera. Si la condición es falsa, la prueba fallará. 
    - FALSE: Esta afirmación verifica que la condición proporcionada sea falsa. Si la condición es verdadera, la prueba fallará. 
    -  EQ Esta afirmación verifica que dos valores dados sean iguales. Si los valores no son iguales, la prueba fallará. 
    -  NE: Esta afirmación verifica que dos valores dados no sean iguales. Si los valores son iguales, la prueba fallará. 
    -  LT: Esta afirmación verifica que el primer valor dado sea menor que el segundo. Si esta condición no se cumple, la prueba fallará. 
    -  LE: Esta afirmación verifica que el primer valor dado sea menor o igual que el segundo. Si esta condición no se cumple, la prueba fallará. 
    -  GT: Esta afirmación verifica que el primer valor dado sea mayor que el segundo. Si esta condición no se cumple, la prueba fallará. 
    -  GE Esta afirmación verifica que el primer valor dado sea mayor o igual que el segundo. Si esta condición no se cumple, la prueba fallará.
* Nota: **Afirmaciones String:** Existen afirmaciones específicas para string y wchar_t.
	- STREQ 
	    - Esta assertion se utiliza para verificar si dos cadenas de caracteres son iguales.     
	- STRNE 
	    - Esta assertion se utiliza para verificar si dos cadenas de caracteres son diferentes.  
	- STRCASEEQ 
	    - Esta assertion se utiliza para comparar dos cadenas de caracteres sin ser sensibles a mayúsculas y minúsculas. Es decir, las cadenas se consideran iguales incluso si hay diferencias en el uso de mayúsculas y minúsculas.
* Nota: **Afirmaciones Excepciones**: ¿Cómo comprobar que una función lanzo o no una excepción? Existen afirmaciones especificas para estos casos.
	- TRHOW(statement, exception) 
	    - Esta assertion se utiliza para verificar que una expresión o función arroje una excepción determinada.     
	- ANY_THROWS*(statement) 
	    - Esta assertion se utiliza para verificar que una expresión o función arroje cualquier tipo de excepción. 
	- EXPECT_NO_THROW(statement) 
	    - Esta assertion se utiliza para verificar que una expresión o función NO arroje ninguna excepción.