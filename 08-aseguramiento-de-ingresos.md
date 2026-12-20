---
titulo: "El aseguramiento de ingresos con agentes: cobrar lo legítimo, nada más"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 08 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El aseguramiento de ingresos con agentes: cobrar lo legítimo, nada más

*Un operador puede perder dinero sin que nadie lo note: un servicio que se presta y no se factura, o una factura por un servicio que ya no existe. Este capítulo sigue a un agente que concilia contrato, red, inventario, promociones y factura, clasifica cada diferencia y propone correcciones que aprueba Finanzas, incluidas las que le devuelven dinero al cliente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html.

Diego Fuentes, de la casa 221 de Las Acacias, tiene un plan Hogar 500. Su **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo que recibe la fibra en la casa) está en línea en la posición 30 del puerto `0/5/3`, su contrato figura activo en el **BSS** (*Business Support Systems*, sistemas de soporte del negocio: catálogo, pedidos y facturación) y navega todos los días. Lo único que no existe es una factura: su cuenta de facturación, `CF-48221`, se creó mal y el ciclo la salta. Lleva dos ciclos de servicio gratis, US$45 por mes que Fibra Ejemplo no cobra. Diego no se queja: ¿quién lo haría?

En la manzana de al lado, en la 203, vive Nora Vidal. Ella sí se quejaría, porque tiene motivos. Se dio de baja en octubre. La baja se cerró en el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y en la red, pero la facturación nunca se enteró y le siguió mandando facturas de Hogar 500, US$45 cada una. Nora ya pagó dos que no debía.

Los dos casos son el mismo problema visto desde lados opuestos: **lo que dicen los sistemas no coincide con lo que realmente pasa**, y alguien pierde, el operador o el cliente. Este capítulo trata del agente que los busca: **`agente-ingresos`**, el **aseguramiento de ingresos** (*Revenue Assurance*). Es el quinto agente del portafolio (capítulo 1), y se construye al final porque descansa en todo lo que el resto exige: datos limpios, estados documentados y una puerta de herramientas con permisos finos.

## Qué cambia cuando un agente se suma al aseguramiento de ingresos

El **aseguramiento de ingresos** (*revenue assurance*) existe desde antes de la IA. Es la disciplina que comprueba que cada servicio entregado se cobre bien, y que lo cobrado corresponda a un servicio entregado. Los controles clásicos, las tres listas (la red, el BSS y la facturación), los siete cruces posibles y la diferencia entre fuga y fraude están en el curso [«BSS»](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html), y aquí no se repiten. Si no los conoces, léelos primero: este capítulo supone que sabes qué es una **fuga de ingresos** (*revenue leakage*) y qué significa cruzar dos sistemas.

Entonces, ¿qué agrega un agente a un equipo que ya concilia? Cuatro cosas.

- **Lee lo que los cruces no pueden leer.** Un cruce compara números y códigos. No entiende que la nota de un ticket dice «el vendedor prometió tres meses gratis», ni que el texto de una promoción de la web dice «válida hasta el 31». El modelo de lenguaje lee esas notas, esos textos de contrato y los motivos de los ajustes manuales, y los convierte en una causa de una lista fija.
- **Clasifica y ordena.** Una conciliación de cien mil cuentas produce cientos de diferencias. Sin ayuda, un analista pierde la semana separando las que importan de las que no. El agente las clasifica por causa, monto y confianza, y las ordena.
- **Explica.** Cada hallazgo llega como un caso con una historia: qué dicen los sistemas, qué evidencia hay, cuánto dinero está en juego y a quién le toca corregirlo. Un número solo no se corrige; un caso con dueño y plazo, sí.
- **Hace seguimiento.** Después de la corrección, comprueba que la diferencia desapareció en la factura siguiente y que el cliente no reclamó. Ese cierre es el que casi nunca se hace a mano.

Lo que **no** cambia es quién hace los cálculos. La regla de oro del curso (capítulo 1) vale aquí con más fuerza que en ningún otro agente: **la IA interpreta, recomienda y coordina; las reglas y los sistemas de registro validan y ejecutan**. El cruce de las tres listas es una consulta determinista, repetible y auditable. Los importes salen de la facturación, nunca de la memoria del modelo. Un modelo de lenguaje que «calcula» una deuda y la afirma con seguridad es el peor error posible en este agente: un cargo inventado, enviado a un cliente.

> **Imagínalo así.** Piensa en el contador de una tienda que, al cerrar la caja, cuadra lo vendido contra lo cobrado. Un ayudante nuevo le trae la pila de diferencias ya ordenada: «estas tres son errores de digitación, esta es un descuento que el dueño autorizó de palabra, esta es una venta sin cobrar». El contador sigue siendo el único que decide qué se cobra y qué se perdona. Si el ayudante, además, pudiera editar el libro de caja, ya no habría quien vigilara al que vigila.

## Las señales: dónde busca el agente

El plan del agente parte de cinco **señales** (*signals*), patrones de diferencia que casi siempre significan dinero:

| Señal | Qué se ve | Quién pierde |
|---|---|---|
| **Servicio activo sin cargo** | La red da servicio y el contrato está activo, pero la factura no trae el cargo | El operador |
| **Tarifa equivocada** | El plan que da la red (`PLAN-500`) no es el plan que cobra la facturación (Hogar 200) | El operador, o el cliente si es al revés |
| **Promoción vencida** | Un descuento de tres meses que sigue aplicado en el mes seis | El operador |
| **Equipos sin conciliar** | La ONT de una baja que nunca volvió y no se cobró el equipo, o una ONT en línea sin pareja en el inventario | El operador |
| **Facturación suspendida por error** | La cuenta quedó marcada «suspendida» o «en revisión» y el ciclo no la factura aunque el servicio siga | El operador |

A estas cinco se suma una sexta que el agente trata con cuidado especial: **facturado sin servicio**. Es el caso de Nora, y por eso el capítulo lo pone al lado del de Diego. Los controles de un operador tradicional suelen mirar solo hacia el lado que le hace perder dinero al operador. Un agente que solo busca fugas a favor del cliente y nunca devoluciones es un agente sesgado, y el regulador y los clientes lo notan.

Una promoción vencida muestra por qué el texto importa. Imagina que la promoción web de diciembre da el 25 % de descuento por tres meses y, al cargarla en el catálogo, se olvida la fecha de fin. Una clienta de Hogar 500 + Voz paga US$39 en lugar de US$52 durante meses y el operador pierde US$13 cada uno. Para el cruce, la factura es «correcta»: coincide con el catálogo. Solo alguien que lea el texto de la promoción y lo compare con su vigencia se da cuenta. Esa lectura es el trabajo del modelo de lenguaje; la comparación de fechas y el cálculo del monto son de las reglas.

## El proceso: del corte a la clasificación por causa, monto y confianza

El agente sigue nueve pasos, de los que los cuatro primeros son casi todo el trabajo técnico. (La figura que sigue numera mensajes, ① a ⑩, y no coincide uno a uno con estos pasos.)

1. **Corte conciliable** (*reconciliation cut*). Para que dos listas se puedan comparar, tienen que ser una foto del mismo instante. Cada noche, a una hora fija, se toma una copia de la red, del inventario de productos del BSS y de los cargos del ciclo. Sin un corte común, una alta que ocurrió a las 2:05 aparece en la red pero no en la factura, y la diferencia es solo un desfase de tiempo, no un hallazgo.
2. **Comparación.** Una consulta determinista cruza las listas con sus llaves (la serie de la ONT, el servicio, la cuenta) y las **normaliza** (*normalize*): mayúsculas, espacios, ceros a la izquierda. Si una fila no cruza, intenta una segunda llave antes de dar la alarma. En la casa 231, la ONT instalada es la `EJMP0002E531` y la orden se cargó con la `EJMP0002E351`: sin segunda llave (el puerto), el cruce produce dos alarmas falsas y ningún dólar se perdió.
3. **Anomalías** (*anomalies*). Las diferencias que quedan son la materia prima. Aquí actúa también un modelo estadístico (capítulo 12) que marca valores raros: una cuenta cuyo cargo bajó sin motivo, un plan que cambió sin orden.
4. **Clasificación.** Para cada diferencia, el agente asigna tres cosas: una **causa** de un catálogo fijo (cuenta mal creada, promoción sin fecha de fin, baja que no llegó a facturación, suspensión errónea, dato de inventario, alta de prueba), un **monto** (mensual y acumulado, que sale de la facturación) y una **confianza** (*confidence*), qué tan seguro está de que es un hallazgo real y no un falso positivo.
5. **Verificar la evidencia y el derecho a cobrar** (siguiente sección).
6. **Someter a aprobación.** El agente abre un caso y propone el ajuste a quien tiene la autoridad.
7. **Ejecutar el ajuste autorizado.** Lo hace la facturación, no el agente.
8. **Comprobar en la factura siguiente** que el cambio aparece y es correcto.
9. **Documentar la recuperación real**: cuánto se cobró de verdad, sin contar lo que solo se detectó.

*Diagrama: **Una conciliación de punta a punta, mensaje por mensaje.** Cinco participantes: el almacén de datos, el motor de conciliación, el agente de ingresos, Finanzas y la facturación; el tiempo corre hacia abajo. En el corte y el cruce (① y ②), el almacén toma la foto de las tres listas y el motor las cruza con reglas fijas y devuelve las diferencias. En la clasificación (③ a ⑤), el agente lee el contexto de cada diferencia, la clasifica por causa, monto y confianza, y verifica el derecho a cobrar. En la aprobación (⑥ y ⑦), abre el caso y Finanzas decide. En la ejecución (⑧), Finanzas manda la orden de ajuste aprobada a la facturación, que es quien la aplica. En la confirmación (⑨ y ⑩), el agente lee la factura siguiente y comprueba que el cargo quedó aplicado. A la derecha, qué ocurre en cada fase. Los diez mensajes recorren los pasos 1 a 8 de la lista (uno o dos mensajes por paso); el paso 9, documentar la recuperación real, no es un mensaje.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html#08-diagrama-2))

La confianza no es un adorno: es lo que permite decidir cuánto esfuerzo humano merece cada hallazgo. Un hallazgo del 95 % con US$45 al mes se revisa rápido. Uno del 55 % con US$2.000 se revisa con cuidado antes de decirle algo a nadie. Cómo se calibra esa confianza, para que 90 % signifique realmente que nueve de cada diez son ciertos, es tema del capítulo 12.

> **Laboratorio interactivo: Conciliador**
>
> Diez casas de Las Acacias, con lo que dicen de cada una el contrato, la red y la factura. Corre la conciliación y mira qué diferencias aparecen. Después enciende y apaga la normalización de llaves y la exclusión de excepciones conocidas, y mira cuáles de los hallazgos eran falsos. Abre cada hallazgo verdadero y mira la evidencia y la decisión que se propone.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html#08-lab-1

### Práctica (en la terminal): Cruzar tres listas con una clave normalizada

Vas a correr, con cinco servicios inventados de Las Acacias, el cruce que el agente usa antes de clasificar: la lista de la red, la de contratos activos y la de cargos. Verás qué hallazgos salen con una sola llave y cuáles con la llave normalizada y una segunda. Solo hace falta Python 3 (sin instalar nada más) y no toca ninguna red.

Guarda este programa como `conciliar.py`:

```
import sys

# Lo que ve la red esa noche: serie de la ONT -> puerto
red = {
    "EJMP0001A2B3": "0/5/3/1",    # Elena
    "EJMP0002D221": "0/5/3/30",   # Diego Fuentes
    "EJMP0002E531": "0/5/3/6",    # casa 231 (la serie real instalada)
    "EJMP0002D103": "0/5/1/12",   # casa 103 (alta de prueba)
}
# Productos activos del BSS: servicio -> (serie cargada, puerto, plan, precio)
contratos = {
    "SRV-48211-01": ("EJMP0001A2B3", "0/5/3/1", "Hogar 500", 45),
    "SRV-48221-01": ("EJMP0002D221", "0/5/3/30", "Hogar 500", 45),
    "SRV-48231-01": ("EJMP0002E351", "0/5/3/6", "Hogar 200", 30),   # serie mal cargada
}
# Cargos del último ciclo: servicio -> (plan, monto)
facturas = {
    "SRV-48211-01": ("Hogar 500", 45),
    "SRV-48203-01": ("Hogar 500", 45),   # Nora Vidal: baja cerrada
    "SRV-48231-01": ("Hogar 200", 30),
}

def norm(serie):
    return serie.strip().upper()

modo = sys.argv[1] if len(sys.argv) > 1 else "completo"
hallazgos = []
vistas = set()
for srv, (serie, puerto, plan, precio) in contratos.items():
    clave = norm(serie) if modo == "completo" else serie
    if clave in red:
        vistas.add(clave)
    elif modo == "completo" and puerto in red.values():
        hallazgos.append(f"{srv}: la serie no coincide pero el puerto si; revisar el inventario (sin impacto en dinero)")
        vistas.update(s for s, p in red.items() if p == puerto)
    else:
        hallazgos.append(f"{srv}: contrato sin ONT en la red")
    if srv not in facturas:
        hallazgos.append(f"{srv}: servicio activo SIN CARGO ({plan}, US${precio} al mes)")
for serie in red:
    if serie not in vistas:
        hallazgos.append(f"{serie}: ONT en la red sin contrato")
for srv, (plan, monto) in facturas.items():
    if srv not in contratos:
        hallazgos.append(f"{srv}: FACTURADO sin contrato activo ({plan}, US${monto}): posible devolucion")
print("modo:", modo)
for h in hallazgos:
    print("-", h)
print(len(hallazgos), "hallazgos")
```

```
# Windows
python conciliar.py simple
python conciliar.py completo

# macOS y Linux
python3 conciliar.py simple
python3 conciliar.py completo
```

1. Corre primero `simple` (una sola llave, la serie exacta) y cuenta los hallazgos.
2. Corre `completo` (llave normalizada y, si falla, el puerto) y compara.
3. Cambia en `contratos` la serie de Diego por `"ejmp0002d221"` (en minúsculas) y corre los dos modos otra vez.

**Qué observar:** con una sola llave salen cinco hallazgos, y dos de ellos son falsos: la casa 231 aparece como «contrato sin ONT» y «ONT sin contrato» por dos dígitos intercambiados. Con la segunda llave quedan cuatro, y el de la casa 231 es un dato de inventario, no dinero. Quedan dos hallazgos de dinero, el de Diego (navega sin cargo, US$45 al mes) y el de Nora (recibe una factura sin contrato, posible devolución), y dos de proceso: la casa 231, un dato de inventario, y la casa 103, una ONT sin contrato (`0/5/1/12`) que puede ser un alta de prueba que nadie retiró. En el paso 3, solo el modo `completo` reconoce la serie en minúsculas. Observa también lo que el programa **no** dice: cuánto se le debe cobrar a Diego, o si se le puede cobrar. Eso es la siguiente sección.

## Verificar el derecho a cobrar: no toda diferencia es una deuda válida

Aquí está la frontera que más importa en este agente. Que dos listas no coincidan **no prueba que alguien le deba dinero a alguien**. Una diferencia es una pregunta; la deuda es una conclusión que necesita evidencia. El agente verifica, antes de proponer nada, cinco cosas:

| Pregunta | Dónde se comprueba | Si la respuesta es «no» |
|---|---|---|
| ¿Había un contrato vigente en el período? | Contrato y fechas del BSS | No hay base para cobrar |
| ¿El servicio se prestó de verdad? | Registros de uso del **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que autentica al cliente y registra sus sesiones), estado de la ONT | No se cobra lo que no se entregó |
| ¿El precio es el del catálogo y la promoción pactada? | Catálogo y términos de la oferta | El monto es otro, o hay un compromiso de venta |
| ¿Se puede cobrar hacia atrás? | Contrato, normas de consumo y plazos locales | Solo se cobra hacia adelante |
| ¿Nadie prometió otra cosa? | Notas del caso y de la venta | Hay una excepción documentada |

Mira el caso de Diego. El servicio se prestó (hay sesiones en el RADIUS) y hay contrato, así que el derecho a cobrar hacia adelante es claro: desde el ciclo próximo, Hogar 500 a US$45. Pero los dos ciclos pasados son otra cosa. Cobrarle hacia atrás un error del operador depende del contrato, de las normas locales del consumidor y de una decisión comercial: muchos operadores lo perdonan, otros lo cobran con aviso. **El agente no decide eso.** Lo que sí hace es preparar el caso para quien decide, con las dos opciones y sus montos: US$45 al mes hacia adelante y US$90 acumulados que Finanzas y el área legal deben resolver.

Otras diferencias ni siquiera son dinero. La casa 103 es una ONT en la red sin contrato ni factura: es un alta de prueba que el técnico dejó funcionando. No hay deuda. El hallazgo es un proceso de campo mal cerrado y su corrección es operar (retirar la ONT o cortar el servicio), no facturar. Un agente que marca todas las diferencias como «dinero perdido» infla el indicador y desgasta la confianza del equipo.

Y hay diferencias donde el agente **no sabe** si cobrar o no. En esos casos la respuesta correcta es «pedir evidencia», no inventar una conclusión: el caso se abre con la pregunta concreta («falta la nota de la venta donde se pactó la promoción») y se asigna a quien puede contestarla.

## Los dos sentidos del error: Diego navega sin factura, Nora sigue facturada

El error de un sistema no tiene un lado favorito. Mira los dos casos del comienzo, uno al lado del otro.

*Diagrama: **Los dos sentidos del error.** Dos paneles. A la izquierda, Diego Fuentes, casa 221: la red tiene servicio (sí), el BSS tiene el contrato activo (sí) y la factura no tiene el cargo (no). Pierde el operador: US$45 al mes, dos ciclos. La acción propuesta es corregir la cuenta de facturación para cobrar hacia adelante y dejar que Finanzas decida sobre los ciclos pasados. A la derecha, Nora Vidal, casa 203: la red no tiene servicio (no), el contrato está terminado (no) y la factura sigue saliendo (sí). Pierde la clienta: US$45 por cada factura de más, dos hasta ahora. La acción propuesta es cerrar la cuenta desde la fecha de baja y devolver US$90 con una nota de crédito. Debajo de los dos, una regla: los dos casos se atienden, y lo devuelto nunca se resta de lo recuperado.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html#08-diagrama-1))

**Diego** es el error que le cuesta dinero al operador. La corrección es cobrar bien desde ahora: arreglar la cuenta de facturación para que el ciclo la incluya. Es una fuga que se repite cada mes hasta que alguien la cierra.

**Nora** es el error que le cuesta dinero a la clienta. Aquí la corrección va en el otro sentido: cerrar la cuenta de facturación con la fecha de la baja y devolver lo cobrado de más, con una **nota de crédito** (*credit note*, el documento que corrige una factura anterior sin borrarla). Cada mes devuelto es −US$45 de ingreso y −US$20,25 de contribución al 45 %, y dos meses son US$90. Y hay un matiz humano: la devolución debe hacerse **aunque Nora nunca reclame**. Un cobro indebido que se detecta y se calla es peor que uno que se corrige, y en muchos países es una infracción ante el regulador.

El agente trata los dos casos con la misma disciplina, pero no con la misma prioridad. Las **devoluciones van primero** en la cola de revisión. Son más urgentes por tres razones: cada día de espera puede traer otra factura indebida, la clienta puede enterarse y llamar, y el costo reputacional de un cobro indebido es mayor que el de un servicio gratis. Cuando Nora llame a Lucía, la pantalla de su copiloto ya debería decir: «cobro indebido detectado; devolución de US$90 propuesta, en revisión».

Y los dos casos tienen otra cosa en común: **ninguno se arregla desde el agente**. El agente descubre la diferencia y propone la corrección. La facturación, que es el dueño de esos registros, es la que la ejecuta.

## Separar detectar, aprobar y contabilizar; nada de cargos retroactivos automáticos

Este es el principio de control más viejo de las finanzas: **segregación de funciones** (*segregation of duties*). La persona o el sistema que detecta un error no es el que lo aprueba, y este no es el que lo registra en los libros. Si una sola mano hace las tres cosas, nadie puede comprobar que lo hizo bien (o que no se aprovechó).

*Diagrama: **Tres manos, tres permisos.** Tres columnas de izquierda a derecha. Detectar: el agente de ingresos lee los sistemas, cruza, clasifica y propone; no puede cambiar una factura. Aprobar: Finanzas, y el área legal cuando hace falta, revisa la evidencia y el derecho a cobrar, y aprueba, rechaza o pide más datos; el monto decide quién aprueba. Contabilizar: la facturación aplica el ajuste (un cargo hacia adelante o una nota de crédito) y contabilidad lo registra. Entre las columnas, flechas que van de izquierda a derecha con el nombre de lo que viaja: el caso con su evidencia, y la orden de ajuste aprobada. Una flecha roja tachada, del agente directo a la facturación, marca lo que está prohibido.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html#08-diagrama-3))

En términos de la puerta de herramientas (capítulo 10), el agente de ingresos tiene permisos de lectura sobre contratos, servicios activos, inventario, facturas y reglas de promociones. Puede **abrir un caso de conciliación** y **solicitar un ajuste**, pero «solicitar» es una escritura que no cambia ninguna factura: crea una petición con su evidencia en la bandeja de Finanzas. Ejecutar el ajuste está prohibido para el agente y exige la aprobación de una persona con autoridad (la matriz completa de permisos de los cinco agentes está en el capítulo 14). Después de la ejecución, el agente puede **verificar** (otra lectura) que la factura siguiente muestra el cambio.

La otra regla firme es: **nada de cargos retroactivos automáticos**. Un cargo hacia atrás afecta a un cliente que no tuvo oportunidad de saber que debía algo, depende de plazos y normas locales, y es la clase de error que termina en un reclamo, una queja ante el regulador y una mala nota en la prensa. Por eso, ningún nivel de confianza del modelo lo habilita: ni 99 %. Un cargo hacia adelante bien documentado puede ir por un camino de aprobación más corto que uno hacia atrás; pero la aprobación humana existe en los dos.

Hay una excepción aparente, que no lo es: la devolución a un cliente (como la de Nora) también pasa por aprobación. Es un camino más rápido, con umbrales más holgados por la baja de riesgo para el cliente, pero ninguna nota de crédito sale sin que alguien con autoridad la haya visto. Qué monto aprueba cada nivel lo fija Finanzas, no el agente.

### Práctica (en el navegador): Mira cómo guarda una factura una norma abierta de la industria

Vas a abrir la definición pública de la **API** (*Application Programming Interface*, interfaz con que un sistema le pide algo a otro) de gestión de facturas de **TM Forum** (la asociación de la industria que publica estas interfaces abiertas) y a buscar los campos que usaría el agente para verificar un ajuste. Solo se lee: es un archivo de texto en GitHub, sin registro. Si la búsqueda con Ctrl+F no encuentra nada en la página de GitHub (a veces el visor carga el archivo por partes), usa el archivo «en bruto».

1. Abre [la definición TMF678 v4.0.0](https://github.com/tmforum-apis/TMF678_CustomerBill/blob/master/TMF678-CustomerBill-v4.0.0.swagger.json) o [el archivo en bruto](https://raw.githubusercontent.com/tmforum-apis/TMF678_CustomerBill/master/TMF678-CustomerBill-v4.0.0.swagger.json).
2. Busca (Ctrl+F o Cmd+F) `"CustomerBill": {` y anota sus campos: fechas, importes, cuenta, período.
3. Busca `"AppliedCustomerBillingRate": {` y mira qué dice de cada cargo: producto, período cubierto, importe con y sin impuestos y si ya se facturó (`isBilled`).
4. Busca `"CustomerBill_Update": {` y mira qué campos permite cambiar.

**Qué observar:** una factura trae su cuenta, su período y sus importes, y cada cargo aplicado se relaciona con un producto y con el período que cubre: con eso el agente puede preguntar «¿el producto activo de Diego tiene un cargo en este período?». Fíjate en el paso 4: en esta definición, lo único que se puede cambiar de una factura es su estado. Una factura no se edita: se corrige con otro documento (una nota de crédito o un cargo nuevo). Por eso el agente propone ajustes, y por eso verificar significa leer la factura siguiente.

## Indicadores honestos: lo que sí se mide y lo que no

El aseguramiento de ingresos es, por naturaleza, fácil de inflar. Cada diferencia detectada parece «dinero encontrado». Un tablero que suma lo detectado le dice a la gerencia lo que quiere oír, y ese es el tablero que hay que evitar. Los indicadores honestos del agente son:

- **Ingreso recuperado y cobrado.** Lo que de verdad se ajustó, se facturó y entró en caja. No lo detectado, no lo aprobado: lo cobrado. Un hallazgo de US$45 al mes a favor del operador solo cuenta cuando la factura siguiente sale con ese cargo y el cliente la paga.
- **Falsos positivos.** De los hallazgos que llegaron a revisión, cuántos no eran reales. Un porcentaje alto desgasta al equipo de Finanzas, que acaba ignorando las alertas.
- **Ajustes revertidos.** Cuántos ajustes aplicados hubo que deshacer. Es la medida más directa de si el agente acierta: un ajuste revertido es un error que llegó hasta la factura.
- **Reclamos que se generan.** Cuántos clientes llaman por un ajuste que el agente propuso. Un agente que recupera US$100 y genera diez reclamos puede costar más de lo que cobra.
- **Costo de revisión.** Horas de personas por hallazgo aprobado.
- **Reincidencia.** Cuántas veces vuelve la misma causa. Si «promoción sin fecha de fin» aparece cada mes, el hallazgo no es la promoción: es el proceso del catálogo que las carga sin fecha (capítulo 2 explica por qué lo prevenido se cuenta aparte).
- **Devoluciones, en una línea aparte.** Lo devuelto a clientes **no se resta** de lo recuperado ni se esconde: se publica separado. Mezclarlos hace que un mes con muchas devoluciones parezca un mal mes del agente, cuando es un buen mes de control.

Y una advertencia de aritmética, la del capítulo 2: un hallazgo de US$45 al mes **no son** US$540 al año. El cliente puede irse, la causa puede corregirse el mes que viene o el cargo puede no ser cobrable hacia atrás. Lo prevenido se estima con supuestos explícitos y se anota aparte de lo cobrado.

*Diagrama: **De lo detectado a lo cobrado.** Cinco barras horizontales que se acortan de arriba hacia abajo, para un mes de ejemplo (cifras del curso, no de un operador real): detectado, US$2.400 al mes; verificado (sin falsos positivos ni diferencias que no son dinero), US$1.700; aprobado por Finanzas, US$1.300; aplicado en la factura, US$1.250; cobrado, US$1.050. A la derecha de cada tramo, por qué se pierde: falsos positivos y diferencias sin derecho a cobrar, aprobaciones que se rechazan, ajustes pendientes del ciclo y mora normal. Aparte, en otro color, una barra de US$420 devueltos a clientes, que no se resta de las anteriores.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html#08-diagrama-4))

Una de las decisiones que más influyen en esos indicadores es el **umbral de alerta**: qué confianza mínima debe tener un hallazgo para que llegue a un revisor. Un umbral bajo deja pasar casi todo: se capturan más verdaderos y llegan más falsos. Uno alto protege el tiempo de Finanzas, pero deja escapar hallazgos reales. Lo vas a mover tú.

> **Laboratorio interactivo: Umbral de confianza**
>
> Sesenta hallazgos de una conciliación de ejemplo, con su confianza y su monto. Mueve el umbral de alerta y la capacidad de revisión de Finanzas. Mira cuántos hallazgos verdaderos y falsos llegan a la revisión, cuántos dólares al mes quedan sin recuperar por quedar bajo el umbral y cuántas semanas tardaría la revisión.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/08-aseguramiento-de-ingresos.html#08-lab-2

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región armó su tablero de conciliación sumando «ingreso detectado». En el primer trimestre el número parecía excelente. Cuando por fin separaron lo detectado de lo cobrado, descubrieron que casi la mitad de los hallazgos grandes eran errores de llave: dos sistemas guardaban la misma ONT con la serie en formatos distintos, y la «fuga» era un dato mal escrito. El equipo dedicaba sus horas a revisar alarmas falsas, mientras que las fugas reales, pequeñas pero repetidas, esperaban en la cola. Cambiaron tres cosas: normalizaron las llaves antes de cruzar, ordenaron la cola por confianza y monto, y empezaron a medir ingreso cobrado y ajustes revertidos en lugar de ingreso detectado. El número del tablero bajó a la mitad, y el dinero que de verdad entraba, subió.

> **En la práctica.** Antes de pensar en un agente de ingresos, revisa tres cosas con tu equipo. Una: ¿las tres listas (red, contratos y facturas) comparten una llave confiable? Si hoy se cruzan por dirección escrita a mano, el agente solo va a multiplicar las alarmas falsas. Dos: ¿existe, por escrito, quién aprueba cada tipo de ajuste y hasta qué monto? Sin eso, el agente tiene a quién proponer solo en teoría. Tres: ¿hay una regla clara sobre cobros hacia atrás, aprobada por Finanzas y el área legal? Si no la hay, el primer caso como el de Diego va a ser una discusión de dos semanas. El agente acelera lo que ya funciona; no inventa lo que falta.

### Pruébate

- **¿Qué agrega un agente a un equipo de aseguramiento de ingresos que ya hace conciliaciones?**
  Respuesta: Lee texto libre (notas, términos de promociones), clasifica y ordena las diferencias por causa, monto y confianza, las explica en un caso con evidencia y hace el seguimiento hasta la factura siguiente. El cruce y los importes siguen siendo deterministas.
- **¿Por qué una diferencia entre dos listas no prueba que alguien deba dinero?**
  Respuesta: Porque puede ser un error de llave, un desfase de tiempo, una excepción documentada o una alta de prueba. Para cobrar hace falta un contrato vigente, un servicio prestado, el precio correcto y la posibilidad legal de cobrar.
- **Diego navega sin factura y Nora sigue facturada tras la baja. ¿Cuál se atiende primero y por qué?**
  Respuesta: La de Nora: cada día puede traer otra factura indebida, puede reclamar y el costo reputacional y regulatorio de un cobro de más es mayor. Las devoluciones van primero en la cola.
- **¿Quién aprueba, quién ejecuta y qué hace el agente con un ajuste?**
  Respuesta: El agente detecta, clasifica y propone; Finanzas (y legal si hace falta) aprueba; la facturación ejecuta; contabilidad registra. El agente después verifica en la factura siguiente.
- **¿Por qué no se permiten cargos retroactivos automáticos, ni con alta confianza?**
  Respuesta: Afectan a un cliente que no tuvo cómo saber que debía algo, dependen de plazos y normas locales y producen reclamos. La confianza de un modelo no sustituye a la aprobación humana.
- **¿Por qué las devoluciones no se restan del ingreso recuperado?**
  Respuesta: Porque son dos resultados distintos: uno mide el dinero que entra y el otro, el control que corrige cobros indebidos. Mezclarlos hace que un mes con muchas devoluciones parezca un mal mes del agente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una nota de crédito y anular (reversar) una factura, y por qué una factura emitida casi nunca se borra?
   Pista: busca «credit note vs invoice cancellation».
2. ¿Cómo se calibra la confianza de un modelo, para que «90 %» signifique que nueve de cada diez son ciertos?
   Pista: busca «calibración de probabilidades curva de calibración».
3. ¿Qué es la precisión y la exhaustividad (*precision* y *recall*) de un clasificador y por qué suben y bajan en sentidos opuestos?
   Pista: busca «precision recall tradeoff».
4. ¿Qué plazo tiene en tu país un operador para cobrar un consumo que no facturó, y qué plazo tiene un cliente para reclamar un cobro de más?
   Pista: busca el sitio del regulador de telecomunicaciones o de protección al consumidor de tu país.

### Para saber más

- [TMF678, API de gestión de facturas (TM Forum, inglés)](https://github.com/tmforum-apis/TMF678_CustomerBill) · norma
- [BSS, capítulo 11: aseguramiento de ingresos y controles clásicos](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html) · lectura
- [BSS, capítulo 7: facturación](https://aaramirez.github.io/bss/07-facturacion.html) · lectura
- [BSS, capítulo 9: pagos y conciliación](https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html) · lectura
- [OWASP: Top 10 para aplicaciones con modelos de lenguaje (inglés)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · referencia
