# LIMITACIONES
* El Perceptrón Multicapa no extrapola bien, es decir, si la red se entrena mal o de manera insuficiente, las salidas pueden ser imprecisas.

* La existencia de mínimos locales en la función de error dificulta considerablemente el entrenamiento, pues una vez alcanzado un mínimo el entrenamiento se detiene aunque no se haya alcanzado la tasa de convergencia fijada.

# VENTAJAS
* Es capaz de crear modelos no lineales
* Puede entrenar un modelo en tiempo real haciendo uso del método partial_fit, que actualiza el modelo con una única iteración con los datos que se incluyan como argumentos.

