### 1. **¿Qué es un Mock?**

Un **mock** es un objeto "falso" que reemplaza a un objeto real en las pruebas. En lugar de usar la implementación real de una clase, el mock simula su comportamiento y te permite controlar sus respuestas.

Esto es útil cuando:

- La clase original es compleja o depende de recursos externos (como bases de datos o redes).
- Quieres verificar cómo interactúa tu código con esa clase sin usar su implementación real.

### 2. **Pasos del Mocking en Google Mock**

Google Mock te permite:

1. **Definir un mock**: Crear una versión simulada de una clase mediante una subclase que sobrescribe sus métodos.
2. **Configurar el comportamiento del mock**: Especificar qué valores deben devolver los métodos simulados cuando sean llamados.
3. **Verificar las interacciones**: Comprobar que los métodos del mock fueron llamados con los argumentos correctos.

### 3. **Ejemplo Sencillo**

1. **Clase Original**

```
class DataProvider 
{
public:
    virtual ~DataProvider() = default;
    virtual std::string getName() const = 0;
    virtual int getAge() const = 0;
    virtual std::string getStatus() const = 0;
};
```

2. **Mock Clase Original**

```
#include <gmock/gmock.h>

class MockDataProvider : public DataProvider 
{
public:
    MOCK_METHOD(std::string, getName, (), (const, override));
    MOCK_METHOD(int, getAge, (), (const, override));
    MOCK_METHOD(std::string, getStatus, (), (const, override));
};
```

3. **Configurar Mock**

```
MockDataProvider mockProvider;

EXPECT_CALL(mockProvider, getName())
    .WillOnce(::testing::Return("John Doe"));
EXPECT_CALL(mockProvider, getAge())
    .WillOnce(::testing::Return(30));
EXPECT_CALL(mockProvider, getStatus())
    .WillOnce(::testing::Return("active"));
```

4. **Utilizar Mock**

```
TEST(CreateJsonTest, GeneratesCorrectJsonWithMockedData) 
{
    MockDataProvider mockProvider;
    
    EXPECT_CALL(mockProvider, getName())
        .WillOnce(::testing::Return("John Doe"));
    EXPECT_CALL(mockProvider, getAge())
        .WillOnce(::testing::Return(30));
    EXPECT_CALL(mockProvider, getStatus())
        .WillOnce(::testing::Return("active"));
        
    json expectedJson = 
    {
        {"name", "John Doe"},
        {"age", 30},
        {"status", "active"}
    };
    
    json resultJson = createJson(mockProvider);
    
    EXPECT_EQ(resultJson, expectedJson);
}
```

### 3. **Matchers**

Los matchers se utilizan para verificar los argumentos con los que se llaman los métodos simulados.

```
#include <gtest/gtest.h>
#include <gmock/gmock.h>

class Calculadora {
public:
    virtual int Multiplica(int a, int b) {
        return a * b;
    }
};

class MockCalculadora : public Calculadora {
public:
    MOCK_METHOD(int, Multiplica, (int a, int b), (override));
};

using ::testing::_;
using ::testing::Gt;
using ::testing::Lt;

TEST(MockCalculadoraTest, MultiplicaMatcher) {
    MockCalculadora mockCalc;

    // Espera que Multiplica se llame con el primer argumento mayor que 0 y el segundo menor que 10
    EXPECT_CALL(mockCalc, Multiplica(Gt(0), Lt(10)))
        .WillOnce(::testing::Return(20));

    EXPECT_EQ(mockCalc.Multiplica(2, 5), 20);
}
```

### Matchers Comunes

- `_`: Coincide con cualquier valor.
- `Gt(val)`: Coincide con valores mayores que `val`.
- `Lt(val)`: Coincide con valores menores que `val`.
- `Eq(val)`: Coincide con valores iguales a `val`.
- `Ne(val)`: Coincide con valores diferentes a `val`.
- `Ge(val)`: Coincide con valores mayores o iguales a `val`.
- `Le(val)`: Coincide con valores menores o iguales a `val`.