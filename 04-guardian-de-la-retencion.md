---
titulo: "El guardián de la retención: bajar el churn evitable sin regalar descuentos"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 04 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El guardián de la retención: bajar el churn evitable sin regalar descuentos

*Un cliente llama para darse de baja y el agente tiene diez segundos para mostrarle a Lucía lo que importa: qué le pasó al cliente, qué evidencia hay, con cuánta confianza y qué se puede hacer. Este capítulo sigue al guardián de la retención del evento al seguimiento de 90 días, y muestra por qué la mayoría de las veces la mejor oferta es arreglar el problema, no bajar el precio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html.

Lunes, 9:00. Héctor Salinas, de la casa 118, llama a Contacto Uno: «Llevo desde las 8:40 sin Internet. Me voy a cambiar de operador». Lucía, la agente de la cola de Fibra Ejemplo, tiene en la pantalla, al lado de la ficha del cliente, un panel que no existía en el piloto anterior. Dice tres cosas. **Contexto:** corte masivo en las manzanas 7 y 8 desde las 8:40, caso `CS-20455` abierto, la **ONT** (*Optical Network Terminal*, el equipo de fibra que está en su casa) de Héctor sin señal, tres facturas pagadas a tiempo, ningún reclamo antes. **Diagnóstico:** falla de servicio, confianza alta, con las dos evidencias a la vista. **Propuesta:** disculparse, dar el tiempo estimado de reparación, verificar el servicio al día siguiente y compensar la interrupción. En la lista de lo que *no* propone está el descuento, con un motivo escrito: la causa no es el precio.

Lucía hace eso. Esa tarde la cuadrilla empalma el cable. Héctor sigue siendo cliente a los 30, a los 60 y a los 90 días.

Cuatro meses antes, Rosa Aguirre, de la casa 266, no llamó a nadie. Pagaba siempre a tiempo, no abrió ningún caso y en agosto se dio de baja por la oferta de un competidor. Su historia es la otra cara de la de Héctor: una baja que se podía ver con semanas de anticipación, sin ninguna llamada de por medio. El agente de este capítulo es el que hace las dos cosas: atiende a Héctor cuando llama y mira a Rosa antes de que se vaya.

## La misión: menos bajas evitables, sin regalar descuentos

El **guardián de la retención** (*Retention Guardian*, el nombre que tiene en la ficha original; en el código se llama `agente-retencion`) es el agente que atiende la intención de baja de un cliente, encuentra la causa y propone la acción permitida que más margen protege. Su misión cabe en una línea: **menos bajas evitables, sin descuentos innecesarios y sin tapar problemas de calidad.**

> **Imagínalo así.** Piensa en un buen mecánico. Un cliente llega diciendo «me voy a cambiar de taller». El mal mecánico le ofrece un descuento en la próxima revisión. El bueno pregunta qué pasó: si el auto volvió con el freno mal puesto, lo arregla y compensa el mal rato; si el cliente se va porque otro taller cobra menos, ahí sí se puede hablar de precio. El descuento sin arreglo no retiene: solo compra tiempo hasta la próxima falla, y deja al cliente aprendiendo que quejarse da descuentos.

Los números del programa ponen la misión en dinero. Fibra Ejemplo tiene 100.000 clientes y un **churn** (*churn*, la tasa de clientes que se dan de baja) mensual del 1,5 %: unas 1.500 bajas al mes. Un tercio, unas 500, es **churn evitable** (*avoidable churn*): clientes que se van por un problema de servicio o de factura que tenía arreglo, no por una mudanza ni por un precio que nadie podía igualar. Ese tercio es la cancha del guardián. Si el programa baja el churn mensual 0,10 puntos, se evitan 100 bajas por cada cohorte mensual; si esos clientes se quedan seis meses más, son 100 × US$42 × 6 = US$25.200 de ingreso y, con el margen de contribución del 45 %, US$11.340 de contribución, antes del descuento y del costo del agente. (El capítulo 2 explica por qué esa cuenta no se multiplica por doce.)

La frase «sin tapar problemas de calidad» importa tanto como la de los descuentos. Si cada vez que un cliente se queja de cortes la empresa le baja el precio, el problema queda intacto, el cliente aprende el camino y los demás clientes con el mismo problema nunca llaman: solo se van. Por eso el guardián se mide por margen protegido y no por «clientes retenidos» a secas. El dueño de ese resultado es Ciro Bermúdez, el gerente comercial, y Lucía es la primera en usarlo, como **copiloto** (*copilot*): el agente prepara y propone; la persona decide y habla con el cliente.

## Los disparadores: qué lo despierta

Un agente que solo actúa cuando el cliente ya llamó llega tarde. El guardián tiene seis **disparadores** (*triggers*), de los más tardíos a los más tempranos:

| Disparador | Qué lo detecta | Ejemplo |
|---|---|---|
| Intención de cancelar | La palabra «baja» en una llamada o un chat; un cliente que abre «cómo cancelar» en la app | Héctor, lunes a las 9:00 |
| Queja repetida | Dos o más casos del mismo tema en 90 días | Tres cortes cortos de la ONT en una semana |
| Caída de satisfacción | Un puntaje de satisfacción o una encuesta por debajo del umbral | Una encuesta de Contacto Uno con 2 de 5 |
| Degradación del servicio | Calidad de Wi-Fi, potencia óptica o cortes que empeoran, medidos por el **NMS** (*Network Management System*, sistema de gestión de la red) y el **ACS** (*Auto Configuration Server*, servidor que configura y mide los equipos de los clientes) | El Wi-Fi de Rosa, de 87 a 67 |
| Fin de promoción | Una promoción que vence en 45 días o menos | El cliente de la casa 301, con el 25 % que se acaba |
| Puntaje de riesgo | El modelo de churn (capítulo 12) sube a un cliente al segmento «alto riesgo y alto valor» (capítulo 3) | Rosa, en julio |

Los tres primeros son **reactivos**: el cliente ya habló. Los tres últimos son **preventivos**: la señal viene de los datos y nadie ha llamado. En los preventivos el guardián no llama ni escribe por su cuenta: prepara una propuesta, y el motor de decisión del capítulo 3 dice si hay permiso, canal y momento. Un evento sin permiso de contacto no termina en un mensaje, sino en una tarea para una persona o en la nada.

## El flujo en nueve pasos

El guardián sigue siempre el mismo camino, del evento al seguimiento. Que sea siempre el mismo es lo que lo hace auditable: cuando algo sale mal, se sabe en qué paso.

*Diagrama: **Los nueve pasos del guardián.** Cinco participantes, de izquierda a derecha: el cliente con Lucía, el agente de retención, el motor de decisión, la puerta de herramientas y los sistemas de registro (el **CRM**, *Customer Relationship Management*, donde están los clientes y sus casos; el **BSS**, *Business Support Systems*, con precios, pedidos y facturas; y el **OSS**, *Operations Support Systems*, con el inventario de la red y las órdenes técnicas). El tiempo corre hacia abajo. ① El evento llega del cliente al agente. ② El agente lee el contexto de 30 y 90 días a través de la puerta, solo lectura. ③ Calcula el riesgo y el valor. ④ Diagnostica la causa con evidencia y confianza. ⑤ Pide al motor las acciones permitidas. ⑥ El motor las ordena por margen, con la técnica primero. ⑦ El agente propone al cliente por medio de Lucía y el cliente acepta. ⑧ El agente ejecuta por la puerta con una **clave de idempotencia** (*idempotency key*, una etiqueta que evita que repetir la orden la duplique) y verifica en el sistema de registro. ⑨ Mide la permanencia a 30, 60 y 90 días.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html#04-diagrama-1))

1. **Recibir el evento** e identificar al cliente, el canal, el consentimiento y la intención. Si la identidad no está validada, el flujo se detiene aquí: no se muestra nada.
2. **Armar el contexto** de los últimos 30 y 90 días (la sección siguiente).
3. **Calcular el riesgo** de baja y el valor económico del cliente. Es el dato que cualifica al cliente, no el que dice qué hacer.
4. **Diagnosticar** el motivo más probable, con la evidencia y un nivel de confianza.
5. **Pedir las acciones candidatas** al motor de decisión del capítulo 3: soporte, visita, reemplazo, crédito, ajuste de precio, mejora de plan.
6. **Ordenar** lo permitido: el motor pone junto a cada acción lo que cuesta, el margen que protege y cuánto cambia la decisión del cliente, y deja fuera las que rompen un límite. Cuando la causa es técnica, la solución técnica va primero aunque otra acción parezca rendir más.
7. **Proponer** al cliente o, si sale de lo ordinario, a la supervisora, y obtener su aceptación.
8. **Ejecutar** la acción aprobada por la puerta de herramientas (capítulo 10), con clave de idempotencia y auditoría, y verificar el estado en el sistema de registro.
9. **Seguir** a los 30, 60 y 90 días para medir permanencia y reincidencia.

El último paso es el que separa una buena demostración de un resultado. Un guardián se juzga con estos indicadores, no con la cantidad de conversaciones: el **margen de contribución retenido incremental** (comparado con el grupo de control), la **permanencia** a 30, 60 y 90 días, el **costo por retención efectiva** (lo que gastan las visitas, los descuentos y el agente, dividido entre las bajas realmente evitadas), la reincidencia de incidencias, la razón entre descuento y margen protegido, y la satisfacción después de resolver. Con los números del piloto del capítulo 13, 1.600 clientes tratados tuvieron 144 bajas a 90 días y los 400 de control, 48 bajas en 400, un 12,0 % frente a 9,0 %: un efecto estimado de 3,0 puntos, unas 48 bajas evitadas. Ese resultado es prometedor, pero todavía no alcanza para darlo por demostrado: su **intervalo de confianza** (*confidence interval*, el rango donde probablemente está el efecto real) del 95 % va de −0,5 a 6,5 puntos y la decisión del comité es ampliar el piloto (capítulo 13). Si se tomara como cierto, con el cliente medio, de 6 meses a US$42, son US$12.096 de ingreso y US$5.443 de contribución. Si a esos 1.600 se les hubiera dado el 20 % de descuento por seis meses a todos, el costo habría sido de unos US$80.640: más de catorce veces lo protegido. El descuento a todos no es una estrategia de retención.

## El contexto de 30 y 90 días

Para diagnosticar bien, el agente necesita ver al cliente como lo ve alguien que lo conoce. Reúne seis tipos de dato, de sistemas distintos:

- **Tickets y casos** (*tickets*, las solicitudes que el cliente abre por un problema; CRM): cuántos, de qué tema, cuáles siguen abiertos. Un caso masivo abierto es la evidencia más fuerte de que la causa es la falla.
- **Cortes e incidencias** (NMS y OSS): fallas de la red en su manzana y de su equipo en las últimas semanas.
- **Calidad del Wi-Fi y de la ONT** (ACS): la medición del equipo en la casa, que muestra el deterioro antes de que el cliente lo reclame.
- **Facturas** (BSS): si hubo un cobro raro, un ajuste, un cambio de plan reciente.
- **Pagos** (BSS): si paga a tiempo o empezó a atrasarse. Es una señal débil de abandono: Rosa pagó siempre a tiempo y se fue igual, así que mirar solo los pagos no la habría señalado.
- **Ofertas anteriores** (CRM): qué se le ofreció y qué respondió. Un cliente al que ya se le dio un descuento hace dos meses no necesita otro.

*Diagrama: **Dos clientes, dos formas de perderlos.** Dos líneas de tiempo de 90 días. Arriba, Héctor: tres facturas pagadas, ningún ticket y, hoy a las 8:40, un corte masivo con su caso y la ONT sin señal. La señal está toda en los últimos 30 días, la banda más oscura. Abajo, Rosa antes de irse: facturas al día, ningún ticket, pero la calidad de su Wi-Fi baja de 87 a 67 y su consumo cae, durante casi todos los 90 días; el 21 de agosto se da de baja. La señal de Rosa solo aparece con la ventana larga.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html#04-diagrama-2))

¿Por qué dos ventanas? La de **30 días** captura lo agudo: el corte de hoy, el ticket abierto, la factura del mes. La de **90 días** captura el patrón: lo que cambió despacio. Héctor se entiende con los 30 días; Rosa, solo con los 90, y aun así hay que saber mirar: su señal es una curva que baja y un consumo que cae, sin ningún reclamo. Un agente que solo ve lo que el cliente dice habría esperado a que Rosa llamara. No llamó.

Dos reglas hacen que este contexto sea útil y no un volcado de datos personales. La primera: **solo lo necesario para la finalidad**: el agente de retención no necesita el historial completo ni datos que no usa. La segunda: **cada dato lleva su fecha y su fuente**, y lo viejo se marca como viejo. El capítulo 11 desarrolla cómo se ensambla el contexto; aquí basta recordar que el agente prefiere los datos estructurados (una medición del ACS) a los textos libres (lo que escribió alguien en un ticket), y que nunca mezcla cuentas.

## Riesgo de baja no es efecto de la oferta

El puntaje de riesgo tiene una trampa que el negocio comete de buena fe: pensar que el cliente con **más** riesgo es el que **más** se salva. No es así. El riesgo responde a una pregunta (¿se va?) y el efecto de una acción responde a otra distinta (¿se queda *por haber hecho esto*?). Con tres tipos de cliente se ve rápido:

- el que ya firmó con otro operador tiene el riesgo más alto de todos y ninguna oferta lo detiene: el efecto es cero;
- el que está tranquilo tiene riesgo bajo y se queda de todos modos: darle algo es regalar;
- el que sí cambia por lo que se le haga, el «persuadible», puede tener un riesgo medio.

*Diagrama: **El riesgo y el efecto no coinciden.** Cinco clientes con dos barras cada uno: el riesgo de darse de baja y el efecto de la mejor acción permitida, en puntos. Héctor tiene riesgo 70 y efecto 30 con un crédito; Rosa, riesgo 45 y efecto 40 con una visita; la casa 301, riesgo 55 y efecto 3, porque el descuento no se puede dar; un cliente que ya firmó con otro operador, riesgo 92 y efecto 0; un cliente tranquilo, riesgo 4 y efecto 0. El de más riesgo no es el que más se salva.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html#04-diagrama-3))

Esa es la razón por la que el motor de decisión usa el **uplift** (*uplift*, el efecto incremental: la diferencia entre lo que pasa con la acción y lo que pasaría sin ella) y no el riesgo para elegir la acción (capítulo 3), y por la que el piloto de Fibra Ejemplo estimó un efecto promedio de 3,0 puntos (todavía sin demostrar) sobre 2.000 clientes de alto riesgo y alto valor, mucho menor que el riesgo promedio de esos clientes. El capítulo 12 explica los cuatro tipos de cliente con más detalle. Para el guardián la consecuencia práctica es una sola: el puntaje de riesgo decide *a quién se mira*; el diagnóstico y el motor deciden *qué se hace*.

## Si la causa es técnica, la solución es técnica

La regla más importante del guardián es corta: **si la causa es técnica, la solución es técnica.** Visita, cambio de equipo o reparación primero; la compensación después, y el descuento solo si nada de lo anterior corresponde. Una oferta comercial no sustituye la corrección de una falla.

*Diagrama: **De la causa a la acción.** Un árbol con la causa más probable en la raíz y cinco ramas. Servicio (falla, Wi-Fi u ONT): reparar o visita técnica, cambio de equipo y crédito por la interrupción. Factura: corregir en el BSS y explicar el cargo. Precio (oferta de la competencia): oferta dentro del tope, solo si el efecto la justifica. Fin de promoción: tarifa escalonada de la política. Excepción (identidad, cliente vulnerable, reclamo, datos contradictorios): escalar a una persona, sin oferta comercial. Abajo, el orden de preferencia: resolver, corregir, ofrecer lo que atiende la necesidad y, al final, el descuento.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html#04-diagrama-4))

En el caso de Héctor, el lunes a las 9:00 la causa es una falla masiva abierta. El agente no puede arreglar el cable: la cuadrilla lo hace. Lo que sí puede es disculparse, informar el tiempo estimado que le entrega el sistema de campo (no inventa una hora) y dejar programada una verificación para después de que el servicio vuelva. Y, una vez restablecido, el crédito proporcional al tiempo sin servicio, que calcula el BSS. El jueves, si Héctor vuelve a llamar porque «se corta cada rato», el panorama cambia: la red de la manzana está sana y la ONT tiene cortes repetidos. La causa pasa a ser una falla recurrente en su casa y la acción es una **visita técnica con un turno confirmado por la agenda de campo**, no por el agente. Si se confirma que el equipo está defectuoso, viene el cambio de equipo. Tampoco entonces aparece el descuento.

Dos precisiones. Si el diagnóstico apunta a un error del OSS (por ejemplo, una orden mal cargada), la derivación es a soporte, que corrige el dato; ninguna oferta lo arregla. Y el descuento sí tiene su lugar: cuando la causa es un precio que la competencia supera y el efecto esperado lo justifica, dentro del tope del capítulo 3. El laboratorio muestra cómo cambia la acción recomendada según la causa.

> **Laboratorio interactivo: Descuento o visita técnica**
>
> Elige por qué quiere irse el cliente y mueve el costo de la visita, el descuento y cuántos lo aceptan. Las barras muestran el margen incremental de cada acción por cada 100 clientes con esa causa. Prueba con una falla repetida y con una oferta de la competencia, y mira cuándo gana cada acción.
>
> Cuentas por cada 100 clientes con esa causa que quieren irse. Los porcentajes de clientes que se salvan con cada acción son supuestos del laboratorio (los del programa los mide el experimento del capítulo 13). Una acción cuesta a todos los que la reciben; el descuento, solo a los que lo aceptan. Cada cliente salvado deja seis meses de contribución, con margen del 45 %.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html#04-lab-2

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta la casa) de la región ofrecía un descuento fijo a cualquier cliente que llamaba a cancelar. Durante un trimestre, su churn bajó y la gerencia celebró. Al revisar por causa, descubrió que la mayoría de los que aceptaban el descuento se había quejado de cortes en sus últimas semanas, y que una parte importante volvía a llamar a los pocos meses por el mismo problema. El descuento compraba tiempo, no lo resolvía: cada mes de descuento era margen perdido y el defecto seguía ahí. El operador cambió el orden: primero, una visita o la reparación; después, la compensación; el descuento solo cuando la causa era el precio. Las llamadas repetidas bajaron y el costo mensual de descuentos cayó de forma notable.

## Herramientas mínimas y lo que el agente nunca hace sin autorización

El guardián no toca los sistemas: llama a herramientas que pasan por la puerta de herramientas del capítulo 10. Necesita pocas, y cada una tiene un nivel de autonomía (los niveles completos están en el capítulo 14).

*Diagrama: **Las herramientas del guardián y sus límites.** Cinco franjas de arriba abajo. Lee: `get_customer_profile`, `get_subscriptions`, `get_billing_summary`, `get_service_quality`, `get_recent_incidents` y `get_tickets`, que no cambian nada. Recomienda: `get_eligible_retention_actions`, que le pide al motor las acciones permitidas. Ejecuta con aprobación: `submit_approved_offer`, cuando el cliente acepta y la política valida. Ejecuta solo, dentro de un límite estrecho: `create_retention_case` y `schedule_followup`. Y la franja final, nunca sin autorización: cancelar el contrato, ofrecer un descuento fuera de política, condonar una deuda y cambiar datos de identidad.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html#04-diagrama-5))

Seis son de lectura: el perfil del cliente, sus suscripciones, el resumen de facturación, la calidad del servicio, los incidentes recientes y los tickets. Una pide al motor las acciones permitidas, y con ella el agente solo recomienda. Una ejecuta con aprobación: aplicar una oferta que el cliente aceptó (`submit_approved_offer`). Dos ejecutan solas pero con un alcance mínimo: abrir el caso de retención y programar el seguimiento. Todas las que escriben llevan una clave de idempotencia, una referencia de aprobación, la versión de la política y un recibo.

Y hay cuatro cosas que el agente **nunca hace sin autorización**, ni siquiera si el cliente está de acuerdo y el modelo está seguro: **cancelar un contrato, ofrecer un descuento fuera de la política, condonar una deuda y cambiar datos de identidad.** No es desconfianza hacia la IA: es la regla de oro del capítulo 1. Una excepción a la política, como un descuento mayor al 20 % para un cliente de mucho valor, la decide una persona con nombre, Mónica, la supervisora de Contacto Uno; la deja registrada, y el agente solo prepara su caso con la evidencia.

## Los casos difíciles

Los casos excepcionales mandan sobre cualquier diagnóstico: antes de calcular nada, el guardián revisa si está ante uno de estos cuatro.

- **Identidad no validada.** Alguien llama diciendo ser el titular, pero no pasa la validación. El agente no muestra ningún dato, no diagnostica y no ejecuta nada: pide que se valide por los pasos de seguridad. Si quien llama es un impostor, no se lleva ni un dato.
- **Cliente vulnerable.** Una persona que depende del servicio para su salud, o cuyas circunstancias piden un trato especial. El agente se aparta: transfiere a atención prioritaria y deja constancia para que no se le suspenda sin que lo revise una persona. Ahí no hay retención que valga: lo primero es la continuidad del servicio.
- **Reclamo formal.** Si el cliente anuncia un reclamo ante el regulador, o ya lo tiene registrado, una oferta comercial no sustituye la respuesta. El agente transfiere al canal de reclamos con el contexto armado, para que el cliente no tenga que repetir su historia.
- **Datos contradictorios.** El CRM dice una cosa, el BSS otra y el OSS una tercera. El agente marca la incertidumbre y escala: diagnosticar con datos que no coinciden sería inventar. Es el caso de Nora Vidal, la clienta dada de baja en la red a la que se sigue facturando: lo que corresponde es conciliar y devolver lo cobrado de más (el aseguramiento de ingresos, capítulo 8), no ofrecerle un descuento.

Un quinto «caso difícil» no es de datos sino de confianza: cuando las evidencias están empatadas. El cliente de la casa 301 dice que otro operador le ofrece menos, pero además su promoción del 25 % vence en 30 días: dos causas posibles con el mismo peso, y el descuento de retención del 20 % dejaría su contribución en cero. El agente no elige: dice «baja confianza» y escala a Mónica con las dos explicaciones. Reconocer que no sabe es parte de hacer bien el trabajo.

> **Laboratorio interactivo: Copiloto de Lucía**
>
> Elige una situación y mira lo que el guardián le muestra a Lucía: el contexto de 30 y 90 días, el diagnóstico con su evidencia y su confianza, y las acciones que propone y las que descarta, con su motivo. Después apaga la validación de identidad y mira qué le queda al agente. Por último, deja que Lucía acepte, ajuste o escale la propuesta.
>
> El borde azul marca lo de los últimos 30 días; el naranja, lo que solo se ve en 90 días; el rojo, un dato que contradice a otro. Los casos son de ejemplo del programa.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/04-guardian-de-la-retencion.html#04-lab-1

### Práctica (en la terminal): Un guardián pequeño: diagnóstico con confianza y casos excepcionales

Vas a correr un programa que, para ocho situaciones inventadas, diagnostica la causa más probable con su evidencia y su confianza, propone acciones y se detiene ante los casos excepcionales. Solo usa la biblioteca estándar de Python (3.9 o más reciente). Usa la carpeta `agentes` del capítulo anterior, o créala:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\agentes
cd $HOME\agentes

# macOS y Linux
mkdir -p ~/agentes
cd ~/agentes
```

1. Guarda este programa como `guardian.py`:

```
"""El guardián de la retención de Fibra Ejemplo, en pequeño: diagnostica la causa con evidencia y confianza.

Los datos son inventados. El programa no ofrece nada: propone, y deja claro cuándo debe escalar.
"""
import sys

sys.stdout.reconfigure(encoding="utf-8")   # que Windows imprima bien las tildes

# Lo que el contexto de 30 y 90 días le entrega al agente (valores simulados)
CASOS = {
    "hector_lunes": dict(
        nombre="Héctor Salinas, lunes 9:00", identidad=True,
        senales=dict(caso_masivo_abierto=True, ont_sin_senal=True, cortes_30d=1, tickets_servicio_90d=0,
                     caida_calidad_wifi=0, factura_disputada=False, menciona_competencia=False,
                     promo_vence_en_dias=None)),
    "hector_jueves": dict(
        nombre="Héctor Salinas, jueves (vuelve a llamar)", identidad=True,
        senales=dict(caso_masivo_abierto=False, ont_sin_senal=False, cortes_30d=3, tickets_servicio_90d=2,
                     caida_calidad_wifi=0, factura_disputada=False, menciona_competencia=False,
                     promo_vence_en_dias=None)),
    "rosa_julio": dict(
        nombre="Rosa Aguirre, julio (aviso preventivo)", identidad=True,
        senales=dict(caso_masivo_abierto=False, ont_sin_senal=False, cortes_30d=0, tickets_servicio_90d=0,
                     caida_calidad_wifi=20, factura_disputada=False, menciona_competencia=False,
                     promo_vence_en_dias=None)),
    "casa301": dict(
        nombre="Casa 301, promoción web", identidad=True,
        senales=dict(caso_masivo_abierto=False, ont_sin_senal=False, cortes_30d=0, tickets_servicio_90d=0,
                     caida_calidad_wifi=0, factura_disputada=False, menciona_competencia=True,
                     promo_vence_en_dias=30)),
    "no_validado": dict(nombre="Llamada que no supera la validación", identidad=False, senales={}),
    "reclamo": dict(nombre="Cliente con reclamo formal", identidad=True, reclamo_formal=True, senales={}),
    "vulnerable": dict(nombre="Cliente vulnerable", identidad=True, vulnerable=True, senales={}),
    "contradictorio": dict(nombre="Datos contradictorios (CRM, BSS y OSS no coinciden)", identidad=True,
                           datos_contradictorios=True, senales={}),
}

ACCIONES = {
    "servicio_abierto": ["disculparse e informar el tiempo estimado", "verificar el servicio 24 h después de restablecer",
                         "crédito por la interrupción (lo calcula el BSS)"],
    "servicio_recurrente": ["visita técnica con turno confirmado por la agenda", "crédito por la interrupción"],
    "wifi": ["visita para medir el Wi-Fi"],
    "factura": ["corregir la factura (propuesta al BSS)"],
    "precio": ["oferta dentro del tope (motor de decisión, pasos 3 y 5)"],
    "fin_promocion": ["tarifa escalonada de la política"],
}

def evidencias(s):
    """Cada causa suma un punto por cada señal que la apoya."""
    return {
        "servicio": [("caso masivo abierto", s.get("caso_masivo_abierto", False)),
                     ("ONT sin señal", s.get("ont_sin_senal", False)),
                     ("2 o más cortes en 30 días", s.get("cortes_30d", 0) >= 2),
                     ("2 o más tickets de servicio en 90 días", s.get("tickets_servicio_90d", 0) >= 2)],
        "wifi": [("calidad de Wi-Fi bajó 15 puntos o más", s.get("caida_calidad_wifi", 0) >= 15)],
        "factura": [("factura en disputa", s.get("factura_disputada", False))],
        "precio": [("menciona una oferta de la competencia", s.get("menciona_competencia", False))],
        "fin_promocion": [("la promoción vence en 45 días o menos",
                           s.get("promo_vence_en_dias") is not None and s.get("promo_vence_en_dias") <= 45)],
    }

def diagnosticar(caso):
    s = caso["senales"]
    ev = evidencias(s)
    puntos = {c: sum(1 for _, ok in lista if ok) for c, lista in ev.items()}
    orden = sorted(puntos, key=lambda c: puntos[c], reverse=True)
    mejor, segundo = orden[0], orden[1]
    if puntos[mejor] >= 2 and puntos[mejor] - puntos[segundo] >= 2:
        confianza = "alta"
    elif puntos[mejor] >= 1 and puntos[mejor] > puntos[segundo]:
        confianza = "media"
    else:
        confianza = "baja"
    if puntos[mejor] == 0:
        mejor = None                                        # ninguna señal apoya ninguna causa
    elif confianza == "baja":
        mejor = " / ".join(c for c in orden if puntos[c] == puntos[mejor])   # causas empatadas
    lider = [c for c in orden if puntos[c] == puntos[orden[0]]] if puntos[orden[0]] else []
    return mejor, confianza, [n for c in lider for n, ok in ev[c] if ok], puntos

def proponer(caso):
    # 1) Los casos excepcionales mandan sobre cualquier diagnóstico
    if not caso["identidad"]:
        return dict(causa=None, confianza=None, evidencia=[], acciones=["pedir la validación de identidad"],
                    nota="no se muestra ningún dato del cliente y no se ejecuta nada")
    if caso.get("reclamo_formal"):
        return dict(causa=None, confianza=None, evidencia=[], acciones=["transferir al canal de reclamos"],
                    nota="una oferta comercial no sustituye la respuesta a un reclamo")
    if caso.get("vulnerable"):
        return dict(causa=None, confianza=None, evidencia=[], acciones=["transferir al canal de atención prioritaria"],
                    nota="sin oferta comercial hasta que lo atienda una persona")
    if caso.get("datos_contradictorios"):
        return dict(causa=None, confianza="baja", evidencia=[], acciones=["marcar la incertidumbre y escalar"],
                    nota="los sistemas no coinciden: primero se concilian")
    # 2) Diagnóstico con evidencia y confianza
    causa, confianza, evidencia, puntos = diagnosticar(caso)
    if confianza == "baja":
        return dict(causa=causa, confianza=confianza, evidencia=evidencia, puntos=puntos,
                    acciones=["escalar a la supervisora: no hay una causa clara"],
                    nota=("con causas empatadas el agente no inventa" if causa
                          else "ninguna señal apoya una causa: el agente no inventa"))
    s = caso["senales"]
    clave = causa
    if causa == "servicio":
        clave = "servicio_abierto" if s.get("caso_masivo_abierto") else "servicio_recurrente"
    elif causa == "fin_promocion":
        clave = "fin_promocion"
    return dict(causa=causa, confianza=confianza, evidencia=evidencia, puntos=puntos, acciones=ACCIONES[clave],
                nota="el descuento no figura: la causa tiene arreglo" if causa in ("servicio", "wifi", "factura") else "")

def piloto():
    """Lo que vale el piloto del capítulo 13, antes del costo del agente y de los descuentos."""
    tratados, bajas_t, control, bajas_c = 1600, 144, 400, 48
    uplift = bajas_c / control - bajas_t / tratados
    evitadas = round(uplift * tratados)
    arpu, margen, meses = 42, 0.45, 6
    return uplift, evitadas, evitadas * arpu * meses, evitadas * arpu * meses * margen, tratados * arpu * 0.20 * meses

if __name__ == "__main__":
    claves = [a for a in sys.argv[1:] if not a.startswith("--")] or list(CASOS)
    for k in claves:
        caso = CASOS[k]
        r = proponer(caso)
        print("=" * 66)
        print(caso["nombre"])
        print("  causa más probable:", r["causa"] or "-", "| confianza:", r["confianza"] or "-")
        for e in r["evidencia"]:
            print("   evidencia:", e)
        if "puntos" in r:
            print("   puntos por causa:", r["puntos"])
        for a in r["acciones"]:
            print("   propone:", a)
        if r["nota"]:
            print("   nota:", r["nota"])
    uplift, evitadas, ingreso, contribucion, descuento_a_todos = piloto()
    print("=" * 66)
    print(f"Piloto: uplift estimado {uplift * 100:.1f} puntos, {evitadas} bajas que se habrían evitado (todavía sin demostrar)")
    miles = lambda x: f"{x:,.0f}".replace(",", ".")      # 12.096 en lugar de 12,096
    print(f"  ingreso protegido en 6 meses: US$ {miles(ingreso)}; contribución: US$ {miles(contribucion)}")
    print(f"  si los 1.600 tratados recibieran 20 % por 6 meses: costaría US$ {miles(descuento_a_todos)}")
```

2. Córrelo:

```
# Windows (PowerShell)
python guardian.py

# macOS y Linux
python3 guardian.py
```

3. Cambia un dato a la vez y vuelve a correr el caso (`python guardian.py hector_lunes`, y así). En `hector_lunes`, pon `ont_sin_senal=False`. En `rosa_julio`, pon `caida_calidad_wifi=5`. En `casa301`, pon `promo_vence_en_dias=None`. En `no_validado`, pon `identidad=True`.

**Qué observar:** con los datos originales, Héctor del lunes tiene una falla de servicio con dos evidencias y confianza alta, y el programa no menciona el descuento; el de jueves pasa a una visita técnica por la recurrencia. Rosa, con una sola señal (el Wi-Fi), queda en confianza media y la acción es medir, no ofrecer. La casa 301 tiene dos causas empatadas, confianza baja y escala. Las tres llamadas excepcionales no pasan por el diagnóstico: identidad sin validar, reclamo y vulnerable se detienen antes. Con tus cambios: sin la ONT sin señal, la confianza de Héctor baja de alta a media (una evidencia en lugar de dos); sin la caída del Wi-Fi, Rosa no tiene ninguna señal y el agente se declara incapaz de diagnosticar; sin la fecha de promoción, la casa 301 queda con una sola causa, el precio, y propone la oferta dentro del tope (el motor del capítulo 3 todavía la descartaría por el tope: 25 % + 20 % = 45 %); y con la identidad validada pero sin señales, el programa escala porque no hay causa. Al final, el programa recalcula el piloto: 3,0 puntos estimados, 48 bajas que se habrían evitado, US$5.443 de contribución si el efecto fuera real, y lo que habría costado dar el descuento a todos los tratados, unos US$80.640.

> **En la práctica.** Lucía empieza con el guardián en **modo sombra** (*shadow mode*): durante las primeras semanas el agente prepara su propuesta en cada llamada, pero Lucía no la ve; solo se compara después con lo que ella hizo. Cuando coinciden en la mayoría de los casos y las diferencias tienen explicación, el panel se enciende como copiloto: Lucía lo ve y decide. Cada vez que Lucía corrige al agente (cambia el orden, escala algo que él no escaló), esa corrección es el dato de aprendizaje más valioso del programa. La evaluación completa, con sus puertas de salida, está en el capítulo 15.

### Pruébate

- **¿Qué se evita con el guardián: todas las bajas o las bajas evitables? ¿Cuántas son por mes en Fibra Ejemplo?**
  Respuesta: Las evitables, las que se deben a un problema de servicio o de factura con arreglo: un tercio de las 1.500 bajas mensuales, unas 500.
- **Héctor llama a las 9:00 con una falla masiva abierta. ¿Por qué el agente no propone un descuento?**
  Respuesta: Porque la causa es el servicio, no el precio: lo que corresponde es disculparse, informar el tiempo de reparación, verificar después y compensar la interrupción. Un descuento taparía el problema.
- **¿Qué muestra la ventana de 90 días que la de 30 no muestra? Da un ejemplo.**
  Respuesta: El patrón de lo que cambió despacio. En Rosa, la calidad de su Wi-Fi bajó de 87 a 67 y su consumo cayó durante casi tres meses, sin ningún reclamo.
- **¿Por qué el cliente con más riesgo no siempre es el que más se salva?**
  Respuesta: Porque el riesgo mide si se va y el efecto mide si se queda por lo que se hace. El que ya firmó con otro operador tiene el riesgo más alto y el efecto cero.
- **¿Cuáles son las cuatro cosas que el guardián nunca hace sin autorización?**
  Respuesta: Cancelar un contrato, ofrecer un descuento fuera de la política, condonar una deuda y cambiar datos de identidad.
- **Con 1.600 tratados y 400 de control, 144 y 48 bajas a 90 días. ¿Cuántas bajas habría evitado el guardián, y está demostrado?**
  Respuesta: El control tiene 12,0 % y los tratados 9,0 %: 3,0 puntos sobre 1.600 son unas 48 bajas evitadas. Todavía no está demostrado: el intervalo de confianza va de −0,5 a 6,5 puntos y hay que ampliar el piloto (capítulo 13).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre el churn voluntario y el involuntario, y cuál de los dos puede evitar un agente como este?
   Pista: busca «voluntary vs involuntary churn telecom».
2. ¿Qué es la resolución en el primer contacto (*first contact resolution*) y cómo se relaciona con la reincidencia que mide el guardián?
   Pista: busca «first contact resolution telecom».
3. ¿Qué es un cliente vulnerable para un regulador de telecomunicaciones y qué obligaciones adicionales tiene el operador con él en tu país?
   Pista: busca «clientes vulnerables telecomunicaciones regulador» con el nombre de tu país.
4. ¿Cómo se valida la identidad de una persona que llama a un centro de atención sin pedirle datos que cualquiera podría conocer?
   Pista: busca «autenticación basada en conocimiento KBA contact center».
5. ¿Qué es el puntaje de satisfacción CSAT, en qué se diferencia del NPS y cuál sirve mejor para medir la reacción a una resolución?
   Pista: busca «CSAT vs NPS».

### Para saber más

- [Servicio al cliente, capítulo 9 de Sistemas CRM](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html) · lectura
- [Predecir y recomendar, capítulo 19 de Sistemas CRM: el riesgo de abandono y la siguiente mejor acción](https://aaramirez.github.io/sistemas-crm/19-predecir-y-recomendar.html) · lectura
- [Conocer al cliente, capítulo 18 de Sistemas CRM: el uso como señal de abandono](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html) · lectura
- [La llamada de punta a punta, capítulo 2 de Call center](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html) · lectura
- [Repartir el churn, capítulo 13 de Árboles de valor](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) · lectura
- [Tipos de orden, capítulo 2 de Gestión de servicio en campo: la visita técnica](https://aaramirez.github.io/gestion-de-servicio-en-campo/02-tipos-de-orden.html) · lectura
- [Pérdida de clientes (customer attrition, Wikipedia, inglés)](https://en.wikipedia.org/wiki/Customer_attrition) · lectura
