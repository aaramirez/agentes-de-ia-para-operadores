---
titulo: "Segmentar y decidir: el motor de decisión comercial"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 03 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Segmentar y decidir: el motor de decisión comercial

*Antes de que un agente le ofrezca algo a un cliente, Fibra Ejemplo hace seis preguntas en orden: si se puede, qué necesita, cuánto se puede dar, si se le puede escribir, qué acción mueve más y qué quedó registrado. Este capítulo arma ese motor ejemplo por ejemplo y lo prueba con un cliente que se queja, una vecina sin red y un excliente que pidió que lo olviden.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html.

El lunes por la mañana, un cable de distribución se corta en las manzanas 7 y 8 de Las Acacias y Héctor Salinas, de la casa 118, se queda sin Internet. Esa tarde la cuadrilla empalma el cable y el servicio vuelve. El martes, a las nueve, a Héctor le llega un **SMS** (*Short Message Service*, servicio de mensajes cortos) de la campaña de la semana: «Agrega TV a tu plan por US$12 al mes». Esa misma mañana, Marcos Ibáñez, de la casa 37, suspendido por una factura vencida, recibe la misma oferta. Lucía, la agente de Contacto Uno, atiende a los dos antes del mediodía, y Mariana Lozano, la jefa de marketing, recibe la queja en una frase: «¿quién decidió escribirles?».

Nadie decidió. La campaña salió con una lista y una regla («todos los clientes sin TV»), y la lista no sabía que uno había tenido una falla el día anterior ni que el otro debía una factura. Ciro Bermúdez, el gerente comercial, lo resume en la reunión: «No nos hacen falta más mensajes: nos hacen falta frenos». Silvana Ocampo, la arquitecta de sistemas, dibuja en la pizarra un solo embudo por el que tiene que pasar todo lo que cualquier agente quiera ofrecer. Ese embudo es el **motor de decisión comercial** (*commercial decision engine*): un conjunto de reglas y modelos que, para un cliente y un momento dados, contesta con seis filtros una sola pregunta: ¿qué es lo mejor que se puede hacer ahora, y está permitido?

Este capítulo es el dueño de ese motor. Los cinco agentes del programa (capítulos 4 a 8) lo consultan antes de proponer nada; el capítulo 1 explica por qué son cinco y no uno, y el 2, cómo se mide el dinero que mueven.

## Segmentar para decidir

> **Imagínalo así.** Piensa en la guardia de un hospital. Quien llega no pasa directo con el cirujano: primero lo registran y ven si el hospital lo puede atender (admisión), después le preguntan qué le duele (el motivo real de la consulta), después calculan qué tratamiento cabe en lo que cubre su seguro (el presupuesto), después deciden a qué hora y por qué medio avisar a su familia (las visitas) y solo entonces el médico elige, entre los tratamientos posibles, el que más ayuda. Al final todo queda en la historia clínica. Un hospital que opera a todos los que llegan, sin esas preguntas, no cura más: hace daño con buena intención.

Un **segmento** (*segment*) es un grupo de clientes que comparten algo y a los que se trata distinto por eso. No es una decisión: es la puerta de entrada al motor. Un segmento dice *quién* merece que el motor se ocupe de él; el motor dice *qué* recibe cada uno. Mezclar las dos cosas es lo que pasó con la campaña del martes: la lista (un segmento) se usó como si fuera una decisión.

Para que el motor funcione, cada cliente se describe con unos pocos datos que viven en sistemas distintos. Los más útiles son estos diez:

| Dato | Qué pregunta responde | De dónde sale |
|---|---|---|
| Tecnología | ¿Es fibra o algo que el programa no cubre? | **OSS** (*Operations Support Systems*, sistemas de soporte de la operación) |
| Zona y central | ¿En qué parte de la red vive? ¿Hay capacidad? | OSS y planta; la **OLT** (*Optical Line Terminal*, terminal de línea óptica) es el equipo de la central al que se conecta su puerto |
| Ingreso y margen | ¿Cuánto deja al mes? El **ARPU** (*Average Revenue Per User*, ingreso medio por usuario) es lo que paga en promedio cada cliente | **BSS** (*Business Support Systems*, sistemas de soporte del negocio) |
| Mora y pagos | ¿Está al día? La **mora** (*delinquency*) es la deuda vencida | BSS |
| Antigüedad | ¿Hace cuánto es cliente? | **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) |
| Contrato y permanencia | ¿Tiene compromiso vigente o una promoción corriendo? | BSS y catálogo |
| Incidencias | ¿Cuántas fallas y casos tuvo, y cuántos siguen abiertos? | CRM y **NMS** (*Network Management System*, sistema de gestión de red) |
| Satisfacción | ¿Cómo se siente? El **CSAT** (*Customer Satisfaction score*) es su puntaje de satisfacción | Encuestas del CRM y de Contacto Uno |
| Canal preferido | ¿Por dónde le gusta que le hablen? | CRM |
| Consentimiento | ¿Por qué canales y para qué dio permiso? | CRM (el capítulo 12 muestra su lugar en el modelo de datos) |

Ningún dato manda por sí solo. Un ARPU alto no dice si el cliente está contento; una falla abierta no dice si el cliente vale mucho. Las combinaciones son las que importan, y por eso los segmentos se guardan como **consultas** que se recalculan solas (un cliente entra cuando cumple la regla y sale cuando deja de cumplirla), no como listas congeladas. El curso de CRM muestra cómo se arma un segmento paso a paso; aquí interesa otra cosa: cuáles necesita el programa de agentes.

## Los segmentos de acción

De las muchas formas posibles de partir a cien mil clientes, Fibra Ejemplo se queda con cinco: las que corresponden a un lugar donde pierde dinero (el capítulo 1 los llamó «fugas») y a un agente que puede atacarlo.

*Diagrama: **De los datos al segmento y al agente.** A la izquierda, los diez datos de cada cliente agrupados en cuatro familias: red y zona, dinero, vida con el operador, servicio y trato. En el centro, los cinco segmentos de acción con su regla de entrada, de arriba abajo: alto riesgo y alto valor, prospectos con cobertura, capacidad insuficiente, órdenes frágiles y diferencias de facturación. A la derecha, el agente que atiende cada segmento y el capítulo donde se explica. Al pie, el recordatorio de que un cliente puede caer en dos segmentos: el segmento decide quién entra al motor y el motor decide qué recibe.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html#03-diagrama-2))

- **Alto riesgo y alto valor.** Clientes con una probabilidad alta de darse de baja y una contribución mensual por encima de la mediana. Es el segmento del guardián de la retención. En el experimento del capítulo 13 son 2.000 clientes de los 100.000 (el 2 %): por ejemplo, los que tienen el puntaje de **churn** (*churn*, la baja del cliente) en el 4 % más alto y, a la vez, una contribución sobre la mediana; si los dos datos fueran independientes, el 4 % por la mitad daría el 2 %, unos 2.000.
- **Prospectos con cobertura.** Personas que consultaron, abandonaron un carrito o llamaron, y cuya dirección tiene cobertura y un puerto libre confirmados. Es el segmento del cerrador de ventas. Los prospectos *sin* cobertura, como Clara Vargas en Los Robles, no entran aquí (lo verás en el paso 1).
- **Capacidad insuficiente.** Clientes cuyo consumo está sostenido contra el tope del plan o cuyo Wi-Fi no alcanza para su casa. Es el segmento de la siguiente mejor oferta.
- **Órdenes frágiles.** Pedidos vendidos que, por su historia, tienen riesgo alto de no activarse a tiempo: un **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio) a punto de vencer, un técnico ausente, un inventario dudoso. Es el segmento de la recuperación de activaciones.
- **Cuentas con diferencias de facturación.** Servicios activos que no coinciden con el contrato o con la factura, en cualquier sentido. Es el segmento del aseguramiento de ingresos.

Dos cosas conviene fijar. La primera: **un cliente puede estar en dos segmentos a la vez.** Héctor, después de la falla, está en «alto riesgo y alto valor» y además tiene un caso abierto de servicio. Qué agente va primero lo decide el motor y lo coordinan los agentes entre sí (capítulo 11). La segunda: **los segmentos son del negocio, no de un modelo.** Los puede cambiar Victoria Solís, la analista de datos comerciales, con un umbral nuevo, sin reentrenar nada. El modelo de churn (capítulo 12) aporta un dato al segmento, el puntaje; pero la regla de entrada es una decisión comercial que alguien firma.

## Paso 1: elegibilidad legal, técnica y contractual

El motor tiene **seis pasos**. Los primeros cuatro son filtros: reglas que solo pueden *quitar* opciones. El quinto es el único que usa un modelo y solo *ordena* lo que quedó. El sexto ejecuta y deja constancia.

*Diagrama: **Los seis pasos del motor.** Entra un evento (una llamada, una señal de un sistema o una campaña), el cliente y las acciones candidatas. Pasa por seis filas en orden. Los pasos 1 a 4 (azul) son reglas que consultan sistemas de registro: elegibilidad, necesidad, tope y margen, contacto y permiso. El paso 5 (rosado) es el modelo de efecto, que ordena sin agregar opciones. El paso 6 (verde) ejecuta por la puerta de herramientas y deja el registro de la decisión. A la derecha de cada fila, de dónde salen los datos de ese paso. Sale una acción (o ninguna), su canal y la traza de por qué.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html#03-diagrama-1))

El orden no es casual. Va de lo más estricto (lo que no se discute) a lo más fino (lo que más valor agrega), y nunca al revés: si el modelo eligiera primero, habría que volver a revisar su elección contra todas las reglas, y la tentación de «hacer una excepción porque puntúa muy bien» sería permanente.

El **paso 1** pregunta: *¿se le puede ofrecer esto a este cliente?* La respuesta depende de tres tipos de límites.

- **Legales.** El cliente pidió la supresión de sus datos (el «derecho al olvido»), está en una lista de «no contactar» o la oferta no cumple una norma local del regulador. Los fija Legal, no el equipo comercial. Julio Rivero, excliente de la casa 190, pidió el lunes 7 de diciembre de 2026 que borraran sus datos; desde ese día el motor no puede proponerle nada, ni siquiera lo que la campaña de recuperación todavía tiene en su lista.
- **Técnicos.** Hay cobertura confirmada, el puerto tiene lugar, el equipo del cliente soporta lo que se le va a ofrecer. Clara Vargas vive en Los Robles, un barrio que Fibra Ejemplo todavía no construyó: aunque quiera Hogar 500, la venta no existe. Lo que sí existe es la lista de espera (la «demanda sin cobertura» del curso de CRM). El motor no inventa cobertura: ese dato lo da el OSS, y el curso de OSS explica cómo.
- **Contractuales.** El cliente tiene mora, una permanencia vigente, una promoción que no se puede mezclar con otra, o ya tiene el producto. Marcos Ibáñez tiene vencida la factura de octubre: se le puede mandar un recordatorio de pago, no una oferta de más servicios, porque primero se regulariza lo que debe (la cobranza es del curso de BSS).

Todo lo que responde este paso viene de un sistema de registro y se decide con reglas: un dato, una respuesta, sin probabilidades. Que el modelo de lenguaje «piense» que a Marcos le conviene la oferta no cambia que tiene mora. Y cada descarte se guarda con su motivo, porque más adelante alguien preguntará por qué no se le ofreció algo a un cliente que lo habría aceptado.

## Paso 2: primero la necesidad y el problema de servicio

El paso 2 pregunta: *¿qué necesita este cliente de verdad?* Es el paso que habría evitado el SMS de la TV a Héctor. Su regla es simple: **si hay un problema de servicio, lo que lo resuelve va antes que cualquier venta, y la venta se pospone.** Una oferta comercial a un cliente enojado por una falla es lo peor que se le puede mandar: confirma que a la empresa le importa más venderle que arreglarle el Internet.

Para saber qué necesita, se mira la evidencia que ya existe: casos abiertos y recientes (CRM), fallas de la red en su manzana (NMS), calidad del Wi-Fi y de la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo que está en la casa) que mide el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), consumo, facturas y pagos. De ahí sale una **causa** por cliente. Las que usa el curso son siete, y cada una admite unas pocas acciones y descarta las demás:

| Causa | Acciones que atienden la causa | Lo que se descarta |
|---|---|---|
| Falla abierta | Visita técnica, crédito por la interrupción | Subir de plan, malla, descuento, venta |
| Falla ya reparada | Crédito por la interrupción | Visita (ya no hace falta), descuento, ofertas |
| Wi-Fi que no alcanza, sin confirmar | Visita para medirlo | Subir de plan (no lo arregla), ofertas |
| Wi-Fi insuficiente, confirmado | Wi-Fi en malla | Subir de plan, descuento |
| Consumo al tope del plan | Subir de plan | Malla, descuento |
| Precio (oferta de la competencia) | Descuento dentro del tope | Visita, ofertas de más gasto |
| Mora | Recordatorio de pago | Todo lo comercial |

Para Héctor la causa es «falla ya reparada»: el servicio volvió el lunes y los datos de su ONT son normales desde entonces. Lo que le debe el operador no es una oferta de TV ni un descuento, sino una disculpa con un crédito proporcional al tiempo que estuvo sin servicio (la cuenta la hace el BSS, no el agente). El descuento de retención que podría pedir tampoco entra: su problema nunca fue el precio. Y mientras dure el periodo de silencio no se le ofrece nada comercial. Si semanas después, ya pasado ese periodo, su consumo llega al tope de Hogar 200, la causa será otra («capacidad») y subir a 500 sí podrá proponerse (capítulo 2).

*Diagrama: **Héctor Salinas atraviesa los seis pasos.** Ocho acciones candidatas, una por fila, y los seis pasos como columnas. Una casilla verde con una marca quiere decir que la acción sobrevive al paso; una roja con una cruz, que se descarta ahí, con el motivo escrito a la derecha. La venta nueva, la lista de espera y el recordatorio de pago caen en el paso 1 porque no le corresponden (ya es cliente, ya tiene cobertura y no debe nada). La visita, el descuento, la malla y subir de plan caen en el paso 2 porque la falla ya se reparó y su problema no es el precio ni la velocidad. Solo el crédito por interrupción llega al paso 5, donde el modelo le calcula unos US$22, y al 6. Abajo, el resultado.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html#03-diagrama-3))

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta la casa) de la región incluyó en su campaña de «sube de velocidad» a todos los clientes con consumo alto, sin mirar si tenían problemas de Wi-Fi. Muchos de los que subieron de plan seguían con la misma señal débil en el dormitorio, ahora con una factura mayor. En los meses siguientes aumentaron las reversas (clientes que vuelven al plan anterior) y los reclamos por «venta engañosa». El operador agregó un paso antes de la oferta: mirar la calidad del Wi-Fi y las fallas del último mes. Los clientes con problema recibieron una visita en lugar de una oferta. La campaña vendió menos al principio, pero las reversas bajaron y los reclamos bajaron mucho.

## Paso 3: el tope de descuento y el margen incremental

El paso 3 pregunta: *¿cuánto se puede dar sin perder lo que se quiere proteger?* Es el paso del dinero. Dos cuentas lo sostienen.

La primera es la **contribución** (*contribution margin*, lo que queda del ingreso después de los costos variables) de cada cliente. Con el margen de Fibra Ejemplo, 45 %, cada plan deja esto al mes:

| Plan | Precio | Contribución al mes | Descuento de retención del 20 % | Lo que queda | Costo en 6 meses |
|---|---|---|---|---|---|
| Hogar 200 | US$30 | US$13,50 | US$6,00 | US$7,50 | US$36 |
| Hogar 500 | US$45 | US$20,25 | US$9,00 | US$11,25 | US$54 |
| Hogar 1000 | US$65 | US$29,25 | US$13,00 | US$16,25 | US$78 |

El descuento del 20 % por seis meses es el de la política. Se ve que se come casi la mitad de lo que el cliente deja (el 44 %) y que su costo total es una cifra concreta por cliente que lo acepta, no un porcentaje abstracto.

*Diagrama: **Lo que cuesta el descuento de retención.** Para cada plan, tres barras en dólares por mes: la contribución con margen del 45 %, el costo del descuento del 20 % y lo que queda. Hogar 200: 13,50, 6,00 y 7,50. Hogar 500: 20,25, 9,00 y 11,25. Hogar 1000: 29,25, 13,00 y 16,25. El descuento nunca deja al cliente en cero, pero consume casi la mitad de la contribución.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html#03-diagrama-5))

La segunda cuenta es el **margen incremental** (*incremental margin*): lo que gana el operador *por haber hecho la oferta*, no lo que gana en total. En la fórmula del programa es la contribución atribuible adicional, menos los descuentos, menos los costos variables adicionales, menos el costo comercial y de IA adicional. Aquí está la parte engañosa: el descuento lo reciben *todos* los que lo aceptan, pero la contribución solo se protege en los que, sin la oferta, se habrían ido. Los demás se llevaron el descuento sin que hiciera falta.

Con los números del programa: si de cada 100 clientes a los que se les ofrece el descuento se salvan 3 (el efecto, o **uplift**, que estimó el piloto del capítulo 13: 3,0 puntos, todavía sin demostrar, la diferencia entre lo que pasa con la oferta y sin ella) y se quedan seis meses más, la contribución protegida es 3 × US$45 × 45 % × 6 = US$364,50. Si lo aceptan 40 de los 100, el descuento cuesta 40 × US$9 × 6 = US$2.160. El resultado es una pérdida de casi US$1.800 por cada 100 ofertas. Para que no pierda dinero hay tres salidas: que lo acepten pocos (con 3 salvados, no más de unos 7 de cada 100), que se salven muchos más, o que el cliente se quede mucho más tiempo (con 40 aceptantes, unos 36 meses). Esa es la razón por la que el descuento va al final de la lista de herramientas, y por la que el motor no lo reparte a todos.

El paso 3 revisa por eso tres **topes** (*caps*), en orden:

1. **El tope por cliente**, que fija la política comercial: 20 % por seis meses, no más.
2. **El piso de margen**: después de todos los descuentos que el cliente ya tiene, la contribución no puede llegar a cero. Un cliente que llegó por la promoción web de diciembre, con 25 % de descuento por tres meses, ya tiene 25 % consumido; sumarle el 20 % de retención daría 45 %, que es exactamente el margen: la contribución sería cero. El motor lo descarta. Los descuentos no se apilan.
3. **El tope del programa**: un presupuesto mensual de descuentos, para que la suma de muchas decisiones razonables no se vuelva una pérdida.

El tope no reemplaza la prueba del efecto: dice hasta dónde *se puede* dar, no si *conviene* darlo. Eso lo mide el experimento (capítulo 13). El laboratorio deja mover las piezas.

> **Laboratorio interactivo: Tope de descuento**
>
> Elige un plan y mueve el descuento, los meses que dura, cuántos clientes se salvan, cuántos lo aceptan y cuánto se queda el que se salva. La recta muestra el margen por cada 100 ofertas; el punto verde es el equilibrio y la línea naranja, el tope de la política. Busca cuántos de los que lo aceptan tienen que salvarse para que el descuento del 20 % valga la pena.
>
> Cuentas por cada 100 clientes a los que se les ofrece el descuento. Los que se salvan están entre los que aceptan: aceptan 40 y se salvan 3 quiere decir que 37 se habrían quedado igual y se llevaron el descuento sin necesitarlo.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html#03-lab-2

## Paso 4: la política de contacto y el consentimiento

El paso 4 pregunta: *¿se le puede escribir, por dónde y cuándo?* Una oferta correcta mandada de la manera equivocada sigue siendo un error. Por eso el motor mira, además del contenido, dos cosas.

El **consentimiento** (*consent*) es el permiso que la persona dio, y tiene dos ejes: el **canal** (WhatsApp, SMS, correo, llamada) y el **propósito** (marketing, servicio). Un permiso de correo no dice nada sobre WhatsApp; un permiso para recibir avisos del servicio no es permiso para vender. Un permiso «pendiente» (por ejemplo, un correo sin confirmar) no es un permiso, y la ausencia de registro tampoco. El registro vive en el CRM, y el curso de CRM explica cómo se guarda y cómo se retira; el motor solo lo *consulta*: o hay una fila vigente para ese canal y ese propósito, o no se escribe.

La **política de contacto** (*contact policy*) es el conjunto de reglas de la empresa sobre cuánto, cuándo y cómo hablarle a un cliente. Ejemplos típicos, que la jefa de marketing y Legal fijan juntas:

- un máximo de mensajes comerciales por cliente en 30 días (en este curso, dos);
- horas en que no se llama ni se escribe;
- un periodo de silencio después de una queja o de un reclamo formal;
- un solo contacto a la vez: si el guardián de la retención y la siguiente mejor oferta tienen algo que decirle al mismo cliente, habla uno solo y el otro espera (capítulo 11);
- el canal: se usa el preferido solo si hay permiso para ese canal.

El caso de Rosa Aguirre lo muestra bien. Rosa, la clienta que se fue en agosto de 2026, prefiere que la llamen, pero en su historial no hay ningún permiso de llamada: solo correo, WhatsApp y SMS. La preferencia no es un permiso. El motor elige WhatsApp, el primer canal con permiso vigente. Y la llamada entrante cambia las cosas: cuando es el propio cliente quien llama, la oferta es parte de esa conversación y no necesita un permiso de marketing aparte (la regla exacta la fija Legal según la norma local); pero si se quiere escribirle después por WhatsApp, ahí sí hace falta.

Sofía, la clienta del Wi-Fi que no alcanza, muestra el caso contrario. Los datos de su equipo confirman que necesita una malla, pero Sofía no llamó y no hay ningún permiso de marketing registrado. El motor no ofrece la malla. Tampoco pierde la necesidad: la registra, y la próxima vez que Sofía llame por un tema de servicio, el agente puede mencionarla en esa conversación. Una venta aplazada es mejor que una venta que le cuesta a la empresa una queja ante el regulador.

## Pasos 5 y 6: elegir por su efecto esperado y ejecutar con trazabilidad

Si después de cuatro filtros quedaron varias acciones, el **paso 5** elige una. Aquí, por primera vez, interviene un modelo: no uno que prediga *quién se va*, sino uno que estime *cuánto cambia la decisión del cliente por haber hecho esta acción*. Ese cambio es el efecto esperado, o *uplift*. El capítulo 12 explica cómo se entrena; aquí basta saber que entrega, para cada acción permitida, un número de puntos de efecto por cada 100 clientes tratados. El motor lo convierte en dinero:

> margen esperado por cliente = efecto × valor si funciona − costo de hacerlo

Con esa cuenta, a Rosa, en julio, le quedaron dos acciones permitidas, una por cada causa en juego. El Wi-Fi que baja, sin confirmar, es la causa con evidencia; el precio es solo una hipótesis: Rosa lleva en Hogar 200 desde febrero, sin cambiar de plan, y el modelo de riesgo la marca como sensible al precio (en el capítulo 4, el guardián cuenta únicamente la evidencia del Wi-Fi). Las dos acciones: una visita técnica para medir su Wi-Fi (efecto de 40 puntos, valor de seis meses de contribución, US$81, y costo de la visita US$25: margen esperado de US$7,40) y el descuento de retención (efecto de 30 puntos y se le da al 60 % que lo acepta: margen esperado de US$2,70). Gana la visita. Es la idea central del capítulo 4: retener es resolver la causa, y el descuento es la última herramienta. Los efectos y los costos de este laboratorio son de ejemplo; en el programa real los entrega el experimento.

Un detalle importante: el modelo puede decir que *ninguna* acción vale la pena. Si el margen esperado de todas es cero o negativo, el motor no manda nada. «Ninguna acción» es una respuesta válida y a menudo la más barata. Y si el modelo no tiene datos o falla, el motor no se detiene: aplica el orden de la política (el servicio antes que la venta, la venta antes que el descuento).

El **paso 6** ejecuta. El motor no toca el CRM, el BSS ni el OSS directamente: llama a una herramienta por una puerta que valida la llamada, deja un recibo y no repite efectos (el capítulo 10 la desarrolla). Cada llamada lleva una **clave de idempotencia** (*idempotency key*, una etiqueta que hace que repetir la orden no la duplique), y antes de ejecutar queda guardado el **registro de decisión**: quién, qué, por qué, con qué datos y qué se descartó. Es lo que Mónica, la supervisora de Contacto Uno, abre cuando un cliente reclama por un descuento, y lo que Finanzas revisa cuando mide el dinero.

```
{
  "decision_id": "dec-0042",
  "agente": "agente-retencion",
  "cliente": "48266",
  "evento": "riesgo_alto",
  "accion": "visita_tecnica",
  "canal": "whatsapp",
  "politica": "comercial-1.0",
  "descartadas": {
    "credito": "paso 2: no atiende la causa",
    "malla": "paso 2: no atiende la causa"
  },
  "estado": "pendiente_confirmacion_cliente",
  "idempotency_key": "dec-0042-1"
}
```

El estado es «pendiente de confirmación del cliente»: ni el motor ni el agente consideran hecha la oferta hasta que el cliente acepta y el sistema de registro lo confirma.

> **Laboratorio interactivo: Motor de decisión paso a paso**
>
> Elige un cliente de Fibra Ejemplo y avanza paso por paso: mira qué acciones sobreviven a cada filtro, cuál elige el modelo y qué queda en el registro. Después apaga un paso y mira qué habría hecho el motor sin él: a quién le habría escrito de más, a quién le habría dado un descuento que no hacía falta.
>
> Valores de ejemplo del laboratorio: los efectos (uplift) del modelo y los costos no están medidos. En un programa real los entrega el experimento del capítulo 13.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html#03-lab-1

### Práctica (en la terminal): Un motor de decisión de seis pasos en Python

Vas a correr un motor mínimo de Fibra Ejemplo con ocho clientes inventados y a cambiar un dato a la vez para ver qué decide cada paso. Solo usa la biblioteca estándar de Python (versión 3.9 o más reciente). Crea una carpeta y entra en ella:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\agentes
cd $HOME\agentes

# macOS y Linux
mkdir -p ~/agentes
cd ~/agentes
```

1. Guarda este programa como `motor.py`:

```
"""Motor de decisión comercial de Fibra Ejemplo: seis pasos, del más estricto al más fino.

Los datos son inventados. Cada paso recibe las acciones que sobrevivieron al anterior
y devuelve las que quedan, con el motivo de cada descarte.
"""
import json
import sys

sys.stdout.reconfigure(encoding="utf-8")   # que Windows imprima bien las tildes

MARGEN = 0.45          # margen de contribución de Fibra Ejemplo
MESES = 6              # meses que se cuentan después de una acción
TOPE_DESCUENTO = 0.20  # descuento de retención de la política: 20 % por 6 meses

# Qué es cada acción: tipo, costo si se ejecuta (US$) y de qué trata
ACCIONES = {
    "visita": {"nombre": "Visita técnica", "tipo": "servicio", "costo": 25.0},
    "credito": {"nombre": "Crédito por interrupción", "tipo": "servicio", "costo": 2.0},
    "descuento": {"nombre": "Descuento de retención (20 % por 6 meses)", "tipo": "comercial"},
    "subir500": {"nombre": "Subir de 200 a 500 Mbps", "tipo": "comercial", "costo": 0.0},
    "malla": {"nombre": "Wi-Fi en malla (+US$8)", "tipo": "comercial", "costo": 0.0},
    "venta": {"nombre": "Cerrar la venta de Hogar 500", "tipo": "comercial", "costo": 0.0},
    "espera": {"nombre": "Lista de espera con aviso", "tipo": "servicio", "costo": 0.5},
    "pago": {"nombre": "Recordatorio de pago", "tipo": "servicio", "costo": 0.1},
}

# Lo que dice el modelo de efecto (uplift): puntos de efecto por cada 100 clientes tratados
MODELO = {
    "hector": {"credito": 30, "visita": 5, "descuento": 10, "subir500": 2, "malla": 3},
    "elena": {"subir500": 18, "malla": 6, "descuento": 0},
    "sofia": {"malla": 22, "visita": 20},
    "marcos": {"pago": 40, "descuento": 0},
    "clara": {"espera": 10, "venta": 0},
    "rosa": {"visita": 40, "descuento": 30, "malla": 20},
    "casa301": {"descuento": 35, "visita": 3},
    "julio": {},
}

CLIENTES = {
    "hector": dict(nombre="Héctor Salinas", plan=30, evento="seguimiento", entrante=False, causas=["servicio_resuelto"],
                   consentimiento=["sms", "correo"], contactos30=0, mora=False, suprimido=False, cobertura=True,
                   descuento_vigente=0.0, tiene=["hogar200"]),
    "elena": dict(nombre="Elena Paredes (antes de la campaña)", plan=30, evento="campaña", entrante=False,
                  causas=["capacidad"], consentimiento=["correo", "whatsapp"], contactos30=1, mora=False,
                  suprimido=False, cobertura=True, descuento_vigente=0.0, tiene=["hogar200"]),
    "sofia": dict(nombre="Sofía", plan=30, evento="señal de Wi-Fi", entrante=False, causas=["wifi_confirmado"],
                  consentimiento=[], contactos30=0, mora=False, suprimido=False, cobertura=True,
                  descuento_vigente=0.0, tiene=["hogar200"]),
    "marcos": dict(nombre="Marcos Ibáñez", plan=45, evento="campaña", entrante=False, causas=["mora"],
                   consentimiento=["sms"], contactos30=0, mora=True, suprimido=False, cobertura=True,
                   descuento_vigente=0.0, tiene=["hogar500"]),
    "clara": dict(nombre="Clara Vargas (Los Robles)", plan=0, evento="consulta", entrante=True,
                  causas=["prospecto"], consentimiento=["correo"], contactos30=0, mora=False,
                  suprimido=False, cobertura=False, descuento_vigente=0.0, tiene=[]),
    "rosa": dict(nombre="Rosa Aguirre (en julio)", plan=30, evento="riesgo alto", entrante=False,
                 causas=["wifi_sin_confirmar", "precio"], consentimiento=["correo", "whatsapp", "sms"],   # «precio» es una hipótesis: Hogar 200 desde febrero, sin cambio de plan
                 contactos30=0, mora=False, suprimido=False, cobertura=True, descuento_vigente=0.0,
                 tiene=["hogar200"], canal_preferido="llamada"),
    "casa301": dict(nombre="Casa 301 (promoción web)", plan=45, evento="baja", entrante=True, causas=["precio"],
                    consentimiento=["whatsapp"], contactos30=0, mora=False, suprimido=False, cobertura=True,
                    descuento_vigente=0.25, tiene=["hogar500"]),
    "julio": dict(nombre="Julio Rivero (excliente)", plan=0, evento="campaña", entrante=False, causas=[],
                  consentimiento=[], contactos30=0, mora=False, suprimido=True, cobertura=False,
                  descuento_vigente=0.0, tiene=[]),
}

def paso1_elegibilidad(c, vivas):
    """Legal, técnica y contractual: lo que la ley, la red o el contrato prohíben."""
    fuera = {}
    for a in list(vivas):
        if c["suprimido"]:
            fuera[a] = "pidió suprimir sus datos: ninguna acción"
        elif a == "venta" and not c["cobertura"]:
            fuera[a] = "sin cobertura confirmada en su dirección"
        elif a == "espera" and c["cobertura"]:
            fuera[a] = "ya tiene cobertura: no hace falta lista de espera"
        elif a == "pago" and not c["mora"]:
            fuera[a] = "no tiene deuda vencida"
        elif ACCIONES[a]["tipo"] == "comercial" and c["mora"]:
            fuera[a] = "tiene mora: primero se regulariza"
        elif a == "subir500" and "hogar200" not in c["tiene"]:
            fuera[a] = "no está en Hogar 200"
        elif a in ("visita", "credito", "descuento", "malla") and not c["tiene"]:
            fuera[a] = "no es cliente"
        elif a == "venta" and c["tiene"]:
            fuera[a] = "ya es cliente"
    return fuera

def paso2_necesidad(c, vivas):
    """Primero el problema de servicio: lo que no atiende la causa del cliente sale."""
    sirve = set()
    for causa in c["causas"]:
        sirve |= {
            "servicio_resuelto": {"credito"},
            "servicio_abierto": {"visita", "credito"},
            "wifi_sin_confirmar": {"visita"},
            "wifi_confirmado": {"malla"},
            "capacidad": {"subir500"},
            "precio": {"descuento"},
            "mora": {"pago"},
            "prospecto": {"venta", "espera"},
        }[causa]
    return {a: "no atiende la causa (" + ", ".join(c["causas"]).replace("_", " ") + ")" for a in vivas if a not in sirve}

def paso3_tope(c, vivas):
    """El descuento total no puede dejar al cliente sin margen."""
    fuera = {}
    if "descuento" in vivas:
        total = c["descuento_vigente"] + TOPE_DESCUENTO
        if total >= MARGEN:
            fuera["descuento"] = f"descuentos sumados {total:.0%} dejan margen {MARGEN - total:.0%}"
    return fuera

def paso4_contacto(c, vivas):
    """Consentimiento y frecuencia: lo comercial exige permiso o llamada del cliente."""
    fuera = {}
    for a in vivas:
        if ACCIONES[a]["tipo"] != "comercial":
            continue
        if c["contactos30"] >= 2:
            fuera[a] = "ya recibió 2 mensajes comerciales en 30 días"
        elif not c["entrante"] and not c["consentimiento"]:
            fuera[a] = "sin permiso de marketing y no es una llamada suya"
    return fuera

def valor_esperado(c, clave, a):
    """Paso 5: el efecto (uplift) del modelo, convertido a dinero por cliente tratado."""
    u = MODELO[clave].get(a, 0) / 100
    contrib = c["plan"] * MARGEN * MESES
    if a == "descuento":
        return u * contrib - 0.6 * c["plan"] * TOPE_DESCUENTO * MESES   # 60 % acepta el descuento
    if a == "subir500":
        return u * (45 - c["plan"]) * MARGEN * MESES
    if a == "malla":
        return u * (c["plan"] * MARGEN + 8 * MARGEN) * MESES
    if a == "venta":
        return u * 45 * MARGEN * MESES
    if a == "espera":
        return u * 45 * MARGEN * MESES - ACCIONES[a]["costo"]
    if a == "pago":
        return u * c["plan"] - ACCIONES[a]["costo"]
    return u * contrib - ACCIONES[a]["costo"]

def canal(c):
    if c["entrante"]:
        return "la llamada o consulta del propio cliente"
    for k in [c.get("canal_preferido")] + ["whatsapp", "sms", "correo"]:
        if k in c["consentimiento"]:
            return k
    return "ninguno con permiso"

def decidir(clave):
    c = CLIENTES[clave]
    vivas = list(ACCIONES)
    traza = []
    for n, paso in enumerate([paso1_elegibilidad, paso2_necesidad, paso3_tope, paso4_contacto], 1):
        fuera = paso(c, vivas)
        vivas = [a for a in vivas if a not in fuera]
        traza.append({"paso": n, "descartadas": fuera, "quedan": list(vivas)})
    ranking = sorted(((round(valor_esperado(c, clave, a), 2), a) for a in vivas), reverse=True)
    if ranking and ranking[0][0] > 0:
        elegida = ranking[0][1]
    else:
        elegida = None
    return {"cliente": c["nombre"], "evento": c["evento"], "traza": traza, "ranking": ranking,
            "accion": elegida, "canal": canal(c) if elegida else None,
            "estado": ("pendiente de confirmación del cliente" if elegida else
                       "ninguna acción: datos suprimidos" if c["suprimido"] else "sin acción automática: escalar o esperar")}

if __name__ == "__main__":
    claves = [x for x in sys.argv[1:] if not x.startswith("--")] or list(CLIENTES)
    for k in claves:
        r = decidir(k)
        print("=" * 70)
        print(r["cliente"], "·", r["evento"])
        for t in r["traza"]:
            for a, m in t["descartadas"].items():
                print(f"  paso {t['paso']}  fuera {a:9} {m}")
            print(f"  paso {t['paso']}  quedan: {', '.join(t['quedan']) or 'ninguna'}")
        print("  paso 5  ranking:", r["ranking"])
        print("  paso 6  decisión:", r["accion"], "| canal:", r["canal"], "|", r["estado"])
        if "--json" in sys.argv:
            print(json.dumps(r, ensure_ascii=False, indent=2))
```

2. Córrelo con los ocho clientes:

```
# Windows (PowerShell)
python motor.py

# macOS y Linux
python3 motor.py
```

3. Mira a un cliente en detalle, con su registro de decisión en formato **JSON** (*JavaScript Object Notation*, un texto ordenado en pares «nombre: valor» que leen personas y programas):

```
# Windows (PowerShell)
python motor.py rosa --json

# macOS y Linux
python3 motor.py rosa --json
```

4. Edita `motor.py` y cambia, en `casa301`, el valor `descuento_vigente=0.25` por `descuento_vigente=0.0`. Corre `casa301` otra vez.
5. En `sofia`, cambia `consentimiento=[]` por `consentimiento=["sms"]` y corre `sofia`.
6. En `elena`, cambia `contactos30=1` por `contactos30=2` y corre `elena`.

**Qué observar:** con los datos originales, Héctor termina con un crédito por la interrupción (la visita, el descuento y la malla caen en el paso 2); Elena, con subir a 500; Marcos, con un recordatorio de pago (todo lo comercial cae en el paso 1 por la mora); Clara, con la lista de espera (la venta cae por falta de cobertura); Rosa, con la visita (US$7,40 contra US$2,70 del descuento) y Julio con nada: su supresión descarta las ocho acciones en el paso 1. Sofía y la casa 301 terminan sin acción automática: a Sofía le quitan la malla en el paso 4 por falta de permiso, y a la casa 301 le quitan el descuento en el paso 3 porque 25 % más 20 % dejaría el margen en cero. Después de tus cambios, el paso 3 deja pasar el descuento de la casa 301 y el motor se lo propone (US$10,12 de margen esperado); el paso 4 deja pasar la malla de Sofía y se la propone por SMS (US$22,57); y a Elena, con dos contactos en 30 días, el paso 4 le descarta subir a 500. Cada cambio mueve un solo paso y el resto del motor sigue igual: así se prueba una regla sin miedo.

## Reglas deterministas frente a recomendación del modelo

Queda por decir quién decide qué.

Las **reglas deterministas** (*deterministic rules*) son las de los pasos 1 a 4: con el mismo dato dan siempre la misma respuesta, se leen línea por línea, se prueban con casos fijos y las cambia una persona con nombre y aprobación. Son rígidas a propósito: lo que se debe cumplir siempre (la supresión, la cobertura, la mora, el tope, el permiso) no se negocia con un puntaje.

Los **modelos** son probabilísticos: dan estimaciones, con error, que cambian cuando cambian los datos o se reentrena. Hay dos clases en el programa. Los modelos de efecto, como el del paso 5, ordenan opciones por dinero esperado. Los **modelos de lenguaje** (*Large Language Models*, LLM, modelos de lenguaje de gran tamaño) interpretan lo que dice el cliente, explican la recomendación con evidencia y redactan el mensaje. Ninguno de los dos puede agregar una opción que una regla quitó, ni cambiar un tope, ni saltarse un paso: son el hospital eligiendo entre los tratamientos que el seguro cubre, no decidiendo qué cubre el seguro.

*Diagrama: **Quién decide qué.** Tres anillos concéntricos. El exterior es todo lo que se podría hacer. El del medio, lo permitido, que deciden las reglas de los pasos 1 a 4. El interior, la acción elegida, que ordena el modelo del paso 5; el ejemplo es Rosa Aguirre en julio, con la visita técnica primero (US$7,40) y el descuento segundo (US$2,70). A la derecha, qué hacen las reglas (mismo dato, misma respuesta; las cambia una persona con aprobación; se prueban con casos fijos), qué hace el modelo (estima el efecto; el modelo de lenguaje explica y redacta; nunca agrega lo que una regla quitó) y qué pasa si el modelo falla (se aplica el orden de la política, servicio antes que descuento).* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/03-motor-de-decision-comercial.html#03-diagrama-4))

La separación vale la pena cuando algo sale mal. Si una oferta llega a quien no debía, el registro dice en un minuto qué regla no existía o falló, y se corrige esa regla con una prueba nueva. Si la decisión hubiera salido de «el modelo pensó que convenía», no habría una regla que corregir, solo un puntaje que defender. Y para el comité del programa hay algo todavía más práctico: las reglas las pueden leer Legal, Finanzas y Mariana sin saber estadística, y firmarlas.

> **En la práctica.** Nicolás Mena, el administrador del CRM, guarda las reglas de los pasos 1 a 4 como una **política versionada** (por ejemplo `comercial-1.0`): cada cambio, como pasar de dos a tres mensajes comerciales por mes, tiene fecha, dueño (la jefa de marketing y Legal) y una prueba con clientes fijos como los del laboratorio. El modelo del paso 5 se publica aparte, con su propia versión y su evaluación (capítulo 15). Cuando un cliente reclama, Mónica abre el registro de decisión y ve las dos versiones que se usaron: es lo que permite contestar «por qué recibió esto» sin adivinar. El plano donde vive todo esto se llama plano de decisión y se explica en el capítulo 9.

### Pruébate

- **¿Qué diferencia hay entre un segmento y una decisión?**
  Respuesta: El segmento dice quién entra al motor (por ejemplo, clientes de alto riesgo y alto valor); la decisión dice qué recibe cada uno y se toma cliente por cliente en los seis pasos.
- **¿Por qué el motor revisa la elegibilidad antes de mirar el efecto esperado?**
  Respuesta: Porque lo que no está permitido no se discute con un puntaje: si el modelo eligiera primero, habría que volver a revisar su elección contra las reglas y siempre habría la tentación de hacer una excepción.
- **A Héctor le llegó una oferta de TV después de su falla. ¿En qué paso se habría evitado y por qué?**
  Respuesta: En el paso 2, la necesidad: tenía una falla reciente, así que lo que corresponde primero es resolver el servicio y compensarlo; la venta se pospone.
- **Un cliente de la promoción web tiene un 25 % de descuento vigente y llama para darse de baja. ¿Por qué el motor no le ofrece el descuento de retención del 20 %?**
  Respuesta: Porque la suma, 45 %, es igual al margen de contribución: el cliente quedaría con contribución cero. El paso 3 no deja apilar descuentos hasta ese punto.
- **Rosa prefiere que la llamen, pero no tiene permiso de llamada. ¿Por qué canal se le escribe y por qué?**
  Respuesta: Por WhatsApp, el primer canal con permiso vigente: la preferencia solo ordena entre los canales permitidos, no los crea.
- **De cada 100 clientes a los que se ofrece un descuento del 20 % por 6 meses en Hogar 500, se salvan 3 y lo aceptan 40. ¿Gana o pierde dinero?**
  Respuesta: Pierde: protege 3 × 45 × 45 % × 6 = US$364,50 y cuesta 40 × 9 × 6 = US$2.160, unos US$1.800 de pérdida.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué derechos tiene una persona sobre sus datos personales (acceso, rectificación, supresión, oposición) y qué ley los fija en tu país?
   Pista: busca «derechos ARCO» o «ley de protección de datos personales» con el nombre de tu país.
2. ¿Cómo se estima con un modelo el efecto de una oferta sobre una persona, si nunca se puede ver al mismo cliente con y sin la oferta?
   Pista: busca «uplift modeling two-model approach».
3. ¿Qué es la fatiga de contacto (*contact fatigue*) y cómo se decide cuántos mensajes comerciales al mes son demasiados?
   Pista: busca «contact fatigue frequency capping».
4. ¿Qué es un registro de «no llamar» (*do not call registry*) y qué obligaciones tiene un operador frente a él?
   Pista: busca «registro no llamar telemarketing» y el nombre de tu país.
5. ¿Cómo se simula el efecto de una regla nueva sobre decisiones pasadas antes de activarla, para saber a cuántos clientes cambiaría la respuesta?
   Pista: busca «decision simulation what-if business rules».

### Para saber más

- [Segmentación: agrupar a los clientes para tratarlos distinto, capítulo 11 de Sistemas CRM](https://aaramirez.github.io/sistemas-crm/11-segmentacion.html) · lectura
- [Consentimiento y privacidad, capítulo 14 de Sistemas CRM](https://aaramirez.github.io/sistemas-crm/14-consentimiento-y-privacidad.html) · lectura
- [Predecir y recomendar: la siguiente mejor acción, capítulo 19 de Sistemas CRM](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html) · lectura
- [Cobranza, capítulo 10 de BSS](https://aaramirez.github.io/bss/10-cobranza.html) · lectura
- [Uplift modeling (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Uplift_modelling) · lectura
- [scikit-uplift: documentación (inglés)](https://www.uplift-modeling.com/en/latest/) · herramienta
