https://google.github.io/googletest/reference/testing.html (en el apartado de friend_test y testing private code)

### ¿Qué es `FRIEND_TEST`?

`FRIEND_TEST` es una macro de Google Test que permite declarar pruebas específicas como amigas de una clase. Esto significa que esas pruebas tendrán acceso directo a los métodos y atributos privados o protegidos de la clase bajo prueba.


```
#include <gtest/gtest.h>

// Clase bajo prueba
class MiClase {
public:
    explicit MiClase(int valor) : valor_privado(valor) {}
    
    int ObtenerValor() const {
        return valor_privado;
    }

    // Declarar pruebas específicas como amigas
    FRIEND_TEST(MiClaseTest, **AccesoAtributoPrivado**);
    FRIEND_TEST(MiClaseTest, **AccesoMetodoPrivado**);
    
private:
    int valor_privado;
    
    int MetodoPrivado(int a, int b) 
    {
        return a + b;
    }
};


TEST(MiClaseTest, **AccesoAtributoPrivado**) {
    MiClase mi_clase(10);  // Crear instancia de MiClase
    ASSERT_EQ(mi_clase.valor_privado, 10);  // Acceder directamente al atributo privado
}

TEST(MiClaseTest, **AccesoMetodoPrivado**) {
    MiClase mi_clase(0);  
    ASSERT_EQ(mi_clase.MetodoPrivado(3, 4), 7);  
}

```

## `friend` VS `FRIEND_TEST`

Cuando usas `friend`, estás declarando que otra clase o función específica puede acceder a los miembros privados o protegidos de una clase. Este mecanismo es parte del lenguaje C++ y no está relacionado directamente con Google Test.

`FRIEND_TEST` es una **macro específica de Google Test** diseñada para declarar funciones de prueba individuales como amigas de una clase. Es más limitada que `friend`, ya que solo sirve para las pruebas creadas con la macro `TEST`.

## Fixture `FRIEND_TEST`

Si quisieras usar un **fixture** y también acceder a miembros privados/protegidos de una clase, el enfoque con `FRIEND_TEST` no es aplicable directamente. 
	Esto se debe a que `FRIEND_TEST` funciona únicamente con pruebas definidas usando `TEST`, no con pruebas basadas en fixtures que usan `TEST_F`.

Sin embargo, para pruebas basadas en **fixtures** (`TEST_F`), debes declarar **la clase del fixture como amiga** en lugar de usar `FRIEND_TEST`. Esto otorga acceso a los miembros privados/protegidos de la clase bajo prueba desde cualquier prueba que use ese fixture.

```
#include <gtest/gtest.h>

class MiClase {
public:
    explicit MiClase(int valor) : valor_privado(valor) {}
    
    int ObtenerValor() const {
        return valor_privado;
    }
    
    // Declarar la clase de prueba como amiga
    friend class MiClaseFixture;
    
private:
    int valor_privado;

    int MetodoPrivado(int a, int b) {
        return a + b;
    }
};

// Clase de prueba (Fixture)
class MiClaseFixture : public ::testing::Test {
protected:
    // Instancia de la clase bajo prueba
    MiClase mi_clase{42};  
};

TEST_F(MiClaseFixture, AccesoAtributoPrivado) {
    // Acceso directo al atributo privado gracias a la amistad
    ASSERT_EQ(mi_clase.valor_privado, 42);
}

TEST_F(MiClaseFixture, AccesoMetodoPrivado) {
    // Llamada directa al método privado gracias a la amistad
    ASSERT_EQ(mi_clase.MetodoPrivado(3, 4), 7);
}
```


