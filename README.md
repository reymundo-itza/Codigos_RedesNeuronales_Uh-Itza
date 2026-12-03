# Introducción a la solución de ecuaciones diferenciales usando redes neuronales

**Miguel Ángel Uh Zapata · Reymundo Ariel Itzá Balam**
Investigadores por México, Secihti · Cimat, Unidad Mérida

Este repositorio contiene los códigos que acompañan al libro *Introducción a la solución de ecuaciones diferenciales usando redes neuronales*. Cada programa reproduce un ejemplo del texto, para que el lector pueda **corroborar los datos, tablas y figuras presentados**, modificarlos y experimentar por su cuenta.

La idea es simple: ver cómo funcionan realmente las redes neuronales, **sin nada oculto**. Por eso los códigos son breves, legibles y siguen paso a paso lo que se explica en el libro.

---

## Estructura del repositorio

Los códigos están organizados en una carpeta por capítulo del libro (capítulos 2 a 6). Cada carpeta contiene los cuadernos de Jupyter (`.ipynb`) de los ejemplos de ese capítulo, listos para abrirse en Google Colab.

El nombre de cada archivo corresponde al número de código del libro: `Codigo2_1_...` es el **Código 2.1**, `Codigo5_3_...` el **Código 5.3**, etc. Al inicio de cada cuaderno se describe el problema que resuelve.

```
Codigos_RedesNeuronales_Uh-Itza/
├── README.md
├── LICENSE
├── cap02/   Codigo2_1 ... Codigo2_3
├── cap03/   Codigo3_1 ... Codigo3_4
├── cap04/   Codigo4_1 ... Codigo4_3
├── cap05/   Codigo5_1 ... Codigo5_8
└── cap06/   Codigo6_1, Codigo6_2   
```

| Carpeta | Capítulo | Códigos |
|---|---|---|
| [`cap02/`](cap02/) | Introducción a las redes neuronales artificiales | 3 |
| [`cap03/`](cap03/) | Ajustes de curvas usando redes neuronales | 4 |
| [`cap04/`](cap04/) | Redes neuronales informadas por la física para ecuaciones en 1D | 3 |
| [`cap05/`](cap05/) | Redes neuronales informadas por la física para ecuaciones en 2D | 8 |
| [`cap06/`](cap06/) | Modelado de la transferencia de calor en tres dimensiones mediante PINNs | 2 |

---

## Contenido por capítulo

### Capítulo 2 · Introducción a las redes neuronales artificiales

| Código | Archivo | Descripción |
|---|---|---|
| 2.1 | `Codigo2_1_Ejemplo1.ipynb` | Ejemplo 1: red lineal con un solo dato, entrenada por descenso de gradiente. |
| 2.2 | `Codigo2_2_Ejemplo2.ipynb` | Ejemplo 2: red lineal con múltiples datos; comparación con mínimos cuadrados. |
| 2.3 | `Codigo2_3_Ejemplo3.ipynb` | Ejemplo 3: red de dos capas con función de activación tanh y retropropagación. |

### Capítulo 3 · Ajustes de curvas usando redes neuronales

| Código | Archivo | Descripción |
|---|---|---|
| 3.1 | `Codigo3_1_Lagrange.ipynb` | Interpolación usando polinomios de Lagrange. |
| 3.2 | `Codigo3_2_Splines.ipynb` | Interpolación usando splines cúbicos. |
| 3.3 | `Codigo3_3_NN_Interpolacion.ipynb` | Interpolación usando redes neuronales (PyTorch). |
| 3.4 | `Codigo3_4_NN_AjusteCurva.ipynb` | Ajuste de curvas a datos con ruido usando redes neuronales. |

### Capítulo 4 · PINNs para ecuaciones en 1D

| Código | Archivo | Descripción |
|---|---|---|
| 4.1 | `Codigo4_1_DiferenciasFinitas.ipynb` | Solución por diferencias finitas de la ecuación 1D $u_{xx} + \kappa u = g$ con condiciones de Dirichlet. |
| 4.2 | `Codigo4_2_PINN_Eliptica1D.ipynb` | Solución con redes neuronales (PINN) de la ecuación 1D $u_{xx} = g$ con condiciones de Dirichlet. |
| 4.3 | `Codigo4_3_PINN_Oscilador.ipynb` | PINN para un oscilador armónico simple $u_{xx} + 4\pi^2 u = 0$ con condiciones de Dirichlet. |

### Capítulo 5 · PINNs para ecuaciones en 2D

| Código | Archivo | Descripción |
|---|---|---|
| 5.1 | `Codigo5_1_PINN_Ejemplo1.ipynb` | Ejemplo 1: ecuación de Laplace 2D con condiciones de Dirichlet; puntos tomados de una malla uniforme. |
| 5.2 | `Codigo5_2_PINN_Ejemplo2.ipynb` | Ejemplo 2: ecuación de Laplace 2D con condiciones de Dirichlet; puntos aleatorios (hipercubo latino). |
| 5.3 | `Codigo5_3_PINN_Ejemplo3.ipynb` | Ejemplo 3: ecuación de Laplace 2D con condiciones de frontera mixtas (Dirichlet y Neumann); puntos aleatorios. |
| 5.4 | `Codigo5_4_PINN_Ejemplo4.ipynb` | Ejemplo 4: ecuación de Poisson 2D con condiciones de Dirichlet; puntos aleatorios (hipercubo latino). |
| 5.5 | `Codigo5_5_Ejemplo5.ipynb` | Ejemplo 5: ecuación de Laplace 2D en un círculo con condiciones de Dirichlet; malla generada con pygmsh. |
| 5.6 | `Codigo5_6_PINN_Ejemplo6.ipynb` | Ejemplo 6: ecuación de Laplace 2D en un cuadrado con un círculo interior; Dirichlet en el cuadrado y Neumann en el círculo; malla con pygmsh. |
| 5.7 | `Codigo5_7_DiferenciasFinitas.ipynb` | Solución por diferencias finitas de la ecuación de Poisson 2D con condiciones de Dirichlet. |
| 5.8 | `Codigo5_8_ElementoFinito.ipynb` | Solución por elemento finito del Ejemplo 6 (cuadrado con círculo interior); malla con pygmsh. |

### Capítulo 6 · Transferencia de calor en 3D mediante PINNs

| Código | Archivo | Descripción |
|---|---|---|
| 6.1 | `Codigo6_1_Ejemplo1.ipynb` | Ejemplo 1: ecuación de Poisson 3D con condiciones de Dirichlet en el cubo $[0,1]^3$; puntos de una malla uniforme. |
| 6.2 | `Codigo6_2_Ejemplo2.ipynb` | Ejemplo 2: temperatura estacionaria en un almacén (Laplace 3D) con condiciones mixtas: Dirichlet en la puerta y dos ventilas, Neumann homogénea en el resto de las paredes; puntos aleatorios. |

---

## Cómo ejecutar los códigos

### En Google Colab (recomendado, sin instalar nada)

Todos los códigos pueden ejecutarse directamente en [Google Colab](https://colab.research.google.com/): abre el cuaderno desde GitHub (*Archivo → Abrir cuaderno → GitHub*) o súbelo a Colab, y ejecuta las celdas. Colab ya incluye NumPy, Matplotlib, SciPy, SymPy, PyTorch y scikit-image. Los códigos 5.5, 5.6 y 5.8 traen al inicio las líneas para instalar Gmsh y pygmsh.

### En tu computadora

Requisitos:

- Python 3.10 o superior
- NumPy, Matplotlib, SciPy, SymPy
- PyTorch (capítulos 3 a 6)
- pygmsh y Gmsh (códigos 5.5, 5.6 y 5.8)
- scikit-image (capítulo 6)

Instalación:

```bash
pip install numpy matplotlib scipy sympy torch pygmsh scikit-image
```

Gmsh se instala aparte (en Linux: `sudo apt-get install gmsh`). Al ejecutar los cuadernos fuera de Colab, omite las líneas que empiezan con `!apt-get` y `!pip`.

> 📌 Las figuras 3D del código 6.2 pueden tardar un poco en dibujarse.

---

## Una nota sobre los resultados

> ⚠️ **Los resultados pueden variar ligeramente respecto a los del libro.**
>
> Los pesos y sesgos de las redes se inicializan de forma aleatoria y, de manera intencional, **no se fija una semilla**. Por ello, al ejecutar un mismo código varias veces se obtienen valores un poco diferentes: el error final, perdida total, perdidas parciales o la forma exacta de una curva pueden cambiar.
>
> Esto no es un error: es parte de cómo funcionan las redes neuronales. Las tendencias, el comportamiento general y las conclusiones del libro se mantienen. Si deseas reproducir siempre el mismo resultado, puedes fijar una semilla al inicio del código, por ejemplo:
>
> ```python
> import numpy as np, torch
> np.random.seed(0)
> torch.manual_seed(0)
> ```

---

## Autores

| | Correo | ORCID |
|---|---|---|
| **Miguel Ángel Uh Zapata** | angeluh@cimat.mx | [0000-0001-8693-0310](https://orcid.org/0000-0001-8693-0310) |
| **Reymundo Ariel Itzá Balam** | reymundo.itza@cimat.mx | [0000-0002-7908-7262](https://orcid.org/0000-0002-7908-7262) |

Investigadores por México de la Secihti, comisionados al Centro de Investigación en Matemáticas (Cimat), Unidad Mérida. Trabajan juntos desde 2017 en el diseño de métodos numéricos para ecuaciones diferenciales parciales.

## Cómo citar

```
M. A. Uh Zapata y R. A. Itzá Balam. 
Introducción a la solución de ecuaciones diferenciales usando redes neuronales. 
Investigadores por México, Centro de Investigación en Matemáticas, 2026.
```

## Licencia

Los códigos de este repositorio se distribuyen bajo la [licencia MIT](LICENSE): puedes usarlos, copiarlos, modificarlos y compartirlos libremente, siempre que conserves el aviso de autoría. Si los utilizas en clases, cursos o trabajos académicos, te agradecemos citar el libro.

## Contacto

Comentarios, dudas o errores encontrados: abre un *issue* en este repositorio o escríbenos a cualquiera de los correos anteriores.
