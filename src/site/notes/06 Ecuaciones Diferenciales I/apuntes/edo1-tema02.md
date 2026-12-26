---
{"dg-publish":true,"permalink":"/06-ecuaciones-diferenciales-i/apuntes/edo1-tema02/","created":"2026-12-26T09:33:42.763+01:00","updated":"2026-12-26T11:30:55.526+01:00","dg-note-properties":{}}
---

[[06 Ecuaciones Diferenciales I/EDO1-indice\|Volver al índice]]

# Tema 2: Teoremas de existencia

- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#1. Ecuaciones de orden $n$ y sistemas de primer orden\|1. Ecuaciones de orden $n$ y sistemas de primer orden]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#2. El método de Picard\|2. El método de Picard]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#3. Teorema de existencia de Cauchy-Peano\|3. Teorema de existencia de Cauchy-Peano]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#4. El teorema del punto fijo de Banach\|4. El teorema del punto fijo de Banach]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#5. La condición de Lipschitz\|5. La condición de Lipschitz]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#6. Teorema de existencia y unicidad\|6. Teorema de existencia y unicidad]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#7. Prolongación de soluciones\|7. Prolongación de soluciones]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#8. Diferenciabilidad de soluciones\|8. Diferenciabilidad de soluciones]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#9. Continuidad respecto de condiciones iniciales y parámetros\|9. Continuidad respecto de condiciones iniciales y parámetros]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#10. Comparación de soluciones. Lema de Gronwall\|10. Comparación de soluciones. Lema de Gronwall]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#11. Diferenciabilidad de las soluciones respecto a las condiciones iniciales\|11. Diferenciabilidad de las soluciones respecto a las condiciones iniciales]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema02#12. Dependencia de las soluciones respecto de los parámetros\|12. Dependencia de las soluciones respecto de los parámetros]]

## 1. Ecuaciones de orden $n$ y sistemas de primer orden

**Definición 1.1.** Sea $f:\Omega \subseteq\mathbb{R}^{n+1}\to\mathbb{R}$ una función continua, con $n\geq1$. Para cada intervalo abierto $I\subset\mathbb{R}$ y cada función $g\in\mathcal{C}^n(I,\mathbb{R})$, definimos la función $\bar g:I\to\mathbb{R}^{n+1}$ por
$$
\bar g(x)=\bigl(x,g(x),g'(x),g''(x),\ldots,g^{(n-1)}(x)\bigr).
$$
Nos planteamos el problema de determinar cuándo una función $g$ satisface:
$$
g^{(n)}(x)=(f\circ\bar g)(x)
=f\bigl(x,g(x),g'(x),g''(x),\ldots,g^{(n-1)}(x)\bigr),
\quad x\in I.
\tag{2.1}
$$
Se exige además que $\bar g(x)\in\Omega$ para cada $x\in I$.

Este problema se denomina **ecuación diferencial ordinaria de orden $n$** y se denota por
$$
y^{(n)}=f(x,y,y',y'',\ldots,y^{(n-1)}).
\tag{2.2}
$$
Llamamos **solución** de $(2.2)$ en el intervalo $I$ a una función $g\in\mathcal{C}^n(I,\mathbb{R})$ tal que se cumple $(2.1)$.

**Definición 1.2.** Dados $x_0\in I$ y $\boldsymbol a=(a_0,a_1,\ldots,a_{n-1})\in\mathbb{R}^n$ con $(x_0,\boldsymbol a)\in\Omega$, el **problema de valores iniciales** (PVI) asociado a (2.2) consiste en encontrar una solución $g:J\to\mathbb{R}$, definida en un intervalo abierto $J\subset I$ que contenga a $x_0$, tal que
$$
g(x_0)=a_0,\qquad g'(x_0)=a_1,\qquad\ldots,\qquad g^{(n-1)}(x_0)=a_{n-1},
$$
es decir, $\bar g(x_0)=(x_0,\boldsymbol a)$.
Se denota, normalmente, por
$$
\begin{cases}
y^{(n)}=f(x,y,y',\ldots,y^{(n-1)}),\\
y(x_0)=a_0,\\
y'(x_0)=a_1,\\
\qquad\vdots\\
y^{(n-1)}(x_0)=a_{n-1}.
\end{cases}
\tag{2.3}
$$

**Definición 1.3.** Sea $F:U\subseteq\mathbb{R}\times\mathbb{R}^n\to\mathbb{R}^n$ una aplicación continua, con $n\geq1$ y $F=(F_1,\ldots,F_n)$. Nos planteamos cuándo una función $\mathbf g\in\mathcal{C}^1(I,\mathbb{R}^n)$, con $\mathbf g=(g_1,\ldots,g_n)$ y definida en un intervalo abierto $I\subset\mathbb{R}$, satisface
$$
\mathbf g'(x)=F(x,\mathbf g(x)),
\qquad x\in I,
$$
es decir,
$$
\begin{cases}
g_1'(x)=F_1(x,g_1(x),\ldots,g_n(x)),\\
g_2'(x)=F_2(x,g_1(x),\ldots,g_n(x)),\\

\qquad\vdots\\
g_n'(x)=F_n(x,g_1(x),\ldots,g_n(x)).
\end{cases}
$$
Se exige además que $(x,\mathbf g(x))\in U$ para cada $x\in I$.

Este problema se denomina **sistema de $n$ ecuaciones diferenciales ordinarias de primer orden**, y se denota por
$$
\bar y'=F(x,\bar y), \qquad \bar y=(y_1,\ldots,y_n).
$$
Llamamos **solución** del sistema en el intervalo $I$ a una función $\mathbf g\in\mathcal{C}^1(I,\mathbb{R}^n)$ que satisface lo anterior.

**Interpretación geométrica: campos variables y curvas integrales.** Para cada valor fijo de $x$, la aplicación
$$
F_x(y)=F(x,y)
$$
es un campo vectorial en el abierto $U_x=\{y\in\mathbb{R}^n:(x,y)\in U\}\subset\mathbb{R}^n$. Por tanto, $F$ define una **familia de campos vectoriales en $\mathbb{R}^n$ que varía con $x$**.

Una solución $\mathbf g$ es una curva cuya tangente en el instante $x$ está determinada por el campo correspondiente a ese mismo instante:
$$
\mathbf g'(x)=F_x(\mathbf g(x)).
$$
Es decir, en cada punto $\mathbf g(x)$, el vector tangente a la trayectoria es el vector del campo instantáneo $F_x$ evaluado en dicho punto.


![edo1-tema02-campo-vectorial-autonomo-3d.png](/img/user/imagenes/edo1-tema02-campo-vectorial-autonomo-3d.png)


Dados $x_0\in I$ y $\boldsymbol a\in\mathbb{R}^n$ con $(x_0,\boldsymbol a)\in U$, el **problema de valores iniciales** (PVI) asociado consiste en encontrar una solución $\mathbf g:J\to\mathbb{R}^n$, definida en un intervalo abierto $J\subset I$ que contenga a $x_0$, tal que $\mathbf g(x_0)=\boldsymbol a$.

Veamos ahora cómo, a partir de la función $f$ que define una ecuación de orden $n$, podemos construir una función $F$ que defina un sistema de primer orden. Tomamos $F:\Omega\to\mathbb{R}^n$ dada por

$$
F(x,\bar y)=F(x,y_1,y_2,\ldots,y_n)=
\begin{bmatrix}
y_2\\
y_3\\
\vdots\\
y_n\\
f(x,y_1,y_2,\ldots,y_n)
\end{bmatrix},
\qquad (x,\bar y)\in\Omega.
\tag{2.4}
$$

Para $n=1$, esta fórmula se interpreta simplemente como $F(x,y_1)=f(x,y_1)$. Obsérvese que $F$ es continua, puesto que $f$ lo es.

El sistema determinado por esta función $F$ recibe el nombre de **sistema de primer orden asociado** a la ecuación (2.2). Explícitamente, es

$$
\begin{cases}
y_1'=y_2,\\
y_2'=y_3,\\
\qquad\vdots\\
y_{n-1}'=y_n,\\
y_n'=f(x,y_1,y_2,\ldots,y_n),
\end{cases}
\tag{2.5}
$$

o, en forma vectorial,

$$
\bar y'=F(x,\bar y).
\tag{2.6}
$$

**Proposición 1.4** Las soluciones de la ecuación (2.2) y las del sistema asociado (2.6), definidas en un mismo intervalo abierto, se corresponden biyectivamente.

**Demostración.** Se deja como ejercicio.

## 2. El método de Picard
Supongamos que $U \subset \mathbb{R} \times \mathbb{R}^n$ es un conjunto abierto y que $F : U \to \mathbb{R}^n$ es una aplicación continua. Consideremos la ecuación diferencial

$$
y' = F(x, y)
\tag{2.10}
$$

y supongamos, por un momento, que $g$ es una solución de (2.10) definida en algún intervalo abierto $I \subset \mathbb{R}$ y con valores en $\mathbb{R}^n$. Sea $x_0 \in I$ y supongamos que $g(x_0) = y_0 \in \mathbb{R}^n$, siendo, por tanto, $(x_0, y_0) \in U$. Por ser $g$ solución, para $x \in I$ se verifica

$$
g'(x) = F(x, g(x)).
$$

Integremos ambos miembros de la igualdad anterior entre $x_0$ y $x \in I$ (nótese que ambos miembros de esa igualdad son elementos de $\mathbb{R}^n$; las integrales deben ser evaluadas componente a componente) y obtenemos

$$
g(x) = y_0 + \int_{x_0}^{x} F(s, g(s))\,ds.
\tag{2.11}
$$

Obsérvese que el segundo miembro de la ecuación (2.11) está definido no solo cuando $g$ es una solución de (2.10): si $g : I \to \mathbb{R}^n$ es cualquier función continua tal que $(x, g(x)) \in U$ para cada $x \in I$ entonces el segundo miembro de (2.11) está bien definido para $x_0, x \in I$.

**Definición 2.1.** Sean $x_0 \in I$ y $g : I \to \mathbb{R}^n$ una aplicación continua tal que $(x, g(x)) \in U$ para cada $x \in I$. La función $P(g; x_0, y_0) : I \to \mathbb{R}^n$ definida por

$$
P(g; x_0, y_0)(x) = y_0 + \int_{x_0}^{x} F(s, g(s))\,ds
$$

será denominada **función de Picard** asociada a la función $g$. Si el punto $(x_0, y_0)$ ha sido fijado, y no hay lugar para confusión, se escribirá simplemente $P(g)$ en lugar de $P(g; x_0, y_0)$.

Evidentemente, el teorema fundamental del cálculo implica que se cumple que

$$
(P(g))'(x) = F(x, g(x)), \qquad P(g)(x_0) = y_0.
$$

Por esta razón, desde el punto de vista geométrico la función $P(g)$ define una curva en $\mathbb{R}^n$ tal que, para cada $x \in I$, el vector tangente a esa curva en el punto $P(g)(x)$ es $(P(g))'(x) = F(x, g(x))$.

Teniendo en cuenta la relación (2.11) se demuestra inmediatamente el resultado que sigue:

**Teorema 2.2.** Sean $x_0 \in I$ y $g : I \to \mathbb{R}^n$ una función continua. Entonces $g$ es solución del problema de valores iniciales

$$
\begin{cases}
y' = F(x, y), \\
y(x_0) = y_0
\end{cases}
\tag{2.12}
$$

si y sólo si $(x, g(x)) \in U$ para cada $x \in I$ y $g(x) = P(g)(x)$ para cada $x \in I$; es decir, si $g = P(g)$ en $I$.

La igualdad $g = P(g)$, que debe cumplirse para que $g$ sea solución del problema de valores iniciales (2.12), nos indica que la función $g$ debe ser un **punto fijo** para la “operación” $P$.

En la literatura matemática pueden encontrarse una gran cantidad de teoremas que garantizan la existencia y, eventualmente, la unicidad de puntos fijos para aplicaciones de un conjunto en si mismo. Uno de estos teoremas es el **Teorema del Punto fijo de Banach**, que suele ser usado como punto de partida en la demostración de teoremas tan importantes como el de la función implícita y/o de la función inversa. En la próxima sección veremos que es posible utilizar el teorema de Banach para probar la existencia, y unicidad, de un punto fijo para la “operación” $P$, en el caso en que el campo vectorial $F$ cumpla ciertas propiedades, que serán concretadas más adelante. Las propiedades que son precisas imponer a $F$ para poder aplicar el teorema de Banach no son demasiado restrictivas. Por ello nuestro resultado tendrá una amplia aplicabilidad. No obstante, en la próxima sección del presente capítulo, presentamos el importante teorema de Cauchy-Peano que garantiza la existencia, aunque no la unicidad, de soluciones de una ecuación diferencial ordinaria, utilizando hipótesis sobre $F$ más débiles que las que serán usadas para el teorema de existencia y unicidad.

## 3. Teorema de existencia de Cauchy-Peano

**Teorema 3.1 (existencia de Cauchy-Peano).**

Sea $U \subset \mathbb{R} \times \mathbb{R}^n$ un conjunto abierto. Sea $(x_0, y_0) \in U$. Sea $F : U \to \mathbb{R}^n$ una aplicación continua. Existe, al menos, una solución local del problema de valores iniciales

$$
\begin{cases}
y' = F(x, y), \\
y(x_0) = y_0
\end{cases}
\tag{2.13}
$$

Es decir, existe una función $y : ]a, b[ \to \mathbb{R}^n$ que satisface (2.13), para algún $x_0 \in ]a, b[$.

**Demostración.**

Sólo realizaremos una demostración parcial del teorema; la demostración completa requiere conocimientos no disponibles en el nivel de este curso.

Por ser $U$ abierto existen unos números positivos $a$ y $b$ tales que el cilindro cerrado

$$
C = \{(x, y) : |x - x_0| \leq a, \ \lVert y - y_0\rVert \leq b\}
$$

está totalmente contenido en $U$ (recuérdese que los cilindros cerrados forman una base para la topología producto de $\mathbb{R} \times \mathbb{R}^n$).

El conjunto $C$ es compacto. Sea $L = \sup_{(x, y) \in C} \lVert F(x, y)\rVert$. Si $L = 0$, entonces $F$ se anula en $C$ y la función constante $g(x) = y_0$ es solución del problema de valores iniciales en $]x_0 - a, x_0 + a[$, con lo que no hay nada más que probar. Supongamos, por tanto, $L > 0$ y elijamos $0 < a' < \min\{a, \frac{b}{L}\}$. Consideremos el cono $D_{(x_0, y_0)}$ con vértice el punto $(x_0, y_0)$, altura $a'$ y radio básico $L \cdot a'$; es decir, el cono

$$
D_{(x_0, y_0)} = \{(x, y) : |x - x_0| \leq a', \ \lVert y - y_0\rVert \leq L \cdot |x - x_0|\};
$$

es claro que con dicha elección de $a'$ ese cono está totalmente contenido en el interior del cilindro $C$.

En el caso $n = 1$, $D_{(x_0, y_0)}$ es una región en $\mathbb{R}^2$ como la representada en la figura que sigue. Cuando $n = 2$ se tiene que $D_{(x_0, y_0)}$ es un verdadero cono que, considerando la norma euclídea en $\mathbb{R}^2$, se obtendría girando las zonas sombreadas alrededor de la recta $y = y_0$.

![](/img/user/imagenes/_page_4_Figure_10.jpeg)

Figura 2.2: Posibles situaciones del cono respecto del cilindro, cuando $n=1$.

Sea $C' \subset U$ el cilindro de lados $a'$ y $b$. Sea $\delta \in ]0, a'[$, y sea $\epsilon \in ]0, \delta[$.

Definamos una función $g_0 : [x_0 - \delta, x_0] \to \mathbb{R}^n$ con las siguientes propiedades:

1. $g_0(x_0) = y_0$.
2. $g_0'(x_0) = F(x_0, y_0)$.
3. $\lVert g_0(x) - y_0\rVert \leq b$ para cada $x \in [x_0 - \delta, x_0]$.
4. $\lVert g_0'(x)\rVert \leq L$ para cada $x \in ]x_0 - \delta, x_0[$.

Es fácil construir una función *afín* con dichas propiedades. En el caso $n = 1$ bastaría considerar una función $g_0$ definida en $[x_0 - \delta, x_0]$ cuya gráfica esté contenida en el cono $D_{(x_0, y_0)}$ y sea una recta que pasa por $(x_0, y_0)$ (condición 1) y cuya pendiente en el punto $(x_0, y_0)$ sea precisamente $F(x_0, y_0)$ (condición 2). Las otras condiciones se satisfacen automáticamente.

Extendemos la definición de la función $g_0$. Para ello, definamos una función $g_\epsilon : [x_0 - \delta, x_0 + \epsilon]$ de la siguiente forma:

- Para $x \in [x_0 - \delta, x_0]$ definimos $g_\epsilon(x) = g_0(x)$.
- Para $x \in [x_0, x_0 + \epsilon]$ definamos

$$
g_\epsilon(x) = y_0 + \int_{x_0}^{x} F(s, g_\epsilon(s - \epsilon))\,ds.
\tag{2.14}
$$

Obsérvese que cuando $s$ varia en el intervalo $[x_0, x_0 + \epsilon]$ entonces $s - \epsilon$ varia en el intervalo $[x_0 - \epsilon, x_0] \subset [x_0 - \delta, x_0] \subset [x_0 - a', x_0]$ y por tanto, por las condiciones que satisface $g_\epsilon$, el segundo miembro de la ecuación (2.14) está bien definido.

Veamos algunas propiedades de la función $g_\epsilon$ así definida. Claramente $g_\epsilon(x_0) = y_0$ y

$$
g_\epsilon'(x_0 + \epsilon) = F(x_0 + \epsilon, g_\epsilon((x_0 + \epsilon) - \epsilon)) = F(x_0 + \epsilon, g_0(x_0)) = F(x_0 + \epsilon, y_0).
$$

Para $x \in [x_0, x_0 + \epsilon]$ se verifica que

$$
\begin{aligned}
\lVert g_\epsilon(x) - y_0\rVert
&= \left\lVert \int_{x_0}^{x} F(s, g_\epsilon(s - \epsilon))\,ds \right\rVert \\
&\leq \int_{x_0}^{x} \lVert F(s, g_\epsilon(s - \epsilon))\rVert\,ds
\leq L \cdot (x - x_0) \leq L \cdot \epsilon.
\end{aligned}
$$

Como $L\epsilon < L\delta \leq La' \leq L \cdot \frac{b}{L} = b$, se verifica, según la desigualdad anterior y las propiedades de $g_0$,

$$
\lVert g_\epsilon(x) - y_0\rVert < b, \qquad x \in [x_0 - \delta, x_0 + \epsilon].
\tag{2.15}
$$

Análogamente $\lVert g_\epsilon'(x)\rVert \leq \lVert F(x, g_\epsilon(x - \epsilon))\rVert \leq L$ para $x \in [x_0, x_0 + \epsilon]$.

La función $g_\epsilon$ constituye una extensión de $g_0$. La expresión (2.14) puede ser utilizada, por tanto, para extender la definición de $g_\epsilon(x)$ al intervalo $[x_0 + \epsilon, x_0 + 2\epsilon]$, si $2\epsilon < a'$, o al intervalo $[x_0 + \epsilon, x_0 + a'[$ si $2\epsilon \geq a'$.

Procediendo de la forma anterior (es decir, extendiendo la función $g_\epsilon$ nuevamente, las veces que sea necesario) podemos construir la aproximación a la derecha en $[x_0, x_0 + a'[$. Repitiendo simétricamente la construcción hacia la izquierda de $x_0$, obtenemos $g_\epsilon$ en el intervalo $]x_0 - a', x_0 + a'[$. Fijemos $0 < a_1 < a'$ y restrinjamos estas aproximaciones al intervalo compacto $[x_0 - a_1, x_0 + a_1]$.

Cada función $g_\epsilon$ constituye una aproximación a una solución del PVI (2.13). Las funciones $g_\epsilon$ están uniformemente acotadas y son equicontinuas en el intervalo compacto de la construcción. Por el teorema de Ascoli-Arzelá, toda sucesión $\epsilon_j\to0^+$ posee una subsucesión $\epsilon_{j_k}$ tal que las funciones $g_{\epsilon_{j_k}}$ convergen uniformemente a una función continua $g$. Pasando al límite en la correspondiente ecuación integral con retardo se comprueba que $g$ es solución de (2.13). En general no puede asegurarse que la familia completa $\{g_\epsilon\}$ converja cuando $\epsilon\to0$. Los conceptos relativos a conjuntos equicontinuos de funciones y el teorema de Ascoli-Arzelá serán objeto de estudio en la asignatura de Análisis Funcional.

$\blacksquare$

**Observación 3.2.** El teorema de Peano **no** nos proporciona unicidad de soluciones. En efecto, consideremos para ello el problema de Cauchy

$$
\begin{cases}
y' = F(x, y) = y^{\frac{2}{3}}, \\
y(0) = 0.
\end{cases}
$$

Así $(x_0, y_0) = (0, 0)$, $U = \mathbb{R}^2$ y $F$ es continua en $U$. Este problema, sin embargo, tiene infinitas soluciones en $[-a, a]$. Sean $\alpha, \beta$ tales que $-a \leq \alpha \leq 0 \leq \beta \leq a$. Una solución inmediata del problema es $y \equiv 0$. Por otro lado, en todo intervalo donde una solución $y$ no se anule se verifica $y'y^{-\frac{2}{3}} = 1$ y, por tanto, $y = \left(\frac{x+C}{3}\right)^3$ en dicho intervalo. Una solución no idénticamente nula puede anularse en subintervalos, como muestran las funciones siguientes.

![](/img/user/imagenes/_page_6_Figure_6.jpeg)

Figura 2.3: Representación gráfica de las funciones $\varphi_{\alpha\beta}$ definidas en (2.16).

Consideremos las funciones $\varphi_{\alpha\beta}$ definidas de la siguiente forma:

$$
\varphi_{\alpha\beta}(x) =
\begin{cases}
\left(\frac{x-\alpha}{3}\right)^3 & \text{si} \quad x \in [-a, \alpha] \\
0 & \text{si} \quad x \in (\alpha, \beta) \\
\left(\frac{x-\beta}{3}\right)^3 & \text{si} \quad x \in [\beta, a]
\end{cases}
\tag{2.16}
$$

La gráfica de una de estas funciones aparece representada en la figura 2.3. Evidentemente $\varphi_{\alpha\beta}$ son soluciones del problema de Cauchy.

## 4. El teorema del punto fijo de Banach

En la literatura matemática pueden encontrarse una gran cantidad de teoremas que garantizan la existencia y, eventualmente, la unicidad de puntos fijos para aplicaciones de un conjunto en sí mismo. El lector probablemente conozca el **Teorema del punto fijo de Banach**, que suele ser usado como punto de partida en la demostración de teoremas tan importantes como el de la función implícita o de la función inversa. El enunciado de este teorema es el siguiente:

**Teorema 4.1 (teorema del punto fijo de Banach).**

Sea $(M,d)$ un espacio métrico completo no vacío. Sea $u:M\to M$ una aplicación para la que existe una constante $k\in[0,1[$ tal que

$$
d(u(x),u(y))\leq k\cdot d(x,y) \tag{2.17}
$$

para cada $x,y\in M$, en cuyo caso se denomina **contractiva**. Se verifica que existe un único punto $\bar{x}\in M$ tal que $u(\bar{x})=\bar{x}$. Además, para cada $x_0\in M$, se verifica

1.
   $$
   \lim_{n\to\infty}u^n(x_0)=\bar{x},
   $$

   donde $u^2(x_0)=u(u(x_0))$ y, para $n\geq 2$, $u^n(x_0)=u(u^{n-1}(x_0))$.

2. Para cada $n\in\mathbb{N}$,

   $$
   d(\bar{x},u^n(x_0))\leq\frac{k^n}{1-k}d(x_0,u(x_0)).
   $$

Entre los teoremas de puntos fijos, el teorema de Banach es especialmente interesante porque garantiza la unicidad del punto fijo, proporciona un procedimiento iterativo para encontrar el punto fijo de una aplicación y porque proporciona una cota del error cometido al aproximar el punto fijo $\bar{x}$, por algún aproximante $u^n(x_0)$. Por contra, las hipótesis de dicho teorema son, en algunos contextos, bastante restrictivas, lo que limita su aplicabilidad.

## 5. La condición de Lipschitz

**Definición 5.1.**

Sean $(M_1,d_1)$ y $(M_2,d_2)$ dos espacios métricos. Sea $T:M_1\to M_2$ una aplicación. Diremos que $T$ satisface una condición de Lipschitz con constante $K$ si para cada $x,y\in M_1$ se verifica

$$
d_2(T(x),T(y))\leq Kd_1(x,y).
$$

Una aplicación contractiva de un espacio métrico en sí mismo es una aplicación que satisface una condición de Lipschitz con constante $K<1$.

Una aplicación que satisfaga alguna condición de Lipschitz es necesariamente **uniformemente continua**. El recíproco no es en general cierto: considérese, por ejemplo la función $f:[0,1]\to\mathbb{R}$ definida por $f(x)=\sqrt{x}$.

Si se consideran sobre $M_1$ y $M_2$ otras distancias equivalentes a las primeras, la aplicación sigue satisfaciendo una condición de Lipschitz, aunque puede cambiar la constante de Lipschitz.

Como consecuencia del Teorema del valor medio del cálculo diferencial se tiene el siguiente teorema, que nos garantiza que la clase de las funciones que satisfacen una condición de Lipschitz contiene a una amplia clase de funciones diferenciables.

**Teorema 5.2.**

Sea $V\subset\mathbb{R}^n$ un conjunto abierto y sea $f:V\to\mathbb{R}^m$ una aplicación de clase $\mathcal{C}^1(V)$. Sea $L\subset V$ un conjunto compacto y convexo. Sea

$$
K=\sup\left\{\left|\frac{\partial f^i}{\partial x^j}(x)\right|:x\in L;\ i=1,\cdots,m;\ j=1,\cdots,n\right\}.
$$

Si sobre $\mathbb{R}^n$ y $\mathbb{R}^m$ se consideran las respectivas distancias euclídeas, entonces $f$ satisface una condición de Lipschitz en $L$ con constante $\sqrt{mn}\,K$. En efecto, por el teorema del valor medio y la convexidad de $L$,
$$
\|f(x)-f(y)\|_2
\leq \sup_{z\in L}\|Df(z)\|_{\mathrm{op}}\,\|x-y\|_2
\leq \sqrt{mn}\,K\,\|x-y\|_2,
$$
puesto que $\|Df(z)\|_{\mathrm{op}}\leq\|Df(z)\|_F\leq\sqrt{mn}\,K$.

Obsérvese, no obstante, que una función lipschitziana no necesariamente es derivable en todos los puntos. Por ejemplo, la función $f:[-1,1]\to\mathbb{R}$ definida por $f(x)=|x|$ es lipschitziana pero no es derivable en $0$.

**Definición 5.3.**

Sea $U\subset\mathbb{R}^n$ un conjunto abierto y sea $f:U\to\mathbb{R}^m$ una aplicación continua. Diremos que $f$ es **localmente lipschitziana en** $x_0\in U$ si existen dos números reales positivos $K(x_0)$ y $\epsilon(x_0)$ tales que $B(x_0,\epsilon(x_0))\subset U$ y tales que si $x,y\in B(x_0,\epsilon(x_0))$ se verifica

$$
\|f(x)-f(y)\|\leq K(x_0)\|x-y\|. \tag{2.18}
$$

Diremos que $f$ es **localmente lipschitziana en** $U$ si es localmente lipschitziana en cada punto $x_0\in U$.

Diremos que $f$ es **globalmente lipschitziana en** $U$ si existe una constante $K>0$ tal que para cada $x,y\in U$ se verifica

$$
\|f(x)-f(y)\|\leq K\|x-y\|.
$$

Es posible dar una sencilla interpretación geométrica del concepto de función localmente lipschiziana en el caso $n=m=1$: Si $x,y\in B(x_0,\epsilon(x_0))$, $x\neq y$, la relación (2.18) puede ser escrita como

$$
\left|\frac{f(x)-f(y)}{x-y}\right|\leq K(x_0).
$$

Esto significa que las cuerdas que unen dos puntos de la gráfica de $f|_{B(x_0,\epsilon(x_0))}$ tienen todas pendiente comprendida entre $-K(x_0)$ y $K(x_0)$.

En el estudio de las ecuaciones diferenciales ordinarias son convenientes acotaciones del tipo $\|F(x,y)-F(x,y')\|\leq K\|y-y'\|$. Motivados por este tipo de relaciones, introducimos el concepto de función lipschitziana respecto de una de las variables.

**Definición 5.4.**

Sea $U\subset\mathbb{R}\times\mathbb{R}^n$ un conjunto abierto y sea $F:U\to\mathbb{R}^m$ una aplicación. Diremos que $F$ es **localmente lipschitziana respecto a la variable $y$ en** $(x_0,y_0)\in U$ si existen una constante $K=K(x_0,y_0)>0$ y un $\epsilon=\epsilon(x_0,y_0)>0$ tales que para $(x,y_1),(x,y_2)\in B((x_0,y_0),\epsilon)\cap U$ se verifica

$$
\|F(x,y_1)-F(x,y_2)\|\leq K\cdot\|y_1-y_2\|. \tag{2.19}
$$

Diremos que $F$ es **localmente lipschitziana respecto de la variable $y$ en** $U$ si es localmente lipschitziana en cada punto $(x_0,y_0)\in U$.

Diremos que $F$ es **globalmente lipschitziana respecto de la variable $y$ en** $U$ si existe una constante $K>0$ tal que para cada $(x,y_1),(x,y_2)\in U$ se verifica

$$
\|F(x,y_1)-F(x,y_2)\|\leq K\|y_1-y_2\|.
$$

La constante $K$ se denomina constante de Lipschitz respecto de $y$ para $F$ en $U$.

El conjunto de las funciones lipschitzianas respecto a la variable $y$ en $U$ será denotado por $\operatorname{Lip}(y,U)$ y el de las localmente lipschitzianas respecto de la variable $y$ en $U$ por $\operatorname{Lip}_{\mathrm{loc}}(y,U)$.

Es importante hacer notar que, con la definición dada, una función lipschitziana respecto a la variable $y$ en $U$ no necesariamente es continua en $U$. Obsérvese que en la definición sólo se relacionan puntos de la forma $(x,y_1)$ y $(x,y_2)$, es decir sólo puntos de un mismo hiperplano perpendicular al eje $x$. Por ejemplo, la función $F:\mathbb{R}^2\to\mathbb{R}$ definida por $F(x,y)=0$ si $x\leq 0$ y $F(x,y)=y$ si $x>0$ es globalmente lipschitziana respecto de la variable $y$, con constante $K=1$, pero no es continua en los puntos de la forma $(0,y)$ con $y\neq 0$.

Por razones análogas a las citadas en el párrafo anterior, una función continua no necesariamente es lipschitziana. Por ejemplo, la función $F$ definida en $\mathbb{R}^2$ por $F(x,y)=+\sqrt{|y|}$ es continua en $\mathbb{R}^2$ pero no es localmente lipschitziana respecto de la variable $y$. En efecto, no es localmente lipschitziana en ningún punto $(x_0,0)$. Si lo fuese, existirían $K,\epsilon>0$ tales que $\sqrt{|y|}\leq K|y|$ para $|y|<\epsilon$. Tomando $y=\frac{1}{n}$ con $\frac{1}{n}<\epsilon$, debería cumplirse $\sqrt{\frac{1}{n}}\leq K\frac{1}{n}$, es decir, $\sqrt{n}\leq K$ para todo $n$ suficientemente grande. Esto es una contradicción.

El siguiente resultado es análogo al Teorema 5.2 y nos proporciona una condición suficiente para que una función sea localmente lipschitziana respecto de la variable $y$. Su demostración es consecuencia inmediata del teorema del valor medio,

**Teorema 5.5.**

Sean $U\subset\mathbb{R}\times\mathbb{R}^n$ un conjunto abierto y sea $F:U\to\mathbb{R}^m$ una aplicación de clase $\mathcal{C}^1(U)$. Se verifica que

1. $F$ es localmente lipschitziana respecto a la variable $y$ en $U$, es decir, $F\in\operatorname{Lip}_{\mathrm{loc}}(y,U)$.
2. Si además $U$ es convexo, $F\in\operatorname{Lip}(y,U)$ si y sólo si

   $$
   k=\sup\left\{
   \left|\frac{\partial F^i}{\partial y^j}(x,y)\right|:
   (x,y)\in U,\ i=1,\dots,m,\ j=1,\dots,n
   \right\}<+\infty.
   $$

   En este caso, $\sqrt{mn}\,k$ es una constante de Lipschitz respecto de la variable $y$ para $F$ en $U$. Si $k=0$, puede tomarse cualquier constante positiva para ajustarse a la convención de la Definición 5.4.

## 6. Teorema de existencia y unicidad

Nuestro objetivo inmediato es restringir la operación $P$ a una clase adecuada de funciones de forma que $P$ se convierta en una aplicación contractiva entre cierto espacio métrico completo y sí mismo. Así podremos aplicar el Teorema del punto fijo de Banach. Para definir adecuadamente $P(g)$ es preciso que $g$ sea continua en algún intervalo $I$ y que $(t,g(t))\in U$, para $t\in I$. Por ello, y porque se han de cumplir las hipótesis del teorema de Banach, la totalidad de un espacio del tipo $\mathcal{C}(I;\mathbb{R}^n)$ (funciones continuas definidas en el intervalo cerrado $I\subset\mathbb{R}$ y con valores en $\mathbb{R}^n$) no es válida como dominio de definición de $P$. Recordemos que la métrica en un espacio $\mathcal{C}(I;\mathbb{R}^n)$ está definida para $f,g\in\mathcal{C}(I;\mathbb{R}^n)$ por

$$
d(f,g)=\sup_{x\in I}\|f(x)-g(x)\|.
$$

Tratemos de encontrar un subconjunto adecuado $M$ de un espacio del tipo $\mathcal{C}(I;\mathbb{R}^n)$ que pueda ser usado como dominio de $P$ y tal que $P(g)\in M$ para cada $g\in M$. Como además pretendemos que $P$ sea una aplicación contractiva, debemos estudiar, para $f,g\in M$, la distancia

$$
\begin{aligned}
d(P(f),P(g))
&=\sup_{x\in I}\left\|y_0+\int_{x_0}^x F(t,f(t))\,dt-y_0-\int_{x_0}^x F(t,g(t))\,dt\right\|=\\
&=\sup_{x\in I}\left\|\int_{x_0}^x[F(t,f(t))-F(t,g(t))]\,dt\right\|.
\end{aligned}
$$

Para acotar el módulo de una integral suele utilizarse la siguiente desigualdad, válida para cada función $\alpha:I=[a,b]\to\mathbb{R}$ integrable y si $x\geq x_0$:

$$
\left|\int_{x_0}^x\alpha(t)\,dt\right|\leq\int_{x_0}^x|\alpha(t)|\,dt.
$$

Para que una desigualdad de este tipo sea válida tanto si $x>x_0$ como si $x<x_0$ es preciso considerar el módulo del segundo miembro, es decir la desigualdad apropiada será

$$
\left|\int_{x_0}^x\alpha(t)\,dt\right|\leq\left|\int_{x_0}^x|\alpha(t)|\,dt\right|.
$$

Utilizaremos este tipo de desigualdades para acotar superiormente $d(P(f),P(g))$: se tendrá

$$
d(P(f),P(g))\leq\int_a^b\|F(t,f(t))-F(t,g(t))\|\,dt. \tag{2.20}
$$

Una expresión del tipo $\|F(x,y)-F(x,y')\|$ puede acotarse superiormente de forma muy simple si $F$ es de clase $\mathcal{C}^1(U;\mathbb{R}^n)$, como consecuencia del teorema del valor medio del cálculo diferencial para funciones de varias variables. Sin embargo también puede acotarse fácilmente si $F$ satisface una condición más débil, basta con que exista una constante $K$ tal que $\|F(x,y)-F(x,y')\|\leq K\|y-y'\|$, para $y,y'$ en $V\subset\mathbb{R}^n$.

Nuestro próximo objetivo es utilizar las ideas anteriores para definir un dominio adecuado para $P$.

Pasemos a construir el conjunto $M$.

Sea $U\subset\mathbb{R}\times\mathbb{R}^n$ un conjunto abierto. Sea $F:U\to\mathbb{R}^n$ una aplicación continua y localmente lipschitziana respecto a la variable $y$ en $U$. Sea $(x_0,y_0)\in U$. Por ser $U$ abierto y por la Definición 5.4, existen $d>0$ y $K>0$ tales que
$$
]x_0-d,x_0+d[\times B(y_0,d)\subset U
$$
y
$$
\|F(x,y)-F(x,y')\|\leq K\|y-y'\|,
\qquad |x-x_0|<d,\quad y,y'\in B(y_0,d).
\tag{2.21}
$$

Tomemos $0<a<d$ y $0<b<d$. Entonces el cilindro cerrado

$$
C=\{(x,y):|x-x_0|\leq a,\|y-y_0\|\leq b\}
$$

está contenido en $U$.

El conjunto $C$ es compacto. Sea

$$
L=\sup_{(x,y)\in C}\|F(x,y)\|.
\tag{2.22}
$$

Si $L = 0$, entonces $F$ se anula en $C$. En este caso, para cualesquiera $0 < a' < a$ y $0 < b' < b$, el operador de Picard es constante, $P(f) \equiv y_0$, en $M = \mathcal{C}(\bar{B}(x_0,a'),\bar{B}(y_0,b'))$; su único punto fijo es $f \equiv y_0$, que es la solución buscada. Podemos, por tanto, suponer $L > 0$ en la construcción contractiva que sigue. Para $0 < a' < \min\{a,\frac{b}{L}\}$, consideremos el cono $D_{(x_0,y_0)}$ con vértice el punto $(x_0,y_0)$, altura $a'$ y radio básico $L\cdot a'$; es decir, $D_{(x_0,y_0)}$ es el cono

$$
D_{(x_0,y_0;a')}=\{(x,y):|x-x_0|\leq a',\|y-y_0\|\leq L\cdot|x-x_0|\}.
$$

Es claro que con dicha elección de $a'$ ese cono está totalmente contenido en el interior del cilindro $C$.

Podemos elegir $a'$ y $b'$ suficientemente pequeños para que $a'<\frac{1}{K}$ y se pueda garantizar que el cilindro $C$ contiene a cada cono de la forma $D_{(x_0,y;a')}$, con $y\in B(y_0,b')$. En efecto, si $a'<\min\{a,\frac{b}{4L},\frac{1}{K}\}$, $b'=\frac{b}{2}$ y $(x,z)\in D_{(x_0,y;a')}$ entonces $|x-x_0|\leq a'<a$ y

$$
\|z-y_0\|\leq\|z-y\|+\|y-y_0\|\leq L|x-x_0|+\|y-y_0\|\leq L\frac{b}{4L}+\frac{b}{2}<b.
$$

Sea $C'$ el cilindro cerrado $C'=\{(x,y):|x-x_0|\leq a',\|y-y_0\|\leq b'\}$ y denotemos $I=\bar{B}(x_0,a')\subset\mathbb{R}$. Definimos

$$
M=\{f:I\to\mathbb{R}^n:f\in\mathcal{C}(I;\mathbb{R}^n),\|f(x)-y_0\|\leq b'\text{ para }x\in I\}=\mathcal{C}(I,\bar{B}(y_0,b')).
$$

Como el espacio $\mathcal{C}(I;\mathbb{R}^n)$ es completo, si se prueba que $M$ es cerrado en $\mathcal{C}(I;\mathbb{R}^n)$ se seguiría que $M$ es completo. Para ello basta ver que si $\{h_n\}_{n\in\mathbb{N}}$ es una sucesión en $M$ convergente hacia un elemento $h\in\mathcal{C}(I;\mathbb{R}^n)$ entonces $h\in M$. Esto es inmediato pues si se verifica que $\|h_n(x)-y_0\|\leq b'$ para cada $n\in\mathbb{N}$ entonces también se cumple que $\|h(x)-y_0\|\leq b'$.

Es inmediato comprobar que la operación de Picard, restringida a las funciones de $M$, está bien definida.

Veamos que $P$ aplica $M$ en sí mismo, es decir $P(M)\subset M$. Claramente, si $f\in M$ se cumple que $P(f)$ es una función continua en $I$ tal que $P(f)(x_0)=y_0$. Estudiemos la diferencia $\|P(f)(x)-y_0\|$ para $x\in I$. Se verifica, para $x\in I$

$$
\begin{aligned}
\|P(f)(x)-y_0\|
&=\left\|\int_{x_0}^x F(t,f(t))\,dt\right\|
\leq\left|\int_{x_0}^x\|F(t,f(t))\|\,dt\right|
\leq\left|\int_{x_0}^x L\,dt\right|\\
&=L|x-x_0|\leq La'<L\frac{b}{4L}=\frac{b}{4}<b'.
\end{aligned}
$$

Esto prueba que $P(f)\in M$ si $f\in M$.

Veamos ahora que la aplicación $P$ es contractiva. Recordemos que por hipótesis $F$ satisface una condición de Lipschitz respecto a $y$. Sea $K$ una constante de Lipschitz para $F$ y sean $f,g\in M$ y $x\in I$. Se verifica

$$
\begin{aligned}
\|P(f)(x)-P(g)(x)\|
&=\left\|y_0+\int_{x_0}^x F(t,f(t))\,dt-y_0-\int_{x_0}^x F(t,g(t))\,dt\right\|=\\
&=\left\|\int_{x_0}^x[F(t,f(t))-F(t,g(t))]\,dt\right\|
\leq\left|\int_{x_0}^x\|F(t,f(t))-F(t,g(t))\|\,dt\right|\leq\\
&\leq\left|\int_{x_0}^x K\|f(t)-g(t)\|\,dt\right|
\leq K\left|\int_{x_0}^x\|f-g\|\,dt\right|=\\
&=\|f-g\|\cdot K|x-x_0|\leq\|f-g\|Ka'.
\end{aligned}
$$

Por consiguiente,

$$
d(P(f),P(g))=\|P(f)-P(g)\|\leq\|f-g\|Ka'.
$$

Por nuestra elección de $a'$, se verifica que $Ka'<1$. Por tanto, $P$ es una aplicación contractiva.

Si aplicamos el teorema del punto fijo de Banach llegaríamos a la conclusión de que existe una única función $f\in M$ tal que $f=P(f)$, es decir, tal que para cada $x\in I$ se verifica

$$
f(x)=y_0+\int_{x_0}^x F(t,f(t))\,dt.
$$

Claramente se verifica que $f(x_0)=y_0$. En principio los elementos de $M$ no tienen que ser funciones derivables, aunque sí continuas, pero si observamos el segundo miembro de la igualdad anterior comprobaremos inmediatamente que la función $f$ es derivable y que su derivada es

$$
f'(x)=F(x,f(x)),
$$

para $x\in I$.

La discusión anterior prueba que existe una única función $f$ en el conjunto $M$ que resuelve nuestro problema de condiciones iniciales (2.12). Nuestro objetivo es probar que no puede existir otra solución de $(2.12)$ cuya restricción a algún entorno abierto de $x_0$ sea distinta de $f$. En otras palabras se trata de probar la unicidad de $f$ como solución de nuestra ecuación, no como solución que esté en el conjunto $M$.

Supongamos que $f_1:I_1\to\mathbb{R}^n$ y $f_2:I_2\to\mathbb{R}^n$ son soluciones del problema de valores iniciales $(2.13)$, donde $I_1$ e $I_2$ son entornos cerrados de $x_0$. Sea $\alpha>0$ tal que $B(x_0,\alpha)\subset I_1\cap I_2$. Por continuidad de $f_1$ y $f_2$, podemos fijar $0<\alpha'<\min\{\alpha,d,1/K\}$ de modo que $\|f_i(t)-y_0\|<d$ para $i=1,2$ y $t\in\bar{B}(x_0,\alpha')$. Así, ambas gráficas permanecen en la vecindad de Lipschitz donde se verifica (2.21). Fijado este $\alpha'$, definimos
$$
M_{\alpha'}:=\max_{t\in\bar{B}(x_0,\alpha')}\|f_1(t)-f_2(t)\|.
$$
Para $i=1,2$ y $x\in\bar{B}(x_0,\alpha')$ se verifica

$$
f_i(x)=y_0+\int_{x_0}^x F(t,f_i(t))\,dt.
$$

Por tanto

$$
\begin{aligned}
\|f_1(x)-f_2(x)\|
&=\left\|\int_{x_0}^x[F(t,f_1(t))-F(t,f_2(t))]\,dt\right\|
\leq\left|\int_{x_0}^x\|F(t,f_1(t))-F(t,f_2(t))\|\,dt\right|\leq\\
&\leq K\left|\int_{x_0}^x\|f_1(t)-f_2(t)\|\,dt\right|
\leq K M_{\alpha'}\alpha'.
\end{aligned}
$$

Tomando el máximo para $x\in\bar{B}(x_0,\alpha')$, obtenemos $M_{\alpha'}\leq K\alpha'M_{\alpha'}$. Como $K\alpha'<1$ y $\alpha'$ está fijo, concluimos que $M_{\alpha'}=0$. Por tanto, $f_1(x)=f_2(x)$ para todo $x\in\bar{B}(x_0,\alpha')$.

Hemos probado, por tanto, el siguiente teorema:

**Teorema 6.1 (teorema local de existencia y unicidad; teorema de Picard).**

Sea $U\subset\mathbb{R}\times\mathbb{R}^n$ un conjunto abierto. Sea $F:U\to\mathbb{R}^n$ una aplicación continua y localmente lipschitziana respecto a la variable $y$. Sea $(x_0,y_0)\in U$. Existe un intervalo cerrado $I\subset\mathbb{R}$ con $x_0\in\operatorname{int}(I)$ y una aplicación $f:I\to\mathbb{R}^n$ que satisface el problema de valores iniciales $(2.12)$.

Si $f_1:I_1\to\mathbb{R}^n$ es otra solución del problema de valores iniciales $(2.12)$, con $x_0\in\operatorname{int}(I_1)$, existe un intervalo cerrado $J\subset I\cap I_1$, con $x_0\in\operatorname{int}(J)$ tal que $f_1(x)=f(x)$ para $x\in J$.

La misma estimación integral, aplicada unilateralmente, demuestra la unicidad en un entorno relativo de $x_0$ cuando este es un extremo de los intervalos considerados.

## 7. Prolongación de soluciones

En esta sección supondremos que $U\subset\mathbb{R}\times\mathbb{R}^n$ es un conjunto abierto y que $F:U\to\mathbb{R}^n$ es una función continua y localmente lipschitziana respecto de la variable $y$.

Sabemos que para cada $(x_0,y_0)\in U$ existe un intervalo $I(x_0,\delta_0)=[x_0-\delta_0,x_0+\delta_0]$ y una función $g_0:I(x_0,\delta_0)\to\mathbb{R}^n$ que es solución del problema de valores iniciales $(2.12)$. Sean $x_1=x_0+\delta_0$ e $y_1=g_0(x_1)$. Como $(x_1,y_1)\in U$, podemos aplicar de nuevo el teorema de existencia y unicidad al problema de valores iniciales

$$
\begin{cases}
y'=F(x,y),\\
y(x_1)=y_1,
\end{cases}
\tag{2.23}
$$

y encontrar un intervalo $I(x_1,\delta_1)=[x_1-\delta_1,x_1+\delta_1]$ y una función $g_1:I(x_1,\delta_1)\to\mathbb{R}^n$ que es solución del problema $(2.23)$. Es fácil comprobar que $g_0$ y $g_1$ deben coincidir en un intervalo $]x_1-\delta,x_1[$, con $\delta\leq\min\{x_1-x_0,\delta_1\}$. Con esto, la función definida por

$$
g(x)=
\begin{cases}
g_0(x),&x\in I(x_0,\delta_0),\\
g_1(x),&x\in[x_1,x_1+\delta_1]
\end{cases}
$$

es una solución del problema $(2.12)$, y del $(2.23)$, que está definida en un intervalo más amplio que el que, en principio, nos proporciona el teorema de existencia y unicidad. Por ello, se dirá que $g$ es una **prolongación** de $g_0$.

En esta sección pretendemos estudiar hasta qué punto puede ampliarse o prolongarse una solución local.

**Definición 7.1.**

Sea $g$ una solución del problema de valores iniciales $(2.12)$ definida en un intervalo abierto $]a,b[$. Supongamos que $a_1\leq a$ y que $b\leq b_1$. Diremos que una solución $(]a_1,b_1[,g_1)$, definida en el intervalo abierto $]a_1,b_1[$, es una **prolongación por la derecha** (resp. **prolongación por la izquierda**) de $g$ si $b_1>b$ (resp. $a_1<a$) y $g_1(x)=g(x)$ si $x\in]a,b[$.

Diremos que la solución $(I,g)$ es **prolongable por la derecha** (resp. **por la izquierda**) si admite una prolongación por la derecha (resp. por la izquierda). Diremos que una solución $(I,g)$ es una **solución maximal o global** si no admite prolongación por la derecha ni por la izquierda.

**Observación 7.2.**

Antes de proceder a demostrar el teorema fundamental de prolongación conviene aportar algunos ejemplos sobre el intervalo maximal de existencia de soluciones.

1. Si $f\in\mathcal{C}(\mathbb{R})$ entonces cualquier solución de la ecuación $y'=f(x)$ puede prolongarse a todo $\mathbb{R}$.
2. Si $f\in\mathcal{C}(]a,b[)$ pero $\lim_{x\to a^+}f(x)=+\infty$, cualquier solución de la ecuación $y'=f(x)$ con $y(x_0)=y_0$, $x_0\in]a,b[$, puede prolongarse por la izquierda hasta un intervalo cuyo extremo inferior es $a$, pero no queda definida en $a$; de hecho, la solución tiende a $-\infty$ cuando $x\to a^+$.
3. Hay soluciones de ecuaciones diferenciales que explotan para valores finitos de la variable independiente. Por ejemplo, una solución no nula de la ecuación $y'=y^2$ es de la forma $y(x)=\frac{1}{c-x}$ con $c$ constante. Obsérvese que para $x=c$ la solución no está definida y $\lim_{x\to c}|y(x)|=\infty$.

**Teorema 7.3 (teorema fundamental de prolongación).**

Sea $(I,g)$ una solución de la ecuación $y'=F(x,y)$. Existe una única solución maximal $(I_1,g_1)$ tal que $g_1(x)=g(x)$ para $x\in I$.

Obsérvese que si la solución $(I,g)$ no es maximal, lo que afirma el teorema es que $(I,g)$ es prolongable hasta una solución maximal.

**Demostración.**

Probaremos primero la compatibilidad de las soluciones. Si $u:J\to\mathbb{R}^n$ y $v:L\to\mathbb{R}^n$ son soluciones que toman el mismo valor en algún punto de $J\cap L$, entonces coinciden en todo $J\cap L$. En efecto, sea
$$
E=\{x\in J\cap L:u(x)=v(x)\}.
$$
El conjunto $E$ es no vacío y es cerrado por continuidad. También es abierto en $J\cap L$: si $\xi\in E$, el Teorema 6.1, aplicado al problema con dato inicial $(\xi,u(\xi))$, proporciona un entorno de $\xi$ en el que $u$ y $v$ coinciden. Como $J\cap L$ es un intervalo conexo, se concluye que $E=J\cap L$.

En consecuencia, una solución maximal no puede contener un extremo $\beta$ de su intervalo: el teorema de Picard aplicado a
$$
\begin{cases}
y'=F(x,y),\\
y(\beta)=g(\beta)
\end{cases}
\tag{2.24}
$$
y la compatibilidad anterior permitirían pegar $g$ con la nueva solución y prolongarla a un entorno abierto de $\beta$.

**Existencia:** Podemos suponer que $I$ es abierto; en caso contrario, el argumento anterior permite prolongar $g$ a un entorno abierto de cada extremo perteneciente a $I$. Sea
$$
\mathcal{P}=\{(J,h): J\text{ es un intervalo abierto},\ I\subset J,\ h|_I=g\}.
$$
En particular, $(I,g)\in\mathcal{P}$. Definamos
$$
I_1=\bigcup_{(J,h)\in\mathcal{P}}J,
\qquad
g_1(x)=h(x)\quad\text{si }x\in J.
$$
La definición de $g_1$ no depende de la solución $(J,h)$ elegida, por la compatibilidad probada. Además, $I_1$ es un intervalo abierto, pues todos los intervalos $J$ contienen un punto común de $I$, y $(I_1,g_1)$ es una solución, ya que coincide con alguna $h$ en un entorno abierto de cada punto.

La solución $(I_1,g_1)$ prolonga a toda solución de $\mathcal{P}$ y es maximal: si admitiera una prolongación definida en un intervalo abierto estrictamente mayor, esta pertenecería a $\mathcal{P}$ y ya estaría contenida en $(I_1,g_1)$. Una prolongación que solamente añadiera extremos cerrados permitiría, aplicando Picard en dichos extremos, construir una prolongación abierta estrictamente mayor.

**Unicidad:** Si $(I_2,g_2)$ es otra solución maximal que prolonga a $(I,g)$, su dominio es abierto y, por tanto, $(I_2,g_2)\in\mathcal{P}$. Así, $I_2\subset I_1$ y $g_2=g_1|_{I_2}$. Como $(I_1,g_1)$ prolonga a $(I_2,g_2)$ y esta es maximal, necesariamente $I_2=I_1$ y $g_2=g_1$.

$\blacksquare$

## 8. Diferenciabilidad de soluciones

En esta sección pretendemos estudiar cómo las propiedades de diferenciabilidad de la función $F$, del problema de valores iniciales (2.12), afectan a la diferenciabilidad de las soluciones de dicho problema.

Supongamos que $F \in \mathcal{C}^1(U, \mathbb{R}^n)$. En este caso la función $F$ es localmente lipschitziana respecto a la variable $y$ y en consecuencia es aplicable el teorema de existencia y unicidad. Sea $(I, g)$ una solución maximal del problema de valores iniciales (2.12). Por definición, $g \in \mathcal{C}^1(I, \mathbb{R}^n)$ y se verifica que $g'(x) = F(x, g(x))$ para cada $x \in I$. Como consecuencia inmediata de la regla de la cadena se tiene que la aplicación definida en $I$ por $x \mapsto F(x, g(x))$ es de clase $\mathcal{C}^1(I, \mathbb{R}^n)$. Por tanto, la aplicación definida en $I$ por $x \mapsto [Dg(x)] \equiv g'(x)$ está también en $\mathcal{C}^1(I, \mathbb{R}^n)$. Esto prueba que $g \in \mathcal{C}^2(I, \mathbb{R}^n)$.

Supongamos probado que las soluciones $g$ de cualquier problema (2.12) con $F \in \mathcal{C}^p(U, \mathbb{R}^n)$, $p \geq 1$, son tales que $g \in \mathcal{C}^{p+1}(I, \mathbb{R}^n)$. Trataremos de probar que si $F \in \mathcal{C}^{p+1}(U, \mathbb{R}^n)$ entonces la correspondiente solución $g \in \mathcal{C}^{p+2}(I, \mathbb{R}^n)$. Esto es de nuevo consecuencia inmediata de la regla de la cadena pues se debe cumplir que $g'(x) = F(x, g(x))$ y la aplicación $x \mapsto F(x, g(x))$ es de clase $\mathcal{C}^{p+1}(I, \mathbb{R}^n)$ y por consiguiente, la aplicación $x \mapsto g'(x)$ es de clase $\mathcal{C}^{p+1}$.

Se ha probado, por tanto, el siguiente resultado:

**Teorema 8.1.**

Sea $U \subset \mathbb{R} \times \mathbb{R}^n$ un conjunto abierto. Supongamos que $F \in \mathcal{C}^p(U, \mathbb{R}^n)$, $p \geq 1$. Sea $(I, g)$ la solución maximal del problema de valores iniciales (2.12). Se verifica que $g \in \mathcal{C}^{p+1}(I, \mathbb{R}^n)$.

Las derivadas sucesivas de la solución se obtienen por la regla de la cadena. Por ejemplo:

$$
g''(x) = \frac{\partial F}{\partial x}(x, g(x)) + \frac{\partial F}{\partial y}(x, g(x))g'(x) = \frac{\partial F}{\partial x}(x, g(x)) + \frac{\partial F}{\partial y}(x, g(x))F(x, g(x)).
$$

El solo conocimiento de la solución en $x_0$ permite conocer las derivadas sucesivas de la solución en $x_0$, si estas tienen sentido:

$$
\begin{array}{rcl}
g(x_0) & = & y_0, \\
g'(x_0) & = & F(x_0, y_0), \\
g''(x_0) & = & \dfrac{\partial F}{\partial x}(x_0, y_0) + \dfrac{\partial F}{\partial y}(x_0, y_0)F(x_0, y_0), \\
\cdots & \cdots &
\end{array}
$$

Estas relaciones son fuente de diversos métodos numéricos de resolución de ecuaciones diferenciales.

## 9. Continuidad respecto de condiciones iniciales y parámetros

Supongamos que el PVI (2.12) satisface las condiciones del Teorema de Picard. Denotemos por $y(\cdot; x_0, y_0)$ a la solución cuya existencia y unicidad garantiza dicho teorema. Al variar $x_0$ ó $y_0$ cambia la solución anterior; es decir, dicha solución depende de las condiciones iniciales. Se trata de saber qué tipo de dependencia se tiene. El siguiente teorema garantiza que, por lo menos, se tiene una dependencia continua respecto a las condiciones iniciales.

**Teorema 9.1 (dependencia continua respecto a las condiciones iniciales).**

Sea $U \subset \mathbb{R} \times \mathbb{R}^n$ un conjunto abierto. Sea $(\bar{x}_0, \bar{y}_0) \in U$. Sea $F : U \to \mathbb{R}^n$ una función continua y localmente lipschiziana respecto de la variable $y$. Existen tres números positivos $a$, $b$ y $b'$, con $b' \leq b$ tales que el problema de valores iniciales (2.12) tiene una única solución

$$
\begin{aligned}
g : \ B(\bar{x}_0, a) \times B(\bar{x}_0, a) \times B(\bar{y}_0, b') & \to B(\bar{y}_0, b), \\
(x; x_0, y_0) & \mapsto g(x; x_0, y_0).
\end{aligned}
$$

La aplicación $g$ es continua en $B(\bar{x}_0, a) \times B(\bar{x}_0, a) \times B(\bar{y}_0, b')$.

Omitimos la demostración de este teorema. Una demostración típica seguiría un esquema parecido a la demostración del teorema de Picard, pero es más complicada pues hay que ajustar el dominio de $P$ (y la imagen) para garantizar que el operador queda bien definido para $(x_0, y_0)$ en un entorno de $(\bar{x}_0, \bar{y}_0)$. La demostración puede consultarse en los libros de Rouchè, Hartman y Coddington-Levinson que aparecen en la bibliografía.

## 10. Comparación de soluciones. Lema de Gronwall

En esta sección pretendemos obtener acotaciones para las diferencias entre dos soluciones de una misma ecuación diferencial. El resultado fundamental es el llamado Lema de Gronwall, que tiene interés independientemente de las ecuaciones diferenciales, aunque tiene una clara utilidad en el estudio de las mismas.

**Definición 10.1.**

Sea $U \subset \mathbb{R} \times \mathbb{R}^n$ un conjunto abierto y $F : U \to \mathbb{R}^n$ una función continua. Sea $\epsilon > 0$. Diremos que una función $g \in \mathcal{C}^1(I;\mathbb{R}^n)$, donde $I \subset \mathbb{R}$ es un intervalo y $(x, g(x)) \in U$ para cada $x \in I$, es una solución $\epsilon$-aproximada de la ecuación diferencial $y' = F(x, y)$ si

$$
\left\|g'(x) - F(x, g(x))\right\| \leq \epsilon
$$

para cada $x \in I$.

Supongamos que $F$ es continua y localmente lipschitziana respecto de la variable $y$ en $U$ y que $g_1 : I \to \mathbb{R}^n$ (resp. $g_2 : I \to \mathbb{R}^n$) es una solución $\epsilon_1$-aproximada (resp. $\epsilon_2$-aproximada) de la ecuación $y' = F(x, y)$. Sea $x_0 \in I$. Se verifica:

$$
\begin{aligned}
\left\|\int_{x_0}^{x} g_1'(t)\,dt - \int_{x_0}^{x} F(t, g_1(t))\,dt\right\|
& = \left\|g_1(x) - g_1(x_0) - \int_{x_0}^{x} F(t, g_1(t))\,dt\right\| \\
& \leq \left|\int_{x_0}^{x} \left\|g_1'(t) - F(t, g_1(t))\right\|dt\right| \leq \epsilon_1|x - x_0|.
\end{aligned}
$$

Análogamente, se tiene que

$$
\left\|g_2(x) - g_2(x_0) - \int_{x_0}^{x} F(t, g_2(t))\,dt\right\| \leq \epsilon_2|x - x_0|;
$$

por consiguiente,

$$
\left\lVert g_1(x)-g_2(x)-(g_1(x_0)-g_2(x_0))-\int_{x_0}^{x}[F(t,g_1(t))-F(t,g_2(t))]\,dt\right\rVert\leq(\epsilon_1+\epsilon_2)\lvert x-x_0\rvert.
$$

De la desigualdad triangular se deduce inmediatamente que:

$$
\lVert g_1(x)-g_2(x)\rVert\leq\lVert g_1(x_0)-g_2(x_0)\rVert+\left\lVert\int_{x_0}^{x}[F(t,g_1(t))-F(t,g_2(t))]\,dt\right\rVert+(\epsilon_1+\epsilon_2)\lvert x-x_0\rvert.
$$

Para obtener una acotación con una constante uniforme en $I$, supongamos además que existe $k>0$ tal que
$$
\|F(t,g_1(t))-F(t,g_2(t))\|
\leq k\|g_1(t)-g_2(t)\|,
\qquad t\in I.
$$
Esta condición se cumple, en particular, si $F$ es globalmente lipschitziana respecto de $y$ con constante $k$ en $U$, o si ambas gráficas están contenidas en un subconjunto de $U$ donde $F$ admite dicha constante. Se verifica entonces que

$$
\lVert g_1(x)-g_2(x)\rVert\leq\lVert g_1(x_0)-g_2(x_0)\rVert+k\left\lvert\int_{x_0}^{x}\lVert g_1(t)-g_2(t)\rVert\,dt\right\rvert+(\epsilon_1+\epsilon_2)\lvert x-x_0\rvert.
$$

Si denotamos por $g$ la función definida en $I$ por $g(x)=\lVert g_1(x)-g_2(x)\rVert$, tenemos que

$$
g(x)\leq g(x_0)+(\epsilon_1+\epsilon_2)\lvert x-x_0\rvert+k\left\lvert\int_{x_0}^{x}g(t)\,dt\right\rvert. \tag{2.25}
$$

Por tanto la función $g$ está acotada superiormente por una expresión que contiene a la integral de la propia función. Cuando se dan este tipo de desigualdades suele ser útil el lema que sigue (lema de Gronwall) que permite obtener una acotación de la propia función en función de los demás términos de la desigualdad.

**Lema 10.2 (lema de Gronwall).**

Sea $I=[x_0,b]\subset\mathbb{R}$ un intervalo cerrado. Sean $\alpha,g:I\to\mathbb{R}$ y $\beta:I\to[0,\infty[$ funciones continuas tales que

$$
g(x)\leq\alpha(x)+\int_{x_0}^{x}\beta(t)g(t)\,dt, \tag{2.26}
$$

para $x\in I$. Se verifica que

$$
g(x)\leq\alpha(x)+\int_{x_0}^{x}\alpha(s)\beta(s)\exp\left(\int_{s}^{x}\beta(u)\,du\right)ds. \tag{2.27}
$$

**Demostración.**

Sea $h(x)=\int_{x_0}^{x}\beta(s)g(s)\,ds$, para $x\in I$. La función $h$ es derivable y, por (2.26), verifica que

$$
h'(x)=\beta(x)g(x)\leq\alpha(x)\beta(x)+\beta(x)\int_{x_0}^{x}\beta(s)g(s)\,ds=\alpha(x)\beta(x)+\beta(x)h(x).
$$

Por consiguiente,

$$
h'(x)-\beta(x)h(x)\leq\alpha(x)\beta(x).
$$

Si multiplicamos la ambos miembros de la desigualdad anterior por $\exp\left(-\int_{x_0}^{x}\beta(s)\,ds\right)$ y denotamos $h_1(x)=h(x)\exp\left(-\int_{x_0}^{x}\beta(s)\,ds\right)$, para $x\in I$, se comprueba inmediatamente que

$$
h_1'(x)\leq\alpha(x)\beta(x)\exp\left(-\int_{x_0}^{x}\beta(s)\,ds\right).
$$

Como $h_1(x_0)=h(x_0)e^0=0\cdot1=0$, de la desigualdad anterior se deduce, por integración que

$$
h_1(x)\leq\int_{x_0}^{x}\alpha(s)\beta(s)\exp\left(-\int_{x_0}^{s}\beta(u)\,du\right)ds.
$$

Por consiguiente, multiplicando ambos miembros de la desigualdad anterior por $\exp\left(\int_{x_0}^{x}\beta(u)\,du\right)$ concluimos inmediatamente que

$$
h(x)\leq\int_{x_0}^{x}\alpha(s)\beta(s)\exp\left(\int_{s}^{x}\beta(u)\,du\right)ds.
$$

Por tanto, como $g(x)\leq\alpha(x)+h(x)$, para $x\in I$, obtenemos finalmente la desigualdad deseada (2.27).

$\blacksquare$

Continuando con la discusión del principio de la sección, podemos ver inmediatamente que la función $g$ satisface las condiciones del lema de Gronwall, tomando $\alpha(x)=g(x_0)+(\epsilon_1+\epsilon_2)\lvert x-x_0\rvert$ y $\beta(x)=k$, para cada $x\in I$. Utilizando dicho lema y tras efectuar el cálculo de las integrales correspondientes se concluye inmediatamente que

$$
g(x)\leq g(x_0)e^{k(x-x_0)}+(\epsilon_1+\epsilon_2)\frac{e^{k(x-x_0)}-1}{k}. \tag{2.28}
$$

Esta desigualdad es válida solo para $x\geq x_0$, ello es debido a que el lema de Gronwall ha sido enunciado para intervalos de la forma $[x_0,b]$. Con las modificaciones obvias, el lema de Gronwall puede ser enunciado para intervalos de la forma $[a,x_0]$. Su correspondiente demostración sería idéntica pero considerando integrales de la forma $\int_{x}^{x_0}u(s)\,ds$. Ello repercutiría en que en lugar de aparecer factores de la forma $k(x-x_0)$ ahora aparecerían factores de la forma $k(x_0-x)$. Por tanto, para obtener una desigualdad del tipo (2.28) que sea válida para todo $x\in I$ bastaría sustituir los factores $k(x-x_0)$ por los $k\lvert x-x_0\rvert$. Se verifica, por tanto, para $x\in I$ que

$$
g(x)\leq g(x_0)e^{k\lvert x-x_0\rvert}+(\epsilon_1+\epsilon_2)\frac{e^{k\lvert x-x_0\rvert}-1}{k}. \tag{2.29}
$$

Se ha probado el siguiente teorema:

**Teorema 10.3.**

Sea $U\subset\mathbb{R}\times\mathbb{R}^{n}$ un conjunto abierto y sea $F:U\to\mathbb{R}^{n}$ una función continua. Sean $g_1:I\to\mathbb{R}^{n}$ y $g_2:I\to\mathbb{R}^{n}$ soluciones $\epsilon_1$-aproximada y $\epsilon_2$-aproximada, respectivamente, de la ecuación diferencial $y'=F(x,y)$. Supongamos que existe $k>0$ tal que
$$
\|F(t,g_1(t))-F(t,g_2(t))\|
\leq k\|g_1(t)-g_2(t)\|,
\qquad t\in I.
$$
Sea $x_0\in I$. Se verifica

$$
\lVert g_1(x)-g_2(x)\rVert\leq\lVert g_1(x_0)-g_2(x_0)\rVert e^{k\lvert x-x_0\rvert}+(\epsilon_1+\epsilon_2)\frac{e^{k\lvert x-x_0\rvert}-1}{k}. \tag{2.30}
$$

En particular, la hipótesis anterior se cumple si $F$ es globalmente lipschitziana respecto de $y$ con constante $k$ en $U$, o en un subconjunto de $U$ que contenga ambas gráficas.

Si $F$ es solamente localmente lipschitziana respecto de $y$, para cada intervalo compacto $J\subset I$ que contenga a $x_0$ existe una constante $k_J$, que puede depender de $J$, $g_1$ y $g_2$, tal que la hipótesis anterior se cumple en $J$. Por tanto, la desigualdad (2.30) es válida en $J$ con $k_J$, pero no proporciona necesariamente una constante uniforme en todo $I$.

En efecto, una cubierta finita del conjunto compacto $\{t\in J:g_1(t)=g_2(t)\}$ por intervalos en los que ambas gráficas permanecen en una misma vecindad de Lipschitz proporciona la acotación cerca de los puntos de coincidencia. Fuera de la unión de esos intervalos, $\|g_1-g_2\|$ tiene un mínimo positivo y $\|F(t,g_1(t))-F(t,g_2(t))\|$ está acotado, lo que permite completar la acotación aumentando $k_J$ si es necesario.

El teorema anterior nos aporta una acotación de las diferencias entre los valores de dos soluciones aproximadas en función de la diferencia que existe para $x=x_0$. Obsérvese también que si $g_1$ y $g_2$ son dos soluciones de la ecuación definidas en un mismo intervalo entonces puede tomarse $\epsilon_1=\epsilon_2=0$.

Si $F$ es localmente lipschitziana respecto de $y$, también se verifica la unicidad global: si $g_1$ y $g_2$ son dos soluciones exactas definidas en un mismo intervalo $I$ y $g_1(x_0)=g_2(x_0)$, entonces $g_1=g_2$ en $I$. En efecto, el conjunto
$$
E=\{x\in I:g_1(x)=g_2(x)\}
$$
es no vacío y cerrado. Además es abierto en $I$, porque para cada $\xi\in E$ el Teorema 6.1, aplicado al dato inicial $(\xi,g_1(\xi))$, garantiza que ambas soluciones coinciden en un entorno de $\xi$. Como $I$ es conexo, $E=I$. Este argumento evita suponer una constante de Lipschitz uniforme en todo $I$.

## 11. Diferenciabilidad de las soluciones respecto a las condiciones iniciales

Anteriormente hemos visto, en el Teorema 8.1, que si la función $F$ es de clase $C^{p}$ entonces la aplicación

$$
y:x\in I\mapsto y(x;x_0,y_0)
$$

es una función de clase $C^{p+1}$ para cada $(x_0,y_0)$ fijado. Esta función depende obviamente de $(x_0,y_0)$. En el resultado que sigue se prueba un resultado sobre la diferenciabilidad de las soluciones respecto a las condiciones iniciales.

**Teorema 11.1 (diferenciabilidad respecto a las condiciones iniciales).**

Sea $U\subset\mathbb{R}\times\mathbb{R}^{n}$ un conjunto abierto. Sea $F:U\to\mathbb{R}^{n}$ una función de clase $C^{1}(U,\mathbb{R}^{n})$. Para cada $(x_0,y_0)\in U$ sea $J_m(x_0,y_0)$ el intervalo maximal de existencia de una solución de la ecuación $y'=F(x,y)$ con condición inicial $y(x_0)=y_0$. Sea

$$
\mathcal{D}=\{(x;x_0,y_0):(x_0,y_0)\in U,\ x\in J_m(x_0,y_0)\}.
$$

Denotemos por $\gamma_{x_0,y_0}:J_m(x_0,y_0)\to\mathbb{R}^n$ la única solución maximal que satisface $\gamma_{x_0,y_0}(x_0)=y_0$ y consideremos la aplicación

$$
\begin{aligned}
g:\quad \mathcal{D}&\to\mathbb{R}^{n},\\
(x;x_0,y_0)&\mapsto g(x;x_0,y_0):=\gamma_{x_0,y_0}(x).
\end{aligned}
$$

Se verifica que $\mathcal{D}$ es un subconjunto abierto de $\mathbb{R}\times U$, que $g\in C^{1}(\mathcal{D},\mathbb{R}^{n})$ y, para $(x_0,y_0)\in U$, que la aplicación definida en $J_m(x_0,y_0)$ por $x\mapsto g(x;x_0,y_0)$ es de clase $C^{2}(J_m(x_0,y_0))$.

Omitimos también la demostración de este teorema. La demostración puede consultarse en los libros de Rouchè, Hartman y Coddington-Levinson que aparecen en la bibliografía.

## 12. Dependencia de las soluciones respecto de los parámetros

En numerosas ecuaciones se presentan situaciones susceptibles de ser modelizadas mediante una ecuación diferencial pero dicha ecuación diferencial depende de algunas constantes que dependiendo de la situación pueden tomar un valor u otro. Piénsese por ejemplo en un péndulo: cada péndulo tiene una longitud concreta pero si se pretende estudiar el movimiento de un péndulo, en general, la longitud de un péndulo debe figurar en la formulación de la ecuación diferencial que describe la ley del movimiento del péndulo (que está basada en las leyes del movimiento de Newton). Las correspondientes soluciones dependerán de dicha longitud, que actúa como “parámetro” de la ecuación y de las soluciones.

Nuestro objetivo en esta sección es estudiar ecuaciones diferenciales de la forma

$$
y'=F(x,y,\lambda)
$$

donde $x$, $y$, $y'$ tienen el mismo significado que hasta ahora pero donde $\lambda$ puede tomar como valor los elementos de un cierto conjunto, típicamente toma valores en un algún espacio topológico y muy frecuentemente en algún subconjunto de $\mathbb{R}^{k}$. Las soluciones de la ecuación diferencial dependerán de $x$, de las condiciones iniciales $(x_0,y_0)$ y del parámetro $\lambda$. Pretendemos estudiar la existencia y unicidad de soluciones de dicha ecuación y la dependencia de dichas soluciones respecto de $\lambda$. En particular si $\lambda$ toma valores en un espacio topológico puede hablarse de la continuidad de las soluciones respecto de $\lambda$. Si $\lambda$ toma valores en algún abierto de un espacio de dimensión finita puede hablarse también de la diferenciabilidad de las soluciones respecto de $\lambda$.

El siguiente resultado, de existencia y unicidad de soluciones, puede ser probado siguiendo las pautas de los teoremas anteriores.

**Teorema 12.1.**

Sean $I\subset\mathbb{R}$ y $V\subset\mathbb{R}^{n}$ conjuntos abiertos y sea $\Lambda$ un espacio métrico. Sea $F:I\times V\times\Lambda\to\mathbb{R}^{n}$ una aplicación tal que:

1. Para cada $\lambda\in\Lambda$, la aplicación $(x,y)\mapsto F(x,y,\lambda)$ es de clase $C^{1}(I\times V)$.
2. $F$ y $D_2F$ son continuas en $I\times V\times\Lambda$.

Aquí $D_2F=D_yF$ denota la diferencial parcial de $F$ respecto de la variable $y$.

Se verifica que para cada $(x_0,y_0,\lambda_0)\in I\times V\times\Lambda$ existen unas bolas $B(x_0,\delta)\subset I$ y $B(\lambda_0,\tau)\subset\Lambda$ tales que

- **a)** Para cada $\lambda\in B(\lambda_0,\tau)$ existe una única solución $h(\cdot,\lambda):B(x_0,\delta)\to V$ del problema de valores iniciales

  $$
  \begin{cases}
  y'=F(x,y,\lambda)\\
  y(x_0,\lambda)=y_0
  \end{cases}
  $$

- **b)** La aplicación $(x,\lambda)\mapsto h(x,\lambda)$ es continua y acotada en $B(x_0,\delta)\times B(\lambda_0,\tau)$.
