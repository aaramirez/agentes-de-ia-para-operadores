---
titulo: "La siguiente mejor oferta: más margen por cliente sin vender de más"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 06 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La siguiente mejor oferta: más margen por cliente sin vender de más

*Ofrecerle a cada cliente lo que de verdad necesita, en el momento en que lo necesita, y comprobar contra quienes no recibieron la oferta que el ingreso extra fue del agente y no de la suerte. Este capítulo recorre al agente que lo hace y los límites que lo vuelven seguro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html.

El jueves 12 de noviembre, a las 10:00, Fibra Ejemplo lanzó la campaña «Sube a 500» para el segmento de Hogar 200: 92 cuentas. A 74 se les mandó un WhatsApp con la oferta de pasar de 200 a 500 megas por US$ 15 más al mes, sin costo de cambio y el mismo día. Las otras 18, sorteadas, quedaron como grupo de control y no recibieron nada. Elena Paredes, la primera clienta de Las Acacias, estaba entre las 74. Contestó «sí» el domingo 15 a las 20:30 y su plan pasó a 500.

Al final de la campaña, 10 de las 74 habían subido; en el control, 1 de 18. La campaña parecía una buena noticia, y sin embargo dejó tres preguntas incómodas. Primera: 22 de esas 92 cuentas tenían un motivo para no recibir la oferta ese día (13 en mora, 8 cuentas nuevas y 2 con un caso de servicio abierto; una cuenta cae en dos reglas). Segunda: el grupo que de verdad usaba mucho Internet y tenía el plan chico eran unos 12 clientes; Elena, con unos 700 GB al mes, tenía un uso medio. Tercera: 10 de 74 contra 1 de 18 parece una diferencia grande, pero ¿cuánto de esa diferencia era de la campaña y cuánto, casualidad?

La **siguiente mejor oferta** (*Next Best Offer*, NBO; en el sistema, `agente-oferta`) es el agente que contesta esas tres preguntas. Elige para cada cliente lo que de verdad le sirve, se abstiene cuando no hay nada que ofrecer y se juzga por el margen que causa. Este capítulo describe cómo lo hace.

## Qué es la siguiente mejor oferta y en qué se diferencia de una campaña masiva

Una **campaña masiva** (*mass campaign*) decide primero qué vender y después busca a quién mandárselo. La NBO invierte el orden: mira al cliente, descubre qué necesita y recién entonces busca en el catálogo qué le sirve. A veces la respuesta es una oferta; muchas veces, ninguna.

> **Imagínalo así.** Piensa en una zapatería. Una campaña masiva es repartir el mismo volante por todo el barrio: «zapatos deportivos, 20 % de descuento». Algunos entran, la mayoría tira el volante y a unos pocos los molesta. La NBO es el vendedor que mira tus zapatos cuando entras: si los tienes gastados, te muestra un modelo parecido; si acabas de comprar unos, no te ofrece nada y te pregunta cómo te van. El vendedor atento vende menos pares por visita y más por cliente, porque nadie sale con unos zapatos que no necesitaba.

La diferencia se ve en cuatro cosas: a quién se le habla, qué se le ofrece, cuándo y cómo se mide.

*Diagrama: **Campaña masiva frente a siguiente mejor oferta.** Cuatro filas (a quién, qué se ofrece, cuándo y cómo se mide) y dos columnas. A la izquierda, en naranja, la campaña «Sube a 500» de noviembre: un segmento fijo de 92 cuentas de Hogar 200, la misma oferta, el mismo día y una medición por quién contestó «sí» (10 de 74 tratados y 1 de 18 de control). A la derecha, en rosa, la NBO: cada cliente según sus señales, la oferta que resuelve su necesidad o ninguna, en el momento en que aparece la señal, y una medición por margen causal contra un grupo de control. Al pie, el dato que desató la discusión: 22 de las 92 cuentas tenían un motivo para no recibir la oferta.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html#06-diagrama-1))

Una campaña no es mala por ser masiva: las de televisión y de recuperación de este año también se midieron contra un grupo de control. Lo que la NBO agrega es **continuidad y contexto**: el **CRM** (*Customer Relationship Management*, el sistema que guarda a cada cliente y su historia) sabe que en abril hubo un reclamo de factura, el **ACS** (*Auto Configuration Server*, servidor que gestiona a distancia el equipo de la casa) sabe que el Wi-Fi del segundo piso no llega y el **BSS** (*Business Support Systems*, sistemas de catálogo, pedidos y facturación) sabe que la promoción termina en diciembre, y el agente junta todo eso antes de hablar. La versión sencilla de la idea, con reglas y **propensión** (*propensity*, la probabilidad estimada de que un cliente acepte una oferta), ya aparece en el [capítulo 19 de «Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html); aquí se le agregan los límites, la verificación y la medición causal.

## Las señales: de qué se entera el agente

El agente no adivina qué quiere un cliente: reacciona a **señales** (*signals*), hechos que los sistemas ya registran. Cada señal viene de un sistema distinto y apunta a una necesidad distinta.

| Señal | De dónde sale | Qué suele indicar | Trampa |
|---|---|---|---|
| Capacidad que no alcanza | Registros de uso de la sesión y consumo en el BSS | El plan se queda corto en las horas de más uso | Confundirla con un Wi-Fi lento |
| Wi-Fi insuficiente | El ACS, que gestiona a distancia el equipo de la casa | Señal débil en un cuarto, muchas reconexiones | Un canal congestionado no es falta de cobertura |
| Consumo sostenido | Uso mensual de los últimos meses | Más de 1.000 GB al mes durante tres meses: el segmento de «gran consumo» | Un mes alto por una visita familiar no es sostenido |
| Mudanza | Una orden de traslado en el CRM o el **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones: la red y sus órdenes) | Casa nueva: otra cobertura, otra caja, quizá otra necesidad | La factibilidad cambia con el domicilio |
| Renovación | El BSS: fin de promoción o de permanencia | El cliente decide si sigue | Ofrecer un descuento que baja el **ARPU** (*Average Revenue Per User*, ingreso medio por usuario) sin necesidad |
| Llamadas entrantes | El CRM y la telefonía de Contacto Uno | La persona ya está hablando: puede pedir algo | Vender justo cuando llama por una falla |

Carmen Díaz, por ejemplo, se muda en diciembre a Los Pinos: eso es una señal, porque el domicilio nuevo cambia la caja, el puerto y quizá la distribución del Wi-Fi. Una señal no es una orden de vender: es una razón para que el agente **pregunte** qué necesita este cliente hoy. Sin señal, el agente no tiene nada que decir.

*Diagrama: **De la señal a la oferta.** Seis filas; cada una va de izquierda a derecha: la señal con el sistema de donde sale, la necesidad que indica y la oferta posible. El consumo sostenido lleva a subir a Hogar 500; el Wi-Fi insuficiente, a Wi-Fi en malla; una llamada con una petición concreta, a lo que pidió si es elegible; una mudanza, a revisar plan y Wi-Fi en la casa nueva; una renovación, a un plan ajustado al uso. La última fila, en naranja, es la excepción: con una falla abierta o una mora no es el momento y no hay oferta.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html#06-diagrama-2))

## El proceso: siete pasos de la señal a la verificación

Cuando aparece una señal, el agente recorre siempre el mismo camino. La figura lo muestra con la herramienta de cada paso (el capítulo 10 explica cómo se diseñan esas herramientas) y con lo que pasa si el paso falla.

*Diagrama: **Los siete pasos de la NBO.** De arriba hacia abajo: contexto del cliente (qué tiene y qué consume), necesidad (qué hay detrás de la señal), catálogo y elegibilidad (qué puede recibir), margen incremental (si deja margen después del descuento), frecuencia de contacto (si toca hablarle hoy y por qué canal), propuesta (una oferta clara con precio de catálogo) y verificación posterior (que el servicio y la factura queden como se ofreció). A la derecha de cada paso, qué ocurre si falla: se descarta, se espera o no se insiste.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html#06-diagrama-3))

Dos de los pasos merecen una explicación. El **margen incremental** (*incremental margin*) es lo que la oferta agrega al margen del operador **por encima de lo que habría ganado sin ofrecerla**: el aumento mensual de ingreso, por el margen de contribución, menos descuentos y costos. En el escenario del curso el margen de contribución es del 45 %, así que pasar de Hogar 200 a Hogar 500 (+US$ 15) deja unos US$ 6,75 al mes. A seis meses son US$ 40,50 (15 × 6 × 0,45); el Wi-Fi en malla, US$ 21,60. Esa cuenta es por periodo: el capítulo 2 explica por qué no se multiplica por doce, y el CRM usa una regla más simple (probabilidad × aumento × 12 meses) que aquí se deja atrás.

La **frecuencia de contacto** (*contact frequency*) es la política que dice cada cuánto se puede hablar con un cliente, por qué canal y con qué permiso. La define el motor de decisión comercial del capítulo 3; la NBO solo la obedece. Es la que habría dejado fuera a esos 22 clientes de noviembre.

## Los productos de Fibra Ejemplo: qué se puede ofrecer y cuándo no

El catálogo es corto, y por eso el agente puede ser preciso. Estas son las ofertas con sus precios, el margen incremental que dejan (con el 45 % del escenario del curso, que Finanzas ajusta por producto) y la señal que las justifica.

| Oferta | Suma al mes | Margen incremental | Se ofrece cuando | No se ofrece si |
|---|---|---|---|---|
| Subir de Hogar 200 a Hogar 500 | +US$ 15 | US$ 6,75 | Consumo sostenido y el plan se queda corto | La lentitud es del Wi-Fi, falta capacidad o la **ONT** (*Optical Network Terminal*, el equipo que recibe la fibra en la casa) no soporta 500 |
| **Wi-Fi en malla** (*mesh Wi-Fi*: varios puntos que cubren toda la casa como una sola red) | +US$ 8 | US$ 3,60 | El diagnóstico confirma falta de cobertura Wi-Fi | El problema es de la red, del canal o del equipo |
| TV, con decodificador incluido | +US$ 12 | US$ 5,40 | El cliente preguntó o la pidió | Tiene mora o un caso abierto |
| IP fija (*fixed IP*, una dirección de Internet que no cambia) | +US$ 10 | US$ 4,50 | El cliente la necesita para un servicio propio | No hay señal: es casi siempre de uso empresarial |

La campaña «Sube a 500» es la oferta de la primera fila: sin costo de cambio y con efecto el mismo día. El de Sofía, la clienta del capítulo 11 de «ONT» cuyo Wi-Fi no alcanza hasta su cuarto, es el caso de la segunda. Si el diagnóstico del ACS muestra que su señal llega débil al piso de arriba, el Wi-Fi en malla resuelve algo real. Si en cambio muestra un canal saturado por los vecinos, no hace falta vender nada: se corrige a distancia con un ajuste de canal (el [capítulo 10 de «Gestión remota de equipos»](https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html) muestra cómo). Vender una malla en ese caso sería una venta inútil, y a los pocos días vendría el reclamo.

## Los límites: cuándo el agente no ofrece nada

Un agente de ofertas es seguro por lo que **no hace**. Estas son sus reglas de abstención, todas verificables:

- **No sube el plan donde falta capacidad.** El enlace de subida de la `OLT-NORTE-3` (la **OLT**, *Optical Line Terminal*, terminal de línea óptica, es el equipo de la central que atiende a un grupo de casas) llegó al 96 % un lunes a las 21:40 y su percentil 95 (*95th percentile*, p95: el valor que se supera solo el 5 % del tiempo) en la hora pico era del 91 %. Hasta que entre el segundo enlace (el cambio `CHG-1187`), subirle el plan a un cliente de esa OLT empeoraría la experiencia de todos. El agente consulta el uso real del enlace y, en el ejemplo del curso, no ofrece mejoras sobre un p95 del 85 %.
- **No vende algo incompatible.** Una ONT con puertos de 100 Mbps no puede entregar 500 Mbps por cable aunque el plan lo permita. Antes hay que cambiar el equipo, y eso es una orden de campo, no una oferta.
- **No ofrece en mal momento.** Héctor Salinas, después de la falla del lunes (caso `CS-20455`), no necesita una oferta: necesita que le arreglen el servicio. Un caso abierto, una mora o una suspensión cortan la oferta; de ellos se ocupan el guardián de la retención y la cobranza.
- **No usa datos sensibles para personalizar.** Salud, creencias, origen, orientación o situación económica, y tampoco los que se deduzcan de lo que la persona hace en Internet. La personalización usa lo que el cliente contrató y cómo usa el servicio, no quién es.
- **No insiste.** Un «no» se registra. Más de una oferta por contacto, o una oferta nueva a las pocas semanas, deja de ser personalización y se vuelve acoso.

El agente tampoco decide por su cuenta si un cliente puede recibir una oferta: eso lo resuelve el motor de decisión del capítulo 3 con reglas deterministas. El modelo de lenguaje interpreta la conversación; las reglas dicen qué está permitido.

Prueba los límites con siete clientes de Fibra Ejemplo y mira qué oferta propone el agente y qué descarta.

> **Laboratorio interactivo: Oferta para cada casa**
>
> Elige un cliente con su consumo y su diagnóstico de Wi-Fi. Mira qué ofertas sobreviven y cuál elige el agente por su margen incremental. Cambia el diagnóstico de Wi-Fi, retira el permiso, acerca los días desde la última oferta a cero o sube el uso del enlace de la OLT, y mira qué oferta se cae y por qué.
>
> Reglas de ejemplo: gran consumo es más de 1.000 GB al mes; la política de contacto pide 30 días entre ofertas; un enlace con p95 sobre el 85 % se considera sin holgura; el margen incremental es el aumento mensual × 45 %. Son supuestos del curso.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html#06-lab-1

## Por qué un ARPU que sube no prueba nada sin un grupo de control

El ARPU de los clientes que recibieron la oferta sube. El tablero lo celebra. Pero ¿cuánto de esa subida es del agente? En cualquier mes, algunos clientes de Hogar 200 pasan a Hogar 500 sin que nadie se lo ofrezca: estrenaron un televisor 4K, empezaron a trabajar desde la casa o un vecino se los recomendó. Eso es lo que habría pasado igual.

La única manera honesta de separar las dos cosas es el **grupo de control** (*control group*): una parte de los clientes elegibles, sorteada, que no recibe la oferta. La diferencia entre lo que pasa con los tratados y lo que pasa con el control es el **efecto causal** de la oferta (el capítulo 13 explica el diseño del experimento y el capítulo 12, cómo un modelo de **uplift** (*uplift modeling*, modelo de incremento) estima ese efecto para cada cliente).

Con un ejemplo de 3.000 clientes elegibles de Hogar 200, 2.400 tratados y 600 de control, y las tasas del laboratorio:

- Entre los tratados, el 14 % sube a Hogar 500: un aumento de ARPU de 0,14 × US$ 15 = **US$ 2,10** por cliente tratado. Es lo que ve el tablero.
- Entre el control, sin oferta, el 6 % sube igual: US$ 0,90 por cliente.
- Lo que se le puede atribuir a la oferta es la diferencia, **US$ 1,20**, o el 57 % de lo que se ve.

Además hay que pensar en el azar. Con 600 clientes en el control, la tasa del 6 % tiene un margen de error, y la diferencia de 8 puntos, un **intervalo de confianza** (*confidence interval*) que dice entre qué valores puede estar el efecto verdadero. En noviembre, «Sube a 500» tuvo una diferencia parecida (13,5 % contra 5,5 %: 1 de 18 es 5,56 % y el laboratorio lo redondea al medio punto), pero con 74 tratados y 18 de control, y su intervalo incluía el cero: con tan pocos clientes, esa diferencia podía ser pura casualidad. Con 2.400 y 600 el mismo efecto ya se distingue del azar. Es lo esperable: más clientes dan más certeza (el capítulo 13 lo mide con la **potencia estadística**, *statistical power*, la probabilidad de detectar un efecto real cuando existe).

> **Laboratorio interactivo: ARPU bruto o efecto causal**
>
> Mueve cuántos tratados y cuántos clientes de control suben de plan, y el tamaño del grupo de control. Mira cuánto de la subida de ARPU se le puede atribuir a la oferta y si el intervalo de confianza incluye el cero. Prueba dos botones: «Sin efecto», donde el control sube igual que los tratados, y «Como noviembre», con los tamaños reales de esa campaña.
>
> Se parte de 3.000 clientes elegibles de Hogar 200: los que no están en el control reciben la oferta. Cada cliente que sube suma US$ 15 al mes; el margen es el 45 % del escenario del curso. El intervalo es el aproximado del 95 % para una diferencia de proporciones.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html#06-lab-2

### Práctica (en la terminal): Separar el efecto de la oferta con datos simulados

Vas a simular un experimento con 3.000 clientes, sortear un grupo de control del 20 %, y calcular el aumento de ARPU que ve un tablero frente al que se le puede atribuir a la oferta, con su intervalo de confianza. Solo necesitas Python 3 y su biblioteca estándar. Guarda este código en un archivo llamado `oferta.py`:

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import random
from math import sqrt

random.seed(7)
N, N_CONTROL = 3000, 600
SUBE = 15.0          # US$ al mes que suma pasar de Hogar 200 a Hogar 500
MARGEN = 0.45        # margen de contribución del programa
P_CON_OFERTA, P_SIN_OFERTA = 0.14, 0.06   # supuestos que generan los datos

clientes = list(range(N))
random.shuffle(clientes)
control = set(clientes[:N_CONTROL])

subieron_t = subieron_c = 0
for c in range(N):
    if c in control:
        subieron_c += random.random() < P_SIN_OFERTA
    else:
        subieron_t += random.random() < P_CON_OFERTA

n_t = N - N_CONTROL
p_t, p_c = subieron_t / n_t, subieron_c / N_CONTROL
arpu_bruto = p_t * SUBE            # lo que ve un tablero sin control
arpu_causal = (p_t - p_c) * SUBE   # lo que se le puede atribuir a la oferta
error = sqrt(p_t * (1 - p_t) / n_t + p_c * (1 - p_c) / N_CONTROL)
bajo, alto = (p_t - p_c - 1.96 * error), (p_t - p_c + 1.96 * error)

print(f"Tratados: {subieron_t} de {n_t} subieron ({p_t:.1%})")
print(f"Control:  {subieron_c} de {N_CONTROL} subieron ({p_c:.1%})")
print(f"Subida de ARPU por cliente tratado, sin control:  US$ {arpu_bruto:.2f}")
print(f"Subida de ARPU atribuible a la oferta:            US$ {arpu_causal:.2f}")
print(f"Parte atribuible: {arpu_causal / arpu_bruto:.0%}")
print(f"Diferencia de tasas: {p_t - p_c:.1%}  (intervalo de confianza del 95 %: {bajo:.1%} a {alto:.1%})")
print(f"Contribución mensual atribuible: US$ {n_t * arpu_causal * MARGEN:,.0f}")
```

```
# Windows
python oferta.py

# macOS y Linux
python3 oferta.py
```

1. Corre el programa y anota las siete líneas.
2. Cambia `P_SIN_OFERTA` a `0.14`, el mismo valor que con oferta, y corre otra vez: la oferta no hace nada, pero el tablero sigue viendo el mismo ARPU.
3. Vuelve a `0.06` y cambia `N_CONTROL` a `60`. Compara el ancho del intervalo.

**Qué observar:** con la semilla 7, suben 356 de 2.400 tratados (14,8 %) y 33 de 600 del control (5,5 %). El tablero ve US$ 2,23 por cliente, pero solo US$ 1,40 son atribuibles (63 %), con un intervalo de 7,0 a 11,6 puntos y unos US$ 1.512 de contribución mensual. En el paso 2, la parte atribuible cae a un 15 % y el intervalo (de −0,9 a 5,2 puntos) incluye el cero: sin diferencia con el control, el aumento bruto no probaba nada. En el paso 3, con solo 60 clientes de control el intervalo se ensancha a más del doble. Como los datos son aleatorios, otra semilla da cifras parecidas, no idénticas.

## Reversas, reclamos y devoluciones: el costo escondido de vender de más

El efecto causal todavía no es la ganancia. Una venta que se deshace o que genera un reclamo cuesta dinero y reputación. Hay cuatro costos que el tablero de ARPU no ve:

- **Reversa** (*reversal*): el cliente vuelve al plan anterior a los 30 o 90 días porque no notó la diferencia o porque se le pasó el entusiasmo. En el ejemplo, el 20 % de los que subieron por la oferta.
- **Reclamo** (*complaint*): «no autoricé este cargo», «me dijeron que costaba menos». Un reclamo cuesta una llamada, a veces una visita y casi siempre una mala impresión.
- **Devolución** (*refund*): una nota de crédito por un cargo que se reconoce como indebido. Es dinero que sale y, además, una señal de que la oferta se explicó mal.
- **Baja por mala experiencia**: la que ya combate el guardián de la retención (capítulo 4). Un cliente al que se le vendió de más y no mejoró su servicio es un candidato a irse.

Con los valores del laboratorio, el camino del ARPU bruto al margen neto queda así, por cada cliente tratado y por mes.

*Diagrama: **De la subida bruta al margen neto.** Siete barras en cascada, en dólares al mes por cliente tratado. La primera, el ARPU bruto de los tratados: 2,10. Le sigue, en naranja, lo que pasa sin la oferta (0,90) y queda el efecto atribuible: 1,20. El costo variable del 55 % lo reduce a un margen incremental de 0,54. Las reversas del 20 % restan 0,11 y dejan un margen neto de 0,43. De los 2,10 que parecían, quedan 0,43 por cliente al mes.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/06-siguiente-mejor-oferta.html#06-diagrama-4))

Para 2.400 clientes tratados son unos US$ 1.037 de margen neto al mes, frente a los US$ 5.040 de ARPU bruto que se veían en el tablero (2.400 × 2,10). La diferencia es la que separa a un agente que parece útil de uno que lo es, y por eso sus indicadores son el **ARPU neto de descuentos**, la tasa de aceptación, las reversas a 30 y 90 días, los reclamos por venta, las devoluciones y el **valor de vida del cliente incremental** (*CLV*, *customer lifetime value*), que el capítulo 12 define. La regla de servicio de este agente es la misma que la del resto: cero ofertas sin permiso y cero cambios de producto sin autorización registrada (capítulo 15).

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región lanzó una campaña de mejora de plan con un descuento atractivo y la dio por exitosa porque el ARPU de los clientes tratados subió dos meses seguidos. A los cuatro meses, la mitad de los que habían aceptado había vuelto a su plan anterior y los reclamos por «cargos no reconocidos» se habían duplicado en ese grupo. Cuando por fin pusieron un grupo de control, vieron que casi la mitad de las mejoras habrían ocurrido igual, así que la campaña regalaba descuento a clientes que ya iban a subir. Cambiaron la regla: ofertas solo con señal de necesidad, sin descuento donde no hacía falta y con medición contra un control desde el primer día.

> **En la práctica.** Para Lucía, en la cola de Fibra Ejemplo, el agente funciona como copiloto: cuando un cliente llama por otra cosa, el agente le muestra en pantalla una sola oferta, con su motivo («consumo sostenido, enlace con holgura») y con lo que debe decir para no exagerar. Si no hay señal, no muestra nada, y esa pantalla en blanco es una buena noticia: Lucía puede dedicar la llamada a resolver lo que el cliente pidió. Un copiloto que sugiere una oferta en cada llamada se ignora en una semana.

### Pruébate

- **¿Qué diferencia hay entre una campaña masiva y la siguiente mejor oferta?**
  Respuesta: La campaña elige primero la oferta y busca a quién mandársela; la NBO mira primero la señal y la necesidad de cada cliente y busca en el catálogo qué le sirve, o se abstiene si no hay nada.
- **¿Cuál es el margen incremental mensual de pasar de Hogar 200 a Hogar 500 con el 45 % del escenario del curso?**
  Respuesta: 15 × 0,45 = US$ 6,75 al mes, antes de descuentos, reversas y del costo del contacto.
- **Un cliente de la OLT-NORTE-3 usa 1.200 GB al mes y tiene Hogar 200. ¿Se le ofrece Hogar 500?**
  Respuesta: No. Tiene señal de consumo, pero el enlace de su OLT va casi al 91 % en la hora pico (p95): falta capacidad y subirle el plan empeoraría la experiencia. Se espera a que entre el segundo enlace.
- **El diagnóstico de Sofía muestra un canal de Wi-Fi congestionado por los vecinos. ¿Qué hace el agente?**
  Respuesta: No le vende Wi-Fi en malla: el problema se arregla con un ajuste de canal a distancia. La malla solo se ofrece cuando el diagnóstico confirma falta de cobertura.
- **Entre 2.400 tratados suben el 14 % y entre 600 de control, el 6 %. ¿Cuánto del aumento bruto de ARPU es atribuible a la oferta?**
  Respuesta: Un 57 %: de US$ 2,10 por cliente tratado, US$ 1,20 son de la oferta (la diferencia de 8 puntos × US$ 15) y US$ 0,90 habrían ocurrido igual.
- **¿Por qué el ARPU bruto de los tratados sobrestima el valor del agente?**
  Respuesta: Porque incluye a los clientes que habrían subido de plan sin la oferta, y no descuenta las reversas, los reclamos ni las devoluciones.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el p95 y no el promedio para medir la saturación de un enlace?
   Pista: busca «percentile vs average network utilization».
2. ¿Qué diferencia hay entre 1000BASE-T y 100BASE-TX en el cable y en el cableado que exige cada uno?
   Pista: busca «1000BASE-T vs 100BASE-TX cable category».
3. ¿Qué es un intervalo de confianza del 95 % y por qué no significa que «hay un 95 % de probabilidad de que el valor esté dentro»?
   Pista: busca «confidence interval interpretation».
4. ¿Por qué ofrecerle a alguien algo basado en datos de salud o de creencias se considera una práctica prohibida o de alto riesgo en la protección de datos personales?
   Pista: busca «datos sensibles protección de datos categorías especiales».
5. ¿Qué diferencia hay entre un reclamo y una disputa de un cargo en una factura de telecomunicaciones?
   Pista: busca «cargo no reconocido reclamo factura telecomunicaciones».

### Para saber más

- [Predecir y recomendar: capítulo 19 de «Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html) · lectura
- [Campañas y recorridos, con grupo de control: capítulo 13 de «Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/13-campanas-y-recorridos.html) · lectura
- [Catálogo de productos: capítulo 4 de «BSS»](https://aaramirez.github.io/bss/04-catalogo-de-productos.html) · lectura
- [Wi-Fi gestionado: capítulo 10 de «Gestión remota de equipos»](https://aaramirez.github.io/gestion-remota-de-equipos/10-wifi-gestionado.html) · lectura
- [TMF620, Product Catalog Management API (TM Forum, inglés)](https://github.com/tmforum-apis/TMF620_ProductCatalog) · norma
- [TMF679, Product Offering Qualification API (TM Forum, inglés)](https://github.com/tmforum-apis/TMF679_ProductOfferingQualification) · norma
- [Modelado de uplift (inglés)](https://en.wikipedia.org/wiki/Uplift_modelling) · lectura
- [Python: el módulo random](https://docs.python.org/3/library/random.html) · referencia
