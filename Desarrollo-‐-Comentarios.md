**Etiquetas comunes**:

- `@brief`: Proporciona una breve descripción de la función o clase.
- `@param`: Describe un parámetro de la función. Se utiliza una vez por cada parámetro.
- `@return`: Describe el valor de retorno de la función.
- `@throws` o `@exception`: Describe las excepciones que puede lanzar la función.
- `@deprecated`: Indica que una función o método está obsoleto y no debería usarse.
- `@see`: Proporciona una referencia a otra función, clase o archivo relacionado.
- `@since`: Indica la versión desde la cual una función o clase está disponible.
- `@author`: Indica el autor del código.
- `@version`: Indica la versión del código.
- `@code` y `@endcode`: Se utilizan para incluir bloques de código en la documentación.
- `@example`: Proporciona un ejemplo de cómo usar la función o clase.
- `@file`


```
/**
 * @class TestClass
 * @brief This class is used for testing purposes.
 * @author John Doe
 * @version 1.0
 * @since 2024
 */
class TestClass {
public:
    /**
     * @brief getConfigurations
     * Obtain all configurations created.
     * @return List of Configurations
     */
    std::vector<Configuration> getConfigurations() {
        // Implementación de la función
    }

    /**
     * @brief Set a configuration.
     * @param config The configuration to set.
     * @throws std::invalid_argument if the configuration is invalid.
     */
    void setConfiguration(const Configuration& config) {
        if (!isValid(config)) {
            throw std::invalid_argument("Invalid configuration");
        }
        // Implementación de la función
    }
};
