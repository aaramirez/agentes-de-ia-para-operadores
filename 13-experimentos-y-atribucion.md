---
titulo: "Experimentos y atribución: demostrar que el agente causó el resultado"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 13 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Experimentos y atribución: demostrar que el agente causó el resultado

*Si el churn baja después de lanzar un agente, ¿fue el agente? Este capítulo enseña a averiguarlo: un grupo de control sorteado, un análisis honesto, el tamaño de muestra que hace falta y la regla para decidir si un agente escala o se detiene.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html.

Es la reunión del comité de Fibra Ejemplo, tres meses después de encender el guardián de la retención. Ciro Bermúdez, el gerente comercial, muestra una gráfica que baja: el **churn** (*customer churn*, la tasa de clientes que se dan de baja) mensual de la base pasó de 1,5 % a 1,2 %. «El agente funciona», dice. Victoria Solís, la analista de datos comerciales, levanta la mano. «¿Y si hubiera bajado igual? Ese trimestre cerramos una falla de planta, terminó la temporada de mudanzas y la competencia subió sus precios. Para saber qué hizo el agente necesito saber qué habría pasado sin él.»

Esa pregunta, **qué habría pasado sin el agente**, es lo que en estadística se llama el **contrafactual** (*counterfactual*, lo que habría ocurrido de no haber actuado). Nadie puede verlo, porque el cliente o recibió al agente o no lo recibió. Lo único que se puede hacer es construirlo con clientes parecidos que no lo recibieron. Este capítulo enseña a construirlo bien. El agente de retención ya se conoce (capítulo 4); el modelo que dice quién tiene riesgo y quién cambia por la acción, también (capítulo 12); y el dinero que vale cada baja evitada, igual (capítulo 2). Aquí está lo que falta para atreverse a decir «esto lo causó el agente».

## Por qué sin grupo de control no hay retorno demostrable

> **Imagínalo así.** Un agricultor quiere saber si un fertilizante nuevo sirve. Lo echa en toda la huerta y a la cosecha obtiene más tomates que el año pasado. ¿Fue el fertilizante? Quizá llovió mejor, o el año pasado hubo plaga. Si en cambio parte la huerta en dos mitades parejas, abona una y deja la otra igual, ambas mitades tendrán el mismo clima, la misma plaga y el mismo agricultor. Lo que difiera entre ellas solo puede ser el fertilizante. La mitad sin abono es el **grupo de control** (*control group*): no recibe el cambio, y por eso muestra qué habría pasado.

Comparar «antes y después» falla por razones que en un operador son cotidianas:

- **Cambia todo a la vez.** La falla de planta que arreglaron, una promoción de la competencia, el fin de las vacaciones. Cualquiera de ellas mueve el churn de toda la base.
- **La estacionalidad.** Las mudanzas, los aumentos de precio y las fechas de pago hacen que el churn de marzo no sea el de diciembre.
- **La regresión a la media** (*regression to the mean*). Si se elige a los clientes de mayor riesgo en un mes malo, buena parte de ellos «mejora» al mes siguiente por sí sola, porque su mala racha era en parte azar. Un agente que actúa justo después de un pico de riesgo se lleva el crédito de una mejora que habría ocurrido de todos modos.

*Diagrama: **Por qué «antes y después» engaña.** Ilustración con churn mensual en porcentaje. Durante tres meses el churn está en 1,50 %. Al lanzar el agente (línea vertical) todo baja: el grupo de control, que no recibe al agente, llega a 1,30 %, y los tratados llegan a 1,20 %. Abajo, a la izquierda, la cuenta de «antes y después» (1,50 − 1,20 = 0,30 puntos) le atribuye al agente también lo que hizo el mercado; a la derecha, la comparación entre tratados y control (1,30 − 1,20 = 0,10 puntos) deja solo lo que el agente causó.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html#13-diagrama-2))

El **grupo de control** es entonces el instrumento que convierte «creemos que funciona» en «demostramos que funciona». Sin él, el programa no puede probar ante Finanzas que su retorno es del agente, y un programa que cuesta US$600.000 en doce meses (capítulo 16) necesita esa prueba.

### Cómo es el experimento de Fibra Ejemplo

El piloto de retención usa un diseño sencillo, el que muestra la figura. De los clientes de alto riesgo y alto valor que cumplen los pasos de elegibilidad y consentimiento del motor de decisión (capítulo 3), se toman **2.000**. Un **sorteo** (*aleatorización*, *randomization*) asigna a cada uno, por separado, al grupo de tratamiento (80 %, o sea **1.600**) o al de control (20 %, **400**). El sorteo usa una **semilla fija** (el número inicial del generador de números al azar, que permite repetir el sorteo y comprobarlo) y se guarda **antes** de empezar, con un identificador de experimento (`experiment_id`) por cliente.

*Diagrama: **El experimento de retención de Fibra Ejemplo.** De arriba hacia abajo: 2.000 clientes elegibles pasan por un sorteo con semilla fija, que deja 1.600 tratados (el guardián actúa) y 400 de control (atención de siempre, sin el agente). A los 90 días se cuentan las bajas. Entre los tratados fueron 144 de 1.600 (9,0 %) y en el control 48 de 400 (12,0 %). La diferencia, 3,0 puntos, es el uplift; aplicada a los 1.600 tratados son 48 bajas evitadas.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html#13-diagrama-1))

Tres detalles del diseño importan más de lo que parecen:

1. **El control no es «nada».** Los 400 clientes siguen recibiendo la atención de siempre: si llaman para darse de baja, Lucía o cualquier agente de la cola los atiende como hoy. Lo que el control no recibe es lo que aporta el agente. Un control que se deja sin atención mide otra cosa.
2. **Los grupos quedan fijos.** Un cliente sorteado al control se queda ahí durante el experimento aunque cambie su riesgo, llame veinte veces o pida un descuento. Quitarlo contamina la comparación.
3. **El sorteo se guarda.** Cada decisión del agente lleva el `experiment_id` y el grupo (la traza del capítulo 15 los une al caso y al pedido). Sin ese registro, nadie puede reconstruir después quién era control.

Así se mide el **uplift** (*incremento causal*, la diferencia de resultado entre tratados y control, que ya conoces del capítulo 12): 12,0 % − 9,0 % = **3,0 puntos**, y 3,0 % de 1.600 tratados son **48 bajas evitadas**. Más adelante verás qué tan firme es ese número.

## Aleatorizar por cliente, por prospecto o por zona

La pregunta de diseño es qué se sortea, la **unidad de aleatorización** (*unit of randomization*). Lo natural es el cliente, pero cada agente tiene una unidad que le conviene:

| Agente | Unidad que se sortea | Por qué |
|---|---|---|
| Guardián de la retención | Cliente (el titular de la cuenta) | La intención de baja es individual |
| Cerrador de ventas | Prospecto, después de fusionar duplicados | Una persona no debe caer en los dos grupos |
| Siguiente mejor oferta | Cliente, o manzana si hay contagio | Los vecinos comentan las ofertas |
| Recuperación de activaciones | Pedido | El problema vive en el pedido |
| Aseguramiento de ingresos | Cuenta o lote de cuentas | Un hallazgo toca una cuenta |

Dos cuidados:

**Duplicados.** En el **CRM** (*Customer Relationship Management*, gestión de relaciones con clientes) de Fibra Ejemplo, Carmen Díaz aparece como dos prospectos, `OP-10412` y `OP-10413`, porque llegó primero por un anuncio y semanas después por una búsqueda. Si el sorteo se hace por prospecto, Carmen puede quedar en tratamiento con una ficha y en control con la otra, y el agente la atenderá según cuál ficha abra. Por eso se **fusiona primero** (a la persona, no a la ficha) y se sortea después. Lo mismo con un titular que tiene varias cuentas, como Esteban Molina: una sola unidad.

**Contaminación.** Hay **contaminación** (*contamination*, o *spillover*, contagio) cuando el tratamiento llega a alguien del grupo de control. Los casos típicos: vecinos de una misma manzana de Las Acacias que se cuentan la oferta «Sube a 500»; una agente como Lucía que, al ver en pantalla el descuento que el agente dio a un cliente, se lo da por su cuenta a uno del control; dos titulares de una misma casa en grupos distintos. Cuando el contagio es probable, se sortean **zonas completas** en lugar de personas: es la **aleatorización por conglomerados** (*cluster randomization*). En Las Acacias, la manzana de 16 casas es un conglomerado natural: 32 manzanas, 16 tratadas y 16 de control.

*Diagrama: **Sortear por cliente o por zona.** A la izquierda, una manzana de Las Acacias con sus 16 casas: los clientes tratados (rosado) y de control (violeta) están mezclados, y las flechas muestran los comentarios entre vecinos que contaminan al control. A la derecha, las 32 manzanas del barrio se sortean enteras y los vecinos comparten grupo. El precio de sortear por zona está abajo: con 16 casas por manzana y una correlación de 0,05 entre vecinos (supuesto de ejemplo), el efecto de diseño es 1 + 15 × 0,05 = 1,75, y hace falta 1,75 veces la muestra.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html#13-diagrama-3))

Ese precio es el **efecto de diseño** (*design effect*): como los vecinos de una manzana se parecen, cada cliente adicional de la misma manzana aporta menos información que uno de otra zona. Por eso se sortea por zona solo cuando el contagio sería peor que la pérdida de muestra.

Un último refinamiento, que Victoria aplica siempre: el sorteo se hace **por estratos** (*stratified randomization*). Se separan los clientes por zona, plan y nivel de riesgo, y se sortea dentro de cada grupo. Así los dos grupos salen parecidos en lo que importa. Después del sorteo se verifica el **balance**: tratados y control deben tener promedios casi iguales de antigüedad, **ARPU** (*Average Revenue Per User*, ingreso medio por usuario), tickets del último mes y riesgo. Si no los tienen, se sospecha de un error en el sorteo antes de mirar un solo resultado.

## Intención de tratar como análisis principal

Aquí aparece una de las ideas menos intuitivas y más importantes del capítulo. Supón que de los 1.600 clientes sorteados al tratamiento, el agente solo logró contactar a 1.280 (un 80 %; cifra de ejemplo): los otros no contestaron, tenían el WhatsApp apagado o no dieron el consentimiento a tiempo. ¿A quién comparas con el control?

El **análisis por intención de tratar** (*intention-to-treat*, **ITT**) responde: a los **1.600**, todos, tal como fueron sorteados, hayan sido contactados o no. Es contraintuitivo, porque incluye a clientes que el agente nunca tocó, pero es el único análisis que conserva la igualdad que produjo el sorteo.

> **Imagínalo así.** Un estudio de una pastilla asigna a mil personas a tomarla y a otras mil a no tomarla. Algunas de las primeras olvidan tomarla. Si el análisis solo cuenta a quienes sí la tomaron, está comparando a las personas disciplinadas, que además cuidan su alimentación, contra todas las demás. La comparación honesta es «asignados a la pastilla» contra «asignados a nada», aunque algunos no la hayan tomado: así se mide lo que pasa en el mundo real, donde no todos cumplen.

La trampa tentadora es comparar solo a los **contactados** contra el control. Quien contesta el teléfono o responde un mensaje ya es un cliente más comprometido, y por eso se queda más. Esa comparación mezcla el efecto del agente con una diferencia previa entre los clientes, y exagera. El **efecto por exposición** (*per-protocol* o efecto sobre los contactados) sí se puede estimar, pero como análisis **secundario**, con una cuenta específica y con una condición: que el agente solo pueda influir en quienes contactó. Con los números de ejemplo, un ITT de 3,0 puntos y una exposición del 80 % darían, dividiendo, un efecto de 3,75 puntos sobre los contactados. Es un dato útil para diseñar el agente (si contacta a más gente, el efecto total sube), pero la decisión de escalar se toma con el ITT.

## Tamaño de muestra y potencia: por qué noventa días pueden no alcanzar

Un experimento pequeño puede equivocarse sin culpa de nadie, porque el azar mueve los resultados de cada grupo. Dos números gobiernan ese riesgo:

- El **nivel de confianza** (*confidence level*, usualmente 95 %): cuánto cuidado se pone en no declarar un efecto que no existe.
- La **potencia estadística** (*statistical power*, usualmente 80 %): la probabilidad de **detectar** el efecto cuando sí existe. Una potencia de 80 % significa que, si el agente de verdad baja el churn en 3,0 puntos, el experimento lo verá 8 de cada 10 veces.

La cuenta que une todo, con los dos grupos del mismo tamaño, es:

**clientes por grupo ≈ (1,96 + 0,84)² × [p₁(1 − p₁) + p₂(1 − p₂)] ÷ (p₁ − p₂)²**

donde p₁ y p₂ son las tasas de baja esperadas del control y de los tratados. El efecto aparece **al cuadrado, abajo**: si el efecto se reduce a la mitad, la muestra se cuadruplica. Y las dos tasas de baja determinan el «ruido» de arriba: cuanto más cerca del 50 %, más muestra.

Con esta fórmula, dos escenarios de Fibra Ejemplo:

- **Toda la base, un efecto pequeño.** Se quiere ver que el agente baja el churn mensual de 1,5 % a 1,4 % (la décima de punto del capítulo 2). Hacen falta unos **224.000 clientes por grupo**, más del doble de toda la base. Por eso la décima de punto no se mide con una prueba sobre todos los clientes, sino sobre un segmento donde el efecto es mayor (alto riesgo y alto valor) y después se extrapola con el modelo de cohortes del capítulo 2.
- **El segmento del piloto.** Para ver 12,0 % frente a 9,0 % hacen falta **1.633 clientes por grupo**, 3.267 en total con un reparto 50/50. El piloto tiene 2.000, repartidos 1.600 y 400. Con ese reparto, su potencia es de apenas **39 %**: si el agente funciona justo como se esperaba, el experimento lo detectaría poco más de una de cada tres veces.

¿Por qué se reparte 80/20? Porque el negocio no quiere dejar a muchos clientes sin el agente. El reparto cuesta muestra: con 80/20 harían falta unos 5.500 clientes (4.400 tratados y 1.100 de control) en lugar de 3.267. Esa es una decisión de negocio, no estadística: el comité decide cuánto está dispuesto a pagar en tiempo para tener una respuesta firme.

Y el reloj también cuenta. Si el resultado es la permanencia a **90 días**, el último cliente que entra al experimento no tiene su respuesta hasta noventa días después de entrar. Un piloto de 90 días no alcanza para ver ese resultado: solo para un **avance preliminar** con indicadores tempranos (30 y 60 días), y la respuesta firme llega unos meses después. Es un error frecuente prometerle al comité «resultados a los 90 días» sobre una métrica que se mide a 90 días del último cliente.

> **Laboratorio interactivo: Calculadora de potencia**
>
> Mueve las bajas del control, el efecto que esperas, el reparto entre tratados y control, los clientes del piloto y cuántos elegibles entran por mes. Mira la curva de potencia y cuántos clientes y cuántos meses hacen falta para ver la diferencia. Prueba bajar el efecto a la mitad.
>
> Confianza del 95 % y potencia objetivo del 80 %, con la fórmula del capítulo. El sorteo se hace por cliente. «Meses hasta la respuesta» suma el tiempo de entrada de los clientes más 3 meses de observación.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html#13-lab-1

## Medir después de instalar y de cobrar, con intervalos de confianza

Un experimento mide un resultado que debe ser **el que paga**, no el que está a mano. La regla es medir **después** del hecho económico:

| Agente | No se mide | Se mide |
|---|---|---|
| Retención | «Aceptó el descuento» | Sigue siendo cliente a 30, 60 y 90 días, con su margen |
| Ventas | «Se creó el pedido» | La alta quedó **instalada, activada y facturada**, y la primera factura se cobró |
| Siguiente mejor oferta | «Aceptó subir a 500» | Margen a 90 días, descontadas reversas y reclamos |
| Recuperación de activaciones | «Se reintentó el paso» | El pedido quedó activo y con primera factura |
| Aseguramiento de ingresos | «Se detectó una diferencia» | Lo recuperado y **cobrado**, menos lo devuelto |

Medir el pedido en lugar de la primera factura es el origen de la mayoría de los éxitos falsos: el pedido sube y, tres semanas después, la mitad se cayó por falta de puerto o de pago.

### El resultado no es un número: es un intervalo

El uplift de 3,0 puntos sale de una muestra, y otra muestra habría dado otra cifra. El **intervalo de confianza** (*confidence interval*, IC) dice entre qué valores razonables está el efecto real. Con 144 bajas en 1.600 y 48 en 400, el IC de 95 % del uplift es de **−0,5 a 6,5 puntos**. Traducido a bajas evitadas entre los tratados: **de −8 a 104**. Y a dinero, usando los US$113,40 de contribución que deja cada baja evitada (US$42 × 6 meses × 45 %): de unos −US$870 a US$11.800, con US$5.440 como mejor estimación.

*Diagrama: **El intervalo del uplift cruza el cero.** Eje horizontal en puntos de churn. A la izquierda del cero, el agente no ayuda o daña; a la derecha, baja el churn. El piloto actual (400 de control, 1.600 tratados) da 3,0 con un intervalo de −0,5 a 6,5: el cero cabe dentro. Si el piloto se amplía a 1.100 de control y 4.400 tratados y el efecto se mantiene en 3,0, el intervalo se estrecha a 0,9–5,1 y deja el cero fuera.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html#13-diagrama-4))

Esta lectura es la parte difícil de aceptar para quien quiere celebrar. El piloto **no demuestra que el agente funciona** y tampoco que no funciona. Dice que la mejor estimación es favorable (3,0 puntos), pero que con tan pocos clientes un efecto nulo o ligeramente negativo todavía es compatible con lo observado: la prueba de la diferencia da un **valor p** (*p-value*, la probabilidad de ver una diferencia así de grande por puro azar si el agente no hiciera nada) cercano a 0,09, y se acostumbra pedir menos de 0,05. La respuesta correcta no es esconder el intervalo ni declarar victoria: es ampliar el piloto.

El mismo análisis se corre en Python en la práctica siguiente.

### Práctica (en la terminal): Analiza el piloto de retención con intervalo de confianza

Vas a escribir un programa corto que calcula el uplift del piloto, su intervalo de confianza, un **remuestreo** (*bootstrap*, repetir el experimento miles de veces en la computadora con las mismas tasas para ver cuánto varía el resultado solo por azar), el valor de las bajas evitadas, los clientes que hacían falta y la decisión. Necesitas Python 3.10 o más reciente y la biblioteca `numpy`. Primero prepara un entorno virtual (una carpeta aislada para no tocar el Python del sistema):

```
# Windows (PowerShell)
python -m venv entorno
entorno\Scripts\Activate.ps1
pip install numpy

# macOS y Linux
python3 -m venv entorno
source entorno/bin/activate
pip install numpy
```

Guarda este código como `analizar_piloto.py` en esa carpeta. Los datos son los del capítulo y los supuestos de dinero están en el propio código:

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import math
import numpy as np

# Resultados del piloto del guardián de la retención (los del capítulo)
n_t, bajas_t = 1600, 144   # tratados
n_c, bajas_c = 400, 48     # control

p_t, p_c = bajas_t / n_t, bajas_c / n_c
uplift = p_c - p_t                       # puntos de churn que baja el agente
error = math.sqrt(p_c * (1 - p_c) / n_c + p_t * (1 - p_t) / n_t)
ic = (uplift - 1.96 * error, uplift + 1.96 * error)
z = uplift / error
p_valor = math.erfc(abs(z) / math.sqrt(2))   # dos colas

print(f"Bajas a 90 días: tratados {p_t:.1%}, control {p_c:.1%}")
print(f"Uplift: {uplift * 100:.1f} puntos, IC 95 %: {ic[0] * 100:.1f} a {ic[1] * 100:.1f} puntos (p = {p_valor:.3f})")
print(f"Bajas evitadas entre los tratados: {uplift * n_t:.0f} (de {ic[0] * n_t:.0f} a {ic[1] * n_t:.0f})")

# Remuestreo: repetir el experimento 10.000 veces con las mismas tasas
rng = np.random.default_rng(2026)
dif = rng.binomial(n_c, p_c, 10000) / n_c - rng.binomial(n_t, p_t, 10000) / n_t
print(f"Remuestreo: el uplift fue positivo en {np.mean(dif > 0):.1%} de las repeticiones")

# Dinero (supuestos del curso: ARPU 42, margen 45 %, 6 meses más, agente a US$1,50 por cliente tratado)
valor_por_cliente = 42 * 0.45 * 6
costo_piloto = 1.5 * n_t
print(f"Valor por baja evitada: US${valor_por_cliente:.2f}")
print(f"Costo del agente por retención (sin descuentos): US${costo_piloto / (uplift * n_t):.2f}")
print(f"Contribución atribuible: US${uplift * n_t * valor_por_cliente:,.0f} (límite bajo del IC: US${ic[0] * n_t * valor_por_cliente:,.0f})")

# ¿Cuántos clientes hacían falta para ver este efecto?
za, zb = 1.96, 0.84   # 95 % de confianza y 80 % de potencia
por_grupo = (za + zb) ** 2 * (p_c * (1 - p_c) + p_t * (1 - p_t)) / (p_c - p_t) ** 2
print(f"Clientes por grupo para 80 % de potencia con 50/50: {por_grupo:,.0f} ({2 * por_grupo:,.0f} en total)")

# Decisión
if ic[0] > 0 and uplift * n_t * valor_por_cliente > costo_piloto:
    print("Decisión: ESCALAR")
elif uplift > 0:
    print("Decisión: AMPLIAR EL PILOTO (señal positiva, pero el intervalo incluye el cero)")
else:
    print("Decisión: DETENER")
```

```
# Windows, macOS y Linux
python analizar_piloto.py
```

1. Ejecútalo y anota el intervalo y la decisión.
2. Cambia `n_c, bajas_c = 400, 48` por `1100, 132` y `n_t, bajas_t = 1600, 144` por `4400, 396`: son las mismas tasas (12,0 % y 9,0 %) con el piloto ampliado. Vuelve a ejecutar.
3. Vuelve a los datos originales y cambia solo las bajas de los tratados a `160`.

**Qué observar:** con el piloto original, el intervalo va de −0,5 a 6,5 puntos y la decisión es ampliar; el límite bajo del dinero es negativo. Con el piloto ampliado y las mismas tasas, el intervalo se estrecha y queda por encima de cero: la decisión pasa a escalar sin que cambie el efecto, solo la cantidad de evidencia. En el paso 3 (160 bajas, 10,0 %), el uplift es de 2,0 puntos y el intervalo cruza el cero con claridad. El costo del agente (US$1,50 por cliente tratado, o sea US$2.400 en el piloto original, unos US$50 por retención efectiva: el costo del agente solo, sin los descuentos que se otorgan; con ellos, el costo por retención del capítulo 2 es de US$86), el ARPU, el margen y los seis meses son los supuestos del escenario del curso. Al terminar, borra la carpeta `entorno`.

## Las trampas que inflan un experimento

Un experimento bien sorteado todavía se puede arruinar al ejecutarlo. Las cuatro trampas más comunes:

**1. Tratar solo a los fáciles.** El equipo, con buena intención, elige para el agente a los clientes «con los que sí se puede»: los que ya muestran interés o los que parecen a punto de quedarse. Los fáciles son justamente los que se habrían quedado igual, y el control, formado por los demás, sale peor. La diferencia se infla sin que el agente haya hecho nada. El sorteo existe para quitarle esa decisión al equipo.

> **Laboratorio interactivo: Elegir a los fáciles**
>
> Compara un piloto aleatorio con uno en el que el equipo elige a quién tratar. Sube el porcentaje de tratados que escoge el equipo entre los clientes de menor riesgo y mira cuánto se infla la diferencia, cuántas bajas evitadas se le atribuirían al agente y cuántas causó de verdad.
>
> Los 2.000 clientes del piloto tienen un riesgo de baja a 90 días entre 3 % y 30 % (12 % en promedio). Los «fáciles» son los de menor riesgo: se iban a quedar igual. El efecto real se reparte proporcionalmente: con 25 % baja de 12,0 % a 9,0 %, como en el capítulo.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html#13-lab-2

**2. Cambiar los grupos a mitad de camino.** Un cliente del control se queja y alguien lo «pasa» al tratamiento; el equipo ve que el agente va mal y saca del tratamiento a los casos difíciles. Cada movimiento rompe la igualdad del sorteo. Si un cliente de control necesita ayuda urgente, se le atiende por el canal normal y se **sigue contando como control**.

**3. Mirar cada semana y parar cuando sale bien.** Con muestras que crecen, el resultado sube y baja. Si se revisa todos los días y se detiene el experimento el día en que el intervalo deja de cruzar el cero, la probabilidad de declarar un efecto que no existe se multiplica. La regla es fijar antes la **fecha de lectura** (o el tamaño final) y respetarla; los métodos de lectura intermedia existen, pero se planean desde el diseño.

**4. Medir mal la exposición.** Si el registro de «quién fue contactado» sale del sistema de mensajería y no del registro del propio agente, faltarán casos o se contarán dos veces. Por eso cada acción del agente pasa por la puerta de herramientas y deja un registro con el cliente, el grupo y el `experiment_id` (capítulo 10): la exposición se lee de ahí. Una regla emparentada: no medir muchas cosas y cantar victoria en la que salió bien. Se declara antes **una** métrica principal.

Una quinta trampa es de contabilidad: no se cuenta dos veces el mismo beneficio entre dos agentes (el cliente retenido que además sube de plan, capítulo 2). Cada beneficio se asigna a un agente en la metodología que aprueba Finanzas.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región lanzó un agente de ofertas y, a los dos meses, su informe mostraba que el ingreso medio por cliente de quienes recibieron la oferta había subido casi un 4 %. El equipo festejó. Cuando Finanzas pidió el mismo número para un grupo de clientes parecidos que no la recibieron, casi toda la subida estaba también ahí: un ajuste de precios que había entrado ese mes. El efecto del agente, bien medido, era una fracción pequeña de lo informado, y todavía con un intervalo que incluía el cero. El programa no se canceló: se ajustó el agente y se repitió la prueba con un grupo de control sorteado antes de empezar.

## El criterio para escalar

El momento más peligroso de un piloto es el día en que se mira el resultado, porque entonces cualquiera encuentra una razón para decidir lo que ya quería. Por eso el criterio se **fija antes** y por escrito. En Fibra Ejemplo, la regla tiene tres preguntas, en este orden:

1. **Seguridad.** ¿Hubo incidentes críticos? Se cuentan, entre otros, una escritura sin autorización, una operación duplicada que llegó a facturarse o un dato personal mostrado a quien no debía (capítulos 14 y 15). Un solo incidente de esos detiene la decisión: es **rojo**.
2. **Evidencia.** ¿El intervalo de confianza del uplift económico queda por encima de cero? Si no, pero el efecto estimado es positivo, la decisión es **amarilla**: ampliar el piloto con el mismo control y la misma regla. Si el efecto es cero o negativo, **rojo**.
3. **Dinero.** ¿El costo por resultado (por retención efectiva, por alta activada, por pedido recuperado) es menor que el valor atribuible? Si sí, **verde**: se escala. Si no, rojo.

*Diagrama: **El criterio para escalar, en tres preguntas.** A la izquierda, de arriba abajo, las tres preguntas: seguridad, evidencia y dinero. Cada «no» o «sí» desvía a la derecha: un incidente crítico lleva a rojo (detener o rediseñar); un intervalo que cruza el cero con efecto positivo lleva a amarillo (ampliar el piloto con el mismo control); y solo si la evidencia es sólida y el costo por resultado es menor que el valor atribuible se llega a verde (escalar). Abajo, el piloto de retención de Fibra Ejemplo: sin incidentes, uplift de 3,0 puntos con intervalo de −0,5 a 6,5, es decir, amarillo.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/13-experimentos-y-atribucion.html#13-diagrama-5))

Con esa regla, el piloto de retención de Fibra Ejemplo es **amarillo**. No es una mala noticia: es la respuesta honesta. El comité decide ampliar el experimento hasta unos 3.300 clientes balanceados (o 5.500 con el reparto 80/20), sin cambiar el agente ni el sorteo, y volver a mirar en la fecha fijada. Si el efecto de 3,0 puntos se mantiene, el intervalo quedará por encima de cero y el agente pasa a verde, con el siguiente paso de autonomía y más tráfico. Quién hace qué: Victoria analiza y presenta, Ciro decide con el comité, la gerencia de finanzas aprueba la metodología y los números atribuidos, e Irene firma que no hubo incidentes de seguridad.

> **En la práctica.** Antes de lanzar cualquier piloto, Victoria completa una **ficha de experimento** de una página y la firma Finanzas: la hipótesis («el agente reduce las bajas a 90 días de los clientes de alto riesgo y alto valor»); la unidad que se sortea y cómo se fusionan duplicados; el reparto y la semilla; la métrica principal y la ventana (permanencia a 90 días); el tamaño de muestra y la potencia; la fecha de lectura; los incidentes que detienen el piloto; y la regla verde, amarilla y roja. Con esa ficha escrita antes, el día del resultado nadie discute la regla: solo se aplica.

### Pruébate

- **¿Por qué «el churn bajó después de lanzar el agente» no prueba que el agente funcione?**
  Respuesta: Porque cambian otras cosas a la vez (planta, estacionalidad, competencia) y porque los clientes elegidos por su riesgo mejoran solos en parte (regresión a la media). Solo un grupo de control sorteado muestra qué habría pasado sin el agente.
- **En el experimento de Fibra Ejemplo hubo 144 bajas en 1.600 tratados y 48 en 400 de control. ¿Cuál es el uplift y cuántas bajas evitó el agente entre los tratados?**
  Respuesta: 9,0 % frente a 12,0 %: un uplift de 3,0 puntos, que aplicado a 1.600 tratados son 48 bajas evitadas.
- **De los 1.600 tratados solo se contactó a 1.280. ¿A quiénes se compara con el control en el análisis principal?**
  Respuesta: A los 1.600, tal como fueron sorteados (intención de tratar). Comparar solo a los contactados mezcla el efecto del agente con el mayor compromiso de quien contesta.
- **¿Por qué el intervalo de −0,5 a 6,5 puntos lleva a «ampliar el piloto» y no a «escalar» ni a «detener»?**
  Respuesta: Porque el efecto estimado es positivo pero el intervalo incluye el cero: con tan pocos clientes un efecto nulo es todavía compatible con lo observado. Detener tampoco, porque lo más probable es un efecto favorable; se necesita más muestra.
- **¿Qué pasa con la muestra que hace falta si el efecto que esperas se reduce a la mitad?**
  Respuesta: Se cuadruplica, porque el efecto aparece al cuadrado en el denominador.
- **Un equipo elige para el agente a los clientes «con los que sí se puede». ¿Qué pasa con el resultado?**
  Respuesta: Se infla: los elegidos se habrían quedado de todos modos y el control queda con los clientes más difíciles, así que la diferencia mezcla el efecto del agente con la elección.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es exactamente un valor p y por qué no es la probabilidad de que el agente no funcione?
   Pista: busca «qué es el valor p» y «declaración de la ASA sobre valores p».
2. ¿Qué es la correlación intraclase y cómo se estima para saber el efecto de diseño de un sorteo por zonas?
   Pista: busca «intraclass correlation cluster randomized trial».
3. ¿Qué métodos existen para mirar un experimento antes de la fecha final sin inflar el error?
   Pista: busca «sequential testing» y «alpha spending».
4. ¿Qué es CUPED y cómo reduce el tamaño de muestra usando datos de antes del experimento?
   Pista: busca «CUPED variance reduction».
5. ¿Qué significa «remuestrear» (*bootstrap*) y cuándo es mejor que la fórmula del intervalo?
   Pista: busca «bootstrap confidence interval».

### Para saber más

- [Calculadora de tamaño de muestra para pruebas A/B de Evan Miller (inglés)](https://www.evanmiller.org/ab-testing/sample-size.html) · herramienta
- [Tamaño de la muestra, capítulo 8 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) · lectura
- [Experimentos A/B, capítulo 12 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) · lectura
- [Análisis por intención de tratar (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Intention-to-treat_analysis) · lectura
