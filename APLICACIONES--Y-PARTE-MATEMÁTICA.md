<br>

# APLICACIONES

* Los MLP son útiles en la investigación por su capacidad para resolver problemas estocásticamente, lo que a menudo permite soluciones aproximadas para problemas extremadamente complejos, como la aproximación al estado físico.


* Los MLP eran una solución de aprendizaje automático popular en la década de 1980, encontrando aplicaciones en diversos campos, como el reconocimiento de voz, el reconocimiento de imágenes y el software de traducción automática. 

* Los MLP son aproximadores de funciones universales como se muestra en el teorema de Cybenko[*], por lo que pueden usarse para crear modelos matemáticos mediante análisis de regresión. Como la clasificación es un caso particular de regresión cuando la variable de respuesta es categórica, los MLP son buenos algoritmos de clasificación.
---
# PARTE MATEMÁTICA
### APRENDIZAJE   
1. Se inicializan los pesos y umbrales (valores aleatorios próximos a 0).
 
2. Se presenta un patrón "n" de entrenamiento y se propaga hacia la salida, obteniendo la salida de la red "y(n)" 

3. Se evalúa el error cuadrático, "e(n)", cometido por la red para cada patrón. 

4. Se aplica la Regla Delta Generalizada para modificar pesos y umbrales: Se calculan los valores "δ" para todas las neuronas de la capa de salida. Se calcula "δ" para el resto de neuronas, empezando por la última capa oculta y terminando en la capa de entrada. 
<br>
<img src="https://github.com/samantha-pardini/Multilayer-perceptron-classifier-/blob/master/page_14.jpg" 
alt="Title" width="40%">    

5. Se repiten los pasos 2, 3 y 4 para todo el patrón de entrenamiento. 

6. Se evalúa el error total de la red. 

7. Se repite hasta alcanzar el error mínimo de entrenamiento, realizando "m" ciclos. Se pueden establecer otros criterios de parada:  
El error del entrenamiento se estabilice.  
El error de validación se estabilice.  El error de validación aumente. 
