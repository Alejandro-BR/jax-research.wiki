# JAX Research

Repositorio dedicado a la investigación y experimentación con JAX, una librería de Google para computación numérica y aprendizaje automático.

<img src="https://github.com/Alejandro-BR/jax-research/blob/main/img/jax.png?raw=true" width="150"/>
<img src="https://raw.githubusercontent.com/Alejandro-BR/jax-research/refs/heads/main/img/python.svg" width="100"/>


## ¿Qué es JAX?

JAX es una biblioteca de Python diseñada para computación numérica de alto rendimiento, especialmente para la investigación en aprendizaje automático. Fue desarrollada por Google, con contribuciones de NVIDIA y otros colaboradores de la comunidad. Está hecha para que sea muy similar a NumPy y a Python base, pero con una gran capacidad para utilizar GPUs y TPUs y así aumentar la velocidad de procesamiento.

<!-- <img src="https://github.com/Alejandro-BR/jax-research/blob/main/img/Google.png?raw=true" width="100"/>
<img src="https://github.com/Alejandro-BR/jax-research/blob/main/img/nvidia.png?raw=true" width="100"/> -->

## Principales características de JAX

- API similar a NumPy: `jax.numpy`

- Compilación Just-In-Time (JIT): Convierte funciones Python en código optimizado para ejecutarse más rápido.

- Diferenciación automática: Calcula derivadas de funciones de forma automática.

- Vectorización automática (vmap): Permite aplicar funciones a lotes de datos sin escribir bucles explícitos.

- Ejecución en CPU, GPU y TPU: El mismo código puede ejecutarse en distintos tipos de hardware sin cambios. Solo cambia la instalacion de JAX.

- Alta eficiencia y escalabilidad: Diseñado para trabajos de investigación y modelos de gran tamaño.

- Programación funcional: Se puede usar funciones puras y datos inmutables.

- Integración con librerías de ML: Compatible con frameworks para construir y entrenar modelos.

## Pruebas con JAX

Para las pruebas realizadas en esta investigación se utilizó el cuaderno que se muestra a continuación.
En él se llevan a cabo pruebas prácticas con JAX, con el objetivo de explorar sus principales características y compararlo con otros frameworks de aprendizaje automático.

Todo el cuaderno se ejecutó en Google Colab, aprovechando una GPU T4 gratuita para acelerar los cálculos.

[![jax_tests.ipynb](https://img.shields.io/badge/jax_tests.ipynb-GitHub-181717?style=flat&logo=github&logoColor=white)](notebooks/jax_tests.ipynb)    [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Alejandro-BR/jax-research/blob/main/notebooks/jax_tests.ipynb)    ![Python](https://img.shields.io/badge/python-3.12-blue?style=flat&logo=python&logoColor=white)

## Wiki del proyecto

- [Instalación](Instalacion)
- [JAX Numpy](JAXNumpy)
- [Ecosistema](Ecosistema)
- [Comparación](Comparacion)
- [Bibliografia](Bibliografia)
- [Créditos](Ceditos)

