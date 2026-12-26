---
{"dg-publish":true,"permalink":"/06-ecuaciones-diferenciales-i/apuntes/edo1-tema01/","created":"2026-12-26T07:22:14.259+01:00","updated":"2026-12-26T11:30:47.975+01:00","dg-note-properties":{}}
---

[[06 Ecuaciones Diferenciales I/EDO1-indice\|Volver al índice]]

# Tema 1: Ecuaciones de primer orden

- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#1. Ecuaciones del tipo $y'=g(x)$\|1. Ecuaciones del tipo $y'=g(x)$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#1.1. Problema analítico.\|1.1. Problema analítico]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#1.2. Problema geométrico.\|1.2. Problema geométrico]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#2. Ecuaciones de la forma $y'=h(y)$\|2. Ecuaciones de la forma $y'=h(y)$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#2.1. Problema analítico\|2.1. Problema analítico]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#2.2. Unicidad de soluciones en el caso en que $h(y_0)=0$\|2.2. Unicidad de soluciones en el caso en que $h(y_0)=0$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#2.3. Problema geométrico\|2.3. Problema geométrico]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#2.4. Ejemplos\|2.4. Ejemplos]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#3. Ecuaciones diferenciales y campos vectoriales\|3. Ecuaciones diferenciales y campos vectoriales]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#3.1. Factores integrantes\|3.1. Factores integrantes]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#3.2. Factor integrante dependiente sólo de la variable $x$\|3.2. Factor integrante dependiente sólo de la variable $x$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#3.3. Otros tipos de factores integrantes\|3.3. Otros tipos de factores integrantes]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#4. Ecuaciones con variables separadas\|4. Ecuaciones con variables separadas]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#5. Ecuaciones Lineales de Primer Orden\|5. Ecuaciones lineales de primer orden]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#6. Otros tipos de ecuaciones\|6. Otros tipos de ecuaciones]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#6.1. La ecuación de Bernoulli\|6.1. La ecuación de Bernoulli]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#6.2. Ecuaciones de la forma $y' = f(\alpha x + \beta y + \gamma)$\|6.2. Ecuaciones de la forma $y'=f(\alpha x+\beta y+\gamma)$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#6.3. Ecuaciones homogéneas\|6.3. Ecuaciones homogéneas]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#6.4. La ecuación de Riccati\|6.4. La ecuación de Riccati]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#7. Ecuaciones de la forma $F(x,y,y')=0$\|7. Ecuaciones de la forma $F(x,y,y')=0$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#7.1. Interpretación geométrica\|7.1. Interpretación geométrica]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#7.2. Ecuaciones de la forma $f(x,y')=0$\|7.2. Ecuaciones de la forma $F(x,y')=0$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#7.3. Ecuaciones de la forma $f(y,y')=0$\|7.3. Ecuaciones de la forma $F(y,y')=0$]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#7.4. La ecuación de Lagrange\|7.4. La ecuación de Lagrange]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#7.5. La ecuación de Clairaut\|7.5. La ecuación de Clairaut]]
- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#8. Aplicaciones de las ecuaciones diferenciales de primer orden\|8. Aplicaciones de las ecuaciones diferenciales de primer orden]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#8.1. Ecuación diferencial de un haz de curvas\|8.1. Ecuación diferencial de un haz de curvas]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#8.2. Trayectorias ortogonales\|8.2. Trayectorias ortogonales]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#8.3. Trayectorias oblicuas\|8.3. Trayectorias oblicuas]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#8.4 Crecimiento de poblaciones.\|8.4. Crecimiento de poblaciones]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#8.5 Desintegración radiactiva.\|8.5. Desintegración radiactiva]]
	- [[06 Ecuaciones Diferenciales I/apuntes/edo1-tema01#8.6 La ley de enfriamiento de Newton\|8.6. La ley de enfriamiento de Newton]]

## 1. Ecuaciones del tipo $y'=g(x)$

El lector, por sus estudios sobre el análisis de funciones de una variable real, debe conocer los conceptos de derivada y de integral de una función y también el Teorema Fundamental del Cálculo, que relaciona ambos conceptos. En esta sección se analizará con más detalle, y probablemente con un punto de vista más geométrico, dicha relación. Ello nos servirá para introducir algunos elementos esenciales de la teoría de ecuaciones diferenciales ordinarias.

### 1.1. Problema analítico.

Dada una función $g :]a, b[ \to \mathbb{R}$ continua, nos planteamos el problema de encontrar una función $y :]a, b[ \to \mathbb{R}$ de clase $\mathcal{C}^1$ tal que para cada $x \in ]a, b[$ se verifique que $y'(x) = g(x)$. Este problema suele escribirse, abreviadamente, en forma de ecuación:

$$
y' = g.
\tag{1.1}
$$

Esta ecuación tiene una naturaleza que, posiblemente, es diferente a la de otras ecuaciones que el lector se haya planteado. Aquí lo que se busca no es un número real o complejo: *la incógnita es una función*.

El teorema fundamental del cálculo nos garantiza que, debido a la continuidad de $g$, dicho problema siempre tiene solución. *Las funciones $y$ que resuelven nuestro problema son precisamente las primitivas de la función $g$*. Si $x_0 \in ]a, b[$, una primitiva $G :]a, b[ \to \mathbb{R}$ de la función $g$ está definida para $x \in ]a, b[$ por

$$
G(x) = \int_{x_0}^{x} g(t)\,dt.
$$

Las demás primitivas son las funciones $y$ de la forma $y = G + c$, donde $c \in \mathbb{R}$ es una (función) constante arbitraria. Por consiguiente, el problema planteado tiene infinitas soluciones, iguales entre sí salvo constantes aditivas.

Si $x_0 \in ]a, b[$ e $y_0 \in \mathbb{R}$, se puede plantear el problema de encontrar una función $y :]a, b[ \to \mathbb{R}$ tal que $y'(x) = g(x)$, para cada $x \in ]a, b[$, y tal que $y(x_0) = y_0$. Este problema suele escribirse de forma abreviada como

$$
\begin{cases}
y' = g, \\
y(x_0) = y_0,
\end{cases}
\tag{1.2}
$$

y se denomina **problema de valores iniciales**.

Para resolver este problema, teniendo en cuenta la discusión anterior, cualquier solución de la ecuación $y' = g$ está definida, para $x \in ]a, b[$, por

$$
y(x) = c + \int_{x_0}^{x} g(t)\,dt,
$$

para alguna constante $c \in \mathbb{R}$. Como además debe cumplirse $y(x_0) = y_0$, necesariamente $c = y_0$. Por consiguiente, la **única** solución del problema de valores iniciales (1.2) es la función $y :]a, b[ \to \mathbb{R}$ definida, para $x \in ]a, b[$, por

$$
y(x) = y_0 + \int_{x_0}^{x} g(t)\,dt.
\tag{1.3}
$$

**Ejemplo 1.1.**

Tratemos de encontrar la solución del problema de valores iniciales

$$
\begin{cases}
y' = 2xe^{-x^2}, \\
y(0) = 3.
\end{cases}
\tag{1.4}
$$

En este caso, no se especifica el intervalo $]a, b[$ en el que está definida la función $g$. Para que nuestro problema tenga sentido la función $g$ debe estar definida en un intervalo abierto que contenga a $x_0 = 0$. En este caso se entenderá que $g$ está definida por $g(x) = 2xe^{-x^2}$ para cada $x \in \mathbb{R}$. Según (1.3), la solución del problema de valores iniciales (1.4) es la función $y : \mathbb{R} \to \mathbb{R}$ definida por

$$
y(x) = 3 + \int_0^x 2te^{-t^2}\,dt = 3 + \left[-e^{-t^2}\right]_0^x = 4 - e^{-x^2}.
$$

$\bullet$

### 1.2. Problema geométrico.

Antes de pasar a estudiar el problema geométrico equivalente al problema (1.2), estudiaremos algunas propiedades del campo vectorial sobre $\mathbb{R}^2$ que define, de forma natural, una función de variable real y de clase $\mathcal{C}^1$.

Supongamos que $f :]a, b[ \to \mathbb{R}$ es una función diferenciable con continuidad. Para cada $c \in \mathbb{R}$ denotemos por $f_c :]a, b[ \to \mathbb{R}$ la función definida por $f_c(x) = f(x) + c$. Obsérvese que $f = f_0$. Para cada punto $P(x, f_c(x))$ de la gráfica de la función $f_c$ resulta que el vector $(1, f_c'(x)) = (1, f'(x))$ es un vector tangente a dicha gráfica en el punto $P$. Este vector tangente es independiente de $c$.

Consideremos ahora la banda $U = ]a, b[ \times \mathbb{R} \subset \mathbb{R}^2$. Por cada punto $Q(x_0, y_0) \in U$ pasa una y sólo una de las gráficas de las funciones $f_c$, concretamente la gráfica de la función $f_{y_0-f(x_0)} = f + (y_0 - f(x_0))$. Un vector tangente a la gráfica de esta función en el punto $(x_0, y_0)$ es el vector $(1, f'(x_0))$.

Podemos definir un **campo vectorial continuo**

$$
\begin{aligned}
X:\quad U &\to \mathbb{R}^2, \\
(x, y) &\mapsto (1, f'(x)).
\end{aligned}
$$

Este campo vectorial es **invariante por traslaciones paralelas al eje OY**. Es decir, $X(x, y+h) = X(x, y)$, para cada $(x, y) \in U$ y cada $h \in \mathbb{R}$. Obsérvese además que, por ser $X_1(x, y) = 1 \neq 0$ para cada $(x, y) \in U$, el campo vectorial nunca es paralelo al eje de ordenadas (es transverso a dicho eje).

En resumen:

**Teorema 1.1.**

Dada una función $f \in \mathcal{C}^1(]a, b[)$, existe un campo vectorial continuo $X : U = ]a, b[ \times \mathbb{R} \to \mathbb{R}^2$ que es invariante por traslaciones paralelas al eje de ordenadas, es transverso a dicho eje y tiene la propiedad de que para cada $(x_0, y_0) \in U$ el vector $X(x_0, y_0)$ es tangente a la gráfica de la función $f + (y_0 - f(x_0))$ en dicho punto.

![](edo1-tema01/figura-1-1.png)

Figura 1.1: Campo vectorial asociado a la ecuación $y' = 2x$. Las curvas que aparecen son curvas integrales del campo vectorial: las parábolas de ecuación $y = x^2 + c$.

Supongamos ahora que $g :]a, b[ \to \mathbb{R}$ es una función continua. Consideremos la banda $U = ]a, b[ \times \mathbb{R}$ y sea

$$
X : U \to \mathbb{R}^2
$$

el campo vectorial definido, para $(x, y) \in U$, por

$$
X(x, y) = (1, g(x)).
\tag{1.5}
$$

Este campo vectorial es un campo continuo, invariante por traslaciones paralelas al eje de ordenadas y transverso a dicho eje.

Dado el campo vectorial $X$ definido en (1.5) y un punto $(x_0, y_0) \in U$, nos podemos plantear el siguiente

**Problema geométrico:** *encontrar una curva $\gamma$ de clase $\mathcal{C}^1$ en $U$ tal que $(x_0, y_0) \in \gamma$ y tal que para cada $(x, y) \in \gamma$ el vector $X(x, y)$ sea tangente a $\gamma$ en el punto $(x, y)$, es decir, $X(x, y) \in T((x, y); \gamma)$.*

Una curva $\gamma$ con la propiedad de que para cada $(x, y) \in \gamma$ se verifica que $X(x, y) \in T((x, y); \gamma)$ se denomina **curva integral del campo vectorial $X$**. Con esta nomenclatura nuestro problema es

**Problema geométrico equivalente:** *encontrar una curva integral del campo $X : U \to \mathbb{R}^2$, definido por (1.5), de clase $\mathcal{C}^1$ y que contenga al punto $(x_0, y_0)$.*

El problema de valores iniciales (1.2) tiene una única solución $y$ dada por (1.3). La gráfica $\gamma = \operatorname{Gr}(y)$ es tal que $(x_0, y_0) \in \operatorname{Gr}(y)$ y tal que

$$
(1, y'(x)) = (1, g(x)) \in T((x, y(x)); \operatorname{Gr}(y)),
$$

para cada $x \in ]a, b[$. Por consiguiente, la curva $\gamma = \operatorname{Gr}(y)$ resuelve nuestro problema geométrico.

Se ha probado, por tanto, que existe una única curva $\gamma$, descriptible en forma explícita y maximal en $U$, que sea solución de nuestro problema.

En principio, podrían existir otras curvas, no descriptibles en forma explícita, que también resolviesen nuestro problema. Veamos que toda curva integral conexa y maximal coincide con la gráfica anterior.

Supongamos que $\gamma$ es una curva solución de nuestro problema. Sea $(]\alpha, \beta[, \phi)$ una representación paramétrica local de $\gamma$ alrededor de $(x_0, y_0)$, de modo que $(x_0, y_0) = \phi(t_0)$ para algún $t_0 \in ]\alpha, \beta[$.

Se debe verificar que $(1, g(\phi_1(t))) \in T(\phi(t); \gamma)$, para $t \in ]\alpha, \beta[$. Como, para $t \in ]\alpha, \beta[$, una base de $T(\phi(t); \gamma)$ está formada por $\{(\phi_1'(t), \phi_2'(t))\}$, necesariamente existe una función $\lambda : ]\alpha, \beta[ \to \mathbb{R}$ tal que $(1, g(\phi_1(t))) = \lambda(t)(\phi_1'(t), \phi_2'(t))$. Esta relación implica, en particular, que

- $\phi_1'(t) \neq 0$, para cada $t \in ]\alpha, \beta[$.
- $\lambda(t) = 1/\phi_1'(t)$ y

$$
g(\phi_1(t)) = \frac{\phi_2'(t)}{\phi_1'(t)}.
\tag{1.6}
$$

Como $\phi$ es de clase $\mathcal{C}^1$ y $\phi_1'$ no se anula ni cambia de signo en el intervalo $]\alpha,\beta[$, la función $\phi_1$ es estrictamente monótona y, por tanto, invertible. Sea $]c, d[ = \phi_1(]\alpha, \beta[) \subset ]a, b[$. Sea $h :]c, d[ \to \mathbb{R}$ la aplicación definida, para $x \in ]c, d[$, por

$$
h(x) = \phi_2(\phi_1^{-1}(x)).
\tag{1.7}
$$

Es inmediato comprobar que la porción $\phi(]\alpha,\beta[)$ de $\gamma$ coincide con $\operatorname{Gr}(h)$. Además, por la regla de derivación de funciones inversas,

$$
h'(x) = \phi_2'(\phi_1^{-1}(x)) \frac{1}{\phi_1'(\phi_1^{-1}(x))} = \frac{\phi_2'(t)}{\phi_1'(t)},
$$

donde $t = \phi_1^{-1}(x)$. Teniendo en cuenta la expresión (1.6), se tiene que $h'(x) = g(x)$ para cada $x \in ]c, d[$. Por consiguiente, la porción considerada de $\gamma$ puede describirse en forma explícita en el intervalo $]c, d[ \subset ]a, b[$. Como $x_0=\phi_1(t_0)\in]c,d[$ y $h(x_0)=y_0$, la unicidad de (1.2) implica que $h$ coincide con $y$ en $]c, d[$.

El mismo argumento, aplicado en cualquier punto de $\gamma$, prueba que $\gamma$ es localmente la gráfica de una primitiva de $g$. Como $\gamma$ es conexa y pasa por $(x_0,y_0)$, la constante aditiva que la distingue localmente de $y$ debe ser la misma en toda la curva y es nula; por tanto, $\gamma\subset\operatorname{Gr}(y)$. La maximalidad de $\gamma$ implica que $\gamma=\operatorname{Gr}(y)$. Esto prueba el teorema que sigue.

**Teorema 1.2.**

Sea $g :]a, b[ \to \mathbb{R}$ una función continua. Sean $U = ]a, b[ \times \mathbb{R}$, $(x_0, y_0) \in U$ y $X : U \to \mathbb{R}^2$ el campo definido, para $(x, y) \in U$, por $X(x, y) = (1, g(x))$. Existe una única curva $\gamma$ de clase $\mathcal{C}^1$, conexa y maximal en $U$, tal que $(x_0, y_0) \in \gamma$ y tal que para cada $(x, y) \in \gamma$ se verifica que $X(x, y) = (1, g(x)) \in T((x, y); \gamma)$: la gráfica de la solución de (1.2).

**Observación 1.3. Formas diferenciales nulas en curvas.**

En numerosos libros elementales el método para resolver el problema de valores iniciales (1.2) se plantea, de forma esquemática, de la siguiente manera.

$$
y' = g(x) \Leftrightarrow \frac{dy}{dx} = g(x) \Leftrightarrow dy = g(x)\,dx.
$$

Integrando ambos miembros de la última expresión

$$
\int_{y_0}^{y} dy = \int_{x_0}^{x} g(t)\,dt \Leftrightarrow y - y_0 = \int_{x_0}^{x} g(t)\,dt.
$$

Por tanto, la solución de (1.2) está dada por

$$
y = y_0 + \int_{x_0}^{x} g(t)\,dt,
$$

que coincide formalmente con (1.3).

Con los conocimientos disponibles, el “razonamiento” anterior constituye una cadena de incorrecciones, que conduce a una expresión “correcta”. En particular, la derivada $y'$ de una función no es un cociente de las “cantidades” $dy$ y $dx$.

Es posible, no obstante, obtener una formulación, por medio de las formas diferenciales, en la que ese tipo de “razonamientos” tiene sentido. Sin embargo, para precisar esta metodología es necesario el concepto de **forma diferencial**, que se trata en la asignatura de **Análisis vectorial**.

## 2. Ecuaciones de la forma $y'=h(y)$

### 2.1. Problema analítico

Sea $h:]c,d[\to\mathbb{R}$ una función continua, sea $y_0\in]c,d[$ y sea $x_0\in\mathbb{R}$. Nos planteamos el problema de determinar una función, de clase $\mathcal{C}^1$, $y:]a,b[\to\mathbb{R}$, donde $]a,b[$ es un intervalo que contiene a $x_0$, con $y(]a,b[)\subset]c,d[$ y con las propiedades

- $y(x_0)=y_0$,
- $y'(x)=h(y(x))$, para cada $x\in]a,b[$.

Este problema se denomina **problema de valores iniciales** y se representa abreviadamente como

$$
\begin{cases}
y'=h(y),\\
y(x_0)=y_0.
\end{cases}
\tag{1.8}
$$

**A.- Caso $h(y_0)=0$.** Si $y_0\in]c,d[$ es tal que $h(y_0)=0$ entonces claramente la función $y:\mathbb{R}\to\mathbb{R}$ definida por $y(x)=y_0$, para cada $x\in\mathbb{R}$, es una solución de nuestro problema pues $y'(x)=0=h(y_0)=h(y(x))$, para cada $x\in\mathbb{R}$.

**B.- Caso $h(y_0)\neq0$.** Si $y_0\in]c,d[$ es tal que $h(y_0)\neq0$, pretendemos encontrar, si ello es posible, un procedimiento para determinar la solución del problema (1.8).

Para motivar nuestro tratamiento, supongamos, por un momento, que $y$ es una solución de nuestro problema, que está definida en $]a,b[$ y es tal que $h(y(x))\neq0$ para $x\in]a,b[$. Para cada $x\in]a,b[$ debe verificarse que $y'(x)=h(y(x))$. Por consiguiente

$$
\frac{y'(x)}{h(y(x))}=1.
$$

Integrando ambos miembros de la igualdad anterior entre $x_0$ y $x\in]a,b[$ y efectuando el cambio de variable definido por $u=y(t)$ podemos escribir que

$$
\int_{x_0}^{x}\frac{y'(t)}{h(y(t))}\,dt=\int_{y_0}^{y(x)}\frac{du}{h(u)}=x-x_0.
\tag{1.9}
$$

La relación anterior nos indica que la función $y$ debe ser una función definida implícitamente por la ecuación

$$
\int_{y_0}^{y}\frac{du}{h(u)}-(x-x_0)=0.
\tag{1.10}
$$

El primer miembro de la expresión anterior tiene sentido para cualquier $x\in\mathbb{R}$ y para $y$ en cualquier intervalo que contenga a $y_0$ y en el que $h$ no se anule.

Pasemos a describir rigurosamente el método de resolución del problema (1.8) para el caso en que $h(y_0)\neq0$. El conjunto $]c,d[\setminus h^{-1}(\{0\})$ es un conjunto abierto en $\mathbb{R}$. Sea $V=]r,s[$ la componente conexa de $y_0$ en dicho abierto. Para cada $y\in V$ se cumple que $h(y)\neq0$. Sea $G:\mathbb{R}\times V\to\mathbb{R}$ la aplicación definida, para $(x,y)\in\mathbb{R}\times V$, por

$$
G(x,y)=\int_{y_0}^{y}\frac{du}{h(u)}-(x-x_0).
$$

La función $G$ es de clase $\mathcal{C}^1$, se verifica que $G(x_0,y_0)=0$ y que

$$
\frac{\partial G}{\partial y}(x,y)=\frac{1}{h(y)}\neq0,
$$

para cada $(x,y)\in\mathbb{R}\times V$. Se cumplen las condiciones del teorema de la función implícita y, por tanto, después de reducir los entornos si es necesario, podemos asegurar que existe un intervalo $]a,b[\subset\mathbb{R}$, con $x_0\in]a,b[$, y una única función $f:]a,b[\to V$ tal que $f(x_0)=y_0$ y tal que $G(x,f(x))=0$ para cada $x\in]a,b[$. Es decir,

$$
\int_{y_0}^{f(x)}\frac{du}{h(u)}-(x-x_0)=0,
$$

para $x\in]a,b[$. Derivando el primer miembro de la expresión anterior respecto de $x$, tenemos que

$$
f'(x)\frac{1}{h(f(x))}-1=0.
$$

Es decir,

$$
f'(x)=h(f(x)),
$$

para $x\in]a,b[$. Esto prueba que $y=f$ es una solución del problema de valores iniciales (1.8).

Además, la solución es única localmente. En efecto, la función

$$
H(y)=\int_{y_0}^{y}\frac{du}{h(u)}
$$

es estrictamente monótona en $V$, pues $H'(y)=1/h(y)$ tiene signo constante y no nulo. Toda solución $\widetilde y$ de (1.8), mientras permanezca en $V$ y en el dominio común con $f$, cumple $H(\widetilde y(x))=x-x_0$ y, por tanto, coincide con $f$. Por continuidad, toda solución permanece en $V$ en un entorno suficientemente pequeño de $x_0$, de modo que dos soluciones cualesquiera coinciden en un entorno de $x_0$. No se deduce unicidad en intervalos arbitrarios que puedan alcanzar ceros de $h$.

Hemos probado hasta ahora que para cada $y_0\in]c,d[$ y cada $x_0\in\mathbb{R}$ el problema (1.8) tiene solución. Si además $h(y_0)\neq0$, el citado problema tiene solución única localmente.

### 2.2. Unicidad de soluciones en el caso en que $h(y_0)=0$

Ya sabemos que en el caso en que $h(y_0)=0$ para algún $y_0\in]c,d[$ se verifica que $y\equiv y_0$ es solución del problema de valores iniciales (1.8). Nuestro objetivo inmediato ahora es estudiar si esta solución es única.

Supongamos que $y_0\in]c,d[$ es tal que $h(y_0)=0$. La función $y:\mathbb{R}\to\mathbb{R}$ definida por $y(x)=y_0$, para $x\in\mathbb{R}$, es solución del problema (1.8). Supongamos que $g:]a,b[\to\mathbb{R}$, con $x_0\in]a,b[$, es otra solución de (1.8).

Supongamos que para algún $x_1\neq x_0$, $x_1\in]a,b[$, se verifica que $h(g(x_1))\neq0$. Elijamos, en el segmento de extremos $x_0$ y $x_1$, el punto $x_2$ más próximo a $x_1$ tal que $h(g(x_2))=0$. En concreto, si

$$
A=\{x\in]a,b[:h(g(x))=0\}\neq\emptyset,
$$

entonces $x_2=\max(A\cap[x_0,x_1])$ cuando $x_0<x_1$, y $x_2=\min(A\cap[x_1,x_0])$ cuando $x_1<x_0$. El máximo o el mínimo existen porque los conjuntos correspondientes son compactos y no vacíos, y la elección garantiza que $h(g(x))\neq0$ entre $x_1$ y $x_2$.

Escribamos $y_1=g(x_1)$ e $y_2=g(x_2)$. Para cada $x$ estrictamente comprendido entre $x_1$ y $x_2$, aplicando (1.10) con $(x_1,y_1)$ como dato inicial, se verifica que

$$
x-x_1=\int_{y_1}^{g(x)}\frac{du}{h(u)}.
$$

El arco recorrido por $g$ entre $x_1$ y $x_2$ es estrictamente monótono, ya que su derivada no se anula ni cambia de signo, y recorre el intervalo de extremos $y_1$ e $y_2$; en su interior, $h$ no se anula.

Supongamos, en primer lugar, que $h$ es de clase $\mathcal{C}^1$ en el intervalo cerrado de extremos $y_1$ e $y_2$. Por el teorema del valor medio, existe una constante $k>0$, independiente de $u$, tal que

$$
|h(u)|=|h(u)-h(y_2)|\leq k|u-y_2|.
$$

Como $h$ tiene signo constante en dicho intervalo, salvo en el extremo $y_2$, para $y$ entre $y_1$ e $y_2$ se obtiene

$$
\left|\int_{y_1}^{y}\frac{du}{h(u)}\right|
=\left|\int_{y_1}^{y}\frac{du}{|h(u)|}\right|
\geq\left|\int_{y_1}^{y}\frac{du}{k|u-y_2|}\right|
\xrightarrow[y\to y_2]{}+\infty.
$$

Así, al hacer que $x$ tienda a $x_2$ en la relación anterior, el primer miembro tiende al número finito $x_2-x_1$, mientras que el segundo diverge en valor absoluto. Esta contradicción prueba que no puede existir el punto $x_1$. En consecuencia, bajo la hipótesis de regularidad utilizada, $g'(x)=h(g(x))=0$ para cada $x\in]a,b[$ y, por tanto, $g$ es constante.

El argumento anterior no utiliza realmente que $h$ sea de clase $\mathcal{C}^1$, sino únicamente la divergencia de la integral al aproximarse al cero $y_2$ desde el lado correspondiente. Por tanto, la misma conclusión se obtiene si

$$
\left|\int_{y_1}^{y}\frac{du}{h(u)}\right|\xrightarrow[y\to y_2]{}+\infty.
$$

Para aplicar este criterio a la solución constante $y\equiv y_0$, supongamos que existe un entorno $V\subset]c,d[$ de $y_0$ en el que $h$ sólo se anula en $y_0$, y que la integral anterior diverge al aproximarse a $y_0$ tanto desde la izquierda como desde la derecha. Si otra solución $g$ tomase valores distintos de $y_0$ arbitrariamente cerca de $x_0$, podríamos elegir $x_1$ de modo que el arco entre $x_0$ y $x_1$ permaneciese en $V$. Entonces el punto $x_2$ anterior cumpliría necesariamente $g(x_2)=y_0$, es decir, $y_2=y_0$, y la divergencia de la integral produciría la misma contradicción. Por consiguiente, $g(x)=y_0$ en un entorno de $x_0$.

El mismo razonamiento es válido alrededor de cualquier $x$ tal que $g(x)=y_0$. Así, el conjunto $\{x\in]a,b[:g(x)=y_0\}$ es abierto y cerrado en el intervalo $]a,b[$ y no es vacío; por conexión, es todo el intervalo. Esto prueba que $g\equiv y_0$.

La divergencia por ambos lados se verifica, en particular, si $h$ cumple una condición de Lipschitz de la forma

$$
|h(u)-h(y_0)|\leq k|u-y_0|,
$$

para $u$ en un entorno de $y_0$ y alguna constante $k>0$, pues $h(y_0)=0$ y

$$
\left|\int_{y_1}^{y}\frac{du}{h(u)}\right|
\geq\left|\int_{y_1}^{y}\frac{du}{k|u-y_0|}\right|
\xrightarrow[y\to y_0]{}+\infty
$$

en cada uno de los dos lados. Se ha probado el siguiente resultado:

**Teorema 2.1.**

Sea $h:]c,d[\to\mathbb{R}$ una función continua. Para cada $y_0\in]c,d[$ y cada $x_0\in\mathbb{R}$ el problema de valores iniciales (1.8) tiene una solución $f:]a,b[\to\mathbb{R}$, donde $]a,b[$ es un intervalo tal que $x_0\in]a,b[$ y $f(]a,b[)\subset]c,d[$. Además se verifica que:

1. Si $h(y_0)\neq0$, hay unicidad local: cualesquiera dos soluciones del problema (1.8) coinciden en un entorno de $x_0$.

2. Si $y_0\in]c,d[$ es tal que $h(y_0)=0$, entonces la función constante definida por $y(x)=y_0$ es una solución de (1.8). Si existe un entorno $V\subset]c,d[$ de $y_0$ tal que el único punto de $V$ en el que se anula $h$ es el propio $y_0$, y existen $y_1^-,y_1^+\in V$, con $y_1^-<y_0<y_1^+$, tales que las integrales impropias verifican

   $$
   \left|\int_{y_1^-}^{y_0}\frac{du}{h(u)}\right|=+\infty,
   \qquad
   \left|\int_{y_1^+}^{y_0}\frac{du}{h(u)}\right|=+\infty,
   $$

   entonces dicha solución constante es la única solución del problema (1.8) en cualquier intervalo que contenga a $x_0$.

### 2.3. Problema geométrico

Supongamos que $h:]c,d[\to\mathbb{R}$ es una función continua. Sea $U$ la banda $U=\mathbb{R}\times]c,d[\subset\mathbb{R}^2$. Sobre $U$, de forma natural, podemos considerar el campo vectorial $X:U\to\mathbb{R}^2$ definido por $X(x,y)=(1,h(y))$. Este es un campo continuo, transverso al eje $OY$ e invariante por traslaciones paralelas al eje $OX$, es decir,

$$
X(x,y)=X(x+\tau,y)=(1,h(y)),
$$

La igualdad anterior es válida para cada $(x,y)\in U$ y cada $\tau\in\mathbb{R}$. Sea $(x_0,y_0)\in U$.

![](edo1-tema01/figura-1-2.png)

Figura 1.2: Campo vectorial asociado a la ecuación $y'=y(1-y)$. Las curvas que aparecen son curvas integrales del campo vectorial.

Nos planteamos el problema de encontrar una curva $\gamma$ de clase $\mathcal{C}^1$ en $U$ tal que $(x_0,y_0)\in\gamma$ y tal que para $(x,y)\in\gamma$ el vector $X(x,y)$ sea tangente a la curva $\gamma$ en el punto $(x,y)$, es decir, $X(x,y)\in T((x,y);\gamma)$.

Una curva $\gamma$ de clase $\mathcal{C}^1$ con las características anteriores se dirá que es una **curva integral** del campo $X$, que pasa por $(x_0,y_0)$.

Observemos que si la función $y:]a,b[\to\mathbb{R}$ resuelve el problema de valores iniciales (1.8), la curva $\gamma$ definida paramétricamente por la función $\phi:]a,b[\to U$, donde $\phi(t)=(t,y(t))$ para $t\in]a,b[$, resuelve el problema que acabamos de plantear, pues $\phi(x_0)=(x_0,y(x_0))=(x_0,y_0)$, $\phi'(t)$ es tangente a la curva $\gamma$ y

$$
\phi'(t)=(1,y'(t))=(1,h(y(t)))=X(t,y(t))=X(\phi(t)),
$$

para cada $t\in]a,b[$.

Recíprocamente, sea $\gamma$ una curva integral del campo $X$ que pasa por $(x_0,y_0)$. Supongamos que $(]\alpha,\beta[,\phi)$ es una representación paramétrica local de $\gamma$ tal que $(x_0,y_0)=\phi(t_0)$, para algún $t_0\in]\alpha,\beta[$. Para cada $t\in]\alpha,\beta[$, los vectores $(\phi_1'(t),\phi_2'(t))$ y $X(\phi_1(t),\phi_2(t))=(1,h(\phi_2(t)))$ deben ser proporcionales, es decir, debe existir una función $\lambda:]\alpha,\beta[\to\mathbb{R}$ tal que

$$
(\phi_1'(t),\phi_2'(t))=\lambda(t)(1,h(\phi_2(t))),
\tag{1.11}
$$

para $t\in]\alpha,\beta[$. De esta relación se sigue que

- Para cada $t\in]\alpha,\beta[$, $\lambda(t)\neq0$ pues $[D\phi(t)]$ debe tener rango $1$ para cada $t\in]\alpha,\beta[$.
- $\phi_1'(t)=\lambda(t)$, para $t\in]\alpha,\beta[$. Como $\lambda$ es continua y no se anula, tiene signo constante; esto implica que $\phi_1$ es una función estrictamente monótona y, por tanto, invertible.
- Para cada $t\in]\alpha,\beta[$ debe cumplirse

  $$
  \phi_2'(t)=\phi_1'(t)h(\phi_2(t)).
  \tag{1.12}
  $$

Sea $]a,b[=\phi_1(]\alpha,\beta[)$. Cada $x\in]a,b[$ puede escribirse de forma única como $x=\phi_1(t)$, con $t\in]\alpha,\beta[$. Sea $y:]a,b[\to\mathbb{R}$ la aplicación definida, para $x\in]a,b[$, por

$$
y(x)=\phi_2(\phi_1^{-1}(x)).
$$

Por la regla de la cadena y la regla de derivación de funciones inversas,

$$
y'(x)=\phi_2'(\phi_1^{-1}(x))\frac{1}{\phi_1'(\phi_1^{-1}(x))}=\frac{\phi_2'(t)}{\phi_1'(t)},
$$

donde $t=\phi_1^{-1}(x)$. Teniendo en cuenta la relación (1.12) concluimos inmediatamente que

$$
y'(x)=h(\phi_2(t))=h(\phi_2(\phi_1^{-1}(x)))=h(y(x)),
$$

para $x\in]a,b[$. Como además

$$
y(x_0)=y(\phi_1(t_0))=\phi_2(\phi_1^{-1}(\phi_1(t_0)))=\phi_2(t_0)=y_0,
$$

todo esto prueba que la función $y:]a,b[\to\mathbb{R}$ resuelve el problema de valores iniciales (1.8) y que la porción de $\gamma$ parametrizada por $\phi$ es la gráfica de $y$.

Hemos probado la equivalencia local entre el problema planteado en esta sección y el problema de valores iniciales (1.8). El Teorema 2.1 puede ser reformulado como:

**Teorema 2.2.**

Sea $h:]c,d[\to\mathbb{R}$ una función continua. Sea $U=\mathbb{R}\times]c,d[$ y $(x_0,y_0)\in U$. Sea $X:U\to\mathbb{R}^2$ el campo vectorial definido, para $(x,y)\in U$, por $X(x,y)=(1,h(y))$. Se verifica que existe al menos una curva $\gamma$ de clase $\mathcal{C}^1$ en $U$ tal que $(x_0,y_0)\in\gamma$ y tal que $X(x,y)\in T((x,y);\gamma)$ para cada $(x,y)\in\gamma$. Se verifica además que

1. Si $y_0\in]c,d[$ es tal que $h(y_0)\neq0$, la curva es única localmente y puede describirse en forma implícita por medio de (1.10) en un entorno de $(x_0,y_0)$.

2. Si $y_0\in]c,d[$ es tal que $h(y_0)=0$, entonces la recta $\gamma$ de ecuación $y=y_0$ es una curva integral del campo $X$ que pasa por $(x_0,y_0)$. Si se cumplen las hipótesis del apartado 2 del Teorema 2.1 —$y_0$ es el único cero de $h$ en un entorno $V$ y las integrales correspondientes divergen por ambos lados—, entonces toda curva integral que pase por $(x_0,y_0)$ coincide localmente con dicha recta. En particular, la recta es la única curva integral conexa y maximal del campo $X$ que pasa por $(x_0,y_0)$.

### 2.4. Ejemplos

Para ilustrar los problemas relacionados con la existencia, unicidad e intervalo de validez de las soluciones de nuestros problemas, vamos a considerar ecuaciones diferenciales del tipo

$$
y'=y^p,
$$

donde $p$ es un número real positivo. Estudiaremos este problema para diversos valores de $p$.

**1.- Caso $p=1$.**

La correspondiente ecuación diferencial es $y'=y$. El campo vectorial asociado es el campo $X:\mathbb{R}\times\mathbb{R}\to\mathbb{R}^2$ definido por $X(x,y)=(1,y)$. En este caso $h(y)=y$ sólo se anula para $y=0$. Sea $(x_0,y_0)\in\mathbb{R}\times\mathbb{R}$.

Supongamos en primer lugar que $y_0>0$. Una curva integral del campo $X$ que pasa por $(x_0,y_0)$, y escrita en la forma $x=g(y)$, está definida por

$$
x=x_0+\int_{y_0}^{y}\frac{du}{u}=x_0+\ln\left(\frac{y}{y_0}\right).
$$

Esta expresión es válida si $y>0$. Para el caso en que $y_0<0$ la expresión anterior es también válida pero para valores $y<0$, pues en ambos casos $y/y_0>0$. En ambos casos el teorema de la función implícita es aplicable y, despejando $y$, podemos afirmar que la función $y:\mathbb{R}\to\mathbb{R}$ definida por

$$
y(x)=y_0\exp(x-x_0)
$$

es la única solución de la ecuación $y'=y$ tal que $y(x_0)=y_0$.

Si $y_0=0$, una solución de la ecuación diferencial es la función constante $y(x)=0$. Esta solución es del tipo anterior. Nótese que

$$
\int_{y_1}^{0}\frac{du}{u}
$$

es divergente, para cada $y_1\neq0$, y por tanto la solución idénticamente nula es la única solución de la ecuación $y'=y$ que satisface $y(x_0)=0$.

**2.- Caso $p=2$.**

La ecuación diferencial es en este caso $y'=y^2$. El campo vectorial asociado $X:\mathbb{R}\times\mathbb{R}\to\mathbb{R}^2$ está definido por $X(x,y)=(1,y^2)$. La función $h$ definida por $h(y)=y^2$ sólo se anula para $y=0$. Sea $(x_0,y_0)\in\mathbb{R}\times\mathbb{R}$.

Si $y_0\neq0$, una curva integral de $X$ que pasa por $(x_0,y_0)$ y se escribe en la forma $x=g(y)$, con $g:]0,+\infty[\to\mathbb{R}$ si $y_0>0$ y con $g:]-\infty,0[\to\mathbb{R}$ si $y_0<0$, se obtiene como

$$
x=g(y)=x_0+\int_{y_0}^{y}\frac{du}{u^2}=x_0-\frac{1}{y}+\frac{1}{y_0}.
$$

![](edo1-tema01/figura-1-3.png)

Figura 1.3: En la figura se muestran dos soluciones de la ecuación $y'=y^p$ con $p=\frac{2}{3}$ que cumplen las mismas condiciones iniciales $y(0)=0$.

La imagen de la aplicación $g$ es el intervalo $]-\infty,x_0+\frac{1}{y_0}[$ si $y_0>0$ y el intervalo $]x_0+\frac{1}{y_0},+\infty[$ si $y_0<0$. Las correspondientes funciones inversas están dadas por

$$
y:]-\infty,x_0+\frac{1}{y_0}[\to]0,+\infty[,\qquad y(x)=\frac{1}{(x_0+\frac{1}{y_0})-x},\qquad(y_0>0),
$$

$$
y:]x_0+\frac{1}{y_0},+\infty[\to]-\infty,0[,\qquad y(x)=\frac{1}{(x_0+\frac{1}{y_0})-x},\qquad(y_0<0).
$$

Estas son las soluciones de la ecuación $y'=y^2$ tales que $y(x_0)=y_0$, en los casos respectivos en que $y_0>0$ e $y_0<0$. En cada caso, el dominio indicado es el intervalo maximal que contiene a $x_0$ y sobre el cual la solución no alcanza la singularidad.

En el caso $y_0=0$ la única solución de dicha ecuación está dada por la función $y(x)=0$, para $x\in\mathbb{R}$: obsérvese que

$$
\int_{y_1}^{0}\frac{du}{u^2}
$$

es divergente para cada $y_1\neq0$.

**3.- Caso $p=\frac{2}{3}$.**

En este caso la ecuación diferencial es $y'=y^{2/3}$ y el correspondiente campo vectorial $X:\mathbb{R}\times\mathbb{R}\to\mathbb{R}^2$ está dado por $X(x,y)=(1,y^{2/3})$. Aquí $y^{1/3}$ denota la raíz cúbica real, de modo que $y^{2/3}=(y^{1/3})^2\geq0$ para todo $y\in\mathbb{R}$. La función $h$ definida por $h(y)=y^{2/3}$ se anula únicamente en $y=0$. Sea $(x_0,y_0)\in\mathbb{R}\times\mathbb{R}$.

A diferencia de los dos ejemplos anteriores, este campo $X$ no es derivable en la recta $y=0$, aunque sí es continuo. Si $y_0\neq0$, una curva integral definida por la ecuación $x=g(y)$, con $g:]0,\infty[\to\mathbb{R}$ si $y_0>0$ y con $g:]-\infty,0[\to\mathbb{R}$ si $y_0<0$, está dada por

$$
x=g(y)=x_0+\int_{y_0}^{y}\frac{du}{u^{2/3}}=x_0-3y_0^{1/3}+3y^{1/3},
$$

en ambos casos.

Obsérvese que la integral impropia

$$
\int_{y_0}^{0}\frac{du}{u^{2/3}}
$$

es convergente y que la expresión $g(y)=x_0-3y_0^{1/3}+3y^{1/3}$ está definida en todo $\mathbb{R}$ y además aplica biyectivamente $\mathbb{R}$ en $\mathbb{R}$. Su correspondiente función inversa $y$ está definida en todo $\mathbb{R}$ por

$$
y(x)=\left(y_0^{1/3}+\frac{x-x_0}{3}\right)^3.
$$

Esta función es derivable en todo $\mathbb{R}$, satisface $y'=y^{2/3}$, se anula en $x_1=x_0-3y_0^{1/3}$ y además $y'(x_1)=0$. La fórmula anterior define una solución en todo $\mathbb{R}$; la unicidad está garantizada mientras la solución permanezca fuera de $y=0$, pero pueden existir otras prolongaciones después de alcanzar esa recta en tiempo finito.

Para $y_0=0$ la función definida por $y(x)=0$, para cada $x\in\mathbb{R}$, es evidentemente una solución de la ecuación. Sin embargo, por cada punto de la forma $(a,0)$ pasa también la solución obtenida de la fórmula anterior con $x_1=a$, es decir,

$$
y(x)=\left(\frac{x-a}{3}\right)^3,
$$

además de la solución nula. Pruébese que en realidad por un punto de la forma $(x_0,0)$ pasan infinitas soluciones (véase la figura anterior).

Por tanto, la unicidad local de las soluciones de la ecuación $y'=y^{2/3}$ se rompe cuando el dato inicial está en la recta $y=0$. Obsérvese que en este caso, para cada $y_1\neq0$,

$$
\int_{y_1}^{0}\frac{du}{u^{2/3}}
$$

es convergente.

## 3. Ecuaciones diferenciales y campos vectoriales

En esta sección pretendemos generalizar los problemas planteados en las dos secciones anteriores, considerando ecuaciones diferenciales más generales.

Sean $U \subset \mathbb{R}^2$ un conjunto abierto, $(x_0, y_0) \in U$ y

$$
\begin{aligned}
g : \quad U &\to \mathbb{R},\\
(x, y) &\mapsto g(x, y),
\end{aligned}
$$

una función continua. Para la pareja $(U, g)$ vamos a considerar dos tipos de problemas bien diferenciados.

1. Encontrar una función $y : ]a, b[ \to \mathbb{R}$ de clase $C^1$, donde $x_0 \in ]a, b[$, tal que
   1. $(x, y(x)) \in U$ para cada $x \in ]a, b[$.
   2. $y(x_0) = y_0$.
   3. $y'(x) = g(x, y(x))$, para cada $x \in ]a, b[$.

   Este problema se denomina **problema de valores iniciales** y de forma abreviada suele representarse en la forma

   $$
   \begin{cases}
   y' = g(x, y),\\
   y(x_0) = y_0.
   \end{cases}
   \tag{1.13}
   $$

2. Dado el campo vectorial $X : U \to \mathbb{R}^2$ definido, para $(x, y) \in U$, por $X(x, y) = (1, g(x, y))$, determinar una curva $\gamma$, de clase $C^1$, en $U$ tal que
   1. $(x_0, y_0) \in \gamma$
   2. Para cada $(x, y) \in \gamma$,

   $$
   X(x, y) = (1, g(x, y)) \in T((x, y); \gamma).
   \tag{1.14}
   $$

   Una curva $\gamma$ con estas características se denomina **curva integral** del campo $X$.

El lector, después de haber consultado las dos primeras secciones del presente capítulo, podrá sospechar que los dos problemas planteados son equivalentes, en el sentido de que si uno de los problemas tiene solución también el otro la tiene, y existe un procedimiento para determinar las soluciones del problema restante a partir de las soluciones del primer problema. Veamos la equivalencia de estos dos problemas.

**1. $\Rightarrow$ 2.-** Supongamos que $y : I = ]a, b[ \to \mathbb{R}$ es solución del problema (1.13). Sea $\phi : I \to U$ la aplicación definida, para $t \in I$, por

$$
\phi(t) = (t, y(t)).
$$

Claramente se verifica que

$$
\phi'(t) = (1, y'(t)) \neq (0, 0),
$$

para cada $t \in I$. Consideremos la pareja $(I, \phi)$ y sea $\gamma$ la curva cuya representación paramétrica global es $(I, \phi)$.

Vamos a probar que $\gamma$ es una curva solución del problema 2. Es decir, $\gamma$ es una curva integral del campo $X(x, y) = (1, g(x, y))$. Claramente $\phi(x_0) = (x_0, y_0)$. Cada $(x, y) \in \gamma$ puede escribirse como $(x, y) = \phi(x)$. Además $\phi'(x) = (1, y'(x)) = (1, g(x, y(x))) \in T((x, y); \gamma)$. Esto prueba que $\gamma$ es una curva integral del campo $X$.

**2. $\Rightarrow$ 1.-** Sea $\gamma$ una curva integral del campo $X(x, y) = (1, g(x, y))$ que pasa por $(x_0, y_0)$. Sea $(]\alpha, \beta[, \phi)$ una representación paramétrica local de $\gamma$, con $\phi(t_0) = (x_0, y_0)$ para algún $t_0 \in ]\alpha, \beta[$. Por hipótesis,

$$
X(\phi(t)) = X(\phi_1(t), \phi_2(t)) = (1, g(\phi_1(t), \phi_2(t))) \in T(\phi(t); \gamma).
$$

Por tanto, puede escribirse

$$
(\phi_1'(t), \phi_2'(t)) = \lambda(t)(1, g(\phi_1(t), \phi_2(t))),
$$

para alguna función $\lambda : ]\alpha, \beta[ \to \mathbb{R}$. La relación anterior implica que

$$
\begin{aligned}
\phi_1'(t) &= \lambda(t),\\
\phi_2'(t) &= \lambda(t)g(\phi_1(t), \phi_2(t)) = \phi_1'(t)g(\phi_1(t), \phi_2(t)),
\end{aligned}
$$

para cada $t \in ]\alpha, \beta[$.

Esto implica que $\phi_2'(t) - g(\phi_1(t), \phi_2(t))\phi_1'(t) = 0$, para cada $t \in ]\alpha, \beta[$ y que $\phi_1'(t) \neq 0$ para $t \in ]\alpha, \beta[$, pues en caso contrario también lo sería $\phi_2'(t)$ y sería $D\phi(t) = 0$, lo que no puede ocurrir para una representación paramétrica. Por consiguiente, $\phi_1'(t) \neq 0$ para cada $t \in ]\alpha, \beta[$ y $\phi_1$ es estrictamente monótona e invertible. Sea $]a, b[ = \phi_1(]\alpha, \beta[)$. Sea $y : ]a, b[ \to \mathbb{R}$ la aplicación definida, para cada $x \in ]a, b[$, por

$$
y(x) = \phi_2(\phi_1^{-1}(x)).
$$

Es inmediato comprobar, por las reglas de derivación de funciones compuestas e inversas, que, escribiendo $t = \phi_1^{-1}(x)$,

$$
\begin{aligned}
y'(x)
&= \phi_2'(\phi_1^{-1}(x))\frac{1}{\phi_1'(\phi_1^{-1}(x))}\\
&= \phi_2'(t)\frac{1}{\phi_1'(t)}
= g(\phi_1(t), \phi_2(t))
= g(x, \phi_2(\phi_1^{-1}(x)))
= g(x, y(x)).
\end{aligned}
$$

Además, $y(x_0) = y(\phi_1(t_0)) = \phi_2(t_0) = y_0$. Esto prueba que $y : ]a, b[ \to \mathbb{R}$ resuelve el problema de valores iniciales (1.13).

Se ha probado, por tanto, el siguiente teorema:

**Teorema 3.1.**

Sean $U \subset \mathbb{R}^2$ un conjunto abierto, $(x_0, y_0) \in U$ y $g : U \to \mathbb{R}$ una función continua. Son equivalentes los problemas de:

1. Encontrar una solución del problema de valores iniciales (1.13).
2. Encontrar una curva integral del campo $X : U \to \mathbb{R}^2$ definido, para $(x, y) \in U$, por $X(x, y) = (1, g(x, y))$ que pase por $(x_0, y_0)$.

![](edo1-tema01/figura-1-4.png)

Figura 1.4: Campo vectorial asociado a la ecuación $y' = -\frac{x}{y}$. Obsérvese que el campo no está definido cuando $y = 0$. Las curvas que aparecen son curvas integrales del campo vectorial: en este caso son semicircunferencias.

Debe observarse que:

1. Las soluciones del problema de valores iniciales (1.13) definen una curva $\gamma$ en $U$. Esta curva siempre puede escribirse en forma explícita $y = f(x)$.
2. El campo vectorial $X$ que se ha considerado siempre tiene la primera componente igual a $1 \neq 0$. Por consiguiente el vector $X(x, y) = (1, g(x, y))$ nunca es vertical. Esto impide que las curvas integrales del campo tengan puntos con tangente vertical.

A continuación vamos a generalizar, de manera trivial, el concepto de curva integral para campos vectoriales arbitrarios.

Sea $U \subset \mathbb{R}^2$ un conjunto abierto y sea $(x_0, y_0) \in U$. Sean $P : U \to \mathbb{R}$ y $Q : U \to \mathbb{R}$ dos funciones continuas tales que $(P(x, y), Q(x, y)) \neq (0, 0)$ para cada $(x, y) \in U$.

Podemos considerar las dos ecuaciones diferenciales siguientes, allí donde no se anule el denominador correspondiente:

$$
y' = \frac{P(x, y)}{Q(x, y)}
\tag{1.15}
$$

o la ecuación

$$
x' = \frac{Q(x, y)}{P(x, y)}.
\tag{1.16}
$$

En la ecuación (1.15) (resp. (1.16)) la variable independiente es $x$ (resp. $y$) y la variable dependiente es $y = y(x)$ (resp. $x = x(y)$).

La equivalencia, salvo casos singulares, entre las ecuaciones (1.15) y (1.16) puede verse de la siguiente forma. Supongamos que $y = f(x)$ es una solución de (1.15), donde $f : ]a, b[ \to \mathbb{R}$ es una función de clase $C^1$. Si $x_0 \in ]a, b[$ es tal que $f'(x_0) \neq 0$ entonces el teorema de la función inversa garantiza que, localmente, puede despejarse $x$ como función de $y$ de la ecuación $y = f(x)$. Más precisamente, existe un intervalo $]c, d[$ con $y_0 = f(x_0) \in ]c, d[$ y una función $g : ]c, d[ \to ]a, b[$ de clase $C^1$ tales que $f(g(y)) = y$ para $y \in ]c, d[$, verificándose además que

$$
g'(y) = \frac{1}{f'(g(y))}, \qquad (y \in ]c, d[).
\tag{1.17}
$$

Por consiguiente, por ser $f$ solución de (1.15) y llamando $x = g(y)$ tenemos

$$
g'(y) = \frac{1}{f'(g(y))}
= \frac{1}{\dfrac{P(g(y), y)}{Q(g(y), y)}}
= \frac{Q(g(y), y)}{P(g(y), y)}
= \frac{Q(x, y)}{P(x, y)}.
\tag{1.18}
$$

Esto prueba que $x = g(y)$ es solución de (1.16). De forma similar, se prueba que si $x = g(y)$ es una solución de (1.16), definida en $]c, d[ \subset \mathbb{R}$, tal que $g'(y_0) \neq 0$ entonces, $g$ tiene una inversa local $f$ definida en algún entorno de $x_0 = g(y_0)$, que es solución de (1.15).

Multiplicando las ecuaciones (1.15) y (1.16), respectivamente, por $Q(x, y)$ y por $P(x, y)$ obtenemos las ecuaciones

$$
P(x, y) - Q(x, y)y' = 0
\tag{1.19}
$$

y

$$
P(x, y)x' - Q(x, y) = 0.
\tag{1.20}
$$

Podemos asociar a las ecuaciones (1.19) y (1.20) el campo vectorial

$$
X(x, y) = (Q(x, y), P(x, y)).
\tag{1.21}
$$

**Definición 3.2.** Sea $U \subset \mathbb{R}^2$ un conjunto abierto y sea $(x_0, y_0) \in U$. Sean $P : U \to \mathbb{R}$ y $Q : U \to \mathbb{R}$ dos funciones continuas tales que $(P(x, y), Q(x, y)) \neq (0, 0)$ para cada $(x, y) \in U$.

Diremos que una curva $\gamma$ de clase $C^1$ en $U$ es una curva integral del campo vectorial

$$
X(x, y) = (Q(x, y), P(x, y))
$$

que pasa por $(x_0, y_0)$ si $\gamma$ admite una representación paramétrica local $(]a, b[, \phi)$ tal que $\phi(t_0) = (x_0, y_0)$ para algún $t_0 \in ]a, b[$ y para cada $(x, y) \in \gamma$ se cumple $X(x, y) \in T((x, y); \gamma)$.

Teniendo en cuenta que la primera igualdad siguiente es válida cuando $Q(x, y) \neq 0$ y la segunda cuando $P(x, y) \neq 0$,

$$
X(x, y) = Q(x, y)\left(1, \frac{P(x, y)}{Q(x, y)}\right)
= P(x, y)\left(\frac{Q(x, y)}{P(x, y)}, 1\right),
\tag{1.22}
$$

Utilizando el Teorema 3.1 vemos inmediatamente que si $f : ]a, b[ \to \mathbb{R}$ (resp. $g : ]c, d[ \to \mathbb{R}$) es una solución de (1.19) (resp. (1.20)) tal que $f(x_0) = y_0$ (resp. $g(y_0) = x_0$), entonces la curva $\gamma$ definida por la representación paramétrica $\phi = (\phi_1, \phi_2) : x \in ]a, b[ \mapsto (\phi_1(x), \phi_2(x)) = (x, f(x))$ (resp. $\phi = (\phi_1, \phi_2) : y \in ]c, d[ \mapsto (\phi_1(y), \phi_2(y)) = (g(y), y)$) es una curva integral del campo $X$ que pasa por $(x_0, y_0)$.

![](edo1-tema01/figura-1-5.png)

Figura 1.5: Campo vectorial asociado a las ecuaciones $x + yy' = 0$ y $xx' + y = 0$. Las curvas integrales de este campo son circunferencias de centro el origen de coordenadas.

Recíprocamente, supongamos que $U \subset \mathbb{R}^2$ es un conjunto abierto, que $(x_0, y_0) \in U$ y que $\gamma$ es una curva integral del campo $X(x, y) = (Q(x, y), P(x, y))$ definido en $U$ tal que $(x_0, y_0) \in \gamma$. Sea $(]\alpha, \beta[, \phi)$ una representación paramétrica local de $\gamma$, siendo $\phi(t_0) = (x_0, y_0)$. Existe una función $\lambda : ]\alpha, \beta[ \to \mathbb{R}$ tal que, para cada $t \in ]\alpha, \beta[$, $\phi'(t) = \lambda(t)X(\phi(t))$. Esta relación implica que $\lambda(t) \neq 0$ para cada $t \in ]\alpha, \beta[$, pues en caso contrario $\phi'(t)$ sería el vector nulo. Por tanto

$$
\begin{aligned}
\phi_1'(t) &= \lambda(t)Q(\phi_1(t), \phi_2(t)),\\
\phi_2'(t) &= \lambda(t)P(\phi_1(t), \phi_2(t)),
\end{aligned}
$$

para cada $t \in ]\alpha, \beta[$. Si multiplicamos ambos miembros de la primera ecuación por $P(\phi_1(t), \phi_2(t))$, multiplicamos los de la segunda por $-Q(\phi_1(t), \phi_2(t))$ y sumamos miembro a miembro concluimos inmediatamente que

$$
P(\phi_1(t), \phi_2(t))\phi_1'(t) - Q(\phi_1(t), \phi_2(t))\phi_2'(t) = 0.
\tag{1.23}
$$

Como $\phi$ es una representación paramétrica de $\gamma$, se tiene que o bien $\phi_1'(t_0) \neq 0$ o bien $\phi_2'(t_0) \neq 0$.

- Si $\phi_1'(t_0) \neq 0$ entonces existe un entorno $]\alpha', \beta'[$ de $t_0$ tal que $\phi_1'(t) \neq 0$ para $t \in ]\alpha', \beta'[$. La función $\phi_1$, restringida a $]\alpha', \beta'[$ tiene una inversa $\phi_1^{-1} : ]a, b[ \to ]\alpha', \beta'[$, donde $]a, b[ = \phi_1(]\alpha', \beta'[)$. Sea $f : ]a, b[ \to \mathbb{R}$ la función definida por

  $$
  f(x) = \phi_2(\phi_1^{-1}(x))
  \tag{1.24}
  $$

  Se verifica que

  $$
  f'(x) = \phi_2'(\phi_1^{-1}(x))\frac{1}{\phi_1'(\phi_1^{-1}(x))}
  = \frac{\phi_2'(t)}{\phi_1'(t)}, \qquad (\phi_1(t) = x).
  \tag{1.25}
  $$

  La ecuación (1.23) puede ser escrita como

  $$
  0 = \phi_1'(t)\left[P(\phi_1(t), \phi_2(t)) - Q(\phi_1(t), \phi_2(t))\frac{\phi_2'(t)}{\phi_1'(t)}\right]
  = \phi_1'(t)\left[P(x, f(x)) - Q(x, f(x))f'(x)\right]
  \tag{1.26}
  $$

  Como $\phi_1'(t) \neq 0$ para cada $t \in ]\alpha', \beta'[$, la relación anterior prueba que $f : ]a, b[ \to \mathbb{R}$ resuelve la ecuación (1.19).

- Si $\phi_2'(t_0) \neq 0$ entonces existe un entorno $]\alpha'', \beta''[$ de $t_0$ tal que $\phi_2'(t) \neq 0$ para $t \in ]\alpha'', \beta''[$. La función $\phi_2$, restringida a $]\alpha'', \beta''[$ tiene una inversa $\phi_2^{-1} : ]c, d[ \to ]\alpha'', \beta''[$, donde $]c, d[ = \phi_2(]\alpha'', \beta''[)$. Sea $g : ]c, d[ \to \mathbb{R}$ la función definida por

  $$
  g(y) = \phi_1(\phi_2^{-1}(y))
  \tag{1.27}
  $$

  Se verifica que

  $$
  g'(y) = \phi_1'(\phi_2^{-1}(y))\frac{1}{\phi_2'(\phi_2^{-1}(y))}
  = \frac{\phi_1'(t)}{\phi_2'(t)}, \qquad (\phi_2(t) = y).
  \tag{1.28}
  $$

  La ecuación (1.23) puede ser escrita como

  $$
  0 = \phi_2'(t)\left[P(\phi_1(t), \phi_2(t))\frac{\phi_1'(t)}{\phi_2'(t)} - Q(\phi_1(t), \phi_2(t))\right]
  = \phi_2'(t)\left[P(g(y), y)g'(y) - Q(g(y), y)\right]
  \tag{1.29}
  $$

  Como $\phi_2'(t) \neq 0$ para cada $t \in ]\alpha'', \beta''[$, la relación anterior prueba que $g : ]c, d[ \to \mathbb{R}$ resuelve la ecuación (1.20).

Se ha probado el siguiente resultado:

**Teorema 3.3.** Sean $U \subset \mathbb{R}^2$ un conjunto abierto y $(x_0, y_0) \in U$. Supongamos que $P : U \to \mathbb{R}$ y $Q : U \to \mathbb{R}$ son dos funciones continuas tales que $(P, Q)(x, y) \neq (0, 0)$ para cada $(x, y) \in U$.

1. Las curvas definidas por las soluciones de las ecuaciones (1.19) y (1.20) son curvas integrales del campo $X$.
2. Sea $\gamma$ una curva de clase $C^1$ en $U$ tal que $(x_0, y_0) \in \gamma$ y se verifica que $\gamma$ es una curva integral del campo $X = (Q, P)$. Entonces $\gamma$ coincide localmente con la gráfica de una solución de la ecuación (1.19) si $Q(x_0, y_0) \neq 0$, o de la ecuación (1.20) si $P(x_0, y_0) \neq 0$.

Debemos tener presente que la ecuación $y' = \dfrac{P(x, y)}{Q(x, y)}$ es idéntica a la ecuación

$$
y' = \frac{\mu(x, y)P(x, y)}{\mu(x, y)Q(x, y)},
$$

donde $\mu(x, y)$ es una función arbitraria que no se anula en ningún punto. Será preciso probar que las curvas integrales de los campos $X = (Q, P)$ y $X_1 = (\mu Q, \mu P)$ son las mismas.

**Ejemplo 3.1.**

Sea $U = \mathbb{R}^2 \setminus \{(0, 0)\}$ y sea $(x_0, y_0) \in U$. Sean $P$ y $Q$ las funciones definidas, para $(x, y) \in U$, por $P(x, y) = x$ y $Q(x, y) = -y$. Consideremos el campo vectorial $X$ en $U$ definido por $X(x, y) = (Q, P)(x, y) = (-y, x)$.

Denotemos $r = \sqrt{x_0^2 + y_0^2}$ y sea $\gamma$ la circunferencia de centro $(0, 0)$ y radio $r$. Claramente $(x_0, y_0) \in \gamma$. Sean $(x_1, y_1) \in \gamma$, $t_1 = \arg(x_1 + iy_1)$ e $I = ]t_1 - \pi, t_1 + \pi[$. Consideremos la aplicación $\phi : I \to \mathbb{R}^2$ definida por $\phi(t) = (r\cos t, r\operatorname{sen} t)$. Claramente se verifica que $\phi'(t) = (-r\operatorname{sen} t, r\cos t) \neq (0, 0)$, pues las funciones seno y coseno no se anulan simultáneamente. Por tanto $(I, \phi)$ es una representación paramétrica local de $\gamma$, la circunferencia de centro $(0, 0)$ y radio $r$.

Claramente se cumple que

$$
\phi'(t) = (-r\operatorname{sen} t, r\cos t) = (-\phi_2(t), \phi_1(t)) = X(\phi_1(t), \phi_2(t)).
$$

Esto prueba que la circunferencia $\gamma$ es una curva integral de $X$.

En este ejemplo el campo vectorial no es de la forma $X = (1, g(x, y))$, pero en el abierto $\{(x, y) \in U : y \neq 0\}$ se escribe:

$$
X(x, y) = (-y, x) = (-y)\left(1, -\frac{x}{y}\right) = \mu(x, y)X_1(x, y)
$$

donde $\mu(x, y) = -y$ y $X_1(x, y) = (1, -\frac{x}{y})$ sí es de la forma $X_1(x, y) = (1, g(x, y))$.

$\bullet$

**Teorema 3.4.**

Sean $U \subset \mathbb{R}^2$ un conjunto abierto y $(x_0, y_0) \in U$. Sean $P : U \to \mathbb{R}$ y $Q : U \to \mathbb{R}$ dos funciones continuas tales que $(P, Q)(x, y) \neq (0, 0)$ para cada $(x, y) \in U$. Sea $\mu \in C(U)$ tal que $\mu(x, y) \neq 0$ para cada $(x, y) \in U$.

Se verifica que las curvas integrales de los campos $X = (Q, P)$ y $\mu X = (\mu Q, \mu P)$ son las mismas.

**Demostración.**

Sea $\gamma$ una curva integral de $X$ y sea $(]\alpha, \beta[, \phi)$ una representación paramétrica de $\gamma$. Existe una función $\lambda : ]\alpha, \beta[ \to \mathbb{R}$ tal que, para cada $t \in ]\alpha, \beta[$, $\phi'(t) = \lambda(t)X(\phi(t)) = \lambda(t)(Q(\phi(t)), P(\phi(t)))$. Por tanto,

$$
\phi'(t) = \frac{\lambda(t)}{\mu(\phi(t))}(\mu(\phi(t))Q(\phi(t)), \mu(\phi(t))P(\phi(t)))
= \frac{\lambda(t)}{\mu(\phi(t))}(\mu X)(\phi(t)).
$$

Esto prueba que $\gamma$ es una curva integral de $\mu X$.

Recíprocamente, si $\gamma$ es una curva integral de $\mu X$ entonces existe una función $\lambda_1 : ]\alpha, \beta[ \to \mathbb{R}$ tal que, para cada $t \in ]\alpha, \beta[$, $\phi'(t) = \lambda_1(t)(\mu X)(\phi(t)) = \lambda_1(t)(\mu(\phi(t))Q(\phi(t)), \mu(\phi(t))P(\phi(t)))$. Por tanto,

$$
\phi'(t) = \lambda_1(t)\mu(\phi(t))(Q(\phi(t)), P(\phi(t))) = \lambda(t)X(\phi(t)),
$$

donde $\lambda(t) = \lambda_1(t)\mu(\phi(t))$. Esto prueba que $\gamma$ es una curva integral de $X$.

$\blacksquare$

### 3.1. Factores integrantes

Recordemos que si $F$ es de clase $C^1$ y una función $y : ]a, b[ \to \mathbb{R}$ de clase $C^1$ está definida implícitamente por una ecuación de la forma $F(x, y) - C = 0$, donde $C$ es una constante, entonces se cumple $F(x, y(x)) - C = 0$ para cada $x \in ]a, b[$ y además

$$
F_x(x, y(x)) + F_y(x, y(x))y'(x) = 0, \qquad (x \in ]a, b[)
$$

Es decir, $y$ es solución de la ecuación diferencial

$$
F_x(x, y) + F_y(x, y)y' = 0.
\tag{1.30}
$$

Las ecuaciones de la forma (1.30), para alguna función $F$, se resuelven inmediatamente: cuando $F_y \neq 0$, sus soluciones $y = y(x)$ quedan definidas localmente de forma implícita por ecuaciones de la forma $F(x, y) = C$.

Análogamente si una función $x : ]c, d[ \to \mathbb{R}$ de clase $C^1$ está definida implícitamente por una ecuación de la forma $F(x, y) - C = 0$, donde $C$ es una constante, entonces se cumple $F(x(y), y) - C = 0$ para cada $y \in ]c, d[$ y además

$$
F_x(x(y), y)x'(y) + F_y(x(y), y) = 0, \qquad (y \in ]c, d[)
$$

Es decir, $x = x(y)$ es solución de la ecuación diferencial

$$
F_x(x, y)x' + F_y(x, y) = 0.
\tag{1.31}
$$

Las ecuaciones de la forma (1.31), para alguna función $F$, se resuelven inmediatamente: cuando $F_x \neq 0$, sus soluciones $x = x(y)$ quedan definidas localmente de forma implícita por ecuaciones de la forma $F(x, y) = C$.

En general, una ecuación de la forma (1.19) (resp. (1.20)) no es de la forma (1.30) (resp. (1.31)), para alguna función $F(x, y)$. Sin embargo tiene sentido plantear la cuestión de saber si existe alguna función no nula $\mu(x, y)$ tal que la ecuación $\mu(x, y)P(x, y) - \mu(x, y)Q(x, y)y' = 0$ (resp. $\mu(x, y)P(x, y)x' - \mu(x, y)Q(x, y) = 0$) sí sea de la forma (1.30) (resp. (1.31)) y, de esta forma, sus soluciones se encuentran inmediatamente de forma implícita. Una función $\mu(x, y)$ de estas características se denomina **factor integrante** de la ecuación (1.19) (resp. (1.20)).

A continuación estudiaremos los factores integrantes de las ecuaciones del tipo $P - Qy' = 0$. Los factores integrantes de las ecuaciones del tipo $Px' - Q = 0$ se estudian de forma similar. En lo que sigue supondremos que $P, Q \in C^1(U)$ y que el factor integrante buscado también es de clase $C^1$.

Supongamos que $\mu(x, y)$ es un factor integrante de la ecuación $P - Qy' = 0$. Esto significa que la ecuación

$$
\mu(x, y)P(x, y) - \mu(x, y)Q(x, y)y' = 0
\tag{1.32}
$$

es de la forma

$$
F_x(x, y) + F_y(x, y)y' = 0,
\tag{1.33}
$$

para alguna función $F : U \subset \mathbb{R}^2 \to \mathbb{R}$ de clase $C^2(U)$. Esto significa que

$$
\mu(x, y)P(x, y) = F_x(x, y), \qquad -\mu(x, y)Q(x, y) = F_y(x, y), \qquad ((x, y) \in U)
\tag{1.34}
$$

Por el teorema de Schwarz se cumple $F_{xy}(x, y) = F_{yx}(x, y)$, para $(x, y) \in U$. Por tanto,

$$
-\frac{\partial(\mu Q)}{\partial x} = \frac{\partial(\mu P)}{\partial y}.
\tag{1.35}
$$

Equivalentemente,

$$
P\mu_y + Q\mu_x + (P_y + Q_x)\mu = 0.
\tag{1.36}
$$

Recíprocamente, si la función $\mu$ satisface la condición anterior y además $\mu(x, y) \neq 0$ para $(x, y) \in U$, entonces la forma diferencial correspondiente es cerrada y, por tanto, localmente exacta. Así, $\mu$ es un factor integrante local para la ecuación $P - Qy' = 0$; si el dominio es simplemente conexo, la función potencial $F$ puede definirse globalmente.

En principio, el problema de determinar una función $\mu$ que satisfaga la relación (1.36) puede ser mucho más complicado que el tratar de resolver esta última ecuación o encontrar una curva integral del campo $X = (Q, P)$. No obstante, existen casos particulares en los que sí es posible determinar $\mu$ de forma simple.

### 3.2. Factor integrante dependiente sólo de la variable $x$

Si la ecuación $P - Qy' = 0$ admitiese un factor integrante $\mu : U \to \mathbb{R}$ dependiente solo de $x$, es decir de la forma $\mu(x, y) = c(x)$, entonces, según (1.36), debería cumplirse $Q\mu_x + (P_y + Q_x)\mu = 0$. Es decir $Qc'(x) + (P_y + Q_x)c(x) = 0$. Por tanto debe verificarse

$$
\frac{c'(x)}{c(x)} = \frac{P_y + Q_x}{-Q}.
$$

De esta igualdad se deduce que una condición suficiente para que la ecuación (1.19) admita un factor integrante dependiente solo de la variable $x$ es que el cociente $g = \dfrac{P_y + Q_x}{-Q}$ dependa exclusivamente de la variable $x$. Si esto ocurre la función $c$ se determina por medio de la integración de la ecuación anterior. Dado que una primitiva de $\dfrac{c'(x)}{c(x)}$ es $\ln|c(x)|$, si $G$ es una primitiva de $g$, debe cumplirse $\ln|c| = G + \alpha$, donde $\alpha$ es una constante arbitraria. Exponenciando y absorbiendo el signo en una constante no nula $a$, un factor integrante está dado por

$$
c(x) = ae^{G(x)},
$$

para $x$ variando en un dominio donde tengan sentido las operaciones anteriores.

**Ejemplo 3.2.**

Consideremos, por ejemplo, la ecuación $y' = -\dfrac{x^3 + xy^3}{3y^2}$. Esta ecuación diferencial tiene sentido en todo el plano salvo en la recta $y = 0$. La ecuación asociada del tipo (1.19) es $(x^3 + xy^3) + 3y^2y' = 0$, que sí tiene sentido en la recta $y = 0$ y por tanto puede considerarse definida en todo el plano. En la notación $P - Qy' = 0$, se tiene $P(x, y) = x^3 + xy^3$ y $Q(x, y) = -3y^2$. Por consiguiente,

$$
g = \frac{P_y + Q_x}{-Q}(x, y) = \frac{3xy^2 - 0}{3y^2} = x.
$$

Como $g$ depende sólo de la variable $x$, la ecuación tiene un factor integrante dependiente de $x$. Como una primitiva de $g$ es la función $G(x) = \dfrac{x^2}{2}$, un factor integrante está dado por

$$
c(x) = e^{x^2/2}.
$$

Obsérvese que $c(x) \neq 0$ para cada $x \in \mathbb{R}$. Comprobemos que efectivamente se cumple la condición de exactitud (1.35). En efecto, como $-c(x)Q(x, y) = 3y^2e^{x^2/2}$,

$$
\frac{\partial\left(e^{x^2/2}(x^3 + xy^3)\right)}{\partial y}
= 3xy^2e^{x^2/2}
= \frac{\partial\left(e^{x^2/2}3y^2\right)}{\partial x}.
$$

Determinemos la función $F$ correspondiente.

- Debe cumplirse que $\dfrac{\partial F}{\partial y}(x, y) = 3y^2e^{x^2/2}$. Por tanto, integrando respecto de $y$, debe ser $F(x, y) = y^3e^{x^2/2} + k(x)$, donde $k$ es una función diferenciable arbitraria dependiente de $x$. Por tanto

  $$
  \frac{\partial F}{\partial x} = xy^3e^{x^2/2} + k'(x).
  $$

- Como $F$ también debe cumplir que $\dfrac{\partial F}{\partial x}(x, y) = e^{x^2/2}(x^3 + xy^3)$, la función $k$ debe cumplir $e^{x^2/2}(x^3 + xy^3) = xy^3e^{x^2/2} + k'(x)$. Por consiguiente, $k'(x) = x^3e^{x^2/2}$ y $k$ es una primitiva de la función $x \mapsto x^3e^{x^2/2}$.
- Mediante integración por partes se prueba que $k(x) = e^{x^2/2}(x^2 - 2) + d$, donde $d$ es una constante arbitraria. Por consiguiente, podemos tomar $F(x, y) = e^{x^2/2}(y^3 + x^2 - 2)$.

En los dominios en los que $y \neq 0$, las soluciones de la ecuación dada están definidas, en forma implícita, por

$$
F(x, y) \equiv e^{x^2/2}(y^3 + x^2 - 2) = b,
$$

donde $b$ es una constante arbitraria.

Despejando la $y$ de dicha ecuación concluimos que

$$
y = y(x) = \left(2 - x^2 + be^{-x^2/2}\right)^{1/3}.
$$

Si buscamos, además, una solución de nuestra ecuación diferencial tal que $y(x_0) = y_0$, con $y_0 \neq 0$, la solución del correspondiente problema de valores iniciales la encontramos determinando un número $b$ tal que $y_0 = (2 - x_0^2 + be^{-x_0^2/2})^{1/3}$, es decir, $b = e^{x_0^2/2}(y_0^3 + x_0^2 - 2)$. Por consiguiente, la solución del problema de valores iniciales planteado está dada por

$$
y(x) = \left(2 - x^2 + (y_0^3 + x_0^2 - 2)e^{(x_0^2 - x^2)/2}\right)^{1/3},
$$

en un intervalo que contenga a $x_0$ y en el que $y(x) \neq 0$.

$\bullet$

### 3.3. Otros tipos de factores integrantes

De forma totalmente análoga podemos probar que, allí donde $P \neq 0$, una condición suficiente para que $P - Qy' = 0$ admita un factor integrante dependiente solo de $y$ es que

$$
-\frac{P_y + Q_x}{P}(x, y)
$$

dependa exclusivamente de $y$. En este caso un factor integrante $c$ está definido por $c(y) = e^{G(y)}$, donde $G(y)$ es una primitiva de la función $y \mapsto -\dfrac{P_y + Q_x}{P}(x, y)$.

En ciertas ocasiones pueden encontrarse fácilmente factores integrantes de la forma $c(x, y) = g(\alpha(x, y))$, donde $g$ es una función de variable real que no se anula y donde $\alpha$ es de una forma predeterminada. Supondremos que $g$ y $\alpha$ son de clase $C^1$. Por ejemplo, pueden buscarse factores integrantes del tipo $c(x, y) = g(x + y)$, $c(x, y) = g(x^2 + y^3)$, etc.

Dada la función fija $\alpha = \alpha(x, y)$, determinemos la condición que deben cumplir los coeficientes $P$ y $Q$ de la ecuación para que ésta admita un factor integrante de la forma $c(x, y) = g(\alpha(x, y))$, para alguna función $g$ de variable real. De la condición (1.36) deducimos, por la regla de la cadena, que

$$
Pg'(\alpha)\alpha_y + Qg'(\alpha)\alpha_x + (P_y + Q_x)g(\alpha) = 0.
$$

Esto equivale a que

$$
g'(\alpha)[P\alpha_y + Q\alpha_x] = g(\alpha)[-Q_x - P_y]
$$

y a que, allí donde $P\alpha_y + Q\alpha_x \neq 0$,

$$
\frac{g'(\alpha)}{g(\alpha)} = \frac{-Q_x - P_y}{P\alpha_y + Q\alpha_x}.
$$

Por consiguiente, si el segundo miembro de la expresión anterior depende funcionalmente de $\alpha$, es decir, es de la forma $k(\alpha)$ para alguna función $k$, entonces podemos escribir

$$
\frac{g'(\alpha)}{g(\alpha)} = k(\alpha).
$$

Si $K$ es una primitiva de la función $k$ entonces un factor integrante estaría dado por

$$
c(x, y) = g(\alpha(x, y)) = e^{K(\alpha(x, y))}.
$$

## 4. Ecuaciones con variables separadas

Sean $I$ y $J$ dos intervalos abiertos en $\mathbb{R}$. Sean $a : I \to \mathbb{R}$ y $b : J \to \mathbb{R}$ dos funciones continuas. Una ecuación de la forma

$$
y' = a(x)b(y)
\tag{1.37}
$$

se dirá que es una **ecuación diferencial de variables separadas de primer orden**.

Sea $(x_0, y_0) \in I \times J$ y consideremos el problema de valores iniciales

$$
\begin{cases}
y' = a(x)b(y),\\
y(x_0) = y_0.
\end{cases}
\tag{1.38}
$$

Si $b(y_0) = 0$ entonces claramente la función $f : I \to \mathbb{R}$ definida por $f(x) = y_0$, para cada $x \in I$, es solución del problema (1.38).

Supongamos pues que $b(y_0) \neq 0$. Vamos a estudiar este problema desde dos puntos de vista diferentes.

**A.-** La ecuación de la forma (1.19) asociada a esta ecuación está definida en $(x, y) \in I \times J$ por

$$
y' - a(x)b(y) = 0.
$$

Si $a$ y $b$ son de clase $C^1$, esta ecuación no es, en general, de la forma $F_x + F_y y' = 0$. Sin embargo, si $J_1 \subset J$ es el abierto $J_1 = \{y \in J : b(y) \neq 0\}$, entonces dicha ecuación restringida a $I \times J_1$ admite el factor integrante $\dfrac{1}{b}$, pues $\dfrac{1}{b(y)}y' - a(x) = 0$ sí es de la forma $F_x + F_y y' = 0$. Si $J_2$ es la componente conexa de $J_1$ que contiene a $y_0$, entonces una función potencial $F$ del tipo anterior está dada por $F : I \times J_2 \to \mathbb{R}$, definida por

$$
F(x, y) = \int_{y_0}^{y}\frac{du}{b(u)} - \int_{x_0}^{x}a(t)\,dt.
$$

Como $F(x_0, y_0) = 0$ y $\dfrac{\partial F}{\partial y}(x, y) = \dfrac{1}{b(y)} \neq 0$ para $(x, y) \in I \times J_2$, la solución del problema queda definida implícitamente por $F(x, y) = 0$.

**B.-** Abordemos ahora el problema siguiendo las técnicas usadas en la sección 2.

Supongamos que $f : I_0 \to \mathbb{R}$ es una solución del problema de valores iniciales (1.38). Supongamos además que $b(f(x)) \neq 0$ para cada $x \in I_0$. Entonces, dividiendo ambos miembros de (1.38) por $b(f(x))$ e integrando entre $x_0$ y un $x \in I_0$ obtenemos, utilizando la fórmula del cambio de variables en una integral, que

$$
\int_{x_0}^{x}a(t)\,dt
= \int_{x_0}^{x}\frac{f'(t)}{b(f(t))}\,dt
= \int_{f(x_0)}^{f(x)}\frac{1}{b(u)}\,du.
\tag{1.39}
$$

Veamos el significado de la expresión anterior. Sea $J_0 \subset J$ un intervalo tal que $y_0 \in J_0$ y tal que $b(y) \neq 0$ para $y \in J_0$. Sea $F : I \times J_0 \to \mathbb{R}$ la función definida, en $(x, y) \in I \times J_0$ por

$$
F(x, y) = \int_{x_0}^{x}a(t)\,dt - \int_{y_0}^{y}\frac{1}{b(u)}\,du.
\tag{1.40}
$$

Según (1.39), nuestra solución $f$ debe ser una función definida implícitamente por la ecuación

$$
F(x, y) = 0.
\tag{1.41}
$$

En nuestro próximo teorema se prueba que las funciones $y = y(x)$ definidas implícitamente por la ecuación $F(x, y) = 0$ son soluciones del problema de valores iniciales (1.38).

**Teorema 4.1.**

Sean $I$ y $J$ dos intervalos abiertos en $\mathbb{R}$. Sean $a : I \to \mathbb{R}$ y $b : J \to \mathbb{R}$ dos funciones continuas.

1. Si $b(y_0) = 0$ entonces la función $f : I \to \mathbb{R}$ definida por $f(x) = y_0$ es una solución del problema de valores iniciales (1.38).
2. Si $b(y_0) \neq 0$, existe un intervalo abierto $I_0 \subset I$, con $x_0 \in I_0$, tal que el problema (1.38) tiene una **única** solución definida en $I_0$. La solución puede ser obtenida como una función definida implícitamente de la ecuación (1.41), con $F$ dada por (1.40).

**Demostración.**

La demostración del apartado 1. es inmediata, pues si $f(x) = y_0$ para $x \in I$ entonces $f'(x) = 0$ para cada $x \in I$ y $a(x)b(y_0) = a(x)b(f(x)) = a(x)b(y_0) = 0$ para cada $x \in I$.

Sea $A : I \to \mathbb{R}$ la primitiva de $a$ definida por

$$
A(x) = \int_{x_0}^{x}a(t)\,dt.
$$

Claramente se cumple que $A(x_0) = 0$.

Sea $J_0$ el subintervalo maximal de $J$ que contiene a $y_0$ y tal que $b(y) \neq 0$ para $y \in J_0$. Por la continuidad de $b$, este intervalo es abierto. Sea $B : J_0 \to \mathbb{R}$ la función definida, para $y \in J_0$, por

$$
B(y) = \int_{y_0}^{y}\frac{1}{b(u)}\,du.
$$

Claramente se cumple que $B(y_0) = 0$, que $B'(y) = \dfrac{1}{b(y)} \neq 0$, para $y \in J_0$, y que $B$ es un difeomorfismo de clase $C^1$ entre $J_0$ y el abierto $L = B(J_0)$.

Dado que $B(y_0) = 0 \in L$, se verifica que $A^{-1}(L)$ es un abierto que contiene a $x_0$. Sea $I_0$ el subintervalo maximal de $A^{-1}(L)$ que contenga a $x_0$ (es decir la componente conexa de $x_0$ en el abierto $A^{-1}(L)$).

Sea $F : I_0 \times J_0 \to \mathbb{R}$ la aplicación definida por (1.40). La ecuación (1.41) (es decir, $F(x, y) = 0$) puede escribirse en la forma $B(y) = A(x)$. Obsérvese que si $x \in I_0$ entonces $x \in A^{-1}(L)$, $A(x) \in L = B(J_0)$ y por tanto está definido $B^{-1}(A(x))$. Por ello, para cada $x \in I_0$ la ecuación $B(y) = A(x)$ es equivalente a la ecuación $y = B^{-1}(A(x))$.

Veamos que la aplicación $f : I_0 \to \mathbb{R}$ definida, para $x \in I_0$, por

$$
f(x) = B^{-1}(A(x))
\tag{1.42}
$$

resuelve nuestro problema de valores iniciales.

- La función $f$ es claramente de clase $C^1$.
- $f(x_0) = B^{-1}(A(x_0)) = B^{-1}(0) = y_0$.
- Utilizando la regla de derivación de funciones inversas, se prueba fácilmente que $f'(x) = a(x)b(f(x))$, para $x \in I_0$. Esto también puede ser probado por medio de derivación implícita de la expresión $B(f(x)) = A(x)$, teniendo en cuenta que $B'(y) = 1/b(y)$, para $y \in J_0$.

Estudiemos ahora la unicidad de la solución encontrada. Sea $g : I_1 \to \mathbb{R}$ otra solución de (1.38), donde $I_1$ es un intervalo abierto que contiene a $x_0$, y supongamos inicialmente que $b(g(x)) \neq 0$ para cada $x \in I_1$. Por la continuidad de $g$, $g(I_1)$ es un conjunto conexo que contiene a $y_0$. Por tanto, por la maximalidad de $J_0$, $g(I_1) \subset J_0$. La relación (1.39) nos indica que $B(g(x)) = A(x)$ para cada $x \in I_1$. En particular, $A(I_1) \subset L$; como $I_1$ es conexo y contiene a $x_0$, la maximalidad de $I_0$ implica que $I_1 \subset I_0$. Por consiguiente,

$$
g(x) = B^{-1}(A(x)) = f(x),
$$

para cada $x \in I_1$. Esto prueba que $g$ es la restricción a $I_1$ de $f$.

Para probar la unicidad sin la hipótesis auxiliar sobre $b \circ g$, sea $g : I_1 \to \mathbb{R}$ cualquier solución de (1.38) con $x_0 \in I_1 \subset I_0$. El conjunto $K = \{x \in I_1 : g(x) = f(x)\}$ es no vacío, pues $x_0 \in K$, y es cerrado en $I_1$ por continuidad. También es abierto: si $x_1 \in K$, en un entorno de $x_1$ tanto $g$ como $f$ permanecen en $J_0$ y, integrando desde $x_1$,

$$
B(g(x)) - B(g(x_1)) = A(x) - A(x_1) = B(f(x)) - B(f(x_1)).
$$

Como $B(g(x_1)) = B(f(x_1))$ y $B$ es inyectiva en $J_0$, se deduce que $g = f$ en dicho entorno. Por conexión, $K = I_1$, lo que completa la prueba de unicidad.

$\blacksquare$

**Ejemplo 4.1.**

Sea $f : \mathbb{R}^2 \to \mathbb{R}$ la función definida por $f(x, y) = x^2(y^2 - 4)$. Consideremos la ecuación diferencial

$$
y' = x^2(y^2 - 4).
$$

Claramente las funciones constantes $f_1$ y $f_2$ definidas respectivamente por $f_1(x) = 2$ y $f_2(x) = -2$, para cada $x \in \mathbb{R}$, son soluciones de la ecuación diferencial que satisfacen las condiciones iniciales $f_1(x_0) = 2$ y $f_2(x_0) = -2$, respectivamente, donde $x_0$ es cualquier punto de $\mathbb{R}$.

Supongamos que $y_0^2 - 4 \neq 0$. Como $y^2 - 4$ sólo se anula en $y = 2$ e $y = -2$, resulta que $\{y : (y^2 - 4) \neq 0\} = \mathbb{R} \setminus \{2, -2\}$. Supongamos, por ejemplo, que $y_0 < -2$. La ecuación diferencial $y' - x^2(y^2 - 4) = 0$, definida en $\mathbb{R} \times ]-\infty, -2[$, admite el factor integrante $\dfrac{1}{y^2 - 4}$. La solución de nuestro problema de valores iniciales está dada implícitamente por la ecuación

$$
F(x, y) = \int_{y_0}^{y}\frac{du}{u^2 - 4} - \int_{x_0}^{x}t^2\,dt = 0.
$$

La primera de estas integrales puede evaluarse por descomposición en fracciones simples. Podemos escribir

$$
\begin{aligned}
F(x, y)
&= \frac{1}{4}\int_{y_0}^{y}\left[\frac{1}{u - 2} - \frac{1}{u + 2}\right]du - \frac{1}{3}(x^3 - x_0^3)\\[6pt]
&= \frac{1}{4}\left(\ln|y - 2| - \ln|y_0 - 2| - \ln|y + 2| + \ln|y_0 + 2|\right) - \frac{1}{3}(x^3 - x_0^3)\\[6pt]
&= \frac{1}{4}\ln\left|\frac{(y - 2)(y_0 + 2)}{(y + 2)(y_0 - 2)}\right| - \frac{1}{3}(x^3 - x_0^3).
\end{aligned}
$$

La solución explícita de nuestro problema se obtiene resolviendo la ecuación $F(x, y) = 0$, pero no adopta una forma simple, por lo que preferimos omitirla.

$\bullet$

## 5. Ecuaciones Lineales de Primer Orden

**Definición 5.1.**

Una **ecuación lineal y homogénea de primer orden** es una ecuación de la forma

$$
y' = a(x)y
\tag{1.43}
$$

donde $a : I \to \mathbb{R}$ es una función continua en el intervalo $I$.

La ecuación (1.43) es una ecuación de variables separadas. Según las notaciones de (1.37), $b : \mathbb{R} \to \mathbb{R}$ está definida por $b(y) = y$.

Las soluciones de la ecuación (1.43) pueden obtenerse por el método usual para ecuaciones de variables separadas. La solución $y$ de (1.43) tal que $y(x_0) = y_0$, con $y_0 \neq 0$, verifica

$$
\int_{y_0}^{y(x)} \frac{du}{u} = \int_{x_0}^{x} a(u)\,du,
\tag{1.44}
$$

con $y(x) > 0$ si $y_0 > 0$, y con $y(x) < 0$ si $y_0 < 0$. Esto implica que necesariamente $y(x) > 0$ (resp. $y(x) < 0$) para cada $x \in I$ si $y_0 > 0$ (resp. $y_0 < 0$).

Si $y_0 > 0$, de la ecuación (1.44) se sigue que

$$
\ln(y(x)) - \ln(y_0) = \int_{x_0}^{x} a(u)\,du.
$$

Por tanto, $\ln\left(\frac{y(x)}{y_0}\right) = \ln\left(\exp\left(\int_{x_0}^{x} a(u)\,du\right)\right)$ y la solución puede escribirse como

$$
y(x) = y_0 \exp\left(\int_{x_0}^{x} a(u)\,du\right).
\tag{1.45}
$$

Si $y_0 < 0$, entonces $y(x) < 0$ para cada $x \in I$ y la integración de (1.44) nos dice que $\ln(-y(x)) - \ln(-y_0) = \int_{x_0}^{x} a(u)\,du$. De aquí se deduce inmediatamente que en este caso la función $y$ verifica (1.45) para cada $x \in I$.

Si $y_0 = 0$, los razonamientos para obtener la solución (1.45) de (1.43) no son válidos. Sin embargo, es claro que la función $y : I \to \mathbb{R}$ definida por $y(x) = y_0 = 0$ es una solución de (1.43), que además es de la forma (1.45).

En consecuencia:

**Teorema 5.2.**

Sea $I \subset \mathbb{R}$ un intervalo abierto y sea $a : I \to \mathbb{R}$ una función continua. Dados $x_0 \in I$ e $y_0 \in \mathbb{R}$, consideremos el problema de valores iniciales

$$
\begin{cases}
y' = a(x)y, \\
y(x_0) = y_0.
\end{cases}
\tag{1.46}
$$

Este problema tiene una única solución $f : I \to \mathbb{R}$ que, para $x \in I$, está definida por (1.45).

La utilización del término **lineal** para la ecuación (1.43) está motivada por el hecho de que si $f$ y $g$ son soluciones de (1.43), entonces para cada par $\alpha, \beta$ de números reales se verifica que $\alpha f + \beta g$ es también solución de (1.43). Por tanto, el conjunto de las soluciones de (1.43) es un subespacio vectorial del espacio de las funciones diferenciables sobre $I$. Aunque este último espacio es de dimensión infinita, el teorema anterior prueba que ¡el espacio vectorial de las soluciones de (1.43) es de dimensión uno! pues todas las soluciones son múltiplos escalares de la función $g : I \to \mathbb{R}$ definida por

$$
g(x) = \exp\left(\int_{x_0}^{x} a(u)\,du\right).
$$

Las ecuaciones lineales ocupan un lugar importante dentro de la teoría de las ecuaciones diferenciales. Uno de los principios del análisis establece que una función de clase $C^1$ puede ser aproximada, en un entorno de cada punto, por una función afín. Las ecuaciones diferenciales lineales pueden servir, como primera aproximación, al estudio de ecuaciones arbitrarias alrededor de cualquier solución.

**Definición 5.3.**

Una **ecuación lineal no homogénea de primer orden** es una ecuación de la forma

$$
y' = a(x)y + b(x),
\tag{1.47}
$$

donde $a$ y $b$ son funciones continuas en algún intervalo $J \subset \mathbb{R}$.

La correspondiente ecuación

$$
y' = a(x)y
$$

se denomina **ecuación lineal homogénea asociada** a la ecuación no homogénea (1.47).

Una ecuación lineal no homogénea **no es lineal** en el sentido expresado anteriormente: si $f$ y $g$ son soluciones de (1.47), entonces $f + g$ no necesariamente es solución, salvo que $b$ sea la función idénticamente nula. Nótese que esto ocurre también para los sistemas no homogéneos de ecuaciones lineales algebraicas. Para este tipo de sistemas algebraicos se verifica un resultado análogo al que sigue.

**Teorema 5.4.**

Si $f_p$ es una solución de (1.47) (también llamada **solución particular de (1.47)**), entonces toda solución $f$ de (1.47) puede escribirse de la forma

$$
f = g + f_p,
$$

donde $g$ es alguna solución de la ecuación homogénea asociada a (1.47).

**Demostración.**

Supongamos que $f_p : J \to \mathbb{R}$ es una solución de (1.47) y que $g : J \to \mathbb{R}$ es una solución de la ecuación homogénea asociada. Sea $f = g + f_p$. Entonces, para $x \in J$,

$$
\begin{aligned}
f'(x) &= g'(x) + f_p'(x) = [a(x)g(x)] + [a(x)f_p(x) + b(x)] \\
&= a(x)(g(x) + f_p(x)) + b(x) = a(x)f(x) + b(x),
\end{aligned}
$$

para cada $x \in J$. Por tanto, $f$ es solución de (1.47).

Si $f : J \to \mathbb{R}$ es una solución arbitraria de (1.47) y $f_p : J \to \mathbb{R}$ es una solución particular de (1.47), entonces

$$
(f - f_p)'(x) = f'(x) - f_p'(x) = [a(x)f(x) + b(x)] - [a(x)f_p(x) + b(x)] = a(x)(f - f_p)(x).
$$

Esto prueba que $g = f - f_p$ es una solución de la ecuación homogénea asociada. Se verifica, por tanto, que $f = g + f_p$.

$\blacksquare$

El teorema anterior no nos proporciona método alguno que permita calcular una solución particular $f_p$ de (1.47). A continuación se presentarán dos métodos diferentes, cada uno de los cuales tendrá su correspondiente generalización.

**Método 1.- Factor integrante:**

Fijado $x_0 \in J$, sea $h : J \to \mathbb{R}$ la función definida por

$$
h(x) = \exp\left(-\int_{x_0}^{x} a(u)\,du\right).
$$

La función $h$ verifica

$$
h'(x) = -a(x)h(x),
$$

para cada $x \in J$, $h(x_0) = 1$ y $h(x) \neq 0$ para cada $x \in J$.

Sea $f : J \to \mathbb{R}$ una solución de (1.47) y multipliquemos ambos miembros de la igualdad $f'(x) - a(x)f(x) = b(x)$ por $h(x)$. Claramente se debe cumplir

$$
h(x)f'(x) - a(x)h(x)f(x) = h(x)f'(x) + h'(x)f(x) = [hf]'(x) = h(x)b(x).
$$

Por tanto,

$$
\int_{x_0}^{x} [h(u)f(u)]'\,du = h(x)f(x) - h(x_0)f(x_0) = \int_{x_0}^{x} h(u)b(u)\,du.
$$

Esto prueba que

$$
f(x) = \frac{1}{h(x)}\left[f(x_0) + \int_{x_0}^{x} h(u)b(u)\,du\right],
$$

para cada $x \in J$. La función $f_p : J \to \mathbb{R}$ definida por

$$
f_p(x) = \frac{1}{h(x)}\int_{x_0}^{x} h(u)b(u)\,du
= \exp\left(\int_{x_0}^{x} a(u)\,du\right)\int_{x_0}^{x} \exp\left(-\int_{x_0}^{u} a(t)\,dt\right)b(u)\,du
$$

es una solución particular de (1.47). La función $h$ se denomina **factor integrante** porque al multiplicar por ella la ecuación (1.47), esta puede resolverse mediante integración.

**Método 2.- Variación de constantes:**

Sea $g=1/h$, que es una solución no nula de la ecuación homogénea asociada. La solución general de esta ecuación puede escribirse en la forma $f(x) = c \cdot g(x)$, donde $c$ es una constante arbitraria. El **método de variación de constantes** consiste en tratar de encontrar una solución de (1.47) de la forma $f(x) = c(x)g(x)$, para alguna función $c : J \to \mathbb{R}$. Supuesto que exista tal función $c$, se debe cumplir que $f'(x) = (c \cdot g)'(x) = c'(x)g(x) + c(x)g'(x) = a(x)c(x)g(x) + b(x)$. Como $g'(x) = a(x)g(x)$, para $x \in J$, necesariamente $c'(x)g(x) = b(x)$. Por tanto

$$
c'(x) = b(x)\frac{1}{g(x)} = b(x)\exp\left(-\int_{x_0}^{x} a(u)\,du\right).
$$

Si definimos $c$ por medio de

$$
c(x) = \int_{x_0}^{x} b(u)\exp\left(-\int_{x_0}^{u} a(t)\,dt\right)\,du,
$$

resulta que $f_p(x) = c(x)g(x)$ define una solución de (1.47).

La solución de la ecuación $y' = a(x)y + b(x)$ tal que $y(x_0) = y_0$ puede ser escrita en la forma

$$
y(x) = \left[y_0 + \int_{x_0}^{x} \exp\left(-\int_{x_0}^{u} a(t)\,dt\right)b(u)\,du\right]\exp\left(\int_{x_0}^{x} a(u)\,du\right).
\tag{1.48}
$$

## 6. Otros tipos de ecuaciones

### 6.1. La ecuación de Bernoulli

**Definición 6.1.**

Una **ecuación de Bernoulli** es una ecuación de la forma

$$
y' = a(x)y + b(x)y^{\alpha},
\tag{1.49}
$$

donde $a, b :]a,b[ \to \mathbb{R}$ son funciones continuas y donde $\alpha \in \mathbb{R} \setminus \{1\}$.

Supongamos, por un momento, que $y$ es una solución de la ecuación (1.49). Para garantizar que todas las potencias reales estén definidas, trabajamos primero en un subintervalo donde $y(x)>0$. Definamos $u = y^{1-\alpha}$, de modo que también $u(x)>0$. Se verifica que

$$
u' = (1-\alpha)y^{-\alpha}y' = (1-\alpha)y^{-\alpha}[a(x)y + b(x)y^{\alpha}] = (1-\alpha)a(x)y^{1-\alpha} + (1-\alpha)b(x) = (1-\alpha)a(x)u + (1-\alpha)b(x).
$$

Es decir, la función $u$ satisface la ecuación lineal no homogénea

$$
u' = (1-\alpha)a(x)u + (1-\alpha)b(x).
\tag{1.50}
$$

Recíprocamente, dada la ecuación (1.49), consideremos la correspondiente ecuación (1.50). Sea $u$ cualquiera de sus soluciones, que pueden obtenerse por cualquiera de los métodos estudiados en la sección anterior, y supongamos que $u(x)>0$ en un subintervalo. En él está bien definida la función $y(x) = u(x)^{1/(1-\alpha)}$, que también es positiva. Se verifica:

$$
\begin{aligned}
y'(x) &= \frac{1}{1-\alpha}u(x)^{\frac{1}{1-\alpha}-1}u'(x)
= \frac{1}{1-\alpha}u(x)^{\frac{1}{1-\alpha}-1}[(1-\alpha)a(x)u(x) + (1-\alpha)b(x)] \\
&= a(x)u(x)^{1/(1-\alpha)} + b(x)u(x)^{\frac{1}{1-\alpha}-1}
= a(x)y(x) + b(x)u(x)^{\frac{\alpha}{1-\alpha}} \\
&= a(x)y(x) + b(x)y(x)^{\alpha}.
\end{aligned}
$$

Por consiguiente, la función $y$ definida por $y(x) = u(x)^{1/(1-\alpha)}$ es solución de la ecuación de Bernoulli en dicho subintervalo.

En definitiva, la ecuación de Bernoulli es reducible a una ecuación lineal mediante el cambio $u = y^{1-\alpha}$, con los dominios indicados. Para exponentes concretos que otorguen sentido real a las potencias de números negativos, también pueden estudiarse soluciones negativas, eligiendo la rama adecuada al deshacer el cambio. Las soluciones que se anulan deben examinarse aparte; en particular, si $\alpha>0$, la función nula es solución y no se obtiene mediante este cambio.

**Observación 6.2.**

La ecuación de Bernoulli también puede resolverse por el método de variación de constantes. Presentamos a continuación un esquema de la demostración de este hecho. Sea $g$ una solución positiva de la ecuación $y' = a(x)y$; en particular, $g$ no se anula. Busquemos una solución positiva $f$ de la ecuación $y' = a(x)y + b(x)y^{\alpha}$ de la forma $f = c(x)g(x)$, con $c(x)>0$, de modo que todas las potencias estén definidas. Se debe satisfacer

$$
f' = c'g + cg' = c'g + cag = af + bf^{\alpha} = acg + bc^{\alpha}g^{\alpha}.
$$

Esta relación implica que $c$ debe cumplir $c'g = bc^{\alpha}g^{\alpha}$; es decir,

$$
c' = [b(x)g(x)^{\alpha-1}]c^{\alpha}.
$$

Esta ecuación es de variables separadas y, por tanto, puede resolverse por los métodos anteriormente expuestos.

### 6.2. Ecuaciones de la forma $y' = f(\alpha x + \beta y + \gamma)$

Supongamos que $y :]a,b[ \to \mathbb{R}$ es solución de una ecuación de la forma

$$
y' = f(\alpha x + \beta y + \gamma),
\tag{1.51}
$$

donde $f$ es una función continua definida en algún abierto $U \subset \mathbb{R}$ y $\alpha, \beta, \gamma$ son constantes. Para recuperar $y$ a partir del cambio de variable, supondremos $\beta \neq 0$. Si $\beta=0$, la ecuación se integra directamente: $y(x)=y(x_0)+\int_{x_0}^{x}f(\alpha t+\gamma)\,dt$. Sea $z :]a,b[ \to \mathbb{R}$ la función definida por $z(x) = \alpha x + \beta y(x) + \gamma$. Se verifica

$$
z'(x) = \alpha + \beta y'(x) = \alpha + \beta f(\alpha x + \beta y(x) + \gamma) = \alpha + \beta f(z(x)).
$$

Es decir, $z$ satisface la ecuación

$$
z' = \alpha + \beta f(z),
\tag{1.52}
$$

que es de variables separadas.

Recíprocamente, si $z(x)$ es solución de la ecuación (1.52) y $\beta \neq 0$, es inmediato comprobar que la función $y$ definida por $y(x) = \frac{z(x) - \alpha x - \gamma}{\beta}$ es solución de la ecuación (1.51).

En definitiva, cuando $\beta \neq 0$, las ecuaciones del tipo (1.51) se reducen a ecuaciones del tipo $z' = h(z)$ mediante el cambio $z = \alpha x + \beta y + \gamma$.

### 6.3. Ecuaciones homogéneas

**Definición 6.3.**

Una ecuación diferencial de la forma

$$
y' = f\left(\frac{y}{x}\right),
\tag{1.53}
$$

donde $f$ es una función continua definida en algún abierto de $\mathbb{R}$, será llamada **ecuación diferencial homogénea**. Sus soluciones se consideran en intervalos que no contienen $x=0$, para que el cociente $y/x$ esté definido.

Como $f$ es una función de una sola variable, parece lógico efectuar la sustitución

$$
\frac{y}{x} = u,
$$

o equivalentemente $y = xu$. En este caso

$$
u' = \frac{xy'(x) - y}{x^2} = \frac{xf\left(\frac{y}{x}\right) - y}{x^2} = \frac{1}{x}[f(u) - u].
$$

Por tanto, $u$ satisface la ecuación diferencial de variables separadas

$$
u' = \frac{1}{x}[f(u) - u].
\tag{1.54}
$$

Hemos probado que si $y$ satisface la ecuación (1.53), entonces la función $u = \frac{y}{x}$ satisface la ecuación (1.54).

Recíprocamente, si $u$ satisface la ecuación (1.54), entonces la función $y$ definida por $y = xu$ satisface la ecuación (1.53), pues, en este caso,

$$
y' = u + xu' = u + x\frac{1}{x}[f(u) - u] = f(u) = f\left(\frac{y}{x}\right).
$$

Supongamos que $u$ y $u_0$ pertenecen a un intervalo en el que $f(u)-u \neq 0$, y que $x$ y $x_0$ son no nulos y tienen el mismo signo. Teniendo en cuenta (1.40), las soluciones de la ecuación (1.54) vienen dadas implícitamente por la ecuación

$$
F(x,u) \equiv \int_{x_0}^{x} \frac{1}{t}\,dt - \int_{u_0}^{u} \frac{1}{f(v)-v}\,dv = 0.
\tag{1.55}
$$

En estas condiciones, definamos $G(u) = \int_{u_0}^{u} \frac{1}{f(v)-v}\,dv$. Integrando (1.54) se obtiene

$$
\ln|x| = G(u) + K,
$$

donde $K$ es una constante; para la condición $u(x_0)=u_0$, se tiene $K=\ln|x_0|$. Por tanto, $x = Ce^{G(u)}$, donde $C \neq 0$ es una constante cuyo signo distingue las soluciones en $x>0$ de las soluciones en $x<0$. Las soluciones de la ecuación (1.53) vienen dadas paramétricamente por las ecuaciones

$$
\begin{cases}
x = Ce^{G(u)}, \\
y = Cue^{G(u)}.
\end{cases}
\tag{1.56}
$$

Si para algún $u_0$ del dominio de definición de $f$ se verifica que $f(u_0) = u_0$, entonces es inmediato comprobar que la función $y$ definida por $y(x) = u_0x$ es solución de la ecuación (1.53) en cualquier intervalo que no contenga $x=0$. Esta solución debe considerarse por separado, pues la integración anterior exige $f(u)-u \neq 0$. Cuando no quede incluida en la familia general, será una solución singular, noción que se estudiará más adelante.

**Observación 6.4.**

Una función de dos variables $f : D \subset \mathbb{R}^2 \to \mathbb{R}$ se denomina «homogénea de grado $\alpha$» si se verifica

$$
f(tx,ty) = t^{\alpha}f(x,y)
$$

para todos $(x,y) \in D$ y todo $t>0$ tales que $(tx,ty) \in D$. Cuando la potencia $t^{\alpha}$ también esté definida para valores negativos de $t$, puede exigirse además la identidad para esos valores; esto permite utilizar después escalados negativos.

Si $P$ y $Q$ son dos funciones homogéneas de grado $\alpha$, una ecuación diferencial de la forma $P(x,y) - Q(x,y)y' = 0$, o equivalentemente $y' = \frac{P(x,y)}{Q(x,y)}$ donde $Q(x,y) \neq 0$, se reduce a una ecuación homogénea en el sentido de la Definición 6.3 siempre que pueda aplicarse la homogeneidad con $t=1/x$. En efecto, para $x \neq 0$,

$$
y' = \frac{P(x,y)}{Q(x,y)} = \frac{x^{\alpha}P\left(1,\frac{y}{x}\right)}{x^{\alpha}Q\left(1,\frac{y}{x}\right)} = \frac{P\left(1,\frac{y}{x}\right)}{Q\left(1,\frac{y}{x}\right)}
$$

y esta última expresión depende sólo del cociente $\frac{y}{x}$.

A continuación estudiaremos algunas ecuaciones que, mediante ciertas modificaciones, se reducen a ecuaciones homogéneas.

Consideremos una ecuación de la forma

$$
y' = f\left(\frac{a_1x + b_1y + c_1}{ax + by + c}\right).
\tag{1.57}
$$

donde $f$ es continua y la ecuación se considera donde $ax+by+c \neq 0$ y el cociente pertenece al dominio de $f$.

Sean $r_1$ y $r$ las rectas de ecuaciones $a_1x + b_1y + c_1 = 0$ y $ax + by + c = 0$, respectivamente. Distinguiremos dos casos:

- **Las rectas $r_1$ y $r$ se cortan en un único punto $(x_0,y_0)$.**

  En este caso $r_1 \equiv a_1(x-x_0) + b_1(y-y_0) = 0$ y $r \equiv a(x-x_0) + b(y-y_0) = 0$. Efectuemos una traslación del origen de coordenadas al punto $(x_0,y_0)$, con lo cual las nuevas variables son $X = x-x_0$ e $Y = y-y_0$. Usando estas nuevas variables se verifica:

  $$
  Y' = \frac{dY}{dX} = y' = f\left(\frac{a_1(x-x_0) + b_1(y-y_0)}{a(x-x_0) + b(y-y_0)}\right) = f\left(\frac{a_1X + b_1Y}{aX + bY}\right) = f\left(\frac{a_1 + b_1\frac{Y}{X}}{a + b\frac{Y}{X}}\right).
  $$

  La última expresión requiere $X \neq 0$. Por tanto, en las variables $X,Y$ la ecuación anterior es homogénea.

- **Las rectas $r_1$ y $r$ son paralelas.**

  En este caso se verifica que $(a_1,b_1) = \lambda(a,b)$ para algún $\lambda \in \mathbb{R}$. Supondremos $b \neq 0$; si $b=0$, también $b_1=0$ y el segundo miembro de (1.57) no depende de $y$, por lo que la ecuación se integra directamente. Definamos una nueva función mediante

  $$
  z = ax + by.
  $$

  Si $y$ es solución de la ecuación (1.57), entonces

  $$
  z' = a + by' = a + bf\left(\frac{\lambda(ax+by)+c_1}{ax+by+c}\right) = a + bf\left(\frac{\lambda z+c_1}{z+c}\right).
  $$

  Por tanto, $z$ satisface la ecuación de variables separadas

  $$
  z' = a + bf\left(\frac{\lambda z+c_1}{z+c}\right).
  \tag{1.58}
  $$

  Recíprocamente, si $z$ satisface la ecuación (1.58), entonces es inmediato comprobar que la función $y$ definida por $y = \frac{1}{b}(z-ax)$ satisface la ecuación (1.57).

### 6.4. La ecuación de Riccati

La ecuación de Riccati es una ecuación de la forma

$$
y' = a(x)y + b(x)y^2 + c(x),
\tag{1.59}
$$

donde $a$, $b$ y $c$ son funciones continuas con el mismo dominio de definición. Supondremos que $c$ no es idénticamente nula, pues en caso contrario la ecuación anterior sería una ecuación de Bernoulli.

La ecuación de Riccati no puede resolverse en general por métodos elementales. Por ejemplo, se sabe que la ecuación $y' = by^2 + cx^m$, con $b,c \in \mathbb{R} \setminus \{0\}$, puede resolverse en términos de funciones elementales si y sólo si $m = -2$ o $m$ es de la forma $m = \frac{-4k}{2k+1}$, para algún $k \in \mathbb{Z}$.

Sin embargo, si por algún procedimiento es posible encontrar alguna solución particular $y_p$ de la ecuación (1.59), entonces es posible determinar **todas** las soluciones de (1.59). En efecto, supongamos que $y$ es una solución arbitraria de la ecuación (1.59). Definamos una nueva función $z$ por medio de $z = y-y_p$. Se verifica:

$$
\begin{aligned}
z' &= y'-y_p' = a(x)y + b(x)y^2 + c(x) - (a(x)y_p + b(x)y_p^2 + c(x)) = a(x)(y-y_p) + b(x)(y^2-y_p^2) \\
&= a(x)(y-y_p) + b(x)((z+y_p)^2-y_p^2) = a(x)z + b(x)(z^2+2zy_p) = [a(x)+2b(x)y_p]z + b(x)z^2.
\end{aligned}
$$

Es decir, $z$ satisface la ecuación diferencial de Bernoulli

$$
z' = [a(x)+2b(x)y_p]z + b(x)z^2,
\tag{1.60}
$$

cuyas soluciones pueden obtenerse mediante cuadraturas.

Recíprocamente, si $y_p$ es una solución particular de (1.59) y $z$ es cualquier solución de la correspondiente ecuación (1.60), entonces $y = z+y_p$ es solución de (1.59).

## 7. Ecuaciones de la forma $F(x,y,y')=0$

### 7.1. Interpretación geométrica

En esta sección pretendemos dar una interpretación geométrica a las posibles soluciones de una ecuación diferencial de la forma

$$
F(x,y,y') = 0,
\tag{1.61}
$$

donde se supondrá que $F$ es una función de clase $C^1$ definida en algún subconjunto abierto $U \subset \mathbb{R}^3$. La mayoría de las afirmaciones sobre las funciones o sus dominios tendrán carácter local; con objeto de abreviar la escritura de lo que sigue, en muchas ocasiones no se especificarán los dominios de esas funciones. La interpretación geométrica que aportamos servirá para obtener métodos de resolución de algunos tipos especiales de ecuaciones (1.61).

Asociaremos a la ecuación (1.61) la superficie $S$ definida implícitamente por la ecuación $F(x,y,z) = 0$; es decir, $S = \{(x,y,z) \in U : F(x,y,z) = 0\}$.

Supongamos que $y = y(x)$ es una solución de la ecuación (1.61) definida en un intervalo abierto $I \subset \mathbb{R}$. Entonces se cumple

$$
F(x,y(x),y'(x)) = 0, \qquad (x \in I).
\tag{1.62}
$$

Esto significa que la curva $\Gamma$ definida por la aplicación

$$
\begin{aligned}
\gamma : \quad I &\to \mathbb{R}^3, \\
x &\mapsto (x,y(x),y'(x)),
\end{aligned}
\tag{1.63}
$$

está totalmente contenida en la superficie $S$.

Recíprocamente, si $\Gamma_1$ es una curva totalmente contenida en $S$ entonces no necesariamente se cumple que $\Gamma_1$ sea del tipo anterior; esto puede verse mediante el siguiente ejemplo.

**Ejemplo 7.1.**

Consideremos la ecuación

$$
y'=y.
$$

En este caso, la correspondiente superficie $S$ es el plano de ecuación $z=y$. Consideremos la curva $\Gamma_1$ definida por la aplicación

$$
\begin{aligned}
\gamma_1:\mathbb{R}&\to\mathbb{R}^3,\\
x&\mapsto(x,x^2,x^2).
\end{aligned}
$$

Es claro que $\Gamma_1$ está totalmente contenida en $S$. Sin embargo, dado que la primera coordenada de $\gamma_1(x)$ es $x$, la función $y$ definida por la segunda coordenada, es decir la función definida por $y(x)=x^2$ para $x\in\mathbb{R}$, no es solución de la ecuación diferencial dada, pues $y'(x)=2x\neq x^2=y(x)$ para $x\neq0$.

$\bullet$

Supongamos ahora que la superficie $S$ está definida paramétricamente por una aplicación $\phi:V\to\mathbb{R}^3$, donde $V\subset\mathbb{R}^2$ es un conjunto abierto. Escribamos $\phi(u,v)=(f(u,v),g(u,v),h(u,v))$, para $(u,v)\in V$.

Supongamos que $y=y(x)$ es una solución de la ecuación $F(x,y,y')=0$. Supuesto que la aplicación $(u,v)\mapsto(f(u,v),g(u,v))$ es un difeomorfismo local, la curva de ecuación $y=y(x)$ define una curva en el espacio de variables $(u,v)$ que está dada implícitamente por la ecuación

$$
g(u,v)=y(f(u,v)).
\tag{1.64}
$$

Supongamos, para fijar ideas, que esta curva en el plano $(u,v)$ se escribe en forma explícita en la forma $v=v(u)$, con lo cual en los puntos de la curva se verifica

$$
g(u,v(u))=y(f(u,v(u))),
\tag{1.65}
$$

para $u$ en algún intervalo abierto de $\mathbb{R}$. Derivando respecto a $u$ ambos miembros de la ecuación (1.65) obtenemos:

$$
\frac{\partial g}{\partial u}+\frac{\partial g}{\partial v}v'(u)
=y'(f(u,v(u)))\left[\frac{\partial f}{\partial u}+\frac{\partial f}{\partial v}v'(u)\right].
\tag{1.66}
$$

Teniendo en cuenta que debe cumplirse $y'(x)=y'(f(u,v(u)))=h(u,v(u))$, la ecuación (1.66) puede escribirse como

$$
\frac{\partial g}{\partial u}(u,v(u))+\frac{\partial g}{\partial v}(u,v(u))v'(u)
=h(u,v(u))\left[\frac{\partial f}{\partial u}(u,v(u))+\frac{\partial f}{\partial v}(u,v(u))v'(u)\right].
\tag{1.67}
$$

Agrupando coeficientes, esta ecuación puede ser escrita como

$$
\left[\frac{\partial g}{\partial u}(u,v(u))-h(u,v(u))\frac{\partial f}{\partial u}(u,v(u))\right]
+\left[\frac{\partial g}{\partial v}(u,v(u))-h(u,v(u))\frac{\partial f}{\partial v}(u,v(u))\right]v'(u)=0.
\tag{1.68}
$$

Esto significa que la función $v=v(u)$ es solución de la ecuación

$$
P(u,v)-Q(u,v)v'=0,
\tag{1.69}
$$

donde

$$
P(u,v)=\frac{\partial g}{\partial u}(u,v)-h(u,v)\frac{\partial f}{\partial u}(u,v),
\qquad
Q(u,v)=h(u,v)\frac{\partial f}{\partial v}(u,v)-\frac{\partial g}{\partial v}(u,v).
\tag{1.70}
$$

La ecuación (1.69) es de la forma $P(u,v)-Q(u,v)v'=0$, que ha sido estudiada en la sección 3.

Recíprocamente, supongamos que $v=v(u)$ es solución de la ecuación (1.69). Por ser $(u,v)\mapsto(f(u,v),g(u,v))$ un difeomorfismo local, en los tramos en que
$$
\frac{\partial f}{\partial u}(u,v(u))+\frac{\partial f}{\partial v}(u,v(u))v'(u)\neq0,
$$
la curva de ecuación $v=v(u)$ puede escribirse en las variables $(x,y)$ como una curva de ecuación $y=y(x)$. Utilizando la ecuación (1.68) se comprueba entonces que $y'(x)=h(u,v(u))$.

Aunque el método propuesto reduce el problema de calcular las soluciones de una ecuación del tipo $F(x,y,y')=0$ a una ecuación del tipo $P-Qv'=0$ (que ha sido estudiada en la sección 3), no siempre es sencillo encontrar una representación paramétrica de la superficie $F(x,y,z)=0$ para la cual la ecuación $P-Qv'=0$ sea fácilmente resoluble por cuadraturas. En los apartados que siguen se muestran algunos casos en los que la ecuación (1.69) sí es resoluble por cuadraturas.

### 7.2. Ecuaciones de la forma $f(x,y')=0$

Consideremos una ecuación de la forma

$$
F(x,y')=0.
\tag{1.71}
$$

Si de la ecuación (1.71) es posible despejar $y'$ en función de $x$, entonces la correspondiente ecuación se integra directamente por cuadraturas, según se vio en la Sección 1. En ocasiones, sin embargo, es más sencillo despejar $x$ en función de $y'$, en la forma

$$
x=f(y').
\tag{1.72}
$$

En este caso, cualquier curva $\Gamma$ definida por una función de la forma

$$
\begin{aligned}
\gamma:I&\to\mathbb{R}^3,\\
t&\mapsto(f(t),g(t),t),
\end{aligned}
\tag{1.73}
$$

con $g$ arbitraria, está contenida en $S$. Para que esta curva sea de la forma $x\mapsto(x,y(x),y'(x))$ debe cumplirse, en los tramos en que $f'(t)\neq0$, que $t=\frac{g'(t)}{f'(t)}$, es decir, $g'(t)=tf'(t)$ para $t\in I$. Esta última ecuación implica que

$$
\begin{aligned}
g(t)&=c+\int_{t_0}^{t}s f'(s)\,ds\\
&=C+t f(t)-\int_{t_0}^{t}f(s)\,ds,
\qquad C=c-t_0f(t_0),
\end{aligned}
\tag{1.74}
$$

donde $t_0\in I$ es fijo y $c$ (y, por tanto, $C$) es una constante arbitraria. La curva $\Gamma$ definida por medio de (1.73), con $g$ definida por (1.74), permite definir paramétricamente una solución de la ecuación.

En el caso en que no es posible despejar ni $x$ ni $y'$ de la ecuación (1.71) se podría proceder de la forma que sigue. La correspondiente superficie $S$, de ecuación $F(x,z)=0$ representa un cilindro con eje $OY$ y con base la curva, en el plano $XZ$, definida por la ecuación $F(x,z)=0$. La superficie $S$ puede ser parametrizada por medio de una función $\phi$ de la forma

$$
\begin{aligned}
\phi:V\subset\mathbb{R}^2&\to\mathbb{R}^3,\\
(u,v)&\mapsto(f(u),v,g(u)),
\end{aligned}
\tag{1.75}
$$

La ecuación del tipo (1.69) correspondiente puede escribirse como $\frac{dv}{du}=g(u)f'(u)$ y su solución está definida por medio de

$$
v(u)=c+\int_{u_0}^{u}g(s)f'(s)\,ds,
$$

donde $u_0$ es un punto fijo del intervalo considerado y $c$ es una constante arbitraria. Con ello, según lo estudiado anteriormente, la ecuación queda resuelta.

### 7.3. Ecuaciones de la forma $f(y,y')=0$

Consideremos ahora una ecuación de la forma

$$
F(y,y')=0.
\tag{1.76}
$$

Si de dicha ecuación es posible despejar $y'$ en función de $y$ entonces, según se vio en la Sección 2, la ecuación puede ser resuelta por cuadraturas.

Si de la ecuación (1.76) es posible despejar $y$ en función de $y'$, en la forma

$$
y=g(y'),
\tag{1.77}
$$

entonces la correspondiente superficie $S$ tiene la ecuación $y=g(z)$, que representa un cilindro de eje $OX$ con curva base la curva del plano $YZ$ definida por $y=g(z)$. Cualquier curva $\Gamma$ definida por

$$
\begin{aligned}
\gamma:I&\to\mathbb{R}^3,\\
t&\mapsto(f(t),g(t),t),
\end{aligned}
\tag{1.78}
$$

con $f$ arbitraria, está contenida en $S$. La condición para que esta curva sea de la forma $x\mapsto(x,y(x),y'(x))$ es que se cumpla

$$
g'(t)-tf'(t)=0.
$$

Por tanto, en los tramos en que $f'(t)\neq0$ y $t\neq0$, se debe cumplir que $t=\frac{g'(t)}{f'(t)}$, o equivalentemente, $f'(t)=\frac{g'(t)}{t}$; por tanto,

$$
f(t)=c+\int_{t_0}^{t}\frac{g'(s)}{s}\,ds,
$$

donde $t_0$ es un punto fijo del intervalo considerado y $c$ es una constante arbitraria.

Si la curva (en el plano $YZ$) de ecuación $F(y,z)=0$ puede ser descrita paramétricamente por

$$
\begin{aligned}
\phi_1:I&\to\mathbb{R}^2,\\
u&\mapsto(f(u),g(u)),
\end{aligned}
\tag{1.79}
$$

entonces la superficie, en el espacio $XYZ$, de ecuación $F(y,z)=0$ queda descrita por medio de la aplicación

$$
\begin{aligned}
\phi:V\subset\mathbb{R}^2&\to\mathbb{R}^3,\\
(u,v)&\mapsto(v,f(u),g(u)),
\end{aligned}
\tag{1.80}
$$

La ecuación auxiliar (1.69) se escribe en este caso como $f'(u)-g(u)v'=0$. En los tramos en que $g(u)\neq0$, esta ecuación es equivalente a $\frac{dv}{du}=\frac{f'(u)}{g(u)}$. Su solución viene dada por

$$
v(u)=c+\int_{u_0}^{u}\frac{f'(s)}{g(s)}\,ds,
$$

donde $u_0$ es un punto fijo del intervalo considerado y $c$ es una constante arbitraria. La curva $\Gamma$ definida por medio de la aplicación

$$
\begin{aligned}
\gamma:I&\to\mathbb{R}^3,\\
u&\mapsto(v(u),f(u),g(u)),
\end{aligned}
\tag{1.81}
$$

define una solución de la ecuación.

### 7.4. La ecuación de Lagrange

La ecuación de Lagrange es una ecuación de la forma

$$
y=xf(y')+g(y').
\tag{1.82}
$$

La correspondiente superficie $S$ tiene la ecuación

$$
y=xf(z)+g(z).
\tag{1.83}
$$

Esta superficie puede ser parametrizada por medio de la aplicación

$$
\begin{aligned}
\phi:V\subset\mathbb{R}^2&\to\mathbb{R}^3,\\
(x,z)&\mapsto(x,xf(z)+g(z),z),
\end{aligned}
\tag{1.84}
$$

La ecuación auxiliar (1.69), en las variables $(u,v)=(x,z)$, se escribe en este caso como

$$
[f(z)-z]+[xf'(z)+g'(z)]z'(x)=0.
\tag{1.85}
$$

Alrededor de los puntos $(x,z)$ tales que $z\neq f(z)$ la ecuación anterior es equivalente a la ecuación

$$
\frac{dx}{dz}=\frac{f'(z)}{z-f(z)}x+\frac{g'(z)}{z-f(z)},
\tag{1.86}
$$

que es una ecuación lineal. Esta ecuación puede ser resuelta por medio de dos cuadraturas. Supongamos que la solución de la ecuación (1.86) es de la forma

$$
x=c\alpha(z)+\beta(z).
$$

Consecuentemente, por (1.83), se tiene que $y$ tiene la forma $y=c\alpha_1(z)+\beta_1(z)$. Por consiguiente, la curva definida por

$$
\begin{aligned}
\gamma:I&\to\mathbb{R}^3,\\
z&\mapsto(c\alpha(z)+\beta(z),c\alpha_1(z)+\beta_1(z),z),
\end{aligned}
\tag{1.87}
$$

define una solución de la ecuación.

Volvamos ahora a la ecuación (1.85) y supongamos que $z_0$ es tal que $z_0=f(z_0)$. En este caso es inmediato comprobar que la función $y$ definida por

$$
y=xf(z_0)+g(z_0)
\tag{1.88}
$$

es solución de la ecuación de Lagrange, pues se cumple que $y'(x)=f(z_0)=z_0$ y se satisface que $y(x)=xf(y'(x))+g(y'(x))$ para todo $x\in\mathbb{R}$, siempre que $z_0$ pertenezca al dominio común de $f$ y $g$.

### 7.5. La ecuación de Clairaut

La ecuación de Clairaut es una ecuación de la forma

$$
y=xy'+g(y').
\tag{1.89}
$$

Esta ecuación es una ecuación de Lagrange en la que se verifica idénticamente $f(z)=z$.

La superficie $S$ asociada a la ecuación de Clairaut puede ser parametrizada por la aplicación

$$
\begin{aligned}
\phi:V\subset\mathbb{R}^2&\to\mathbb{R}^3,\\
(x,z)&\mapsto(x,xz+g(z),z),
\end{aligned}
\tag{1.90}
$$

Una curva $\Gamma$ contenida en $S$ puede ser parametrizada en la forma

$$
\begin{aligned}
\gamma:I&\to\mathbb{R}^3,\\
x&\mapsto(x,x\beta(x)+g(\beta(x)),\beta(x)),
\end{aligned}
\tag{1.91}
$$

La condición (1.69) se escribe en este caso como

$$
[x+g'(\beta(x))]\beta'(x)=0.
\tag{1.92}
$$

Analizaremos ahora las posibles funciones $\beta$ que den lugar a soluciones de la ecuación.

Una primera posibilidad para que se cumpla (1.92) es que $\beta'(x)\equiv0$. En este caso, $\beta$ es constante; sea $\beta(x)=c$, para $x\in I$. En este caso, la segunda coordenada de $\gamma(x)$ es $y=cx+g(c)$. Por tanto, la ecuación de Clairaut admite como soluciones a las rectas de la forma

$$
y=cx+g(c),
\tag{1.93}
$$

donde $c$ es una constante incluida en el dominio de $g$.

La segunda posibilidad para que se cumpla (1.92) es que $\beta$ satisfaga la ecuación

$$
x+g'(\beta(x))=0,
\tag{1.94}
$$

debiendo verificarse además que $y=x\beta(x)+g(\beta(x))$ sea solución de la ecuación.

Para estudiar esta segunda posibilidad, consideremos el sistema

$$
\begin{cases}
y=xz+g(z),\\
x+g'(z)=0.
\end{cases}
\tag{1.95}
$$

Utilizando el teorema de la función implícita vemos inmediatamente que, si $g$ es de clase $C^2$ y $g''(z_0)\neq0$ en un punto $z_0$ que satisface $x_0+g'(z_0)=0$, entonces, localmente alrededor de $(x_0,z_0)$, es posible despejar $z$ en función de $x$ y después $y$ mediante la primera ecuación. Se obtienen así unas funciones $y=h(x)$, $z=k(x)$ tales que $h(x)=xk(x)+g(k(x))$ y $x+g'(k(x))=0$. Por tanto, la función $\beta=k$ satisface (1.94) y la función $y$ definida por $y(x)=h(x)=x\beta(x)+g(\beta(x))$ es solución de la ecuación, pues

$$
y'(x)=\beta(x)+x\beta'(x)+g'(\beta(x))\beta'(x)
=\beta(x)+[x+g'(\beta(x))]\beta'(x)=\beta(x),
$$

por lo que $y(x)=xy'(x)+g(y'(x))$.

## 8. Aplicaciones de las ecuaciones diferenciales de primer orden

### 8.1. Ecuación diferencial de un haz de curvas

Sabemos que la solución general de una ecuación diferencial de primer orden $y'=f(x,y)$ es una familia de curvas dependiente de un parámetro. Nos planteamos aquí la cuestión recíproca: dada una familia de curvas

$$
\Phi(x,y,c)=0,\qquad(c\in J),
\tag{1.96}
$$

donde $J\subset\mathbb{R}$ es un intervalo abierto, ¿existe alguna ecuación diferencial cuya familia de soluciones sea precisamente la familia (1.96)? Vamos a ver que bajo condiciones adecuadas sobre la familia (1.96) la respuesta a la pregunta anterior es afirmativa.

Supongamos que $\Phi$ es diferenciable y que $y:I\to\mathbb{R}$ es una función cuya gráfica está totalmente contenida en una curva de la familia; supongamos que esta curva es la que tiene por ecuación implícita $\Phi(x,y,c)=0$, con $c\in J$ fijo. Se debe cumplir $\Phi(x,y(x),c)=0$ para $x\in I$. Como esta igualdad se verifica para cada $x\in I$, la derivada de la aplicación $x\mapsto\Phi(x,y(x),c)$ debe ser idénticamente nula. Es decir, $\Phi_x(x,y(x),c)+\Phi_y(x,y(x),c)y'(x)=0$ para $x\in I$. En definitiva, se deben cumplir las ecuaciones

$$
\begin{cases}
\Phi(x,y(x),c)=0,\\
\Phi_x(x,y(x),c)+\Phi_y(x,y(x),c)y'(x)=0,
\end{cases}
\tag{1.97}
$$

para $x\in I$. Si de cualquiera de las dos ecuaciones anteriores es posible despejar $c$ en función de las demás variables de la ecuación y se sustituye en la otra ecuación entonces obtenemos una relación de la forma

$$
f(x,y(x),y'(x))=0,\qquad x\in I.
$$

Es decir, $y$ es solución de la ecuación diferencial

$$
f(x,y,y')=0.
$$

Hemos probado que todas las funciones $y=y(x)$ cuyas gráficas están contenidas en alguna curva de la familia son soluciones de la ecuación anterior.

Pueden existir curvas descritas por una función $x:\,]c,d[\to\mathbb{R}$, $y\mapsto x(y)$, cuya gráfica $\{(x(y),y):y\in]c,d[\}$ esté totalmente contenida en una curva de la familia. En este caso, las funciones $x=x(y)$ satisfacen otra ecuación diferencial que se puede obtener de forma totalmente similar.

Es conveniente que observemos con más detalle el proceso de “eliminar” $c$ en el sistema anterior. Supongamos que $\Phi$ es una función de clase $\mathcal{C}^1$ de sus tres argumentos y que $(x_0,y_0)$ es un punto de la curva $\gamma_{c_0}$ de ecuación $\Phi(x,y,c_0)=0$, con lo cual $\Phi(x_0,y_0,c_0)=0$. Supongamos además que $\Phi_c(x_0,y_0,c_0)\neq0$. Como se cumplen las hipótesis del teorema de la función implícita, sabemos que existe un entorno $V$ de $(x_0,y_0)$ y una función $\alpha:V\to\mathbb{R}$ tal que $\Phi(x,y,\alpha(x,y))=0$ para cada $(x,y)\in V$, y además $\Phi_c(x,y,\alpha(x,y))\neq0$ para $(x,y)\in V$. La curva de ecuación $\alpha(x,y)=c_0$, $(x,y)\in V$ está contenida en $\gamma_{c_0}$. Si sustituimos $c$ por $\alpha(x,y)$ en la segunda ecuación de (1.97) obtenemos que la ecuación diferencial buscada es

$$
\Phi_x(x,y,\alpha(x,y))+\Phi_y(x,y,\alpha(x,y))y'=0.
\tag{1.98}
$$

También podríamos haber seguido otro procedimiento. Si $y=y(x)$, $x\in I$, es una función cuya gráfica está contenida en la curva de ecuación $\alpha(x,y)=c_0$ entonces $\alpha(x,y(x))=c_0$ para $x\in I$ y por tanto $\alpha_x(x,y(x))+\alpha_y(x,y(x))y'(x)=0$, para $x\in I$. Es decir $y$ es solución de la ecuación diferencial

$$
\alpha_x(x,y)+\alpha_y(x,y)y'=0.
\tag{1.99}
$$

Vamos a ver ahora que la ecuación (1.99) coincide con la (1.98). De la ecuación $\Phi(x,y,\alpha(x,y))=0$ se deduce que

$$
\begin{aligned}
\Phi_x(x,y,\alpha(x,y))+\Phi_c(x,y,\alpha(x,y))\alpha_x(x,y)&=0,\\
\Phi_y(x,y,\alpha(x,y))+\Phi_c(x,y,\alpha(x,y))\alpha_y(x,y)&=0,
\end{aligned}
$$

para $(x,y)\in V$. Como $\Phi_c(x,y,\alpha(x,y))$ no se anula en $V$, deducimos que

$$
\alpha_x(x,y)=-\frac{\Phi_x(x,y,\alpha(x,y))}{\Phi_c(x,y,\alpha(x,y))},
\qquad
\alpha_y(x,y)=-\frac{\Phi_y(x,y,\alpha(x,y))}{\Phi_c(x,y,\alpha(x,y))}.
$$

Por consiguiente, sustituyendo estas expresiones en (1.99) obtenemos

$$
-\frac{\Phi_x(x,y,\alpha(x,y))}{\Phi_c(x,y,\alpha(x,y))}
-\frac{\Phi_y(x,y,\alpha(x,y))}{\Phi_c(x,y,\alpha(x,y))}y'=0.
$$

Multiplicando ambos miembros de la igualdad anterior por $\Phi_c(x,y,\alpha(x,y))$ obtenemos (1.98).

**Ejemplo 8.1.**

Consideremos la familia de parábolas

$$
y^2-2cx-c^2=0,
$$

con $c\in\mathbb{R}\setminus\{0\}$ (obsérvese que para $c=0$ la ecuación anterior es la de la recta $y=0$). Por derivación implícita, respecto a $x$, en la ecuación anterior obtenemos $yy'-c=0$. Es posible eliminar $c$ de varias maneras entre las ecuaciones

$$
\begin{cases}
y^2-2cx-c^2=0,\\
yy'-c=0.
\end{cases}
$$

Evidentemente, la forma más simple sería obtener $c=yy'$ de la segunda ecuación y, sustituyendo en la primera, obtendríamos la ecuación diferencial

$$
y^2-2xyy'-y^2(y')^2=0.
\tag{1.100}
$$

No obstante, también podríamos despejar $c$ de la primera de las ecuaciones anteriores y sustituyendo en la segunda ecuación obtendríamos el mismo resultado.

Por consiguiente, una ecuación diferencial que es satisfecha por la familia de curvas dada es la ecuación (1.100).

$\bullet$

![](edo1-tema01/figura-1-6.png)

Figura 1.6: Elipses e hipérbolas homofocales.

**Ejemplo 8.2.** **La ecuación diferencial de una familia de cónicas homofocales.**

Consideremos la familia de curvas de la forma

$$
\frac{x^2}{a^2+c}+\frac{y^2}{b^2+c}=1,
$$

donde $a$ y $b$ son constantes y $c$ es un parámetro real para el que los denominadores no se anulan. La ecuación anterior representa a una familia de cónicas homofocales (todas ellas tienen los mismos focos). La ecuación diferencial de la familia anterior se obtiene eliminando $c$ entre la ecuación anterior y la ecuación obtenida por derivación implícita:

$$
\frac{2x}{a^2+c}+\frac{2y}{b^2+c}y'=0.
$$

De las ecuaciones anteriores obtenemos, en los puntos en que $y'\neq0$,

$$
a^2+c=\frac{x^2y'-xy}{y'},\qquad b^2+c=y^2-xyy'.
$$

Restando ambas ecuaciones obtenemos

$$
a^2-b^2=\frac{x^2y'-xy}{y'}-y^2+xyy'.
$$

Por consiguiente, la ecuación diferencial de la familia de curvas dada es

$$
xy(y')^2+(x^2-y^2-a^2+b^2)y'-xy=0.
$$

La ecuación final también se verifica cuando $y'=0$, como se comprueba directamente.

$\bullet$

### 8.2. Trayectorias ortogonales

Supongamos que tenemos una familia de curvas descritas por una única función dependiente de un parámetro en la forma $F(x,y,\lambda)=0$, donde $\lambda$ es un parámetro que puede variar en un intervalo $]c,d[\subset\mathbb{R}$. De esta manera, para cada $\lambda\in]c,d[$ tenemos una curva de ecuación implícita $F(x,y,\lambda)=0$.

Por ejemplo, la ecuación $F(x,y,\lambda)\equiv x^2+y^2-\lambda$, con $\lambda\in]0,\infty[$, define una familia de circunferencias de radio $\sqrt{\lambda}$.

Pretendemos determinar otra familia de curvas $G(x,y,\mu)=0$, $\mu\in]c_1,d_1[$, con la propiedad de que, para $(\lambda,\mu)\in]c,d[\times]c_1,d_1[$ en los puntos de intersección de las dos curvas $F(x,y,\lambda)=0$ y $G(x,y,\mu)=0$ las curvas sean ortogonales. Es decir, las tangentes a ambas curvas, por los puntos de intersección, son perpendiculares.

Sea $F_1(x,y,y')=0$ la ecuación de la familia dada de curvas. Supongamos que $y:]a,b[\to\mathbb{R}$ es una función cuya gráfica corta ortogonalmente en $(x_0,y_0)$ a una curva de la familia. La pendiente de la tangente a la gráfica de $y$ por el punto $(x_0,y_0)=(x_0,y(x_0))$ es $y'(x_0)$. Si $y'(x_0)\neq0$ y la tangente a la curva de la familia no es vertical, la pendiente de esta última es un número $p_0$ tal que $F_1(x_0,y_0,p_0)=0$. La relación de ortogonalidad entre las rectas tangentes implica que $p_0=-\dfrac{1}{y'(x_0)}$. Por consiguiente, se cumple $F_1\left(x_0,y_0,-\dfrac{1}{y'(x_0)}\right)=0$. Como $x_0$ es arbitrario, la función $y$ satisface la ecuación diferencial

$$
F_1\left(x,y,-\frac{1}{y'}\right)=0.
$$

Si deseamos determinar la familia de curvas ortogonales a la familia $\Phi(x,y,c)=0$ entonces, según se vio anteriormente, la ecuación diferencial de esta familia se obtiene eliminando $c$ en el sistema

$$
\begin{cases}
\Phi(x,y,c)=0,\\
\Phi_x(x,y,c)+\Phi_y(x,y,c)y'=0
\end{cases}
\tag{1.101}
$$

La ecuación diferencial de la correspondiente familia de trayectorias ortogonales se obtiene eliminando $c$ en el sistema

$$
\begin{cases}
\Phi(x,y,c)=0,\\
\Phi_x(x,y,c)-\Phi_y(x,y,c)\dfrac{1}{y'}=0.
\end{cases}
\tag{1.102}
$$

**Ejemplo 8.3**

Vamos a determinar la familia de curvas ortogonales a la familia de circunferencias

$$
x^2+y^2=\lambda^2.
$$

Para ello, determinamos en primer lugar la ecuación diferencial de la familia de circunferencias. Derivando la ecuación $x^2+y^2=\lambda^2$ respecto de $x$ obtenemos que $2x+2yy'=0$. Como esta ecuación no depende de $\lambda$, $2x+2yy'=0$ es la ecuación de la familia de circunferencias anterior. Esta ecuación puede ser escrita en forma explícita como

$$
y'=-\frac{x}{y}.
$$

La correspondiente familia de curvas ortogonales está formada por las soluciones de la ecuación

$$
y'=\frac{y}{x}.
$$

Esta ecuación es lineal y sus soluciones son de la forma

$$
y=mx,\qquad m\in\mathbb{R}.
$$

Obsérvese que la recta $x=0$ no está incluida en la familia anterior pero sí es ortogonal a la familia de circunferencias. La recta $x=0$ no es la gráfica de una función de la variable $x$, pero sí es la gráfica de una función de la variable $y$. Si intercambiamos los papeles de $x$ e $y$ en la discusión anterior la recta $x=0$ sí quedaría incluida entre las soluciones de la ecuación resultante (aunque quedaría excluida la recta $y=0$).

**Ejemplo 8.4**

Tratemos de determinar la familia de trayectorias ortogonales a la familia de cónicas homofocales

$$
\frac{x^2}{a^2+c}+\frac{y^2}{b^2+c}=1.
$$

Anteriormente vimos que la ecuación diferencial de esta familia de curvas es

$$
xy(y')^2+(x^2-y^2-a^2+b^2)y'-xy=0.
\tag{1.103}
$$

La ecuación diferencial de la correspondiente familia de trayectorias ortogonales se obtiene sustituyendo $y'$ por $-\dfrac{1}{y'}$ en la ecuación (1.103). Al efectuar dicha sustitución y multiplicar por $-(y')^2$ se obtiene de nuevo la ecuación (1.103). Esto indica que la familia de cónicas homofocales es autoortogonal: las trayectorias ortogonales a una curva dada de la familia son curvas que también pertenecen a la familia, aunque los parámetros correspondientes son necesariamente distintos; véase la Figura 1.6.

**Ejemplo 8.5**

La familia de parábolas $y^2=4cx$ tiene por ecuación diferencial $2xy'=y$. La correspondiente ecuación diferencial de las trayectorias ortogonales es $2x\left(-\dfrac{1}{y'}\right)=y$. Es decir, $2x+yy'=0$. Las soluciones de esta ecuación dan lugar a la familia de curvas $2x^2+y^2=c^2$, que constituyen una familia de elipses cuyos ejes son los ejes coordenados.

![](edo1-tema01/figura-1-7.png)

Figura 1.7: La familia de parábolas $y^2=4cx$ y la familia de elipses $2x^2+y^2=c^2$ son mutuamente ortogonales.

### 8.3. Trayectorias oblicuas

Por trayectoria oblicua a una familia dada de curvas entendemos una curva que corta a las curvas de la familia con un ángulo dado (fijo). Supongamos que el ángulo dado sea $\alpha=\arctan m$, medido orientadamente desde la curva de la familia hacia la trayectoria oblicua. Si $p$ y $q$ son las pendientes de la trayectoria oblicua y de la correspondiente curva de la familia dada, por su punto de corte, entonces $\tan\alpha=\dfrac{p-q}{1+pq}=m$, de donde

$$
p=\frac{q+m}{1-mq}.
$$

Despejando $q$ en función de $p$, se obtiene $q=\dfrac{p-m}{1+mp}$. Por tanto, si la ecuación diferencial de la familia de curvas dada es $F(x,y,y')=0$, puede probarse, como con las trayectorias ortogonales, que la correspondiente ecuación diferencial de las trayectorias oblicuas es

$$
F\left(x,y,\frac{y'-m}{1+my'}\right)=0.
$$

**Ejemplo 8.6**

Consideremos la familia de circunferencias concéntricas

$$
x^2+y^2=c^2.
$$

La correspondiente ecuación diferencial es

$$
x+yy'=0.
$$

La ecuación diferencial de las trayectorias oblicuas que forman un ángulo $\alpha=\arctan m$ con la familia de circunferencias es

$$
x+y\frac{y'-m}{1+my'}=0
$$

o $(mx+y)y'+(x-my)=0$. Esta ecuación es homogénea y puede ser integrada inmediatamente. La solución nos proporciona la familia de curvas

$$
\ln\sqrt{x^2+y^2}+m\arctan\frac{y}{x}=d.
$$

Esta familia de curvas puede ser expresada de forma más simple en coordenadas polares $(\rho,\theta)$, con $\rho>0$ y $\theta$ una determinación continua del argumento. Localmente, en cada rama donde $\theta=\arctan(y/x)$ (salvo una constante de rama absorbida por $d$), la ecuación anterior se escribe $\ln\rho+m\theta=d$, de donde

$$
\rho=Ce^{-m\theta},\qquad C=e^d>0,
$$

Esta expresión constituye una familia de espirales.

![](edo1-tema01/figura-1-8.png)

Figura 1.8: La familia de espirales corta oblicuamente a la familia de circunferencias.

### 8.4 Crecimiento de poblaciones.

Entre los modelos matemáticos que tratan de describir el crecimiento de una población, el más simple es el modelo de Malthus, que está basado en que la especie se desarrolla sin influencia del exterior (otras especies, el medio en que habita, migraciones, etc.); por tanto, esa especie está sometida únicamente a los procesos de nacimiento y muerte. Si $P(t)$ representa el tamaño de la población en el instante $t$, $a$ representa la tasa de nacimientos, $b$ es la tasa de muertes (ambas se suponen constantes) y $P_0$ es la población en el instante $t_0$ entonces el modelo es

$$
\begin{cases}
P'=aP-bP,\\
P(t_0)=P_0.
\end{cases}
$$

La ecuación anterior puede ser escrita también como $\dfrac{1}{P}P'=a-b$, lo cual indica que la tasa de crecimiento relativo de la especie es constante e igual a la diferencia entre la tasa de nacimientos y la de muertes (también llamada tasa de crecimiento vegetativo). La solución del problema anterior viene dada por

$$
P(t)=P_0e^{(a-b)(t-t_0)}.
$$

Como consecuencia, se obtiene que si $a-b>0$ (es decir, hay mayor número de nacimientos que de muertes) entonces $P(t)\to\infty$ para $t\to\infty$. Es decir, la población crece indefinidamente, lo cual es irreal porque el medio donde habita la especie es finito, los recursos alimentarios también son finitos y éstos han de servir para poblaciones cada vez mayores.

El modelo de Malthus solo es aplicable a poblaciones que habitan en medios suficientemente amplios para que no se produzca competencia entre los elementos de la población por la búsqueda de alimentos o por cualquier otra causa.

Un modelo algo más realista sobre la dinámica de poblaciones debe contemplar la competencia entre los individuos por el sustento, el hábitat, etc. Esta competencia está relacionada con el número de posibles encuentros entre individuos de la especie. El número de posibles parejas distintas en una población con $P$ individuos es $P(P-1)/2$, que para $P$ grande es aproximadamente proporcional a $P^2$. Podemos postular que el crecimiento vegetativo de la población se ve disminuido de forma proporcional a ese número de encuentros. El modelo resultante es una ecuación del tipo

$$
P'(t)=\alpha P-\beta P^2.
\tag{1.104}
$$

Supondremos que $\alpha>0$ y $\beta>0$. Otra lectura de la ecuación anterior es que la tasa de crecimiento relativo, es decir $\dfrac{1}{P}P'$, decrece linealmente con el número de individuos: $\dfrac{1}{P}P'=\alpha-\beta P$. Una ecuación del tipo (1.104) se denomina **ecuación logística**. Desde el punto de vista de la evolución de las poblaciones, dicha ecuación suele escribirse a través de otros parámetros: puede escribirse

$$
\alpha P-\beta P^2=\alpha P\left(1-\frac{P}{\frac{\alpha}{\beta}}\right)=\alpha P\left(1-\frac{P}{K}\right),
$$

donde $K=\dfrac{\alpha}{\beta}$ es una constante que se denomina **capacidad de soporte del medio**, por las razones que se indican más abajo. La ecuación logística (1.104) se escribe, con el nuevo parámetro, como

$$
P'=\alpha P\left(1-\frac{P}{K}\right).
\tag{1.105}
$$

La ecuación anterior es de variables separadas. La solución de la ecuación (1.105), con la condición inicial $P(0)=P_0$, es

$$
P(t)=\frac{KP_0e^{\alpha t}}{K+P_0(e^{\alpha t}-1)}.
\tag{1.106}
$$

Como es lógico, las gráficas de estas soluciones se denominan **curvas logísticas** y, dependiendo de los valores de $P_0$, pueden adoptar cualquiera de las formas indicadas en la gráfica. Una característica interesante de las soluciones (1.106) es que, para toda población inicial $P_0>0$, el tamaño de la población converge hacia el valor $K$ al crecer indefinidamente el tiempo; es decir, $\lim_{t\to\infty}P(t)=K$. Si $P_0=0$, la solución es idénticamente nula. Esto indica que el hábitat en el que evoluciona la población solo puede soportar indefinidamente un número $K$ de individuos.

![](edo1-tema01/figura-1-9.png)

Figura 1.9: Distintas soluciones de la ecuación logística, para diferentes datos iniciales. Obsérvese que, si $0<P_0<K/2$, la curva presenta un punto de inflexión al alcanzar $P=K/2$, momento a partir del cual empiezan a tener mayor influencia los factores competitivos sobre los vegetativos.

### 8.5 Desintegración radiactiva.

Muchos elementos radiactivos se desintegran con una tasa de desintegración proporcional a la cantidad de sustancia presente en el medio. Si $X$ es el elemento radiactivo (uranio, radio, etc.) y $Q(t)$ es la cantidad de sustancia presente en el instante $t$ entonces la tasa de cambio de $Q(t)$ con respecto a $t$ está dada por

$$
Q'(t)=-rQ(t),
\tag{1.107}
$$

donde $r>0$ es una constante que depende del elemento $X$ en cuestión. Si en el instante $t_0$ hay cantidad $Q_0$ de material entonces la cantidad de material en el instante $t$ viene dada por

$$
Q(t)=Q_0e^{-r(t-t_0)}.
\tag{1.108}
$$

Es claro que $Q(t)$ depende de $r$. Veamos cómo puede ser medida experimentalmente la constante $r$. Para ello, tomamos una muestra de material radiactivo, medimos la cantidad $Q_1$ presente en el instante $t_1$ y la cantidad $Q_2$ presente en un instante $t_2>t_1$. La constante $r$ se puede determinar resolviendo el sistema

$$
\begin{cases}
Q_1=Q_0e^{-r(t_1-t_0)},\\
Q_2=Q_0e^{-r(t_2-t_0)}.
\end{cases}
$$

Del sistema anterior se deduce que

$$
\frac{Q_2}{Q_1}=e^{-r[(t_2-t_0)-(t_1-t_0)]}=e^{-r(t_2-t_1)}.
$$

Por consiguiente $-r(t_2-t_1)=\ln\dfrac{Q_2}{Q_1}$ y por tanto

$$
r=\frac{1}{t_2-t_1}\ln\frac{Q_1}{Q_2}.
$$

La cantidad $r$ determina la capacidad de desintegración del elemento $X$. Mientras más grande sea $r$, $Q$ decrece más deprisa. Lo habitual en la físico-química de los elementos radiactivos no es utilizar $r$ para medir la capacidad radiactiva del elemento. Es más habitual utilizar la llamada **semi-vida** $T_X$: el tiempo necesario para que la cantidad de sustancia se reduzca a la mitad. Este parámetro está ligado con $r$ pues si $\dfrac{Q_1}{Q_2}=2$ entonces $t_2-t_1=T_X$ y $r=\dfrac{1}{T_X}\ln 2$. Es decir $rT_X=\ln 2$.

En la literatura científica pueden encontrarse tabulados los periodos de semi-vida de los distintos elementos radiactivos.

La discusión anterior se ha usado, y todavía se sigue usando, para determinar por ejemplo la edad de un fósil, la edad de un yacimiento arqueológico, el momento en que se pintó un cuadro, etc. Este método está basado en la cantidad del isótopo radiactivo carbono-14 (${}^{14}\mathrm{C}$) presente en la muestra, para el cual se usa aquí el valor convencional $r=1.244\cdot10^{-4}\ \text{año}^{-1}$.

### 8.6 La ley de enfriamiento de Newton

A partir de diversas observaciones experimentales se ha podido observar que, en primera aproximación, la temperatura de la superficie de un objeto cambia de forma proporcional a la diferencia entre la temperatura del cuerpo y la temperatura del medio que lo rodea. Esta ley es conocida como ley de enfriamiento de Newton. Es decir, si $T(t)$ representa la temperatura del objeto en el instante $t$ y $T_m$ representa la temperatura del medio (que se considera constante) entonces

$$
T'(t)=-k(T-T_m),
\tag{1.109}
$$

donde $k$ es una constante positiva (lo cual indica que si $T(t)-T_m>0$ entonces $T'(t)<0$ es decir, la temperatura del objeto disminuye, hasta alcanzar la temperatura del medio). La solución de la ecuación anterior es

$$
T(t)=T_m+(T_0-T_m)e^{-kt},
$$

donde $T_0$ representa $T(0)$, es decir la temperatura del objeto en el instante inicial. Si midiésemos $T$ en los instantes $t_1$ y $t_2>t_1$ entonces obtendríamos, como antes,

$$
k(t_2-t_1)=\ln\frac{T(t_1)-T_m}{T(t_2)-T_m}.
$$

Esta relación permite obtener $k$ si se conoce $t_2-t_1$ y viceversa.

La ley anterior puede ser utilizada para determinar el momento en que se produjo la muerte de un ser vivo. En particular, esta ley y la discusión anterior se usan en medicina forense.

**Ejemplo 8.7**

Supongamos que se ha descubierto un cadáver en un hotel (que tiene un sistema de aire acondicionado que mantiene la temperatura a $25$ grados) a las $20$ horas. El forense mide la temperatura del cadáver y resulta ser de $35$ grados. A las $21$ horas el forense vuelve a determinar la temperatura y resulta $34$ grados. El médico ha podido determinar que el individuo carecía, al morir, de procesos febriles, por lo que la temperatura del cuerpo al morir era de $36.5$ grados. Veamos cómo se determina la hora de la muerte. Sabemos que $T(0)=36.5$. Desconocemos el tiempo $t_1$ transcurrido entre el instante de la muerte y las $20$ horas. Sabemos que $T(t_1)=35$ y que $T(t_1+1)=34$; además, la temperatura del medio es $T_m=25$. La relación anterior nos indica que

$$
k[(t_1+1)-t_1]=\ln\frac{T(t_1)-T_m}{T(t_1+1)-T_m}
=\ln\frac{35-25}{34-25}=\ln\frac{10}{9}\simeq0.1054.
$$

Como el intervalo entre ambas mediciones es de una hora, $k=\ln(10/9)\,\mathrm{h}^{-1}\simeq0.1054\ \mathrm{h}^{-1}$. Por consiguiente,

$$
T(t_1)=35=25+(36.5-25)e^{-kt_1}.
$$

De esta ecuación se despeja

$$
t_1=\frac{1}{k}\ln\frac{36.5-25}{35-25}
=\frac{\ln(11.5/10)}{\ln(10/9)}\,\mathrm{h}
\simeq1.3265\ \mathrm{h}.
$$

Por tanto, la muerte se produjo aproximadamente $1$ hora y $20$ minutos antes de las $20$ horas, es decir, hacia las $18{:}40$ horas.
