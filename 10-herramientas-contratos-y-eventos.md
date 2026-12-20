---
titulo: "Herramientas, contratos y eventos: cómo un agente toca el CRM, el BSS y el OSS"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 10 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Herramientas, contratos y eventos: cómo un agente toca el CRM, el BSS y el OSS

*Un agente que habla bien pero no puede tocar nada no vende ni retiene. Uno que toca todo sin control es un riesgo. Este capítulo arma la puerta por la que pasa cada acción: el contrato de cada herramienta, la clave que evita los duplicados, los traductores hacia los sistemas reales y los eventos que avisan lo ocurrido, a veces dos veces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html.

Un lunes a las 10:14, Nicolás Mena, el administrador del **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) de Fibra Ejemplo, revisa el registro de una prueba. El `agente-ventas` le creó un pedido a un prospecto de la casa 220 de Las Acacias. El **BSS** (*Business Support Systems*, sistemas de soporte del negocio: precios, pedidos y facturas) tardó ocho segundos en contestar, el agente creyó que había fallado y lo intentó de nuevo. El BSS, que sí había creado el primer pedido, creó un segundo. Resultado: dos pedidos, dos órdenes de instalación y dos visitas de técnico para la misma casa. Nadie perdió dinero porque era una prueba; en producción habría pasado en silencio.

La solución no es «un agente más cuidadoso». Es una puerta que sepa que ese segundo intento es el mismo primero. Este capítulo construye esa puerta, los contratos que la gobiernan y los eventos que, desde los sistemas, cuentan qué ocurrió. Si la arquitectura del capítulo 9 es el plano de una casa, este es su cerradura y su timbre.

> **Imagínalo así.** Piensa en el mostrador de un banco. Tú no entras a la bóveda: llenas un formulario y se lo das a un cajero. El cajero comprueba que el formulario esté completo, que seas tú y que tengas permiso para mover esa cuenta y ese monto; hace la operación y te entrega un recibo con un número. Si la fila se atasca y vuelves a presentar el mismo formulario con el mismo número, el cajero ve que ya lo procesó y te da el mismo recibo, en lugar de pagarte dos veces. Y al final del día, otro empleado compara los recibos con los libros. La puerta de herramientas es el cajero; el contrato es el formulario; la clave de idempotencia es el número del formulario; el empleado que cuadra los recibos con los libros al final del día es la comprobación final.

## La puerta de herramientas

Una **herramienta** (*tool*) es una acción con nombre que un agente puede pedir: `check_coverage` consulta la cobertura de una dirección, `get_price_quote` calcula una cotización, `create_product_order` crea un pedido. Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un sistema ofrece sus funciones a otros programas. La **puerta de herramientas** (*tool gateway*) es el único camino entre un agente y las APIs de los sistemas. Cada llamada pasa por cinco comprobaciones, en este orden:

1. **El contrato.** ¿La llamada tiene todos sus campos, del tipo correcto y con valores válidos? Si no, se rechaza antes de molestar a nadie.
2. **La autorización por operación y por objeto.** ¿Este agente puede usar esta herramienta (operación)? ¿Y puede usarla sobre esta cuenta de este cliente (objeto)? Tener permiso sobre «ajustar facturas» no da permiso sobre la cuenta de cualquiera. Para quien conoce el término, son los permisos (*scopes*) del agente, más una regla sobre qué objetos toca.
3. **La cuota** (*quota*, el máximo de llamadas permitido en un periodo). ¿No se pasó de llamadas? Por ejemplo, 30 lecturas por minuto y 5 escrituras por caso (números de ejemplo). Un agente atrapado en un ciclo se frena solo.
4. **El límite económico.** ¿El monto está dentro de lo permitido? El agente de retención no puede acreditar más de US$54 por cliente (el 20 % de Hogar 500 durante seis meses), sin importar lo que le diga un ticket.
5. **La auditoría.** Cada llamada, aceptada o rechazada, queda registrada con quién, qué, sobre qué cliente, con qué finalidad y con qué resultado.

Mira un caso. Nora Vidal (cliente 48203) fue dada de baja en la red y siguió facturada. El `agente-ingresos` propone devolverle US$30. La puerta comprueba el contrato (¿cuenta `CF-48203`, monto, motivo?), la operación (ese agente puede proponer ajustes), el objeto (la cuenta pertenece al cliente 48203 del caso) y el límite. Si el agente hubiera escrito por error `CF-48221`, la cuenta de Diego Fuentes, la puerta rechaza la llamada («la cuenta no pertenece al cliente del caso») y el BSS nunca se entera.

*Diagrama: **Una llamada por la puerta de herramientas.** Cuatro participantes: el agente de ventas, la puerta, el adaptador y el BSS. ① El agente pide `create_product_order`. En la puerta, un recuadro lista lo que revisa: el contrato, la operación y el objeto, la cuota, el límite económico, y deja auditoría. Si falta un permiso, la puerta responde con un rechazo (línea punteada naranja) y el sistema nunca se entera. Si todo está bien: ② la puerta entrega un pedido canónico al adaptador, ③ que lo traduce a la API TMF622 del BSS; ④ el BSS responde con el pedido creado y su identificador; ⑤ el adaptador normaliza el estado y ⑥ la puerta devuelve un recibo al agente.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-diagrama-1))

Esta puerta es la misma que la plataforma interna de IA ofrece a todos sus agentes, con protocolos como **MCP** (*Model Context Protocol*, protocolo de contexto de modelos: una forma estándar de ofrecer herramientas a un modelo); ese lado está en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html). Lo propio de este curso es el contrato de cada herramienta comercial.

## El contrato canónico de una herramienta

Un **contrato** (*contract*) es el acuerdo escrito de qué entra y qué sale de una herramienta. **Canónico** (*canonical*) quiere decir que es el mismo para todos los agentes y no depende del sistema que hay detrás: el agente pide `check_coverage` igual, aunque mañana el **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones: la red y sus órdenes) cambie de proveedor. El contrato tiene cuatro partes.

**La entrada** (*input*): lo que se pregunta, con campos y tipos fijos. La dirección no es «calle Los Sauces 14, por el parque»: es un identificador normalizado como `DIR-ACA-14-220`. Así el agente no puede mandar texto libre donde el sistema espera un código.

**El contexto de ejecución** (*execution context*): quién y para qué.

- `correlation_id`: el hilo que une todo lo de un caso, de la conversación a la factura.
- `actor_id`: qué agente llama, por ejemplo `agente-ventas`.
- `customer_subject_id`: de qué cliente o prospecto se trata.
- `purpose`: la **finalidad** (*purpose*), el motivo declarado de la llamada, como `new_service_sale` o `revenue_assurance`. Limita qué datos se devuelven.
- `consent_reference`: la referencia al **consentimiento** registrado, cuando la finalidad es comercial.

**La respuesta** (*response*): no solo el dato, también su **evidencia**: `status`, `evidence_source` (qué sistema lo dijo), `data_freshness_seconds` (qué tan fresco es) y `conditions` (lo que falta cumplir). Un agente que recibe «elegible» sin saber de dónde salió ni de cuándo es, no tiene cómo decidir si fiarse.

**La identidad de la herramienta**: nombre, versión y `operation_type` (`read` o `write`). La versión permite cambiar el contrato sin romper a los agentes viejos.

Así se ve un contrato de lectura, escrito en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript: texto con pares «campo: valor» que cualquier lenguaje lee). Los nombres de los campos van en inglés porque son los del contrato; sus valores de negocio, en español:

```
{
  "tool_name": "check_coverage",
  "version": "1.0.0",
  "operation_type": "read",
  "input": {
    "normalized_address_id": "DIR-ACA-14-220",
    "requested_product_id": "hogar_500"
  },
  "execution_context": {
    "correlation_id": "corr-20261221-0042",
    "actor_id": "agente-ventas",
    "customer_subject_id": "prospect-0042",
    "purpose": "new_service_sale",
    "consent_reference": "cons-7731"
  },
  "response": {
    "status": "eligible",
    "evidence_source": "factibilidad",
    "data_freshness_seconds": 25,
    "offer_ids": ["hogar_500_12m"],
    "conditions": ["instalacion_con_tecnico"]
  }
}
```

Este formato lo diseñó el curso para enseñar; TM Forum y los proveedores publican los suyos, distintos. La forma exacta de describirlo es un **esquema JSON** (*JSON Schema*): un vocabulario con el que se declara qué campos tiene un JSON, de qué tipo y cuáles son obligatorios. La puerta usa ese esquema para rechazar lo que no lo cumple.

Compara dos consultas. La de la casa 220 de Las Acacias contesta `eligible` con 25 segundos de antigüedad. La de Clara Vargas (`DIR-ROB-03-045`, Los Robles) contesta `not_covered`. En el contrato, ese «no» es un resultado tan válido como un «sí»: el agente, en lugar de inventar una fecha de instalación, registra a Clara en la lista de espera `LE-0089` y le avisa cuando haya factibilidad. La evidencia (`evidence_source: factibilidad`) es lo que le permite decir «no» con seguridad.

*Diagrama: **Anatomía de un contrato.** A la izquierda, lo que lleva una lectura, en cuatro bloques: identidad de la herramienta (nombre, versión, tipo de operación), entrada, contexto de ejecución (correlación, actor, sujeto, finalidad y consentimiento) y respuesta (estado, fuente de la evidencia, frescura y condiciones). A la derecha, con borde punteado, lo que agrega una escritura: la clave de idempotencia, la referencia de aprobación, la versión de la política, las precondiciones, el vencimiento, la compensación y el recibo.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-diagrama-2))

Edita tú mismo una llamada y mira qué hace la puerta.

> **Laboratorio interactivo: Valida un contrato**
>
> Elige una llamada de ejemplo y edita el JSON: borra el consentimiento, cambia una dirección por texto libre, cambia el agente, quita la clave de idempotencia o cambia la cuenta de otro cliente. La puerta lista cada hallazgo con su código y el motivo por el que existe esa regla, y dice si deja pasar la llamada o la rechaza.
>
> La puerta valida al escribir. «Ahora» en estas pruebas es el 21 de diciembre de 2026 a las 10:00.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-lab-1

## Lo que agrega una herramienta de escritura

Leer es seguro; escribir cambia el mundo. Una herramienta de escritura (`operation_type: "write"`) lleva, además del contrato de lectura, siete campos que cierran riesgos concretos:

| Campo | Qué es | Qué riesgo cierra |
|---|---|---|
| `idempotency_key` | Una clave única por intento: la misma clave, el mismo efecto | Pedidos y ajustes duplicados |
| `approval_reference` | Quién aprobó la acción y cuándo (una persona o una regla) | Escrituras sin autorización |
| `policy_version` | Con qué versión de las reglas se decidió | No poder explicar una decisión meses después |
| `preconditions` | Lo que debe seguir siendo cierto (el servicio sigue inactivo, la cotización sigue vigente) | Actuar con datos que cambiaron |
| `expires_at` | Hasta cuándo vale esta orden | Una aprobación vieja usada tarde |
| `compensation` | La acción que deshace esta (por ejemplo, cancelar el pedido) | Quedar a medias si algo falla después |
| `receipt` | El recibo: qué se hizo y con qué identificador | No poder demostrar lo ocurrido |

### Idempotencia: el botón del ascensor

Una operación es **idempotente** (*idempotent*) cuando repetirla da el mismo resultado que hacerla una vez. Apretar el botón del ascensor diez veces no hace venir diez ascensores. En una red, las repeticiones son inevitables: una respuesta se pierde, un tiempo se agota, un agente reintenta. Sin idempotencia, cada reintento es un cobro, un pedido o una visita de más.

El mecanismo es sencillo. El agente (o la puerta, en su nombre) genera una **clave de idempotencia** (*idempotency key*) para cada intención, por ejemplo `corr-20261221-0042-create-1`: el caso, la acción y su número. La puerta guarda cada clave con su recibo. Si llega una segunda llamada con la misma clave, **no vuelve a llamar al BSS**: devuelve el recibo guardado. En el caso de Nicolás, el segundo intento habría recibido el mismo pedido `PC-49220` y habría quedado un solo pedido. El mismo mecanismo existe en muchas APIs de pagos (Stripe lo documenta con el encabezado `Idempotency-Key`); no está en TMF622, así que lo agrega la puerta.

Un detalle: la clave es **del intento**, no del cliente. Otro pedido para otra casa es otra intención, con otra clave; y si se reusa una clave con datos distintos, la puerta rechaza: es un error del agente.

*Diagrama: **Un reintento sin efecto doble.** Tres participantes: el agente de ventas, la puerta y el BSS. Primer intento: ① el agente pide crear el pedido con la clave `k1`; ② la puerta lo manda al BSS, que crea el pedido `PC-49220`; ③ la respuesta se pierde (cruz naranja) y el agente no sabe si se creó. Reintento con la misma clave: ④ el agente repite la llamada con `k1`; la puerta reconoce la clave y no vuelve a llamar al BSS; ⑤ devuelve el mismo recibo con el pedido `PC-49220`. Resultado: un solo pedido, aunque la llamada se repitió.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-diagrama-3))

### Práctica (en la terminal): Llama a un simulador de la puerta de herramientas: primero una lectura y luego una escritura sin aprobación

Vas a ejecutar una puerta de herramientas simulada de Fibra Ejemplo, escrita en Python (unas 90 líneas), que valida contratos con **JSON Schema** y guarda los recibos de idempotencia. Hace cinco llamadas: dos lecturas de cobertura (Las Acacias y Los Robles), una escritura sin aprobación, la misma con aprobación y la misma otra vez. No usa claves, redes ni sistemas reales: el «BSS» es una lista en memoria. Necesitas Python 3.8 o más nuevo. Crea una carpeta, guarda el código como `puerta.py` y abre una terminal ahí.

```
import json
from jsonschema import Draft202012Validator

# Cada herramienta declara su tipo, quién puede llamarla y la forma de su entrada.
HERRAMIENTAS = {
    "check_coverage": {
        "tipo": "read",
        "actores": ["agente-ventas", "agente-activaciones"],
        "entrada": {
            "type": "object",
            "required": ["normalized_address_id"],
            "additionalProperties": False,
            "properties": {
                "normalized_address_id": {"type": "string", "pattern": "^DIR-(ACA|ROB)-[0-9]{2}-[0-9]{3}$"}
            },
        },
    },
    "request_billing_adjustment": {
        "tipo": "write",
        "actores": ["agente-retencion", "agente-ingresos"],
        "entrada": {
            "type": "object",
            "required": ["billing_account", "amount_usd", "reason"],
            "additionalProperties": False,
            "properties": {
                "billing_account": {"type": "string", "pattern": "^CF-[0-9]+$"},
                "amount_usd": {"type": "number", "exclusiveMinimum": 0},
                "reason": {"enum": ["baja_facturada", "tarifa_incorrecta"]},
            },
        },
    },
}

# El sistema de registro simulado: lo que el agente nunca toca directamente.
COBERTURA = {"DIR-ACA-14-220": "eligible", "DIR-ROB-03-045": "not_covered"}
LIBRO_DE_AJUSTES = []   # el "BSS" donde quedan los ajustes
RECIBOS = {}            # clave de idempotencia -> recibo ya entregado

def rechazar(codigo, detalle):
    return {"status": "rejected", "code": codigo, "detail": detalle}

def llamar(c):
    h = HERRAMIENTAS.get(c.get("tool_name"))
    if not h:
        return rechazar("unknown_tool", "la herramienta no está en el catálogo")
    ctx = c.get("execution_context", {})
    if ctx.get("actor_id") not in h["actores"]:
        return rechazar("permission_denied", ctx.get("actor_id", "?") + " no puede usar " + c["tool_name"])
    errores = [e.message for e in Draft202012Validator(h["entrada"]).iter_errors(c.get("input", {}))]
    if errores:
        return rechazar("invalid_input", errores)
    if h["tipo"] == "write":
        if not c.get("idempotency_key"):
            return rechazar("missing_idempotency_key", "toda escritura lleva clave")
        if not c.get("approval_reference"):
            return rechazar("approval_required", "falta la referencia de aprobación")
        clave = c["idempotency_key"]
        if clave in RECIBOS:                      # el mismo intento otra vez
            return dict(RECIBOS[clave], replayed=True)
        LIBRO_DE_AJUSTES.append(c["input"])       # el efecto, una sola vez
        RECIBOS[clave] = {"status": "done", "receipt": "REC-%04d" % len(LIBRO_DE_AJUSTES)}
        return RECIBOS[clave]
    # lectura
    estado = COBERTURA.get(c["input"]["normalized_address_id"], "unknown")
    return {"status": estado, "evidence_source": "factibilidad", "data_freshness_seconds": 25}

def mostrar(titulo, respuesta):
    print(titulo)
    print("  ", json.dumps(respuesta, ensure_ascii=False))

lectura = {
    "tool_name": "check_coverage",
    "execution_context": {"actor_id": "agente-ventas", "correlation_id": "corr-1"},
    "input": {"normalized_address_id": "DIR-ACA-14-220"},
}
mostrar("1. Lectura, Las Acacias", llamar(lectura))
lectura["input"]["normalized_address_id"] = "DIR-ROB-03-045"
mostrar("2. Lectura, Los Robles", llamar(lectura))

ajuste = {
    "tool_name": "request_billing_adjustment",
    "execution_context": {"actor_id": "agente-ingresos", "correlation_id": "corr-2"},
    "input": {"billing_account": "CF-48203", "amount_usd": 30, "reason": "baja_facturada"},
    "idempotency_key": "corr-2-adjust-1",
}
mostrar("3. Escritura sin aprobación", llamar(ajuste))
ajuste["approval_reference"] = "apr-fin-2210"
mostrar("4. Escritura con aprobación", llamar(ajuste))
mostrar("5. El mismo intento otra vez", llamar(ajuste))
print("Ajustes en el libro:", len(LIBRO_DE_AJUSTES))
```

```
# Windows
py -m venv .venv
.venv\Scripts\python -m pip install jsonschema
.venv\Scripts\python -X utf8 puerta.py

# macOS y Linux
python3 -m venv .venv
.venv/bin/python -m pip install jsonschema
.venv/bin/python puerta.py
```

**Qué observar:** las lecturas devuelven el estado con su fuente y su frescura: Las Acacias es `eligible` y Los Robles, `not_covered` (Clara Vargas va a la lista de espera, no a una fecha inventada). La escritura sin aprobación se rechaza con `approval_required` y el libro queda vacío. Con aprobación se ejecuta y devuelve un recibo; el quinto intento, idéntico, devuelve **el mismo recibo** con `replayed: true` y el libro sigue con un solo ajuste: eso es idempotencia. Pruébalo: cambia `CF-48203` por `48203` o `agente-ingresos` por `agente-ventas`.

## Las APIs abiertas de TM Forum como referencia

Cada sistema habla a su manera. Para no inventar un contrato por cada uno, la industria tiene un vocabulario común: el **TM Forum** es una asociación de operadores y proveedores de telecomunicaciones, y sus **Open APIs** son más de cincuenta especificaciones publicadas como archivos **OpenAPI** (un formato estándar para describir APIs), cada una con un número que empieza con `TMF`. Ellas dicen qué campos tiene un «pedido» o una «cotización» y cómo se llama cada uno.

Estas son las que sirven de referencia para las herramientas de este curso, con la herramienta del contrato canónico que se apoya en cada una (los nombres de las APIs son los oficiales; el detalle de cómo se usan en un operador está en [«Arquitectura de los sistemas de un telco»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/11-tm-forum-y-contratos.html)):

| Capacidad | API de referencia | Herramienta del contrato canónico |
|---|---|---|
| Cliente | TMF629 *Customer Management* y TMF717 *Customer360 Management* | `get_customer_profile` |
| Catálogo de productos | TMF620 *Product Catalog Management* | `get_catalog` |
| Elegibilidad comercial de una oferta | TMF679 *Product Offering Qualification* | `qualify_offerings` |
| Factibilidad técnica del servicio | TMF645 *Service Qualification Management* | `check_coverage` |
| Citas de instalación | TMF646 *Appointment* | `get_installation_slots` (leer turnos), `schedule_technical_visit` (reservar) |
| Cotizaciones | TMF648 *Quote Management* | `get_price_quote` |
| Pedidos comerciales | TMF622 *Product Ordering Management* | `create_product_order` (crear), `get_order_status` (seguir) |
| Pedidos técnicos (órdenes de servicio) | TMF641 *Service Ordering Management* | `get_service_order` |
| Activación y configuración | TMF640 *Service Activation and Configuration* | ninguna: el agente no activa servicios |
| Inventario de productos y de servicios | TMF637 y TMF638 | `get_service_inventory` |
| Problemas del servicio y pruebas | TMF656 *Service Problem Management* y TMF653 *Service Test Management* | `get_service_diagnosis` |
| Facturas y pagos | TMF678 *Customer Bill Management* y TMF676 *Payment Management* | `get_bill_details`, `request_billing_adjustment` |
| Reglas y acciones propias del operador | ninguna de TM Forum | `get_eligible_retention_actions` (acciones que el motor permite al guardián), `submit_approved_offer`, `cancel_contract` (siempre con una persona), `record_activation` |

La figura une esa tabla con las herramientas de los agentes.

*Diagrama: **De la pregunta del agente a la API de referencia.** Tres columnas y nueve filas: la pregunta del agente (cobertura, ofertas, precio, turno, pedido, orden técnica, servicio activo, causa de una falla, factura), la API abierta de TM Forum que sirve de referencia y la herramienta del contrato canónico; en el turno y en el pedido hay dos, una de lectura y otra de escritura. Un bloque al pie reúne las cuatro herramientas propias, sin API de TM Forum. Al final, la advertencia: es una referencia para normalizar, no una promesa de que cada sistema la implemente.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-diagrama-4))

**Referencia para normalizar, no una promesa.** Que TM Forum tenga una API de pedidos no significa que el BSS de Fibra Ejemplo la implemente, ni en la misma versión, ni sin extensiones. Un contrato de TM Forum describe la **forma** (un pedido tiene líneas y cada línea una acción); el catálogo lo define cada operador. Si el sistema real implementa la API, el adaptador es casi directo; si no, traduce, y el agente no se entera. Antes de depender de una API, se confirma qué versión implementa el proveedor.

### Práctica (en la terminal): Lee la especificación pública de TMF622 con unas pocas líneas de Python

Vas a descargar de GitHub la especificación de TM Forum para TMF622, versión 4.0.0 (un archivo JSON público) y leer de ella lo que dice un pedido: qué es obligatorio, qué estados tiene y qué eventos publica. No instala nada: usa la biblioteca estándar de Python. Necesitas Python 3.8 o más nuevo y conexión a Internet. Guarda el código como `tmf.py`.

```
import json
import urllib.request

URL = "https://raw.githubusercontent.com/tmforum-apis/TMF622_ProductOrder/main/TMF622-ProductOrder-v4.0.0.swagger.json"
d = json.load(urllib.request.urlopen(URL))
print(d["info"]["title"], d["info"]["version"])
print("Obligatorio al crear un pedido:", d["definitions"]["ProductOrder_Create"]["required"])
print("Obligatorio en cada línea:", d["definitions"]["ProductOrderItem"]["required"])
print("Estados del pedido:", d["definitions"]["ProductOrderStateType"]["enum"])
print("Eventos:", [k for k in d["definitions"] if k.endswith("Event")])
```

```
# Windows
py -X utf8 tmf.py

# macOS y Linux
python3 tmf.py
```

**Qué observar:** lo obligatorio es muy poco: una lista de líneas y, en cada una, un `id` y una `action`; el resto (cliente, cuenta de facturación, canal, fecha pedida) es opcional. Cuenta los once estados y piensa cuáles necesita de verdad un agente: «¿va bien, atascado o terminado?». Ese recorte es trabajo del adaptador. Si el repositorio cambia de nombre o de versión, busca «TMF622 Product Ordering» en el [repositorio de TM Forum en GitHub](https://github.com/tmforum-apis/TMF622_ProductOrder).

## Los adaptadores propios

Las APIs de TM Forum cubren los sistemas de negocio. En un operador de fibra hay otros que casi nadie estandarizó; para cada uno hay un **adaptador** (*adapter*) propio, que traduce al contrato canónico:

| Adaptador | Qué entrega | Regla para el agente |
|---|---|---|
| **GIS** (*Geographic Information System*, sistema de información geográfica) | Dónde pasa la fibra y qué casas «están pasadas» (*homes passed*) | Solo lectura. Una casa pasada no es una casa vendible hasta que hay factibilidad y puerto libre |
| **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central) y **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de la casa), vía el [gestor de OLT](https://aaramirez.github.io/gestores-de-olt/temario.html) | Estado de la ONT, potencia óptica, tareas de alta | Diagnóstico de solo lectura; cambiar la OLT solo por operaciones autorizadas, nunca desde el agente de ventas |
| **ACS** (*Auto Configuration Server*, servidor de autoconfiguración que administra los routers a distancia), vía [gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html) | Estado del router de la casa, Wi-Fi, firmware | Leer para diagnosticar; el reinicio remoto es una escritura con aprobación |
| **AAA** (*Authentication, Authorization and Accounting*, autenticación, autorización y contabilidad) y **RADIUS** (*Remote Authentication Dial-In User Service*, el protocolo con que la red pregunta si una cuenta puede conectarse), vía [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html) | Si la cuenta tiene sesión y qué plan aplica | Solo lectura; el agente nunca corta ni reconecta |
| **Sistemas heredados** (*legacy*) | Datos que solo viven en un sistema viejo | Con más desconfianza: se marcan como «de origen heredado» y se **concilian** (*reconcile*: se comparan con el sistema de registro hasta que cuadren) |
| **Agenda de campo** (**FSM**, *Field Service Management*, gestión de servicio en campo), vía [gestión de servicio en campo](https://aaramirez.github.io/gestion-de-servicio-en-campo/temario.html) | Turnos reales de las cuadrillas | La visita se ofrece solo con un turno confirmado |

La idea de fondo se repite: **el agente no sabe cómo se habla con la OLT**; pide `get_ont_status` y recibe un estado canónico con su frescura. Si el operador cambia de marca de OLT, se reescribe el adaptador. Dos reglas valen para todos: **solo lectura salvo permiso explícito**, y ningún secreto en el agente: las credenciales viven en la puerta.

## Un error que se traduce, no que se esconde

Los sistemas fallan de maneras raras: `task timeout`, `9002 internal error`, `ERR 17`. Con un «error genérico», el agente queda ciego: no sabe si esperar, reintentar, preguntar al cliente o llamar a una persona. Con el error crudo, le dice al cliente «error 9002», que no le sirve a nadie.

Un adaptador bien hecho **traduce**: convierte cada error en un código canónico y dice si **se puede reintentar** y **qué hacer**.

- `upstream_timeout`: el sistema no contestó a tiempo. Reintentable, con la misma clave y un poco de espera.
- `device_unreachable`: el equipo de la casa no responde. No se reintenta: se deriva a soporte técnico.
- `address_not_found`: la dirección no está en el GIS. No se reintenta: se le pide otra dirección al cliente.
- `conflict_in_legacy`: el sistema viejo ya tiene ese dato. No se reintenta: se escala a una persona.

El reintento tiene límites. Tras un número de fallos seguidos (por ejemplo, tres), un **cortacircuitos** (*circuit breaker*) deja de llamar al sistema un rato, como el interruptor de una casa, para no empeorar la situación ni gastar cuota. La tarea de alta de la casa 238, que murió en el gestor de OLT y dejó atascados el pedido `PC-49238` y la orden `OS-95238` (capítulo 7), solo se decide bien si el adaptador dice `upstream_timeout` (reintentar un par de veces) y no un mensaje mudo.

*Diagrama: **Traducir un error, no esconderlo.** A la izquierda, cuatro sistemas con su error crudo: el gestor de OLT dice `task timeout`; el ACS, `9002 internal error`; el GIS, `404 sin geometría`; el sistema heredado, `ERR 17`. En el centro, el adaptador, que traduce código, estado y qué hacer. A la derecha, lo que recibe el agente: `upstream_timeout` (reintentable: esperar y reintentar con la misma clave), `device_unreachable` (no reintentable: derivar a soporte técnico), `address_not_found` (no reintentable: pedir otra dirección) y `conflict_in_legacy` (no reintentable: escalar a una persona).* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-diagrama-5))

## Los eventos del negocio

Hasta aquí, el agente **pregunta**. Pero muchas cosas pasan sin que nadie pregunte: un pedido se atasca, un servicio se activa. Para eso están los **eventos** (*events*): avisos breves que un sistema publica cuando algo ocurre y que otros reciben. Se publican en el **bus de eventos** (*event bus*), el cartero común de los sistemas, que [«Arquitectura de los sistemas de un telco»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/09-apis-eventos-y-buses.html) presenta a fondo en su capítulo 9. Un evento dice «esto pasó», no «haz esto».

Los eventos mínimos de este curso son once, en el orden aproximado de la vida de una venta: `lead.created` (nació un prospecto), `coverage.qualified` (se confirmó o negó la cobertura), `quote.accepted`, `product_order.created`, `appointment.confirmed`, `service_order.failed`, `service.activated`, `billing.started`, `retention.case_opened`, `offer.accepted` e `invoice.reconciled`. La figura de abajo los ordena y los colorea según quién los emite.

Cada evento lleva un **sobre** (*envelope*) con los mismos datos de control, para que cualquier consumidor sepa qué hacer con él sin leerlo entero. El formato exacto es propio del curso (existen estándares, como **CloudEvents**, que definen un sobre común):

```
{
  "event_id": "evt-act-7741",
  "event_type": "service.activated",
  "event_version": "1.0",
  "occurred_at": "2026-12-10T10:41:07-05:00",
  "source": "gestor-de-ordenes",
  "sequence": 7,
  "correlation_id": "corr-20261210-0238",
  "subject": {"customer_id": "48238", "order_id": "OS-95238"},
  "sensitivity": "internal",
  "dedup_key": "OS-95238:service.activated:7"
}
```

Son versión, hora, identificador del cliente y de la orden, origen, **secuencia** (un número que crece con cada evento de una misma orden), correlación, clasificación de sensibilidad y una huella de **deduplicación** (*deduplication*), la marca que permite reconocer el mismo evento recibido dos veces.

## Entrega al menos una vez, duplicados y eventos tardíos

Aquí viene la parte incómoda. Un bus de eventos suele ofrecer **entrega al menos una vez** (*at-least-once delivery*): garantiza que el evento llega, pero no que llega **una sola vez**. Funciona así: el bus entrega el evento al consumidor y espera una confirmación (*ack*, de *acknowledgement*). Si el consumidor se cae a la mitad, o la confirmación se pierde, el bus lo vuelve a entregar. Es mejor recibir un aviso dos veces que no recibirlo, pero obliga a tres cosas.

**Deduplicar.** El consumidor guarda el `event_id` (o la huella) de lo que ya procesó y descarta lo repetido. Un evento `invoice.reconciled` que llega dos veces no puede acreditar US$30 dos veces a Nora Vidal; un `service.activated` repetido no puede arrancar dos veces la facturación.

*Diagrama: **Una entrega repetida, sin efecto doble.** Tres participantes: el bus de eventos, el consumidor (la facturación) y su registro de eventos procesados. ① El bus entrega `service.activated`. ② El consumidor consulta su registro: no está, así que arranca la facturación y lo anota. ③ La confirmación (*ack*) se pierde (línea naranja punteada). ④ Sin confirmación, el bus reenvía el evento. ⑤ El consumidor ve que ya está en su registro y lo descarta. ⑥ Confirma al bus. A la derecha, las dos fases.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-diagrama-7))

**Aceptar que algunos llegan tarde y fuera de orden.** La red no garantiza el orden. En la casa 238, la tarea de alta murió a las 10:02 y la orden no devolvió ningún error: quedó «ejecutando». El OSS publica `service_order.failed` (secuencia 5) solo cuando vence la espera de la orden, y por una demora del bus ese aviso llega a las 10:44. Mientras tanto, tras el reintento de las 10:38, el servicio se activó a las 10:41 (`service.activated`, secuencia 7). Un consumidor ingenuo recibe primero la activación y después la falla, y deja el servicio como «fallido» cuando ya está activo. La regla: se compara la **secuencia** con la última aplicada, y el evento con secuencia menor se descarta.

**Confirmar el estado final en el sistema de registro.** Un evento es una **pista**, no la verdad. Puede estar repetido, tarde, perdido o equivocado. Antes de contarle algo importante al cliente («su servicio ya está activo», «le devolvimos US$30»), el agente consulta el estado en el sistema de registro, que es el que manda (capítulo 9). Los eventos sirven para despertar al agente y a los flujos; la verdad se pregunta.

*Diagrama: **Los eventos y su desorden.** Arriba, la cadena de once eventos del negocio de `lead.created` a `invoice.reconciled`, con un color por origen: canal, red, negocio o agente. Abajo, un caso de eventos fuera de orden en la casa 238: `service_order.failed` (secuencia 5, hecho a las 10:02, publicado al vencer la espera) y `service.activated` (secuencia 7, 10:41). Al consumidor llega primero el 7 y después el 5, a las 10:44. La regla: 5 es menor que 7, ya aplicado, y se descarta. Al pie, la advertencia final: aun así, el estado final se confirma en el sistema de registro.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-diagrama-6))

Entrega el mismo evento varias veces, quita y pon la idempotencia y manda un evento tardío.

> **Laboratorio interactivo: El mismo evento dos veces**
>
> Elige un evento (crear el pedido de la casa 220, arrancar la facturación o acreditar US$30 a Nora Vidal) y entrégalo varias veces, como haría un bus que reenvía. Con idempotencia, el consumidor descarta lo repetido; sin ella, se duplican pedidos, facturas o créditos. Después manda un evento tardío y mira si el estado del servicio retrocede, y confirma en el sistema de registro.
>
> El bus entrega al menos una vez: si el consumidor se cae antes de confirmar, el mismo evento vuelve. Aprieta «Entregar el evento» varias veces para simularlo.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/10-herramientas-contratos-y-eventos.html#10-lab-2

> **Un caso real.** Un operador FTTH de la región conectó el aviso de «servicio activado» del bus directamente con la facturación. Tras una caída breve del bus, los avisos pendientes se reenviaron todos juntos y la facturación, que no guardaba los identificadores procesados, arrancó una segunda factura para cientos de servicios. Corregirlo costó semanas de notas de crédito y llamadas de clientes confundidos. El arreglo fue triple: una clave de deduplicación en cada consumidor, la secuencia por orden para descartar avisos viejos y una consulta al sistema de registro antes de cualquier cobro. La lección: «al menos una vez» no es «una sola vez»; esa parte la pone quien consume.

> **En la práctica.** Si un sistema de tu trabajo reintenta (una facturación, un envío de mensajes, una carga de pedidos), pregunta a su equipo: «¿qué pasa si esto llega dos veces?». Si la respuesta es «no debería pasar», no hay idempotencia. En finanzas, pide ver el identificador único de cada cargo y de cada crédito: demuestra que un ajuste se hizo una sola vez. En atención, un aviso del sistema no es una confirmación: mira el sistema de registro antes de decirle al cliente que algo ya quedó hecho.

Nicolás vuelve a correr su prueba con la puerta puesta. El primer intento tarda ocho segundos; el agente reintenta con la misma clave; la puerta devuelve el mismo recibo y el BSS cuenta un pedido. Está listo para que Silvana pregunte lo siguiente: ¿qué información recibe el agente para decidir bien, y qué hace si un ticket trae instrucciones escondidas? Eso es el capítulo 11.

El patrón que te llevas: el agente nunca habla directo con un sistema; pasa por una puerta que valida, deja recibo y no repite efectos.

### Pruébate

- **¿Qué cinco comprobaciones hace la puerta de herramientas en cada llamada?**
  Respuesta: El contrato, la autorización por operación y por objeto, la cuota, el límite económico y la auditoría.
- **¿Por qué no basta con que un agente tenga permiso sobre la herramienta «ajustar facturas»?**
  Respuesta: Porque la autorización también es por objeto: debe poder usarla sobre esa cuenta de ese cliente. Si no, un error o un engaño le permitiría tocar la cuenta de cualquiera.
- **¿Qué es la clave de idempotencia y qué evita?**
  Respuesta: Una clave única por intento: la puerta guarda su recibo y, si la misma clave llega otra vez, devuelve el recibo sin volver a ejecutar. Evita que un reintento cree pedidos, ajustes o cargos duplicados.
- **¿Qué significa que las APIs de TM Forum sean «una referencia, no una promesa»?**
  Respuesta: Que sirven de idioma común para normalizar contratos, pero no garantizan que el sistema del operador las implemente, ni en qué versión ni sin extensiones. El adaptador traduce lo que falte.
- **Un sistema responde «ERR 17». ¿Qué debe entregarle el adaptador al agente?**
  Respuesta: Un error canónico con un código (por ejemplo, `conflict_in_legacy`), si se puede reintentar y qué hacer (escalar a una persona), no el mensaje crudo ni un error genérico.
- **Llegan primero el evento `service.activated` (secuencia 7) y después `service_order.failed` (secuencia 5) de la misma orden. ¿Qué hace el consumidor?**
  Respuesta: Descarta el segundo, porque su secuencia es menor que la ya aplicada; y antes de informar al cliente confirma el estado en el sistema de registro.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es OAuth 2.0 y qué es un *scope* (alcance) en una autorización?
   Pista: busca «OAuth 2.0 scopes [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749)».
2. ¿Qué diferencia hay entre OpenAPI y AsyncAPI, y para qué se usa cada una?
   Pista: busca «OpenAPI vs AsyncAPI».
3. ¿Qué es CloudEvents y qué campos obligatorios define para un evento?
   Pista: busca «CloudEvents specification attributes».
4. ¿Qué significan las familias de códigos HTTP 2xx, 4xx y 5xx, y por qué importa distinguir un 429 de un 500 al reintentar?
   Pista: busca «códigos de estado HTTP 429 y 503».
5. ¿Por qué no se puede confiar en la hora de dos computadoras para ordenar eventos, y qué son los relojes lógicos?
   Pista: busca «Lamport clocks ordenar eventos».

### Para saber más

- [TMF622 Product Ordering: la especificación pública en GitHub (inglés)](https://github.com/tmforum-apis/TMF622_ProductOrder) · norma
- [Open APIs de TM Forum en GitHub, con todas las especificaciones citadas (inglés)](https://github.com/tmforum-apis) · referencia
- [Arquitectura de los sistemas de un telco, capítulo 11: TM Forum y contratos](https://aaramirez.github.io/arquitectura-de-sistemas-telco/11-tm-forum-y-contratos.html) · curso
- [JSON Schema: guía de comprensión (inglés)](https://json-schema.org/understanding-json-schema/) · referencia
- [Claves de idempotencia en una API de pagos (Stripe, inglés)](https://docs.stripe.com/api/idempotent_requests) · referencia
- [Especificación CloudEvents (inglés)](https://github.com/cloudevents/spec) · norma
