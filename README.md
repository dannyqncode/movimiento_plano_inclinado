# Movimiento de un bloque en un plano inclinado

Análisis del descenso de un bloque por un plano inclinado, con y sin fricción, resuelto por dos caminos: **segunda ley de Newton con cinemática** y **trabajo y energía**. El objetivo es comprobar que ambos conducen a la misma velocidad final.

**Universidad de Nariño** · Facultad de Ciencias Exactas y Naturales<br>
**Asignatura:** Herramientas para la Física II

**Integrantes**
- Danny Arnoby Quenguán
- Maria Fernanda Mera
- Alexa Lorena Naranjo

## El problema

Un bloque parte del reposo en la parte superior del plano y recorre una distancia $d$ hasta el extremo inferior.

| Magnitud | Símbolo | Valor |
|---|---|---|
| Masa | $m$ | 5,0 kg |
| Ángulo del plano | $\theta$ | 30° |
| Distancia sobre el plano | $d$ | 8,0 m |
| Gravedad | $g$ | 9,81 m/s² |
| Velocidad inicial | $v_0$ | 0 m/s |
| Coeficiente de fricción cinética (solo parte B) | $\mu_k$ | 0,20 |

<p align="center">
  <img src="diagrama_plano_inclinado.png" alt="Diagrama de cuerpo libre del bloque" width="550">
</p>

## Método

| | A. Sin fricción | B. Con fricción |
|---|---|---|
| **Newton:** aceleración | $a = g\sin\theta$ | $a = g(\sin\theta - \mu_k\cos\theta)$ |
| **Cinemática:** tiempo y velocidad | $t = \sqrt{2d/a}$, $v_f = \sqrt{2ad}$ | $t = \sqrt{2d/a}$, $v_f = \sqrt{2ad}$ |
| **Energía:** velocidad | $v_f = \sqrt{2gh}$, con $h = d\sin\theta$ | $v_f = \sqrt{2(mgh - f_k d)/m}$, con $f_k = \mu_k mg\cos\theta$ |

## Resultados

| Magnitud | Sin fricción | Con fricción |
|---|---|---|
| Aceleración | 4,905 m/s² | 3,206 m/s² |
| Tiempo de recorrido | 1,806 s | 2,234 s |
| Velocidad final (Newton y cinemática) | 8,859 m/s | 7,162 m/s |
| Velocidad final (energía) | 8,859 m/s | 7,162 m/s |
| Energía cinética final | 196,20 J | 128,23 J |
| Trabajo de la fricción | 0 J | −67,97 J |
| Energía potencial inicial disipada | 0 % | 34,64 % |

- Los dos métodos dan la misma velocidad final, con y sin fricción.
- La fricción reduce la velocidad final un 19,2 % y aumenta el tiempo de recorrido un 23,7 %.
- El porcentaje de energía disipada es $(\mu_k/\tan\theta)\times 100$: no depende de la masa ni de la distancia.

<p align="center">
  <img src="energia_tiempo.png" alt="Energía en función del tiempo, sin fricción y con fricción" width="800">
</p>

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| [`movimiento_plano_inclinado.ipynb`](movimiento_plano_inclinado.ipynb) | Notebook con el desarrollo completo: teoría, cálculos, gráficas y conclusiones |
| [`informe/`](informe/) | Informe escrito en LaTeX, con sus imágenes |
| `diagrama_plano_inclinado.png` | Diagrama de cuerpo libre |
| `posicion_tiempo.png` | Posición en función del tiempo |
| `velocidad_tiempo.png` | Velocidad en función del tiempo |
| `energia_tiempo.png` | Energía en función del tiempo |

## Cómo funciona

El notebook puede leerse directamente en GitHub, con todos los resultados y las gráficas, sin instalar nada. Sus celdas siguen este orden:

1. Definen los datos del problema en unidades SI.
2. Dibujan el diagrama de cuerpo libre.
3. Resuelven el caso sin fricción por ambos métodos.
4. Resuelven el caso con fricción por ambos métodos y calculan la energía disipada.
5. Comparan los resultados en una tabla y generan las gráficas.

Las instrucciones `assert` comprueban que las velocidades coincidan y que el balance de energía se cumpla. Si una comprobación falla, la ejecución se detiene con un error.

### Ejecutarlo

Se desarrolló con Python 3.13, NumPy y Matplotlib.

```bash
git clone https://github.com/dannyqncode/movimiento_plano_inclinado.git
cd movimiento_plano_inclinado
pip install numpy matplotlib notebook
jupyter notebook movimiento_plano_inclinado.ipynb
```

En Jupyter, se usa la opción de reiniciar el kernel y ejecutar todas las celdas. Al hacerlo se vuelven a generar las cuatro imágenes PNG de la carpeta principal.

Para probar otros valores se modifican `m`, `theta_grados`, `d`, `g` o `mu_k` en la primera celda de código. Se debe cumplir $\tan\theta > \mu_k$ para que el bloque acelere hacia abajo, y mantener `v0 = 0`, porque el método de energía supone que parte del reposo. Los valores escritos en los textos y en algunas etiquetas corresponden a los datos originales.

### Compilar el informe

```bash
cd informe
pdflatex movimiento_plano_inclinado.tex
biber movimiento_plano_inclinado
pdflatex movimiento_plano_inclinado.tex
pdflatex movimiento_plano_inclinado.tex
```
