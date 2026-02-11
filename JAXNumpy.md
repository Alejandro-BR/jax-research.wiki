# JAX Numpy

![jnp](https://github.com/Alejandro-BR/jax-research/blob/main/img/np_vs_jnp.webp?raw=true)

[jax.numpy](https://docs.jax.dev/en/latest/jax.numpy.html) es como NumPy, pero acelerado y diferenciable, y jnp es solo el nombre corto que usamos para llamar a esas funciones.

A diferencia de Numpy, que solo se ejecuta en CPU, JAX admite operaciones de matriz en múltiples aceleradores, incluyendo CPU, GPU y TPU. Esta capacidad permite a JAX gestionar eficientemente cálculos a gran escala y tareas de aprendizaje profundo, aprovechando el procesamiento paralelo para aumentar significativamente el rendimiento.

```python
import jax.numpy as jnp
```

## Consideraciones importantes al usar JAX

### 1. Inmutabilidad
   - Los arrays de JAX son **inmutables**. No se pueden modificar directamente como en NumPy.
   - Para actualizar valores específicos se usan `.at[index].set(valor)`:

### 2. Funciones puras

   * JAX requiere que las funciones sean **puras**: siempre devuelven la misma salida para la misma entrada y no modifican estados externos.
   * JAX no puede compilar funciones que alteren variables globales
  

### 3. Indexación fuera de límites

   * NumPy lanza `IndexError` si un índice está fuera de rango. JAX ajusta el índice al límite válido.

### 4. Entradas deben ser arrays

* JAX no acepta directamente listas o tuplas en operaciones numéricas.
* Hay que **transformarlas a un array de JAX (`jnp.array`)** antes de usarlas.

### 5. Tipos de datos

Los tipos de datos son prácticamente iguales a NumPy.

