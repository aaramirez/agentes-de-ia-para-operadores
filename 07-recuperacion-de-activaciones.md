---
titulo: "La recuperación de activaciones: que ninguna venta muera antes de facturar"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 07 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La recuperación de activaciones: que ninguna venta muera antes de facturar

*Una venta aceptada no es un cliente hasta que el servicio funciona y llega la primera factura. Este capítulo sigue a un agente que vigila los pedidos entre la venta y esa factura, encuentra dónde se atascó cada uno y lo destraba solo cuando hacerlo es seguro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html.

El jueves 10 de diciembre, a las 9:50, la cuadrilla de Camila termina de instalar la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo que recibe la fibra en la casa) en la casa 238 de Las Acacias. La luz de la caja está verde. En el sistema de campo, la visita queda «completada». En el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), la venta figura como «ganada». En el **BSS** (*Business Support Systems*, sistemas de soporte del negocio), el pedido comercial `PC-49238`, de la cuenta 48238, dice «en curso». Todo parece normal. Pero a las 10:02, cuando el sistema de órdenes le pide al gestor de **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central que atiende a un grupo de casas) que termine el alta de la ONT 17 del puerto `0/5/3`, el proceso que lleva esa tarea se cae a mitad de camino. Nadie recibe un error. La orden de servicio `OS-95238` se queda en «ejecutando», esperando una respuesta que no va a llegar.

El cliente tiene una ONT con luz verde y ningún Internet. Fibra Ejemplo tiene una venta aceptada, una instalación pagada y ninguna factura. Si nadie lo ve, el cliente lo descubrirá días después, cuando llame a Lucía enojado.

Este capítulo trata del agente que existe para que eso no pase: **`agente-activaciones`**, la **recuperación de activaciones** (*Activation Recovery*). Es el cuarto de los cinco agentes del portafolio (capítulo 1). Su trabajo no es vender ni retener: es lograr que lo que ya se vendió llegue a facturarse.

## La fuga silenciosa: ventas aceptadas que nunca se activan

Los otros agentes del portafolio atacan fugas que alguien nota: el cliente que llama para irse, el prospecto que no compra. Esta es distinta. Es una **fuga silenciosa**: el cliente quiere el servicio, el operador quiere dar el servicio y, aun así, el dinero no entra porque el pedido se detuvo en un lugar donde nadie mira.

La industria le dice **fallout** (*fallout*, literalmente «lo que se cae») a un pedido que sale del camino automático y necesita que alguien lo resuelva. El curso de **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones) lo explica a fondo, con su bandeja de órdenes caídas y su tasa de flujo directo; aquí basta recordar que **el fallout visible no es el problema**. Una orden que cae a la bandeja con un código de causa tiene dueño y se atiende. El problema es el pedido que no cae a ninguna parte: queda «en curso» en un sistema, «completado» en otro y sin dueño en el medio.

Con las cifras del ejemplo del curso (supuestos para ilustrar, no datos de un operador real), imagina un mes de Fibra Ejemplo con 2.000 pedidos de alta aceptados. Si 10 de cada 100 no llegan a activarse (fallout), son 1.800 altas activadas y 200 pedidos que no avanzan solos: ese es el universo de este agente. Cada uno vale, en promedio, el **ARPU** (*Average Revenue Per User*, ingreso medio por usuario) de US$42 al mes. Mientras un pedido espera, no factura: ese es el costo directo. El costo grande es otro: **un cliente que espera días termina cancelando antes de instalar**, y esa venta no vuelve. Cuánto de esa pérdida se le atribuye al agente es una pregunta de medición (capítulo 13), no de entusiasmo.

*Diagrama: **El camino de un pedido y los siete lugares donde se atasca.** Una sigla de la figura: **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio), el plazo que cada etapa se compromete a cumplir. De izquierda a derecha, cinco estaciones: la venta en el CRM, el pedido comercial en el BSS, la orden de servicio en el OSS, la visita de campo y la activación en la red; al final, la confirmación en el BSS con la primera factura. Siete gotas marcan los atascos típicos y llevan el nombre de su disparador: SLA vencido, estado incompatible, falla de aprovisionamiento, técnico ausente, puerto ocupado, error de inventario y activación sin confirmar. Debajo, cada sistema ve solo su tramo: ninguno ve el camino completo, y por eso hace falta un agente que lo recorra entero.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html#07-diagrama-1))

> **Imagínalo así.** Un pedido de alta se parece a un paquete que cruza cuatro empresas de mensajería. Cada empresa sabe dónde está el paquete dentro de su tramo y ninguna sabe si llegó al final. Si se pierde en el traspaso entre la segunda y la tercera, las dos juran que cumplieron. Alguien tiene que seguir el número de guía de punta a punta, y no esperar a que el destinatario llame para preguntar.

## Los disparadores: cuándo se despierta el agente

El agente no recorre los cien mil clientes buscando problemas. **Escucha eventos** (*events*), los avisos que los sistemas publican cuando algo cambia, en un **bus de eventos** (*event bus*, el canal compartido donde los sistemas dejan sus avisos; el capítulo 10 explica cómo se entregan). Se despierta con siete disparadores, los del plan de la mejora:

| Disparador | Qué dice | Ejemplo en Las Acacias |
|---|---|---|
| **SLA vencido** | El pedido pasó el tiempo que el operador se comprometió a dar para esa etapa | La activación debía terminar 30 minutos después de enviar la tarea de alta |
| **Estado incompatible** | Dos sistemas cuentan historias que no pueden ser verdad a la vez | Campo dice «instalado» y el OSS dice «paso 3 de 5» |
| **Falla de aprovisionamiento** | La red rechazó o perdió una orden de configuración | La tarea de alta de la casa 238 murió sin avisar |
| **Técnico ausente** | La visita agendada no ocurrió | La cuadrilla no se presentó en el turno |
| **Puerto ocupado** | La orden quiere un puerto o un número que ya tiene dueño | Dos órdenes reservaron el mismo puerto de la caja |
| **Error de inventario** | Lo que dice el inventario no coincide con lo que hay en la calle | La serie cargada no es la de la ONT instalada |
| **Activación sin confirmar en el BSS** | La red ya da servicio, pero el BSS no lo sabe | El cliente navega y su pedido sigue «pendiente» |

El SLA es aquí un compromiso interno entre áreas, no un contrato con el cliente: «activar en 30 minutos desde que se envía el alta», «crear la orden en el OSS en 15 minutos». Cada etapa tiene el suyo, y el vencimiento de cualquiera de ellos es el disparador más común.

Un disparador no es todavía un problema. Es una **sospecha** que el agente confirma. Un pedido que espera la validación de identidad del cliente también supera el plazo de una etapa, pero no está atascado: está esperando a una persona. Por eso lo primero que hace el agente con cada disparador es preguntarse si el pedido está de verdad detenido y por quién.

## Correlacionar el pedido entre CRM, BSS, OSS y la gestión de campo

Para saber dónde está un pedido hay que preguntarle a cuatro sistemas. **Correlacionar** (*correlate*) es armar, con las respuestas de todos, una sola historia. Cada uno guarda un pedazo:

- El **CRM** sabe que la venta se ganó y quién es el cliente.
- El **BSS** tiene el pedido comercial (`PC-49238`), con sus precios, y es el que factura.
- El **OSS** descompone el pedido en una orden de servicio (`OS-95238`) con sus pasos técnicos.
- La **gestión de servicio en campo** (*Field Service Management*, FSM) sabe si el técnico fue, qué instaló y con qué serie.

A ellos se suma el **gestor de OLT** (el programa que habla con las OLT del operador; tiene su propio curso), que sabe qué hay realmente configurado en la OLT. Si lo que cuenta el gestor no coincide con lo que dice el OSS, ahí está el atasco.

La clave de la correlación es un identificador que todos compartan. En Fibra Ejemplo el pedido comercial lleva a la orden de servicio, la orden lleva al servicio (`SRV-<cliente>-01`) y el servicio lleva a la ONT por su número de serie. Con ese hilo, el agente arma una tabla de «lo que dice cada sistema» para el mismo pedido. La casa 238, a las 10:32, se vería así:

| Sistema | Lo que dice | ¿Cuadra? |
|---|---|---|
| CRM | Venta ganada, instalación realizada | Sí |
| BSS (pedido `PC-49238`) | `inProgress`, en curso | Sí, todavía |
| FSM | Visita completada a las 9:50, ONT conectada | Sí |
| OSS (orden `OS-95238`) | Paso 3 de 5, «alta de ONT en OLT», enviado a las 10:02 sin respuesta | No: lleva 30 minutos en un paso de segundos |
| Gestor de OLT | ONT 17 de `0/5/3` vista, pero sin perfil ni **VLAN** (*Virtual LAN*, red local virtual que separa el tráfico de cada servicio) | No: el alta quedó a medias |

Ningún sistema está «roto». Lo roto es la **diferencia entre ellos**, y solo se ve al ponerlos lado a lado. Por eso la correlación es lo primero que construye este agente, y por eso los estados de cada sistema deben estar documentados antes de empezar (última sección).

*Diagrama: **El rescate de la casa 238, mensaje por mensaje.** Cinco participantes: el OSS, el gestor de OLT, el agente de activaciones, el BSS y la persona de operaciones; el tiempo corre hacia abajo. En la detección (①), el OSS avisa que venció el SLA de activación y eso despierta al agente. En el diagnóstico (② a ⑤), el agente lee la orden, el pedido y la ONT 17, todo en modo de solo lectura, y concluye que el alta quedó a medias. En la acción (⑥ a ⑧), avisa a operaciones, reintenta el alta con una clave de idempotencia y el gestor la completa. En la validación (⑨ y ⑩), comprueba con el BSS que el pedido está completado y que la primera factura saldrá en el ciclo del 15. A la derecha, qué ocurre en cada fase.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html#07-diagrama-2))

> **Laboratorio interactivo: Tablero de pedidos atascados**
>
> Once pedidos de Las Acacias que hoy no avanzan. Filtra por etapa y por causa, abre un pedido y mira qué dice cada sistema, el diagnóstico del agente con su confianza y el paso que propone: reintentar, reagendar, bloquear o escalar. La lectura suma cuánto ingreso mensual está en espera en lo que filtraste.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html#07-lab-1

## Diagnosticar en modo de solo lectura y proponer el procedimiento

Con la historia armada, el agente **diagnostica**. Y lo hace bajo una regla que no se negocia: **mientras diagnostica, solo lee**. Consulta el pedido, la orden, la visita, el estado de la ONT, la señal óptica y el historial de intentos. No cambia nada. Es la diferencia entre un médico que examina y uno que opera sin haber mirado las radiografías.

El diagnóstico es una conclusión con tres partes: **qué pasó**, **con qué evidencia** y **con cuánta confianza**. Para la casa 238 sería:

> Alta de la ONT 17 del puerto `0/5/3` interrumpida a las 10:02. Evidencia: la orden `OS-95238` lleva 30 minutos en el paso 3; el gestor muestra la ONT sin perfil; no hay error registrado, así que la tarea no terminó ni falló. La visita cerró bien y la serie de la ONT instalada coincide con la de la orden. Confianza: alta.

Aquí participa el modelo de lenguaje. Lee notas libres de los técnicos, mensajes de error de cada fabricante y la bitácora de la orden, y los traduce a una causa de una lista fija: **código de causa** (*reason code*). Pero la conclusión nunca depende solo de su impresión. Cada afirmación del diagnóstico se apoya en un dato leído de un sistema, y el agente la cita. Un diagnóstico sin evidencia no es diagnóstico: es una opinión.

De la causa sale la acción, y la acción sale de un **procedimiento** (*runbook*): un guion escrito por las personas que operan el sistema que dice, para cada causa conocida, qué comprobar, qué corregir y a quién llamar. «Tarea de alta sin respuesta» tiene su runbook; «puerto ocupado» tiene otro. El agente **no inventa procedimientos**: elige entre los que existen. Si una causa no tiene runbook, la respuesta correcta es escalar con el diagnóstico armado, y esa ausencia es información valiosa: indica qué procedimiento falta escribir.

Cada paso de un runbook está clasificado por el riesgo que tiene. Los de lectura corren solos. Los de escritura reversibles y repetibles pueden entrar en una lista de permitidos (siguiente sección). Los demás los hace una persona.

## Reintentar solo pasos seguros: idempotencia, límite de reintentos y cortacircuitos

La tentación es obvia: si el alta murió, volver a mandarla. En muchos casos es lo correcto. En otros es desastroso. La diferencia está en tres ideas.

**Idempotencia** (*idempotency*). Una operación es idempotente si repetirla deja el mundo igual que hacerla una sola vez. «Que la ONT 17 quede con el perfil `hogar-500`» es idempotente: pedirlo dos veces da el mismo resultado. «Agrega una ONT al puerto» no lo es: dos veces dan dos ONT, o un error de conflicto. El gestor de OLT está diseñado para recibir órdenes del primer tipo (su capítulo 10 lo cuenta). Para las escrituras del agente, el contrato de herramienta agrega una **clave de idempotencia** (*idempotency key*): una etiqueta única por intención («activar el pedido `PC-49238`, intento lógico 1»). Si la misma clave llega dos veces, el sistema responde «ya lo hice» y devuelve el recibo, sin repetir el efecto. El capítulo 10 define el contrato; aquí lo que importa es la regla: **un reintento sin clave de idempotencia no es un reintento seguro**.

**Límite de reintentos.** Incluso un paso idempotente se reintenta pocas veces. Si la tarea de alta falló tres veces, una cuarta no la va a arreglar: el problema no es de suerte, es de causa. El límite (en el laboratorio de abajo lo mueves entre 1 y 6) obliga al agente a parar y escalar. Entre un intento y otro se espera cada vez más tiempo, la llamada **espera exponencial** (*exponential backoff*), para no saturar a un sistema que ya está en problemas.

**Cortacircuitos** (*circuit breaker*). Como el interruptor de la casa, se dispara cuando algo anda mal para proteger todo lo demás. Si el gestor de OLT falla varias veces seguidas, el cortacircuitos del agente se **abre**: durante un rato ya no intenta ninguna alta, ni para esta casa ni para ninguna otra. Pasado ese tiempo pasa a **semiabierto**: deja pasar una sola prueba; si sale bien, se **cierra** y todo vuelve a la normalidad; si falla, se abre otra vez. Sin cortacircuitos, cien pedidos atascados contra un gestor caído se convierten en cien reintentos por minuto, y el agente se vuelve la causa del segundo incendio.

*Diagrama: **Reintentar, bloquear o escalar.** Árbol de decisión de arriba hacia abajo. Primero, ¿el diagnóstico tiene evidencia y la causa tiene procedimiento? Si no, se escala con el diagnóstico armado. Segundo, ¿la serie, la cuenta y el puerto coinciden en todos los sistemas? Si no, se bloquea: no se toca nada. Tercero, ¿el paso está en la lista de permitidos y es idempotente? Si no, lo hace una persona. Cuarto, ¿quedan intentos y el cortacircuitos está cerrado? Si sí, se reintenta con la misma clave; si no, se escala. Después de cada reintento, se valida: si la activación es real, se cierra el caso; si no, se vuelve a decidir con un intento menos.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html#07-diagrama-3))

*Diagrama: **Los tres estados del cortacircuitos.** Un círculo para cada estado y flechas entre ellos. Cerrado: los reintentos pasan con normalidad y se cuentan las fallas seguidas. Cuando las fallas llegan al límite (tres en el ejemplo), pasa a abierto: no se manda ningún reintento y se espera un tiempo. Pasado el tiempo, pasa a semiabierto: se permite una sola prueba. Si la prueba sale bien, vuelve a cerrado; si falla, vuelve a abierto. Debajo de cada estado, qué le pasa a un pedido que llega en ese momento: se reintenta, se deja en espera o se hace una sola prueba.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html#07-diagrama-4))

> **Laboratorio interactivo: Reintentar o escalar**
>
> Elige el tipo de falla, cuántos reintentos permite el agente y si el paso lleva clave de idempotencia. Aprieta «Correr» y mira cada intento: cuáles funcionan, cuáles repiten el mismo error y cuándo el reintento empeora el problema. Prueba la falla «el gestor perdió la respuesta» con y sin clave, y la «serie distinta» con cualquier número de intentos.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/07-recuperacion-de-activaciones.html#07-lab-2

### Práctica (en la terminal): Un reintento con y sin clave de idempotencia

Vas a correr un gestor de OLT simulado que aplica el alta de una ONT pero pierde la respuesta, y un agente que reintenta. Verás qué pasa con y sin clave de idempotencia. Solo hace falta Python 3 (sin instalar nada más) y no toca ninguna red: todo ocurre en el archivo.

Guarda este programa como `reintento.py`:

```
import sys

class Gestor:
    """Gestor de OLT simulado: aplica el alta, pero la primera respuesta se pierde."""
    def __init__(self):
        self.onts, self.recibos, self.llamadas = {}, {}, 0

    def alta(self, puerto, numero, perfil, clave=None):
        self.llamadas += 1
        if clave in self.recibos:
            return "ya aplicado (recibo " + clave + ")"
        if (puerto, numero) in self.onts:
            raise RuntimeError("conflicto: la ONT ya existe")
        self.onts[(puerto, numero)] = perfil
        if clave:
            self.recibos[clave] = "ok"
        if self.llamadas == 1:
            raise TimeoutError("sin respuesta")
        return "ok"

def agente(gestor, con_clave, maximo=3):
    clave = "activar-PC-49238-1" if con_clave else None
    for intento in range(1, maximo + 1):
        try:
            print("intento", intento, "->", gestor.alta("0/5/3", 17, "hogar-500", clave))
            return
        except TimeoutError as e:
            print("intento", intento, "-> falla transitoria:", e)
        except RuntimeError as e:
            print("intento", intento, "-> ERROR NO REINTENTABLE:", e)
            print("escalar a una persona; no seguir")
            return
    print("limite de reintentos: escalar a una persona")

modo = sys.argv[1] if len(sys.argv) > 1 else "con"
agente(Gestor(), modo == "con")
```

```
# Windows
python reintento.py sin
python reintento.py con

# macOS y Linux
python3 reintento.py sin
python3 reintento.py con
```

1. Corre primero `sin` y lee las líneas que imprime.
2. Corre `con` y compara.
3. Cambia `maximo=3` por `maximo=1` y vuelve a correr los dos modos.

**Qué observar:** el alta ya se aplicó en el primer intento, aunque la respuesta se perdió. Sin clave, el segundo intento choca con una ONT que ya existe y el agente tiene que parar y escalar: un error no reintentable, causado por el propio reintento. Con clave, el segundo intento recibe «ya aplicado» y el caso se cierra bien. Con `maximo=1`, el agente escala sin saber que el alta funcionó: por eso, después de un tiempo de espera, hay que validar el estado real en el sistema de registro antes de decidir.

## Bloquear ante una diferencia de inventario y nunca activar el servicio de otra cuenta

Hay un tipo de atasco donde **hacer menos es hacer lo correcto**: cuando lo que dicen los sistemas sobre *qué* se está activando no coincide.

En la casa 231 de Las Acacias, la ONT instalada es la `EJMP0002E531`, pero la orden de servicio se cargó con la `EJMP0002E351`: dos dígitos intercambiados al teclear. Si el agente (o un reintento ingenuo) insiste en el alta con la serie de la orden, la OLT no encuentra esa ONT. Pero hay una variante peor. Imagina que esa serie `E351` sí existe y está instalada en otra casa del mismo puerto. Un reintento «exitoso» activaría el servicio de la casa 231 sobre el equipo de un vecino: el vecino pierde Internet, la casa 231 sigue sin servicio y el sistema registra un alta correcta.

Por eso este agente tiene tres reglas de bloqueo, sin excepciones:

1. **Si la serie, la cuenta o el puerto no coinciden entre sistemas, no se reintenta.** Se **bloquea** el pedido: se marca con el motivo, se dejan las evidencias y se escala a la persona que corrige el dato. No hay límite de reintentos que valga, porque reintentar un dato equivocado no lo arregla.
2. **Nunca se activa un servicio que pertenece a otra cuenta.** Antes de cualquier escritura, el agente verifica que la ONT, el puerto y el servicio estén asignados al cliente del pedido. La autorización es por cliente y por objeto, no solo por nombre de herramienta (capítulo 14).
3. **Nunca se corrige un dato maestro.** El agente puede proponer «la serie correcta parece ser `E531`, porque es la que el técnico escaneó al instalar», pero el cambio de inventario lo hace quien es dueño de ese inventario.

Esta regla tiene un costo: el agente deja pedidos esperando que podría haber «arreglado». Es el costo correcto. Un pedido atascado es una pérdida pequeña y visible; un servicio activado a la cuenta equivocada es un incidente de seguridad y de confianza. El criterio de siempre: **ante la duda de a quién pertenece el servicio, se detiene**.

## Validar la activación real y la primera factura

Reintentar con éxito no es terminar. El pedido solo está resuelto cuando el cliente tiene servicio **y** el BSS lo sabe **y** la primera factura está en camino. El agente valida las tres cosas, cada una contra su sistema de registro, no contra la respuesta del reintento:

- **La red.** La ONT está en línea en la OLT, con su perfil, su VLAN y una potencia de recepción dentro del rango. En la casa 238, la ONT 17 del puerto `0/5/3` aparece en línea y con el perfil aplicado.
- **La sesión.** El servidor **RADIUS** (*Remote Authentication Dial-In User Service*, el que autentica al cliente y lo deja entrar a la red) registra la sesión del cliente y el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración de los equipos de la casa) recibió el primer aviso de la ONT. Es la prueba de que el cliente realmente navega y no solo que la configuración está escrita.
- **El BSS.** El pedido comercial cambió a «completado» y el producto, a «activo». Hasta que no pase esto, la facturación no conoce el servicio, y el cliente que navega sin que el BSS lo sepa es exactamente la fuga del capítulo 8.

Si alguna de las tres falla, el caso sigue abierto. Un reintento «exitoso» que no se valida es un cierre falso, y los cierres falsos son los que producen clientes sin servicio con la orden marcada como terminada.

Después viene la **primera factura** (*first bill*). Fibra Ejemplo factura por ciclos con fecha de corte los días 1, 8, 15 y 22. Un cliente cuyo ciclo corta el 15 y cuyo servicio se activa el 10 recibe ese día su primera factura, con el cargo proporcional de los días de uso. El agente comprueba que el producto activo esté asignado a una cuenta de facturación y que el ciclo lo incluya. Si el servicio se activó pero faltan datos para facturar (una cuenta mal creada, una promoción sin fecha de fin), el agente abre el caso, pero **no corrige la cuenta**: ese cruce y su aprobación son del agente de aseguramiento de ingresos y de Finanzas (capítulo 8).

La medición de este agente nace de esta validación y se mide en días: **días de adelanto** entre cuando el pedido se activó y cuando se habría activado sin el agente. Si en la casa 238 el reintento salió a las 10:38 del jueves y el servicio quedó activo a las 10:41, y sin el agente el pedido habría esperado unos 12 días hasta que alguien lo viera, el adelanto es de 12 días: 12 × US$45 ÷ 30 = US$18 de ingreso y US$8,10 de contribución al 45 %. Es poco por pedido y mucho por mes: por eso se mide en 200 pedidos y no en uno. US$45 es el precio de Hogar 500, con impuesto incluido; el ARPU de US$42 es el promedio de todos los planes. Sin impuesto, el ingreso neto es algo menor. Ese número es una estimación hasta que un grupo de control lo respalde (capítulo 13), y no se suma sin más al efecto de otros agentes: la primera factura adelantada es una de las dobles contabilizaciones del capítulo 2.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía un tablero de pedidos «en curso» con cientos de filas. Nadie sabía cuáles esperaban al cliente y cuáles estaban atascados de verdad. Al empezar a correlacionar el estado del CRM, el OSS y la gestión de campo, apareció un grupo que nadie había visto: pedidos con visita completada y orden «en ejecución» desde hacía días, que no tenían ticket ni dueño porque ningún sistema los marcaba como error. Los clientes de ese grupo habían llamado, en promedio, dos veces antes de recibir el servicio. Lo primero que automatizaron no fue ninguna acción: fue una regla que levantaba la mano cuando dos sistemas discrepaban más de un plazo. Las personas de operaciones resolvían esos casos en minutos, ahora que los veían.

## Por qué este agente llega después

En el portafolio, la recuperación de activaciones se construye en los meses 4 a 12, después de la retención y la venta (capítulo 17). No es por falta de valor: es porque **necesita lo que los dos primeros agentes todavía no exigen**.

- **Estados documentados.** Cada sistema debe tener la lista de sus estados con su significado exacto. ¿Qué es «en ejecución» en el OSS? ¿Cuánto es «mucho tiempo» en cada paso? Sin ese diccionario, el agente no distingue un pedido lento de uno atascado, y alerta por todo o por nada. Las especificaciones abiertas de **TM Forum** (la asociación de la industria que publica las **API** abiertas, *Application Programming Interface*, interfaces con que un sistema le pide algo a otro) ayudan como vocabulario común: la TMF622 (pedido de producto) y la TMF641 (orden de servicio) comparten estados como `inProgress`, `failed`, `held` y `completed`, y la segunda trae campos para el error y para el aviso «en riesgo». El capítulo 10 trata esas APIs como referencia, no como promesa.
- **Dueños claros.** Cada tipo de causa necesita una persona o un equipo a quien escalar, con un plazo. Escalar a «operaciones» en general es escalar a nadie.
- **Eventos y escrituras confiables.** Si el OSS no publica un evento cuando una orden cambia de paso, el agente tendría que consultar todos los pedidos cada pocos minutos. Y reintentar exige escribir con idempotencia en el gestor de OLT, el OSS y el BSS: muchas veces hay que construir esas puertas antes del agente.

Por eso el camino típico es en etapas. Primero, el agente solo **lee y avisa**: arma el tablero, correlaciona y propone, y las personas ejecutan. Después, cuando sus propuestas coinciden con lo que haría un experto durante un período largo, se le autoriza a reintentar uno o dos pasos seguros de la lista de permitidos. Qué niveles de autonomía existen y qué evidencia exige cada uno es tema del capítulo 14. Para Lucía, el primer beneficio llega antes de cualquier automatización: cuando el cliente de la casa 238 llama, su pantalla ya dice «pedido atascado en el alta de la OLT; reintento enviado a las 10:38».

### Práctica (en el navegador): Mira los estados de un pedido en las APIs abiertas de TM Forum

Vas a abrir las definiciones públicas del pedido de producto (TMF622) y de la orden de servicio (TMF641) y a comparar sus estados con los de un pedido real. Solo se lee: son archivos de texto en GitHub, sin registro. Si la búsqueda con Ctrl+F no encuentra nada en la página de GitHub (a veces el visor carga el archivo por partes), abre el mismo archivo «en bruto» con el segundo enlace de cada paso.

1. Abre [la definición TMF622 v4.0.0](https://github.com/tmforum-apis/TMF622_ProductOrder/blob/master/TMF622-ProductOrder-v4.0.0.swagger.json) o [el archivo en bruto](https://raw.githubusercontent.com/tmforum-apis/TMF622_ProductOrder/master/TMF622-ProductOrder-v4.0.0.swagger.json) y busca (Ctrl+F o Cmd+F) `ProductOrderStateType`. Anota los estados.
2. Abre [la definición TMF641 v4.2.0](https://github.com/tmforum-apis/TMF641_ServiceOrder/blob/master/TMF641-ServiceOrdering-v4.2.0.swagger.json) o [el archivo en bruto](https://raw.githubusercontent.com/tmforum-apis/TMF641_ServiceOrder/master/TMF641-ServiceOrdering-v4.2.0.swagger.json) y busca `ServiceOrderStateType`, y después `jeopardyAlert` y `errorMessage`.
3. Compara las dos listas de estados y ubica dónde dirías que está la casa 238 a las 10:32.

**Qué observar:** los dos pedidos comparten estados (`inProgress`, `held`, `failed`, `partial`, `completed`), y la orden de servicio trae campos para decir qué salió mal y si va en riesgo de incumplir la fecha. La casa 238 está `inProgress` en las dos, sin ningún `failed`: por eso ningún sistema levanta la mano. Un estado no describe cuánto lleva ahí; ese «cuánto» lo agrega el agente con el SLA de cada etapa.

> **En la práctica.** Antes de pedirle a un agente que recupere activaciones, haz tres listas con tu equipo. Una, los estados de cada sistema con una frase que diga qué significan y cuánto pueden durar. Dos, las diez causas de atasco más frecuentes del último trimestre, con su dueño. Tres, los pasos que hoy un técnico del **NOC** (*Network Operations Center*, centro de operaciones de la red) repite a mano con total seguridad. Esa tercera lista es el primer candidato a pasar a la lista de permitidos. Si no consigues llenarlas, el trabajo previo es documentar, no comprar un agente.

### Pruébate

- **¿Por qué un pedido «en curso» durante mucho tiempo no siempre está atascado?**
  Respuesta: Porque puede estar esperando a una persona (la validación de identidad, el cliente ausente). El agente primero confirma, con la correlación entre sistemas, que nadie lo está esperando antes de actuar.
- **¿Qué es un reintento seguro?**
  Respuesta: Un paso que se puede repetir sin cambiar el resultado (idempotente), que lleva su clave de idempotencia, que está en la lista de permitidos, que tiene un límite de intentos y que se valida contra el sistema de registro.
- **El alta de la casa 238 mostró un timeout, pero la OLT sí aplicó el cambio. ¿Qué pasa sin clave de idempotencia al reintentar?**
  Respuesta: El segundo intento choca con una ONT que ya existe o la duplica. El reintento causa un problema nuevo en lugar de resolver el viejo.
- **¿Cuándo se abre el cortacircuitos y para qué sirve?**
  Respuesta: Cuando las fallas seguidas llegan al límite (tres en el ejemplo). Detiene todos los reintentos hacia ese sistema durante un tiempo, para no sumar carga a un gestor que ya está en problemas, y luego permite una sola prueba.
- **La serie de la orden no coincide con la de la ONT instalada. ¿Reintentar o bloquear?**
  Respuesta: Bloquear y escalar a quien corrige el inventario. Reintentar no arregla un dato equivocado y puede activar el servicio de otra cuenta.
- **¿Qué tres cosas valida el agente antes de cerrar un caso?**
  Respuesta: Que la ONT esté en línea con su sesión, que el BSS marque el pedido como completado y el producto como activo, y que la primera factura esté asignada a un ciclo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *jitter* que se suma a la espera entre reintentos?
   Pista: busca «exponential backoff and jitter».
2. ¿Qué es una cola de mensajes muertos (*dead-letter queue*) y para qué sirve cuando un evento no se puede procesar?
   Pista: busca «dead-letter queue».
3. ¿Qué es una saga y cómo se compensa un paso que ya se ejecutó cuando falla uno posterior?
   Pista: busca «saga pattern compensating transaction».
4. ¿En qué se diferencia un SLA de un SLO y de un SLI?
   Pista: busca «SLI SLO SLA diferencia».

### Para saber más

- [Cortacircuitos (Circuit Breaker), de Martin Fowler (inglés)](https://martinfowler.com/bliki/CircuitBreaker.html) · lectura
- [Timeouts, reintentos y espera con jitter, Amazon Builders' Library (inglés)](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · lectura
- [TMF622, API de pedidos de producto (TM Forum, inglés)](https://github.com/tmforum-apis/TMF622_ProductOrder) · norma
- [TMF641, API de órdenes de servicio (TM Forum, inglés)](https://github.com/tmforum-apis/TMF641_ServiceOrder) · norma
- [OSS, capítulo 6: la orden de servicio y el fallout](https://aaramirez.github.io/oss/06-orden-de-servicio.html) · lectura
- [Gestores de OLT, capítulo 10: tareas idempotentes](https://aaramirez.github.io/gestores-de-olt/10-tareas-idempotentes.html) · lectura
