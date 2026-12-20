---
titulo: "El cerrador de ventas: de la consulta de cobertura al cliente que factura"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 05 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El cerrador de ventas: de la consulta de cobertura al cliente que factura

*Una venta de fibra no termina cuando la persona dice «sí»: termina cuando la casa está instalada, activa y con su primera factura. Este capítulo sigue al agente que acompaña ese camino sin inventar nunca una cobertura, un precio ni una fecha.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html.

Una noche de octubre, a las 19:42, Clara Vargas deja su dirección en la página de cobertura de Fibra Ejemplo: calle Nogal, manzana 3, casa 45, en Los Robles, el barrio vecino de Las Acacias. Pregunta lo único que importa: ¿ya llega la fibra a su casa? La noche puede terminar de dos maneras.

En la primera, un asistente entusiasta le responde «¡Claro! Le instalamos la semana próxima por US$ 33,75 al mes». Clara se alegra y acepta. Se crea un pedido para una casa a la que no llega ninguna fibra. La visita se agenda, la cuadrilla llega, no encuentra dónde conectar y se va. Clara espera semanas, llama enojada y Fibra Ejemplo pierde una instalación, un viaje de campo y la confianza de una vecina.

En la segunda, el agente consulta el inventario de red, ve que Los Robles todavía no tiene red y le dice la verdad: «Aún no llega la fibra a su calle y no tengo una fecha para prometerle. Si quiere, la anoto y le aviso apenas se pueda contratar». Clara marca la casilla de permiso y queda en la lista de espera con el código `LE-0089`. No se vendió nada, y fue lo correcto.

Esa misma noche, otra persona escribe desde la casa 220 de Las Acacias. Hay fibra, hay un puerto libre en la caja de su manzana y hay turnos de visita. El agente le cotiza el plan con el precio del catálogo, crea el pedido, reserva el turno que le devolvió la agenda y sigue la instalación hasta que sale su primera factura. Ese sí es el trabajo bien hecho.

Este capítulo cuenta cómo hace las dos cosas el **cerrador de ventas de fibra** (*Fiber Sales Closer* en el plan original, `agente-ventas` en los sistemas), qué le consulta a cada sistema y por qué una buena parte de su valor está en saber decir «todavía no».

## La misión: altas que facturan, no prospectos ni cotizaciones

Una **alta** (*activation*, un cliente nuevo en servicio) cuenta cuando se cumplen tres cosas a la vez: la ONT (*Optical Network Terminal*, terminal de red óptica, el equipo que recibe la fibra en la casa) está **instalada**, el servicio está **activo** en la red y el cliente está en el sistema de cobro, o sea **facturable**. Mientras falte una, hay un prospecto, una cotización o un pedido, pero no un ingreso.

> **Imagínalo así.** Piensa en quien vende cocinas integrales. Un vendedor que cuenta «visitas al salón» y «presupuestos entregados» puede sentirse muy ocupado y no haber vendido ninguna cocina. Uno que cuenta «cocinas instaladas y funcionando» se fija en cosas distintas: que las medidas sean correctas, que el material esté en bodega y que haya fecha de montaje. La firma del contrato es el comienzo del trabajo, no el final.

La diferencia importa porque lo que se mide es lo que se mejora (el capítulo 1 lo explicó: se administran resultados, no actividades). Si al agente se le premiara por cotizaciones enviadas, mandaría miles. Como se le mide por altas que llegan a su primera factura, le conviene que cada paso del camino salga bien, incluso los que pasan después de que él habló.

El agente tiene un dueño en el negocio: Ciro Bermúdez, el gerente comercial. Va en el primer tramo del programa, el piloto de 90 días, junto con el guardián de la retención (capítulo 4). La hipótesis del piloto es modesta y se mide con un grupo de control (capítulo 13): que la conversión de consultas elegibles a altas activas suba, como supuesto ilustrativo, un 5 % relativo respecto de la línea base. Es una hipótesis, no una promesa: el experimento decide.

El camino completo tiene nueve pasos. Cada uno le pregunta algo a un sistema y se detiene si la respuesta no alcanza.

*Diagrama: **Los nueve pasos del cerrador.** Cada fila es un paso del agente, de arriba hacia abajo. A la izquierda va el paso, con lo que hace; en el centro, el sistema que responde (todos los sistemas del negocio, en color siena); a la derecha, qué pasa si el paso no se cumple: sin permiso no se guarda nada, sin red se anota en la lista de espera, sin precio de catálogo no se dice ninguno, sin turno no se promete fecha. La regla de fondo está al pie: el agente pregunta y repite; no inventa. Siglas de la columna central: **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el sistema que guarda a cada cliente y su historia; **GIS** (*Geographic Information System*, sistema de información geográfica), el mapa de la planta; **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones), los que gestionan la red y sus órdenes; y **BSS** (*Business Support Systems*, sistemas de soporte del negocio), los de catálogo, pedidos, facturación y cobranza.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html#05-diagrama-1))

## Canales y disparadores: por dónde llega la venta

Las consultas llegan por varios canales y cada uno tiene su manera de equivocarse.

| Canal | Cómo llega | Cuidado propio |
|---|---|---|
| Web y app | Formulario de cobertura, planes, carrito | La promoción web de diciembre (25 % por tres meses) solo vale aquí |
| WhatsApp | Mensaje de la persona o aviso del operador | Fuera de la ventana de 24 horas solo se escribe con una plantilla (*template*, mensaje preaprobado) y con permiso |
| Llamada | La atiende una persona en Contacto Uno | El agente es copiloto: sugiere y la agente, como Lucía, decide qué decir |
| Tienda y vendedores | Andrés en el mostrador, vendedores puerta a puerta | Un mismo puerto puede venderse a la vez por dos canales |

Los **disparadores** (*triggers*) son los hechos que ponen al agente a trabajar:

- Un formulario de cobertura enviado o una llamada entrante.
- Una visita a la página de planes que no termina en pedido.
- Un **carrito abandonado** (*abandoned cart*): alguien arma su plan y se va sin contratar.
- Una zona nueva que se enciende: Los Robles el día que tenga red.

Todo lo que el agente escribe a una persona pasa antes por las reglas de contacto y consentimiento del motor de decisión (capítulo 3). Aquí solo conviene recordar que un permiso no es eterno ni general: sirve para un propósito y por un tiempo.

## Dirección y cobertura: casas pasadas, factibilidad y puerto libre

El error más caro en una venta de fibra es creer que «hay cobertura» cuando solo la fibra pasa cerca. Para no equivocarse, el agente hace cuatro preguntas distintas, en orden. Cada una la contesta un sistema.

Antes, la dirección. Una dirección escrita a mano no es un dato: «Los Cedros mz 14 c 220» y «los cedros, manzana 14 casa 220» son la misma casa para una persona y dos textos distintos para un sistema. La función `normalize_address` la convierte en un código único como `DIR-ACA-14-220`, y recién con él se puede preguntar por la red.

1. **Casas pasadas** (*homes passed*): ¿la fibra pasa frente a esa casa? Es un dato del GIS, el mapa de la planta. Que la fibra pase no significa que se pueda vender: es solo el punto de partida.
2. **Disponibilidad comercial**: ¿Fibra Ejemplo vende hoy en esa zona? Una zona puede tener fibra y no estar abierta a la venta.
3. **Factibilidad** (*feasibility*): ¿esa casa en particular se puede conectar? Hay que llevar un cable desde la caja hasta la roseta de la casa, la **acometida** (*drop*, el último tramo de fibra), y eso depende de la distancia y de los permisos.
4. **Puerto libre**: ¿la caja de esa manzana tiene un puerto sin cliente? La **NAP** (*Network Access Point*, la cajita de la calle donde la fibra se reparte a unas pocas casas) tiene en Las Acacias 16 puertos por manzana, y cada puerto es una casa.

*Diagrama: **Cuatro preguntas, cuatro direcciones.** Las filas son las preguntas, en el orden en que se hacen; las columnas, cuatro direcciones de Fibra Ejemplo. Verde significa «sí»; rosa, «no»; gris, que la pregunta ya no se hizo porque una anterior falló. La casa 220 pasa las cuatro y se cotiza. La casa 172 pasa tres, pero su caja no tiene puertos libres: no se agenda y pasa al despacho. La casa 45 de Los Robles no tiene red y va a la lista de espera con permiso. El Mirador está en construcción: lista de espera sin fecha.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html#05-diagrama-2))

El agente no decide nada de esto: pregunta, y lo que responde el inventario es lo que dice. Las herramientas que usa llevan nombres como `normalize_address`, `check_coverage` y `check_capacity`; el capítulo 10 explica cómo se diseñan.

Hay un detalle que se aprende a golpes: **consultar no reserva**. Cuando la web miraba la casa 172, la caja de la manzana 11 tenía un solo puerto libre; Andrés, en el mostrador, vendió la casa 170 por ese mismo puerto. Los dos hicieron bien su consulta. Quien llega primero al pedido se queda con el puerto, y el otro recibe un «ya no hay» al intentar crear el suyo. Por eso el agente vuelve a confirmar al crear el pedido (más adelante) y no le promete a la persona un puerto que todavía no es suyo.

Prueba con las direcciones del barrio y mira qué responde cada sistema, y qué diría el agente si hablara de memoria.

> **Laboratorio interactivo: ¿Se puede vender?**
>
> Elige una dirección de Las Acacias, de Los Robles, de El Mirador o la Torre Acacias. Mira, sistema por sistema, qué responde cada uno y dónde se detiene el camino. Cambia el modo del agente a «Improvisa de memoria» y mira qué promesa haría y qué riesgo corre Fibra Ejemplo. En Los Robles, prueba también retirar el permiso de la persona.
>
> Los puertos libres y las respuestas de cada sistema son datos de ejemplo de Fibra Ejemplo. En la vida real cambian cada día: por eso el agente los consulta cada vez y no los recuerda.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html#05-lab-1

## Recomendar el plan sin exagerar y cotizar con todo incluido

Con cobertura confirmada, el agente pregunta antes de ofrecer: cuántas personas viven en la casa, qué hacen con Internet y cuántas pantallas usan a la vez. La tentación de un vendedor es ofrecer siempre el plan más grande. El agente tiene una regla distinta: **el plan más chico que cubra el uso con holgura**, y decirlo con números sencillos.

Con valores orientativos de uso simultáneo (una videollamada ronda los 3 Mbps; una película en HD, unos 5 Mbps; una en 4K, unos 15 Mbps según la guía pública de Netflix), una casa con dos pantallas en 4K (30), dos videollamadas de teletrabajo (6) y dos celulares con video en HD (10) usa unos 46 Mbps a la vez. Con un margen del 50 % para picos y descargas son unos 70 Mbps: **Hogar 200 alcanza y sobra**. El agente lo dice así, y agrega algo honesto: lo que más afecta la experiencia dentro de la casa suele ser el Wi-Fi, no la velocidad contratada (el [capítulo 11 de «ONT»](https://aaramirez.github.io/ont/11-diagnostico-desde-la-casa.html) lo explica y el capítulo 6 de este curso lo usa para ofrecer **Wi-Fi en malla** (*mesh Wi-Fi*, varios puntos que cubren toda la casa como una sola red) cuando corresponde). Venderle a alguien un plan de más produce, a los pocos meses, una baja o un reclamo, que son justo lo que los otros agentes combaten.

Luego viene la **cotización** (*quote*), que no es una cuenta de memoria sino una respuesta del cotizador con cinco partes:

- **Precio de catálogo** con el impuesto incluido (en el ejemplo del curso, 15 %): Hogar 200 cuesta US$ 30, Hogar 500, US$ 45, y Hogar 1000, US$ 65.
- **Promoción**, con su canal y su duración: la de diciembre es del 25 % por tres meses y solo en la web.
- **Instalación**: US$ 40, gratis si la compra se hace por la web.
- **Permanencia**: 12 meses.
- **Vigencia**: hasta cuándo vale la cotización y hasta cuándo la promoción.

Con el cotizador el precio nunca depende de lo que «recuerde» el agente: si cambia el catálogo, cambia la cotización en el mismo instante. Las normas abiertas de **TM Forum** (la asociación de la industria que publica las **API** abiertas, *Application Programming Interface*, interfaces con que un sistema le pide algo a otro) sirven de referencia de nombres: la **TMF679** (*Product Offering Qualification*) califica qué ofertas puede recibir un cliente, la **TMF648** (*Quote Management*) gestiona cotizaciones y la **TMF620** (*Product Catalog Management*), el catálogo. Sirven para ponerse de acuerdo en el lenguaje, no como promesa de que cada sistema las cumpla (el capítulo 10 las trata).

### Práctica (en la terminal): Un cotizador que no inventa

Vas a correr un programa de Python con un mini catálogo, un mapa de cobertura y una función `cotizar` que responde como el agente: solo con lo que dicen esas tablas. No necesitas instalar nada más que Python 3 (con la biblioteca estándar). Guarda este código en un archivo llamado `cerrador.py`:

```
import sys
from decimal import Decimal as D, ROUND_HALF_UP

sys.stdout.reconfigure(encoding="utf-8")

# Las tablas hacen de sistemas de verdad: el agente solo las consulta.
CATALOGO = {"hogar-200": D("30.00"), "hogar-500": D("45.00"), "hogar-1000": D("65.00")}  # impuesto del 15 % incluido
INSTALACION = {"web": D("0.00"), "tienda": D("40.00"), "llamada": D("40.00")}
PROMO_WEB = D("0.25")  # 25 % durante tres meses, solo en la web
COBERTURA = {
    "DIR-ACA-14-220": {"cobertura": "si", "nap": "NAP-ACA-14", "puertos_libres": 9},
    "DIR-ACA-11-172": {"cobertura": "si", "nap": "NAP-ACA-11", "puertos_libres": 0},
    "DIR-ROB-03-045": {"cobertura": "no", "nap": None, "puertos_libres": 0},
}

def centavos(x):
    return x.quantize(D("0.01"), rounding=ROUND_HALF_UP)

def cotizar(direccion, plan, canal, consentimiento):
    cob = COBERTURA.get(direccion)
    if cob is None:
        return "No encuentro esa dirección. Pido que la confirme; no cotizo todavía."
    if cob["cobertura"] != "si":
        if not consentimiento:
            return "Todavía no hay red ahí. Si quiere, puedo anotarlo en la lista de espera: necesito su permiso para avisarle."
        return "Todavía no hay red ahí. Quedó en la lista de espera y le avisaremos cuando haya factibilidad. No puedo prometer fecha."
    if cob["puertos_libres"] == 0:
        return f"Hay red, pero la caja {cob['nap']} no tiene puertos libres. No agendo visita; lo paso al despacho para revisar."
    precio = CATALOGO[plan]
    promo = centavos(precio * (1 - PROMO_WEB)) if canal == "web" else precio
    impuesto = centavos(promo - promo / D("1.15"))
    if canal == "web":
        tarifa = f"US$ {promo} al mes los primeros 3 meses y US$ {precio} después"
    else:
        tarifa = f"US$ {precio} al mes"
    return (f"{plan}: {tarifa} "
            f"(impuesto de US$ {impuesto} incluido). Instalación: US$ {INSTALACION[canal]}. "
            f"Permanencia de 12 meses. Caja {cob['nap']}, quedan {cob['puertos_libres']} puertos libres. "
            f"La fecha la propone la agenda, no yo.")

casos = [
    ("DIR-ACA-14-220", "hogar-500", "web", True),
    ("DIR-ACA-14-220", "hogar-500", "tienda", True),
    ("DIR-ACA-11-172", "hogar-500", "web", True),
    ("DIR-ROB-03-045", "hogar-500", "web", False),
    ("DIR-ROB-03-045", "hogar-500", "web", True),
]
for direccion, plan, canal, permiso in casos:
    print(f"{direccion} | {plan} | {canal} | permiso={permiso}")
    print("   ", cotizar(direccion, plan, canal, permiso))
```

```
# Windows
python cerrador.py

# macOS y Linux
python3 cerrador.py
```

1. Lee las cinco respuestas y compara la primera con la segunda: es el mismo plan y la misma casa, pero cambia el canal.
2. Cambia en `CATALOGO` el precio de `hogar-500` a `"47.00"` y corre otra vez: cambian a la vez las dos cotizaciones de la casa 220 (la web y la tienda), porque el agente no guarda ningún precio. Las otras tres respuestas no cotizan y no cambian.
3. Agrega una dirección nueva a `COBERTURA` con `"cobertura": "en_construccion"` y una línea a `casos` que la use (plan, canal y permiso a tu gusto). Mira que la respuesta es la de «todavía no hay red»: el agente no distingue las excusas, solo lo que dice el sistema.

**Qué observar:** (el programa imprime los decimales con punto, como `33.75`; en el texto usamos coma, como en el resto del curso) la web cotiza US$ 33,75 al mes por tres meses (con US$ 4,40 de impuesto incluido) y US$ 45,00 después, con instalación sin costo; la tienda cotiza US$ 45,00 y US$ 40 de instalación. La casa 172 recibe «no tiene puertos libres» y no se le agenda nada. Los Robles solo recibe un «todavía no», y sin permiso ni siquiera queda anotada. El programa usa `Decimal` para el dinero: con números de coma flotante común (`float`), sumas como 0,1 + 0,2 no dan exactamente 0,3 y los centavos se descuadran.

## El pedido en el BSS: contrato, identidad y un solo pedido

Cuando la persona acepta, el agente crea el pedido en el BSS, el sistema de catálogo, pedidos, facturación y cobranza. Un pedido correcto necesita tres cosas, y las tres son del sistema, no del agente.

**El contrato aceptado.** El BSS guarda quién aceptó, cuándo, por qué canal y qué versión de los términos leyó. El agente no «entiende» que la persona aceptó: presenta los términos y registra la respuesta como evidencia. La referencia pública para el pedido es la **TMF622** (*Product Ordering*).

**La identidad y el antifraude.** Una venta fraudulenta cuesta un equipo, una instalación y una factura que nadie paga. La validación de identidad la hace un servicio aparte; el agente recibe un resultado (aprobado, rechazado o pendiente) y no guarda documentos ni fotos en la conversación. Si queda pendiente, el pedido no sigue solo: lo revisa una persona.

**Un solo pedido.** El mismo clic llega dos veces cuando la red se cae y el sistema reintenta, o cuando la persona aprieta «Contratar» dos veces. Un buen pedido lleva una **clave de idempotencia** (*idempotency key*, un código que hace que repetir la petición no repita el efecto): si llega dos veces, el BSS devuelve el pedido ya creado y no abre otro. El capítulo 10 explica el mecanismo; aquí basta saber que sin él habría dos instalaciones agendadas para una sola venta.

*Diagrama: **Los estados de una venta.** Ocho cajas, en dos hileras. Arriba, en rosa, lo que el agente escribe (siempre por la puerta de herramientas y con recibo): la cotización vigente, el contrato aceptado, la validación de identidad y el pedido creado. Abajo empieza con la visita reservada, que también escribe el agente, y sigue en siena con lo que registran los sistemas de registro: la ONT instalada, el servicio activo y la primera factura. De ahí el agente solo lee y avisa. La venta se cuenta como cerrada en la primera factura, no en el pedido.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html#05-diagrama-3))

## La visita: solo con un turno confirmado por la agenda

Al agente le cuesta resistirse a decir «mañana». Es una frase amable y casi siempre falsa. Las fechas no salen del agente: salen de la **agenda de campo** (*field service scheduling*), el sistema que sabe qué cuadrillas hay, en qué zona trabajan y cuánto tiempo toma cada tipo de visita (el [capítulo 4 de «Gestión de servicio en campo»](https://aaramirez.github.io/gestion-de-servicio-en-campo/04-agenda-y-capacidad.html) la explica).

El flujo es corto. El agente pide los turnos libres para esa casa (`get_installation_slots`); la agenda devuelve algunos, o ninguno; el agente se los muestra a la persona; y reserva uno solo si la persona lo elige. Si no hay turnos esta semana, lo dice: «el primer turno disponible es el lunes». Nunca inventa uno para cerrar la conversación.

La razón es práctica. Una visita agendada sin respaldo de la agenda es una visita que la cuadrilla no puede cumplir, y una instalación fallida es la fuente más cara de cancelaciones tempranas: la persona decidió, esperó y nadie llegó.

## Seguir la venta hasta la primera factura y recuperar abandonos

Crear el pedido no termina el trabajo. El agente vigila cuatro hitos: la instalación hecha, el servicio activo, la primera factura emitida y, un poco después, que la persona siga como cliente a los 30 y 90 días. Para eso consulta el estado del pedido (`get_order_status`) y recibe avisos de los otros sistemas cuando algo cambia. **No repara** lo que se atasca: si el pedido queda trabado entre el BSS y el OSS, lo toma el agente de recuperación de activaciones (capítulo 7), con su propio flujo y sus propias herramientas.

Un último frente son los **abandonos**: la persona que armó su carrito y se fue, o la que pidió una cotización y no respondió. El agente puede escribirle, pero con tres límites. Solo por un canal y a una hora en que la persona dio su permiso; una vez o dos, no sin parar; y sin presionar con una escasez falsa («última oferta, solo hoy») que la promoción no tenga. Más recordatorios no son más resultados.

Los números con que se juzga al agente salen del embudo (*funnel*), la cuenta de cuántas personas pasan de una etapa a la siguiente:

- **Conversión** de consulta a instalación y a factura (*conversion rate*).
- **Abandono por etapa**: dónde se va la gente.
- **Tiempo de venta a activación**: cuántos días pasan entre el «sí» y el servicio.
- **Pedidos incorrectos**: pedidos que hubo que corregir o cancelar.
- **Cancelación temprana** a 30 y 90 días.
- **Costo de adquisición incremental** (*CAC*, *customer acquisition cost*), que define el capítulo 2: con US$ 6.000 al mes de operación y 90 altas incrementales, US$ 66,67 por alta.

El laboratorio siguiente deja mover las tasas de un embudo de ejemplo de Fibra Ejemplo y mirar dónde se pierden las altas. Prueba con la línea base y luego con el escenario con agente, y fíjate en qué etapa un punto más vale más.

> **Laboratorio interactivo: Embudo de la venta**
>
> Mueve la tasa de cada etapa del camino (cobertura, cotización, pedido, instalación, activación y primera factura) y mira en el embudo dónde se pierden las consultas, cuántas altas llegan a facturar y cuánta contribución mensual suman. Los botones cargan una línea base y un escenario con el agente; compara cuál etapa deja más ganancia por punto.
>
> Cada porcentaje es la parte que pasa de una etapa a la siguiente. Las tasas de la línea base y del escenario son supuestos del curso para Fibra Ejemplo; las reales salen de medir el embudo. La contribución usa el ARPU de US$ 42 (impuesto incluido) y el margen del 45 % del escenario del curso. Con unos 2.000 pedidos al mes y un fallout del 10 %, Fibra Ejemplo activa unas 1.800 altas: la línea base da 1.803 tras la activación y 1.767 tras la primera factura.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html#05-lab-2

Fíjate en lo que el laboratorio hace evidente: un punto más en la cotización o en la firma del pedido (etapas con tasa del 50 %) suma unas 35 altas al mes, casi el doble que un punto más en la instalación (unas 19). El esfuerzo rinde más donde el embudo es más angosto, y el agente toca varias etapas a la vez. Con las tasas de la línea base, 10.000 consultas dan unos 2.000 pedidos aceptados al mes, que es el volumen de Fibra Ejemplo; con un **fallout** (*fallout*, pedidos que se salen del camino automático) del 10 % quedan unas 1.803 altas activadas (unas 1.800) y, tras la primera factura, 1.767.

## El caso de Los Robles: la lista de espera de Clara Vargas

Volvamos a Clara. La noche del 14 de octubre se fue a la lista de espera con el código `LE-0089`, ligada a la oportunidad `OP-10937` y al contacto `C-000944`. En el CRM, la lista de Fibra Ejemplo tiene 148 anotaciones, 112 de ellas en Los Robles. Ninguna reservó puerto ni recibió fecha (el [capítulo 5 de «Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html) cuenta cómo se guarda esa demanda).

Supón que un día Los Robles se enciende. El agente de ventas entra en acción, y esto es lo que hace, en el orden de la figura:

1. Recibe el aviso del inventario de red: la zona tiene red.
2. Le pide al CRM quién espera y **solo conserva a quienes tienen un permiso vigente**. Haber marcado una casilla en octubre no autoriza escribirle a cualquiera, por cualquier canal, para siempre.
3. **Vuelve a verificar casa por casa.** Que la zona tenga red no significa que cada casa tenga factibilidad y puerto: la acometida a la casa 45 puede ser más larga que la de la casa 12.
4. Escribe en una **oleada**, no a toda la lista a la vez: el CRM ya mostró que se escribe a tantas personas como instalaciones caben en la semana, dividido por la tasa de respuesta esperada. Con 30 instalaciones y una respuesta supuesta del 35 %, la primera oleada es de unas 86 personas.
5. Cuando Clara responde, cotiza con el precio y la promoción **de ese día**, no los de octubre, y pide a la agenda los turnos que sí existen.

*Diagrama: **Cuando llega la red.** Cinco participantes: el inventario de red, el agente de ventas, el CRM con su lista de espera, Clara Vargas y la agenda de campo. ① El inventario avisa que Los Robles tiene red. ② El agente pregunta al CRM quién espera. ③ El CRM responde con las 112 anotadas en Los Robles y se queda solo con las que tienen permiso vigente. ④ y ⑤ El agente confirma con el inventario, casa por casa, que hay red y puerto. ⑥ Escribe a Clara con una plantilla aprobada. ⑦ Ella responde que sí quiere. ⑧ El agente pide a la agenda los turnos libres. ⑨ Le manda una cotización vigente y un turno confirmado. Las flechas punteadas son respuestas.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/05-cerrador-de-ventas.html#05-diagrama-4))

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región puso un asistente de venta que decidía la cobertura por el código postal: si el código estaba en la lista de zonas con fibra, respondía «sí». Funcionó bien en los barrios del centro y mal en los bordes, porque un mismo código postal incluía calles con fibra y calles sin ella. Durante un trimestre vendió instalaciones que la cuadrilla no pudo hacer. El arreglo fue sencillo y doloroso a la vez: dejar de decidir la cobertura en el asistente y preguntársela, dirección por dirección, al inventario de red. Bajaron las ventas del primer mes y bajaron más las visitas fallidas y las cancelaciones.

> **En la práctica.** Cuando el agente no puede vender, lo que dice cuenta tanto como lo que calla. Una respuesta honesta tiene tres partes: qué es verdad («todavía no llega la fibra a su calle»), qué no sabe («no tengo una fecha confirmada») y qué sí puede hacer («la anoto y le aviso; ¿me da permiso?»). Es lo que Lucía haría si atendiera ella la llamada, y lo que el agente le sugiere cuando es copiloto. Una persona que recibe un «todavía no» claro vuelve; una que recibe un «sí» falso, se va con razón y habla mal.

### Pruébate

- **¿Por qué una ONT instalada no basta para contar una venta?**
  Respuesta: Porque un alta cuenta cuando está instalada, activa y facturable. Falta el servicio activo en la red y la primera factura; mientras tanto es un pedido, no un ingreso.
- **¿Cuál es la diferencia entre «casas pasadas» y «puerto libre»?**
  Respuesta: Casas pasadas dice que la fibra pasa frente a la casa; puerto libre dice que la caja de esa manzana tiene un puerto sin cliente. Puede haber lo primero y no lo segundo, como en la casa 172.
- **Una consulta de cobertura de Las Acacias dice que queda un puerto libre. ¿Por qué el agente lo vuelve a confirmar al crear el pedido?**
  Respuesta: Porque consultar no reserva: otro canal pudo tomar ese puerto en el medio, como cuando Andrés vendió la casa 170 por el último puerto de la caja de la manzana 11.
- **¿Por qué el programa del cotizador usa `Decimal` y no `float` para el dinero?**
  Respuesta: Porque `float` guarda aproximaciones binarias: 0,1 + 0,2 no da exactamente 0,3 y los centavos se descuadran al sumar muchas cifras. `Decimal` trabaja con centavos exactos.
- **¿Cuánto cuesta por la web, en la promoción de diciembre, un Hogar 500 (precio de catálogo US$ 45)?**
  Respuesta: US$ 33,75 al mes durante tres meses (25 % menos), con US$ 4,40 de impuesto incluido, y US$ 45 después; la instalación va sin costo por la web.
- **¿Qué pasa si la agenda no devuelve ningún turno?**
  Respuesta: El agente lo dice y no promete fecha: ofrece el primer turno que la agenda muestre, o avisa que lo pasa a despacho. Nunca inventa una fecha para cerrar la venta.
- **Con las tasas de la línea base del laboratorio, 10.000 consultas dan unas 1.767 altas facturando. Si la cobertura sube de 80 % a 85 % y lo demás no cambia, ¿cuántas altas salen?**
  Respuesta: Unas 1.877: 1.767 × 85 ÷ 80 ≈ 1.877. La cobertura multiplica todo lo que viene después.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la geocodificación y por qué una misma dirección escrita de dos maneras puede dar dos puntos distintos en un mapa?
   Pista: busca «geocoding address matching».
2. ¿Qué es KYC (*know your customer*) y qué suele verificar un servicio de identidad antes de aprobar una venta?
   Pista: busca «KYC verificación de identidad».
3. ¿Cómo se construye el mapa de la planta en un GIS y qué distingue una «casa pasada» de una casa que de verdad se puede conectar?
   Pista: busca «homes passed vs homes connected FTTH».
4. ¿Hasta qué distancia conviene tender una acometida de fibra y qué se hace cuando la casa queda más lejos?
   Pista: busca «FTTH drop cable length limit».
5. ¿Por qué en muchos países el precio al público se publica con el impuesto incluido, y en qué cambia la cuenta frente a mostrarlo aparte?
   Pista: busca «tax-inclusive pricing consumer».

### Para saber más

- [Factibilidad y disponibilidad: capítulo 4 de «Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/04-factibilidad-y-disponibilidad.html) · lectura
- [Demanda sin cobertura: capítulo 5 de «Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/05-demanda-sin-cobertura.html) · lectura
- [El pedido: capítulo 5 de «BSS»](https://aaramirez.github.io/bss/05-el-pedido.html) · lectura
- [De prospecto a cobro: capítulo 13 de «Arquitectura de los sistemas de un telco»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/13-de-prospecto-a-cobro.html) · lectura
- [TMF679, Product Offering Qualification API (TM Forum, inglés)](https://github.com/tmforum-apis/TMF679_ProductOfferingQualification) · norma
- [TMF622, Product Ordering API (TM Forum, inglés)](https://github.com/tmforum-apis/TMF622_ProductOrder) · norma
- [Recomendaciones de velocidad de Internet para ver video (Netflix, inglés)](https://help.netflix.com/en/node/306) · referencia
- [Python: el módulo decimal](https://docs.python.org/3/library/decimal.html) · referencia
