# Sociedades de corretaje

> Cómo funciona una casa de bolsa por dentro y con qué tecnología: el OMS y el EMS, el protocolo FIX, el motor de calce de la bolsa, los datos de mercado y sus protocolos, la conexión con la bolsa y el depósito, la compensación, la liquidación y la custodia como sistemas, el *back office*, las apps y APIs, la ciberseguridad y la tokenización de valores, junto con las órdenes, el margen, las emisiones, las comisiones y el cumplimiento.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/corretaje/

---

# Tabla de contenido

*Los 20 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/corretaje/temario.html.

## Parte 1 · El mapa

Qué es una casa de bolsa, quiénes más participan en el mercado de valores y qué sistema hace cada trabajo.

### 01. Qué es una casa de bolsa: sus áreas y sus sistemas

El intermediario autorizado entre el inversionista y el mercado: sus funciones, sus áreas y el mapa de sistemas que las sostiene.

- La analogía de la agencia inmobiliaria: nadie compra un edificio en la bolsa sin intermediario
- Corredor, operador por cuenta propia (*dealer*) y asesor: tres papeles distintos
- Cuenta de terceros y cuenta propia: el conflicto de interés de origen
- Las áreas (*front*, *middle* y *back office*) y el sistema que usa cada una
- El mapa de sistemas: canales, OMS, EMS, riesgo, conexión al mercado, *back office*, custodia y contabilidad
- Construir, comprar o alquilar: plataformas propias, de proveedor y en la nube
- La casa de bolsa del curso y su primer cliente

**Laboratorios**

- Mapa de la casa de bolsa: haz clic en cada área y mira qué sistema usa y qué hace en la vida de una orden
- ¿Terceros o propia?: clasifica diez operaciones y mira cuáles crean conflicto de interés y qué control del sistema lo maneja

**Lo que te llevas:** Cada trabajo de la casa de bolsa tiene un sistema detrás; entender el mapa de sistemas es entender la casa de bolsa.

### 02. El mercado de valores como una red de infraestructuras

Emisores, inversionistas, bolsa, cámara, depósito central y regulador: quién es quién y cómo se conectan sus sistemas.

- Para qué existe la bolsa: que las empresas consigan dinero y los ahorristas puedan invertir y salir
- Mercado primario y secundario, y los instrumentos en una línea cada uno (a fondo en Inversiones)
- Bolsa organizada, plataformas alternativas y mercado extrabursátil (OTC)
- Las infraestructuras del mercado: bolsa, cámara de compensación, depósito central de valores y sistema de pagos
- Cómo se conectan: redes privadas, mensajes estándar y horarios de corte
- Los identificadores que todos comparten: ISIN, LEI y códigos de mercado (MIC)
- El regulador de valores, la autorregulación e índices bursátiles en una mirada

**Laboratorios**

- Cadena del mercado: arrastra a cada participante a su lugar y mira qué mensajes intercambian y por dónde viajan el dinero y los títulos
- Índice bursátil: mueve los precios de cinco acciones y mira cómo cambia el índice ponderado por precio y por capitalización

**Prácticas**

- Busca en la API pública y gratuita de OpenFIGI, o en el buscador público de LEI de la GLEIF, una acción y su emisor. Qué observar: cuántos identificadores distintos tiene el mismo título según el mercado donde cotiza, y cuál identifica al emisor y cuál al valor

**Lo que te llevas:** El mercado es una cadena de infraestructuras especializadas que se hablan con identificadores y mensajes estándar: negociar, garantizar, liquidar y custodiar son trabajos distintos.

## Parte 2 · La orden y sus sistemas

Del cliente que abre su cuenta a la orden que sale hacia la bolsa: el OMS, el EMS y el protocolo FIX.

### 03. Abrir la cuenta: identidad digital, perfil e idoneidad

Antes de la primera orden: verificar al cliente en línea, calcular su perfil de inversionista y fondear la cuenta.

- Conozca a su cliente (KYC) y origen de los fondos (a fondo en Cómo funciona un banco)
- La apertura digital: captura del documento, prueba de vida, biometría y firma electrónica
- El perfil del inversionista como un cálculo: preguntas, puntajes y reglas
- El motor de idoneidad: qué productos quedan habilitados para cada perfil
- La cuenta de valores y la cuenta de efectivo: dos saldos en dos sistemas
- Fondear y retirar: integración con los pagos del banco y cuentas a nombre del propio cliente
- Lo que se automatiza y lo que debe revisar una persona

**Laboratorios**

- Cuestionario de perfil: responde como tres inversionistas distintos y mira el puntaje, el perfil que sale y los productos que el motor habilita
- Flujo de apertura: recorre los pasos de la apertura digital, haz fallar la prueba de vida o la lista de sanciones y mira a qué cola de revisión va el caso

**Lo que te llevas:** El perfil del cliente es un dato que el sistema usa en cada orden; sin perfil no hay orden.

### 04. Tipos de orden: a mercado, limitada, *stop* y más

Cómo le dice el cliente a la casa de bolsa qué quiere, a qué precio, por cuánto tiempo y con qué condiciones, y cómo queda eso escrito en los campos de una orden.

- Precio de compra (*bid*), precio de venta (*ask*) y diferencial (*spread*)
- Orden a mercado: rapidez a cualquier precio
- Orden limitada: precio máximo o mínimo, sin garantía de ejecución
- Órdenes *stop* y *stop* limitada: activar una orden cuando el precio llega a un nivel
- Vigencia: del día, hasta cancelar, ejecutar o cancelar, todo o nada
- Lotes, fracciones de acción y monto mínimo
- La orden como registro: lado, cantidad, tipo, precio y vigencia, los mismos campos que viajarán en FIX

**Laboratorios**

- Elige tu orden: con un precio que se mueve, coloca una orden a mercado, una limitada y una *stop*, y mira cuál se ejecuta, cuándo y a qué precio
- El costo del *spread*: compra y vende al instante en una acción líquida y en una poco líquida, y mira cuánto pierdes en cada una

**Lo que te llevas:** Una orden es un precio, una cantidad, una vigencia y unas condiciones; elegir el tipo es elegir entre certeza de precio y certeza de ejecución.

### 05. La ruta de la orden: OMS, EMS y controles previos

El sistema que recibe, valida, enruta y sigue cada orden, el que la ejecuta en el mercado y los controles automáticos que la detienen si algo está mal.

- El sistema de gestión de órdenes (OMS): recibir, validar, enviar y seguir el estado de cada orden
- El sistema de gestión de ejecución (EMS): la pantalla del operador y el acceso a varios mercados
- La máquina de estados de una orden: nueva, aceptada, parcialmente ejecutada, ejecutada, cancelada o rechazada
- Controles antes de enviar: saldo, límites, perfil, precio razonable y dedo gordo (*fat finger*)
- Enrutamiento y mejor ejecución: a qué mercado va la orden y por qué (los algoritmos de ejecución están en *Trading*)
- Ejemplos del mercado: OMS y EMS de proveedor frente a desarrollos propios
- Knight Capital, 2012: un despliegue mal hecho que perdió 440 millones de dólares en 45 minutos
- El OMS a fondo está en OMS, FIX y conexión a bolsa

**Laboratorios**

- Sigue la orden: tócale «comprar» al cliente y mira cada control y cada cambio de estado hasta la confirmación; luego hazla fallar en cada control
- Controles de riesgo previos: ajusta los límites y lanza veinte órdenes con errores, y mira cuáles pasan al mercado

**Lo que te llevas:** Ninguna orden sale sin pasar por controles automáticos; un error sin control se multiplica a la velocidad del mercado.

### 06. El protocolo FIX: el idioma de las órdenes

Cómo se escribe una orden para que la entiendan todas las casas de bolsa, bolsas y gestores del mundo, y cómo se mantiene viva la conversación.

- La analogía del formulario universal: cada casilla con un número y un significado
- Etiqueta=valor: campos, separadores, encabezado, cuerpo y suma de verificación
- Los mensajes que más se usan: nueva orden (35=D), reporte de ejecución (35=8), cancelación y reemplazo
- La capa de sesión: inicio de sesión, latidos (*heartbeats*), números de secuencia y reenvío de lo perdido
- Motores FIX y diccionarios: cómo cada contraparte agrega sus propios campos
- Versiones y parientes: FIX 4.2, 4.4 y 5.0, FIXML y los formatos binarios para baja latencia (SBE, FAST)
- Certificación con la contraparte y el *drop copy*: la copia de cada ejecución para riesgo y *back office*
- FIX a fondo está en OMS, FIX y conexión a bolsa

**Laboratorios**

- Decodificador FIX: pega un mensaje y mira cada etiqueta traducida; cambia un campo y mira cómo cambia la suma de verificación
- Conversación FIX: abre una sesión, envía una orden, corta la conexión a mitad de camino y mira cómo los números de secuencia recuperan los mensajes perdidos

**Prácticas**

- Instala un motor FIX de código abierto (QuickFIX/J o QuickFIX/n) y corre sus ejemplos de cliente y servidor de órdenes en tu computadora. Qué observar: los mensajes de inicio de sesión y de latido en el registro, y el reporte de ejecución que vuelve por cada orden
- Con Python y la biblioteca *simplefix*, arma una orden de compra limitada y decodifica un reporte de ejecución. Qué observar: qué etiquetas son obligatorias y cómo se calcula la etiqueta 10

**Lo que te llevas:** FIX separa la conversación (sesión) del contenido (aplicación): por eso una orden no se pierde aunque se corte la línea.

## Parte 3 · La bolsa por dentro

El motor que cruza las órdenes, la conexión de la casa de bolsa con él y los datos de mercado que salen de él.

### 07. El libro de órdenes y el motor de calce

Dónde esperan las órdenes, qué regla decide quién compra primero y cómo está construido el programa que cruza millones de órdenes al día.

- El libro de órdenes: compras a un lado, ventas al otro, ordenadas por precio
- El calce y la prioridad precio-tiempo: el mejor precio primero, y a igual precio el que llegó antes
- Profundidad y liquidez: cuánto se puede comprar sin mover el precio
- Subastas de apertura y de cierre: un solo precio para muchas órdenes
- Por dentro del motor: secuenciador, libro en memoria, determinismo y réplica en caliente
- Interruptores de volatilidad (*circuit breakers*), bandas de precio y suspensiones
- El *flash crash* del 6 de mayo de 2010: un billón de dólares que desapareció y volvió en minutos

**Laboratorios**

- Motor de calce en vivo: coloca órdenes de compra y venta, mira el calce, la prioridad y cómo se mueve el precio
- Orden grande en libro chico: compra una cantidad creciente y mira cuántos niveles del libro consumes y a qué precio promedio
- Subasta de apertura: acumula órdenes antes de la apertura y mira cómo el motor calcula el precio único

**Lo que te llevas:** El precio no lo pone nadie: sale de un programa determinista que ordena por precio y por llegada.

### 08. Conectarse a la bolsa: *gateways*, sesiones y acceso directo

Por dónde entra la casa de bolsa al mercado, con qué protocolos, con qué límites y qué pruebas hay que pasar antes de enviar la primera orden real.

- La puerta de entrada: *gateways* de órdenes y de datos de la bolsa
- Protocolos de la bolsa: FIX y protocolos nativos binarios (OUCH de Nasdaq como ejemplo público)
- Redes y enlaces: líneas dedicadas, redundancia y centros de datos (las redes a fondo están en Redes de computadoras)
- Límites de mensajes (*throttling*), cancelación automática al desconectarse y otras protecciones del mercado
- Acceso directo al mercado (DMA) y acceso patrocinado: quién responde por las órdenes del cliente
- Ambientes de prueba y certificación con la bolsa y el depósito
- Colocación y latencia en una línea (a fondo en *Trading*)
- La conexión a la bolsa a fondo está en OMS, FIX y conexión a bolsa

**Laboratorios**

- Conexión redundante: corta el enlace principal o el *gateway* y mira cómo se reconecta la sesión y qué órdenes quedan vivas o canceladas
- Límite de mensajes: sube el ritmo de órdenes por segundo y mira cuándo la bolsa empieza a rechazar y qué hace el OMS con la cola

**Lo que te llevas:** Conectarse a un mercado es aceptar sus reglas técnicas: protocolos, límites y certificación, y un plan para cuando el enlace se cae.

### 09. Datos de mercado: protocolos, proveedores y distribución

Cómo salen los precios de la bolsa, cómo viajan, cuánto cuestan y cómo llegan frescos a miles de pantallas.

- Nivel 1, nivel 2 y nivel 3: el mejor precio, el libro por precio o el libro orden por orden
- Flujos de la bolsa: mensajes de alta, ejecución y cancelación por multidifusión (ITCH de Nasdaq como ejemplo público)
- Recuperación: fotos del libro (*snapshots*) y retransmisión cuando se pierde un paquete
- Proveedores y terminales (ejemplos del mercado: Bloomberg, LSEG), normalización y licencias
- Tiempo real, diferido y al cierre: por qué el precio de una página gratuita puede estar quince minutos tarde
- Datos de referencia: ISIN, emisores, calendarios, feriados y eventos corporativos
- Distribuir precios a la app y a la web: *streaming* por WebSocket y conflación

**Laboratorios**

- Reconstruye el libro: recibe un flujo de mensajes de alta, ejecución y cancelación, y mira cómo se arma el libro; pierde un paquete y recupéralo con una foto
- Constructor de velas: recibe operaciones una por una y mira cómo se forman las velas de un minuto y de cinco minutos
- Diferido o en vivo: mira el mismo libro en tiempo real y con quince minutos de retraso, y decide con cada uno

**Prácticas**

- Descarga un archivo de muestra gratuito de ITCH que publica Nasdaq y decodifica con Python sus primeros mensajes. Qué observar: qué tipos de mensaje son más frecuentes y cuántas cancelaciones hay por cada ejecución
- Descarga precios históricos diarios de una acción desde una fuente pública gratuita y grafícalos en una hoja de cálculo o con Python. Qué observar: los días sin operación y la diferencia entre precio de cierre y precio ajustado

**Lo que te llevas:** Un precio siempre trae su hora, su fuente y su número de secuencia; sin ellos no sirve para decidir.

## Parte 4 · Después del calce

La compra está hecha, pero todavía no es tuya: los sistemas que compensan, liquidan, custodian y llevan la cuenta.

### 10. Compensación y liquidación: entrega contra pago

Los días entre la compra y el momento en que el dinero y las acciones cambian de manos, los mensajes que lo ordenan y quién garantiza que ocurra.

- Negociar no es liquidar: el ciclo T+1 y T+2
- La cámara de contraparte central: el comprador de todos los vendedores y el vendedor de todos los compradores
- Compensación neta: de mil operaciones a una sola cuenta por participante
- Confirmación y casamiento de operaciones: que las dos partes digan lo mismo
- Instrucciones de liquidación: mensajes ISO 15022 e ISO 20022 de valores, e instrucciones permanentes (SSI)
- Entrega contra pago (DVP): el depósito mueve los títulos y el sistema de pagos el dinero, juntos o nada
- Procesamiento directo (STP), fallas de liquidación y lo que exige el paso a T+1

**Laboratorios**

- Del T a la liquidación: avanza día a día y mira qué mensaje sale, quién lo recibe y dónde están el dinero y las acciones del cliente
- Compensación neta: diez casas de bolsa hacen cien operaciones; mira cuánto se mueve sin cámara y con cámara
- Falla de liquidación: borra una instrucción o retira el dinero de un participante y mira qué hace la cámara con las garantías

**Lo que te llevas:** Entrega contra pago y una contraparte central convierten mil promesas entre desconocidos en una sola garantía; los mensajes estándar las hacen automáticas.

### 11. Custodia: dónde están tus acciones y quién lleva la cuenta

Los títulos del cliente viven como registros en un depósito central; la casa de bolsa lleva su propia cuenta, la concilia y atiende cada evento corporativo.

- De los títulos en papel a las anotaciones en cuenta: el depósito como una gran base de datos
- Cuentas segregadas y cuentas ómnibus: a nombre del cliente o a nombre de la casa de bolsa
- Proteger los activos del cliente: separación patrimonial y qué pasa si la casa de bolsa quiebra
- Eventos corporativos: dividendos, cupones, divisiones y ofertas, y los mensajes que los anuncian
- Conciliación automatizada: comparar cada día la cuenta de la casa de bolsa con la del depósito
- Custodia internacional: la cadena de custodios y la red de mensajes entre ellos

**Laboratorios**

- Dividendo de punta a punta: fija las fechas de anuncio, registro y pago, compra o vende antes o después, y mira quién cobra y qué registro cambia
- Conciliación: compara los saldos de la casa de bolsa y del depósito, encuentra las diferencias y su causa

**Lo que te llevas:** Los activos del cliente son registros del cliente: segregados, conciliados cada día y fuera del alcance de los acreedores de la casa de bolsa.

### 12. Renta fija, reportos, fondos y divisas: otros mercados, otros sistemas

Cómo se operan los bonos, los reportos, los fondos y las divisas, y en qué cambian la plataforma y el proceso.

- Bonos en el mercado secundario: precio limpio y sucio, e intereses corridos (las fórmulas están en Inversiones)
- Plataformas de solicitud de cotización (RFQ) para renta fija en lugar de libro de órdenes
- Reportos: el préstamo de dinero garantizado con títulos y la revaluación diaria de la garantía
- Fondos de inversión: suscribir y rescatar, el agente de transferencia y el cálculo diario del valor de la cuota
- Divisas: la operación de cambio y su liquidación
- Lo que cambia para operaciones, riesgo y custodia en cada mercado

**Laboratorios**

- Intereses corridos: compra un bono en distintas fechas entre cupones y mira cuánto pagas además del precio
- Reporto: presta dinero contra títulos, mueve el precio de la garantía y mira cuándo el sistema pide reponerla

**Lo que te llevas:** Cada mercado tiene su propia forma de negociar y liquidar; la plataforma de la casa de bolsa se adapta a cada uno.

### 13. El *back office* y el día de la casa de bolsa: de la preapertura al cierre contable

El sistema que confirma, cobra, contabiliza y emite estados de cuenta, y la rutina diaria de procesos automáticos que lo hace funcionar.

- El *back office* como sistema: confirmaciones, liquidación, comisiones, contabilidad, impuestos y estados de cuenta
- Integración entre sistemas: eventos en tiempo real o archivos por lotes
- Antes de abrir: conciliaciones, límites, precios de referencia y sistemas en línea
- Durante el mercado: monitoreo de órdenes, colas y excepciones
- La noche: procesos por lotes, valoración de carteras, cierre contable y respaldo
- Riesgo operativo: errores de digitación, órdenes duplicadas y procesos manuales que se automatizan
- Los indicadores del día: tasa de procesamiento directo, operaciones fallidas, quejas y tiempo de respuesta

**Laboratorios**

- Cadena nocturna: ordena los procesos por lotes, haz fallar uno y mira qué reportes y estados de cuenta no salen a la mañana siguiente
- Error de digitación: un operador teclea mil en lugar de cien; elige qué controles existían y mira el costo del error

**Lo que te llevas:** La casa de bolsa funciona por rutina automatizada: conciliar antes, vigilar durante y cerrar después, todos los días.

## Parte 5 · Canales, seguridad y lo que viene

Lo que ve el cliente, lo que protege a todos y la tecnología que puede cambiar la liquidación.

### 14. La plataforma del cliente: apps, web y APIs

La app de inversión, las APIs para clientes y terceros, y cómo resiste la plataforma la apertura del mercado.

- Arquitectura de una app de inversión: interfaz, servicios, OMS y precios en vivo
- Lo que necesita el cliente y lo que debe evitar la pantalla: gamificación, notificaciones y sus riesgos
- APIs para clientes y para terceros: REST para órdenes, WebSocket para precios, OAuth para permisos (a fondo en Backend y APIs)
- Finanzas abiertas en valores: compartir posiciones y operar desde aplicaciones de terceros
- Picos de carga: la apertura, los días de noticias y el episodio GameStop de enero de 2021
- Escalar y degradar con orden: colas, límites de uso y modo de solo lectura (a fondo en Sistemas distribuidos)

**Laboratorios**

- Recorre la plataforma: sigue una orden desde la pantalla por cada servicio y mira qué dato agrega o consulta cada uno
- La apertura del mercado: mueve el número de clientes conectados y de órdenes por segundo, y mira dónde se forma la cola y qué se degrada primero

**Prácticas**

- Abre una cuenta de práctica gratuita en un bróker con API pública (Alpaca como ejemplo del mercado) y consulta con su documentación interactiva o con `curl` tus posiciones y una cotización. Qué observar: cómo se autentica cada llamada y qué devuelve la API cuando la orden se rechaza

**Lo que te llevas:** La plataforma se dimensiona para la apertura del día más agitado, y su diseño protege al cliente de operar por impulso.

### 15. Ciberseguridad y continuidad del negocio

Las amenazas que enfrenta una casa de bolsa, los controles que la protegen y qué pasa si el sitio principal se cae con el mercado abierto.

- Qué se roba en una casa de bolsa: cuentas, dinero, títulos e información privilegiada
- Toma de cuentas: robo de credenciales, *phishing* y cambio de SIM, y la autenticación de varios factores
- Segmentar la red, cifrar y registrar: quién puede tocar el OMS y la conexión al mercado (a fondo en Seguridad informática)
- Registros de auditoría que no se pueden borrar
- Continuidad: sitio alterno, réplica de datos, tiempo y punto de recuperación (RTO y RPO)
- Pruebas de recuperación con el mercado y con el depósito
- Resiliencia operativa como regulación (el reglamento DORA de la Unión Europea como ejemplo público)

**Laboratorios**

- Toma de cuenta: un atacante tiene la contraseña del cliente; activa o desactiva controles (segundo factor, alerta de dispositivo nuevo, retención de retiros) y mira hasta dónde llega
- Se cae el sitio principal: elige la réplica y el sitio alterno, y mira cuántas órdenes se pierden y cuánto tarda en volver el servicio

**Lo que te llevas:** Se protege primero lo que mueve dinero y títulos, y la recuperación se prueba antes de necesitarla.

### 16. Tokenización de valores y liquidación con registros distribuidos

Qué cambia cuando el título es un *token* en un registro compartido: liquidación atómica, horarios extendidos y nuevos riesgos.

- La analogía del cuaderno compartido: un registro que todos ven y nadie puede reescribir solo
- Registros distribuidos (DLT), contratos inteligentes y *tokens* de valores (la criptografía está en Criptografía; el consenso, en Sistemas distribuidos)
- Liquidación atómica: entrega contra pago en un solo paso
- La pata del dinero: dinero de banco central tokenizado, depósitos tokenizados y *stablecoins*
- Pilotos públicos: el régimen piloto de DLT de la Unión Europea y los ensayos de bancos centrales
- Lo que no cambia: identidad del inversionista, custodia de llaves, regulación y la cámara
- Tokenización como producto de inversión, en una línea (a fondo en Inversiones)

**Laboratorios**

- Dos mundos: liquida la misma compra por la cadena clásica (bolsa, cámara, depósito) y por un registro distribuido, y compara pasos, tiempos y riesgos
- Contrato de un valor tokenizado: transfiere el *token* a un inversionista sin perfil habilitado y mira cómo la regla del contrato bloquea la operación

**Prácticas**

- Con una herramienta gratuita de desarrollo local de contratos (Hardhat o Foundry), despliega en una red de prueba local un *token* con lista de inversionistas autorizados y transfiérelo. Qué observar: qué transferencia rechaza el contrato y qué queda escrito en el registro

**Lo que te llevas:** Tokenizar cambia el libro donde se anota el título, no las preguntas de quién puede tenerlo, quién lo custodia y quién responde.

## Parte 6 · El negocio y las reglas

Cómo gana dinero una casa de bolsa, cómo presta para operar y qué reglas, vigiladas por sistemas, protegen a los clientes y al mercado.

### 17. Emisiones: la casa de bolsa como estructurador y colocador

Cómo una empresa sale a la bolsa o emite bonos, y qué hace la casa de bolsa, con qué plataformas, entre el emisor y los inversionistas.

- Por qué emitir: acciones o bonos frente a un crédito bancario (la decisión financiera está en Finanzas)
- Los pasos de una emisión: estructurar, inscribir ante el regulador, prospecto, promoción y colocación
- La oferta pública inicial (IPO): de empresa privada a empresa listada
- Mejor esfuerzo o suscripción en firme (*underwriting*)
- El libro de demanda (*book building*) electrónico: pedidos, precio y asignación en una plataforma
- Sindicatos de colocación, estabilización del precio y el primer día de cotización
- Conflictos de interés del colocador y qué dice la regulación

**Laboratorios**

- Libro de demanda: recibe pedidos de inversionistas a distintos precios, fija el precio de la emisión y reparte las acciones; mira el primer día de cotización
- Mejor esfuerzo o suscripción en firme: mueve la demanda y mira cuánto recibe el emisor y cuánto arriesga la casa de bolsa en cada modalidad

**Lo que te llevas:** En el mercado primario la casa de bolsa trabaja para el emisor y para el inversionista a la vez: el precio y la asignación deben poder explicarse a los dos.

### 18. Comisiones, motor de cobro y modelo de negocio

De dónde sale el ingreso de una casa de bolsa, cómo lo calcula el sistema y por qué «comisión cero» no quiere decir gratis.

- Comisiones por operación: fijas, porcentuales y escalonadas, y el motor que las calcula
- Custodia, administración, intereses sobre el efectivo y préstamo de valores
- Ingresos por la mesa propia y por colocar emisiones
- «Comisión cero»: el pago por flujo de órdenes y otros ingresos que no se ven
- El costo total para el cliente: comisión, *spread*, tasas de bolsa e impuestos
- Los costos de la casa de bolsa: tecnología, datos de mercado, personal, cumplimiento y cámara

**Laboratorios**

- Costo total de una operación: cambia la casa de bolsa ficticia, el monto y la frecuencia, y mira cuánto paga el cliente en un año por cada concepto
- Cuenta de resultados de la casa de bolsa: mueve la mezcla de ingresos, el volumen operado y el gasto en tecnología, y mira el punto de equilibrio

**Lo que te llevas:** El cliente siempre paga: si no es por comisión, es por *spread*, por intereses o por el flujo de sus órdenes.

### 19. Cuentas de margen, apalancamiento y venta en corto

La casa de bolsa le presta al cliente dinero para comprar o títulos para vender, y un motor de margen vigila en tiempo real que la garantía alcance.

- Comprar con dinero prestado: la cuenta de margen y el apalancamiento
- Margen inicial y margen de mantenimiento
- El motor de margen: revalorizar la cartera con cada precio y calcular el exceso o el faltante
- La llamada de margen: reponer o liquidación automática
- Venta en corto y préstamo de valores: quién presta, quién toma, quién cobra y la plataforma que los junta
- El riesgo para la casa de bolsa: clientes que no reponen y mercados que se mueven rápido (la medición a fondo está en Gestión de riesgos)

**Laboratorios**

- Llamada de margen: compra con apalancamiento, baja el precio tic a tic y mira cuándo el motor dispara la llamada y qué liquida si no repones
- Venta en corto: vende en corto, mueve el precio hacia arriba y hacia abajo, y mira la ganancia, la pérdida y el costo del préstamo

**Lo que te llevas:** El apalancamiento multiplica en ambas direcciones, y el motor de margen actúa justo cuando peor está el mercado.

### 20. Cumplimiento: idoneidad, conflictos y vigilancia automatizada

Las reglas que protegen al cliente y la integridad del mercado, y los sistemas que las vigilan y reportan.

- Idoneidad y conveniencia en la práctica: lo que se ofrece, a quién y cómo queda documentado
- Conflictos de interés: murallas chinas, operaciones del personal y prioridad de las órdenes del cliente
- Mejor ejecución: demostrar con datos que se buscó el mejor resultado
- Información privilegiada y manipulación de mercado: *spoofing*, *layering* y operaciones cruzadas
- Sistemas de vigilancia: reglas, umbrales, alertas, casos y aprendizaje automático
- Registro de órdenes y de llamadas, y reportes automáticos al regulador (*regtech*)
- Prevención de lavado en una casa de bolsa (a fondo en Cómo funciona un banco)

**Laboratorios**

- Vigilancia de mercado: ajusta los umbrales de las alertas sobre las operaciones de una semana, encuentra al cliente que compró justo antes de una noticia y mira cuántas falsas alarmas generas
- *Spoofing* en el libro: mira un patrón de órdenes que se colocan y se cancelan, y escribe la regla que lo detecta

**Lo que te llevas:** Primero el cliente: ofrecer lo que le conviene, ejecutar su orden antes que la propia y poder demostrarlo con registros que un sistema vigila.
