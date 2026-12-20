---
titulo: "De cinco bots sueltos a un portafolio de agentes"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 01 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De cinco bots sueltos a un portafolio de agentes

*Un operador pierde dinero en cinco lugares muy concretos. Este capítulo los recorre uno por uno, presenta el agente que ataca cada fuga, explica por qué los cinco se construyen sobre una sola plataforma y dice qué decisiones le pide Fibra Ejemplo a su comité.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html.

Es lunes, ocho y media de la mañana, y en la sala del comité de Fibra Ejemplo hay una sola diapositiva proyectada. Ciro Bermúdez, el gerente comercial, la lee en voz alta: el mes pasado se dieron de baja unos 1.500 clientes de los 100.000 que tiene el operador. «Y un tercio de esos se fue por algo que teníamos arreglo», dice: un cable que tardó en repararse, una factura que nadie explicó.

Fernando, el gerente de tecnología, abre su carpeta. «Tengo cinco propuestas, de cinco áreas, de cinco proveedores distintos. Un robot de retención, uno de ventas, uno de ofertas, uno de pedidos y uno de facturación. Cada uno pide su propio acceso al **CRM** (*Customer Relationship Management*, el sistema donde viven los clientes y sus casos), su propio acceso a la facturación y su propio presupuesto.» Silvana Ocampo, la arquitecta de sistemas, ya está dibujando en la pizarra cinco cajas con quince flechas que salen hacia los mismos tres sistemas. Se detiene y pregunta: «¿Cuál de los cinco va a decirle al cliente la verdad cuando los otros cuatro le digan algo distinto?».

Esa pregunta es el hilo de este curso. Un agente de inteligencia artificial puede ayudar a un operador a crecer, pero solo si se construye como una **capacidad compartida** y no como cinco juguetes sueltos, y solo si alguien puede demostrar, con números, que el dinero que dice mover es de verdad suyo. Este primer capítulo presenta el programa completo: las cinco fugas, los cinco agentes, la regla que los gobierna, la plataforma que comparten y las decisiones que se le piden al comité. Los demás capítulos entran en cada pieza.

## Las cinco fugas del crecimiento

Un operador de fibra gana dinero mientras un cliente paga su factura cada mes. Casi todo su crecimiento se decide en cinco lugares del camino del cliente, y en cada uno hay una **fuga** (*leak*): un punto donde el dinero se escapa sin que nadie lo decida.

*Diagrama: **El camino del cliente y las cinco fugas.** Arriba, de izquierda a derecha, las siete etapas de la vida de un cliente de Fibra Ejemplo: desde que consulta hasta que se da de baja. Debajo, cada barra naranja marca el tramo donde se escapa el dinero y dice cuál es la fuga, qué agente la ataca y qué caso de Fibra Ejemplo la ilustra. Las barras se solapan en algunas etapas a propósito: la venta que se atasca después del pedido pertenece a dos fugas distintas según el momento en que se pierde.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html#01-diagrama-1))

**Fuga 1: bajas evitables.** Un cliente se da de baja por algo que se podía resolver. Rosa Aguirre, de la casa 266, tenía el plan Hogar 200 desde febrero. En agosto recibió una oferta de la competencia y se fue. Nadie en Fibra Ejemplo la vio venir: cuando el sistema registró su baja, ya era tarde. Un agente que hubiera mirado su historial a tiempo habría tenido semanas para preguntarse por qué. Del **churn** (*customer churn*, la tasa de clientes que se dan de baja) de Fibra Ejemplo, **1,5 % mensual**, el equipo calcula que un tercio es **evitable**: problemas de servicio o de factura, no una mudanza ni un cambio de ciudad.

**Fuga 2: ventas que no se instalan.** Clara Vargas vive en Los Robles, un barrio al que Fibra Ejemplo todavía no llegó. Consultó por la web, alguien le dijo «lo vemos» y su nombre quedó en una lista de espera, la `LE-0089`. Una consulta mal respondida, una cotización sin seguimiento o una visita que nadie agenda: cada venta que no termina en una instalación es dinero que se perdió antes de empezar a facturar.

**Fuga 3: mejoras que nadie ofrece a tiempo.** Sofía tiene el Wi-Fi flojo en el cuarto del fondo. Su plan alcanza, pero el equipo de la casa no. Un Wi-Fi en malla, de US$8 al mes, resolvería su problema, y nadie se lo ofrece. Elena, la primera clienta de Las Acacias, tenía un plan de 200 megas antes de la campaña de noviembre y su familia ya usaba más; la campaña «Sube a 500» le llegó, pero a una lista de 92 clientes entre muchos más que podían necesitarla.

**Fuga 4: pedidos atascados.** En la casa 238 de Las Acacias, la tarea de alta de la **ONT** (*Optical Network Terminal*, el equipo de fibra que está dentro de la casa) murió en la mitad del camino dentro del gestor de la **OLT** (*Optical Line Terminal*, el equipo de la central al que llegan las fibras de un barrio). La venta se había hecho, el pedido `PC-49238` estaba aceptado y la orden de servicio `OS-95238` seguía abierta, sin primera factura. Nadie la miraba, porque en cada sistema, por separado, «no había error».

**Fuga 5: servicios que se prestan sin cobrarse.** Diego Fuentes, cliente 48221 de la casa 221, navega todos los días y nunca recibe una factura: el servicio está activo, pero el contrato nunca llegó a facturación. Nora Vidal, cliente 48203 de la casa 203, vive el error contrario: la dieron de baja en la red y la siguen facturando: ya pagó dos facturas de US$45 que no debía. Las dos son fugas: una a favor del cliente (Diego navega sin pagar) y otra en contra de la clienta (a Nora le cobran de más), y las dos cuestan dinero y confianza.

La tabla resume el recorrido. Úsala como mapa para el resto del curso.

| Fuga | Caso de Fibra Ejemplo | Agente que la ataca | Capítulo |
|---|---|---|---|
| 1. Bajas evitables | Rosa Aguirre y Héctor Salinas | `agente-retencion` | 4 |
| 2. Ventas que no se instalan | Clara Vargas, de Los Robles | `agente-ventas` | 5 |
| 3. Mejoras no ofrecidas | Sofía y la campaña «Sube a 500» | `agente-oferta` | 6 |
| 4. Pedidos atascados | La casa 238 de Las Acacias | `agente-activaciones` | 7 |
| 5. Ingresos no cobrados | Diego Fuentes y Nora Vidal | `agente-ingresos` | 8 |

Antes de seguir, mueve las fugas en el laboratorio. Verás cuántos casos hay en cada una, cuánto vale cada caso y qué parte podría mover un agente.

> **Laboratorio interactivo: Mapa de fugas**
>
> Elige una fuga de Fibra Ejemplo y mira en qué tramo del camino del cliente se escapa el dinero. Después cambia cuántos casos hay al mes y qué porcentaje logra mover el agente, y mira cuánto vale ese movimiento en contribución. Los números de las fugas 2 a 5 son supuestos del laboratorio, no mediciones: ponles los tuyos.
>
> Valores fijos: ARPU de US$42 al mes, margen de contribución del 45 % y seis meses de permanencia, los mismos del capítulo 2. Solo la fuga 1 usa un dato de Fibra Ejemplo (1.500 bajas al mes, un tercio evitable); las otras cuatro son supuestos para jugar.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html#01-lab-1

## Qué es un agente de IA y en qué se diferencia de un chatbot y de una campaña

> **Imagínalo así.** Piensa en tres formas de llegar a un cliente. La **campaña** es un volante que se reparte en todo el barrio: el mismo papel para todos, sin saber quién lo lee. El **chatbot** es el mostrador de informes: alguien pregunta, él responde lo que está en su cuaderno y, si la pregunta se sale del cuaderno, llama a una persona. El **agente** es un empleado nuevo y muy buen lector: le dan un objetivo («que este cliente no se vaya por un problema que podemos arreglar»), una carpeta con la historia del cliente, un teléfono para consultar a los sistemas de la empresa y un reglamento que dice hasta dónde puede llegar. Mira el caso, piensa qué conviene hacer, consulta lo que haga falta y propone una acción; si la acción pasa el reglamento, se ejecuta.

Un **agente de IA** (*AI agent*, agente de inteligencia artificial) es un programa que usa un **modelo de lenguaje** (*large language model*, LLM: un modelo entrenado con muchísimo texto que sabe leer, resumir y redactar) para cumplir un objetivo en varios pasos. A diferencia de un programa de siempre, que sigue un guion fijo, el agente decide en cada paso qué hacer a continuación. Tiene cuatro piezas:

1. **Un objetivo** concreto y medible: bajar las bajas evitables, no «ser útil».
2. **Contexto**: lo que sabe del caso (tickets, cortes, facturas, ofertas anteriores) armado para esta tarea y no más.
3. **Herramientas** (*tools*): funciones con las que consulta o pide acciones a los sistemas de la empresa, como «dame las facturas de este cliente» o «agenda una visita».
4. **Un ciclo con freno**: mirar, pensar, usar una herramienta, mirar el resultado y repetir, hasta cumplir el objetivo o toparse con un límite. El límite lo ponen las reglas y las personas, no el modelo.

*Diagrama: **Campaña, chatbot y agente, cinco preguntas.** Tres columnas, una por forma de llegar al cliente, y cinco filas con las preguntas que las distinguen: quién empieza, qué sabe del cliente, qué hace, dónde se detiene y cómo se juzga. La campaña mueve a todos igual; el chatbot responde y deriva; el agente arma el contexto del caso, recomienda y pide acciones dentro de un permiso, y es la única de las tres que se juzga por un resultado contra un grupo de control (clientes parecidos que no lo reciben). Las tres tienen su lugar: el agente no reemplaza a la campaña ni al chatbot, los usa.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html#01-diagrama-2))

En Fibra Ejemplo conviven las tres. La campaña «Sube a 500» manda un mensaje a 92 clientes con Hogar 200. El chatbot de atención contesta «¿hasta cuándo puedo pagar mi factura?». El agente de retención, en cambio, empieza cuando alguien dice «quiero darme de baja»: junta el historial de ese cliente, mira si hubo una falla en su cuadra, propone arreglarla o compensarla (con una visita técnica si hace falta) y, solo si no hay un problema con arreglo, estudia con el reglamento qué descuento está permitido.

Dos precisiones para no sobrevender. Primero, un agente no es una persona: puede equivocarse, y por eso todo el diseño del curso parte de la idea de que **el agente propone y alguien más decide**. Segundo, este curso no enseña a construir un agente desde adentro; eso lo hacen «Cómo construir un arnés» (el armazón de herramientas, permisos y ciclo que rodea al modelo) y «Frameworks de agentes». Aquí interesa lo que un agente significa para el negocio. Si lo que necesitas es el chatbot de atención, está en «Cómo construir chatbots empresariales»: [chatbots](https://aaramirez.github.io/chatbots-empresariales/temario.html), [arneses](https://aaramirez.github.io/arneses/temario.html) y [frameworks](https://aaramirez.github.io/frameworks-de-agentes/temario.html).

## El portafolio: cinco agentes, cinco misiones

El portafolio de Fibra Ejemplo tiene cinco agentes, uno por fuga. El plan del programa los nombró primero en inglés; aquí se dicen una vez bilingües y, de ahí en adelante, con su nombre en español y su identificador técnico, que es el que aparece en los sistemas.

| Agente (identificador) | Nombre original | Misión en una frase | Qué mueve |
|---|---|---|---|
| **Guardián de la retención** (`agente-retencion`) | *Retention Guardian* | Atender la intención de baja, encontrar la causa y proponer la acción permitida, sin regalar descuentos. | Margen de los clientes que se quedan |
| **Cerrador de ventas de fibra** (`agente-ventas`) | *Fiber Sales Closer* | Llevar a un interesado desde la consulta de cobertura hasta una alta instalada, activada y facturable. | Altas netas |
| **Siguiente mejor oferta** (`agente-oferta`) | *Next Best Offer*, NBO | Detectar cuándo un cliente necesita más velocidad o un servicio adicional y ofrecérselo. | Ingreso y margen por cliente (**ARPU**, *Average Revenue Per User*, ingreso medio por usuario) |
| **Recuperación de activaciones** (`agente-activaciones`) | *Activation Recovery* | Vigilar los pedidos entre la venta y la primera factura y destrabarlos o escalarlos. | Pedidos que llegan a facturar |
| **Aseguramiento de ingresos** (`agente-ingresos`) | *Revenue Assurance* | Comparar contrato, servicio activo y factura, clasificar las diferencias y proponer correcciones. | Ingreso legítimo cobrado |

Los dos primeros son los que arrancan. Retención y venta pegan directamente en el dinero y dependen de menos sistemas del lado de la red; por eso van en el **producto mínimo viable** (*MVP*, *minimum viable product*), el primer tramo de 90 días con alcance recortado a lo esencial para probar la idea. Los otros tres entran entre los meses 4 y 12, y el de activaciones espera a que alguien documente los estados, los dueños y los eventos de los pedidos: sin eso no hay nada que vigilar.

Cada agente tiene su capítulo: retención en el 4, ventas en el 5, siguiente mejor oferta en el 6, activaciones en el 7 y aseguramiento de ingresos en el 8. Para trabajar, los cinco comparten un mismo mapa de sistemas del operador, que el curso «Arquitectura de los sistemas de un telco» dibuja completo: el **CRM**, donde viven los contactos y los casos; el **BSS** (*Business Support Systems*, sistemas de soporte del negocio), donde viven los precios, los pedidos y las facturas; y el **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones), donde viven el inventario de la red y las órdenes técnicas. Los tres tienen su curso: [CRM](https://aaramirez.github.io/sistemas-crm/temario.html), [BSS](https://aaramirez.github.io/bss/temario.html) y [OSS](https://aaramirez.github.io/oss/temario.html). Este curso los usa, no los explica.

## La regla de oro: la IA interpreta; las reglas y los sistemas validan y ejecutan

Si hay una sola idea que debe quedar de este capítulo es esta: **un modelo de lenguaje es muy bueno entendiendo una situación y mediocre cuidando un precio**. Por eso el programa le reparte el trabajo así.

- **La IA interpreta, recomienda y coordina.** Lee el caso, entiende qué le pasa al cliente, ordena la información, propone qué hacer y pide a las herramientas lo que necesita.
- **Las reglas validan.** Un **motor de reglas** (*rules engine*) revisa de forma determinista, es decir, siempre igual para la misma entrada, si lo propuesto está permitido: si el cliente es elegible, si el descuento cabe en el tope, si tiene consentimiento para que se le contacte.
- **Los sistemas de registro ejecutan y confirman.** Un **sistema de registro** (*system of record*) es el sistema que es dueño oficial de un dato: el catálogo manda en el precio, el CRM en el cliente, el BSS en el pedido y la factura, el OSS en el inventario y la cobertura. Cuando una acción se ejecuta, se ejecuta *allí*, y después se vuelve a preguntarle a ese sistema si de verdad quedó hecha.

*Diagrama: **La regla de oro, paso por paso.** De izquierda a derecha, las seis etapas por las que pasa una acción: el evento que despierta al agente, dos etapas de la IA (interpretar y recomendar), la validación de las reglas, la ejecución de la herramienta en el sistema de registro y la confirmación final. Abajo, el caso de Héctor Salinas recorre las mismas seis etapas: de «quiero darme de baja» a una verificación del servicio confirmada en la agenda. La IA aparece solo en las etapas 2 y 3; todo lo que cambia el mundo real pasa antes por una regla y termina confirmado por un sistema.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html#01-diagrama-3))

El ejemplo de Héctor Salinas, el de la casa 118, muestra la regla en acción. Un lunes se quedó sin Internet por un cable de distribución cortado y, a las 9:00, llamó para decir que se daba de baja. El agente de retención lee el historial: hay un caso masivo abierto, `CS-20455`, que afecta a su manzana. Interpreta: la causa de la queja es la falla, no el precio. Recomienda: disculparse, informar el tiempo estimado de reparación, programar una verificación del servicio 24 horas después de que vuelva y, ya restablecido, compensar la interrupción con un crédito. No hace falta visita: la cuadrilla empalma el cable en la calle. Las reglas validan: nada de eso es un descuento ni cuesta margen más allá del crédito, que calcula el BSS. El sistema de campo entrega el tiempo estimado, la agenda reserva la verificación y devuelve la hora, y el agente se la dice a Héctor. En ningún paso el modelo tocó un precio ni inventó una hora: el tiempo salió del sistema de campo y la hora de la verificación, de la agenda.

Lo mismo vale al revés. Si el modelo propone un 40 % de descuento por 12 meses, las reglas lo rechazan, porque la política de retención de Fibra Ejemplo permite hasta un 20 % por seis meses. El rechazo no depende de que el modelo «entienda» la política: es una comparación de números. Pruébalo tú.

### Práctica (en la terminal): Un agente que propone y una regla que dice que no

Vas a ejecutar un programa muy corto de Python (la versión 3.9 o posterior; si no la tienes, se descarga gratis en python.org) en el que un «agente» de juguete propone una acción para dos clientes y un validador de reglas decide si pasa. No usa claves, internet ni nada que instalar. Guarda el código con el nombre `regla_de_oro.py`.

```
# regla_de_oro.py
# La IA propone; las reglas validan; el sistema de registro ejecuta.
POLITICA = {"descuento_maximo": 0.20, "meses_maximos": 6}
CATALOGO = {"hogar-500": 45.00}  # el precio sale del catálogo, nunca del modelo

def agente_propone(cliente):
    """Hace el papel del modelo de lenguaje: interpreta y recomienda. Puede equivocarse."""
    if cliente["causa"] == "cable cortado":
        return {"accion": "verificar_y_compensar"}
    return {"accion": "descuento", "porcentaje": 0.40, "meses": 12}

def reglas_validan(propuesta):
    """Determinista: la misma entrada da siempre la misma respuesta."""
    if propuesta["accion"] != "descuento":
        return True, "no es un descuento"
    if propuesta["porcentaje"] > POLITICA["descuento_maximo"]:
        return False, "descuento por encima del tope de la política"
    if propuesta["meses"] > POLITICA["meses_maximos"]:
        return False, "más meses de los permitidos"
    return True, "dentro de la política"

def ejecutar(cliente, propuesta):
    """Aquí hablaría el sistema de registro (BSS, agenda). En el juguete, solo imprime."""
    if propuesta["accion"] == "descuento":
        mensual = CATALOGO["hogar-500"] * propuesta["porcentaje"]
        return "BSS: descuento de US$%.2f al mes durante %d meses" % (mensual, propuesta["meses"])
    return "Agenda: verificación del servicio a las 24 h confirmada; el BSS calcula el crédito"

for cliente in [{"nombre": "Héctor Salinas", "causa": "cable cortado"},
                {"nombre": "Rosa Aguirre", "causa": "oferta de la competencia"}]:
    propuesta = agente_propone(cliente)
    ok, motivo = reglas_validan(propuesta)
    print(cliente["nombre"], "| propone:", propuesta)
    print("   reglas:", "PASA" if ok else "RECHAZA", "-", motivo)
    print("   resultado:", ejecutar(cliente, propuesta) if ok else "se escala a la supervisora (Mónica)")
```

```
# Windows
python regla_de_oro.py

# macOS y Linux
python3 regla_de_oro.py
```

1. Ejecuta el programa y lee las dos líneas de cada cliente.
2. Cambia en `agente_propone` el `0.40` por `0.15` y los `12` por `6`, y vuelve a ejecutar.
3. Agrega una regla nueva: que un descuento solo pase si el cliente no tiene una falla de servicio abierta. Decide tú de dónde saldría ese dato.

**Qué observar:** con la primera propuesta de Rosa, la regla dice RECHAZA aunque el «modelo» haya sonado muy seguro; con la corrección pasa, y el importe del descuento sale del catálogo, no del modelo. Fíjate en que cambiar la política (el diccionario del principio) no obliga a tocar al agente: las reglas son una pieza aparte. Si en el paso 3 no sabes de dónde sacar el dato de la falla, ya descubriste por qué el capítulo 9 habla de sistemas de registro.

La regla de oro tiene una consecuencia práctica que verás en cada capítulo: **cuando un agente falla, casi siempre falla en la parte de interpretar, y casi nunca en la de ejecutar**, porque lo segundo está bloqueado por las reglas. Esa es la gracia del diseño. Un agente que se equivoca en cuál es la causa de la queja es un mal día; un agente que se equivoca en el precio que cobra es un incidente.

## Administrar resultados, no actividades

La primera pregunta que hace un gerente cuando oye hablar de agentes es: «¿cuántos mensajes manda?». Es la pregunta equivocada. Un agente que manda diez mil mensajes y un agente que manda cien pueden valer exactamente lo mismo, o el segundo valer mucho más. Lo que se mide es lo que cambió gracias a él.

> **Imagínalo así.** Piensa en un vendedor de seguros cuyo jefe solo cuenta cuántas llamadas hace. Dentro de un mes, hará muchas llamadas. Otro vendedor, cuyo jefe cuenta pólizas vigentes después de un año, hará menos llamadas, pero las que haga las hará a la persona correcta. La cantidad de actividad es fácil de medir y por eso es peligrosa: se parece a un resultado y no lo es.

Para cada fuga hay una **actividad** que se cuenta fácil y un **resultado** que importa:

| Agente | Actividad (no prueba nada) | Resultado (lo que se administra) |
|---|---|---|
| Retención | Casos atendidos, descuentos ofrecidos | Margen de los clientes que se quedaron, frente a quienes no recibieron al agente |
| Ventas | Cotizaciones enviadas, chats cerrados | Altas instaladas, activadas y facturando a los 30 y 90 días |
| Siguiente mejor oferta | Ofertas mostradas, aceptación | Margen causado, descontadas las reversas, frente al grupo de control |
| Activaciones | Alertas generadas, reintentos | Pedidos que llegan a la primera factura y días ganados |
| Ingresos | Diferencias detectadas | Dinero cobrado y confirmado, sin falsos positivos |

Hay una razón más profunda para desconfiar de la actividad: muchas de esas acciones habrían ocurrido igual. Si a un cliente que ya pensaba quedarse se le manda un descuento, el cliente se queda... y el descuento fue un costo, no un logro. Si a los cien mil clientes se les manda «Sube a 500», algunos habrían subido solos. La única manera de saber qué fue causado por el agente y qué habría pasado igual es **compararlo con un grupo parecido que no lo recibió**: un **grupo de control** (*control group*). Cómo se arma, cómo se mide y cuántos clientes hacen falta es tema del capítulo 13; aquí basta con retener la regla: **un agente sin grupo de control es una opinión, no un resultado.**

El capítulo 2 pone los resultados en un árbol y fija las fórmulas con que Finanzas los cuenta. Mientras tanto, esta es la frase de trabajo del programa: **un agente vale por el margen que mueve, no por los mensajes que manda.**

## Por qué una plataforma compartida y no cinco arquitecturas

Volvamos a la pizarra de Silvana. Cinco agentes, cada uno construido de punta a punta por su propio equipo, necesitan, cada uno, las mismas cinco cosas:

1. **Identidad**: saber quién es el cliente, quién es el empleado que lo atiende y qué agente actúa, para que cada acción quede a nombre de alguien.
2. **Contexto**: reunir el historial del cliente de forma ordenada, solo con lo que la tarea necesita.
3. **Herramientas**: las funciones que consultan o piden acciones al CRM, al BSS y al OSS, con su validación y su registro.
4. **Políticas**: las reglas de elegibilidad, topes de descuento, consentimiento y permisos.
5. **Evaluación**: las pruebas previas, la vigilancia en producción y la medición de resultados.

Si cada agente trae las suyas, el operador paga cinco veces la identidad, cinco veces las integraciones con los mismos tres sistemas, cinco veces las revisiones de seguridad y cinco veces la evaluación. Peor: lo que cinco equipos construyen por separado no se parece. Cada bot tendrá su propia idea de qué es «un cliente», su propia versión de la política de descuentos y su propio registro. Un mismo cliente puede recibir, el mismo día, una oferta de retención con 20 % de descuento y una oferta de mejora de plan al precio de lista. Nadie se enteró, porque no se hablan.

La alternativa es construir esas cinco piezas **una sola vez**, como una plataforma, y que los cinco agentes sean capas finas encima: su misión, su flujo y sus casos difíciles. Sumar el sexto agente cuesta lo que cuesta su misión, no una arquitectura nueva.

*Diagrama: **Cinco bots sueltos frente a una plataforma.** A la izquierda, cada agente se conecta por su cuenta al CRM, al BSS y al OSS: son quince conexiones, cada una con su propia identidad, su propia política y su propia revisión. A la derecha, los cinco agentes pasan por una sola plataforma (identidad, contexto, herramientas, políticas y evaluación) que hace las tres conexiones una vez. Lo que cambia es cuántas cosas hay que construir, vigilar y auditar, no los agentes en sí.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html#01-diagrama-4))

La plataforma interna de IA de un operador es un tema grande, y tiene su propio curso: [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/) describe las puertas de acceso a los modelos y a las herramientas y los niveles de autonomía. En este curso se usa como una caja con lo común y se mira por dentro solo lo que cada agente necesita: el capítulo 9 dibuja los planos, el 10 explica cómo un agente toca el CRM, el BSS y el OSS, y el 11 cómo se arma el contexto y cómo se coordinan varios agentes sin que se pisen.

Mueve los números del laboratorio: suma agentes y mira cuánto crece cada modelo.

> **Laboratorio interactivo: Cinco bots o una plataforma**
>
> Elige cuántos agentes vas a construir y con cuántos sistemas se conectan. Mira cuántas piezas hay que construir, cuántas integraciones y cuántos permisos hay que vigilar en cada modelo. Con un agente casi no hay diferencia; con cinco, sí.
>
> Es un conteo, no un presupuesto. «Piezas» son identidad, contexto, herramientas, políticas y evaluación, más la misión de cada agente. En dólares, el capítulo 16 pone los costos reales del programa.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html#01-lab-2

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta la casa) de la región dejó que varias áreas probaran por separado un robot de atención, uno de ventas y uno de cobranza, cada uno de un proveedor distinto. Con los meses, cada uno funcionaba bien solo. Pero tenían versiones distintas del mismo cliente, cada robot con su propia cuenta de servicio y su permiso de lectura sobre la facturación, y listas de descuentos que ya no coincidían. El día que un cliente recibió dos ofertas contradictorias en la misma tarde, el operador tardó días en descubrir qué robot la había mandado y con qué regla. Después de eso, juntó los robots en una sola plataforma de identidad, herramientas y políticas, y mantuvo a los equipos como dueños de sus flujos. No cambió el modelo de lenguaje: cambió dónde vivía lo común.

## Las decisiones que Fibra Ejemplo pide a su comité

Con el panorama completo, Fernando y Silvana le piden al comité cuatro decisiones. Son las mismas que cualquier operador tendría que tomar.

**Primera: qué agentes primero.** Retención y ventas, en un MVP de 90 días. Los otros tres vienen después, cuando haya resultados y los pedidos tengan estados y dueños documentados. El curso usa, como supuestos de planificación (no son cotizaciones), US$180.000 para el MVP, unos US$600.000 para todo el programa en doce meses y alrededor de US$25.000 al mes de operación una vez escalado; el capítulo 16 los desarma.

**Segunda: un dueño por resultado.** Un resultado sin dueño no se administra. Ciro Bermúdez, el gerente comercial, es el dueño de los ingresos del programa. Fernando es el responsable técnico. Irene, de seguridad, es la responsable del riesgo: permisos, amenazas y límites. Victoria Solís, la analista de datos comerciales, arma los modelos y los experimentos. Nicolás Mena, administrador del CRM, conecta los agentes con el CRM. Silvana dibuja la arquitectura y escribe las decisiones de diseño. Mariana Lozano, jefa de marketing, cuida el consentimiento y las campañas. Y las cuentas las aprueba la gerencia de finanzas, que fija cómo se cuenta cada beneficio.

**Tercera: un grupo de control por agente.** Antes de encender un agente se decide quiénes quedan sin él. Sin eso, nadie puede decir en tres meses si el programa vale lo que cuesta.

**Cuarta: la ampliación se gana.** Un agente pasa de recomendar a ejecutar, o se suma el siguiente, solo si hay beneficio económico atribuible y ningún incidente crítico de seguridad ni de contrato.

*Diagrama: **El año de Fibra Ejemplo en tres tramos.** De izquierda a derecha, los doce meses. En los meses 1 a 3 solo trabajan retención y ventas, primero en modo de recomendación y después con acciones supervisadas, con su grupo de control desde el primer día. En los meses 4 a 6 se escalan esos dos y se diseña la siguiente mejor oferta. En los meses 7 a 12 entran activaciones e ingresos. Debajo, las cuatro decisiones del comité, atadas al momento en que se toman. La figura es un esquema por trimestres: el plan quincena por quincena está en el capítulo 17.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/01-cinco-agentes-una-capacidad.html#01-diagrama-5))

Quién es quién, en una tabla que conviene guardar:

| Persona | Papel en el programa |
|---|---|
| Ciro Bermúdez | Gerente comercial; dueño de los ingresos del programa |
| Victoria Solís | Analista de datos comerciales; modelos de churn y uplift, experimentos |
| Nicolás Mena | Administrador del CRM; conecta los agentes con contratos de herramienta |
| Silvana Ocampo | Arquitecta de sistemas; la arquitectura de referencia y las decisiones de diseño |
| Fernando | Gerente de tecnología; responsable técnico del programa |
| Irene | Seguridad; responsable de riesgo, permisos y amenazas |
| Lucía | Agente de la cola de Fibra Ejemplo en Contacto Uno; primera en usar los agentes como **copiloto** (*copilot*: el agente prepara y la persona decide) |
| Mónica | Supervisora de esa cola; aprueba las excepciones de retención |
| Mariana Lozano | Jefa de marketing; consentimiento y campañas |
| La gerencia de finanzas | Aprueba la metodología de atribución |

> **En la práctica.** Cada área tiene algo que hacer con este capítulo. **Ventas y retención**: elegir un resultado, no una actividad, para el primer agente que van a usar. **Atención**: los agentes aparecen primero como copiloto, a la vista de quien atiende; Lucía los usa antes de que nadie los deje hablar solos con un cliente. **Finanzas**: acordar desde el principio cómo se cuenta cada beneficio, porque después de repartirlos será tarde (el capítulo 2). **Sistemas y red**: ver cuáles de sus sistemas serán fuente de verdad para cada dato. **Marketing**: confirmar quién tiene consentimiento para ser contactado por qué canal. Y todos: preguntar, ante cada propuesta de agente, «¿con qué grupo de control lo vamos a comparar?».

El curso sigue así. El capítulo 2 pone cada fuga en un árbol de contribución económica y fija las fórmulas. El capítulo 3 explica cómo se decide qué ofrecerle a cada cliente. Los capítulos 4 a 8 recorren los cinco agentes. Los capítulos 9 a 11 abren la plataforma, el 12 y el 13 explican los datos y la medición, el 14 y el 15 el gobierno y la operación, y el 16 y el 17 el costo y la hoja de ruta. Si falta el mapa de los sistemas del operador, está en [Arquitectura de los sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html), y el viaje completo de la fibra a Internet, en [Cómo funciona un telco](https://aaramirez.github.io/telco/).

La idea con la que termina este capítulo es la que justifica todo el programa: **una capacidad empresarial de agentes, reutilizable, en lugar de cinco bots que no se hablan.**

### Pruébate

- **¿Cuáles son las cinco fugas del crecimiento de un operador y qué agente ataca cada una?**
  Respuesta: Bajas evitables (guardián de la retención), ventas que no se instalan (cerrador de ventas), mejoras no ofrecidas (siguiente mejor oferta), pedidos atascados (recuperación de activaciones) e ingresos no cobrados (aseguramiento de ingresos).
- **¿En qué se diferencia un agente de un chatbot y de una campaña?**
  Respuesta: La campaña manda el mismo mensaje a una lista; el chatbot responde preguntas con un guion y deriva lo que se sale de él; el agente arma el contexto de un caso, decide el siguiente paso, usa herramientas y pide acciones dentro de un permiso, y se juzga por un resultado contra un grupo de control.
- **Un agente propone un 40 % de descuento por 12 meses y la política permite hasta 20 % por seis meses. ¿Quién lo detiene y por qué no depende del modelo?**
  Respuesta: Lo detiene el motor de reglas, que compara números y siempre da la misma respuesta para la misma entrada. No depende del modelo porque la regla no «entiende» nada: valida. Por eso el modelo propone y las reglas deciden si se puede.
- **¿Qué es un sistema de registro y por qué se vuelve a consultar después de ejecutar una acción?**
  Respuesta: Es el sistema que es dueño oficial de un dato (el catálogo del precio, el CRM del cliente, el BSS de la factura, el OSS de la cobertura). Se vuelve a consultar porque un mensaje de «hecho» no basta: el estado final se confirma en la fuente.
- **Un agente manda 10.000 mensajes y 800 clientes responden. ¿Qué falta para saber si valió la pena?**
  Respuesta: Saber cuántos de esos 800 habrían respondido igual sin el mensaje, comparando con un grupo de control, y el margen que dejó la respuesta después de descuentos y costos.
- **¿Qué se gana con una plataforma compartida respecto de cinco bots independientes?**
  Respuesta: Se construyen una sola vez la identidad, el contexto, las herramientas, las políticas y la evaluación: hay menos integraciones y permisos que vigilar, una sola versión del cliente y de la política, y sumar un agente cuesta solo su misión.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué un modelo de lenguaje a veces inventa respuestas que suenan seguras y qué se hace para reducirlo?
   Pista: busca «alucinaciones de los modelos de lenguaje».
2. ¿Qué ejemplos públicos hay de operadores de telecomunicaciones que usen agentes de IA en atención o ventas, y qué resultados reportan?
   Pista: busca «telecom operator AI agent case study».
3. ¿Qué es un ensayo controlado aleatorizado y por qué se usa en medicina y también en negocios?
   Pista: busca «randomized controlled trial» y «A/B testing».
4. ¿Cuándo basta un flujo de trabajo fijo y cuándo se justifica un agente que decide cada paso?
   Pista: busca «workflows vs agents» en la guía «Building effective agents».
5. ¿Qué leyes de protección de datos personales rigen el contacto comercial con clientes en tu país?
   Pista: busca el nombre de la ley y la autoridad de protección de datos de tu país.

### Para saber más

- [Building effective agents (Anthropic, inglés)](https://www.anthropic.com/engineering/building-effective-agents) · lectura
- [Plataforma agéntica empresarial: la plataforma interna de IA a fondo](https://aaramirez.github.io/plataforma-agentica-empresarial/) · curso
- [NIST AI Risk Management Framework, perfil de IA generativa (inglés)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) · norma
- [OWASP Gen AI Security Project (inglés)](https://genai.owasp.org/) · referencia
- [Arquitectura de los sistemas de un telco: qué hace cada uno y cómo se hablan](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html) · curso
