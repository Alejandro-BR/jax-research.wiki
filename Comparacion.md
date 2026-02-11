# Clasificación de imágenes con CIFAR-10 en tres frameworks

El **dataset [`CIFAR-10`](https://www.cs.toronto.edu/~kriz/cifar.html)** es un conjunto de datos ampliamente utilizado en visión por computador que contiene **60 000 imágenes a color de 32×32 píxeles**, distribuidas en **10 clases**: avión, automóvil, pájaro, gato, ciervo, perro, rana, caballo, barco y camión. Cada clase cuenta con 6 000 imágenes, lo que lo convierte en un benchmark estándar para evaluar modelos de clasificación de imágenes.

El objetivo de este ejercicio es **comparar la implementación de una red neuronal convolucional (CNN)** para clasificación multiclase utilizando tres frameworks de deep learning:

1. **PyTorch**
2. **JAX**
3. **Keras / TensorFlow**

En este ejercicio se abordarán los siguientes puntos:

* Carga y normalización de imágenes.
* Definición de la misma **arquitectura de red convolucional** en los tres frameworks.
* Entrenamiento y evaluación del modelo en cada framework.
* Comparación de sintaxis, facilidad de uso, rendimiento en GPU y flexibilidad de cada herramienta.

De esta manera, se podrá observar cómo **la misma tarea de clasificación de imágenes** puede implementarse en distintos ecosistemas de deep learning, destacando las diferencias en estilo de programación, abstracción y rendimiento computacional.

![cifa10](https://github.com/Alejandro-BR/jax-research/blob/main/img/cifar10_ia.png?raw=true)

`avión | coche | pájaro | gato | ciervo | perro | rana | caballo | barco |  camión`

# Comparación

Para estas pruebas se creará la misma estructura de red neuronal en los tres frameworks. En el caso de TensorFlow, se utilizará Keras integrado, ya que viene incluido de forma nativa. En los demás casos, aunque Keras es compatible, no viene integrado por defecto y debe utilizarse por separado, por lo que no lo utilizaremos.

En términos de velocidad al entrenar los modelos, se observa una diferencia notable: TensorFlow destaca y supera ampliamente a los otros dos frameworks en este aspecto, al menos en este caso concreto.

Para modelos científicos y experimentación con aceleración JAX suele ser el más rápido. pero para redes neuronales estándar y proyectos de producción, TensorFlow/Keras puede superar a JAX en velocidad y estabilidad. Por lo que esto tiene sentido.

En términos de claridad y facilidad de uso, desde mi punto de vista, TensorFlow se lleva la ventaja sobre los demás frameworks. Sin embargo, utilizando Keras en los otros frameworks, esta diferencia podría reducirse.

En este caso entrené los modelos una vez a lo que saliera, sin optimizarlos ni ejecutarlos varias veces hasta que mejoren, por lo que los tres salen de las mismas bajas condiciones a primera vista.

Podemos ver unas gráficas que compararán la precisión de los modelos.
Aunque, como expliqué anteriormente, esto no refleja la realidad completa, porque a cada uno habría que optimizarlo para obtener su mejor desempeño. Sin embargo, a rasgos generales, un modelo sencillo sin optimización y sin volver a entrenarse con las mismas épocas y parámetros dio estos resultados en el primer intento.

![img_test](https://github.com/Alejandro-BR/jax-research/blob/main/img/img_test.png?raw=true)

![vs_models](https://github.com/Alejandro-BR/jax-research/blob/main/img/vs_models.png?raw=true)

Podemos observar que TensorFlow con Keras y PyTorch están bastante igualados, mientras que JAX queda un poco por detrás.

* **Keras / TensorFlow** obtuvo la mayor precisión en test, mostrando un desempeño sólido en CIFAR-10.
* **PyTorch** fue competitivo, con precisión ligeramente inferior a TensorFlow.
* **JAX** tuvo la precisión más baja, probablemente por su implementación más manual y menos optimizada.

# Conclusión

La comparación muestra que, aunque JAX es flexible y potente, lograr un rendimiento similar al de frameworks con APIs de alto nivel como Keras o PyTorch requiere más ajuste y cuidado en la implementación.

Aunque en su estado actual, los tres frameworks no alcanzaron una precisión realmente alta.

En general, la elección del framework dependerá del objetivo del proyecto, el tipo de modelo y la preferencia por claridad, flexibilidad o velocidad de ejecución.

Y para mi gusto, en estas pruebas que realicé, me resultó mucho más agradable trabajar con TensorFlow. Sin embargo, si implementara los otros dos frameworks utilizando Keras, probablemente la experiencia sería bastante similar.

