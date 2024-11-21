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

* TRUE: Esta afirmación verifica que la condición proporcionada sea verdadera. Si la condición es falsa, la prueba fallará. 
* FALSE: Esta afirmación verifica que la condición proporcionada sea falsa. Si la condición es verdadera, la prueba fallará. 
* EQ Esta afirmación verifica que dos valores dados sean iguales. Si los valores no son iguales, la prueba fallará. 
* NE: Esta afirmación verifica que dos valores dados no sean iguales. Si los valores son iguales, la prueba fallará. 
* LT: Esta afirmación verifica que el primer valor dado sea menor que el segundo. Si esta condición no se cumple, la prueba fallará. 
* LE: Esta afirmación verifica que el primer valor dado sea menor o igual que el segundo. Si esta condición no se cumple, la prueba fallará. 
* GT: Esta afirmación verifica que el primer valor dado sea mayor que el segundo. Si esta condición no se cumple, la prueba fallará. 
* GE Esta afirmación verifica que el primer valor dado sea mayor o igual que el segundo. Si esta condición no se cumple, la prueba fallará.

- **Afirmaciones String:** 

  Existen afirmaciones específicas para string y wchar_t.

* STREQ: Esta assertion se utiliza para verificar si dos cadenas de caracteres son iguales.     
* STRNE: Esta assertion se utiliza para verificar si dos cadenas de caracteres son diferentes.  
* STRCASEEQ: Esta assertion se utiliza para comparar dos cadenas de caracteres sin ser sensibles a mayúsculas y minúsculas. Es decir, las cadenas se consideran iguales incluso si hay diferencias en el uso de mayúsculas y minúsculas.

- **Afirmaciones Excepciones**: 

  ¿Cómo comprobar que una función lanzo o no una excepción? Existen afirmaciones especificas para estos casos.

* TRHOW(statement, exception): Esta assertion se utiliza para verificar que una expresión o función arroje una excepción determinada.     
* ANY_THROWS*(statement): Esta assertion se utiliza para verificar que una expresión o función arroje cualquier tipo de excepción.
* EXPECT_NO_THROW(statement): Esta assertion se utiliza para verificar que una expresión o función NO arroje ninguna excepción.

## Fixture: Eliminar código redundante

### Introducción a Test Fixtures

- Text Fixtures permite escribir test mediante la reutilización del código. Siendo realmente útil cuando el entorno de los test son similares. 
- Funciones existentes:
    - SetUp 
        - Llamada antes de cada test. 
    - TearDown 
        - Llamada después de cada test. 
    - SetUpTestCase 
        - Llamada antes y después del test. 
    - TearDownTestCase 
        - Llamada antes y después del test.  
- Macro utilizada -->  
    - **TEST_F**
### Test Fixture

- Pueden darse ocasiones en las que en diversos test se haga uso del mismo código, por ello, es interesante hacer uso de Test Fixture. 
- La inclusión de AccountTestFixture en los TEST_F permite el uso automático de las funciones definidas.

```
class Account 
{ 
public: 
Account(); 
void deposit(double sum); 
void withdraw(double sum); 
double getBalance() const; 

private: 
double mBalance; 
} 
```

```
TEST(AccountTest, TestDeposit) 
{ 
account account; 
account.deposit(10.5); 
ASSERT_EQ(10.5, account.getBalance()); 
} 

TEST(AccountTest, TestDeposit) 
{ 
account account; 
account.deposit(10.5); 
Account.withdraw(3); 
ASSERT_EQ(7.5, account.getBalance()); 
}
```

```
class AccountTestFixture: public testing::Test 
{ 
public: 
void SetUp() override; 
void TearDown() override; 
static void SetUpTestCase override; 
static void TearDownTestCase(); 

protected: 
Account account; 
} 

void AccountTestFixture::SetUp() 
{ 
Account.deposit(10.5); 
} 

void AccountTestFixture::TearDown() 
{ 
}
```

```
TEST_F(AccountTestFixture, TestDeposit) 
{ 
ASSERT_EQ(7.5, account.getBalance()); 
}
```

- Por cada Test Case un nuevo objeto Fixture es creado. Por tanto, el flujo seguido es el siguiente: 
    - Llama al constructor Fixture 
    - Llamada a SetUp 
    - Llama al cuerpo del test 
    - Llamada a TearDown 
    - Llamada al destructor Fixture 

### Test Parametrizados

- Útiles cuando el cuerpo del test coincide, pero los valores introducidos son diferentes. 
- Uso de plantillas, evitando la replicación del código. 
- Macro -->  
    - **TEST_P** 
- Declarar como public SetUpTestCase y TearDownTestCase 
- Para generar macro -->  
    - **INSTANTIATE_TEST_SUITE_P** 
- Posibles generadores --> 
    - Range --> Range(begin, end[, step]) 
    - Values --> Values(x1, x2, xn) 
    - ValuesIn --> ValuesIn(containers & iterators) 
    - Bool --> True & False 
    - Combine --> Combine(gen1, gen2, genn)

```
class Validator 
{ 
public: 
Validator(int low, int high); 
Bool isRange(int valueToTest); 

private: 
int mLow, mHigh; 
}
```

```
class ValidatorFixture: public testing::TestWithParam<int> 
{ 
public: 
private: 
protected: 
Validator mValidator(5, 10) 
} 

TEST_P(ValidatorFixture, TestInRange 
{ 
int param = GetParam(); 
bool isInside = mValidator.inRange(param); 
ASSERT_TRUE(isInside); 
} 

INSTANTIATE_TEST_CASE_P(InRangeTreu, ValidatorFixture, testing::Values(4, 5, 6, 7, 8, 9, 10));
