---
{"dg-publish":true,"permalink":"/06-ecuaciones-diferenciales-i/apuntes/edo1-tema02-ej/","created":"2026-12-22T11:31:18.616+01:00","updated":"2026-12-26T11:31:33.362+01:00","dg-note-properties":{}}
---

[[06 Ecuaciones Diferenciales I/EDO1-indice\|Volver al índice]]

# Hoja de ejercicios del tema 2: Teoremas de existencia

> [!question] Ejercicio 1
> Halla, si es posible, valores de $a$ y $b$ de la demostración del teorema de existencia de Cauchy-Peano para los siguientes problemas:
>
> **(a)** $y'=x+y$, $y(0)=0$.
>
> **(b)** $y'=\dfrac{1}{(x-1)(y-2)}$, $y(0)=0$.
>
> **(c)** $y_1'=x+y_1+y_2$, $y_2'=x+y_1y_2$, $y_1(0)=0$, $y_2(0)=0$.

> [!question] Ejercicio 2
> Escribe funciones $g_0$ y $g_\varepsilon$ correspondientes a la demostración del problema de Cauchy:
>
> - $y'=xy$, $y(0)=1$.
> - $y'=x+y$, $y(0)=1$.
> - $y'=|x|$, $y(0)=0$. ¿Es $g_\varepsilon$ la solución?
> - $y'=y^{2/3}$, $y(0)=0$. ¿A qué solución converge la sucesión de funciones $g_{1/n_k}$?
> - $y'=y^{2/3}$, $y(0)=1$. ¿De qué orden es el contacto entre $g_0$ y $g_\varepsilon$ en $x=0$? ¿Y en $x=\varepsilon$? ¿Y en $x=2\varepsilon$?
> - $y_1'=y_1+y_2$, $y_2'=y_1+x$, $y_1(0)=1$, $y_2(0)=2$.

> [!question] Ejercicio 3
> Escribe la aplicación contractiva dada por el teorema de Picard correspondiente al problema de Cauchy $y'=xy$, $y(0)=1$. Calcula varias iteraciones partiendo de $f_0=1$ y compara con el desarrollo en serie de la solución.

> [!question] Ejercicio 4
> Comprueba que el problema de Cauchy $y'=\sqrt{y}$, $y(0)=0$ no satisface las hipótesis del teorema de Picard. Escribe la aplicación correspondiente al teorema de Picard para este problema y calcula varias iteraciones partiendo de $f_0=0$, de $f_0=1$ y de $f_0=0.25$, comparando con alguna de las posibles soluciones.

> [!question] Ejercicio 5
> Escribe como un sistema de primer orden $y''+a_1y'+a_2y=0$, con $a_1,a_2\in\mathbb{R}$. Calcula un intervalo donde exista y sea única la solución tal que $y(0)=0$, $y'(0)=0$.

> [!question] Ejercicio 6
> Escribe como un sistema de primer orden
> $$
> y_1''=y_1+y_2'+\operatorname{sen}(x),\qquad
> y_2''=y_1'+y_2+\cos(x).
> $$
> Calcula un intervalo donde exista y sea única la solución tal que $y_1(0)=0$, $y_1'(0)=0$, $y_2(0)=0$, $y_2'(0)=0$.

> [!question] Ejercicio 7
> Comprueba que los siguientes problemas admiten soluciones en los intervalos que se indican:
>
> **(a)** $y'=1+y+y^2\cos(x)$, $y(0)=0$, en $\left]-\dfrac{1}{3},\dfrac{1}{3}\right[$.
>
> **(b)** $y'=(x+\operatorname{sen}(y))^2$, $y(0)=3$, en $]-1,1[$.
>
> **(c)** $y'=y^2+\operatorname{sen}(x)$, $y(0)=0$, en $\left]-\dfrac{1}{2},\dfrac{1}{2}\right[$.

> [!question] Ejercicio 8
> Sea $y'=x+y$. Comprueba que puede aplicarse el teorema de Cauchy-Peano para cualquier $y(x_0)=y_0$. Si consideramos
> $$
> C=\{|x-x_0|\leq 1,\ |y-y_0|\leq 1\},
> $$
> ¿dónde podemos garantizar que existe solución? Resuelve el mismo problema para $y'=\dfrac{e^y}{e^x}$, con las condiciones $y(0)=0$ e $y(0)=100$.

> [!question] Ejercicio 9
> Resuelve los siguientes problemas de valores iniciales y halla el intervalo maximal de definición de la solución. Compara ese dominio con el recinto donde la correspondiente función $F$ satisface las hipótesis del teorema de Picard:
>
> - $y'=-\dfrac{x}{y}$, $y(0)=1$.
> - $y'=y^2$, $y(1)=1$.
> - $y'=y^2$, $y(1)=4$.

> [!question] Ejercicio 10
> Estudia si los siguientes problemas admiten solución con la condición inicial $y(0)=y_0$, para cada $y_0\in\mathbb{R}$:
>
> **(a)** $y'=xy^2$.
>
> **(b)** $y'=x^2\cos^2(y)+y\operatorname{sen}^2(x)$, $y(0)=y_0$.
>
> **(c)** $y'=\dfrac{y^3}{1+y^2}e^x+x^2\cos(y)$, $y(0)=y_0$.
>
> **(d)** $y'=\dfrac{\cos(y)}{1-x^2}$, $y(0)=y_0$.
>
> Decide si las soluciones locales de los apartados (a) y (d) pueden extenderse a todo $\mathbb{R}$ o al intervalo $]-1,1[$ para los apartados (b) y (d).

> [!question] Ejercicio 11
> Resuelve los siguientes problemas y estudia de qué clase es la solución con respecto a $x_0$ e $y_0$:
>
> **(a)** $y'=x^{3/2}$, $y(x_0)=y_0$.
>
> **(b)** $y'=y^{3/2}$, $y(x_0)=y_0$.
>
> **(c)** $y'=(xy)^{3/2}$, $y(x_0)=y_0$.
