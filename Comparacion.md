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

