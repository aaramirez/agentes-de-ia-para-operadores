---
titulo: "El árbol de resultados del operador: del agente a la contribución"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 02 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El árbol de resultados del operador: del agente a la contribución

*Antes de encender un agente hay que saber en qué rama del dinero va a pegar y con qué fórmula se va a contar. Este capítulo arma el árbol de contribución de Fibra Ejemplo, fija las fórmulas que no se discuten, calcula cuánto vale una décima de punto de churn y muestra las dos trampas que más inflan un resultado: multiplicar por doce y contar dos veces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html.

Victoria Solís, la analista de datos comerciales de Fibra Ejemplo, tiene una semana para entregarle a Ciro Bermúdez algo que parece sencillo: «¿cuánto va a rendir el agente de retención?». Abre una hoja de cálculo y escribe en una celda lo que cualquiera escribiría: bajas evitadas por mes, por doce meses, por el ingreso de cada cliente. Sale una cifra enorme. Se la muestra a la gerencia de finanzas y la respuesta es una pregunta: «¿Esos clientes se quedan doce meses cada uno? ¿Y el que además subió de plan, lo cuenta retención o lo cuenta la oferta?».

Esa pregunta duele porque tiene razón. La cifra de Victoria no estaba mal calculada; estaba mal planteada. Este capítulo es el planteamiento: un árbol donde cada agente tiene su rama, fórmulas que significan lo mismo para todos, un método para calcular por cohortes y una regla para que un beneficio no se cuente dos veces. En el capítulo 1 viste los agentes. Aquí aprendes a ponerles números.

## La contribución económica y sus cuatro ramas

Un operador no crece en ingresos: crece en lo que le queda. Por eso el árbol de este programa no termina en «ventas» sino en la **contribución** (*contribution margin*, margen de contribución): lo que queda de cada dólar de ingreso después de restar los costos que dependen del servicio, como el ancho de banda, la facturación o la atención. En el escenario de Fibra Ejemplo es el **45 %**. La palabra clave es **recurrente**: el cliente de fibra paga cada mes, de modo que lo que se gana o se pierde hoy se repite mañana.

Un **árbol de resultados** (*outcome tree*) parte de un número y lo abre en las palancas que lo mueven, hasta llegar a algo que un equipo pueda cambiar. Este es el de Fibra Ejemplo.

*Diagrama: **El árbol de contribución económica de Fibra Ejemplo.** A la izquierda, la raíz: crecimiento de la contribución económica recurrente. De ella salen cuatro ramas: más margen recurrente, menos ingresos no realizados, ingresos recuperados y menor costo por resultado. A la derecha, las hojas: las palancas concretas que mueve cada rama, y debajo de cada una, en un óvalo, el agente que la toca. Las tres primeras ramas suman; la cuarta resta, porque cada resultado tiene un costo. Un agente puede tocar más de una hoja, y esas intersecciones son el origen de la doble contabilización (sección 6).* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-diagrama-1))

- **Más margen recurrente.** Tiene tres hojas: las **altas netas** (clientes nuevos instalados y facturando, menos los que se van), la **menor pérdida de base** (clientes que se quedan gracias a una acción atribuible) y el **mayor margen por cliente** (mejoras de plan y servicios complementarios). Aquí viven retención, ventas y siguiente mejor oferta.
- **Menos ingresos no realizados.** Es lo que se vendió y no llegó a facturar: pedidos abandonados o bloqueados y días de más entre la venta y la primera factura. Vive aquí la recuperación de activaciones.
- **Ingresos recuperados.** Cobrar lo que el contrato permite y se estaba dejando de cobrar: menos diferencias entre servicio, contrato y factura. Vive aquí el aseguramiento de ingresos.
- **Menor costo por resultado.** Es la rama que resta: el costo de captar o retener a un cliente, los descuentos e incentivos, y el costo de ejecutar y supervisar a los propios agentes (modelos, mensajería, revisión humana).

> **Imagínalo así.** Piensa en el árbol como el presupuesto de una casa. Hay una cifra arriba (lo que queda a fin de mes) y debajo, las cosas que la mueven: lo que entra (sueldo, un trabajo extra), lo que se evita perder (una factura que se pagó dos veces) y lo que cuesta ganarlo (el transporte, la guardería). Si alguien dice «voy a mejorar el presupuesto», lo primero es preguntar *en qué rama*. Un árbol sin agentes es un cuadro; con agentes, cada rama tiene un responsable.

| Rama | Hoja que mueve | Agente |
|---|---|---|
| Más margen recurrente | Menor pérdida de base | `agente-retencion` |
| Más margen recurrente | Altas netas | `agente-ventas` |
| Más margen recurrente | Mayor margen por cliente | `agente-oferta` |
| Menos ingresos no realizados | Menos pedidos bloqueados; menos días a la primera factura | `agente-activaciones` |
| Ingresos recuperados | Menos diferencias servicio-contrato-factura | `agente-ingresos` |
| Menor costo por resultado | Descuentos, captación y costo de operar | Los cinco, y la plataforma |

Un árbol que solo se mira no enseña mucho; uno que se mueve, sí. En el laboratorio cambias el **churn** (*customer churn*, la tasa de bajas del mes), la conversión, el **fallout** (*fallout*, los pedidos vendidos que se caen antes de activarse), las mejoras aceptadas y los cobros recuperados, y ves cómo el cambio sube por el árbol hasta la contribución.

> **Laboratorio interactivo: Árbol vivo**
>
> Mueve cada palanca de Fibra Ejemplo (churn, conversión, fallout, mejoras aceptadas, cobros recuperados y descuento de retención) y mira cómo se propaga el cambio por las cuatro ramas hasta la contribución de una cohorte mensual a seis meses. Fíjate en la rama de costo: el programa tiene un costo fijo mensual que las ramas deben superar.
>
> Cuenta de una cohorte mensual de Fibra Ejemplo a seis meses: 100.000 clientes, ARPU de US$42, margen del 45 %, 2.000 pedidos aceptados al mes con un 10 % de fallout hoy y el descuento de retención de US$54 por cliente (20 % de US$45 durante seis meses). El costo del programa, US$25.000 al mes, es el supuesto de operación escalada del curso. Los clientes que aceptan una mejora y el cobro recuperado son valores de juego. El árbol del laboratorio agrupa en siete hojas las nueve de la figura del capítulo.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-lab-1

Si quieres llevar este árbol hasta el EBITDA (*Earnings Before Interest, Taxes, Depreciation and Amortization*, resultado antes de intereses, impuestos, depreciación y amortización) y repartir el churn entre varias causas, el curso [Árboles de valor](https://aaramirez.github.io/arboles-de-valor/) lo desarrolla. Aquí el árbol llega hasta la contribución, que es donde se juzga a un agente.

## Las fórmulas que no se discuten

Un programa donde cada área calcula a su manera no se puede auditar. Por eso se fijan, antes del piloto, un puñado de fórmulas. Las que siguen son las del programa, y valen en los cinco agentes.

**MRR** (*Monthly Recurring Revenue*, ingreso recurrente mensual) es la suma de los cargos recurrentes válidos de los servicios activos. Dos palabras importan: *válidos* (un cargo con una promoción vencida mal aplicada no cuenta como lo que dice) y *activos* (un servicio dado de baja en la red ya no es MRR aunque la factura siga saliendo; es justo el caso de Nora Vidal, capítulo 8). El de Fibra Ejemplo, en el escenario del curso: **US$4,2 millones**.

**ARPU** (*Average Revenue Per User*, ingreso medio por usuario) es el MRR dividido entre el promedio de suscriptores activos del período. El promedio del período, no el de un día: si el mes empieza con 100.000 y termina con 100.200, se usa el medio. En Fibra Ejemplo, **US$4.200.000 ÷ 100.000 = US$42** al mes, una mezcla de Hogar 200 (US$30), Hogar 500 (US$45), Hogar 1000 (US$65) y los complementos de voz (+US$7), televisión (+US$12) y Wi-Fi en malla (+US$8). Los US$42 y los precios de esta lista incluyen el impuesto de ejemplo del 15 %, y el margen del 45 % se aplica sobre ellos: es una simplificación del curso.

**Altas netas** (*net adds*, altas netas) son las altas **activadas** menos las bajas. Activadas, no vendidas: un pedido que se quedó a medio camino todavía no es un cliente. Si Fibra Ejemplo acepta 2.000 pedidos al mes y un 10 % se atasca, activa 1.800; con 1.500 bajas, las altas netas del mes son **+300**. (Los 2.000 pedidos y el 10 % son un supuesto del curso para tener una cuenta concreta.)

**Margen incremental** (*incremental margin*) es lo que el agente agrega después de pagar lo que cuesta agregarlo:

> margen incremental = contribución atribuible adicional − descuentos − costos variables adicionales − costo comercial y de IA adicional

La palabra decisiva es *atribuible*: solo cuenta la contribución que no habría llegado sin el agente. Cómo se separa lo atribuible de lo que habría pasado igual es el tema del capítulo 13.

Dos fórmulas más completan el vocabulario y se usarán con los experimentos:

- **Uplift de retención** = tasa de permanencia de los tratados − tasa de permanencia del **grupo de control** (*control group*: clientes parecidos que no recibieron al agente).
- **Uplift de conversión** = conversión de los tratados − conversión del grupo de control.

(*Uplift*, o efecto incremental, es la diferencia entre lo que pasó con el agente y lo que habría pasado sin él.)

*Diagrama: **Las fórmulas del programa con las cifras de Fibra Ejemplo.** Seis tarjetas, una por fórmula: MRR, ARPU, altas netas, margen incremental, uplift y costo de adquisición incremental. Cada una muestra su definición en una línea, su cuenta con los números del escenario y, en la franja inferior, el error más común al calcularla. Las tarjetas de arriba describen la base del operador; las de abajo, lo que el agente agrega a ella.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-diagrama-2))

## Costo de adquisición incremental y costo por retención efectiva

Dos fórmulas miden cuánto cuesta cada resultado. La primera es para las ventas.

**CAC** (*Customer Acquisition Cost*, costo de adquisición de clientes) **incremental** es el costo adicional de captar dividido entre las altas adicionales que se pueden atribuir al agente:

> CAC incremental = costo incremental de captación ÷ altas incrementales atribuibles

La palabra que lo distingue del CAC de siempre es *incremental*. El CAC contable divide todo el gasto de ventas entre todas las altas, y mezcla las que habrían llegado igual. El incremental divide solo lo que se agregó entre solo lo que se agregó. Un ejemplo, con un costo inventado para la cuenta: si el agente de ventas cuesta US$6.000 al mes de operación y logra 90 altas que sin él no habrían llegado, su CAC incremental es 6.000 ÷ 90 = **US$66,67**. Cada alta aporta 18,90 de contribución al mes (42 × 45 %), de modo que el agente se paga en unos 3,5 meses de vida del cliente. (Los costos reales del programa están en el capítulo 16.)

La segunda es para la retención. Contar cuántos clientes se contactó no sirve; lo que sirve es cuánto cuesta cada cliente que de verdad se quedó gracias al agente:

> costo por retención efectiva = (descuentos otorgados + costo del agente) ÷ bajas evitadas atribuibles

Retoma el experimento del capítulo 13: 1.600 clientes de alto riesgo y alto valor reciben al agente y 400 quedan de control. A 90 días, el control pierde 48 clientes (12,0 %) y los tratados, 144 (9,0 %): el uplift es de **3,0 puntos**, y sobre 1.600 tratados significa **48 bajas evitadas**. Para costos, suponte (otra vez, números ilustrativos) que el agente cuesta US$1,50 por cliente tratado y que solo un 2 % de los tratados, 32 personas, recibió el descuento de retención, que de la ficha de Fibra Ejemplo es del 20 % por seis meses: en Hogar 500 (US$45) son US$9 al mes y US$54 en total por persona.

| Concepto | Cuenta | US$ |
|---|---|---|
| Costo del agente | 1.600 × 1,50 | 2.400 |
| Descuentos | 32 × 54 | 1.728 |
| **Costo total** |  | **4.128** |
| Bajas evitadas atribuibles | 1.600 × 3,0 puntos | 48 |
| **Costo por retención efectiva** | 4.128 ÷ 48 | **86** |
| Contribución de un cliente retenido, seis meses | 42 × 6 × 45 % | 113,40 |

Estas cuentas son lo que saldría si el efecto de 3,0 puntos fuera real; el piloto todavía no lo demuestra (capítulo 13). Con esa salvedad, cada retención efectiva cuesta US$86 y deja US$113,40 de contribución en seis meses: un margen de US$27,40 por cliente, unos US$1.315 en total. Es positivo, pero delgado, y por eso el descuento tiene que ser la última herramienta y no la primera (capítulo 4). Ahora imagina que el 20 % de los tratados, y no el 2 %, hubiera recibido descuento: serían 320 descuentos, US$17.280, y el costo por retención efectiva subiría a US$410. El mismo agente, con la misma efectividad, habría destruido valor.

## El escenario de Fibra Ejemplo: cuánto vale bajar el churn una décima de punto

El churn es el porcentaje de clientes que se van en un mes. En Fibra Ejemplo es de 1,5 %. Un tercio es evitable, y un agente de retención bien hecho puede bajarlo muy poco: una **décima de punto**, de 1,50 % a 1,40 %. Parece nada. Hagamos la cuenta, cohorte por cohorte.

Una **cohorte** (*cohort*) es el grupo de clientes que comparten un momento: los que se quedaron en enero, los que se instalaron en marzo. Contar por cohortes es llevar la cuenta de cada grupo desde su mes, en vez de mezclarlos.

*Diagrama: **Una décima de punto de churn, paso por paso.** De izquierda a derecha, la cuenta de una cohorte mensual: 100.000 clientes por 0,10 puntos son 100 bajas evitadas; por el ARPU de US$42 y seis meses son US$25.200 de ingreso; por el margen del 45 %, US$11.340 de contribución; y restando los descuentos, US$9.720. Debajo de cada paso, la pregunta que Finanzas hará en él. La última etapa dice que el resultado es de una cohorte mensual, y que un año de cohortes no es doce veces esa cifra (sección 5).* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-diagrama-3))

1. **Bajas evitadas.** 100.000 clientes × 0,10 % = **100 bajas evitadas** en la cohorte del mes.
2. **Ingreso.** Si esos 100 se quedan seis meses más: 100 × US$42 × 6 = **US$25.200**.
3. **Contribución.** US$25.200 × 45 % = **US$11.340**.
4. **Descuentos.** Si el 30 % de los 100 recibe el descuento de US$54: 30 × 54 = US$1.620. Quedan **US$9.720**, antes del costo del agente.

Una vez en régimen, cuando ya hay cohortes de seis meses acumulándose cada mes, la contribución mensual de esa décima de punto ronda los **US$11.340 al mes**. Compárala con el costo de operar el programa, que el curso supone en US$25.000 al mes una vez escalado: una décima de punto de churn, *por sí sola*, no paga el programa. De ahí que haya cinco agentes y cuatro ramas: ninguna alcanza sola. El capítulo 16 convierte esta comparación en una regla de viabilidad.

## Por qué no se multiplica por doce

La tentación es multiplicar. Si una cohorte vale 11.340, doce cohortes valen 136.080 al año; o, peor, si 100 clientes evitados al mes se quedan *un año*, son 1.200 clientes por US$42 por doce meses: **US$604.800**. Ese número no es la contribución ni el ingreso de un año de Fibra Ejemplo. Es lo que sale de ignorar tres cosas.

**Cohortes.** Los clientes que se salvan en enero no existen en enero para el ingreso de diciembre: se acumulan mes a mes. En enero hay una cohorte de 100; en febrero, dos; en diciembre, doce. El ingreso del año no es 12 × 12 cohortes completas, sino la suma de una escalera: 1 + 2 + 3 + … + 12 = 78 cohortes-mes, y 78 × 100 × US$42 = **US$327.600**. Poco más de la mitad de la cuenta ingenua.

**Supervivencia.** Los clientes retenidos siguen siendo clientes, y los clientes se van. Si cada mes se vuelve a ir un 1,5 % de ellos (el churn de la base; en la práctica, el de clientes de alto riesgo suele ser mayor), una cohorte no aporta 100 cada mes sino 100, 98,5, 97,0, …: una **curva de supervivencia** (*survival curve*), que cae. Con 1,5 % mensual, el año vale **US$310.240**.

**Reemplazo.** Si el barrio tiene los puertos llenos, el cliente retenido ocupa la plaza que habría ocupado uno nuevo. Parte de lo que parece ingreso adicional es, en realidad, ingreso que se habría obtenido con una venta que ahora no hace falta. Si un 20 % de los retenidos hubiera sido reemplazado por una alta de todas formas, el resultado baja otro 20 %: unos **US$248.000**. Cuánto reemplazo hay es una pregunta para el negocio, no para la hoja de cálculo.

| Cuenta | Ingreso del año (US$) | Frente a la cuenta ingenua |
|---|---|---|
| Ingenua: 1.200 clientes × 42 × 12 | 604.800 | 100 % |
| Por cohortes, sin supervivencia | 327.600 | 54 % |
| Por cohortes, con churn de 1,5 % | 310.240 | 51 % |
| Además, con un 20 % de reemplazo | 248.192 | 41 % |

*Diagrama: **La escalera de cohortes frente a la cuenta por doce.** Eje horizontal: los doce meses del año. Eje vertical: ingreso mensual de los clientes retenidos. La línea naranja plana es la cuenta ingenua: supone que los 1.200 clientes están desde el primer mes. Las barras azules son la realidad por cohortes: en el mes 1 hay solo una cohorte de 100 clientes y cada mes llega otra. El área entre la línea y las barras es el ingreso que la cuenta por doce cuenta pero que no existe. Al final del año las dos se encuentran.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-diagrama-4))

Mueve los tres factores y mira cómo cambia la distancia entre la cuenta ingenua y la real.

> **Laboratorio interactivo: Cohortes, no multiplicaciones**
>
> Mueve cuántas bajas evita el agente al mes, cuánto se van después los clientes retenidos y qué parte habría sido reemplazada por una venta. Compara el ingreso del año por la cuenta de «multiplicar por doce» con el de las cohortes, mes a mes.
>
> Cada cohorte aporta desde su mes hasta el mes 12, multiplicada por la supervivencia de los retenidos. ARPU de US$42, margen del 45 %.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-lab-2

### Práctica (en la terminal): Tu propia cuenta de cohortes en Python

Vas a calcular el MRR, el ARPU, el valor de una décima de punto de churn y el ingreso del año por cohortes con un programa corto. Necesitas Python 3.9 o posterior (gratis en python.org). No instala nada ni usa claves. Guarda el código con el nombre `cohortes.py`.

```
# cohortes.py: la cuenta de Fibra Ejemplo, cohorte por cohorte
CLIENTES, ARPU, MARGEN = 100_000, 42.0, 0.45
DELTA_PUNTOS = 0.10                       # el agente baja el churn mensual 0,10 puntos (de 1,5 % a 1,4 %)
MESES_PERMANENCIA = 6
CHURN_RETENIDOS = 0.015                   # cuánto se van después los retenidos
REEMPLAZO = 0.0                           # parte que se habría reemplazado con una venta

mrr = CLIENTES * ARPU
print("MRR: US$ %s | ARPU: US$ %.2f | contribución mensual: US$ %s" % (
    format(mrr, ",.0f"), mrr / CLIENTES, format(mrr * MARGEN, ",.0f")))

evitadas = CLIENTES * DELTA_PUNTOS / 100
ingreso6 = evitadas * ARPU * MESES_PERMANENCIA
print("Bajas evitadas por cohorte mensual:", round(evitadas))
print("Ingreso a 6 meses: US$ %s | contribución: US$ %s" % (
    format(ingreso6, ",.0f"), format(ingreso6 * MARGEN, ",.0f")))

# El error de siempre: multiplicar por doce
ingenua = evitadas * 12 * ARPU * 12
# La cuenta por cohortes: la cohorte k aporta desde el mes k hasta el 12
s = 1 - CHURN_RETENIDOS
cohortes = sum(evitadas * ARPU * s**m for k in range(1, 13) for m in range(0, 13 - k))
cohortes *= 1 - REEMPLAZO
print("Ingreso del año, cuenta ingenua : US$ %s" % format(ingenua, ",.0f"))
print("Ingreso del año, por cohortes   : US$ %s (%.0f %% de la ingenua)" % (
    format(cohortes, ",.0f"), 100 * cohortes / ingenua))
```

```
# Windows
python cohortes.py

# macOS y Linux
python3 cohortes.py
```

1. Ejecuta el programa y anota las cuatro cifras de salida.
2. Cambia `CHURN_RETENIDOS` a `0.03` (retenidos de alto riesgo, que se van el doble) y vuelve a ejecutar.
3. Cambia `REEMPLAZO` a `0.2` y vuelve a ejecutar.

**Qué observar:** Python escribe los miles con coma (4,200,000), no con punto. La cuenta ingenua da US$604.800 y la de cohortes con 1,5 % da cerca de US$310.000, poco más de la mitad. Con retenidos más frágiles y algo de reemplazo, baja todavía más. Fíjate en que ninguna de las dos cuentas usa un dato que Fibra Ejemplo no tenga: la diferencia no es de información, es de método.

## La doble contabilización

El árbol del programa tiene hojas que se tocan. Dos agentes pueden poner la misma moneda en su informe y, si nadie lo detecta, la suma de los resultados es más grande que el resultado real.

**El cliente retenido que además sube de plan.** Héctor Salinas, el de la casa 118, que paga Hogar 200 (US$30), estuvo a punto de irse después de la falla del lunes y se quedó gracias al agente de retención. Semanas después, cuando el periodo de silencio ya pasó y su consumo llegó al tope de Hogar 200 (la causa «capacidad», que el motor del capítulo 3 sí atiende), el agente de oferta le propone subir a 500 y acepta: US$15 más al mes (45 − 30). ¿Quién se lleva los US$15? Si retención reclama «Héctor se quedó, con su plan ya subido» y oferta reclama «Héctor subió de plan», ambos cuentan lo mismo. Más aún: si Héctor se hubiera ido, tampoco habría subido de plan; sin retención no hay oferta posible. La regla del programa es que **un beneficio tiene un solo dueño**, decidido por la cadena causal y aprobado por Finanzas antes de empezar. Aquí, la retención se queda con el valor de que Héctor siga siendo cliente, y la oferta, con los US$15 de la mejora, nunca con el cliente completo.

**La primera factura adelantada.** La casa 238 tiene su pedido `PC-49238` atascado. El agente de activaciones lo destraba y la primera factura sale doce días antes de lo que habría salido. ¿Cuánto es el beneficio? Si activaciones reclama toda la factura de US$45, está contando una venta que el agente de ventas ya había contado como alta y que, tarde o temprano, se habría activado. Lo único que el agente de activaciones agregó son **doce días**: 45 ÷ 30 × 12 = US$18 de ingreso, 8,10 de contribución. «Adelantar» ingreso no es ingreso nuevo: es el mismo ingreso, antes.

*Diagrama: **Dos formas de contar dos veces.** A la izquierda, dos círculos que se solapan: «Héctor se quedó» (retención) y «Héctor subió a 500» (oferta). La zona común son los US$40,50 de contribución a seis meses de esa mejora, que ambos agentes reclaman. A la derecha, una línea de tiempo del pedido de la casa 238: lo que habría pasado sin el agente (la factura sale el día 30) frente a lo que pasó con él (el día 18). El beneficio del agente es la franja entre las dos, doce días, y no la factura entera.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-diagrama-5))

Una tercera trampa es la de la **suma de los informes**: cada agente reporta lo suyo con buena fe y el total supera lo que el tablero de Finanzas ve en la contribución real. La señal es esa discrepancia. La defensa, tres reglas simples: cada beneficio se asigna a *un* agente por una regla acordada antes de medir, el beneficio que se atribuye es la parte *incremental* y no el valor completo, y la suma de los agentes se compara contra la contribución total del tablero, no contra los informes de cada uno.

Prueba la regla en el laboratorio. Tienes ocho beneficios de Fibra Ejemplo, cada uno reclamado por uno o más agentes. Mira cuánta contribución «sobra».

> **Laboratorio interactivo: Detector de doble conteo**
>
> Cada fila es un beneficio de Fibra Ejemplo reclamado por uno o más agentes. Marca o quita los agentes que lo reclaman y mira cuánto suman los informes frente al valor que existe una sola vez. Después aplica la regla del dueño único y mira cómo desaparece la sobrecuenta.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/02-arbol-de-resultados.html#02-lab-3

Para repartir un mismo fenómeno entre varias causas con método, el curso [Árboles de valor](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) trata el reparto del churn.

## Finanzas aprueba la metodología

Ni el tablero del comité ni el agente más brillante sirven si Finanzas no acepta cómo se cuentan las cosas. «Ingreso» es una palabra que hace daño, porque en una empresa hay al menos cuatro números distintos detrás de ella, y los cuatro son legítimos.

| Concepto | Qué dice | Un ejemplo con Fibra Ejemplo |
|---|---|---|
| **Ingreso reconocido** | Lo que se anota como ganado cuando el servicio se presta, según la norma contable (por ejemplo, la **NIIF 15**, *IFRS 15*: «Ingresos de actividades ordinarias procedentes de contratos con clientes») | Un cliente que usa el servicio en diciembre genera ingreso en diciembre, aunque su factura salga en enero |
| **Margen** (contribución) | Lo que queda del ingreso después de los costos variables | El 45 % del escenario: de cada US$42 de ARPU, US$18,90 |
| **Cobro** (caja) | El dinero que de verdad entró | La factura vence 15 días después del corte, y un cliente que no paga genera ingreso reconocido pero no cobro |
| **Capital de trabajo** | El dinero que el operador adelanta mientras espera cobrar | Instalar una casa nueva cuesta hoy y se recupera en meses de facturas pagadas |

Un agente de ventas que acelera las altas mejora el ingreso reconocido antes que la caja; un agente de ingresos que encuentra un cargo omitido mejora el ingreso y, hasta que el cliente pague, no la caja. Por eso la metodología de atribución es de Finanzas: el programa propone y la gerencia de finanzas aprueba, antes del piloto, seis decisiones.

1. **La definición de cada fórmula** (MRR, ARPU, altas netas, margen incremental, CAC incremental), con una sola versión.
2. **El margen que se usa** y qué costos variables entran.
3. **El horizonte**: cuántos meses de permanencia se cuentan por cada cliente retenido o captado (en este curso, seis, y otro valor solo si lo respalda la supervivencia observada).
4. **El dueño de cada beneficio**, con la cadena causal que lo justifica.
5. **El momento en que se cuenta**: una venta cuenta cuando está activada y facturando; un hallazgo de ingresos, cuando está cobrado.
6. **El grupo de control** de cada agente y cómo se mide.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta la casa) de la región presentó el primer informe de su piloto de retención con una cifra de ingresos «salvados» muy por encima de lo que la gerencia de finanzas encontró en la facturación. No había mala fe. Cada equipo había contado desde su sistema: marketing, los clientes que aceptaron una oferta; atención, los que no se dieron de baja después de una llamada; ventas, los que subieron de plan. Un mismo cliente aparecía hasta en tres listas, y nadie había descontado a los que se habrían quedado igual. El segundo informe, con un dueño por beneficio, un grupo de control y la definición de Finanzas, mostró una cifra más pequeña y mucho más defendible. El comité aprobó la ampliación con esa cifra, no con la primera.

> **En la práctica.** Antes de que un agente trabaje, cada área tiene una pregunta que hacer. **Finanzas**: ¿cuál es la definición de MRR y de margen que vamos a usar? **Comercial**: ¿en qué hoja del árbol está este agente y cuál es su dueño? **Atención y ventas**: ¿qué cliente cuenta para quién cuando hay dos agentes en el mismo caso? **Datos**: ¿dónde está el grupo de control y qué cohortes vamos a medir? **Sistemas**: ¿de qué sistema sale cada número? Responderlas toma una tarde; no responderlas toma un trimestre de discusión sobre qué quiso decir cada cifra.

El capítulo 3 sigue con la decisión que cuida el margen de cada oferta, y los capítulos 4 a 8 vuelven a este árbol: cada agente dice en qué hoja pega y con qué fórmula se mide. La regla con la que Fibra Ejemplo trabaja, y con la que termina este capítulo: **cada agente se justifica con una rama del árbol y una fórmula que Finanzas aprueba antes del piloto.**

### Pruébate

- **¿Cuáles son las cuatro ramas del árbol de resultados y cuál de ellas resta?**
  Respuesta: Más margen recurrente, menos ingresos no realizados, ingresos recuperados y menor costo por resultado. La cuarta resta: descuentos, costo de captar o retener y costo de operar los agentes.
- **Fibra Ejemplo tiene 100.000 clientes, un ARPU de US$42 y un margen del 45 %. ¿Cuánto vale bajar el churn 0,10 puntos en una cohorte mensual, si los clientes retenidos se quedan seis meses?**
  Respuesta: 100 bajas evitadas × 42 × 6 = US$25.200 de ingreso y, con el 45 %, US$11.340 de contribución, antes de descuentos y del costo del agente.
- **¿Por qué no se puede multiplicar por doce el valor de una cohorte mensual?**
  Respuesta: Porque cada cohorte llega en un mes distinto y aporta solo los meses que le quedan en el año (la suma de una escalera, 78 cohortes-mes en vez de 144), porque los clientes retenidos también se van (supervivencia) y porque parte de ellos habría sido reemplazada por una venta.
- **Un agente destraba un pedido y la primera factura sale doce días antes. ¿Cuánto del beneficio es suyo?**
  Respuesta: Solo los doce días: lo que adelantó, no la factura completa, porque la venta ya la contó el agente de ventas y se habría activado de todas formas.
- **Retención y oferta reclaman el mismo cliente retenido que subió de plan. ¿Qué regla evita contar dos veces?**
  Respuesta: Un beneficio, un dueño: la cadena causal decide quién lo reclama y Finanzas lo aprueba antes de medir; la retención se queda con el cliente que sigue, y la oferta, solo con el aumento de la mejora.
- **¿Qué diferencia hay entre ingreso reconocido y cobro?**
  Respuesta: El ingreso reconocido es lo que se anota como ganado cuando el servicio se presta; el cobro es el dinero que de verdad entró. Un cliente que no paga genera ingreso reconocido pero no cobro.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor de vida del cliente (*customer lifetime value*) y en qué se parece y se diferencia de la cuenta por cohortes de este capítulo?
   Pista: busca «customer lifetime value formula churn».
2. ¿Qué es una curva de supervivencia y cómo se estima con datos reales de clientes?
   Pista: busca «análisis de supervivencia Kaplan-Meier».
3. ¿Cuáles son los cinco pasos de la IFRS 15 para reconocer un ingreso y en cuál cae un servicio que se factura cada mes?
   Pista: busca «IFRS 15 five-step model».
4. ¿En qué se diferencia el EBITDA del flujo de caja, y por qué un operador de fibra, que invierte mucho en planta, puede tener un EBITDA sano y poca caja?
   Pista: busca «EBITDA vs free cash flow telecom capex».
5. ¿Qué es el valor presente neto y por qué un ingreso que llega dentro de seis meses vale menos que uno de hoy?
   Pista: busca «net present value explained».

### Para saber más

- [Árboles de valor: del tablero al árbol](https://aaramirez.github.io/arboles-de-valor/) · curso
- [Analítica de datos para el negocio: pruebas A/B desde cero](https://aaramirez.github.io/analitica-de-negocio/) · curso
- [Aseguramiento de ingresos en el BSS](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html) · lectura
- [NIIF 15 / IFRS 15: ingresos de contratos con clientes (inglés)](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-15-revenue-from-contracts-with-customers/) · norma
