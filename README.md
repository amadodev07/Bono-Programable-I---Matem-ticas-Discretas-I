# Bono de Programación — Matemáticas Discretas I

Universidad Nacional de Colombia - Sede Bogotá  
Asignatura: Matemáticas Discretas I 
Docente: Jhoan Sebastian Tenjo García  
Estudiante: Brayan Santiago Amado Mejía
Correo: bamado@unal.edu.co  

---

## Descripción

Este repositorio contiene la solución a dos problemas de combinatoria implementados en un Jupyter Notebook. Cada problema incluye explicación matemática, fórmulas en LaTeX, código modular en Python, pruebas exhaustivas y manejo robusto de errores.

### Problemas Resueltos

| # | Problema | Fórmula base |
|---|----------|-------------|
| 1 | Permutaciones Circulares | (n-1)! |
| 2 | Coeficientes Multinomiales (palabras con letras repetidas) | $\frac{n!}{n_1! \cdot n_2! \cdots n_k!}$ |

---

## Instalación y Ejecución

### Requisitos previos

- Python 3.10+ instalado en el sistema.
- Jupyter Notebook o JupyterLab (o VS Code con la extensión de Jupyter).

### Pasos de instalación

```bash
# 1. Clonar el repositorio
git clone <https://github.com/amadodev07/Bono-Programable-I---Matem-ticas-Discretas-I>
cd <Bono-Programable-I---Matem-ticas-Discretas-I>

# 2. (Opcional) Crear un entorno virtual
python -m venv venv
# Windows:
venv\Scripts\activate

# 3. Instalar Jupyter (si no está instalado)
pip install jupyter

# 4. Ejecutar el notebook
jupyter notebook bono_combinatoria.ipynb
```

### Ejecución en VS Code

1. Abrir el archivo bono_combinatoria.ipynb en VS Code.
2. Asegurarse de tener la extensión Jupyter (ms-toolsai.jupyter) instalada.
3. Seleccionar un kernel de Python 3.10+.
4. Ejecutar todas las celdas con "Run All" (Ctrl+Shift+Enter).

### Dependencias

Este notebook utiliza únicamente la biblioteca estándar de Python — no se requiere instalar ningún paquete adicional:

- math (factorial, comb)
- itertools (permutations)
- collections (Counter)
- typing (Optional)
- functools (reduce)
- operator (mul)

---

## Explicación Matemática

### Problema 1: Permutaciones Circulares

Las permutaciones circulares cuentan las formas de organizar n objetos distintos en un arreglo cíclico (ej. una mesa redonda). La clave es que en un círculo, las rotaciones de un mismo arreglo son equivalentes.

- Fórmula base: (n-1)!  
- Justificación: De las n! permutaciones lineales, cada arreglo circular se repite n veces por rotación, por lo que se divide entre n.

Restricciones implementadas:

| Restricción | Descripción | Fórmula |
|------------|-------------|---------|
| A | Dos personas deben quedar juntas | (n-2)! × 2! |
| B | Dos personas NO pueden quedar juntas | (n-1)! - (n-2)! × 2 |
| C | Un líder en el medio de dos personas | (n-3)! × 2! |
| D | Grupos separados entre sí | Inclusión-exclusión |

### Problema 2: Coeficientes Multinomiales

Cuenta cuántas palabras distintas se pueden formar reordenando las letras de una palabra con repeticiones.

- Fórmula: $\frac{n!}{n_1! \cdot n_2! \cdots n_k!}$
- Donde n es el total de letras y $n_i$ es la frecuencia de la i-ésima letra distinta.

Modos de entrada:
- Modo A: Ingresando una palabra directamente (ej. "BANANA").
- Modo B: Ingresando n y una lista de frecuencias (ej. n=9, frecuencias=[4, 3, 2]).

---

## Ejemplos de Entrada y Salida

### Problema 1 — Permutaciones Circulares

```
Entrada: n = 5, restricción = dos personas juntas
Salida:
  
    RESULTADOS — Permutaciones Circulares (n = 5)
  
    - Permutaciones circulares de 5 objetos: 24
    - Restricción A — Dos personas JUNTAS: 12
  
```

### Problema 2 — Coeficientes Multinomiales

```
Entrada (Modo A): palabra = "BANANA"
Salida:
  
    RESULTADO — Modo A (por palabra)
    Palabra: BANANA
    Frecuencias por letra: {'B': 1, 'A': 3, 'N': 2}
    n (total de letras): 6
    Palabras distintas: 60
  

Entrada (Modo B): n = 9, frecuencias = [4, 3, 2]
Salida:
  
    RESULTADO — Modo B (por frecuencias)
    Frecuencias: [4, 3, 2]
    n (total de letras): 9
    Palabras distintas: 1,260
  
```

---

## Evidencias de Ejecución de Pruebas

El notebook incluye 5 pruebas por problema:

### Validación de errores

Ambos problemas incluyen pruebas de manejo de errores para:
- Entradas no numéricas (TypeError)
- Valores negativos o fuera de dominio (ValueError)
- Listas vacías, frecuencias inconsistentes
- Personas repetidas entre grupos
- Palabras vacías

---

## Estructura del Repositorio

```
.
├── bono_combinatoria.ipynb   # Notebook principal con los dos problemas
└── README.md                 # Este archivo
```

---

##  Notas

- El notebook utiliza únicamente la biblioteca estándar de Python
- Las extensiones creativas incluyen generación visual de arreglos circulares y enumeración exhaustiva de permutaciones únicas.
- Todas las funciones incluyen tipado, docstrings y validación de entradas.

