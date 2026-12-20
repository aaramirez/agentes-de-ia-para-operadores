---
titulo: "La arquitectura de referencia: siete planos y un patrón"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 09 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La arquitectura de referencia: siete planos y un patrón

*Cinco agentes no pueden ser cinco arquitecturas. Este capítulo dibuja las siete capas que comparten, deja claro que el sistema de registro manda y que un almacén de vectores no es la verdad, y recorre el camino de nueve pasos que sigue cada acción, de un evento a su evaluación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html.

Silvana Ocampo, la arquitecta de sistemas de Fibra Ejemplo, tiene una hoja en blanco y una condición de Fernando, el gerente de tecnología: «Que quepa en una página y que la entienda Ciro». Ciro Bermúdez, el gerente comercial, no necesita saber qué es un **bus de eventos** (*event bus*, el cartero común por el que los sistemas se avisan lo que pasa). Necesita saber una cosa: cuando el agente de retención le diga a un cliente «le acredito US$9 al mes», ¿de dónde sale ese número y quién lo cumplió de verdad?

Esa pregunta se contesta con una arquitectura. No una arquitectura grande, sino una que se pueda recorrer con el dedo: por dónde entra un pedido, quién lo piensa, quién lo permite, quién lo hace y quién comprueba que quedó hecho. Este capítulo es esa hoja. Los capítulos 10 a 15 abren cada pieza; aquí se ve el conjunto y el camino que une todo.

> **Imagínalo así.** Piensa en la cocina de un restaurante. El **comedor** es donde el cliente pide y se le atiende. Los **cocineros** preparan los platos; cada uno sabe de lo suyo. El **recetario** y el olfato del chef dicen qué plato conviene; el **reglamento** y el jefe de sala dicen qué plato se puede servir (si lleva nueces, si el cliente es alérgico, si el descuento lo autorizó la gerencia). La **ventanilla** es la única por donde salen platos y por donde entran los proveedores. La **despensa** guarda los ingredientes y la **inspección** revisa que todo se haga bien. Y la **caja registradora** es la única que dice cuánto se cobró de verdad: si el cocinero dice «ya cobré» y la caja dice otra cosa, vale la caja. Las siete capas de este capítulo son esas siete piezas, y la caja registradora es el sistema de registro.

## Los ocho principios

Antes de dibujar, Silvana escribe ocho reglas. Cada una responde a un error caro que ya ocurrió en otros operadores. Las anota como **ADR** (*Architecture Decision Record*, registro de decisión de arquitectura): una ficha corta con el problema, la decisión y la razón, para que dentro de un año alguien entienda por qué se hizo así.

| # | Principio | Qué significa en Fibra Ejemplo |
|---|---|---|
| 1 | **Reutilizar** | Los agentes son productos de negocio sobre una plataforma común: identidad, contexto, herramientas, políticas y evaluación se construyen una sola vez (capítulo 1). |
| 2 | **El sistema de registro manda** | Cada dato tiene un **sistema de registro** (*system of record*, la fuente oficial de ese dato). El **CRM** (*Customer Relationship Management*, gestión de la relación con clientes), el **BSS** (*Business Support Systems*, sistemas de soporte del negocio) y el **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones) son la verdad sobre el cliente, el precio, la factura y la red. Lo que diga una copia, un mensaje o un modelo vale menos. |
| 3 | **Separar capacidades** | Un modelo de lenguaje entiende y redacta; un modelo predictivo calcula riesgo; las reglas deciden lo permitido; el flujo ordena los pasos. Cada pieza hace una cosa. |
| 4 | **Mínimo privilegio** | Cada acción necesita saber quién es el cliente, qué agente actúa, para qué y hasta dónde. El agente de venta no puede ajustar facturas. |
| 5 | **Ejecución durable** | Un caso sobrevive a un reinicio, a un tiempo agotado o a un fin de semana: hay estado guardado, reintentos seguros y conciliación. |
| 6 | **Interoperabilidad** | Los sistemas de siempre se adaptan a un contrato interno, con las **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) abiertas del **TM Forum** (*TM Forum*, la asociación de operadores y proveedores que publica estándares comunes) como referencia (capítulo 10). |
| 7 | **Evaluación en producción** | Se mide la calidad, la seguridad y el dinero, y todo es auditable (capítulo 15). |
| 8 | **Evolución gradual** | Primero lectura y recomendación; luego ejecución con aprobación; al final, automatización acotada (capítulo 14). |

**Por qué ocho y no tres.** Porque los fracasos de los proyectos de agentes casi nunca son de inteligencia. Son de un agente que cree un dato viejo (principio 2), que toca lo que no debía (4), que repite un pedido porque la red falló (5) o que funciona en la demostración y nadie mide en producción (7). Cada principio apunta a uno de esos accidentes.

## El plano de experiencia: por dónde entra y quién mira

El primer plano es el que ven las personas. Un **plano** (*plane*) es una capa de la arquitectura con un trabajo propio, que se puede cambiar sin tocar las demás. El de **experiencia** (*experience plane*) reúne:

- **Los canales**: la web, la app, WhatsApp, la voz y la pantalla de Lucía en Contacto Uno, donde los agentes trabajan primero como **copiloto** (*copilot*): sugieren y la persona decide.
- **La supervisión humana**: una pantalla donde Mónica, la supervisora de la cola de Fibra Ejemplo, ve los casos difíciles, aprueba las excepciones y puede corregir lo que el agente propuso. Una persona en el circuito no es un parche: es un control de diseño.
- **La autenticación y el consentimiento**: quién es el cliente que escribe y qué le permitió a Fibra Ejemplo (contactarlo por WhatsApp, usar su consumo para una oferta). El consentimiento es un dato del CRM, gobernado por Mariana Lozano, la jefa de marketing; el canal solo lo muestra.

La regla de este plano es que la identidad y el consentimiento **no se quedan en la puerta**: viajan con el caso hasta la última herramienta. Una cosa es que Lucía vea a un cliente y otra que el agente pueda ajustarle la factura; para lo segundo, el permiso se vuelve a comprobar en cada llamada (capítulo 10).

## El plano agéntico: el enrutador, los agentes y el flujo que no se pierde

El **plano agéntico** (*agentic plane*) es donde viven los agentes. Tiene cuatro piezas.

**El enrutador** (*router*) recibe un evento o una petición y decide qué agente la atiende: una intención de baja va a `agente-retencion`; una consulta de cobertura, a `agente-ventas`; un pedido atascado, a `agente-activaciones`. El enrutador no ejecuta nada ni decide precios: solo reparte, con una lista cerrada de destinos.

**Los agentes** son los cinco del portafolio, cada uno con su identificador, sus herramientas y sus límites (capítulos 4 a 8).

**La memoria de sesión con caducidad** (*session memory*) guarda lo que el cliente dijo en esta conversación: «mi problema es el Wi-Fi del segundo piso». No guarda su historia; esa se consulta cada vez en el sistema de registro. Caduca (por ejemplo, a los 30 minutos sin actividad) para que un dato personal no se quede flotando donde nadie lo ve.

**El flujo durable** (*durable workflow*) es el que lleva la cuenta de qué paso va. Cada paso importante deja un **punto de control** (*checkpoint*), es decir, un estado guardado desde el que se puede seguir si algo se cae. Y cada paso que cambia algo trae su **compensación** (*compensation*), la acción que lo deshace. Hay motores de flujos hechos para esto (Temporal y Camunda son ejemplos del mercado), y el patrón de fondo se llama **saga** (*saga*); está explicado con otro ejemplo en [«Arquitectura de los sistemas de un telco»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/10-orquestacion-y-sagas.html).

La analogía es una reserva de viaje con vuelo y hotel. Si el vuelo se compró y el hotel no tiene cuarto, no te quedas con un pasaje inútil: se cancela el vuelo, que es la compensación del paso anterior. Con la casa 220 de Las Acacias, el caso es parecido en miniatura: si el agente ya creó el pedido y la agenda no tiene turno, el pedido se cancela y una persona revisa. La figura dibuja ese caso.

*Diagrama: **Puntos de control y compensación.** De izquierda a derecha: el enrutador entrega el caso al agente de venta, que hace tres pasos: cotizar (lectura), crear el pedido (escritura) y reservar la visita. Después de los dos primeros, el flujo guarda un punto de control (rombo verde). El tercer paso falla porque la agenda no tiene turno (borde naranja): el flujo vuelve atrás con la compensación del paso 2, que cancela el pedido, y una persona revisa el caso. Abajo, la memoria de sesión: solo lo dicho en esta conversación y con caducidad.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html#09-diagrama-4))

## Los planos de inteligencia y de decisión: pensar y permitir son cosas distintas

Los dos planos siguientes suelen confundirse, y la regla de oro del capítulo 1 existe para separarlos.

El **plano de inteligencia** (*intelligence plane*) reúne a los modelos que **interpretan y calculan**:

- **Modelos de lenguaje** (*large language models*, LLM): entienden lo que el cliente dijo, resumen el contexto, redactan la respuesta y eligen qué herramienta usar. Se usan por complejidad: uno pequeño y barato para clasificar un mensaje, uno grande para razonar un caso difícil (el costo se ve en el capítulo 16).
- **Modelos predictivos** (*predictive models*): estiman el riesgo de baja de un cliente, la propensión a comprar o el efecto de una oferta (el capítulo 12 los estudia).

El **plano de decisión** (*decision plane*) reúne lo que **permite y limita**, con reglas deterministas, es decir, que con los mismos datos dan siempre la misma respuesta:

- la **elegibilidad**: si la casa tiene cobertura, si la oferta existe para ese plan;
- los **precios** del catálogo, que nadie «recuerda»: se consultan;
- el **simulador de margen**, que calcula cuánto cuesta un descuento antes de ofrecerlo;
- las **aprobaciones humanas** y los **umbrales de riesgo** que dicen cuándo hace falta una persona.

Héctor Salinas, el cliente de la casa 118 que se quedó sin servicio el lunes 30 de noviembre de 2026 por un cable cortado (caso `CS-20455`), lo muestra. El modelo predictivo dice «riesgo alto de baja». El modelo de lenguaje entiende que Héctor está molesto por la falla y no por el precio. El plano de decisión responde: «la causa tiene arreglo técnico, así que no corresponde descuento; si más adelante lo hubiera, el tope es el 20 % por seis meses, US$9 al mes y US$54 en total en Hogar 500». El modelo propone; las reglas disponen. El motor de decisión comercial completo, con sus seis pasos, es del capítulo 3.

## Los planos de integración, datos y operación

Los tres últimos planos son los menos vistosos y los que más pesan en un incidente.

### Integración: una puerta y unos traductores

El **plano de integración** (*integration plane*) es la única salida del agente hacia los sistemas. Tiene dos piezas:

- La **puerta de herramientas** (*tool gateway*): todo lo que un agente hace en el mundo pasa por ella. Comprueba que la llamada cumple su contrato, que el agente tiene permiso, que no se pasó de cuota ni de límite económico, y deja un registro. El capítulo 10 la abre por dentro.
- Los **adaptadores** (*adapters*): traductores entre el contrato interno y cada sistema real: el CRM, el BSS, el OSS, el sistema de agenda de campo y el **GIS** (*Geographic Information System*, sistema de información geográfica: el mapa de la planta). Juntos forman una **capa anticorrupción** (*anti-corruption layer*), un patrón de diseño cuyo nombre describe su fin: evitar que la manera rara de un sistema viejo (campos con nombres crípticos, errores como «ERR 17») se filtre hasta los agentes y los «corrompa». Si mañana Fibra Ejemplo cambia de BSS, se reescribe un adaptador, no cinco agentes. Cómo son los sistemas por dentro está en los cursos de [BSS](https://aaramirez.github.io/bss/temario.html), [OSS](https://aaramirez.github.io/oss/temario.html) y [CRM](https://aaramirez.github.io/sistemas-crm/temario.html), y el mapa completo, en [«Arquitectura de los sistemas de un telco»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/01-el-mapa-completo.html).

### Datos: una vista del cliente, no un volcado

El **plano de datos** (*data plane*) mantiene tres cosas: una **vista lógica del cliente** (*Customer 360*, una consulta que junta lo necesario de varios sistemas, sin copiarlo todo), los **eventos** del negocio que cuentan qué pasó y el **almacén y lago de datos** (*data warehouse* y *data lake*) donde se calculan los modelos y los tableros. Su regla es la calidad y la frescura: cada dato lleva su fecha y su fuente, y se mide qué tan viejo puede estar. El capítulo 12 lo desarrolla.

### Operación: la inspección que nunca se apaga

El **plano de operación** (*operations plane*) cruza todos los demás. Registra cada acción (**auditoría**, *audit trail*), une los pasos de un caso con un mismo hilo (**traza**, *trace*), corre las **evaluaciones** de calidad, vigila los **objetivos de servicio** (*SLO*, *service level objectives*), controla los costos (**FinOps**, *Financial Operations*, la práctica de administrar el gasto en la nube y en modelos) y guarda lo necesario para **revertir**: un cambio de política, de modelo o de herramienta debe poder deshacerse. También permite **apagar un agente** sin apagar los demás, el famoso interruptor de emergencia (*kill switch*). Los capítulos 14 y 15 lo detallan.

La figura junta todo: siete planos y, debajo, los sistemas de registro.

*Diagrama: **Los siete planos.** A la izquierda, de arriba abajo: experiencia (canales, supervisión humana, consentimiento), agéntico (enrutador, cinco agentes, memoria y puntos de control), inteligencia (modelos de lenguaje y predictivos) y decisión (reglas, precios, aprobaciones); luego integración (puerta de herramientas y adaptadores) y datos (vista del cliente, eventos, lago). Abajo, los sistemas de registro: CRM, BSS, OSS y la agenda de campo. La integración llega a ellos con llamadas por API (línea continua) y los datos los reciben por eventos (línea punteada). A la derecha, la operación cruza los seis planos con auditoría, trazas, evaluación, objetivos de servicio, seguridad, costos, reversa y apagado por agente.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html#09-diagrama-1))

Pruébalo con un agente y una acción concretos. Elige la acción y deja que algo falle en el camino.

> **Laboratorio interactivo: Sigue una acción**
>
> Elige un agente y una acción (consultar un pedido, cotizar, crear un pedido o ajustar una factura) y mira por qué planos pasa. Después elige qué falla en el camino: las reglas la niegan, nadie aprueba o el sistema de registro no coincide. Cada fila dice si la acción pasó, se detuvo o ya no llegó. Prueba «Ajustar una factura» con `agente-ventas` y con `agente-ingresos`.
>
> Los permisos de cada agente son un resumen de ejemplo; el capítulo 14 los explica con su matriz completa.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html#09-lab-1

## Por qué un almacén de vectores no es la fuente de verdad

Un **almacén de vectores** (*vector store*) es una base de datos que guarda textos como listas de números que representan su significado, y sirve para buscar «lo que se parece a esto». Es la pieza detrás de la técnica **RAG** (*Retrieval-Augmented Generation*, generación aumentada por recuperación): el agente busca fragmentos parecidos a la pregunta y los usa para contestar. Es muy útil, y muy peligroso si se usa para lo que no es.

Imagina que en el almacén hay una nota de agosto: «Hogar 500 por US$40 con la promoción de invierno». El catálogo del BSS dice hoy US$45. Un agente que contesta con la nota le promete a un cliente un precio que no existe, y la diferencia la paga Fibra Ejemplo. El almacén no se equivocó: hizo lo que sabe hacer, que es encontrar un texto parecido. Lo que no sabe es si ese texto sigue vigente.

La regla es simple y vale para los cinco agentes: **un almacén de vectores sirve para encontrar textos** (políticas, guiones, procedimientos, casos de soporte) y **nunca para responder precio, cobertura, estado de un pedido o consentimiento**. Eso se pregunta al sistema de registro. Si dos fuentes discrepan, gana el sistema de registro y el agente marca la duda en lugar de elegir en silencio.

*Diagrama: **Quién manda sobre cada dato.** Cinco preguntas que hace un agente, cada una con una flecha al sistema de registro que es dueño del dato: identidad y consentimiento en el CRM; precio en el catálogo del BSS; cobertura en el OSS (el GIS y la factibilidad); estado del pedido en el BSS y el gestor de órdenes; turnos en la agenda de campo. A la derecha, con borde punteado, el almacén de vectores y el lago de datos: encuentran textos parecidos y guardan copias que pueden estar viejas, así que no responden precio, cobertura ni estado. Abajo, la regla de desempate.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html#09-diagrama-3))

Una ventaja secundaria de esta separación: los datos personales viven en pocos lugares, con permisos claros. Un almacén de vectores con conversaciones de clientes es una segunda copia de datos personales difícil de borrar cuando alguien ejerce su derecho al olvido (el caso de Julio Rivero, que aparece en otros cursos), por eso se decide con cuidado qué entra.

## El patrón: nueve pasos que recorre cada acción

Todas las acciones de todos los agentes siguen el mismo camino. Es el **patrón** de la arquitectura, y el resto del curso lo usa:

1. **Evento.** Algo ocurre: un cliente escribe, un pedido se atasca, un puntaje de riesgo sube.
2. **Flujo.** Un flujo durable abre el caso y guarda su estado.
3. **Contexto.** Se arman los datos necesarios, solo los que la finalidad permite y con su fecha (capítulo 11).
4. **Decisión.** El modelo interpreta y propone una acción.
5. **Política.** Las reglas determinan si está permitida y dentro del límite.
6. **Herramienta.** La puerta ejecuta la acción por contrato, con **clave de idempotencia** (*idempotency key*, una etiqueta única por intento que evita repetir un efecto; capítulo 10) si cambia algo.
7. **Confirmación.** Se pregunta al sistema de registro cómo quedó, no al bus de eventos.
8. **Resultado.** Se entrega el recibo, se responde al cliente y se emite el evento de cierre.
9. **Evaluación.** El caso se compara con el grupo de control y con la meta (capítulo 13).

Mira en qué paso actúa cada cosa. Los pasos 1, 2, 3 y 8 son de flujo y datos. El 4 es el único donde interviene el modelo de lenguaje, y solo propone. El 5 es de reglas. El 6 es de la puerta. El 7 es del sistema de registro. **La IA aparece en un paso de nueve**, y por eso se puede controlar al resto.

Héctor Salinas, otra vez. Su mensaje («quiero cancelar, llevo desde las 8:40 sin Internet») es el evento (1). El flujo abre el caso (2). El contexto trae la falla de esta mañana, el ticket `CS-20455` y su factura al día, sin su historial completo (3). El modelo diagnostica «falla de servicio, no de precio» (4). Las reglas confirman que el agente puede informar la causa y no puede ofrecer descuento porque la causa tiene arreglo (5). La herramienta consulta el estado de la falla (6) y el sistema de registro confirma que la cuadrilla ya está en la calle (7). El agente responde con la hora estimada de arreglo (8) y el caso queda en la muestra de evaluación (9).

*Diagrama: **El patrón de nueve pasos.** Una columna de nueve cajas unidas por flechas, de arriba abajo: evento, flujo, contexto, decisión, política, herramienta, confirmación, resultado y evaluación. A la derecha de cada una, quién actúa: el bus de eventos, el **orquestador de agentes** (*agent orchestrator*, el componente que lleva el caso paso a paso; no es IA, y no es el orquestador de órdenes del OSS, que reparte las órdenes técnicas del capítulo 7), la vista del cliente, la IA (solo interpreta y recomienda), las reglas (validan), la puerta y el adaptador, el sistema de registro (confirma), el flujo y el canal, y la operación. En dos pasos hay una salida de emergencia: si las reglas niegan, la acción se detiene o pasa a una persona; si el registro no coincide, se genera una alerta y se compensa.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html#09-diagrama-2))

### Práctica (en la terminal): Recorre los nueve pasos con un evento que miente

Vas a ejecutar un programa corto de Python (solo con la biblioteca estándar, sin instalar nada) que simula el patrón con dos eventos «servicio activado»: uno es verdad y el otro no. Guarda el código como `patron.py` y ejecútalo. Necesitas Python 3.8 o más nuevo.

```
# Un evento dice que el pedido está activo; el "sistema de registro" dice otra cosa.
REGISTRO = {"PC-49220": "activo", "PC-49244": "atascado"}
POLITICA = {"agente-activaciones": ["record_activation"]}

def paso(n, nombre, texto):
    print("%d. %-12s %s" % (n, nombre, texto))

def procesar(evento):
    print("--- evento", evento["event_id"], "---")
    paso(1, "Evento", evento["event_type"] + " del pedido " + evento["order_id"])
    paso(2, "Flujo", "se abre el caso " + evento["event_id"] + "-caso")
    contexto = {"order_id": evento["order_id"], "bus_says": evento["status"]}
    paso(3, "Contexto", str(contexto))
    propuesta = "record_activation" if evento["status"] == "activo" else "esperar"
    paso(4, "Decisión", "el modelo propone: " + propuesta)
    permitido = propuesta in POLITICA["agente-activaciones"]
    paso(5, "Política", "permitido" if permitido else "no hay nada que ejecutar")
    if not permitido:
        return
    paso(6, "Herramienta", "la puerta registra la activación en el caso")
    verdad = REGISTRO[evento["order_id"]]
    coincide = verdad == evento["status"]
    paso(7, "Confirmación", "el registro dice «" + verdad + "»: " + ("coincide" if coincide else "NO COINCIDE"))
    if coincide:
        paso(8, "Resultado", "recibo guardado y recién ahora se informa al cliente")
    else:
        paso(8, "Resultado", "alerta, se deshace el registro y se escala a una persona")
    paso(9, "Evaluación", "el caso entra a la muestra de evaluación")

procesar({"event_id": "evt-1", "event_type": "service.activated", "order_id": "PC-49220", "status": "activo"})
procesar({"event_id": "evt-2", "event_type": "service.activated", "order_id": "PC-49244", "status": "activo"})
```

```
# Windows
python -X utf8 patron.py

# macOS y Linux
python3 patron.py
```

**Qué observar:** los dos eventos dicen lo mismo, «activo». En el primero, el paso 7 coincide y el cliente recibe el aviso. En el segundo, el pedido `PC-49244` (otra casa de Las Acacias, atascada sin su primera factura, como la del capítulo 7) no coincide: el aviso del bus era falso, el programa lo detecta en el paso 7 y escala a una persona en lugar de decirle al cliente que ya está activo. Cambia el estado de `PC-49220` en `REGISTRO` a `"atascado"` y mira qué pasa. Esa confirmación final es lo único que hace a todo el patrón confiable.

Falta probar qué ocurre cuando una de las piezas del camino no está.

> **Laboratorio interactivo: Quita una pieza**
>
> Apaga el motor de políticas, la puerta de herramientas o la conciliación con el registro (puedes quitar una, dos o las tres) y mira qué riesgos de la tabla se cierran, cuáles se detectan tarde y cuáles quedan abiertos. Después vuelve a ponerlas una por una.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/09-arquitectura-de-referencia.html#09-lab-2

## Qué se reutiliza de la plataforma interna de IA

Una empresa que ya construyó una plataforma interna de IA para sus empleados (identidad, puerta de modelos, puerta de herramientas, registro de skills, observabilidad) no empieza de cero. Las siete capas de este capítulo se apoyan en ella. Se reutilizan, sin reescribirlas:

- la **identidad y los permisos** de los agentes como un tipo más de usuario;
- la **puerta de modelos**, que elige el modelo, cuenta los **tokens** (*tokens*, los fragmentos de texto en que el modelo divide lo que lee y escribe, con los que se mide su costo) y filtra lo que sale;
- la **puerta de herramientas** y sus políticas como código;
- el **registro de versiones** de instrucciones, herramientas y evaluaciones;
- la **observabilidad** y el control de costos.

Lo que este curso agrega es lo propio del negocio de un operador: el motor de decisión comercial, los contratos con el CRM, el BSS y el OSS, los modelos de baja de clientes (*churn*) y de efecto de una oferta (*uplift*), que explica el capítulo 12, y los experimentos. Una advertencia de vocabulario: aquella plataforma usa sus propios «planos» (de trabajo, de administración, de control y de recuperación) para organizarse por dentro; los siete de este capítulo son los de la **solución comercial** que se monta encima. No son lo mismo, y [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html) explica los suyos a fondo.

> **Un caso real.** Un operador FTTH de la región armó su primer agente de retención con todo dentro de una sola aplicación: el modelo, las reglas de descuento, el acceso al CRM y el envío de mensajes. Funcionó en la demostración. Al llegar el segundo agente, el de ventas, descubrieron que cada decisión de seguridad estaba copiada en cuatro lugares y que un cambio de política obligaba a tocar el código del agente. Lo rehicieron en planos: las reglas pasaron a un motor aparte, el acceso al CRM a una puerta con permisos por agente y la confirmación final a una consulta al sistema de registro. La segunda vez, un agente nuevo tardó semanas en vez de meses. La lección: la arquitectura se paga cuando llega el agente número dos.

> **En la práctica.** Si te toca revisar una propuesta de un proveedor de agentes, dibuja las siete capas en una hoja y pregúntale dónde está cada una. Tres señales de alarma: «el agente se conecta directo al CRM» (no hay puerta), «el modelo decide el descuento» (no hay plano de decisión) y «el estado lo tomamos del mensaje del bus» (no hay confirmación contra el sistema de registro). Si trabajas en ventas o finanzas, tu pregunta es más simple y más poderosa: ¿quién dice cuánto se cobró de verdad?

Fibra Ejemplo termina la semana con la hoja de Silvana pegada en la pared de la sala de comité: siete franjas, una caja de registro debajo y nueve pasos a un lado. Ciro la lee en un minuto y pregunta lo que Silvana esperaba: «¿Y si el agente se equivoca?». Los dos capítulos siguientes son la respuesta: cómo la puerta le impide actuar mal (capítulo 10) y qué datos recibe para pensar bien (capítulo 11).

El patrón que te llevas: cada acción recorre el mismo camino, la IA propone en un solo paso y el último paso siempre es confirmar contra el sistema de registro.

### Pruébate

- **¿Por qué la regla de oro dice que la IA «interpreta y recomienda» y que las reglas «validan y ejecutan»?**
  Respuesta: Porque un modelo de lenguaje puede equivocarse o ser engañado; las reglas deterministas dan siempre la misma respuesta con los mismos datos. En el patrón la IA solo actúa en el paso de decisión; el permiso, la ejecución y la confirmación son de reglas, puerta y sistema de registro.
- **¿Qué hace una capa anticorrupción y qué se gana con ella?**
  Respuesta: Traduce entre el contrato interno y cada sistema real para que sus rarezas no lleguen a los agentes. Si se cambia un sistema (por ejemplo, el BSS), se reescribe un adaptador y no los cinco agentes.
- **Un agente contesta que Hogar 500 cuesta US$40 porque lo leyó en su almacén de vectores, pero el catálogo dice US$45. ¿Qué falló en la arquitectura?**
  Respuesta: Se usó el almacén para responder un precio. Un almacén solo encuentra textos parecidos y puede estar viejo; el precio se consulta al catálogo del BSS y, si hay discrepancia, gana el sistema de registro.
- **¿En cuál de los nueve pasos interviene el modelo de lenguaje y qué puede hacer ahí?**
  Respuesta: En el cuarto, la decisión: interpreta y propone una acción. No puede ejecutarla ni saltarse la política.
- **El bus avisa que el servicio quedó activado, pero el sistema de registro dice «atascado». ¿Qué se hace?**
  Respuesta: Gana el sistema de registro: se genera una alerta, se compensa lo registrado y se escala a una persona. No se informa al cliente que ya está activo.
- **¿Qué es un ADR y qué lleva?**
  Respuesta: Una ficha corta de decisión de arquitectura: el problema, la decisión y la razón, para que dentro de un año alguien entienda por qué se hizo así.
- **¿Para qué sirven los puntos de control y las compensaciones del plano agéntico?**
  Respuesta: Los puntos de control guardan el estado para retomar un caso interrumpido; las compensaciones deshacen un paso (por ejemplo, cancelar un pedido) si un paso posterior falla.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *embedding* y cómo se convierte un texto en una lista de números que se pueden comparar?
   Pista: busca «text embeddings explicación» y «similitud del coseno».
2. ¿De dónde viene el patrón de capa anticorrupción y qué relación tiene con el diseño guiado por el dominio (*Domain-Driven Design*)?
   Pista: busca «anti-corruption layer Eric Evans».
3. ¿En qué se diferencian Temporal y Camunda, los dos motores de flujos que el capítulo menciona?
   Pista: busca «Temporal vs Camunda workflow engine».
4. ¿Qué dice el «derecho al olvido» y qué debe poder borrar una empresa cuando un cliente lo ejerce?
   Pista: busca «derecho al olvido protección de datos personales».
5. ¿Qué es un objetivo de nivel de servicio (SLO) y en qué se diferencia de un acuerdo de nivel de servicio (SLA)?
   Pista: busca «SLI SLO SLA diferencia».

### Para saber más

- [Plataforma agéntica empresarial, capítulo 2: la arquitectura de referencia de la plataforma interna](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html) · curso
- [Arquitectura de los sistemas de un telco, capítulo 1: el mapa completo](https://aaramirez.github.io/arquitectura-de-sistemas-telco/01-el-mapa-completo.html) · curso
- [Patrón de capa anticorrupción (Microsoft, inglés)](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer) · referencia
- [Patrón saga (microservices.io, inglés)](https://microservices.io/patterns/data/saga.html) · referencia
- [Registros de decisión de arquitectura, ADR (inglés)](https://adr.github.io/) · referencia
