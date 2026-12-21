---
{"dg-publish":true,"permalink":"/01-calculo-naut/apuntes/calc-naut-tema04/","created":"2026-12-21T07:29:12.653+01:00","updated":"2026-12-21T07:29:05.305+01:00","dg-note-properties":{}}
---

[[01 Calculo-Naut/calc-naut-indice\|volver al índice]]
# Tema 4: Cálculo Integral de Varias Variables
- [[01 Calculo-Naut/apuntes/calc-naut-tema04#1. Integrales Dobles\|1. Integrales Dobles]]
- [[01 Calculo-Naut/apuntes/calc-naut-tema04#2. Integrales Triples\|2. Integrales Triples]]
- [[01 Calculo-Naut/apuntes/calc-naut-tema04#3. Cambio de Variables\|3. Cambio de Variables]]
- [[01 Calculo-Naut/apuntes/calc-naut-tema04#Ejercicios\|Ejercicios]]


## 1. Integrales Dobles

**Idea:** De manera análoga a cómo en una variable sumamos una infinidad de rectángulos diminutos para calcular el área bajo una curva, en el cálculo de varias variables extendemos este concepto. Con las integrales dobles, sumamos una infinidad de prismas rectangulares infinitesimalmente delgados para determinar el volumen total que se encuentra bajo una superficie.
![Pasted image 20251124121347.png\|600](/img/user/imagenes/Pasted%20image%2020251124121347.png)
### Teorema de Fubini
Permite calcular integrales dobles como integrales iteradas (o sucesivas).
- **Sobre Rectángulos**: Si $\Omega = [a,b] \times [c,d]$: 
$$\iint_{\Omega} f(x,y) \, dA = \int_a^b \left( \int_c^d f(x,y) \, dy \right) dx = \int_c^d \left( \int_a^b f(x,y) \, dx \right) dy$$
- **Sobre Regiones Generales:**
     - Tipo I (Vertical): $\Omega = \{(x,y) \in \mathbb{R}^2 : a \le x \le b, \, g_1(x) \le y \le g_2(x)\}$, 
$$\iint_{\Omega} f(x,y) \, dA = \int_a^b \int_{g_1(x)}^{g_2(x)} f(x,y) \, dy \, dx$$
    - Tipo II (Horizontal): $\Omega = \{(x,y) \in \mathbb{R}^2 : c \le y \le d, \, h_1(y) \le x \le h_2(y)\}$, 
$$\iint_{\Omega} f(x,y) \, dA = \int_c^d \int_{h_1(y)}^{h_2(y)} f(x,y) \, dx \, dy$$
### Cambio de Orden de Integración
Consiste en describir una región de Tipo I como una región de Tipo II (o viceversa) para facilitar la integración. Es fundamental dibujar la región de integración.

### Aplicaciones
- **Volumen bajo superficie:** $V = \iint_{\Omega} (z_{techo}(x,y) - z_{suelo}(x,y)) \, dA$
- **Área (2D):** $A(\Omega) = \iint_{\Omega} 1 \, dA$

Dada una lámina $\Omega$ con función de densidad superficial $\sigma(x,y)$:
- **Masa:** $M = \iint_{\Omega} \sigma(x,y) \, dA$
- **Centro de Gravedad $(\bar{x}, \bar{y})$:**
    - $\bar{x} = \frac{M_y}{M}$
    - $\bar{y} = \frac{M_x}{M}$
    siendo $M_x,M_y$ el primer momento de área con respecto a $x$ e $y$ respectivamente:
    - $M_x = \iint_{\Omega} y \cdot \sigma(x,y) \, dA$
    - $M_y = \iint_{\Omega} x \cdot \sigma(x,y) \, dA$
    Nota: Si la densidad es constante, el centro de gravedad se llama centroide.

En los ejemplos siguientes los dominios presentan una dificultad creciente. Antes de calcular, conviene dibujar cada región y decidir cómo describirla.

> [!example] Ejemplo 1: volumen sobre un trapecio
> Calcular el volumen del sólido situado sobre la región $\Omega$ limitada por $x=0$, $y=0$, $y=2$ y $x+y=4$, y comprendido entre $z=0$ y $z=1+x$.
>
> La región es el trapecio de vértices $(0,0)$, $(4,0)$, $(2,2)$ y $(0,2)$. Recorriéndola mediante franjas horizontales, para cada $y\in[0,2]$, la variable $x$ va desde $0$ hasta $4-y$:
> $$\Omega=\{(x,y):0\le y\le 2,\quad 0\le x\le 4-y\}.$$
>
> ![calc-naut-tema04-region-trapecio.png\|500](/img/user/imagenes/calc-naut-tema04-region-trapecio.png)
>
> Por tanto,
> $$V=\int_0^2\int_0^{4-y}(1+x)\,dx\,dy
> =\int_0^2\left[x+\frac{x^2}{2}\right]_{x=0}^{x=4-y}dy
> =\int_0^2\left(12-5y+\frac{y^2}{2}\right)dy.$$
> Integrando respecto de $y$:
> $$V=\left[12y-\frac{5y^2}{2}+\frac{y^3}{6}\right]_0^2
> =24-10+\frac{4}{3}=\boxed{\frac{46}{3}}.$$

> [!example] Ejemplo 2: área entre una recta y una parábola
> Calcular el área de la región $\Omega$ encerrada entre la parábola $y=x^2$ y la recta $y=x+2$.
>
> Primero se determinan los puntos de corte:
> $$x^2=x+2\quad\Longleftrightarrow\quad x^2-x-2=0
> \quad\Longleftrightarrow\quad x=-1\ \text{o}\ x=2.$$
> Entre estos valores, la recta está por encima de la parábola. Así, la región se describe como una región de tipo I:
> $$\Omega=\{(x,y):-1\le x\le 2,\quad x^2\le y\le x+2\}.$$
>
> ![calc-naut-tema04-region-parabola-recta.png\|500](/img/user/imagenes/calc-naut-tema04-region-parabola-recta.png)
>
> Su área es
> $$A=\int_{-1}^{2}\int_{x^2}^{x+2}1\,dy\,dx
> =\int_{-1}^{2}(x+2-x^2)\,dx
> =\left[\frac{x^2}{2}+2x-\frac{x^3}{3}\right]_{-1}^{2}
> =\boxed{\frac{9}{2}}.$$

> [!example] Ejemplo 3: masa de una lámina con un dominio que hay que dividir
> Una lámina ocupa la región en forma de L
> $$\Omega=\bigl([0,2]\times[0,1]\bigr)\cup\bigl([0,1]\times[1,3]\bigr),$$
> y su densidad superficial es $\sigma(x,y)=x+y$. Calcular su masa.
>
> ![calc-naut-tema04-region-l.png\|500](/img/user/imagenes/calc-naut-tema04-region-l.png)
>
> Una sola integral iterada no basta para recorrer la región mediante franjas horizontales: para $0\le y\le 1$, $x$ llega hasta $2$, mientras que para $1\le y\le 3$, $x$ solo llega hasta $1$. Por ello, se divide la región en dos rectángulos:
> $$M=\int_0^1\int_0^2(x+y)\,dx\,dy
> +\int_1^3\int_0^1(x+y)\,dx\,dy.$$
> Calculamos cada sumando:
> $$\int_0^1\int_0^2(x+y)\,dx\,dy
> =\int_0^1(2+2y)\,dy=3,$$
> $$\int_1^3\int_0^1(x+y)\,dx\,dy
> =\int_1^3\left(\frac12+y\right)dy=5.$$
> Por tanto, la masa total es
> $$M=3+5=\boxed{8}.$$

> [!example] Ejemplo 4: centroide de una región limitada por dos curvas
> Calcular el centroide de la región limitada por $x=0$, la parábola $y=x^2$ y la recta $y=2-x$.
>
> La parábola y la recta se cortan en el primer cuadrante cuando
> $$x^2=2-x\quad\Longleftrightarrow\quad x^2+x-2=0,$$
> es decir, en $x=1$ (la otra solución, $x=-2$, no pertenece a la región). La descripción vertical de la región es
> $$\Omega=\{(x,y):0\le x\le 1,\quad x^2\le y\le 2-x\}.$$
>
> ![calc-naut-tema04-region-centroide.png\|500](/img/user/imagenes/calc-naut-tema04-region-centroide.png)
>
> Como la densidad es constante, podemos tomar $\sigma=1$. El área es
> $$A=\int_0^1(2-x-x^2)\,dx
> =\left[2x-\frac{x^2}{2}-\frac{x^3}{3}\right]_0^1
> =\frac{7}{6}.$$
> Para calcular $\bar{x}$, obtenemos primero el momento respecto del eje $y$:
> $$M_y=\iint_{\Omega}x\,dA
> =\int_0^1x(2-x-x^2)\,dx
> =\int_0^1(2x-x^2-x^3)\,dx
> =1-\frac13-\frac14=\frac{5}{12}.$$
> Análogamente, el momento respecto del eje $x$ es
> $$M_x=\iint_{\Omega}y\,dA
> =\int_0^1\left[\frac{y^2}{2}\right]_{y=x^2}^{y=2-x}dx
> =\frac12\int_0^1\bigl((2-x)^2-x^4\bigr)\,dx
> =\boxed{\frac{16}{15}}.$$
> En consecuencia,
> $$\bar{x}=\frac{M_y}{A}=\frac{5/12}{7/6}=\frac{5}{14},
> \qquad
> \bar{y}=\frac{M_x}{A}=\frac{16/15}{7/6}=\frac{32}{35},$$
> y el centroide es
> $$\boxed{(\bar{x},\bar{y})=\left(\frac{5}{14},\frac{32}{35}\right)}.$$
>
> Si quisiéramos recorrer esta misma región mediante franjas horizontales, tendríamos que dividirla en dos:
> $$\Omega=\{(x,y):0\le y\le 1,\ 0\le x\le\sqrt{y}\}
> \;\cup\;
> \{(x,y):1\le y\le 2,\ 0\le x\le 2-y\}.$$
> Esto muestra que elegir adecuadamente la descripción del dominio puede evitar una integral adicional.

---

## 2. Integrales Triples

Una **integral triple** extiende la integración a funciones de tres variables $f(x,y,z)$ definidas sobre un sólido $\Omega\subset\mathbb{R}^3$:

$$\iiint_{\Omega} f(x,y,z)\,dV.$$

La idea es la misma que en las integrales simples y dobles: dividir, aproximar y sumar. Hay dos interpretaciones especialmente importantes:

1. **Volumen de un sólido.** Si integramos la función constante $1$, sumamos los volúmenes de todas las cajitas:
   $$V(\Omega)=\iiint_{\Omega}1\,dV.$$
2. **Masa de un sólido con densidad variable.** Si $\rho(x,y,z)$ es la densidad de masa por unidad de volumen, una cajita de volumen $dV$ contiene aproximadamente una masa $\rho(x,y,z)\,dV$. Por tanto,
   $$M=\iiint_{\Omega}\rho(x,y,z)\,dV.$$

La integral triple de una función arbitraria **no tiene por qué representar un volumen**: su interpretación depende de las unidades del integrando.

Si la función que integramos es la **divergencia de un campo vectorial**, la integral triple tiene un significado físico concreto: mide el **flujo neto que atraviesa la frontera de la región**, contando como positivo el flujo saliente y como negativo el entrante.

![integral-divergencia-flujo.png\|600](/img/user/imagenes/integral-divergencia-flujo.png)

Se calculan de forma análoga a las dobles, usando el Teorema de Fubini.

- Sobre Cajas Rectangulares: Si $\Omega = [a,b] \times [c,d] \times [e,f]$:
    
    $$\iiint_{\Omega} f(x,y,z) \, dV = \int_a^b \int_c^d \int_e^f f(x,y,z) \, dz \, dy \, dx \quad \text{(y los otros 5 órdenes)}$$
    
> [!example] Ejemplo: integral triple sobre una caja rectangular
> Calcular la integral de la función $f(x,y,z) = x + yz$ sobre la caja $B = [0,1] \times [0,2] \times [0,1]$.
>
> ![calc-naut-tema04-caja-rectangular.png\|700](/img/user/imagenes/calc-naut-tema04-caja-rectangular.png)
>
> Al ser una caja rectangular, los límites son constantes. Podemos elegir cualquier orden. Usaremos el orden $dz\,dy\,dx$.
>
> $$I = \int_0^1 \int_0^2 \int_0^1 (x + yz) \, dz \, dy \, dx$$
>
> **Resolución paso a paso:**
> $$\int_0^1 (x + yz) \, dz = \left[ xz + y\frac{z^2}{2} \right]_{z=0}^{z=1} = \left(x(1) + \frac{y}{2}\right) - 0 = x + \frac{y}{2}$$
> $$\int_0^2 \left( x + \frac{y}{2} \right) \, dy = \left[ xy + \frac{y^2}{4} \right]_{y=0}^{y=2} = \left(2x + \frac{4}{4}\right) - 0 = 2x + 1$$
> $$\int_0^1 (2x + 1) \, dx = \left[ x^2 + x \right]_0^1 = (1+1) - 0 = \mathbf{2}$$
    

- Sobre Regiones Generales: Si $W \subset \mathbb{R}^3$ se proyecta sobre una región $\Omega$ en el plano $XY$, y está limitada superior e inferiormente por $z=u_2(x,y)$ y $z=u_1(x,y)$:
    
    $$\iiint_W f(x,y,z) \, dV = \iint_{\Omega} \left( \int_{u_1(x,y)}^{u_2(x,y)} f(x,y,z) \, dz \right) dA$$
    - Otra forma de hacerlo consiste en proyectar sobre el eje $z$, dando lugar a un intervalo $[a,b]$, y luego integrar la sección horizontal (rebanadas) $\Omega_z$ resultante para cada $z$:
    $$\iiint_W f(x,y,z) \, dV = \int_a^b \left( \iint_{\Omega(z)} f(x,y,z) \, dA \right) dz$$
> [!example] Ejemplo: integral triple sobre un tetraedro proyectando sobre el plano $xy$
> Calcular $\iiint_W 2z\,dV$, donde $W$ es el tetraedro limitado por los planos coordenados $x=0$, $y=0$, $z=0$ y el plano $x+y+z=1$.
>
> ![calc-naut-tema04-tetraedro-proyeccion.png\|700](/img/user/imagenes/calc-naut-tema04-tetraedro-proyeccion.png)
>
> **1. Delimitamos el sólido y su proyección.** Para cada punto $(x,y)$ de la proyección, la coordenada $z$ va desde el plano inferior $z=0$ hasta el plano inclinado $z=1-x-y$. Por tanto, necesitamos $1-x-y\geq0$.
>
> Haciendo $z=0$ en la ecuación del plano inclinado obtenemos la recta $x+y=1$. Junto con $x=0$ e $y=0$, esta recta delimita la proyección triangular
> $$\Omega=\{(x,y):0\leq x\leq1,\quad 0\leq y\leq1-x\}.$$
> Así, el tetraedro se describe mediante
> $$W=\{(x,y,z):(x,y)\in\Omega,\quad 0\leq z\leq1-x-y\}.$$
>
> **2. Planteamos la integral triple.** Integramos primero verticalmente y después sobre el triángulo $\Omega$:
> $$I=\int_0^1\int_0^{1-x}\int_0^{1-x-y}2z\,dz\,dy\,dx.$$
>
> **3. Integramos respecto de $z$:**
> $$\int_0^{1-x-y}2z\,dz
> =\left[z^2\right]_{z=0}^{z=1-x-y}
> =(1-x-y)^2.$$
> La integral queda reducida a
> $$I=\int_0^1\int_0^{1-x}(1-x-y)^2\,dy\,dx.$$
>
> **4. Integramos respecto de $y$:**
> $$I=\int_0^1\left[-\frac{(1-x-y)^3}{3}\right]_{y=0}^{y=1-x}dx
> =\frac13\int_0^1(1-x)^3\,dx.$$
>
> **5. Integramos respecto de $x$:**
> $$I=\frac13\left[-\frac{(1-x)^4}{4}\right]_0^1
> =\boxed{\frac1{12}}.$$

### Aplicaciones en Sólidos (3D)

Dada una región sólida $W$ con función de densidad volumétrica $\rho(x,y,z)$:

- **Masa:** $M = \iiint_W \rho(x,y,z) \, dV$

> [!example] Ejemplo: volumen de un sólido entre dos superficies (tipo examen)
> Calcula el volumen del sólido limitado por las superficies
> $$z=1+y^2,\qquad z=3-y^2,\qquad x=0,\qquad y=0,\qquad x+y=2.$$
>
> ![calc-naut-tema04-volumen-paraboloides-planos.png\|700](/img/user/imagenes/calc-naut-tema04-volumen-paraboloides-planos.png)
>
> **1. Delimitamos el sólido.** Las dos superficies parabólicas se cortan cuando
> $$1+y^2=3-y^2\quad\Longleftrightarrow\quad y=\pm1.$$
> Como el sólido queda limitado por $y=0$, aquí tomamos $0\leq y\leq1$. En esa franja, la superficie superior es $z=3-y^2$ y la inferior, $z=1+y^2$. Los planos $x=0$ y $x+y=2$ delimitan la variable $x$, por lo que la proyección sobre el plano $XY$ es
> $$R=\{(x,y):0\leq y\leq1,\quad 0\leq x\leq2-y\}.$$
>
> **2. Planteamos la integral triple.** El volumen se obtiene integrando la función constante $1$:
> $$V=\iiint_W1\,dV
> =\int_{0}^{1}\int_{0}^{2-y}\int_{1+y^2}^{3-y^2}dz\,dx\,dy.$$
>
> **3. Integramos respecto de $z$ y de $x$:**
> $$V=\int_{0}^{1}\int_{0}^{2-y}(2-2y^2)\,dx\,dy
> =\int_{0}^{1}(2-y)(2-2y^2)\,dy.$$
> Desarrollamos el integrando y calculamos la primitiva:
> $$V=\int_{0}^{1}(4-2y-4y^2+2y^3)\,dy
> =\left[4y-y^2-\frac{4y^3}{3}+\frac{y^4}{2}\right]_0^1
> =\boxed{\frac{13}{6}}.$$

> [!example] Ejemplo: volumen entre dos superficies con una proyección trapezoidal
> Calcula el volumen del sólido limitado por las superficies
> $$z=2x^{2},\qquad z=6-x^{2},\qquad x+y=3,\qquad y=0.$$
>
> ![calc-naut-tema04-volumen-cartesiano-interseccion.png\|700](/img/user/imagenes/calc-naut-tema04-volumen-cartesiano-interseccion.png)
>
> **1. Determinamos la proyección sobre el plano $xy$.** Las dos superficies se cortan cuando
> $$2x^{2}=6-x^{2}\quad\Longleftrightarrow\quad x^{2}=2
> \quad\Longleftrightarrow\quad x=\pm\sqrt{2}.$$
> En este intervalo, $6-x^{2}\geq2x^{2}$. Teniendo en cuenta los planos $y=0$ y $x+y=3$, la proyección es
> $$R=\{(x,y):-\sqrt{2}\leq x\leq\sqrt{2},\quad 0\leq y\leq3-x\}.$$
>
> **2. Planteamos la integral triple.** Integrando primero respecto de $z$ y después respecto de $y$:
> $$V=\int_{-\sqrt{2}}^{\sqrt{2}}\int_{0}^{3-x}\int_{2x^{2}}^{6-x^{2}}dz\,dy\,dx
> =\int_{-\sqrt{2}}^{\sqrt{2}}(3-x)(6-3x^{2})\,dx.$$
>
> **3. Calculamos la integral.** Al desarrollar el integrando, los términos $-6x$ y $3x^{3}$ son impares y su integral sobre el intervalo simétrico se anula. Por tanto,
> $$V=2\int_{0}^{\sqrt{2}}(18-9x^{2})\,dx
> =2\left[18x-3x^{3}\right]_{0}^{\sqrt{2}}
> =\boxed{24\sqrt{2}}.$$

## 3. Cambio de Variables
### Jacobiano
Si un cambio de variables viene dado por $x=x(u,v)$ e $y=y(u,v)$, el Jacobiano de la transformación es:
$$J(u,v) = \det \begin{pmatrix} \frac{\partial x}{\partial u} & \frac{\partial x}{\partial v} \\ \frac{\partial y}{\partial u} & \frac{\partial y}{\partial v} \end{pmatrix}$$
La fórmula del cambio de variable es:
$$\iint_{\Omega} f(x,y) \, dx \, dy = \iint_{\Omega^*} f(x(u,v), y(u,v)) \, |J(u,v)| \, du \, dv$$
Para 3D, el Jacobiano es el determinante de la matriz 3x3 de derivadas parciales.

### Coordenadas Polares (en 2D)
Es un cambio de variable específico para simetría circular.
- **Transformación:** $x = r \cos \theta$, $y = r \sin \theta$ 
- **Jacobiano:** $J(r, \theta) = r$
- **Elemento de área:** $dA = r \, dr \, d\theta$
> [!example] Ejemplo: volumen bajo un paraboloide
> Imagina que queremos calcular la integral doble de la función $f(x, y) = x^2 + y^2$ sobre una región $D$, donde $D$ es un círculo centrado en el origen con radio 2.
>
> $$I = \iint_D (x^2 + y^2) \, dA$$
>
> ![calc-naut-tema04-polares-disco.png\|500](/img/user/imagenes/calc-naut-tema04-polares-disco.png)
>
> Si intentáramos resolver esto con $x$ e $y$, la integral se vería así:
> $$\int_{-2}^{2} \int_{-\sqrt{4-x^2}}^{\sqrt{4-x^2}} (x^2 + y^2) \, dy \, dx$$
>
> Resolver esas raíces cuadradas dentro de la integral es largo y complicado.
> Transformaremos todo a términos de radio ($r$) y ángulo ($\theta$).
> 1.  **Cambio de Variables:** $x^2 + y^2$ se convierte en $r^2$.
> 2.  **El Diferencial de Área:** $dA$ no es solo $dr \, d\theta$. Debes multiplicar por el Jacobiano, que es **$r$**.
>    $$dx \, dy \Rightarrow r \, dr \, d\theta$$
> 3.  **Nuevos Límites:**
>    * **Radio ($r$):** Como es un círculo de radio 2, $r$ va de $0$ a $2$.
>    * **Ángulo ($\theta$):** Como es el círculo completo, $\theta$ da la vuelta entera, de $0$ a $2\pi$.
>
> Sustituimos todo en la integral original:
> $$I = \int_{0}^{2\pi} \int_{0}^{2} \underbrace{(r^2)}_{\text{función}} \cdot \underbrace{r \, dr \, d\theta}_{\text{dA (con el Jacobiano)}}$$
> $$I = \int_{0}^{2\pi} \int_{0}^{2} r^3 \, dr \, d\theta$$
>
> **Paso A: Integral interna (respecto a $r$)**
> Integramos $r^3$:
> $$\left[ \frac{r^4}{4} \right]_{0}^{2} = \frac{2^4}{4} - \frac{0^4}{4} = \frac{16}{4} = 4$$
>
> **Paso B: Integral externa (respecto a $\theta$)**
> Ahora integramos la constante que nos quedó ($4$):
> $$\int_{0}^{2\pi} 4 \, d\theta = \left[ 4\theta \right]_{0}^{2\pi}$$
> $$= 4(2\pi) - 4(0)$$
>
> **Resultado Final:**
> $$8\pi$$


### Coordenadas Cilíndricas (en 3D)

Extensión de las polares a 3D. Útil para cilindros, conos, paraboloides.

- **Transformación:** $x = r \cos \theta$, $y = r \sin \theta$, $z = z$
    
- **Relación útil:** $x^2 + y^2 = r^2$
    
- **Elemento de volumen:** $dV = r \, dz \, dr \, d\theta$

> [!example] Ejemplo: volumen entre dos paraboloides de revolución
> Calcula el volumen del sólido limitado por las superficies
> $$z=2+x^{2}+y^{2},\qquad z=6-x^{2}-y^{2}.$$
>
> ![calc-naut-tema04-volumen-radial-interseccion.png\|700](/img/user/imagenes/calc-naut-tema04-volumen-radial-interseccion.png)
>
> **1. Hallamos la proyección del sólido.** En coordenadas cilíndricas, las superficies son $z=2+r^{2}$ y $z=6-r^{2}$. Se cortan cuando
> $$2+r^{2}=6-r^{2}\quad\Longleftrightarrow\quad r^{2}=2.$$
> Como $r\geq0$, la intersección se proyecta sobre la circunferencia $r=\sqrt{2}$ y la proyección del sólido es el disco
> $$D=\{(r,\theta):0\leq r\leq\sqrt{2},\quad 0\leq\theta\leq2\pi\}.$$
> Dentro de este disco, la superficie superior es $z=6-r^{2}$ y la inferior, $z=2+r^{2}$.
>
> **2. Expresamos el volumen en coordenadas cilíndricas.** No olvidamos el factor $r$ del Jacobiano:
> $$V=\int_{0}^{2\pi}\int_{0}^{\sqrt{2}}\int_{2+r^{2}}^{6-r^{2}}r\,dz\,dr\,d\theta
> =\int_{0}^{2\pi}\int_{0}^{\sqrt{2}}(4-2r^{2})r\,dr\,d\theta.$$
>
> **3. Integramos:**
> $$V=2\pi\int_{0}^{\sqrt{2}}(4r-2r^{3})\,dr
> =2\pi\left[2r^{2}-\frac{r^{4}}{2}\right]_{0}^{\sqrt{2}}
> =\boxed{4\pi}.$$
    

### Coordenadas Esféricas (en 3D)

Útil para esferas y conos. (Convención ISO: $\rho$ = radio, $\phi$ = ángulo polar (desde Z+), $\theta$ = ángulo azimutal (desde X+)).

- **Transformación:**
    
    - $x = \rho \sin \phi \cos \theta$
        
    - $y = \rho \sin \phi \sin \theta$
        
    - $z = \rho \cos \phi$
        
- **Relaciones útiles:** $x^2 + y^2 + z^2 = \rho^2$, $x^2 + y^2 = \rho^2 \sin^2 \phi$
    
- **Elemento de volumen (Jacobiano = $\rho^2 \sin \phi$):** $dV = \rho^2 \sin \phi \, d\rho \, d\phi \, d\theta$

> [!example] Ejemplo: volumen en coordenadas esféricas
> Calcula el volumen del sólido $W$ interior a la esfera
> $$x^{2}+y^{2}+z^{2}=2z$$
> y situado por encima del cono $z=\sqrt{x^{2}+y^{2}}$.
>
> ![calc-naut-tema04-esfericas-esfera-cono.png\|700](/img/user/imagenes/calc-naut-tema04-esfericas-esfera-cono.png)
>
> **1. Describimos el sólido en coordenadas esféricas.** La ecuación de la esfera se transforma en
> $$\rho^{2}=2\rho\cos\phi\quad\Longleftrightarrow\quad \rho=2\cos\phi,$$
> donde $\rho=0$ corresponde al origen. Por tanto, para cada dirección $(\theta,\phi)$, el radio varía entre $0$ y $2\cos\phi$.
>
> En el cono, la condición $z\geq\sqrt{x^{2}+y^{2}}$ se escribe como
> $$\rho\cos\phi\geq\rho\sin\phi
> \quad\Longleftrightarrow\quad \phi\leq\frac{\pi}{4},$$
> usando que $0\leq\phi\leq\pi/2$ en la región considerada. Como hay simetría de revolución alrededor del eje $z$, los límites son
> $$0\leq\theta\leq2\pi,\qquad
> 0\leq\phi\leq\frac{\pi}{4},\qquad
> 0\leq\rho\leq2\cos\phi.$$
>
> **2. Planteamos la integral.** Incluimos el Jacobiano $\rho^{2}\sin\phi$:
> $$V=\int_{0}^{2\pi}\int_{0}^{\pi/4}\int_{0}^{2\cos\phi}
> \rho^{2}\sin\phi\,d\rho\,d\phi\,d\theta.$$
>
> **3. Integramos primero respecto de $\rho$:**
> $$V=\int_{0}^{2\pi}\int_{0}^{\pi/4}
> \left[\frac{\rho^{3}}{3}\right]_{0}^{2\cos\phi}\sin\phi\,d\phi\,d\theta
> =\frac{8}{3}\int_{0}^{2\pi}\int_{0}^{\pi/4}
> \cos^{3}\phi\,\sin\phi\,d\phi\,d\theta.$$
>
> **4. Integramos respecto de $\phi$ y de $\theta$:**
> $$V=\frac{8}{3}\int_{0}^{2\pi}
> \left[-\frac{\cos^{4}\phi}{4}\right]_{0}^{\pi/4}d\theta
> =\frac{16\pi}{3}\left(\frac14-\frac1{16}\right)
> =\boxed{\pi}.$$

---

## Ejercicios
[[01 Calculo-Naut/apuntes/calc-naut-tema04-ej\|Enlace]].
