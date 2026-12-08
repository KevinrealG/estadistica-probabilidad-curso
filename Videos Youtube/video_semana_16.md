# binomial partes 1

# Video: La Distribución Binomial (Características, Fórmula y Atajos)

### Escena 1: El Gancho — De Cien Monedas a Dos Parámetros

* **[VISUAL - Manim]:** Sobre un fondo azul medianoche oscuro (`#0B1020`), reaparece la cuadrícula de cien monedas del video anterior. Las secuencias posibles se multiplican hasta formar el número $2^{100}$, que desborda la pantalla. La imagen se detiene y las monedas se reordenan en grupos según el número de caras; un contador destaca que solo interesa $X$, la cantidad de caras. La multitud de secuencias se transforma en una gráfica de barras y aparecen, uno a uno, los símbolos $n$ y $p$. El título se ilumina: *"LA DISTRIBUCIÓN BINOMIAL"*.
* **[AUDIO - Locutor]:** "Si lanzamos cien monedas, hay $2^{100}$ secuencias posibles: enumerarlas una por una sería impráctico. Pero si solo queremos saber cuántas caras aparecen, no necesitamos describir cada secuencia por separado. Podemos contar los éxitos y usar un modelo que resume sus probabilidades con dos datos: el número de lanzamientos y la probabilidad de cara. Ese modelo es la distribución binomial. Veamos cuándo se puede aplicar y cómo usar sus fórmulas."

### Escena 2: Fundamentos — El Ensayo de Bernoulli y sus Condiciones

* **[VISUAL - Manim]:** En el centro aparece una esfera etiquetada *"Ensayo de Bernoulli"*, que se divide en dos caminos: *"Éxito (1), probabilidad $p$"* y *"Fracaso (0), probabilidad $1-p$"*. La esfera se replica en una fila de $n$ ensayos. Cuatro tarjetas aparecen en pantalla: `1. Dos resultados posibles`, `2. Número fijo de ensayos`, `3. Ensayos independientes` y `4. Probabilidad de éxito constante`. Las tarjetas convergen en $X \sim \operatorname{Bin}(n,p)$; se destacan $n$ y $p$ como parámetros.
* **[AUDIO - Locutor]:** "La base de la binomial es el ensayo de Bernoulli: una prueba con dos resultados posibles, que llamaremos éxito y fracaso. El éxito ocurre con probabilidad $p$ y el fracaso con probabilidad $1-p$. Contamos cuántos éxitos hay al repetir la prueba. Para que el modelo binomial sea adecuado, necesitamos un número fijo de ensayos, que cada ensayo tenga solo esos dos resultados, que los ensayos sean independientes y que la probabilidad de éxito se mantenga igual. Si se cumplen estas condiciones, escribimos $X \sim \operatorname{Bin}(n,p)$: $n$ es el número de ensayos y $p$ la probabilidad de éxito en cada uno."

### Escena 3: La Función de Masa — Probabilidad de Exactamente $k$ Éxitos

* **[VISUAL - Manim]:** Se presenta la fórmula $P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$. Cada factor se ilumina por turno: $p^k$ acompaña a $k$ resultados exitosos; $(1-p)^{n-k}$ acompaña a los fracasos restantes; y $\binom{n}{k}$ muestra las distintas posiciones que pueden ocupar los éxitos entre los $n$ ensayos. Como ejemplo, cuatro ensayos se representan mediante secuencias ordenadas; las secuencias con dos éxitos se agrupan y la expresión $\binom{4}{2}p^2(1-p)^2$ aparece junto a ellas. Al final se dibuja la PMF como barras para $k=0,1,\ldots,n$.
* **[AUDIO - Locutor]:** "La función de masa binomial calcula la probabilidad de obtener exactamente $k$ éxitos en $n$ ensayos. La fórmula es $P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$. El término $p^k$ representa la probabilidad de los $k$ éxitos, y $(1-p)^{n-k}$ la de los fracasos restantes. El coeficiente combinatorio $\binom{n}{k}$ cuenta cuántas posiciones distintas pueden ocupar esos éxitos. Por ejemplo, con cuatro ensayos, obtener exactamente dos éxitos tiene probabilidad $\binom{4}{2}p^2(1-p)^2$. Así incorporamos todas las secuencias posibles que contienen dos éxitos."

### Escena 4: Media y Varianza — Resúmenes Directos

* **[VISUAL - Manim]:** En pantalla aparecen las expresiones generales de esperanza y varianza de una variable discreta y se transforman en $E[X]=\mu=np$ y $\operatorname{Var}(X)=\sigma^2=np(1-p)$. Debajo se muestra $\sigma=\sqrt{np(1-p)}$. Una tarjeta retoma el ejemplo de tres monedas justas: $n=3$, $p=0.5$; las sustituciones conducen a $E[X]=1.5$, $\operatorname{Var}(X)=0.75$ y $\sigma\approx0.87$. Una sucesión de muchos experimentos ilustra el promedio acercándose a $1.5$, mientras cada resultado individual sigue siendo entero.
* **[AUDIO - Locutor]:** "La distribución binomial también tiene fórmulas directas para resumir sus resultados. La esperanza es $np$ y la varianza es $np(1-p)$; la desviación estándar es la raíz cuadrada de esa varianza. Para tres lanzamientos de una moneda justa, $n=3$ y $p=0.5$. Entonces, la esperanza es $1.5$ caras y la varianza es $0.75$ caras al cuadrado. La esperanza describe el promedio a largo plazo, no el resultado de un lanzamiento individual: en cada experimento obtenemos cero, una, dos o tres caras."

### Escena 5: Aplicaciones — Comprobar si el Modelo Encaja

* **[VISUAL - Manim]:** Aparecen tres tarjetas: control de calidad con una muestra fija de piezas y la etiqueta *"pieza defectuosa: sí/no"*; visitas a una tienda digital con *"compra: sí/no"*; y pacientes en un estudio con *"respuesta: sí/no"*. En cada tarjeta se resaltan las condiciones de aplicación: cantidad fija, independencia y probabilidad de éxito constante. Cuando una condición no se cumple, la tarjeta muestra una advertencia y el rótulo *"revisar el modelo"*.
* **[AUDIO - Locutor]:** "La binomial puede ayudar en control de calidad, marketing o investigación cuando contamos éxitos en un número fijo de pruebas. Por ejemplo, podríamos contar cuántas piezas de un lote presentan un defecto, cuántos visitantes realizan una compra o cuántos participantes responden a un tratamiento. Pero no basta con que las respuestas sean de sí o no: también debemos justificar la independencia y una probabilidad de éxito constante. Si, por ejemplo, las compras dependen unas de otras o la probabilidad cambia entre ensayos, puede ser necesario otro modelo."

### Escena 6: Cierre y Conexión al Siguiente Video

* **[VISUAL - Manim]:** Las tarjetas se convierten en una pizarra con los campos `n`, `p` y `k`. La fórmula binomial se completa para un ejemplo aún sin resolver y, a su lado, aparecen $E[X]=np$ y $\operatorname{Var}(X)=np(1-p)$. Abajo se lee *"PRÓXIMO VIDEO: Ejercicio Aplicado de Distribución Binomial y Valor Esperado"*, junto a una animación minimalista de suscripción.
* **[AUDIO - Locutor]:** "En este video vimos las condiciones de la distribución binomial, aprendimos qué representan $n$ y $p$, y usamos la fórmula para calcular la probabilidad de obtener exactamente $k$ éxitos. También encontramos rápidamente la esperanza y la varianza. En el próximo video resolveremos un ejercicio completo, paso a paso, para identificar los parámetros, calcular probabilidades e interpretar el valor esperado. Si te resultó útil, suscríbete y nos vemos en el ejercicio práctico."

# binomial parte 2
# resumen de todas