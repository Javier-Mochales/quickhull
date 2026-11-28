# Proyecto Final 4: Quickhull. Contexto completo para preparar la presentación

Este documento recoge todo lo que hay que saber del proyecto para montar la presentación: qué pide el enunciado, qué hemos hecho, cómo funciona el algoritmo, cómo se usa el applet, qué decisiones tomamos y por qué, los resultados que hemos medido y la bibliografía. Al final hay una propuesta de estructura y una lista de preguntas que puede hacer el profesor, pero la estructura final la decides tú.

**Autores:** Javier Martínez Berenguer, Javier Mochales López, Ignacio Mascarell Agundez.
**Asignatura:** Geometría Computacional, 3.º iMAT, Universidad Pontificia Comillas (ICAI), curso 2026-2027.

---

## 1. Enlaces

| Qué | Dónde |
|---|---|
| Web (lo que se entrega y se enseña) | https://javier-mochales.github.io/quickhull/ |
| Applet (página aparte) | https://javier-mochales.github.io/quickhull/applet.html |
| Repositorio con todo el código | https://github.com/Javier-Mochales/quickhull |
| Enunciado | `PROYECTO/Proyecto Final 4.pdf` |
| Apuntes del tema (Quickhull: diapositivas 24 a 27) | `apuntes_examenes/Tema2B (Cierres Convexos).pdf` |

La web está en **inglés** (textos, applet y código). La presentación puede ser en español sin problema; los nombres de los botones del applet sí aparecerán en inglés.

---

## 2. Qué pide el enunciado

> Diseñar una web interactiva SageMath que permita calcular el **cierre convexo de una nube de puntos con un algoritmo Quickhull**.

Pasos que pide:
1. **Búsqueda bibliográfica** del algoritmo.
2. **Construcción con SageMath del applet**.
3. **Diseño de la web interactiva**, con al menos estos apartados:
   - Introducción (explicación del algoritmo).
   - Instrucciones (cómo usar el applet).
   - "Acceso a Lanzar applet interactiva ahora".
   - Discusión y aplicaciones reales.

**Cómo lo cubrimos:**

| Requisito | Dónde está en la web |
|---|---|
| Búsqueda bibliográfica | Sección *References*: 15 referencias con DOI, citadas en el texto como [n] |
| Applet SageMath | `applet.html`: código en SageMath ejecutándose en SageMathCell |
| Introducción | Sección *Introduction* |
| Instrucciones | Sección *Instructions* |
| Acceso a lanzar el applet | Botón *Launch interactive applet now*, en la portada y en su propia sección |
| Discusión y aplicaciones reales | Sección *Discussion and real-world applications* |

---

## 3. Qué hay en la web, sección por sección

### Portada
- Título, autores, asignatura y el botón **Launch interactive applet now**.
- **Animación en bucle**: una nube de puntos gira (como un icono de carga) mientras se construye su cierre convexo con Quickhull. El anillo exterior se llena según avanza el algoritmo. Es una ilustración en JavaScript; el cálculo real está en el applet de SageMath (lo pone debajo de la animación).
- Botón de **modo claro / oscuro** arriba a la derecha.

### Introduction
1. **Metáfora de los clavos y la goma elástica**: el cierre convexo es la forma que adopta una goma estirada alrededor de unos clavos.
2. **Tablero interactivo**: el visitante puede arrastrar puntos, añadir puntos (clic en un hueco) y quitar puntos (doble clic). El cierre se recalcula al momento y abajo pone "N points, H on the hull".
3. **Definición formal**: $CH(S)$ es el menor conjunto convexo que contiene a $S$; su borde es un polígono convexo cuyos vértices son puntos de $S$.
4. **"Quickhull in four moves"**: cuatro figuras numeradas (Split, Find the farthest point, Discard, Repeat).
5. **"Why it works"**: las dos ideas que justifican el algoritmo.
6. **Fórmula del área signada** y por qué basta para todo.
7. **Pseudocódigo** con la notación de los apuntes.
8. **Tabla de complejidad** (mejor caso, caso típico y peor caso) y un aviso sobre el peor caso.

### Instructions
Seis pasos numerados para usar el applet, la leyenda de colores y tres experimentos sugeridos.

### Launch interactive applet now
Bloque destacado con el botón que lleva a `applet.html`.

### Discussion and real-world applications
- Tabla comparando Quickhull con Jarvis, Graham, divide y vencerás, incremental y Chan.
- Resultados de nuestra comparativa con Graham.
- Notas de implementación.
- Quickhull en más dimensiones (Qhull).
- Cinco aplicaciones reales.

### References
15 referencias en orden alfabético.

---

## 4. El algoritmo (resumen para las diapositivas)

### Idea
Quickhull aplica la estrategia de **quicksort**: dividir el problema alrededor de un pivote, descartar lo que ya está resuelto y repetir en los trozos. Aquí el pivote es un punto que **seguro que está en el cierre**: el más lejano a una recta divisoria. Lo propusieron de forma independiente **Eddy (1977)** y **Bykat (1978)**.

### Los cuatro pasos
1. **Split (dividir).** Los puntos con menor y mayor $x$, $a$ y $b$, siempre están en el cierre. La recta $ab$ parte la nube en dos mitades que se resuelven por separado.
2. **Find the farthest point.** En una mitad, se toma el punto $c$ más lejano a la recta $ab$. También está en el cierre.
3. **Discard (descartar).** Todos los puntos dentro del triángulo $acb$ están encerrados por tres puntos del cierre, así que nunca pueden ser vértices: se descartan sin volver a mirarlos.
4. **Repeat.** Se repite con los puntos fuera de $ac$ y fuera de $cb$, y con la otra mitad. Cuando un segmento no tiene puntos fuera, es una arista del cierre.

### Por qué funciona
- **El punto más lejano siempre es vértice.** La recta paralela a $ab$ que pasa por $c$ deja todos los puntos del subproblema a un lado y solo toca al conjunto en $c$: es una recta de apoyo, luego $c$ es vértice de $CH(S)$. Si varios puntos empatan en distancia, están sobre esa recta y solo sus extremos son vértices; se elige uno de ellos.
- **El triángulo se puede descartar.** $a$, $b$ y $c$ están en el cierre y el cierre es convexo, así que todo el triángulo $acb$ está dentro. Un punto interior al triángulo es combinación convexa de los tres vértices y no puede ser vértice.

### La única primitiva geométrica: el área signada

$$\operatorname{area}(p,q,r) = \frac{1}{2}\begin{vmatrix} q_x - p_x & r_x - p_x \\ q_y - p_y & r_y - p_y \end{vmatrix}$$

- Positiva si $r$ está a la **izquierda** de la recta dirigida $p \to q$; negativa si está a la **derecha**; cero si están alineados.
- La distancia de $r$ a la recta $pq$ es $2|\operatorname{area}|/|pq|$, así que el punto más lejano es el de mayor $|\operatorname{area}|$: **no hacen falta raíces ni divisiones**.

### Pseudocódigo (notación de los apuntes)

```
FUNCION Quickhull(a, b, S)            // S: puntos a la derecha de a→b
  si S está vacío: devolver [ ]       // ab es arista de CH(S)
  c ← punto de S más lejano a la recta ab
  A ← puntos de S a la derecha de a→c
  B ← puntos de S a la derecha de c→b
                                      // el resto está dentro del triángulo acb
  devolver Quickhull(a, c, A) + [c] + Quickhull(c, b, B)

QUICKHULL(S)
  a, b ← puntos de S con x mínima y máxima
  devolver [a] + Quickhull(a, b, derecha de a→b)
         + [b] + Quickhull(b, a, derecha de b→a)
```

El resultado son los vértices de $CH(S)$ en **sentido antihorario**.

### Complejidad

Cada llamada recorre sus puntos una vez, $O(n)$, y resuelve dos subproblemas: $T(n) = T(|A|) + T(|B|) + O(n)$.

| Caso | Qué pasa | Recurrencia | Coste |
|---|---|---|---|
| Mejor | Una sola división deja todo dentro de los triángulos | $T(n) = O(n)$ | $O(n)$ |
| Típico | Divisiones equilibradas y casi todos los puntos se descartan pronto | $T(n) = 2T(n/2) + O(n)$ | $O(n \log n)$ |
| Peor | Cada división deja un lado vacío y solo quita un punto | $T(n) = T(n-1) + O(n)$ | $O(n^2)$ |

**Matiz importante (buena diapositiva):** la diapositiva 27 de los apuntes dice que el peor caso es "cuando todos los puntos están en $CH(S)$". Es **necesario pero no suficiente**. Si los puntos están repartidos sobre una circunferencia, todos son vértices pero el punto más lejano parte el arco por la mitad y el coste sigue siendo $O(n \log n)$. Para el peor caso hacen falta además **divisiones desequilibradas**. En el applet lo construimos con puntos de la parábola $y = x^2$ en $x = 1, \tfrac12, \tfrac14, \dots$: el punto más lejano a cada cuerda es siempre el siguiente de la lista, así que cada paso solo quita un punto.

### Filtro del cuadrilátero (Akl y Toussaint, 1978)
Aparece en la diapositiva 24 de los apuntes. Antes de empezar se toman los 4 extremos (mínima y máxima $x$, mínima y máxima $y$). Todo punto dentro del cuadrilátero que forman no puede estar en el cierre y se descarta en $O(n)$. Quickhull empieza entonces con 4 subproblemas en vez de 2. En el applet es una casilla que se puede activar.

---

## 5. El applet

El código está escrito en **SageMath** y se ejecuta en los servidores públicos y gratuitos de **SageMathCell**, así que no hay que instalar nada: solo hace falta internet. La primera vez tarda unos segundos en arrancar.

### Celda 1: *Quickhull step by step*
1. Pulsar **Launch applet**: aparecen los controles, pero todavía **no se calcula nada**.
2. Configurar:
   - **Point cloud**: uniforme en un cuadrado, uniforme en un disco, gaussiana, sobre una circunferencia (todos en el cierre), peor caso de Quickhull (parábola) o puntos introducidos a mano.
   - **Number of points n** (3 a 300) y **Seed** (la misma semilla da siempre la misma nube).
   - **Points by hand**: formato `[(0, 0), (4, 1), (2, 5)]`.
   - **Quadrilateral filter**: aplica el filtro de Akl y Toussaint.
3. Pulsar **Start**: SageMath calcula el cierre y guarda todos los pasos con su explicación. El reproductor arranca **en bucle**.
4. Controles del reproductor:
   - **Pause / Play**.
   - **Next ▶**: dibuja un paso (las líneas crecen) y se para.
   - **◀ Previous**: deshace el paso hacia atrás.
   - **Restart**, **Speed** (0,5×, 1×, 2×, 4×) y una **barra** para saltar a cualquier momento.
   - Teclado (tras hacer clic en el dibujo): flechas ← y → para los pasos, espacio para play/pausa.
   - Debajo del dibujo, un texto explica cada paso ("Subproblem Quickhull(p, q, S) with 7 points… the farthest one is c = …").

**Colores** (son los mismos en la web, en las figuras y en el applet; vienen de las diapositivas de clase):

| Color | Significado |
|---|---|
| Amarillo `#E3A90B` | Vértice de $CH(S)$ ya encontrado |
| Negro azulado `#1C2B36` | Punto del subproblema que se está resolviendo |
| Rojo `#B8423C` | Descartado: ya no puede ser vértice |
| Gris `#A9B6BD` | Todavía sin clasificar |
| Verde `#1F8F6A` | Arista confirmada del cierre |

### Celda 2: *Quickhull versus Graham*
1. **Launch applet**, elegir nube, **Maximum n** (1.000 a 100.000), **Repetitions**, si se incluye Quickhull con filtro, escala, y pulsar **Run benchmark**.
2. Mide 8 tamaños entre 100 y el máximo (en el peor caso, de 25 a 300 puntos) y se queda con el mejor tiempo de cada uno.
3. Muestra:
   - una **gráfica** de tiempo frente a $n$;
   - una **tabla** que además comprueba que los tres métodos devuelven **exactamente los mismos vértices**;
   - el **exponente empírico** $k$ (tiempo $\approx n^k$): pendiente de un ajuste por mínimos cuadrados en escala log-log. Cerca de 1 indica $n \log n$; cerca de 2, $n^2$.

### Demo recomendada (unos 2 minutos)
1. Nube uniforme, 25 puntos, **Start**: dejarla correr y después **Pause** y **Next** para explicar un paso.
2. Activar el **filtro** y volver a pulsar Start: se ve el cuadrilátero y salen menos pasos (21 frente a 17 con la semilla 1).
3. **Peor caso**: el cierre crece de un vértice en un vértice y no se descarta nada.
4. Comparativa del **peor caso**: el exponente de Quickhull sube a casi 2 y el de Graham se queda en 1.

**Plan B por si falla internet o SageMathCell:** llevar capturas o un vídeo corto de la demo. El tablero interactivo y la animación de la portada funcionan aunque SageCell esté caído.

---

## 6. Resultados medidos

Medidos con el propio applet en SageMathCell (cambian algo con la carga del servidor, pero las tendencias se repiten):

| Experimento | Quickhull | Graham | Conclusión |
|---|---|---|---|
| Uniforme en un cuadrado, $n = 10.000$ | ≈ 37 ms, $k \approx 1{,}04$ | ≈ 75 ms, $k \approx 1{,}05$ | Quickhull unas **2 veces más rápido** |
| Peor caso (parábola), $n = 300$ | ≈ 28 ms, $k \approx 1{,}9$ | ≈ 1,3 ms, $k \approx 1{,}05$ | Quickhull unas **22 veces más lento**: se ve el $O(n^2)$ |

Otros resultados:
- **Sobre una circunferencia** (todos los puntos en el cierre pero divisiones equilibradas): Quickhull sigue siendo $O(n \log n)$, aunque unas 3 veces más lento que Graham porque hace un subproblema por cada arista. *Este dato es de pruebas en local, no en SageCell.*
- **Filtro del cuadrilátero**: descarta entre el 30 % y el 55 % de una nube aleatoria, pero **no acelera** nuestro código en Python, porque cuesta hasta 4 tests de orientación por punto y la primera división de Quickhull solo necesita 1 o 2. En el peor caso no descarta nada (el punto de menor $x$ es también el de menor $y$). Es más útil para algoritmos que tienen que procesar todos los puntos, como la ordenación de Graham.
- **Corrección**: el núcleo se comprobó contra un algoritmo de cierre independiente en **unas 36.000 nubes**, incluidas nubes con puntos repetidos y muchos puntos alineados. 0 errores.

---

## 7. Decisiones técnicas y por qué (útil para las preguntas)

| Decisión | Por qué |
|---|---|
| **SageMathCell** embebido en la web | El enunciado pide un applet SageMath; así se ejecuta en el navegador sin instalar Sage. |
| **GitHub Pages** para publicar | Gratis, la web queda en una URL pública y se actualiza con cada `git push`. No hace falta tener ningún ordenador encendido. |
| **Pila explícita** en lugar de recursión | En el peor caso la recursión tendría profundidad $n$ y Python la corta hacia los 1.000 niveles. Con la pila el orden de trabajo es el mismo y no hay límite. |
| **Tuplas de floats** en lugar de `vector()` de Sage | `vector()` crea objetos nuevos en cada operación y hace el bucle interno varias veces más lento. Así la comparativa con Graham es justa. |
| **Empates exactos** resueltos eligiendo un extremo | Si varios puntos están igual de lejos, solo los extremos son vértices; así los puntos alineados sobre una arista nunca salen como vértices. |
| **Sage calcula, el navegador dibuja** | Primero probamos un GIF de Sage (saltaba de golpe y no se podía parar) y un vídeo MP4 de Sage (tardaba entre 17 y 40 s en generarse). Ahora Sage calcula todos los pasos una vez y el navegador los dibuja a 60 fps, con pausa y paso a paso sin volver a llamar al servidor. |
| **Botón Start** (sin recálculo automático) | Antes, cada movimiento del slider relanzaba el cálculo. Ahora se configura todo y se calcula una sola vez. |
| **Peor caso con la parábola** $x = 2^{-k}$ | Con esos valores los cálculos en coma flotante son exactos hasta unos 300 puntos, y el punto más lejano es siempre el siguiente: $T(n) = T(n-1) + O(n)$. |

### Estructura del código (repositorio)

```
index.html                    página principal
applet.html                   página del applet
sage/core.sage                Quickhull, filtro del cuadrilátero, Graham, generadores de nubes
sage/step_by_step.sage        applet paso a paso (manda los pasos al reproductor)
sage/benchmark.sage           comparativa Quickhull vs Graham
assets/js/quickhull-player.js reproductor que dibuja los pasos calculados por Sage
assets/js/applet.js           carga los .sage en SageMathCell
assets/js/hero-quickhull.js   animación de la portada
assets/js/hull-sandbox.js     tablero interactivo de la introducción
assets/js/theme.js            modo claro / oscuro
assets/css/style.css          estilos
```

Funciones principales de `core.sage`: `orientation(p, q, r)` (área signada ×2), `farthest(p, q, S)`, `extreme_points(P, quad_filter)`, `partition(P, E)`, `quickhull(S, quad_filter=False, steps=None)`, `graham(S)`, `random_cloud(distribution, n, seed)`.

---

## 8. Más allá del plano y aplicaciones reales

**Más dimensiones.** Quickhull funciona en cualquier dimensión: en 3D la recta divisoria pasa a ser una cara, el punto más lejano es el más lejano a esa cara y la región descartada es una pirámide. Barber, Dobkin y Huhdanpaa (1996) lo convirtieron en la librería **Qhull**, que es la que usan por dentro **SciPy** (`scipy.spatial.ConvexHull`), **MATLAB**, **Octave** y **R**.

**Aplicaciones:**
- **Detección de colisiones** (videojuegos, robótica): los objetos se envuelven en formas convexas porque comprobar si dos convexos se tocan es rápido. Algoritmo GJK (Gilbert, Johnson y Keerthi, 1988).
- **Análisis de imagen**: OpenCV calcula el cierre de un contorno y sus *convexity defects* (huecos entre el contorno y su cierre). Los huecos más profundos del contorno de una mano están entre los dedos: es una forma clásica de contarlos.
- **Ecología**: el *polígono convexo mínimo* es el cierre de todos los lugares donde se ha visto a un animal; es la estimación clásica de su área de campeo (Mohr, 1947), aunque tiende a sobreestimarla.
- **Medir formas**: el diámetro (par de puntos más lejanos) y la anchura de una nube se alcanzan en vértices del cierre. Con los **calipers rotatorios** (Toussaint, 1983) se calculan en tiempo lineal una vez se tiene el cierre. Enlaza con el apartado 2.5 de los apuntes.
- **Estadística**: quitar el cierre una y otra vez, como pelar una cebolla, ordena datos multivariantes de fuera hacia dentro (Barnett, 1976). Las capas externas señalan posibles atípicos y la interna da una idea robusta del centro.

**Quickhull frente a otros algoritmos:**

| Algoritmo | Idea | Coste |
|---|---|---|
| Jarvis (gift wrapping) | Envuelve el conjunto arista a arista | $O(nh)$ |
| Graham | Ordena por ángulo y quita los giros cóncavos con una pila | $O(n \log n)$ |
| Divide y vencerás | Divide por $x$, resuelve las mitades y las une con dos tangentes | $O(n \log n)$ |
| Incremental | Añade los puntos uno a uno en orden de $x$ y repara el cierre | $O(n \log n)$ |
| **Quickhull** | Divide por el punto más lejano y descarta un triángulo | $O(n \log n)$ típico, $O(n^2)$ peor |
| Chan | Combina Graham y Jarvis en grupos pequeños | $O(n \log h)$, óptimo |

($n$ = número de puntos; $h$ = número de vértices del cierre.) Mensaje: sobre el papel Quickhull es el peor por su caso cuadrático, pero en la práctica suele ser el más rápido porque no ordena y los primeros triángulos se tragan casi todos los puntos. Brilla cuando el cierre tiene pocos vértices comparado con el número de puntos.

---

## 9. Bibliografía

1. S. G. Akl, G. T. Toussaint. A fast convex hull algorithm. *Information Processing Letters*, 7(5):219–222, 1978. doi:10.1016/0020-0190(78)90003-0
2. C. B. Barber, D. P. Dobkin, H. Huhdanpaa. The Quickhull algorithm for convex hulls. *ACM Transactions on Mathematical Software*, 22(4):469–483, 1996. doi:10.1145/235815.235821
3. V. Barnett. The ordering of multivariate data. *Journal of the Royal Statistical Society, Series A*, 139(3):318–355, 1976. doi:10.2307/2344839
4. A. Bykat. Convex hull of a finite set of points in two dimensions. *Information Processing Letters*, 7(6):296–298, 1978. doi:10.1016/0020-0190(78)90021-2
5. T. M. Chan. Optimal output-sensitive convex hull algorithms in two and three dimensions. *Discrete & Computational Geometry*, 16(4):361–368, 1996. doi:10.1007/BF02712873
6. W. F. Eddy. A new convex hull algorithm for planar sets. *ACM Transactions on Mathematical Software*, 3(4):398–403, 1977. doi:10.1145/355759.355766
7. E. G. Gilbert, D. W. Johnson, S. S. Keerthi. A fast procedure for computing the distance between complex objects in three-dimensional space. *IEEE Journal on Robotics and Automation*, 4(2):193–203, 1988. doi:10.1109/56.2083
8. R. L. Graham. An efficient algorithm for determining the convex hull of a finite planar set. *Information Processing Letters*, 1(4):132–133, 1972. doi:10.1016/0020-0190(72)90045-2
9. R. A. Jarvis. On the identification of the convex hull of a finite set of points in the plane. *Information Processing Letters*, 2(1):18–21, 1973. doi:10.1016/0020-0190(73)90020-3
10. C. O. Mohr. Table of equivalent populations of North American small mammals. *The American Midland Naturalist*, 37(1):223–249, 1947.
11. J. O'Rourke. *Computational Geometry in C*, 2.ª ed. Cambridge University Press, 1998.
12. F. P. Preparata, M. I. Shamos. *Computational Geometry: An Introduction*. Springer, 1985.
13. G. T. Toussaint. Solving geometric problems with the rotating calipers. *Proc. IEEE MELECON '83*, Atenas, 1983.
14. Apuntes de Geometría Computacional, Tema 2: Cierres convexos. Universidad Pontificia Comillas, ICAI, 2026-2027.
15. Documentación de software: Qhull (qhull.org), SciPy `scipy.spatial.ConvexHull`, OpenCV (convexity defects), SageMath y SageMathCell.

Las más importantes para la presentación: **Eddy [6] y Bykat [4]** (origen de Quickhull), **Barber et al. [2]** (Quickhull en $d$ dimensiones, Qhull) y **Akl y Toussaint [1]** (filtro).

---

## 10. Identidad visual (para que las diapositivas casen con la web)

- **Colores**: verde `#1F8F6A` (cierre, acento), amarillo `#E3A90B` (vértices), rojo `#B8423C` (descartados), negro azulado `#1C2B36` (texto), gris `#A9B6BD` (sin clasificar), fondo claro `#F4F7F6`. En modo oscuro el fondo es `#13212A`.
- **Tipografías** (Google Fonts, gratuitas): **Jost** para títulos y **Literata** para el texto.
- **Imágenes**: hacer capturas de la propia web (portada con la animación, las cuatro figuras de "Quickhull in four moves", el reproductor a mitad de un paso, la gráfica de la comparativa en el peor caso). Las figuras de los cuatro pasos están dibujadas en SVG dentro de `index.html`, así que se ven nítidas a cualquier tamaño.

---

## 11. Propuesta de estructura (orientativa)

1. **Portada**: título, autores, asignatura.
2. **El problema**: qué es el cierre convexo (clavos y goma) y para qué sirve.
3. **La idea de Quickhull**: analogía con quicksort.
4. **Los cuatro pasos** con las figuras.
5. **Por qué funciona**: punto más lejano = vértice; el triángulo se descarta.
6. **Área signada y pseudocódigo**.
7. **Complejidad** y el matiz del peor caso (circunferencia frente a parábola).
8. **Filtro del cuadrilátero**.
9. **Implementación**: SageMath + SageMathCell + GitHub Pages; Sage calcula y el navegador dibuja; pila explícita.
10. **Demo en directo** del applet.
11. **Resultados** frente a Graham (tabla y gráfica).
12. **Aplicaciones reales y Quickhull en 3D (Qhull)**.
13. **Conclusiones**.
14. **Bibliografía**.

---

## 12. Preguntas que puede hacer el profesor

- **¿Por qué el punto más lejano está en el cierre?** Por la recta paralela a $ab$ que pasa por $c$: es una recta de apoyo que deja todos los puntos a un lado (sección 4).
- **¿Cuál es el peor caso y cómo lo habéis construido?** $O(n^2)$ con divisiones desequilibradas; parábola con $x = 2^{-k}$. Que todos los puntos estén en el cierre no basta (circunferencia).
- **¿Por qué no usáis recursión?** Límite de recursión de Python (~1.000 niveles) en el peor caso.
- **¿Cómo sabéis que el resultado es correcto?** Comparación con un algoritmo independiente en unas 36.000 nubes, y la tabla de la comparativa comprueba en cada ejecución que Quickhull, Quickhull con filtro y Graham dan los mismos vértices.
- **¿Qué pasa con puntos alineados o repetidos?** Se eliminan los repetidos al principio; en los empates se elige un extremo, así los puntos sobre una arista no se cuentan como vértices.
- **¿Por qué el filtro no acelera?** Cuesta hasta 4 tests de orientación por punto, más que la primera división de Quickhull.
- **¿Dónde se ejecuta el código Sage?** En los servidores de SageMathCell; la web solo envía el código y recibe el resultado.
- **¿Qué parte es SageMath y qué parte es JavaScript?** Sage hace todo el cálculo (cierre, pasos, explicaciones, tiempos, gráfica de la comparativa). JavaScript solo dibuja: la animación de la portada, el tablero de la introducción y el reproductor de los pasos que calcula Sage.
- **¿Cómo se generaliza a 3D?** Caras en lugar de rectas, pirámides en lugar de triángulos; Qhull (Barber et al. 1996).

---

## 13. Cosas pendientes o a tener en cuenta

- **Entrega**: si se entrega el ZIP de la carpeta, el applet **no funciona con doble clic** (el navegador bloquea la carga de los `.sage` desde el disco). Hay que abrirlo con un servidor local (`python -m http.server 8000` y entrar en http://localhost:8000) o usar el enlace de GitHub Pages. Está pendiente decidir si adaptamos el proyecto para que funcione con doble clic.
- **Dependencia de SageMathCell**: si el servidor está caído o saturado, el applet no arranca (el resto de la web sí). Conviene tener el plan B de la demo.
- En una prueba, **Start** no respondió una vez después de mover el slider con el teclado; no se ha vuelto a reproducir. Si pasa en la demo, basta con recargar la página.
- **Ignacio** todavía no está añadido como colaborador del repositorio (falta su usuario de GitHub).
