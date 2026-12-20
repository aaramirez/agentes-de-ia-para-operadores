---
titulo: "Cuánto cuesta y cuánto debe devolver: la economía del programa"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 16 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuánto cuesta y cuánto debe devolver: la economía del programa

*Un programa de agentes se aprueba con una cuenta, no con una demostración. Este capítulo arma esa cuenta para Fibra Ejemplo: las partidas, lo que cuesta operar cada mes, el costo por resultado, la regla simple de viabilidad y por qué la respuesta honesta no es una cifra sino una probabilidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html.

Ciro Bermúdez, el gerente comercial, llega a la reunión del comité con una presentación bonita. Los cinco agentes, la plataforma, la hoja de ruta de doce meses. La gerencia de finanzas escucha hasta la diapositiva diez y hace dos preguntas, siempre las mismas: «¿Cuánto cuesta?» y «¿Cuándo lo recupero?». Ciro tiene la primera respuesta, US$600.000, y duda con la segunda. Fernando, el gerente de tecnología, agrega que la factura de cada mes no es cero cuando el proyecto termina. Y alguien pregunta lo que casi nadie se atreve a preguntar: «¿Y si no funciona como dicen?».

Este capítulo responde esas tres preguntas con números del escenario de Fibra Ejemplo, que son **supuestos del curso para planificar, no cotizaciones ni promesas**: 100.000 clientes, ARPU (*Average Revenue Per User*, ingreso medio por usuario) de US$42 al mes y un margen de contribución del 45 %. El resto del curso muestra qué hace cada agente; aquí se muestra cuánto cuesta que lo haga y con qué probabilidad se paga.

## Las partidas: qué se compra y qué no

> **Imagínalo así.** Piensa en remodelar una casa. Hay una parte que no se ve y sirve a todos los cuartos: la instalación eléctrica, la plomería, los cimientos. Después viene cada cuarto, con su propio costo. Y al final, un colchón para lo que aparece cuando abren la pared. Un programa de agentes tiene la misma forma: una plataforma que usan todos, cinco «cuartos» (los agentes) y una contingencia.

Este es el presupuesto de implementación del programa completo, en doce meses, con un equipo de implementación mixto:

| Partida | US$ |
|---|---|
| Plataforma, integraciones, identidad y observabilidad | 150.000 |
| Guardián de la retención | 80.000 |
| Cerrador de ventas | 95.000 |
| Siguiente mejor oferta | 50.000 |
| Recuperación de activaciones | 75.000 |
| Aseguramiento de ingresos | 70.000 |
| **Subtotal** | **520.000** |
| Contingencia de unos 15 % | 78.000 |
| **Total de referencia** | **598.000**, redondeado a **600.000** |

*Diagrama: **El presupuesto de US$600.000 por partidas.** Cada barra es una partida. La parte rosada es lo que se gasta ya en los primeros 90 días, el **MVP** (*Minimum Viable Product*, producto mínimo viable): una parte de la plataforma, los agentes de retención y de venta y una reserva. El MVP de US$180.000 está incluido en el total, no se suma a él.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-diagrama-1))

Tres cosas conviene entender de la tabla. La primera es que **el MVP de 90 días, US$180.000, es una etapa del programa y no un costo aparte**: se gasta en la plataforma mínima (80.000), en la versión inicial de los agentes de retención y de venta (40.000 cada uno) y en una reserva de 20.000. Quien suma 180.000 más 600.000 está contando dos veces.

La segunda es que la plataforma pesa más que cualquier agente, y es la razón de ser del curso: se paga una vez y la usan los cinco (capítulo 1). Cada agente que se agrega después cuesta menos que el primero, porque ya tiene la identidad, la puerta de herramientas, las trazas y la evaluación.

La tercera es la lista de lo que **no está incluido**, que es donde nacen los sobrecostos si nadie la mira:

- licencias del **CRM** (*Customer Relationship Management*, gestión de relaciones con clientes) y de otros sistemas que ya existen;
- los canales de terceros (por ejemplo, el costo por conversación de un proveedor de mensajería);
- obra nueva de fibra: abrir Los Robles es una decisión de red, no del programa;
- impuestos;
- el costo de las ofertas comerciales mismas, es decir, los descuentos que se regalen;
- reemplazos grandes de sistemas heredados, como un **BSS** (*Business Support Systems*, sistemas de soporte del negocio, donde viven los precios y las facturas) que no tiene **APIs** (*Application Programming Interfaces*, interfaces de programación: la forma en que un programa le pide algo a otro) de escritura (capítulo 17).

Si una de esas partidas resulta ser necesaria, va al presupuesto aparte con su dueño. Por eso el presupuesto dice «de referencia»: la cifra firme sale del descubrimiento técnico y financiero de las primeras semanas.

## La operación mensual: lo que se paga cada mes, también cuando nadie lo mira

Un programa no termina cuando el último agente está en producción. Hay una factura mensual que no se apaga. Con el programa escalado, la estimación es de **US$25.000 al mes**:

*Diagrama: **La operación mensual: US$25.000.** Siete partidas. Las rosadas (modelos de lenguaje, mensajería y voz, revisión humana, registros y evaluación) son variables: suben cuando aumentan las interacciones. Las verdes (alojamiento y soporte) son casi fijas: se pagan aunque nadie use los agentes.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-diagrama-2))

- **Modelos de lenguaje (US$6.000):** lo que se paga por el consumo de los modelos, en fichas (*tokens*, trozos de texto que el modelo lee y escribe). Crece con la longitud del contexto, y por eso el capítulo 11 insiste en un contexto mínimo.
- **Mensajería y voz (US$5.000):** los mensajes de WhatsApp o **SMS** (*Short Message Service*, servicio de mensajes cortos de texto) y los minutos de voz. La voz es la más cara y la que más se dispara si el agente llama por teléfono.
- **Alojamiento y bases de datos (US$4.000):** los servidores, las colas, el almacenamiento y las bases de datos de la plataforma.
- **Soporte especializado (US$3.000):** las horas del equipo que mantiene la plataforma.
- **Revisión humana (US$2.500):** el tiempo que Mónica y otros supervisores dedican a los casos difíciles, las excepciones de descuento y las muestras de calidad (capítulo 15).
- **Registros y observabilidad (US$2.500):** las trazas, los tableros y las alertas.
- **Evaluación y pruebas (US$2.000):** correr la suite en cada cambio y mantener los casos de prueba.

La división entre fijo y variable importa más de lo que parece. Del total, unos US$7.000 son casi fijos (alojamiento y soporte) y unos US$18.000 son variables. Con 36.000 interacciones al mes (retención, venta, oferta y los demás), lo variable cuesta cerca de **US$0,50 por interacción**. Ese número se vuelve una palanca: si la voz o la revisión humana duplican el costo por interacción, la operación sube de 25.000 a 43.000 al mes. Por eso el costo por interacción se mide desde el primer piloto y no se deja para cuando la factura llegue.

## El costo unitario: cuánto cuesta cada resultado

> **Imagínalo así.** Un taxi se evalúa por lo que cuesta cada viaje, no por lo que gasta al año. Dos taxis con el mismo gasto mensual pueden ser uno excelente y otro malo, según cuántos viajes hagan. El costo de un agente se juzga igual: por resultado conseguido, no por factura.

Los resultados de los agentes son distintos entre sí, y cada uno tiene su costo unitario:

- **Costo por retención incremental** = costo variable del agente en el período ÷ retenciones incrementales, es decir, las que se logran *además* de las que habrían ocurrido sin el agente (la diferencia contra el grupo de control del capítulo 13).
- **Costo por venta activada incremental** = costo variable ÷ altas instaladas, activadas y facturadas que el agente agrega.
- **Costo por pedido recuperado** = costo variable ÷ pedidos atascados que se destraban gracias al agente.

Con las cifras del escenario, a plena adopción:

| Agente | Resultado al mes | Costo variable | Costo por resultado |
|---|---|---|---|
| Retención | 180 bajas evitadas (6.000 tratados × 3,0 puntos de uplift) | US$9.000 (6.000 × 1,50) | US$50,00 (sin descuentos) |
| Ventas | 90 altas incrementales activadas | US$6.000 | US$66,67 |
| Activaciones | 90 pedidos recuperados | US$500 | US$5,56 |

Un aviso sobre la fila de retención: los 3,0 puntos de uplift son el valor que midió el piloto, con un intervalo de confianza de −0,5 a 6,5 puntos y una potencia de apenas 39 % (capítulo 13). Es una estimación, todavía no demostrada: el MVP ampliado la confirmará o no, y todo lo que sigue depende de ella.

Los números por sí solos no dicen si es mucho o poco; hay que ponerlos al lado de lo que vale cada resultado. Una baja evitada vale, según la convención del curso, que el cliente se quede seis meses más: 42 dólares de ARPU por seis meses son US$252 de ingreso y, con el margen del 45 %, **US$113,40 de contribución**. Retener a un cliente cuesta US$50 de agente, **sin descuentos** (US$1,50 por cada cliente tratado, entre modelos, mensajería y revisión), así que sobra margen, pero **antes del descuento**. Con los descuentos incluidos, el costo por retención efectiva del capítulo 2 es de US$86: los US$50 del agente más unos US$36 de descuento por cada baja evitada (6.480 ÷ 180). Y el descuento se cuenta aparte, con las reglas del capítulo 3: si el 2 % de los tratados lo recibe, son 120 clientes al mes, y el 20 % durante seis meses sobre un Hogar 500 (US$45) cuesta US$9 al mes, US$54 por cliente, unos US$6.480 al mes en total. Es una de las razones de la frase del capítulo 4: el descuento es la última herramienta, no la primera. En ventas, el costo por alta incremental, US$66,67 (US$6.000 al mes entre 90 altas), es el **CAC incremental** (*Customer Acquisition Cost*, costo de adquisición de un cliente) del capítulo 2; contra los US$113,40 de contribución a seis meses de cada alta sigue habiendo margen, y mucho más si el cliente se queda más de seis meses.

Dos advertencias sobre el costo unitario. Primera: lo anterior es **costo variable**, el de la decisión de «¿conviene un resultado más?». Para decidir si el programa se paga hay que usar el **costo cargado**, que reparte también lo fijo y la inversión, como en la regla de la sección siguiente. Segunda: el costo de un resultado solo se calcula bien con un grupo de control. Sin él se divide el costo entre todos los clientes que «se quedaron», incluidos los que se habrían quedado de todos modos, y el costo unitario sale optimista.

## La regla simple de viabilidad: cuánta contribución hace falta cada mes

Antes de modelar nada, el comité necesita una cuenta que se haga con papel y lápiz. Para recuperar la inversión en un plazo dado y, además, pagar la operación de cada mes, se necesita esta contribución mensual:

**contribución mínima al mes = inversión ÷ plazo en meses + operación mensual**

Con los números de Fibra Ejemplo y un plazo de 24 meses:

**600.000 ÷ 24 + 25.000 = 25.000 + 25.000 = US$50.000 al mes.**

Es decir, el programa debe aportar **US$50.000 al mes de contribución incremental**, medida contra el grupo de control. Los 25.000 de operación son los de adopción plena: la parte variable (US$18.000) escala con la adopción y, con el 75 % del caso base, sería de unos 13.500. La regla simple usa los 25.000 completos para quedar del lado prudente; el modelo del flujo de caja de la sección siguiente usa 7.000 + 18.000 × adopción. Por eso la regla y el modelo no dan exactamente lo mismo. El plazo cambia mucho el resultado:

| Plazo para recuperar | Contribución mínima al mes |
|---|---|
| 12 meses | US$75.000 |
| 18 meses | US$58.333 |
| 24 meses | US$50.000 |
| 36 meses | US$41.667 |

*Diagrama: **La contribución que hace falta según el plazo.** La curva naranja baja a medida que el plazo se alarga: 75.000 al mes para recuperar en un año, 50.000 en dos y 41.667 en tres. Las dos líneas horizontales son el potencial del programa en este escenario: 72.000 al mes con adopción plena y 54.000 con una adopción del 75 %. La curva queda por debajo del potencial solo si el plazo es de unos dos años o más.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-diagrama-3))

Para saber si 50.000 es mucho, conviene traducirlo a unidades conocidas. Cada décima de punto de churn evitada vale US$11.340 de contribución al mes (capítulo 2), así que 50.000 equivalen a unas **cuatro décimas y media de punto de churn**, si todo viniera de retención. O dicho de otra forma, es el 2,6 % de los US$1,89 millones de contribución mensual de Fibra Ejemplo. El programa no vive solo de retención, y de ahí sale el potencial de 72.000 al mes que usa la gráfica: la suma de lo que se espera de los cinco agentes cuando están a plena adopción.

| Agente | Cuenta del potencial (supuesto del curso) | US$ al mes |
|---|---|---|
| Retención | 180 bajas evitadas × 113,40 | 20.412 |
| Descuentos de retención | 2 % de los 6.000 tratados = 120 clientes × 54 | −6.480 |
| Ventas | 90 altas incrementales × 113,40 | 10.206 |
| Siguiente mejor oferta | 400 subidas de plan × 40,50 (15 dólares más de ARPU × 45 % × 6 meses) + 200 Wi-Fi en malla × 21,60 | 20.520 |
| Activaciones | 90 pedidos recuperados × 113,40 | 10.206 |
| Aseguramiento de ingresos | ingreso recuperado y cobrado | 17.000 |
| **Total** |  | **≈ 72.000** |

Todas las filas usan la misma convención de seis meses, a propósito: es conservadora, porque un cliente que se queda dura más, y es la misma para todos, para no favorecer a un agente con una cuenta más generosa. No se multiplica por doce (capítulo 2).

Mira cómo se mueve la exigencia con tus propios números: si la inversión crece, el gasto mensual sube o el plazo se acorta, y cuándo el programa deja de ser alcanzable aun con adopción plena.

> **Laboratorio interactivo: Calculadora de viabilidad**
>
> Mueve la inversión, el gasto mensual y el plazo objetivo. Mira la contribución mínima que debe lograr el programa cada mes, qué fracción del potencial representa y cuántas décimas de punto de churn serían si todo viniera de retención.
>
> Contribución mínima = inversión ÷ plazo + gasto mensual. El potencial de 72.000 al mes es el supuesto del curso para los cinco agentes a plena adopción (ver el cuadro de este capítulo); 54.000 es el mismo potencial con 75 % de adopción. La décima de punto de churn vale US$11.340 al mes (capítulo 2).
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-lab-1

La regla es un filtro, no una aprobación. Si la cifra mínima supera el potencial, el programa no sale; si queda por debajo, todavía falta saber **cuándo** llega la contribución y **con qué probabilidad**. De eso tratan las dos secciones que siguen.

## El periodo de recuperación, el flujo de caja y el valor presente neto

La regla simple supone que toda la inversión está hecha el primer día y que la contribución llega completa desde el primer mes. En la vida real no pasa ninguna de las dos cosas. La inversión se gasta a lo largo del año, los agentes entran en producción por etapas y la contribución se construye con una **rampa** (*ramp-up*): empieza en cero, sube y recién después llega al potencial.

El **periodo de recuperación** (*payback*) es el mes en el que lo acumulado del flujo de caja mensual deja de ser negativo. El **flujo de caja** (*cash flow*) es, mes a mes, lo que entra menos lo que sale. Con el modelo del curso (la inversión de 600.000 repartida en los meses 1 a 12, la contribución que arranca en el mes 4 y llega al potencial en el mes 12, una adopción del 75 % y la operación escalada), la curva acumulada es esta:

*Diagrama: **El flujo de caja acumulado del caso base.** La curva baja mientras se invierte y toca su punto más profundo, unos US$433.000 por debajo de cero, en el mes 12, cuando termina la inversión. Desde ahí sube y cruza el cero en el mes 25. La línea gris marca el fin de la inversión (mes 12); la naranja, el objetivo de recuperarla 24 meses después (mes 36).* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-diagrama-4))

En el caso base, la inversión se recupera en el **mes 25** desde el inicio, 13 meses después de que termina la construcción, dentro del objetivo de 24. A los 36 meses, el flujo acumulado es de unos US$371.000 a favor. Fíjate en lo que muestra la curva y la regla simple no muestra: **el valle**. Hay un momento, hacia el mes 12, en que la empresa tiene gastados unos 433.000 dólares netos que todavía no volvieron. Quien decide necesita saber que ese valle existe, porque es la caja que hay que tener.

El **valor presente neto** (*VPN*, *Net Present Value*, NPV; en español se dice también **VAN**, valor actual neto) agrega una idea más: un dólar que llega dentro de dos años vale menos que un dólar de hoy, porque podría haberse invertido o porque la espera tiene un costo. Cada flujo futuro se divide entre (1 + tasa) elevado al número de meses. Con una tasa de 1 % mensual, unos 12,7 % al año, el VAN del caso base a 36 meses es de unos **US$221.000**, bastante menos que los 371.000 de la suma sin descontar. La diferencia es el costo de esperar.

La regla simple no reemplaza a ninguno de los dos. Sirve para saber si hay que seguir mirando; el flujo de caja con rampa dice cuándo se recupera y cuánta caja hace falta, y el VAN compara el programa con otros usos del dinero. Cómo se calculan y cuándo se confía en ellos está en [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html), el curso de referencia para el VAN y la **TIR** (*internal rate of return*, IRR, tasa interna de retorno: la tasa de descuento con la que el VAN daría cero).

## Las sensibilidades: qué mueve la respuesta y cuánto

Un solo caso base engaña. Ningún número del modelo es seguro, así que se pregunta qué pasa si cada uno resulta distinto. Los factores que se mueven siempre en un programa de agentes son nueve: la adopción por canal, los clientes elegibles, el uplift real frente al grupo de control, el margen del producto, los descuentos y la permanencia posterior, el costo de la voz, de la mensajería y de los modelos, la tasa de errores, el costo de las integraciones y la rampa. La figura mueve siete de ellos, uno por uno, y mide cuánto cambia el mes de recuperación.

*Diagrama: **Qué tanto pesa cada factor.** Un diagrama de tornado: cada barra mueve un solo factor entre un valor malo (derecha, naranja) y uno bueno (izquierda, verde) y mide cuántos meses tarda en recuperarse la inversión. La línea vertical es el caso base (mes 25). Las barras más largas son los factores que más hay que cuidar: el uplift real, que si queda en 0,6 del esperado la recuperación se va al mes 58, y después los clientes elegibles, el costo por interacción y la adopción.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-diagrama-5))

Tres lecturas de la figura. Primero, **el uplift real es el factor dominante**: no se conoce hasta medirlo con un grupo de control, y por eso el experimento del capítulo 13 vale más que cualquier otra mejora del plan. Segundo, **la adopción y los clientes elegibles** pesan casi lo mismo, y los controla la gestión del cambio (capítulo 17): un agente que los supervisores no usan no rinde, por bueno que sea. Tercero, **la rampa pesa poco**: acelerar un par de meses la puesta en marcha importa menos que acertar con el efecto.

## Presentar una distribución y la probabilidad de recuperar la inversión

Una tabla con muchas sensibilidades todavía deja una pregunta sin respuesta: ¿cuál es la probabilidad de que el programa se recupere? Para contestarla se deja de usar un solo valor por factor y se usa un rango. Para cada factor se fija un mínimo, un máximo y el valor más probable (una **distribución triangular**, *triangular distribution*, que solo pide esos tres datos), y se hace un **sorteo** de combinaciones: en cada uno se toma un valor de cada factor, se simula el flujo de caja y se anota el mes de recuperación. Se repite diez mil veces. Es el método de **Monte Carlo**, y la forma de pasar de «el caso base da 25» a «de cada diez futuros posibles, esto pasa en tantos».

*Diagrama: **El mes de recuperación en 10.000 futuros posibles.** Cada barra cuenta cuántos sorteos terminaron en esos meses. Las verdes son los futuros que se recuperan dentro del objetivo, el mes 36; las naranjas, los que no. Solo unos cuatro de cada diez futuros llegan a tiempo; la mediana está hacia el mes 40 y uno de cada cuatro no recupera la inversión en cinco años.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-diagrama-6))

Es el resultado que más desconcierta a quien lo ve por primera vez. El caso base recupera en 25 meses, la regla simple dice «sí» (el potencial a 75 % de adopción, 54.000, supera los 50.000 que hacen falta), y sin embargo **la probabilidad de recuperar en el plazo es de apenas un 42 %**. La razón es que el caso base es optimista frente al conjunto de futuros posibles: el uplift real, por ejemplo, tiene mucho más margen para salir peor que para salir mejor, y lo que sale peor pesa más. Un número puntual no puede decir eso; una distribución sí.

La presentación al comité cambia de forma. En lugar de «el programa se paga en 25 meses», se dice:

- «Con los supuestos de hoy, hay un 42 % de probabilidad de recuperar la inversión en el plazo y un 25 % de no recuperarla en cinco años.»
- «Lo que más mueve esa probabilidad es el uplift real, que el MVP va a medir.»
- «Si el MVP confirma un uplift entre 0,8 y 1,2 del esperado, con 1,0 como lo más probable, la probabilidad sube a cerca del 70 % y la de no recuperarla baja al 3 %.»

Eso último es el verdadero valor del MVP de US$180.000: **comprar información**. No se gasta para recuperar el dinero, sino para saber cuánto vale seguir. Y un MVP con grupos pequeños suele dar un resultado prometedor y no concluyente: entonces se amplía el piloto antes de liberar el resto, en lugar de dar el efecto por demostrado. Si el uplift medido es bajo, el comité puede detener el programa habiendo gastado 180.000 y no 600.000. Es la lógica de «cada agente nuevo se gana con resultados verificados» (capítulo 17).

> **Laboratorio interactivo: Escenarios**
>
> Mueve el valor más probable del uplift, de la adopción, del costo por interacción y de la rampa. Mira cómo cambia la distribución del mes de recuperación y la probabilidad de lograrlo en el plazo. Con «Otra tanda de sorteos» comprueba que la probabilidad se mueve poco entre una tanda y otra: lo que la mueve de verdad son los supuestos.
>
> Cada sorteo toma un uplift, una adopción, un costo y una rampa de una distribución triangular (mínimo, más probable, máximo) y simula el flujo de caja mes a mes: inversión repartida en los meses 1 a 12, contribución a plena adopción de US$72.000 y operación de US$7.000 fijos más US$18.000 variables a plena adopción. La práctica de Python usa el mismo modelo con 10.000 sorteos.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/16-economia-del-programa.html#16-lab-2

La práctica siguiente hace lo mismo con Python y diez mil sorteos, y deja ver el modelo completo en pocas líneas.

### Práctica (en la terminal): Simula la probabilidad de recuperar la inversión

Vas a correr el modelo del capítulo con NumPy, la biblioteca de cálculo numérico de Python, usando una semilla fija para que todos obtengan los mismos resultados. Además de la probabilidad, imprime los **percentiles** (*percentiles*) P10, P50 y P90: el mes en que ya se habría recuperado la inversión en el 10 %, el 50 % (la mediana) y el 90 % de los futuros sorteados; el valor 61 significa que no se recuperó en cinco años. Necesitas Python 3.9 o más reciente y conexión para instalar NumPy.

```
# Windows (PowerShell)
python -m venv entorno
entorno\Scripts\Activate.ps1

# macOS y Linux
python3 -m venv entorno
source entorno/bin/activate
```

```
python -m pip install numpy
```

Guarda este código en un archivo llamado `viabilidad.py`:

```
import numpy as np

INVERSION = 600_000      # US$, repartida en los meses 1 a 12
G = 72_000               # contribucion bruta al mes a plena adopcion, en regimen
FIJO, VARIABLE = 7_000, 18_000   # operacion mensual escalada: US$25.000
OBJETIVO = 36            # 12 meses de construccion + 24 de plazo

def recuperacion(adopcion, uplift, costo_int, rampa, meses=60):
    """Mes en que el flujo acumulado llega a cero (61 si nunca)."""
    acum = 0.0
    for m in range(1, meses + 1):
        r = min(max((m - 3) / rampa, 0), 1)            # la rampa arranca en el mes 4
        ingreso = G * adopcion * uplift * r
        operacion = r * (FIJO + VARIABLE * (costo_int / 0.50) * adopcion)
        acum += ingreso - operacion - (INVERSION / 12 if m <= 12 else 0)
        if acum >= 0:
            return m
    return meses + 1

print("Regla simple:", round(INVERSION / 24 + 25_000), "US$ al mes")
print("Caso base (adopcion 75 %, uplift 1,0, US$0,50, rampa 9):", recuperacion(0.75, 1.0, 0.50, 9), "meses")

rng = np.random.default_rng(2026)          # semilla fija: todos obtienen lo mismo
N = 10_000
meses = []
for _ in range(N):
    uplift = rng.triangular(0.4, 0.9, 1.3)       # uplift real frente al esperado: minimo, mas probable, maximo
    adopcion = rng.triangular(0.4, 0.7, 0.95)    # adopcion
    costo = rng.triangular(0.3, 0.5, 1.2)        # costo por interaccion (US$)
    rampa = rng.triangular(6, 9, 15)             # meses hasta la plena operacion
    meses.append(recuperacion(adopcion, uplift, costo, rampa))
meses = np.array(meses)

print("P10, P50, P90 (meses):", np.percentile(meses, [10, 50, 90]))
print(f"Probabilidad de recuperar la inversion en {OBJETIVO} meses: {(meses <= OBJETIVO).mean():.1%}")
print(f"Probabilidad de no recuperarla en cinco anos: {(meses > 60).mean():.1%}")
```

```
python viabilidad.py
```

1. Anota la probabilidad de recuperar la inversión en 36 meses (debe salir alrededor del 42 %) y la de no recuperarla en cinco años (alrededor del 25 %).
2. Cambia la línea del uplift a `rng.triangular(0.8, 1.0, 1.2)`, que es lo que pasaría si el MVP confirmara un efecto cercano al esperado, y corre otra vez.
3. Vuelve al uplift original y cambia `INVERSION` a 450_000: la probabilidad de recuperar en 36 meses sube a cerca de 60 %. Después devuelve `INVERSION` a 600_000 y cambia `G` a 60_000 (cada cambio se prueba por separado, no se acumulan): la probabilidad cae a cerca de 18 % y la de no recuperarla en cinco años sube a casi 48 %.
4. Cambia `default_rng(2026)` por otra semilla y mira cuánto se mueve el resultado.

**Qué observar:** al estrechar el rango del uplift, la probabilidad sube a cerca de 70 %, frente a cerca de 60 % al bajar la inversión en 150.000 dólares: lo que vale es reducir la incertidumbre del efecto, y eso lo hace el experimento. Con otra semilla el resultado cambia en uno o dos puntos y no más: con diez mil sorteos la respuesta es estable. Al terminar, escribe `deactivate` y puedes borrar la carpeta `entorno`.

> **Un caso real.** Un operador FTTH de la región presentó su programa de agentes con un periodo de recuperación de 14 meses. Salió de un caso base en el que todos los supuestos se cumplían a la vez: adopción alta desde el primer mes, el mejor efecto observado en una prueba corta y costos mínimos. Al año, la adopción había llegado a la mitad, el efecto medido con grupo de control fue un tercio del esperado y los costos de mensajería duplicaron la previsión. Ninguno de los tres era un escenario extremo; juntos, la recuperación se fue más allá de los tres años. En el siguiente ciclo, el comité pidió que cada propuesta trajera la distribución y la probabilidad, además del caso base, y que el primer piloto estuviera diseñado para medir el efecto real antes de liberar el resto del dinero.

> **En la práctica.** Cuando alguien te pida «el retorno del programa», contesta con tres cosas y en este orden. La primera, la regla simple: «hace falta una contribución de US$50.000 al mes». La segunda, el flujo con el valle: «hay que sostener unos 433.000 dólares netos antes de empezar a recuperar». La tercera, la probabilidad: «con lo que sabemos hoy, 42 %; si el MVP ampliado confirma un efecto entre 0,8 y 1,2 del esperado, cerca de 70 %; y si lo desmiente, detenemos el programa habiendo gastado 180.000». Una cifra sola, sin su probabilidad, es una promesa que alguien tendrá que cumplir.

### Pruébate

- **¿Por qué el MVP de US$180.000 no se suma a los US$600.000 del programa?**
  Respuesta: Porque es la primera etapa del mismo programa: se gasta en la plataforma mínima y en las versiones iniciales de retención y venta, que ya están dentro de las partidas del total.
- **Con una inversión de US$600.000, una operación de US$25.000 al mes y un plazo de 18 meses, ¿qué contribución mensual hace falta?**
  Respuesta: 600.000 ÷ 18 + 25.000 = 33.333 + 25.000 = unos US$58.333 al mes.
- **¿Qué diferencia hay entre el costo variable por resultado y el costo cargado?**
  Respuesta: El variable solo incluye lo que crece con cada interacción y sirve para decidir si un resultado más conviene; el cargado reparte además lo fijo y la inversión y sirve para decidir si el programa se paga.
- **¿Por qué un VAN de US$221.000 es menor que un flujo acumulado de US$371.000 en el mismo caso?**
  Respuesta: Porque el VAN descuenta cada flujo futuro: el dinero que llega más tarde vale menos, y la diferencia es el costo de esperar.
- **La regla simple dice que el programa es viable y la simulación da un 42 % de probabilidad. ¿Se contradicen?**
  Respuesta: No. La regla compara el caso base con el mínimo necesario; la simulación mira todos los futuros posibles, donde los supuestos pueden salir peor que en el caso base.
- **¿Qué factor pesa más en el tornado y qué lo reduce?**
  Respuesta: El uplift real frente al grupo de control; se reduce midiéndolo con el experimento del MVP.
- **¿Por qué se dice que el MVP «compra información»?**
  Respuesta: Porque su principal valor no es recuperar su costo sino estrechar la incertidumbre del uplift real, que permite al comité seguir, ajustar o detener el programa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué una distribución triangular es una buena primera aproximación cuando hay pocos datos, y qué alternativas existen (por ejemplo, la distribución PERT)?
   Pista: busca «triangular vs PERT distribution project estimation».
2. ¿De dónde viene el nombre «Monte Carlo» y quiénes lo usaron primero?
   Pista: busca «método de Monte Carlo Ulam von Neumann historia».
3. ¿Qué es la tasa interna de retorno (TIR) y en qué casos puede engañar?
   Pista: busca «TIR múltiples soluciones flujos no convencionales».
4. ¿Qué diferencia hay entre un gasto de inversión (CAPEX) y un gasto operativo (OPEX), y por qué cambia cómo se presenta a Finanzas?
   Pista: busca «CAPEX vs OPEX diferencia contable».
5. ¿Qué es la tasa de descuento de una empresa y cómo se elige?
   Pista: busca «costo promedio ponderado de capital WACC».

### Para saber más

- [Finanzas: valor del dinero en el tiempo, VAN y flujos de caja (temario del curso)](https://aaramirez.github.io/finanzas/temario.html) · curso
- [Árboles de valor: escenarios y atribución](https://aaramirez.github.io/arboles-de-valor/11-escenarios-y-atribucion.html) · curso
- [Analítica de datos para el negocio: pruebas A/B desde cero](https://aaramirez.github.io/analitica-de-negocio/temario.html) · curso
- [Periodo de recuperación (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Payback_period) · lectura
- [Valor presente neto (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Net_present_value) · lectura
- [NumPy: generador de números aleatorios y distribución triangular (inglés)](https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.triangular.html) · herramienta
