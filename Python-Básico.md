Aquí hay una visión general de cómo se implementa la programación orientada a objetos en Python:

1. **Clases y objetos:**
    - En Python, una clase es una plantilla para crear objetos. Define los atributos y métodos que tendrán los objetos creados a partir de ella.
    - Un objeto es una instancia de una clase. Se crea utilizando la palabra clave `class`.
2. **Atributos y métodos:**
    - Los atributos son variables asociadas a un objeto y representan sus datos.
    - Los métodos son funciones asociadas a un objeto y se utilizan para realizar operaciones en los datos del objeto.
3. **Encapsulación:**
    - Python permite controlar el acceso a los atributos y métodos de un objeto utilizando modificadores de acceso como público, protegido y privado, aunque no de forma tan estricta como otros lenguajes como Java.
4. **Herencia:**
    - Python admite la herencia, lo que significa que una clase puede heredar atributos y métodos de otra clase. Esto promueve la reutilización del código y la creación de jerarquías de clases.
5. **Polimorfismo:**
    - Python también soporta polimorfismo, lo que permite que objetos de diferentes clases sean tratados de manera uniforme si tienen métodos con el mismo nombre.

Python es un lenguaje de programación de alto nivel.

## Comentarios

```
# Este es un comentario de una línea en Python
```

## Variables

Puedes crear variables simplemente asignándoles un valor. No es necesario declarar el tipo de variable, ya que Python es de tipado dinámico.

```
nombre = "Juan"
edad = 25
altura = 1.75
```
## Impresión de pantalla

```
print("Hola, mundo!")
```
## Indentación

Python utiliza sangrado (espacios en blanco al principio de una línea) para definir bloques de código. Es importante mantener una consistencia en la indentación para que el código sea legible y funcione correctamente.

```
if edad >= 18:
    print("Eres mayor de edad")
else:
    print("Eres menor de edad")
```

## Tipos de datos básicos

```
entero = 42
flotante = 3.14
cadena = "Hola"
booleano = True
```

## Operadores

```
suma = 5 + 3
resta = 7 - 2
multiplicacion = 4 * 6
division = 10 / 2
modulo = 10 % 3
```

## Condicionales

```
if edad >= 18:
    print("Eres mayor de edad")
elif edad >= 13:
    print("Eres adolescente")
else:
    print("Eres un niño")
```

## Bucles

```
# Bucle for
for i in range(5):
    print(i)

# Bucle while
contador = 0
while contador < 5:
    print(contador)
    contador += 1
```

## Funciones

```
def suma(a, b):
    return a + b
```

