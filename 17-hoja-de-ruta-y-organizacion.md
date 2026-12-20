---
titulo: "La hoja de ruta de doce meses, el equipo y el tablero del comité"
curso: "Agentes de IA para crecer un operador"
posicion: "Capítulo 17 de 17"
url: https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La hoja de ruta de doce meses, el equipo y el tablero del comité

*Un buen programa de agentes se pierde en la ejecución si nadie sabe qué viene primero, quién decide qué ni cómo se mira el avance. Este capítulo ordena los primeros noventa días, los doce meses, las dependencias, las responsabilidades y el tablero de una página que el equipo mira cada semana y el comité cada mes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html.

El comité aprobó el programa un viernes. El lunes, Ciro Bermúdez, Fernando y Silvana Ocampo se sientan con una hoja en blanco, y descubren que las preguntas ya no son de tecnología. ¿Qué se hace la primera semana? ¿Quién decide si el descuento máximo del agente sube del 20 al 25 %? ¿Qué se le muestra al comité en cada reunión para que decida con datos y no con impresiones? ¿Y cómo se logra que Lucía, que lleva años atendiendo a esos clientes, use una recomendación que viene de un agente?

Las cuatro preguntas se parecen en algo: ninguna se responde con un modelo mejor. Se responden con un plan, con roles claros y con una forma de mirar el avance. Eso es este capítulo, y cierra el curso: los cinco agentes y la plataforma ya están diseñados (capítulos 1 a 16); falta ponerlos en marcha sin perder el control.

## Los primeros noventa días, quincena por quincena

> **Imagínalo así.** Abrir un restaurante nuevo no se hace de un día para otro. Primero se prueba la cocina sin clientes, solo con el equipo, probando platos. Después se invita a los amigos y se les mira la cara cuando prueban. Recién entonces se abre al público, y al principio con pocas mesas. Cada paso tiene su criterio para pasar al siguiente: «la cocina sale a tiempo», «los amigos repiten». Los primeros noventa días de un programa de agentes tienen exactamente esa forma.

Son seis **sprints** (*sprint*, periodo corto de trabajo con una entrega al final) de dos semanas. Cada uno termina con un criterio de aprobación y, mientras no se cumpla, no se pasa al siguiente.

*Diagrama: **Los primeros noventa días en seis quincenas.** De izquierda a derecha: inventario, plataforma mínima, retención en sombra, venta guiada, escrituras supervisadas, experimento y decisión. Debajo de cada una, el nivel de autonomía (L0 lee, L1 recomienda, L2 ejecuta con aprobación humana, capítulo 14) y, en la fila de abajo, el criterio que hay que cumplir para pasar a la siguiente. El recuadro naranja recuerda un límite de los noventa días: el grupo de control empieza hacia el día 61.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html#17-diagrama-1))

**Días 1 a 15: inventario.** Antes de construir se mira lo que hay. Qué sistemas existen y cuáles tienen interfaces o eventos: el **CRM** (*Customer Relationship Management*, gestión de relaciones con clientes), el **BSS** (*Business Support Systems*, sistemas de soporte del negocio, donde viven precios, pedidos y facturas), el **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones, que manejan la red y las órdenes técnicas), el **GIS** (*Geographic Information System*, sistema de información geográfica: los mapas de la red) y los de cobranza, contact center y cuadrillas de campo. Las interfaces son **APIs** (*Application Programming Interfaces*, interfaces de programación: la forma en que un programa le pide algo a otro). También cuántos clientes y servicios activos hay, y qué valores tienen hoy el **ARPU** (*Average Revenue Per User*, ingreso medio por usuario), el margen, el **churn** (*churn*, la tasa de clientes que se dan de baja) y los pedidos fallidos, por segmento. Se arma el árbol de ingresos del capítulo 2, se fija la **línea base** (*baseline*, el valor de cada indicador antes de empezar, contra el que se compara todo) y se elige la primera cohorte. Se designa un dueño de cada fuente de datos. Se aprueba cuando las fuentes y sus dueños están identificados.

**Días 16 a 30: plataforma mínima.** Se levanta lo que los cinco agentes van a compartir en su versión más pequeña: el ingreso con identidad única, la puerta de herramientas, el motor de políticas, una vista mínima del cliente, el registro de instrucciones versionadas y el panel de trazas (capítulos 9 a 11). Se prueba con un único camino: lectura segura de punta a punta, desde un usuario válido hasta un dato del CRM, con permisos y registro.

**Días 31 a 45: retención en sombra.** Aquí aparece el **modo sombra** (*shadow mode*): el agente corre sobre casos reales, arma el contexto y propone una acción, pero no la ejecuta ni se la muestra a nadie que decida con ella. Después se compara lo que el agente habría hecho con lo que las personas hicieron y se miran las diferencias. Es la prueba más barata que existe: cuesta lo que cuesta correr el agente, y no daña a ningún cliente. Cuando las recomendaciones son correctas y auditables, pasa a **copiloto** (*copilot*, el agente sugiere y la persona decide): Lucía y otras agentes de la cola de Fibra Ejemplo en Contacto Uno ven la sugerencia y deciden (nivel L1).

**Días 46 a 60: venta guiada.** El cerrador de ventas entra con cobertura, catálogo y cotización. El criterio es muy concreto: cero cotizaciones con precios o coberturas inventados. Las órdenes todavía son simuladas, y se prueba la detección de duplicados.

**Días 61 a 75: escrituras supervisadas.** Por primera vez los agentes escriben en el entorno piloto: crean casos y órdenes reales, pero cada escritura pasa por una aprobación humana (nivel L2), con idempotencia y verificación después. Se instrumenta el **grupo de control**: la asignación al azar de quién recibe al agente y quién no. El criterio es tajante: cero escrituras no autorizadas.

**Días 76 a 90: experimento y decisión.** Pilotos con tráfico limitado, una lectura preliminar de los resultados y el comité de **ir o no ir** (*go/no-go*): continuar, ajustar o detener. La salida es un informe de noventa días con los resultados, la incertidumbre, los riesgos y la recomendación.

El recuadro naranja de la figura recoge una advertencia honesta. Si el grupo de control empieza hacia el día 61 y lo que se quiere medir es quién sigue siendo cliente a los 90 días, esa primera cohorte no cumple 90 días antes del día 150. Al día 90 se decide con una **lectura preliminar**, que dice hacia dónde apunta el efecto pero todavía no lo confirma (capítulo 13). Por eso la decisión del día 90 no es «aprobar todo», sino «seguir midiendo y liberar por etapas». Aun con la lectura completa, un experimento de 1.600 tratados y 400 de control que muestre 9 % de bajas frente a 12 % es prometedor pero no prueba el efecto (el intervalo incluye el cero y la potencia es de apenas un 39 %): la decisión correcta es ampliar el piloto, con unos 1.600 clientes por grupo, y condicionar la escala a confirmarlo (capítulo 13).

## Los meses 4 a 12: escalar lo que se ganó y sumar lo que sigue

Pasado el día 90 el programa se mueve por resultados, no por fechas. El comité mira lo logrado y libera el siguiente paso.

*Diagrama: **La hoja de ruta de doce meses.** Una fila por agente y una por la plataforma y la medición. Las barras rosadas son el piloto o el diseño; las azules, la escala o la ejecución acotada; las blancas, la operación estable; las verdes, la plataforma. La retención y la venta empiezan en los primeros tres meses; la siguiente mejor oferta se diseña en los meses 4 a 6; la recuperación de activaciones y el aseguramiento de ingresos empiezan en el mes 7. Las líneas naranjas marcan tres revisiones: el día 90, el mes 6 y el mes 9.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html#17-diagrama-2))

- **Meses 4 a 6: escalar retención y venta, y diseñar la siguiente mejor oferta.** Si la lectura de 90 días confirma un efecto, los dos primeros agentes pasan de la fracción de tráfico del piloto a más clientes y más canales. En paralelo se construye y se despliega la siguiente mejor oferta, que se apoya en las mismas piezas. El criterio es un aumento medible de la contribución.
- **Meses 7 a 9: recuperación de activaciones y aseguramiento de ingresos, en los niveles L0 a L2.** Llegan después por una razón práctica: necesitan que los estados de los pedidos, sus dueños y sus eventos estén bien documentados (capítulo 8), y eso lleva trabajo. Empiezan leyendo, después recomiendan y luego ejecutan con aprobación. El criterio: menos pedidos atascados y hallazgos financieramente validados por Finanzas.
- **Meses 10 a 12: automatización acotada, optimización de costos y operación estable.** Algunas acciones de bajo riesgo y reversibles, como un recordatorio o un reintento inocuo, pasan a ejecución automática acotada (nivel L3). Se reduce el costo por interacción (capítulo 16) y se revisa la recuperación proyectada.

La regla que atraviesa todo el calendario está en el patrón del capítulo: **cada agente nuevo y cada paso de autonomía se ganan con resultados verificados en el paso anterior.** El orden de los agentes que muestra la figura es una hipótesis previa y puede cambiar después del descubrimiento, como se ve más adelante con el puntaje de priorización.

## Las dependencias críticas: lo que bloquea sin hacer ruido

> **Imagínalo así.** Antes de abrir el restaurante hay que tener gas, agua, luz y permiso de la municipalidad. Un cocinero genial no sirve si no hay gas. Las dependencias de un programa de agentes son esas conexiones: no se ven en la demostración, pero cuando faltan, nada funciona.

La figura cruza ocho dependencias con los cinco agentes. Un círculo lleno dice que esa dependencia **bloquea** al agente hasta que se resuelva; uno vacío, que lo **limita** pero puede avanzar con una salida provisional.

*Diagrama: **Ocho dependencias frente a cinco agentes.** Cada fila es una dependencia y cada columna un agente. El círculo lleno bloquea; el vacío limita. A la derecha, quién responde. Se ve de un vistazo que la falta de grupo de control afecta a los cinco, y que las fichas con huecos en el CRM y el consentimiento afectan a casi todos, y que las integraciones de escritura frenan sobre todo a la venta, a las activaciones y al aseguramiento de ingresos.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html#17-diagrama-3))

| Dependencia | Cómo se nota en Fibra Ejemplo | Cómo se cubre | Quién responde |
|---|---|---|---|
| Sin grupo de control | Hay cifras bonitas, pero nadie puede decir cuánto se debe al agente | Reservar el sorteo del control antes de tratar al primer cliente | Datos y Finanzas |
| Fichas de cliente con huecos en el CRM | El agente le ofrece una baja de plan a alguien que ya la hizo | Una vista mínima del cliente, controles de calidad por campo y una marca de confianza (capítulo 12) | CRM y datos |
| Consentimiento sin gestor central | Se escribe por WhatsApp a quien pidió no recibir mensajes | Un solo servicio que responde «¿se puede contactar por este canal?» para todos los agentes | Legal y CRM |
| BSS sin escritura por API | El pedido que el agente prepara hay que teclearlo a mano | Un adaptador y un flujo con aprobación humana; copiar pantallas no es una interfaz seria | Integración y BSS |
| Catálogo sin dueño ni versión | Se cotiza un plan que ya no existe o con un descuento que nadie autorizó | Catálogo versionado y reglas de oferta que la puerta consulta | Comercial y BSS |
| Acciones repetidas | Un reintento crea dos pedidos y dos cargos | Clave de idempotencia y conciliación diaria contra el BSS | Plataforma |
| Cobertura vieja en el GIS | Se promete fibra en una calle sin red | Comprobar factibilidad y capacidad de la caja antes de prometer | OSS |
| Personal que no confía | Las agentes ignoran la sugerencia y siguen como antes | Copiloto, explicación visible y un botón para corregir | Operaciones |

Dos de ellas tienen más peso del que aparentan. Un BSS sin APIs de escritura obliga a gastar en un adaptador, y eso mueve la partida de integraciones del capítulo 16: si no se sabe antes de empezar, el presupuesto está mal desde el primer día. Y la falta de grupo de control no «retrasa» el retorno: lo hace imposible de demostrar, porque no se puede reconstruir después (capítulo 13).

## El modelo operativo: quién hace qué

Un programa con cinco agentes que tocan clientes, facturas y órdenes no se puede manejar con un chat de aficionados. Necesita cuatro piezas con papeles distintos, que Fibra Ejemplo organiza así:

*Diagrama: **El modelo operativo.** Arriba, el comité de dirección, que se reúne cada mes y decide la inversión por evidencia. Debajo, tres bloques que le responden: los dueños de producto (uno por proceso), la plataforma central (con los servicios comunes) y la operación humana (los supervisores y las agentes que usan los agentes de IA). Abajo, lo que sostienen los tres: los cinco agentes sobre una sola plataforma.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html#17-diagrama-4))

- **El comité de dirección** se reúne una vez al mes. Lo integran Ciro (ingresos), Fernando (tecnología), Irene (riesgo), la gerencia de finanzas, legal y operaciones. Decide la inversión por evidencia: no «cuánto invertir», sino «qué se aprueba, con qué resultados ya verificados».
- **Los dueños de producto** son uno por proceso: retención, ventas, monetización (la siguiente mejor oferta), activación y aseguramiento de ingresos. Cada uno responde por su métrica y por las reglas de su proceso. En el **MVP** (*Minimum Viable Product*, producto mínimo viable: la etapa de los primeros noventa días), Ciro cubre retención y ventas.
- **La plataforma central** reúne la ingeniería de agentes, la integración (Nicolás Mena con el CRM), los datos y los modelos (Victoria Solís), la arquitectura (Silvana), la calidad y operación, y la seguridad (Irene). Su razón de ser es evitar cinco arquitecturas independientes (capítulo 1): lo que sirve a todos se construye una sola vez.
- **La operación humana** son las personas que usan los agentes y atienden lo que ellos no deben decidir: Mónica y los demás supervisores de Contacto Uno, las agentes como Lucía, y el equipo de Finanzas que revisa los hallazgos. Los supervisores revisan los casos difíciles, los resultados no concluyentes, las decisiones de margen y las excepciones.

## Quién decide qué: la matriz de responsabilidades

Cuando algo sale mal, la primera pregunta es «¿quién decidió esto?». Una **matriz de responsabilidades** (*RACI*, por las cuatro letras: *Responsible*, *Accountable*, *Consulted*, *Informed*) deja la respuesta por escrito antes de que haga falta. En cada decisión hay:

- **R**, quien la **ejecuta** (*responsible*, responsable de hacerla);
- **A**, quien **responde por ella** y tiene la última palabra (*accountable*): hay uno solo por decisión, y si hay dos, en realidad no hay ninguno;
- **C**, a quienes se **consulta** antes (*consulted*);
- **I**, a quienes se **informa** después (*informed*).

| Decisión | A: responde | R: ejecuta | C: se consulta | I: se informa |
|---|---|---|---|---|
| Política comercial (topes, elegibilidad, ofertas) | Ciro, gerente comercial | Dueño de producto del proceso y catálogo | Gerencia de finanzas, legal, Mariana (consentimiento) | Mónica y los supervisores |
| Integración con CRM, BSS y OSS | Fernando, tecnología | Nicolás y el dueño de cada sistema | Silvana, Irene | Ciro |
| Calidad del modelo | Fernando (hasta nombrar a un responsable de datos e IA) | Victoria y el equipo de ingeniería | El dueño de producto | Irene |
| Acciones de alto impacto (L2 y superiores) | El dueño del sistema afectado | El aprobador designado (en retención, Mónica) | Irene, legal | Ciro |
| Reconocimiento de beneficios | La gerencia de finanzas | Control de gestión | Ciro y los dueños de producto | El comité |

Fíjate en la última fila. Quien **responde por los beneficios** no es quien los promete. Ciro es el dueño de los ingresos, pero la cifra que se reconoce como beneficio la aprueba la gerencia de finanzas (capítulo 2): así se evita que el programa se califique a sí mismo. Y en la fila de política comercial, quien responde es Ciro, pero a Mariana Lozano, la jefa de marketing, se la consulta siempre por el consentimiento de los canales (capítulo 3).

## La gestión del cambio: que Lucía use lo que le recomiendan

> **Imagínalo así.** Cuando llega un compañero nuevo muy capaz, nadie le entrega las llaves el primer día. Se sienta al lado, mira cómo trabaja el equipo, hace preguntas y propone. A las semanas se le encargan cosas pequeñas, y con la confianza que gana, cosas más grandes. Con un agente de IA pasa lo mismo: si llega mandando, las personas lo bordean; si llega como compañero que ayuda, lo usan.

Un programa se puede cumplir técnicamente y fracasar porque nadie lo usa. Por eso la adopción se diseña desde el principio, no al final:

1. **Copiloto primero.** Los primeros usuarios, Lucía y las demás agentes de la cola, ven la recomendación y deciden. El agente no actúa solo hasta que haya evidencia de que acierta.
2. **Evidencia visible.** Cada recomendación muestra por qué: los datos del cliente que usó y la regla que aplicó. Una recomendación sin razón se rechaza con razón.
3. **Corrección humana.** Una agente puede decir «no estoy de acuerdo» y esa corrección se usa: entra a la muestra del bucle de calidad (capítulo 15). Que la gente vea que sus correcciones cambian al agente es lo que más confianza genera.
4. **Guías de escalamiento.** Qué hacer cuando el agente se equivoca o cuando el cliente pide hablar con una persona, y a quién llamar.
5. **Líderes entrenados.** Mónica y los demás supervisores aprenden primero y acompañan después a sus equipos.
6. **Retirar lo viejo, después.** Los pasos del proceso anterior que el agente reemplaza se quitan solo cuando el flujo automático ya demostró funcionar, no antes.

La adopción se mide con indicadores que reflejan **uso con criterio y resultados**, no con volumen de uso:

| Indicador útil | Por qué sirve |
|---|---|
| Porcentaje de casos elegibles atendidos con el flujo nuevo | Mide si el flujo se usa donde corresponde |
| Porcentaje de recomendaciones aceptadas **con criterio** | Una aceptación del 100 % sospecha de obediencia ciega; un rechazo del 100 %, de desconfianza |
| Porcentaje completado sin retrabajo | Mide si el flujo ahorra trabajo en lugar de crearlo |
| Tiempo de capacitación | Mide si se puede escalar a más equipos |

Lo que no se usa como indicador estratégico es el número de sesiones o de consultas al agente: sube con la curiosidad y baja con la rutina, y no dice nada del valor. La adopción a fondo, con su escalera, está en [«Adopción de IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/temario.html).

## El tablero ejecutivo de una página y las tres decisiones que se piden

El comité no puede leer cuarenta gráficos en una reunión. Necesita **una página** con ocho bloques, cada uno con un semáforo contra un umbral acordado de antemano. El equipo del programa la actualiza y la mira cada semana; el comité la revisa en su reunión mensual, con la misma página:

*Diagrama: **El tablero del comité en una página.** Ocho bloques en dos filas: la contribución incremental neta validada por Finanzas, la retención, la adquisición, la monetización, la activación, el aseguramiento de ingresos, los riesgos y el costo unitario con la recuperación. Cada uno lleva un valor, su meta y su grupo de control. Los de monetización, activación y aseguramiento aparecen en gris porque todavía no están activos. Abajo, el recuadro de las tres decisiones que se piden.* ([ver el diagrama](https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html#17-diagrama-5))

1. **Contribución neta:** cuánto dinero extra dejó el programa una vez restado todo lo que costó. Finanzas valida la cifra y se compara con la meta y con el grupo de control.
2. **Retención:** el margen que se protegió gracias al agente, no cuántos clientes se llamaron.
3. **Adquisición:** las altas que se activaron y que no habrían llegado sin el agente, con lo que costó conseguir cada una.
4. **Monetización:** lo que dejaron las ofertas de mejora de plan, restando las que se revirtieron.
5. **Activación:** los pedidos atascados que se destrabaron y cuántos días antes empezó a facturar cada uno.
6. **Aseguramiento de ingresos:** el dinero que se corrigió, se confirmó y se cobró de verdad.
7. **Riesgos:** escrituras sin autorización, quejas, reglas violadas y errores graves.
8. **Costo y retorno:** lo que se gasta en modelos, mensajería y revisión, el costo de cada resultado y si la recuperación va más rápida o más lenta que lo previsto.

Un tablero que se actualiza cada semana corre un riesgo: **convertir ruido en decisiones**. Con unos pocos días de datos, un indicador de retención sube y baja por el azar, y un semáforo que cambia de color con cada lectura entrena al comité a reaccionar. El semáforo no pasa a verde porque una lectura salió bien: pasa a verde cuando el resultado cae dentro de lo previsto **con evidencia suficiente**. Mientras la muestra es pequeña, lo honesto es el amarillo con el texto «no concluyente».

La otra disciplina es el tope: **como máximo tres decisiones concretas** que se le piden al comité cada vez. Si son diez, no se decide ninguna. Son del tipo «aprobar la ampliación al canal de WhatsApp», «subir de nivel esta acción con esta evidencia» o «liberar el presupuesto del siguiente tramo».

Pasa las semanas del piloto y mira cómo cambia cada bloque, y qué decisiones aparecen según lo que pase.

> **Laboratorio interactivo: El tablero del comité**
>
> Avanza las semanas del piloto de noventa días y elige qué pasa: que todo vaya según lo previsto, que el CRM traiga datos con retraso o que ocurra una escritura sin autorización. Mira cómo cambian el semáforo de cada bloque, cuándo se enciende cada medición y qué tres decisiones se le piden al comité.
>
> Datos de ejemplo del curso. La retención empieza a medirse en la semana 9, con 1.600 clientes tratados y 400 de control; el semáforo no pasa a verde con una lectura de pocas semanas.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html#17-lab-2

## Puntaje de priorización, definición de terminado y preguntas de descubrimiento

**El puntaje de priorización.** El orden de los cinco agentes que se ha usado a lo largo del curso es una hipótesis. Para ponerla a prueba se le asigna un puntaje de 0 a 5 a cada agente en cinco criterios, y se pondera:

**puntaje = 0,35 × potencial económico + 0,20 × factibilidad técnica + 0,20 × tiempo a valor + 0,15 × calidad de datos + 0,10 × riesgo controlable**

El último criterio se califica de modo que 5 significa «riesgo fácil de controlar», para que todos los criterios sumen en el mismo sentido. Los pesos son un punto de partida que el comité ajusta. Con los puntajes de ejemplo del curso, el resultado es este:

| Agente | Potencial | Factibilidad | Tiempo a valor | Datos | Riesgo | Puntaje |
|---|---|---|---|---|---|---|
| Retención | 4,5 | 4,0 | 4,0 | 3,5 | 4,0 | 4,10 |
| Ventas | 4,0 | 3,5 | 3,5 | 3,0 | 3,5 | 3,60 |
| Siguiente mejor oferta | 3,8 | 3,5 | 3,5 | 3,5 | 3,0 | 3,56 |
| Activaciones | 2,5 | 2,0 | 2,5 | 2,1 | 4,0 | 2,49 |
| Aseguramiento de ingresos | 2,0 | 2,5 | 2,0 | 2,4 | 3,0 | 2,26 |

Ventas y siguiente mejor oferta quedan a cuatro centésimas una de otra, mientras que las dos últimas están lejos de las tres primeras. Eso es lo que el puntaje enseña: el orden entre ventas y siguiente mejor oferta depende de los pesos, y la separación entre los dos grupos casi no. Mueve los pesos y mira cuándo cambia.

> **Laboratorio interactivo: Prioriza el portafolio**
>
> Mueve el peso de cada criterio, o prueba los cuatro escenarios predefinidos. Mira cómo cambia el orden de los cinco agentes, cuánto aporta cada criterio a la barra de cada uno y cuándo el orden deja de coincidir con la hipótesis del plan.
>
> Los puntajes de 0 a 5 de cada agente son una hipótesis de ejemplo del curso; en la vida real los asigna el comité después del descubrimiento. Los pesos se normalizan para sumar 100 %.
>
> Se usa en la página: https://aaramirez.github.io/agentes-de-ia-para-operadores/17-hoja-de-ruta-y-organizacion.html#17-lab-1

El puntaje ordena, pero no decide solo. Un agente con puntaje medio puede quedar atrás porque su dependencia aún no está resuelta (la figura de dependencias), y uno con puntaje alto puede esperar porque su dueño de producto todavía no existe. El comité usa el puntaje como argumento, no como veredicto.

### Práctica (en la terminal): Prueba cuánto aguanta el orden de prioridad

Vas a correr un pequeño programa de Python, sin bibliotecas externas, que calcula el puntaje de los cinco agentes y baja poco a poco el peso del potencial económico para ver cuándo cambia el orden. Necesitas Python 3.9 o más reciente.

Guarda este código en un archivo llamado `prioridad.py`:

```
# Puntaje de priorizacion: puntajes de 0 a 5 que el comite asigna a cada agente
PESOS = {"potencial": 0.35, "factibilidad": 0.20, "tiempo": 0.20, "datos": 0.15, "riesgo": 0.10}
AGENTES = {
    "retencion":    {"potencial": 4.5, "factibilidad": 4.0, "tiempo": 4.0, "datos": 3.5, "riesgo": 4.0},
    "ventas":       {"potencial": 4.0, "factibilidad": 3.5, "tiempo": 3.5, "datos": 3.0, "riesgo": 3.5},
    "oferta":       {"potencial": 3.8, "factibilidad": 3.5, "tiempo": 3.5, "datos": 3.5, "riesgo": 3.0},
    "activaciones": {"potencial": 2.5, "factibilidad": 2.0, "tiempo": 2.5, "datos": 2.1, "riesgo": 4.0},
    "ingresos":     {"potencial": 2.0, "factibilidad": 2.5, "tiempo": 2.0, "datos": 2.4, "riesgo": 3.0},
}

def puntaje(a, pesos):
    return sum(pesos[k] * a[k] for k in pesos)

def orden(pesos):
    return sorted(AGENTES, key=lambda n: -puntaje(AGENTES[n], pesos))

print("Pesos del plan:", PESOS, "suman", round(sum(PESOS.values()), 2))
for n in orden(PESOS):
    print(f"{n:13s} {puntaje(AGENTES[n], PESOS):.2f}")

# Cuanto hay que bajar el peso del potencial para que cambie el orden?
base = orden(PESOS)
for nuevo in [0.35, 0.30, 0.25, 0.20, 0.15, 0.10]:
    resto = (1 - nuevo) / (1 - PESOS["potencial"])
    p = {k: (nuevo if k == "potencial" else v * resto) for k, v in PESOS.items()}
    marca = "  <- cambia" if orden(p) != base else ""
    print(f"potencial {nuevo:.2f}: {' > '.join(orden(p))}{marca}")
```

```
# Windows
python prioridad.py

# macOS y Linux
python3 prioridad.py
```

1. Comprueba que el puntaje de retención sea 4,10 y el de ventas, 3,60.
2. Mira en qué peso del potencial las posiciones de ventas y de la siguiente mejor oferta se intercambian.
3. Cambia el puntaje de «datos» de ventas de 3,0 a 4,0 (como si el CRM mejorara) y vuelve a correr.
4. Agrega una sexta fila con un agente inventado y mira dónde queda.

**Qué observar:** el primer lugar no se mueve nunca, y el segundo y el tercero se intercambian con solo bajar el peso del potencial a 0,15: el orden depende de qué valora el comité. Una mejora de datos en ventas puede sostener su posición mejor que cualquier cambio en los pesos. Por eso, en comité, conviene discutir **antes** qué pesa más y no después de ver el resultado.

**La definición de terminado.** Un agente no está «terminado» cuando funciona en una demostración. En Fibra Ejemplo se da por terminado cuando cumple ocho condiciones, en cuatro grupos de dos. Los ejemplos son del guardián de la retención:

| Grupo | Las dos condiciones | Cómo se ve con el guardián |
|---|---|---|
| Acuerdo | El resultado de negocio y su indicador en dinero están aprobados; las fuentes de datos y los permisos están verificados | Ciro firmó «bajas evitadas a 90 días» y Nicolás confirmó qué campos del CRM puede leer |
| Construcción | El flujo, las herramientas, los errores y las reversas están documentados; seguridad, auditoría, aprobación y privacidad están validadas | Cada paso tiene su plano y Irene firmó el modelo de amenazas (capítulo 14) |
| Prueba y medición | La suite de evaluación (funcional, adversarial y de regresión) está aprobada (capítulo 15); el grupo de control, la línea base y la forma de medir están definidos | Los casos críticos pasan y el sorteo de 80/20 está listo (capítulo 13) |
| Operación | El **manual de operación** (*runbook*), el dueño y la reversa están publicados; Finanzas revisó los primeros resultados y la decisión de escalar tiene su justificación | Mónica sabe qué hacer cuando el agente se equivoca y Finanzas validó la primera lectura |

Las dos últimas condiciones son las que más se olvidan.

**Las preguntas de descubrimiento.** Antes de comprometer el presupuesto conviene averiguar unas diez cosas. Estas nueve son las que más mueven el costo y el calendario:

| Qué hay que averiguar | Qué cambia según la respuesta |
|---|---|
| ¿Cuáles de los sistemas se pueden leer y escribir por API, o publican eventos? | Cada «no» es un adaptador por construir; un BSS cerrado retrasa la venta guiada |
| ¿Cuánto valen hoy el ARPU, el margen, el churn voluntario y los pedidos fallidos, por segmento? | Son la línea base: sin ellos no hay con qué comparar |
| ¿Cuántas consultas de cobertura entran al mes y cuántas llegan a la primera factura? | Muestra en qué etapa se cae el embudo y dónde puede ayudar el agente de ventas |
| ¿Cuántas instalaciones por semana aguantan las cuadrillas y cuántos equipos hay en bodega? | Si la agenda de técnicos está llena, vender más solo mueve el cuello de botella |
| ¿Quién es dueño del catálogo y hasta dónde puede llegar una promoción? | Define las reglas de oferta que la puerta aplicará |
| ¿Qué consentimiento tiene cada cliente por canal y qué dice la regulación local? | Decide por dónde puede escribir cada agente |
| ¿Existe una vista única del cliente, un **bus de eventos** (*event bus*, el canal por el que los sistemas se avisan de lo que ocurre), un **almacén de variables** (*feature store*, donde se guardan calculados los datos que usan los modelos) o alguna herramienta de experimentación? | Si faltan, hay que construirlos antes de los modelos y del experimento |
| ¿Cuánto cuestan hoy la mensajería, la voz, los modelos y la revisión humana? | Son las partidas variables del capítulo 16 |
| ¿Qué parte de los trámites exige a una persona por ley, por contrato o por costumbre? | Marca el techo de autonomía de cada proceso |

> **Un caso real.** Un operador FTTH de la región empezó su programa por el agente que más prometía en la presentación, el de recuperación de pedidos atascados, y no por el de retención. A las seis semanas descubrió que los estados de los pedidos no estaban documentados: «instalado» significaba una cosa en el sistema de órdenes y otra en el de facturación. El agente no podía distinguir un pedido atascado de uno en curso. Volvieron al inicio, dedicaron un mes a definir estados, dueños y eventos, y recién entonces el agente funcionó. La lección que dejaron escrita: el orden de los agentes lo define el descubrimiento, no el entusiasmo, y lo que parece un agente demorado muchas veces es una dependencia sin resolver.

> **En la práctica.** Antes de cada reunión del comité, revisa tu tablero con tres preguntas. ¿Hay algún semáforo en verde con una muestra tan pequeña que debería estar en amarillo? ¿Las decisiones que se piden son tres o menos, y cada una dice quién la toma? ¿Alguien de Finanzas validó el número de la primera fila? Si la respuesta a cualquiera es «no», el tablero todavía no está listo para el comité.

### Pruébate

- **¿Por qué el grupo de control del piloto empieza hacia el día 61 y no antes, y qué consecuencia tiene para la decisión del día 90?**
  Respuesta: Porque hasta ese momento el agente solo lee o recomienda en sombra; recién con las escrituras supervisadas hay clientes tratados. Como una cohorte tarda 90 días en medirse, al día 90 solo hay una lectura preliminar y la decisión es seguir midiendo, no aprobar todo.
- **¿Qué es el modo sombra y por qué es la prueba más barata?**
  Respuesta: El agente corre sobre casos reales y propone una acción sin ejecutarla ni mostrársela a quien decide; se compara con lo que hicieron las personas, y no puede dañar a ningún cliente.
- **¿Por qué las activaciones y el aseguramiento de ingresos llegan hacia el mes 7?**
  Respuesta: Necesitan estados, dueños y eventos de los pedidos bien documentados, y eso lleva trabajo antes de que un agente pueda leerlos con seguridad.
- **En una matriz RACI, ¿cuántas A puede haber en una decisión y por qué?**
  Respuesta: Una sola: quien responde y tiene la última palabra. Con dos, nadie responde.
- **¿Por qué el beneficio lo reconoce la gerencia de finanzas y no el dueño de los ingresos?**
  Respuesta: Para que el programa no se califique a sí mismo: la cifra que cuenta es la validada por una función independiente.
- **¿Qué indicador de adopción es engañoso y cuál es útil?**
  Respuesta: El número de sesiones o consultas es engañoso, porque sube con la curiosidad; el porcentaje de recomendaciones aceptadas con criterio y de casos completados sin retrabajo es útil.
- **¿Por qué un semáforo no pasa a verde con una lectura corta?**
  Respuesta: Porque con pocos datos el azar mueve el indicador; verde significa resultado dentro de lo previsto con evidencia suficiente, y mientras tanto es amarillo y «no concluyente».

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué eventos y qué roles define Scrum alrededor de un sprint, y para qué sirve cada uno?
   Pista: busca «Scrum Guide sprint planning daily review retrospective».
2. ¿Qué variantes tiene la matriz RACI (RASCI, DACI, RAPID) y cuándo conviene cada una?
   Pista: busca «RACI vs DACI vs RAPID».
3. ¿Qué es el modelo ADKAR de gestión del cambio y cuáles son sus cinco pasos?
   Pista: busca «ADKAR Prosci modelo».
4. ¿Cómo se normaliza una escala cuando los criterios están en unidades distintas (mín-máx, puntaje z)?
   Pista: busca «normalización min-max vs z-score».
5. ¿Qué secciones y qué tipo de pasos tiene un buen manual de operación, y quién lo mantiene al día?
   Pista: busca «runbook SRE contenido».

### Para saber más

- [Gestión por resultados: el piloto de 90 días](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html) · curso
- [Gestión por resultados: la adopción que se mide](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html) · curso
- [Adopción de IA en la empresa (temario del curso)](https://aaramirez.github.io/adopcion-de-ia/temario.html) · curso
- [Tableros de indicadores: principios de diseño](https://aaramirez.github.io/tableros-de-indicadores/temario.html) · curso
- [La guía de Scrum (inglés, versión en español disponible)](https://scrumguides.org/scrum-guide.html) · lectura
- [Matriz de asignación de responsabilidades (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix) · lectura
