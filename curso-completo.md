# Agentes de IA para crecer un operador

> Cómo un operador de fibra usa agentes de IA para crecer con rentabilidad: un portafolio de cinco agentes (retención, venta, siguiente mejor oferta, recuperación de activaciones y aseguramiento de ingresos) sobre una plataforma compartida, con el motor de decisión comercial, los contratos con CRM, BSS y OSS, los modelos de churn y de uplift, los experimentos con grupo de control, la autonomía gobernada, la economía del programa y la hoja de ruta de doce meses.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/agentes-de-ia-para-operadores/

---

# Tabla de contenido

*Los 17 capítulos con sus secciones y sus laboratorios. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/agentes-de-ia-para-operadores/temario.html.

## Parte 1 · El programa y su valor

Por qué cinco agentes sobre una plataforma y no cinco bots, cómo se conecta cada uno con el dinero y quién decide qué se le ofrece a cada cliente.

### 01. De cinco bots sueltos a un portafolio de agentes

Los cinco lugares donde un operador pierde dinero, el agente que ataca cada uno y por qué se construyen sobre una sola plataforma.

- Las cinco fugas del crecimiento: bajas evitables, ventas que no se instalan, mejoras no ofrecidas, pedidos atascados e ingresos no cobrados
- Qué es un agente de IA (*AI agent*) en un operador y en qué se diferencia de un chatbot y de una campaña
- El portafolio: guardián de la retención, cerrador de ventas de fibra, siguiente mejor oferta, recuperación de activaciones y aseguramiento de ingresos
- La regla de oro: la IA interpreta, recomienda y coordina; las reglas y los sistemas de registro validan y ejecutan
- Administrar resultados, no actividades: por qué más mensajes, tickets o llamadas no prueban nada
- Por qué una plataforma compartida y no cinco arquitecturas: identidad, contexto, herramientas, políticas y evaluación una sola vez
- Las decisiones que Fibra Ejemplo pide a su comité: qué agentes primero, un dueño por resultado y un grupo de control por agente

**Laboratorios**

- Mapa de fugas: elige una fuga de Fibra Ejemplo, mira dónde se escapa el dinero en el camino del cliente y qué agente la ataca
- Cinco bots o una plataforma: suma agentes y mira cómo crecen las integraciones, los permisos y los costos en cada modelo

**Lo que te llevas:** Una capacidad empresarial de agentes, reutilizable, en lugar de cinco bots que no se hablan.

### 02. El árbol de resultados del operador: del agente a la contribución

Cómo cada agente mueve una rama del árbol de contribución económica, las fórmulas que se usan siempre igual y las trampas de la doble contabilización.

- La contribución económica recurrente y sus ramas: más margen, menos ingresos no realizados, ingresos recuperados y menor costo por resultado
- Las fórmulas que no se discuten: ingreso recurrente mensual (*MRR*), ingreso medio por usuario (*ARPU*), altas netas (*net adds*) y margen incremental
- Costo de adquisición (*CAC*) incremental y costo por retención efectiva
- El escenario de Fibra Ejemplo: cuánto vale bajar el churn una décima de punto, cohorte por cohorte
- Por qué no se multiplica por doce: cohortes, reemplazo y supervivencia
- La doble contabilización: el cliente retenido que además sube de plan y la primera factura adelantada
- Finanzas aprueba la metodología: ingreso reconocido, margen, cobro y capital de trabajo no son lo mismo

**Laboratorios**

- Árbol vivo: mueve el churn, la conversión, el ARPU o el fallout y mira propagarse el cambio hasta la contribución mensual
- Cohortes, no multiplicaciones: compara la cuenta ingenua por doce con la curva de supervivencia de los clientes retenidos
- Detector de doble conteo: asigna beneficios a cada agente y mira cuáles se solapan

**Lo que te llevas:** Cada agente se justifica con una rama del árbol y una fórmula que Finanzas aprueba antes del piloto.

### 03. Segmentar y decidir: el motor de decisión comercial

Los segmentos que importan y los seis pasos con que el operador decide qué acción ofrecer, a quién, con qué descuento y por qué canal.

- Segmentar para decidir: tecnología, zona y OLT, ARPU, margen, antigüedad, contrato, incidencias, satisfacción, mora y canal preferido
- Los segmentos de acción: alto riesgo y alto valor, prospectos con cobertura, capacidad insuficiente, órdenes frágiles y cuentas con diferencias de facturación
- Paso 1: elegibilidad legal, técnica y contractual
- Paso 2: primero la necesidad y el problema de servicio del cliente
- Paso 3: el tope de descuento y el margen incremental
- Paso 4: la política de contacto y el consentimiento
- Pasos 5 y 6: elegir la acción por su efecto esperado (*uplift*) y ejecutarla con trazabilidad
- Reglas deterministas frente a recomendación del modelo: qué decide cada uno

**Laboratorios**

- Motor de decisión paso a paso: elige un cliente de Fibra Ejemplo y mira qué acciones sobreviven a cada filtro
- Tope de descuento: mueve el descuento y la permanencia esperada y mira cuándo la retención destruye margen

**Lo que te llevas:** Primero lo que está permitido, después lo que el cliente necesita y al final lo que más valor agrega.

## Parte 2 · Los cinco agentes

Cada agente con su misión, su flujo, sus herramientas, lo que tiene prohibido, sus casos difíciles y los indicadores con que se juzga.

### 04. El guardián de la retención: bajar el churn evitable sin regalar descuentos

El agente que atiende la intención de baja: arma el contexto del cliente, diagnostica la causa, propone la acción permitida y mide la permanencia a 30, 60 y 90 días.

- La misión: menos bajas evitables, sin descuentos innecesarios y sin tapar problemas de calidad
- Los disparadores: intención de cancelar, queja repetida, caída de satisfacción, degradación del servicio, fin de promoción y puntaje de riesgo
- El flujo en nueve pasos, del evento al seguimiento de 90 días
- El contexto de 30 y 90 días: tickets, cortes, calidad del Wi-Fi y de la ONT, facturas, pagos y ofertas anteriores
- Riesgo de baja no es efecto de la oferta: por qué el cliente más riesgoso no siempre es el que más se salva
- Si la causa es técnica, la solución es técnica: visita, cambio de equipo o reparación antes que descuento
- Herramientas mínimas y lo que el agente nunca hace sin autorización: cancelar, condonar deuda o salirse de la política
- Los casos difíciles: identidad no validada, cliente vulnerable, reclamo formal y datos contradictorios

**Laboratorios**

- Copiloto de Lucía: un cliente llama para darse de baja; mira el contexto, el diagnóstico con su confianza y las acciones que propone el agente
- Descuento o visita técnica: cambia la causa de la insatisfacción y mira qué acción recomienda el agente y cuánto margen protege

**Lo que te llevas:** Retener es resolver la causa; el descuento es la última herramienta, no la primera.

### 05. El cerrador de ventas: de la consulta de cobertura al cliente que factura

El agente que convierte interés en altas instaladas, activadas y facturables, sin prometer coberturas, precios ni fechas que los sistemas no confirmaron.

- La misión: altas que facturan, no prospectos ni cotizaciones
- Canales y disparadores: web, app, WhatsApp, llamada, carrito abandonado y una zona nueva que se enciende
- Normalizar la dirección y consultar la cobertura: casas pasadas (*homes passed*), disponibilidad comercial, factibilidad y puerto libre
- Recomendar el plan sin exagerar velocidades y cotizar con impuestos, instalación, promoción y vencimiento
- El pedido en el BSS: contrato aceptado, validación de identidad y antifraude, y sin órdenes duplicadas
- La visita solo con un turno confirmado por la agenda
- Seguir la venta hasta la primera factura y recuperar abandonos dentro del consentimiento
- El caso de Los Robles: la lista de espera de Clara Vargas cuando el barrio por fin tiene red

**Laboratorios**

- Embudo de la venta: mueve la tasa de cada etapa (cobertura, cotización, pedido, instalación, activación, factura) y mira dónde se pierden las altas
- ¿Se puede vender? Elige una dirección de Las Acacias o de Los Robles y mira qué responde cada sistema antes de que el agente prometa algo

**Lo que te llevas:** Cobertura confirmada antes de vender, precio del catálogo y fecha de la agenda: el agente nunca inventa.

### 06. La siguiente mejor oferta: más margen por cliente sin vender de más

El agente que detecta cuándo un cliente necesita más velocidad, un Wi-Fi en malla o un servicio adicional, y que se mide por el margen que causa, no por el ARPU bruto.

- Qué es la siguiente mejor oferta (*Next Best Offer*, NBO) y en qué se diferencia de una campaña masiva
- Las señales: capacidad que no alcanza, Wi-Fi insuficiente, consumo sostenido, mudanza, renovación y llamadas entrantes
- El proceso: contexto, necesidad, catálogo y elegibilidad, margen incremental, frecuencia de contacto, propuesta y verificación
- Los productos de Fibra Ejemplo: subir de 200 a 500, Wi-Fi en malla, IP fija y TV
- Los límites: no subir el plan donde falta capacidad, no vender algo incompatible y no usar datos sensibles para personalizar
- Por qué el ARPU que sube no prueba nada sin un grupo de control
- Reversas, reclamos y devoluciones: el costo escondido de vender de más

**Laboratorios**

- Oferta para cada casa: elige un cliente con su consumo y su diagnóstico de Wi-Fi y mira qué oferta propone el agente y cuál descarta
- ARPU bruto o efecto causal: compara la subida de ARPU de los tratados con la del grupo de control y mira cuánto se le puede atribuir al agente

**Lo que te llevas:** Ofrecer lo que resuelve una necesidad real y medirlo contra quienes no recibieron la oferta.

### 07. La recuperación de activaciones: que ninguna venta muera antes de facturar

El agente que vigila los pedidos entre la venta y la primera factura, encuentra dónde se atascó cada uno y lo destraba con pasos seguros o lo escala.

- La fuga silenciosa: ventas aceptadas que nunca se activan (*fallout*)
- Los disparadores: SLA vencido, estado incompatible, falla de aprovisionamiento, técnico ausente, puerto ocupado, error de inventario y activación sin confirmar en el BSS
- Correlacionar el pedido entre CRM, BSS, OSS y la gestión de campo
- Diagnosticar en modo de solo lectura y proponer el procedimiento (*runbook*)
- Reintentar solo pasos seguros: idempotencia, límite de reintentos y cortacircuitos (*circuit breaker*)
- Bloquear ante una diferencia de inventario y nunca activar el servicio de otra cuenta
- Validar la activación real y la primera factura
- Por qué este agente llega después: primero hay que documentar estados, dueños y eventos

**Laboratorios**

- Tablero de pedidos atascados: filtra por etapa y causa, abre un pedido y mira el diagnóstico y el paso que propone el agente
- Reintentar o escalar: cambia el tipo de falla y el número de intentos y mira cuándo el reintento es seguro y cuándo empeora el problema

**Lo que te llevas:** Una venta termina cuando el cliente factura, y cada paso automático debe poder repetirse sin daño.

### 08. El aseguramiento de ingresos con agentes: cobrar lo legítimo, nada más

El agente que concilia contrato, servicio activo, inventario, promociones y factura, clasifica cada diferencia y propone correcciones que aprueba Finanzas.

- Qué cambia cuando un agente se suma al aseguramiento de ingresos (*revenue assurance*); los controles clásicos están en «BSS»
- Las señales: servicio activo sin cargo, tarifa equivocada, promoción vencida, equipos sin conciliar y facturación suspendida por error
- El proceso: cortes conciliables, comparación, anomalías, clasificación por causa, monto y confianza
- Verificar el derecho a cobrar: no toda diferencia es una deuda válida
- Los dos sentidos del error: Diego Fuentes navega sin factura y Nora Vidal sigue facturada después de la baja
- Separar detectar, aprobar y contabilizar; nada de cargos retroactivos automáticos
- Indicadores honestos: ingreso recuperado y cobrado, falsos positivos, ajustes revertidos y reclamos que se generan

**Laboratorios**

- Conciliador: cruza contratos, servicios activos y facturas de una muestra de Fibra Ejemplo y clasifica las diferencias que aparecen
- Umbral de confianza: mueve el umbral de alerta y mira cuántos hallazgos verdaderos y falsos llegan a la revisión de Finanzas

**Lo que te llevas:** Un hallazgo vale cuando se verifica, se aprueba y se cobra, y también cuando devuelve lo cobrado de más.

## Parte 3 · La arquitectura que comparten

Las capas comunes de los cinco agentes, cómo se hablan con los sistemas de registro y qué contexto recibe cada uno.

### 09. La arquitectura de referencia: siete planos y un patrón

Los planos de experiencia, agentes, inteligencia, decisión, integración, datos y operación, y el patrón que recorre cada acción de un agente.

- Los ocho principios: reutilizar, el sistema de registro manda, separar capacidades, mínimo privilegio, ejecución durable, interoperabilidad, evaluación en producción y evolución gradual
- El plano de experiencia: canales, supervisión humana, autenticación y consentimiento
- El plano agéntico: enrutador, agentes, memoria de sesión con caducidad, puntos de control y compensaciones
- Los planos de inteligencia y de decisión: modelos de lenguaje, modelos predictivos, reglas, precios y aprobaciones
- Los planos de integración, datos y operación
- Por qué un almacén de vectores no es la fuente de verdad
- El patrón: evento, flujo, contexto, decisión, política, herramienta, confirmación, resultado y evaluación
- Qué se reutiliza de la plataforma interna de IA (a fondo en «Plataforma agéntica empresarial»)

**Laboratorios**

- Sigue una acción: elige un agente y una acción (consultar, cotizar, crear un pedido, ajustar una factura) y mira por qué planos pasa y dónde se puede detener
- Quita una pieza: apaga el motor de políticas, la puerta de herramientas o la conciliación y mira qué riesgo aparece

**Lo que te llevas:** Cada acción recorre el mismo camino, y el último paso siempre es confirmar contra el sistema de registro.

### 10. Herramientas, contratos y eventos: cómo un agente toca el CRM, el BSS y el OSS

La puerta de herramientas, el contrato canónico de cada herramienta, los adaptadores, las APIs de TM Forum como referencia y los eventos que se entregan más de una vez.

- La puerta de herramientas (*tool gateway*): autorización por operación y por objeto, cuotas, límites económicos y auditoría
- El contrato canónico de una herramienta: entrada, contexto de ejecución, finalidad, consentimiento y evidencia de la respuesta
- Lo que agrega una herramienta de escritura: clave de idempotencia, aprobación, versión de la política, precondiciones, compensación y recibo
- Las APIs abiertas de TM Forum como referencia para normalizar, no como promesa (a fondo en «Arquitectura de los sistemas de un telco»)
- Los adaptadores propios: GIS, OLT y ONT, ACS, AAA, calidad de experiencia y sistemas heredados
- Un error que se traduce, no que se esconde
- Los eventos del negocio: de `lead.created` a `invoice.reconciled`
- Entrega al menos una vez (*at-least-once*), deduplicación, eventos tardíos y por qué el estado final se confirma en el sistema de registro

**Laboratorios**

- Valida un contrato: edita la llamada de una herramienta y mira qué rechaza la puerta y por qué
- El mismo evento dos veces: reenvía un evento del bus con y sin idempotencia y mira si se duplica el pedido o la factura

**Prácticas**

- Llamar a un simulador de la puerta de herramientas de Fibra Ejemplo en Python, primero con una lectura y después con una escritura sin aprobación

**Lo que te llevas:** El agente nunca habla directo con un sistema: pasa por una puerta que valida, deja recibo y no repite efectos.

### 11. Ingeniería del contexto y coordinación entre agentes

Qué contexto recibe un agente, en qué orden y con qué límites, cómo se versionan sus instrucciones y cómo colaboran varios agentes sin acumular permisos.

- El problema: los agentes comerciales necesitan contexto actual y suficiente, no un volcado de datos personales
- Ingeniería del contexto (*context engineering*) por niveles: identidad y permisos, tarea, datos operativos, evidencia, ejecución y resultados
- La política de ensamblaje: finalidad, fecha, datos estructurados primero, obsolescencia marcada y nunca mezclar cuentas
- Los tickets, correos y documentos son datos, no órdenes: la inyección de instrucciones (*prompt injection*)
- Las instrucciones del sistema y su registro: agente, versión de política y de instrucciones, herramientas permitidas, modelo y evaluaciones
- Coordinar agentes sin conversación libre: contratos explícitos, presupuesto de pasos y caducidad
- El diagnóstico que pide el guardián de la retención: un resultado firmado, no un permiso para tocar la red

**Laboratorios**

- Arma el contexto: elige la tarea y mira qué datos entran, cuáles se recortan por finalidad y cuáles se marcan como viejos
- Un ticket con trampa: lee el contexto que recibe el agente con un ticket que trae instrucciones escondidas y mira qué hace con y sin la política

**Lo que te llevas:** Contexto mínimo, por finalidad y con fecha; las instrucciones que vienen de los datos nunca mandan.

## Parte 4 · Datos, modelos y medición causal

Los datos y los modelos que alimentan a los agentes, y el experimento que demuestra que el resultado es del agente y no del azar.

### 12. Los datos del cliente y los modelos que predicen

El modelo lógico mínimo, las reglas de calidad y frescura, y los cinco modelos predictivos que usan los agentes: churn, propensión, uplift, fallout y anomalías de facturación.

- El modelo lógico mínimo: cliente, cuenta, dirección, servicio, producto, oferta, contrato, pedido, factura, consentimiento, caso del agente y resultado
- Las relaciones difíciles: un cliente con varias cuentas, un domicilio con varias unidades y un pedido comercial que se parte en órdenes técnicas
- Reglas de calidad: unicidad, consistencia temporal, frescura por fuente y contradicciones de precio o cobertura
- Eventos ocurridos frente a eventos recibidos: no contaminar un modelo con el futuro
- Los cinco modelos: churn, propensión, uplift, fallout y anomalías, con su etiqueta y su trampa
- Riesgo, propensión y uplift: tres preguntas distintas sobre el mismo cliente
- Modelos interpretables primero, calibración y rendimiento por segmento (la regresión y los árboles a fondo están en «Aprendizaje automático»)
- El modelo de lenguaje interpreta y coordina; no reemplaza la evaluación estadística

**Laboratorios**

- Cuatro tipos de cliente: ubica clientes según su respuesta con y sin oferta (seguros, perdidos, persuadibles y los que no hay que molestar) y mira a quién elige cada modelo
- Fuga del futuro: entrena un modelo de churn con y sin datos posteriores a la baja y mira cómo se infla su precisión

**Prácticas**

- Calibrar en Python un modelo de churn sobre datos sintéticos de Fibra Ejemplo y comparar la probabilidad predicha con la observada

**Lo que te llevas:** El agente debe tratar al cliente que cambia por la acción, no al que más riesgo tiene.

### 13. Experimentos y atribución: demostrar que el agente causó el resultado

Grupos de control estables, análisis por intención de tratar, tamaño de muestra y el criterio con que se decide escalar o detener un agente.

- Por qué sin grupo de control no hay retorno demostrable
- Aleatorizar por cliente, por prospecto o por zona cuando hay contaminación
- Intención de tratar (*intention-to-treat*, ITT) como análisis principal y el efecto por exposición como secundario
- Tamaño de muestra y potencia: por qué noventa días pueden no alcanzar para un churn pequeño
- Medir después de instalar y de cobrar, con intervalos de confianza
- Las trampas: tratar solo a los fáciles, cambiar los grupos a mitad de camino y medir la exposición mal
- El criterio para escalar: uplift económico positivo, sin incidentes críticos y con costo por resultado menor que el valor atribuible

**Laboratorios**

- Calculadora de potencia: mueve el churn base, el efecto esperado y el tamaño de los grupos y mira cuántos meses hacen falta para ver la diferencia
- Elegir a los fáciles: compara un piloto aleatorio con uno donde el equipo elige a quién tratar y mira cuánto se infla el resultado

**Prácticas**

- Analizar en Python un piloto sintético del guardián de la retención: diferencia entre tratados y control, intervalo de confianza y decisión

**Lo que te llevas:** Un agente escala por evidencia contra un grupo de control, no por la impresión de que funciona.

## Parte 5 · Gobierno, economía y puesta en marcha

Cuánta autonomía tiene cada agente, cómo se prueba y se opera, cuánto cuesta y cómo se pone en marcha en doce meses.

### 14. Niveles de autonomía, permisos por agente y amenazas

Los cinco niveles de autonomía, la política de cada acción de alto riesgo, la matriz de permisos de los cinco agentes y las amenazas con su defensa.

- Los niveles: lectura y explicación, recomendación, ejecución supervisada, ejecución automática acotada y autonomía de alto impacto
- Por qué la autonomía de alto impacto (cambios de red, ajustes financieros masivos) queda fuera del alcance inicial
- La política de una acción de alto riesgo: sujeto, finalidad, alcance, precondiciones, límite financiero, aprobación, idempotencia, verificación y reversa
- La matriz de permisos: quién lee, quién cotiza, quién crea pedidos y quién solo propone
- Autorizar por cliente, cuenta y objeto, no solo por el nombre de la herramienta
- Las amenazas: inyección de instrucciones, fuga de datos, abuso de herramientas, duplicados, ofertas inventadas, suplantación y exfiltración
- Los marcos de referencia: NIST AI RMF y su perfil de IA generativa, y la guía de OWASP para aplicaciones con modelos de lenguaje

**Laboratorios**

- Matriz de permisos: elige un agente y una herramienta y mira si lee, crea, propone o tiene prohibido; luego pide una excepción y mira quién la aprueba
- Sube un nivel: lleva una acción de recomendación a ejecución automática y mira qué controles exige cada nivel

**Lo que te llevas:** Cada nivel de autonomía es una decisión explícita de negocio, seguridad y operación, respaldada por evidencia.

### 15. Evaluar antes de producción y operar con mejora continua

Los casos de prueba de cada agente, las puertas de salida a producción, los objetivos de servicio y el bucle que convierte fallas en mejoras.

- Los casos de prueba: datos ausentes, cliente equivocado, cobertura contradictoria, precio vencido, tiempo agotado, evento duplicado, aprobación denegada y tickets maliciosos
- Recuperar un flujo interrumpido y los resultados que tardan semanas
- Las puertas de salida: políticas, precisión y citas, permisos, idempotencia, observabilidad, pruebas de punta a punta y resultado económico
- Objetivos de servicio (*SLO*) que no se negocian: cero escrituras sin autorización y cero operaciones duplicadas facturables
- Trazas que unen todo: traza, agente, caso, pedido, llamada a herramienta y experimento, con privacidad
- El bucle de calidad: muestras, evaluación, causa, cambio, pruebas, aprobación, despliegue gradual (*canary*) y reversa
- Los registros separados: instrucciones, esquemas de herramientas, evaluaciones, reglas, modelos y flujos (el ciclo completo de mejora está en «Plataforma agéntica empresarial»)

**Laboratorios**

- Banco de pruebas: corre la suite de un agente contra dos versiones y mira qué casos pasan, cuáles fallan y si la versión nueva puede salir
- Despliegue gradual: sube el porcentaje de tráfico de una versión nueva y mira cuándo las alertas obligan a revertir

**Lo que te llevas:** Un agente sale a producción por puertas de evidencia y vuelve atrás sin drama.

### 16. Cuánto cuesta y cuánto debe devolver: la economía del programa

El presupuesto de implementación y de operación, el costo por resultado, la regla simple de viabilidad, el periodo de recuperación y las sensibilidades que se presentan como probabilidad.

- Las partidas: plataforma e integraciones, cada agente, contingencia y lo que no está incluido
- La operación mensual: alojamiento, modelos, mensajería y voz, registros, evaluación, soporte y revisión humana
- El costo unitario: por venta activada, por retención incremental y por pedido recuperado
- La regla simple de viabilidad: cuánta contribución incremental hace falta cada mes para recuperar la inversión
- Periodo de recuperación (*payback*), flujo de caja mensual, valor presente neto (*VAN*) y por qué la regla simple no los reemplaza (a fondo en «Finanzas»)
- Sensibilidades: adopción, elegibles, uplift real, margen, descuentos, costo de voz y de modelos, errores y rampa
- Presentar una distribución y la probabilidad de recuperar la inversión, no una cifra garantizada

**Laboratorios**

- Calculadora de viabilidad: mueve la inversión, el gasto mensual y el plazo objetivo y mira la contribución mínima que debe lograr el programa
- Escenarios: combina uplift, adopción y costo por interacción y mira la distribución del periodo de recuperación

**Lo que te llevas:** El programa se presenta como costo por resultado y probabilidad de recuperarse, nunca como promesa.

### 17. La hoja de ruta de doce meses, el equipo y el tablero del comité

El plan por resultados de doce meses, los sprints del primer piloto de noventa días, las dependencias, el modelo operativo, la gestión del cambio y el tablero de una página.

- Los primeros noventa días, quincena por quincena: inventario, plataforma mínima, retención en modo sombra (*shadow mode*), venta guiada, escrituras supervisadas y experimento
- Los meses 4 a 12: escalar retención y venta, sumar la siguiente mejor oferta, la recuperación de activaciones y el aseguramiento de ingresos
- Las dependencias críticas: datos del CRM, cobertura desactualizada, BSS sin APIs de escritura, catálogo sin gobierno, consentimiento y grupo de control
- El modelo operativo: comité de dirección, un dueño de producto por proceso, plataforma central y supervisores humanos
- Quién decide qué: la matriz de responsabilidades (*RACI*) de la política comercial, la integración, la calidad del modelo y los beneficios
- La gestión del cambio: copiloto primero, evidencia visible, corrección humana e indicadores de adopción que no son número de sesiones
- El tablero ejecutivo de una página y las tres decisiones que se le piden al comité
- Puntaje de priorización, definición de terminado y las preguntas de descubrimiento que cambian el presupuesto

**Laboratorios**

- Prioriza el portafolio: pondera potencial económico, factibilidad, tiempo a valor, calidad de datos y riesgo y mira cómo cambia el orden de los cinco agentes
- El tablero del comité: avanza las semanas del piloto y mira cómo cambian el semáforo, los riesgos y las decisiones que se piden

**Lo que te llevas:** Cada paso de autonomía y cada agente nuevo se ganan con resultados verificados en el paso anterior.
