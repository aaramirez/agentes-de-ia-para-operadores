---
titulo: "Los datos del cliente y los modelos que predicen"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 12 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los datos del cliente y los modelos que predicen

*Un agente es tan bueno como los datos que lee y los modelos que le dicen a quién atender. Este capítulo arma el mapa mínimo de datos del cliente, las reglas para que no mientan y los cinco modelos que usan los agentes, con una advertencia central: el cliente que más riesgo tiene no siempre es el que más se salva.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html.

Victoria Solís, la analista de datos comerciales de Fibra Ejemplo, termina de entrenar el modelo de **churn** (*churn*, bajas de clientes: estima la probabilidad de que un cliente se vaya) y se lo muestra a Ciro Bermúdez, el gerente comercial. La lista ordenada empieza con los dos mil clientes de mayor riesgo de baja. Ciro hace la pregunta natural: «Entonces a esos dos mil les mandamos al agente con el 20 % de descuento, ¿no?». Victoria tarda un momento en contestar: «El modelo dice quién probablemente se irá. No dice a quién le cambia algo que le ofrezcamos. Y antes de confiar en el modelo, tengo que mostrarte que los datos con que lo entrené no le hicieron trampa».

Esa respuesta resume el capítulo. Los agentes de los capítulos 4 a 8 consultan datos y reciben puntajes de modelos; si los datos tienen defectos o si el puntaje se usa para una pregunta que no responde, el agente actúa con mucha seguridad y sin razón. Aquí aprenderás qué datos hacen falta, cómo se vigila su calidad, cuáles son los cinco modelos y por qué riesgo, **propensión** (*propensity*, qué tan probable es que un cliente compre o acepte) y **uplift** (*uplift*, efecto incremental: cuánto cambia su decisión por recibir una oferta) son tres preguntas distintas sobre el mismo cliente.

Una nota sobre los números: todos los datos de este capítulo son **simulados**, con semilla fija, y coherentes con el escenario de Fibra Ejemplo: 100.000 clientes, **ARPU** (*Average Revenue Per User*, ingreso medio por cliente al mes) de US$42 (con el impuesto incluido) y una baja mensual de 1,5 %, que equivale a unas 4,4 bajas por cada 100 clientes en 90 días (1 − 0,985³).

## El modelo lógico mínimo

> **Imagínalo así.** Antes de mover los muebles de una casa hay que tener el plano: qué cuartos existen y cómo se conectan. Un modelo de datos es ese plano. Si el plano dice que cada cuarto tiene una sola puerta y la casa real tiene tres, cualquier mudanza (o cualquier agente) termina chocando con paredes.

Los agentes necesitan pocas cosas del negocio, pero las necesitan bien conectadas. El **modelo lógico mínimo** (*minimal logical data model*) tiene doce entidades. Una **entidad** (*entity*) es una «cosa» sobre la que se guarda información, con un identificador propio.

| Entidad | Qué es | Ejemplo con Héctor Salinas |
|---|---|---|
| Cliente | La persona o empresa | Cliente 48118 |
| Cuenta | Donde se factura y se pagan los servicios | `CF-48118` |
| Dirección | El lugar donde está el servicio | `DIR-ACA-08-118` |
| Servicio | Lo que está activo en la red | `SRV-48118-01` |
| Producto | Lo que el catálogo vende | Hogar 500, US$45 |
| Oferta | Un producto con condiciones y vigencia | 20 % de descuento por 6 meses |
| Contrato | Lo que se aceptó, con permanencia | 12 meses, con 4 por cumplir |
| Pedido | La venta o el cambio en curso | El pedido de su alta |
| Factura | El cobro de un periodo | Factura mensual de US$45 |
| Consentimiento | Qué puede hacerse con sus datos y por qué canal | Contacto comercial por WhatsApp |
| Caso del agente | El trabajo de un agente sobre el cliente | Retención, con seguimiento a 90 días |
| Resultado | Lo que pasó después | ¿Sigue siendo cliente a los 90 días? |

*Diagrama: **Las doce entidades y cómo se unen.** Cuatro colores: persona y lugar (cliente, consentimiento, dirección), comercial (cuenta, contrato, producto, oferta, factura, pedido), servicio en la red y los agentes (caso del agente y resultado). Las flechas se leen con su verbo: un cliente *tiene* cuentas, una cuenta *firma* contratos, un contrato *incluye* productos y *cubre* servicios; el cliente *otorga* consentimientos, que *habilitan* los casos de un agente, que *producen* resultados. Debajo de cada nombre, el ejemplo de Héctor Salinas.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-diagrama-1))

Dos reglas hacen que el modelo funcione en un operador que tiene **CRM** (*Customer Relationship Management*, gestión de clientes), **BSS** (*Business Support Systems*, soporte del negocio) y **OSS** (*Operations Support Systems*, soporte de operaciones) por separado. Primera: **cada entidad tiene una clave canónica** (el 48118 es la misma persona en todo el programa) **sin perder los identificadores de origen**: el CRM lo llama contacto, el BSS lo llama cuenta de facturación `CF-48118` y el OSS lo llama servicio `SRV-48118-01`. Segunda: **cada dominio tiene un dueño**, un contrato de esquema (qué campos, de qué tipo y con qué significado) y alertas de calidad. Sin dueño, nadie responde cuando un campo cambia de significado. Cómo se reparten los sistemas de registro lo ve el curso «Arquitectura de los sistemas de un telco» ([datos y transversales](https://aaramirez.github.io/arquitectura-de-sistemas-telco/08-datos-y-transversales.html)), y la vista de cliente completa, «Sistemas CRM» ([vista 360 e integración](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html)).

## Las relaciones difíciles

El modelo se complica en tres lugares, y los tres ya aparecieron en los cursos de Telco.

**Un cliente con varias cuentas.** Esteban Molina, el cliente 52410, tiene tres: `CF-52410` (su casa y la de su madre), `CF-52410-2` (su panadería, con Hogar 1000 e **IP fija**: *static IP address*, una dirección de Internet que no cambia, para que el negocio se encuentre desde afuera) y `CF-52410-3` (el laboratorio). Si el agente de retención mira «el cliente» y no la cuenta, puede ofrecerle un descuento para la panadería por un problema de la casa. El riesgo se puede sumar por cliente, pero la oferta, el margen y el descuento se deciden por cuenta.

**Una dirección con varias unidades.** La Torre Acacias es un edificio de 40 departamentos en una sola dirección. La cobertura de un edificio puede decir «sí» mientras que al departamento 7B no le queda puerto libre. El agente de ventas (capítulo 5) consulta cobertura y puerto por unidad, no por edificio.

**Un pedido que se parte en órdenes técnicas.** El pedido `PC-48213` de Carmen se descompone en una visita de instalación (`OT-61006`), una orden de alta en la red (`OS-77120`) y el comienzo de la facturación. Si el agente mira solo la primera orden terminada, cree que la venta está lista cuando todavía no hay primera factura. Esa es la fuga silenciosa de la que se ocupa el agente de recuperación de activaciones (capítulo 7).

*Diagrama: **Tres relaciones difíciles.** A la izquierda, un cliente (Esteban Molina) con tres cuentas, cada una con su propio plan y su propio margen. En el centro, una dirección (Torre Acacias) con cuarenta unidades: la cobertura y el puerto libre se consultan por unidad. A la derecha, un pedido (`PC-48213`) que se parte en tres órdenes; el pedido está completo solo cuando termina la última.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-diagrama-2))

## Reglas de calidad

Un dato puede ser correcto en el sistema donde nació y llegar mal al agente. Las **reglas de calidad** (*data quality rules*) son comprobaciones automáticas que se corren sobre los datos antes de usarlos, con un responsable que atiende las alertas. Las que más importan para los agentes son cuatro:

| Regla | Qué comprueba | Ejemplo de falla | Qué provoca |
|---|---|---|---|
| Unicidad | Una entidad, un identificador | El mismo cliente repetido en dos filas | Dos ofertas a la misma persona, o un riesgo partido en dos |
| Consistencia temporal | Los hechos ocurren en orden | Una baja anterior al alta | Un modelo que aprende de una historia imposible |
| Frescura por fuente | El dato no es más viejo de lo que su fuente tolera | La señal de la **ONT** (*Optical Network Terminal*, terminal de red óptica: el equipo de la casa) leída hace tres días | Un diagnóstico sobre un problema que ya no existe |
| Contradicciones | Dos fuentes no se desmienten | Un plan Hogar 200 con un cargo mensual de US$65 | Una cotización o un cobro equivocados |

La **frescura** (*freshness*) no es la misma para todo. Los datos de la red se aceptan por minutos; el contrato y la facturación, según la consistencia de su sistema (a veces horas); la segmentación, que se recalcula cada noche, puede ser de un día. Por eso, cada dato en el paquete de contexto del capítulo 11 lleva su fecha de lectura.

### Práctica (en la terminal): Generar datos simulados de Fibra Ejemplo y buscar sus defectos

Vas a generar 100.000 clientes simulados con semilla fija (el mismo resultado en cualquier computadora), sembrarles cuatro defectos y escribir las comprobaciones que los encuentran. Necesitas Python 3.9 o más reciente y un entorno virtual. No usa claves ni datos reales.

```
# Windows (PowerShell)
python -m venv agentes-venv
agentes-venv\Scripts\Activate.ps1
pip install numpy pandas scikit-learn

# macOS y Linux
python3 -m venv agentes-venv
source agentes-venv/bin/activate
pip install numpy pandas scikit-learn
```

Guarda el siguiente bloque como `fibra_datos.py`: es el generador que usarás en este capítulo y en el de experimentos.

```
import numpy as np
import pandas as pd

PRECIO = {"Hogar 200": 30, "Hogar 500": 45, "Hogar 1000": 65}
CENTRALES = ["Centro", "Norte", "Sur", "Este", "Oeste", "Puerto", "Lago", "Valle"]

def generar(n=100_000, semilla=2026, defectos=False):
    rng = np.random.default_rng(semilla)
    df = pd.DataFrame({"cliente": np.arange(40_000, 40_000 + n)})
    df["central"] = rng.choice(CENTRALES, n)
    df["plan"] = rng.choice(list(PRECIO), n, p=[0.52, 0.38, 0.10])
    df["arpu"] = (df["plan"].map(PRECIO) + 7 * (rng.random(n) < 0.15)
                  + 12 * (rng.random(n) < 0.12) + 8 * (rng.random(n) < 0.04))
    df["antig_meses"] = np.minimum(rng.exponential(24, n) + 1, 72).round()
    riesgo_central = dict(zip(CENTRALES, rng.lognormal(0, 0.4, 8)))
    df["cortes_30d"] = rng.poisson(0.25 * df["central"].map(riesgo_central))
    df["tickets_30d"] = rng.poisson(0.3 + 0.5 * df["cortes_30d"])
    df["senal_ont_dbm"] = np.clip(rng.normal(-21.5, 1.6, n), -27.5, -17).round(1)
    df["mora_dias"] = np.where(rng.random(n) < 0.10, rng.exponential(12, n), 0).round()
    df["fin_promo_30d"] = (rng.random(n) < 0.08).astype(int)
    df["permanencia_meses"] = np.where(rng.random(n) < 0.6, rng.integers(1, 13, n), 0)
    df["mes_corte"] = rng.integers(1, 7, n)
    z = (0.55 * df["cortes_30d"] + 0.35 * df["tickets_30d"] + 1.0 * (df["senal_ont_dbm"] < -25)
         + 0.04 * df["mora_dias"] + 0.9 * df["fin_promo_30d"] - 0.02 * df["antig_meses"]
         + 0.012 * (df["arpu"] - 42) - 0.5 * (df["permanencia_meses"] > 0)
         + rng.normal(0, 0.8, n))
    lo, hi = -12.0, 0.0
    for _ in range(60):  # ajusta la base para que la baja a 90 días sea 1-(1-0,015)^3
        b = (lo + hi) / 2
        if (1 / (1 + np.exp(-(z + b)))).mean() > 1 - 0.985 ** 3:
            hi = b
        else:
            lo = b
    df["baja_90d"] = (rng.random(n) < 1 / (1 + np.exp(-(z + b)))).astype(int)
    df["fecha_corte"] = pd.to_datetime("2026-" + df["mes_corte"].astype(str).str.zfill(2) + "-01")
    df["fecha_alta"] = df["fecha_corte"] - pd.to_timedelta(df["antig_meses"] * 30, unit="D")
    df["fecha_baja"] = df["fecha_corte"] + pd.to_timedelta(rng.integers(1, 91, n), unit="D")
    df.loc[df["baja_90d"] == 0, "fecha_baja"] = pd.NaT
    df["red_leida_hace_h"] = rng.exponential(2, n).round(1)
    if defectos:
        df.loc[rng.choice(n, 120, replace=False), "cliente"] = 40_007
        df.loc[rng.choice(df.index[df["baja_90d"] == 1], 60, replace=False), "fecha_baja"] = pd.Timestamp("2020-01-15")
        df.loc[rng.choice(df.index[df["plan"] == "Hogar 200"], 40, replace=False), "arpu"] = 65.0
        df.loc[rng.choice(n, 300, replace=False), "red_leida_hace_h"] = 72.0
    return df
```

Ahora guarda este otro como `calidad.py` y córrelo.

```
from fibra_datos import generar, PRECIO

df = generar(defectos=True)
print("clientes:", len(df), "| ARPU medio: US$", round(df["arpu"].mean(), 2))
print("baja a 90 días: ", round(100 * df["baja_90d"].mean(), 2), "%")

print("1. Unicidad: clientes repetidos:", df["cliente"].duplicated().sum())
mal = df[df["fecha_baja"] < df["fecha_alta"]]
print("2. Consistencia temporal: baja antes del alta:", len(mal))
extras = df["arpu"] - df["plan"].map(PRECIO)  # lo máximo que suman Voz, TV y malla es 27
print("3. Contradicción de precio: ARPU mayor que plan + 27:", (extras > 27).sum())
print("4. Frescura: datos de red con más de 24 h:", (df["red_leida_hace_h"] > 24).sum())
```

```
# Windows
python calidad.py

# macOS y Linux
python3 calidad.py
```

1. Compara el ARPU medio y la baja a 90 días con los del escenario del curso (US$42 y 1,5 % mensual).
2. Cambia `defectos=True` por `defectos=False` y vuelve a correr: ¿qué cuentas dan cero?
3. Agrega una quinta comprobación: ¿cuántos clientes tienen una señal de la ONT peor que −27 dBm, el límite de la ONT clase B+? (Para el generador, unos 22.)

**Qué observar:** los números salen iguales en cualquier computadora porque la semilla es fija: el ARPU medio queda cerca de US$42 y la baja a 90 días en 4,4 %. Con los defectos sembrados aparecen 120 clientes repetidos, 60 bajas anteriores al alta, 40 planes Hogar 200 con un ARPU imposible y 301 lecturas de red de más de 24 horas (300 sembradas más una que cae sola, por azar). Sin los defectos, las tres primeras dan cero y la de frescura, una sola. Una regla de calidad no arregla nada: avisa, y alguien con nombre debe responder.

## Eventos ocurridos y eventos recibidos: no contaminar un modelo con el futuro

Hay un error de datos que no se ve en ninguna tabla y que arruina más modelos que ningún otro: **la fuga del futuro** (*data leakage*, fuga de datos), que ocurre cuando el modelo aprende con información que en el momento de predecir todavía no existía.

El origen es una confusión entre dos fechas que todo evento tiene. **Ocurrió** (*occurred_at*): cuándo pasó realmente en el mundo. **Se recibió** (*received_at*): cuándo lo supo el sistema. Entre las dos hay un retraso que puede ser de minutos (una alarma de la red) o de días (un técnico que carga la orden al terminar la semana). Para entrenar un modelo hay que reconstruir lo que el sistema **sabía** en una fecha pasada, la «foto» de ese día, y la foto solo puede incluir eventos **recibidos** hasta esa fecha.

*Diagrama: **Ocurrido frente a recibido.** Arriba, lo que pasó (fila de ocurrencia); abajo, lo que el sistema supo (fila de recepción), con una flecha punteada de cada evento a su registro. La foto de entrenamiento se toma el día 0. A su izquierda, lo que el modelo puede usar. A su derecha, el futuro: la baja del día 40 y la ONT retirada del día 45 no pueden ser datos de entrada. Y el ticket abierto el día −3 llegó al sistema el día 2: ocurrió antes de la foto, pero el sistema todavía no lo sabía, así que tampoco debe entrar.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-diagrama-3))

Los datos que filtran el futuro suelen ser «inocentes»: la ONT retirada por un técnico (se retira *después* de la baja), la última factura en cero (se emite *después* de que el servicio terminó), el tráfico que cae a cero (porque ya no hay cliente). El modelo los adora: predicen la baja casi perfectamente, porque son la baja. Y el día que se usa de verdad, ninguno existe aún.

Hay dos hábitos que lo evitan. **Uno**: cada dato de entrada se calcula «a la fecha de la foto» con eventos recibidos hasta ese día. **Dos**: el entrenamiento y la prueba se separan **por fecha** (se entrena con los meses antiguos y se prueba con los recientes), no al azar. Con un sorteo, un cliente de la prueba puede estar rodeado de datos de su propio futuro.

Mira cómo se infla un modelo cuando se deja pasar el futuro, y cómo se desinfla al ponerlo a trabajar.

> **Laboratorio interactivo: Fuga del futuro**
>
> Entrena un modelo de churn con datos simulados y deja entrar, día a día, información posterior a la baja: el tráfico en cero (3 días después), la ONT retirada (5) y la última factura en cero (20). Compara su precisión en el laboratorio con la que tendría el día de usarlo, cuando esos datos aún no existen.
>

>
> Datos simulados con semilla fija: 6.000 clientes con una baja a 90 días de 4,4 %. Entrenamiento con el 70 % más antiguo y prueba con el 30 % más reciente. La línea vertical de cada barra marca el 0,5 del azar.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-lab-2

## Los cinco modelos

Los agentes usan cinco modelos predictivos. Cada uno responde una pregunta distinta, se entrena con una **etiqueta** (*label*, la respuesta correcta conocida que el modelo aprende a predecir) distinta y tiene su propia trampa.

*Diagrama: **Los cinco modelos.** Una fila por modelo, con su pregunta, su etiqueta, su trampa y el agente que lo usa: churn (retención), propensión (venta y oferta), uplift (retención y oferta), fallout (activaciones) y anomalías (ingresos).* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-diagrama-4))

- **Churn**: estima la probabilidad de que un cliente se dé de baja voluntariamente dentro de una ventana, aquí 90 días. La etiqueta es esa baja. La trampa, la del apartado anterior: usar datos de después de la baja.
- **Propensión**: estima qué tan probable es que un cliente compre o suba de plan. La etiqueta es el alta o el cambio confirmado. La trampa: confundir «probable que acepte» con «aceptaría por la oferta». Elena Paredes subió de plan con la campaña «Sube a 500»; que lo haya hecho no prueba que no lo habría hecho sola.
- **Uplift**: estima cuánto cambia la decisión de un cliente por recibir la oferta. No tiene etiqueta observable por cliente: nunca se ve al mismo cliente con y sin oferta. Se estima comparando tratados con un grupo de control, y exige datos de un experimento (capítulo 13).
- **Fallout** (*fallout*, pedidos que no llegan a activarse): estima el riesgo de que un pedido se atasque. La etiqueta es «no se activó dentro del plazo». La trampa: usar el estado actual del pedido en lugar de la foto del día en que se predijo, que es la fuga del futuro otra vez.
- **Anomalías de facturación** (*billing anomalies*): señala facturas o servicios incoherentes. La etiqueta es un hallazgo que una persona validó. La trampa: los falsos positivos, que cuestan revisión, y las reversas, que cuestan clientes (capítulo 8).

## Riesgo, propensión y uplift: tres preguntas sobre el mismo cliente

Los tres modelos hablan del mismo cliente y se confunden constantemente. La diferencia está en la pregunta:

| Modelo | Pregunta | Héctor Salinas | Elena Paredes |
|---|---|---|---|
| Riesgo (churn) | ¿Se irá? | Alto: sin Internet desde las 8:40 | Bajo |
| Propensión | ¿Comprará o aceptará? | Poca: está molesto | Alta |
| Uplift | ¿Cambia algo si le ofrezco? | Quizá sí, pero con una visita, no con un descuento | Dudoso: ¿habría subido sola? |

Para ver por qué no son lo mismo, piensa en cuatro tipos de cliente según lo que le pasaría **con y sin** la oferta:

- **Persuadibles** (*persuadables*): se irían sin oferta y se quedan con ella. A ellos se les ofrece. Rosa Aguirre, la clienta que se fue en agosto por una oferta de la competencia, es el ejemplo: un agente que la hubiera visto a tiempo habría cambiado el final.
- **Seguros** (*sure things*): se quedan de todos modos. Tratarlos solo regala margen.
- **Perdidos** (*lost causes*): se van pase lo que pase, por ejemplo porque se mudan fuera de la cobertura. Tratarlos es tirar el costo de la oferta.
- **No molestar** (*sleeping dogs*): se quedan si nadie los toca; el contacto les recuerda que podían irse, que la permanencia terminó o que podían pedir más. Para ellos la oferta resta.

*Diagrama: **Los cuatro tipos de cliente.** El eje horizontal es la probabilidad de quedarse sin oferta; el vertical, con oferta. Arriba a la izquierda, los persuadibles (la oferta ayuda); arriba a la derecha, los seguros; abajo a la izquierda, los perdidos; abajo a la derecha, los que no hay que molestar (la oferta perjudica). A la derecha, qué significa cada cuadrante y qué ve cada modelo: el de churn mira la mitad izquierda, donde conviven persuadibles y perdidos; el de uplift busca solo el cuadrante de arriba a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-diagrama-5))

Un modelo de riesgo ve a los persuadibles y a los perdidos como iguales: los dos «se irán». Uno de propensión ve a los seguros como clientes excelentes: aceptan cualquier cosa. Solo uno de uplift distingue a quién le sirve de verdad la oferta, y solo se puede construir con un experimento. Con los números del piloto de los capítulos 4 y 13 (bajas a 90 días de 12,0 % en control y 9,0 % en tratados) el efecto promedio es de 3,0 puntos. Ese promedio puede esconder, por ejemplo, un efecto de +7 puntos en la mitad de los clientes, cero en el 40 % y −5 puntos en el 10 % que no se debía molestar: 0,5 × 7 + 0,4 × 0 + 0,1 × (−5) = 3,0. Los números de esta descomposición son ilustrativos; lo que importa es que un promedio positivo puede ocultar una subpoblación a la que se está perjudicando.

Mueve el criterio con el que el modelo elige a quién ofrecer y mira qué efecto total se obtiene.

> **Laboratorio interactivo: Cuatro tipos de cliente**
>
> Sesenta clientes simulados en el plano de «se queda sin oferta» y «se queda con oferta». Elige si el modelo escoge por riesgo, por propensión o por uplift y cuántos clientes se pueden tratar, y mira a qué tipos de cliente llega la oferta y cuántas bajas se evitan por cada 100 tratados.
>
> Los 60 clientes son simulados con semilla fija y sus efectos están exagerados para que se vean en el plano: en un piloto real el efecto promedio es de unos pocos puntos (capítulo 13). Aquí sí conocemos las dos probabilidades de cada cliente, cosa que en la vida real nunca se sabe: se estiman con un experimento (capítulo 13). La «bajas evitadas por 100 tratados» es la suma de cuánto sube la probabilidad de quedarse.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-lab-1

## Interpretables primero, calibración y rendimiento por segmento

Para un modelo de churn o de propensión se empieza por lo más simple que funcione. Una **regresión logística** (*logistic regression*) suma el efecto de cada dato (cortes, tickets, señal de la ONT, mora) y entrega una probabilidad. Su gran ventaja es que se lee: cada coeficiente dice cuánto sube el riesgo por cada dato, y Lucía, Mónica o Ciro pueden entender por qué el agente recomienda lo que recomienda. Los **árboles** y los **modelos de gradiente** (*gradient boosting*, muchos árboles pequeños que corrigen los errores de los anteriores) captan relaciones más complejas, pero solo valen la pena si mejoran de forma relevante; en churn suelen mejorar poco. La regresión y los árboles se ven a fondo en el curso «Aprendizaje automático» ([regresión](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html) y [árboles y ensambles](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html)).

Un modelo se evalúa con dos preguntas distintas. **¿Ordena bien?** El **AUC** (*Area Under the Curve*, área bajo la curva **ROC**, de *Receiver Operating Characteristic*: un gráfico de aciertos frente a falsas alarmas) es la probabilidad de que un cliente que sí se dio de baja tenga un puntaje más alto que uno que no: 0,5 es lanzar una moneda y 1,0 es perfecto. **¿Dice la verdad?** La **calibración** (*calibration*) comprueba que cuando el modelo dice «12 %», de cada 100 clientes con ese puntaje se van unos 12. El **puntaje de Brier** (*Brier score*) mide el error de las probabilidades: menor es mejor.

Importa porque el agente **usa la probabilidad para calcular dinero**: el margen esperado de una oferta es probabilidad por valor. Un modelo que ordena bien pero exagera las probabilidades hace que todo programa parezca rentable.

*Diagrama: **Calibración.** En el eje horizontal, lo que predice el modelo; en el vertical, lo que ocurrió. Los diez grupos de la regresión logística del capítulo caen sobre la diagonal (predice entre 1 y 12 %, ocurre entre 1 y 12 %). Los diez grupos del mismo modelo entrenado con pesos balanceados predicen entre 22 y 73 % cuando ocurre entre 1 y 12 %: ordena igual pero sus probabilidades son diez veces mayores.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/12-datos-y-modelos.html#12-diagrama-6))

El tercer control es el **rendimiento por segmento**. Un AUC global bueno puede esconder un segmento donde el modelo no sirve: una central, un plan, una tecnología. Si el modelo trabaja mal en la central Puerto, el agente de retención de esa central decide con puntajes poco confiables.

### Práctica (en la terminal): Entrenar un modelo de churn y comprobar si dice la verdad

Con el generador del apartado de calidad (`fibra_datos.py`, en la misma carpeta y con el mismo entorno virtual activado), vas a entrenar tres modelos de churn con una separación por fechas (meses 1 a 4 para entrenar y 5 y 6 para probar) y comparar lo que predicen con lo que ocurrió. Guarda el bloque como `calibrar.py`.

```
import numpy as np
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import brier_score_loss, roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from fibra_datos import generar

df = generar()
columnas = ["cortes_30d", "tickets_30d", "senal_ont_dbm", "mora_dias", "fin_promo_30d",
            "antig_meses", "arpu", "permanencia_meses"]
entreno, prueba = df[df["mes_corte"] <= 4], df[df["mes_corte"] >= 5]  # por fecha, no al azar
X1, y1, X2, y2 = entreno[columnas], entreno["baja_90d"], prueba[columnas], prueba["baja_90d"]
print("base real de la prueba:", round(100 * y2.mean(), 2), "%")

modelos = {
    "logística": make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000)),
    "logística con pesos balanceados": make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000, class_weight="balanced")),
    "gradiente (árboles)": HistGradientBoostingClassifier(max_iter=150, random_state=0),
}
for nombre, m in modelos.items():
    p = m.fit(X1, y1).predict_proba(X2)[:, 1]
    print(f"{nombre}: AUC {roc_auc_score(y2, p):.3f} | Brier {brier_score_loss(y2, p):.4f} | predicción media {100 * p.mean():.1f} %")

p = modelos["logística"].predict_proba(X2)[:, 1]
pb = modelos["logística con pesos balanceados"].predict_proba(X2)[:, 1]
print("\ndecil | predicho (logística) | observado | predicho (balanceada)")
orden = np.argsort(p)
for k, idx in enumerate(np.array_split(orden, 10), 1):
    print(f"{k:>5} | {100 * p[idx].mean():>19.1f} % | {100 * y2.to_numpy()[idx].mean():>7.1f} % | {100 * pb[idx].mean():>16.1f} %")

print("\nAUC por central (logística):")
for c, g in prueba.groupby("central"):
    print(f"  {c:<7} {roc_auc_score(g['baja_90d'], modelos['logística'].predict_proba(g[columnas])[:, 1]):.3f}")
```

```
# Windows
python calibrar.py

# macOS y Linux
python3 calibrar.py
```

1. Lee las tres primeras líneas con resultados: AUC, Brier y predicción media de cada modelo.
2. Mira la tabla por deciles: en cada decil (un décimo de los clientes, del menos al más riesgoso), compara lo que predice la logística con lo que ocurrió.
3. Mira el AUC por central: ¿en cuál rinde peor?
4. Quita `"cortes_30d", "tickets_30d",` de la lista `columnas` y vuelve a correr: ¿cuánto cae el AUC al perder los datos de servicio?

**Qué observar:** las dos regresiones tienen el mismo AUC (alrededor de 0,68) y el gradiente de árboles no mejora, lo cual es habitual en churn. Pero la logística con pesos balanceados predice 45 % de media cuando lo real es 4,4 %, y su puntaje de Brier es cinco veces peor. En la tabla de deciles, la logística normal queda pegada a lo observado (el décimo decil predice 12,4 % y ocurre 12,4 %); la balanceada predice entre 22 y 73 %. Con US$42 de ARPU y un descuento de US$54 por cliente, calcular el margen con esas probabilidades inflaría por diez la cantidad de bajas evitables. El AUC por central varía de unos 0,66 a unos 0,71: el modelo no rinde igual en todas. Y al quitar cortes y tickets el AUC baja a unos 0,64: los datos de calidad del servicio son lo que más aporta, y por eso el agente de retención empieza por ellos.

## El modelo de lenguaje interpreta y coordina; no reemplaza la evaluación estadística

Los agentes usan un modelo de lenguaje para leer, resumir, clasificar y conversar, y la tentación es pedirle también que prediga: «dado este expediente, ¿qué probabilidad de baja tiene Héctor?». Responderá con un número verosímil, 0,72, por ejemplo, en un tono seguro. No es una probabilidad: no está calibrada, no se puede comprobar contra lo que ocurrió y cambia de una llamada a otra. Con una calificación así no se puede calcular un margen ni demostrar nada.

La división de trabajo que funciona es esta:

1. **El modelo de lenguaje extrae**: convierte el texto libre de un ticket en datos estructurados («motivo: corte repetido, tono: molesto»). Esos datos se validan como cualquier otro campo.
2. **El modelo estadístico puntúa**: churn, propensión, uplift, calibrados y evaluados por segmento.
3. **El motor de reglas decide** qué está permitido (capítulo 3).
4. **El modelo de lenguaje explica** el resultado en lenguaje de persona, por ejemplo para Lucía en la llamada.

Cada parte hace lo que sabe hacer. Para demostrar que **la acción del agente causó** algo, ningún modelo alcanza: hace falta el experimento con grupo de control del capítulo 13. Este capítulo termina donde empieza ese.

> **Un caso real.** Un operador FTTH de la región entrenó un modelo de churn que en la prueba acertaba casi siempre, con un AUC muy por encima de lo que suele verse. En producción, la lista de «clientes de riesgo» no se parecía a nada que el equipo de retención reconociera. Al revisar los datos de entrada apareció una variable que marcaba si el equipo del cliente había sido retirado: se cargaba al cerrar la baja. El modelo había aprendido a reconocer clientes que ya se habían ido. Quitaron la variable, el AUC bajó a lo habitual y agregaron una regla de calidad: ninguna variable puede construirse con eventos recibidos después de la fecha de la foto.

> **En la práctica.** Antes de aceptar un modelo para un agente, haz cuatro preguntas. **¿Qué predice y con qué etiqueta?** (una baja a 90 días, no «un cliente descontento»). **¿Con qué fotos se entrenó?** (datos recibidos hasta la fecha de la foto, separación por fechas). **¿Está calibrado?** (pide la tabla de predicho contra observado). **¿Funciona en mi segmento?** (pide el AUC por central, por plan y por tecnología). Si lo que quieres saber es a quién conviene ofrecerle algo, pregunta además si alguien lo midió con un grupo de control: un modelo de riesgo no lo responde.

### Pruébate

- **¿Cuáles son las doce entidades del modelo lógico mínimo?**
  Respuesta: Cliente, cuenta, dirección, servicio, producto, oferta, contrato, pedido, factura, consentimiento, caso del agente y resultado.
- **¿Por qué el riesgo de un cliente se suma por cliente pero la oferta se decide por cuenta?**
  Respuesta: Porque un cliente puede tener varias cuentas con planes, márgenes y problemas distintos; el descuento de una cuenta no resuelve el riesgo de otra.
- **¿Qué diferencia hay entre «ocurrió» y «se recibió», y por qué importa para entrenar un modelo?**
  Respuesta: Ocurrió es cuándo pasó el hecho; se recibió es cuándo lo supo el sistema. La foto de entrenamiento solo puede usar eventos recibidos hasta su fecha; si no, el modelo aprende con información del futuro.
- **Un modelo de churn tiene un AUC de 0,99 en la prueba y 0,65 en producción. ¿Qué sospechas primero?**
  Respuesta: Fuga del futuro: alguna variable de entrada se construye con eventos posteriores a la baja (equipo retirado, factura final en cero, tráfico en cero).
- **¿Qué lleva el contrato de datos de un dominio y por qué debe tener un dueño?**
  Respuesta: Un esquema con los campos, sus tipos y su significado, más alertas de calidad; sin dueño, nadie responde cuando un campo cambia de significado.
- **¿Qué tipo de cliente es el «persuadible» y por qué es el único al que conviene ofrecerle?**
  Respuesta: El que se iría sin oferta y se queda con ella. A los seguros se les regala margen, a los perdidos se les tira el costo y a los de «no molestar» se les perjudica.
- **Un modelo ordena bien pero predice 45 % de baja cuando lo real es 4,4 %. ¿Qué le pasa y por qué es un problema para un agente?**
  Respuesta: Está mal calibrado: su orden es bueno, pero sus probabilidades son exageradas. El agente las usa para calcular dinero, así que sobreestimaría las bajas evitables y la rentabilidad.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una matriz de confusión y cómo se relaciona con la precisión y la exhaustividad (*precision* y *recall*) de un modelo?
   Pista: busca «matriz de confusión precision recall».
2. ¿Cómo se recalibra un modelo ya entrenado? ¿Qué son la calibración de Platt y la regresión isotónica?
   Pista: busca «Platt scaling isotonic regression calibration».
3. ¿Qué diferencia hay entre los enfoques «S-learner», «T-learner» y «X-learner» para estimar el uplift?
   Pista: busca «meta-learners uplift modeling».
4. ¿Qué es un almacén de características (*feature store*) y cómo resuelve el problema de las fotos «a la fecha» (*point-in-time correctness*)?
   Pista: busca «feature store point-in-time join».
5. ¿Qué es la deriva de un modelo (*model drift*) y cómo se detecta que sus datos de hoy ya no se parecen a los de su entrenamiento?
   Pista: busca «data drift concept drift monitoring».

### Para saber más

- [Probability calibration, guía de scikit-learn (inglés)](https://scikit-learn.org/stable/modules/calibration.html) · referencia
- [Regresión logística y modelos lineales, scikit-learn (inglés)](https://scikit-learn.org/stable/modules/linear_model.html) · referencia
- [Uplift modelling, Wikipedia (inglés)](https://en.wikipedia.org/wiki/Uplift_modelling) · lectura
- [CausalML, biblioteca de uplift y efectos causales (inglés)](https://causalml.readthedocs.io/en/latest/) · herramienta
- [Predecir y recomendar, «Sistemas CRM»](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html) · lectura
- [Aprendizaje automático: regresión y regularización](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html) · lectura
