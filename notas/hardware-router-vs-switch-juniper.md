# Hardware de routers vs. switches: el caso Juniper

Actualizado: 12 de diciembre de 2026

Punto de partida: [Hardware Differences between Routers and Switches](https://blog.ipspace.net/2021/11/router-switch-hardware/) (Ivan Pepelnjak, ipSpace, 18 de noviembre de 2021), en la Fase 0 del [plan de lecturas](../plan-de-lecturas-por-tematica-y-nivel.md).

> **Cómo se ha construido este documento.** Los datos proceden de la lectura completa de los artículos listados en "Referencias en las que se basa este documento", descargados el 12 de diciembre de 2026. Dos fuentes solo se han podido consultar a través de extractos del buscador y están marcadas como tales. Los apartados marcados como **(interpretación)** son conclusiones mías a partir de las fuentes, no afirmaciones de los autores. Cada concepto técnico lleva entre paréntesis una descripción breve la primera vez que aparece. Las cifras de producto proceden casi siempre de Juniper (fabricante): son fiables para el detalle técnico, pero no son neutrales. Antes de usar una cifra para dimensionar un diseño, contrástala con el datasheet (hoja de características del fabricante) o la documentación de tu versión de Junos.
>
> Nota: desde la compra de Juniper por HPE, muchas páginas de `juniper.net` y `community.juniper.net` redirigen a dominios de HPE. Los enlaces de este documento siguen funcionando a fecha de hoy, pero pueden cambiar.

---

## 1. La pregunta de partida: ¿hay diferencia de hardware?

### 1.1 Lo que dice Pepelnjak [1]

- Terminología: *router* es un término técnico (un equipo que reenvía paquetes según información de capa de red, la capa 3 del modelo OSI, la de IP); *switch* es un término de marketing ("un equipo que hace algo con paquetes"). La pregunta real es si hay diferencia de hardware entre un equipo vendido como router y otro vendido como switch de capa 3 (switch que además enruta por IP). Su respuesta corta: **sí**.
- Reenviar paquetes a alta velocidad es caro, y un *pipeline* (cadena fija de etapas por la que pasa cada paquete dentro del chip) de reenvío más simple da silicio más barato o más rápido. Si no necesitas funciones complejas a alta velocidad (por ejemplo, mil colas de salida por interfaz con clasificador por flujo, es decir, reglas que identifican cada conversación para tratarla aparte), haces un ASIC (*Application-Specific Integrated Circuit*: chip diseñado para una sola tarea, aquí reenviar paquetes) más simple y llamas al equipo switch; si quieres el ASIC más complejo posible, lo llamas router.
- Cita el **EX9200** de Juniper como contraejemplo evidente (un "switch" con hardware de router; ver apartado 6).
- Hay diferencias incluso dentro de cada categoría: entre switches de *spine* (switches centrales de un data center que interconectan a los demás) y de *leaf* (switches a los que se conectan los servidores): Broadcom (fabricante de chips que vende sus ASIC a muchos fabricantes de equipos) **Tomahawk** frente a **Trident**. El Tomahawk tiene soporte VXLAN (protocolo que transporta tramas Ethernet dentro de paquetes IP/UDP) limitado, mientras el Trident-3 hace *bridging* y *routing* VXLAN (conmutar en capa 2 y enrutar en capa 3 el tráfico que entra o sale de túneles VXLAN). También las hay entre routers de borde (*edge*: donde se conectan clientes y servicios) y de core (núcleo de la red de transporte) (**Juniper MX frente a PTX**, ver apartados 5 y 7).
- En el borde WAN (*Wide Area Network*: la red que une sedes o conecta con operadores e Internet) quieres más *buffers* (memoria donde se guardan los paquetes que esperan a salir) por la diferencia de velocidades entre enlaces, quizá más colas para QoS (*Quality of Service*: dar un tratamiento distinto a cada tipo de tráfico), mecanismos de túnel más allá de VXLAN, cifrado más allá de MACsec (cifrado de enlaces Ethernet entre dos equipos vecinos) o funciones como NAT (traducción de direcciones IP), difíciles de hacer en hardware.
- Un ASIC de data center con *buffers* profundos (*deep buffers*: de GB en lugar de MB) como Broadcom **Jericho** puede hacer de router de borde WAN: sería excelente en rendimiento y relativamente barato, pero limitado en funciones (ver apartado 8, ACX7000).

### 1.2 Las dos respuestas de lectores

- **Dmytro Shypovalov** (9 de diciembre de 2021) [2] repasa la historia: al principio los routers eran L3 (capa 3, IP) con reenvío por CPU (procesador de propósito general, ejecutando software) y los switches L2 (capa 2, Ethernet y direcciones MAC) con ASIC; luego llegaron la TCAM (memoria que compara un dato con todas sus entradas a la vez y admite bits «me da igual», ideal para prefijos IP y ACL) y los switches L3, los ASIC ganaron funciones (QoS, encapsulados, es decir, cabeceras añadidas para túneles) y capacidad de rutas, y las arquitecturas basadas en CPU evolucionaron hacia NPU (*Network Processing Unit*: procesador programable especializado en tratar paquetes) especializadas y procesamiento paralelo. Señala dos problemas típicos de las arquitecturas de *pipeline*: cuando el ASIC no sabe hacer algo, el paquete se envía a la CPU (*punt*: sacar el paquete del chip para que lo trate el software), con impacto en rendimiento y en funciones como QoS o ACL (*Access Control List*: reglas que permiten o descartan paquetes); y la **recirculación** (volver a meter el paquete al principio del *pipeline* para una segunda pasada), que reduce el rendimiento a la mitad. Su conclusión literal: *"I have absolutely no idea"* sobre dónde está la frontera, y propone que es más productivo discutir de arquitectura (*pipeline* hardware frente a reenvío software).
- **Aaron Glenn** (25 de enero de 2022) [3] responde que los ASIC "de switching" tienen tablas para rutas, ACL y colas amplias pero mucho más pequeñas que los "de routing": *"Slap more memory (and a slightly longer or more complex pipelines) and you have a 'routing' ASIC"*. Añade que Broadcom StrataDNX (familia de chips de Broadcom para routers: Jericho y Qumran) es el único silicio *merchant* (chips de un tercero que cualquier fabricante puede comprar, frente al silicio de diseño propio) de routing "real", que la única diferencia real está en la memoria de tablas y los *buffers*, que los 8 GB de un Jericho2 son sobre todo DRAM (memoria dinámica: barata y de gran capacidad, pero más lenta) y no SRAM (memoria estática: muy rápida y cara, se usa dentro del chip) ni TCAM y que Qumran tiene más memoria que Trident o Tomahawk pero menos que Jericho.

### 1.3 Los compromisos de diseño de un ASIC [4]

En una serie posterior (junio de 2022), Pepelnjak explica por qué no se puede tener todo: un ASIC permite tener una función X, alto rendimiento o un precio razonable, y es muy difícil conseguir dos de las tres.

- **Buffer**: los MB de *buffer* interno usan SRAM on-chip (dentro del propio chip) muy rápida; para tener GB hace falta tecnología compleja y cara como **HMC** (*Hybrid Memory Cube*: DRAM apilada en 3D y conectada al chip) o **HBM** (*High Bandwidth Memory*: DRAM apilada en capas dentro del mismo encapsulado que el chip, con mucho ancho de banda). La DRAM convencional es demasiado lenta.
- **Tablas**: las pequeñas caben en TCAM on-chip; las grandes con coincidencia exacta (por ejemplo, direcciones MAC: el identificador de capa 2 de cada tarjeta de red) caben en SRAM on-chip con una sola búsqueda. El *longest prefix match* (LPM: elegir, entre todas las rutas que encajan con un destino, la de máscara más larga, es decir, la más específica) puede requerir varias búsquedas, lo que obliga a bajar rendimiento o usar memoria más rápida.
- **Funciones**: más funciones necesitan más silicio y quizá más etapas de *pipeline* (más latencia).
- Ejemplos que da: **Tomahawk 3** (12,8 Tbps, tablas pequeñas —8K MAC—, 64 MB de *buffer*), **Trident 3** (3,2 Tbps, el doble de *buffer* por Tbps, 128K MAC, VXLAN complejo) y **Jericho2** (9,6 Tbps, tablas grandes —1M rutas IPv4/IPv6—, 8 GB de *buffer* en HBM2, la segunda generación de HBM).

### 1.4 Las tres dimensiones que separan un ASIC de "switch" de uno de "router" (interpretación)

Juniper lo resume en una frase en su artículo sobre Express 5: *"Deep buffers and higher logical scale differentiate routing chips from the switching chips"* [15]. A partir de [1]–[4] y de los casos de los apartados siguientes:

| Eje | ASIC típico de switch | ASIC típico de router |
| --- | --- | --- |
| **Memoria para tablas (FIB —*Forwarding Information Base*: la tabla de rutas que consulta el chip para cada paquete—, MAC, filtros)** | On-chip (SRAM/TCAM), compartida entre tablas; de decenas a cientos de miles de entradas | Cachés on-chip más memoria externa o en el encapsulado (la carcasa que contiene el chip): DRAM, HBM; millones de rutas |
| **Buffer de paquetes** | On-chip, decenas de MB por chip; cientos de microsegundos por cola | Externo, GB por chip; de decenas a cien milisegundos por puerto |
| **Flexibilidad del procesamiento** | *Pipeline* fijo; lo que no sabe hacer se envía a CPU o se recircula | Procesadores programables (*run-to-completion*: un procesador trata el paquete de principio a fin ejecutando un programa) o *pipelines* programables; más colas, encapsulados, contadores y filtros |

---

## 2. Mapa del portfolio Juniper por silicio

| Familia | Rol típico | Silicio | Origen | Fuente |
| --- | --- | --- | --- | --- |
| QFX5100 / 5110 / 5120 / 5130 | Leaf de data center | Broadcom Trident2 / 2+ / 3 / 4 | *Merchant* (XGS: familia de Broadcom para switches, con Trident y Tomahawk) | [6], [9] |
| QFX5200 / 5210 / 5220 | Spine de data center | Broadcom Tomahawk / TH2 / TH3 | *Merchant* (XGS) | [6], [9] |
| QFX10000 (QFX10002, 10008, 10016) | Spine / core de DC (data center) con *deep buffer* | Juniper Q5 + memoria HMC | Propio | [10], [11] |
| EX9200 | Core de campus | Tarjetas basadas en Trio (p. ej. Trio 5 en EX9200-15C) | Propio | [14], [9] |
| MX (MX304, MX10004, MX10000 con LC9600/LC4800…) | Borde de servicios: PE (router del operador donde se conectan los clientes de VPN), BNG (router que da acceso a los clientes de banda ancha), peering (interconexión con otros operadores) | Juniper Trio | Propio | [12], [13] |
| PTX (PTX10002-36QDD, PTX10004/10008/10016…) | Core / transporte, peering, DCI (interconexión entre data centers), fabrics (redes de switches que interconectan servidores) de IA | Juniper Express | Propio | [15] |
| ACX7000 (ACX7100, ACX7509…) | Metro (red de agregación de un operador en una ciudad o región) / acceso | Broadcom Jericho2 / Qumran2 | *Merchant* (DNX) | [16], [18] |

Las asignaciones exactas de chip por modelo de QFX5000 proceden de unas transparencias de Tobias Heister (Xantaro) en DENOG12 (conferencia del grupo de operadores de red alemanes) [9]; la documentación de Juniper consultada habla solo de "Trident y Tomahawk" [6].

**(Interpretación)** Juniper ilustra bien el argumento de Pepelnjak: usa *merchant silicon* de Broadcom donde manda el coste por puerto (QFX5000 en DC, ACX7000 en metro) y silicio propio donde vende escala o funciones (MX, PTX, QFX10000). El ACX7000 muestra además que un router puede construirse con *merchant silicon* si el chip es de la familia DNX (Jericho/Qumran), el caso que mencionan [1] y [3].

---

## 3. QFX5000: el switch "de libro" (Broadcom Trident/Tomahawk)

### 3.1 Buffer pequeño, on-chip y compartido [6], [7]

- Los QFX5K tienen *buffers* on-chip poco profundos, que dan baja latencia; usan ASIC Broadcom Trident y Tomahawk [6].
- Todo paquete que entra se guarda en el *buffer* central de la **MMU** (*Memory Management Unit*: bloque del chip que gestiona el buffer) antes de salir. El *buffer* se asigna en **celdas** (bloques de tamaño fijo en los que se trocea la memoria) de 208 bytes (QFX5100/5110/5200/5210), 256 (QFX5120), 254 (QFX5220/5130-32CD/5700/5230/5240) o 318 (QFX5130-48C) [6].
- Tamaño total del *buffer* según la documentación de Junos [7]:

| Switch | Buffer | Switch | Buffer |
| --- | --- | --- | --- |
| QFX5100, EX4600 | 12 MB | QFX5210 | 42 MB |
| QFX5110, QFX5200-32C | 16 MB | QFX5220 | 64 MB |
| QFX5200-48Y | 22 MB | QFX5230 | 112 MB |
| QFX5120 | 32 MB | QFX5130, QFX5700 | 132 MB |
| | | QFX5240 | 165 MB |

- El *buffer* se divide en un pool **compartido** (80–85 % del total) y uno **dedicado** por puerto (15–20 %, según la velocidad del puerto). En congestión se usa primero el dedicado y después el compartido [6].
- Una cola congestionada puede usar su dedicado + el 50 % del compartido de su *service pool* (parte del buffer compartido reservada a un tipo de tráfico: con pérdidas, sin pérdidas o multicast); si hay dos colas congestionadas, cada una el dedicado + el 33 % [6].
- **Ejemplo del artículo**: un QFX5120 con 32 MB (27 MB compartidos + 5 MB dedicados); una única cola congestionada en un puerto de 25G puede usar 52 KB dedicados + 13,5 MB compartidos, lo que equivale a **542 microsegundos** de *buffering* [6].
- En algunos modelos el *buffer* no es global: el QFX5200 divide sus 16 MB en cuatro *cross-points* (particiones internas del chip, cada una con su parte del buffer) de 4 MB, y el QFX5220 sus 64 MB en dos ITM (*Ingress Traffic Manager*: gestor del tráfico de entrada, cada uno con su mitad del buffer) de 32 MB; un paquete congestionado solo puede usar el *buffer* de su *cross-point* o ITM [6].
- Cambiar la configuración de *buffers* es disruptivo: el tráfico se detiene en todos los puertos mientras se aplica [7].
- Comandos para observarlo, según [6]: `show class-of-service shared-buffer`, `show interfaces queue buffer-occupancy <interfaz>` (requiere `set chassis fpc 0 traffic-manager buffer-monitor-enable`).

**(Interpretación)** 542 µs de *buffer* para una sola cola es suficiente para absorber ráfagas en un DC con RTT (*Round-Trip Time*: tiempo de ida y vuelta de un paquete) de microsegundos, pero es poco para un enlace WAN con RTT de decenas de milisegundos o con mucha diferencia de velocidades, que es justo lo que Pepelnjak pide a un router de borde [1].

### 3.2 Tablas: la Unified Forwarding Table (UFT) [8]

- En EX4400, EX4600, EX4650, QFX5100, QFX5110, QFX5120 y QFX5200 la memoria de tablas es una sola tabla compartida para **MAC**, **host L3** (entradas para una IP concreta, /32 en IPv4 o /128 en IPv6) y **LPM** (prefijos de red), con cinco perfiles: `l2-profile-one`, `l2-profile-two`, `l2-profile-three` (por defecto), `l3-profile` y `lpm-profile`.
- Las rutas IPv4 /32 e IPv6 /128 van a la tabla de host, no a la LPM.
- Cifras para **QFX5120 y EX4650**:

| Perfil | MAC | Host IPv4 unicast | LPM IPv4 |
| --- | --- | --- | --- |
| l2-profile-one | 288K | 8K | 144K (desde Junos 18.3R1) |
| l2-profile-three (defecto) | 160K | 72K | 144K (desde Junos 18.3R1) |
| l3-profile | 96K | 104K | 144K (desde Junos 18.3R1) |
| lpm-profile | 32K | 8K | ~351K (con `prefix-65-127-disable`) |

**(Interpretación)** Este es el compromiso clásico de un ASIC de switch: la memoria está dentro del chip y es finita, así que ampliar la tabla MAC reduce la de host y viceversa. Incluso con `lpm-profile`, ~351K prefijos IPv4 quedan lejos de la tabla de Internet, que a mediados de 2022 tenía unas 920K entradas IPv4 según [16]. Compara con la frase de Juniper sobre Express 5: *"There is no concept of a counter or route profile in systems based on Juniper silicon"* [15].

---

## 4. QFX10000: un "switch" con memoria de router (Q5 + HMC)

- Los QFX10002 son switches de chasis fijo con *deep buffer*. Sus ASIC Q5 (diseño Juniper) están conectados a memorias **HMC** que proporcionan *buffer* de paquetes, memoria para **VOQ** (*Virtual Output Queues*: las colas de cada puerto de salida se mantienen en el chip de entrada, que solo envía el paquete cuando la salida tiene hueco) y más escala lógica. Rendimiento: 2,88 Tbps (QFX10002-36Q), 5,76 Tbps (72Q) y 12 Tbps (60C) [10].
- Según un correo de un ingeniero de Juniper de 2015 que reproduce Jim Warner (UCSC): **4 GB de memoria por Q5**, cada ASIC atiende 12 puertos QSFP (formato de módulo óptico enchufable de 40/100G) (como mucho ~480 Gbps) y el gestor de memoria permite asignar **hasta 100 ms de *buffer* por puerto** si hay memoria disponible [11]. El QFX10002-36Q tiene 3 Q5 y el 72Q, 6 [11].
- Pepelnjak critica un white paper de Juniper de 2015 que comparaba Tomahawk con Q5 y concluía que los switches de poco *buffer* solo sirven para el acceso; Juniper lo retiró de su web en junio de 2022 [5]. Su resumen: no necesitas *buffers* grandes en un *spine* sin sobresuscripción (cuando la capacidad de entrada supera a la de salida), más *buffer* en el *edge* ayuda cuando hay tráfico de puertos rápidos a lentos, y *deep buffers* solo cuando hay mucha diferencia de velocidad o de latencia [5].

**(Interpretación)** El QFX10000 es la prueba de que la etiqueta "switch" no define el hardware: por memoria de *buffer* y arquitectura VOQ está más cerca de un router que de un QFX5K. Y la crítica de [5] recuerda que un *deep buffer* no es mejor en todas partes: añade coste y, en el *spine*, latencia potencial.

---

## 5. MX y Trio: el procesador de red programable

### 5.1 Modelo *run-to-completion* [12], [13]

- Trio es un PFE (*Packet Forwarding Engine*: el motor de reenvío de paquetes en la terminología de Juniper) *run-to-completion*: cada paquete lo procesa un **PPE** (*Packet Processing Engine*: cada uno de los pequeños procesadores que tratan paquetes dentro de Trio) que ejecuta **microcódigo** (el programa de bajo nivel que define qué se hace con cada paquete), tarea tras tarea, hasta aplicar todas las funciones de la configuración; el paquete permanece en el PPE hasta terminar o ceder el control explícitamente [12], [13].
- Los PPE no están limitados a una secuencia fija de acciones; el orden y número de tareas varía según la configuración [12], [13]. Ejemplo que da [12]: la clasificación BA (*Behavior Aggregate*: clasificar el paquete según la marca de prioridad que ya trae, como DSCP) se hace antes del filtro de entrada, por eso un filtro puede sobrescribir la clasificación; flowspec (reglas de filtrado distribuidas por BGP, típicas contra ataques DDoS, de denegación de servicio distribuida) se aplica después, en el FTF (*forwarding table filter*: filtro asociado a la tabla de reenvío).
- El modelo de software de los PPE de Trio 6 es compatible con generaciones anteriores, de modo que las tarjetas Trio 6 interoperan con LC480 y LC2101 (tarjetas de generaciones anteriores) en el mismo chasis [13].

### 5.2 Trio 6 en cifras [12], [13]

| Elemento | Dato |
| --- | --- |
| Proceso y reloj | 7 nm (tamaño del proceso de fabricación: cuanto menor, más transistores y menos consumo), 1,2 GHz; 1,6 Tbps full-duplex (en cada sentido a la vez) por chip |
| Estructura | 2 *slices* (mitades independientes del chip; cada una es un PFE para el sistema operativo) de 800 Gbps |
| Bloques | **LUSS** (*Look Up SubSystem*, el "cerebro") y **MQSS** (*Memory and Queuing SubSystem*: conectividad hacia los puertos y hacia el *fabric* —la red interna que une los chips o tarjetas del equipo—, colas y CoS, *Class of Service*, el nombre de QoS en Junos) |
| Procesado | 80 PPE por LUSS, cada uno con 20 contextos (hilos: paquetes que cada PPE puede tener en curso a la vez) |
| Colas | 64.000 colas WAN por *slice* (128K por Trio 6) |
| *Buffer* on-chip | OCPMem/FlexMem: 32 MB por *slice*, ~**320 µs** de *delay bandwidth buffer* (DBB: cuánto tiempo de tráfico a velocidad de línea cabe en el buffer) |
| *Buffer* externo | PMem en HBM2 dentro del encapsulado: ~4 GB por Trio 6, ~**20 ms** de DBB; se usa cuando hay congestión |
| Tablas | BIDMem on-chip para las estructuras más usadas; **DDMem** (4 GB por Trio 6, externa) guarda la **FIB completa**, una sola copia compartida por los dos *slices* |
| Otros | Bloque de filtrado (FLT) compartido; motor de cifrado IPsec (cifrado de túneles IP) por *slice*; MACsec en todos los puertos |
| Plataformas | MX304, MX10004, MX10000 con LC4800 y LC9600 (6 Trio 6 → 9,6 Tbps por slot) |

**(Interpretación)** Compara esta tabla con el QFX5120 del apartado 3: las **128K colas** de un Trio 6 son exactamente las "mil colas por interfaz con clasificador por flujo" que Pepelnjak asocia a un router [1]; los 4 GB de HBM para paquetes y otros 4 GB para tablas son el "añade más memoria" de Aaron Glenn [3]. Y el *buffer* on-chip de Trio (32 MB por *slice*) es del mismo orden que el *buffer* completo de un QFX5120: la diferencia está en la memoria externa.

### 5.3 Buffering en ingreso y egreso

Trio almacena paquetes tanto en el PFE de entrada como en el de salida; Nicolas Fevrier lo destaca como una diferencia fundamental frente a los chips DNX de los ACX7000, que solo hacen *buffering* en ingreso (VOQ) [17]. En Trio, las colas de *fabric* solo existen en el ingreso, por lo que las pérdidas de *fabric* se ven en el PFE de entrada aunque la congestión esté en el de salida [12].

---

## 6. EX9200: el contraejemplo de Pepelnjak

- La documentación de hardware de Juniper indica que la tarjeta **EX9200-15C** tiene tres PFE de 500 Gbps y usa **silicio Juniper Trio 5** "para más escala de ancho de banda, suscriptores y servicios" [14]. La familia incluye también una tarjeta EX9200-MPC con ranuras para MIC (módulos de interfaces enchufables), como las MPC (*Modular Port Concentrator*: tarjetas de línea del MX) [14].
- Las transparencias de DENOG12 describen el EX9200 como un *"MX240-960 in disguise"* con tarjetas basadas en Trio (MPC4–MPC7) [9].
- El datasheet del EX9200 (consultado solo vía buscador) habla de silicio **Juniper One** para sus tarjetas [S1], y Computerworld (2013) afirmaba que comparte el ASIC One/Trio con el MX [S2]. No he podido confirmar con documentación técnica la relación exacta entre los nombres "Juniper One" y "Trio".

**(Interpretación)** El EX9200 es un switch de campus construido sobre la plataforma de routing de Juniper, por eso Pepelnjak lo pone como contraejemplo [1].

---

## 7. PTX y Express: router de core de alta densidad [15]

- Express 5 (presentado en Hot Chips 34, conferencia sobre diseño de chips, en 2022; sus primeros productos se anunciaron en febrero de 2024) es, según Juniper, el primer ASIC de red basado en **chiplets** (varios chips pequeños montados juntos en un mismo encapsulado): dos *dies* (piezas de silicio) nuevos —un chip de reenvío de alta capacidad y un chip de interfaz/conmutación de *fabric* por celdas— más una memoria **HBM externa opcional** para *buffer* de paquetes, contadores y ampliación de la FIB.
- Encapsulados iniciales: **BXX** (28,8 Tbps, que Juniper llama *"the highest-radix deep-buffer ASIC to date"* —*radix* es el número de puertos—, usado en el PTX10002-36QDD), **BXF** (14,4 Tbps con interfaz de *fabric* y memoria externa, usado en la tarjeta LC1301 de los PTX10K) y **BF** (16 Tbps, chip de *fabric* de celdas).
- 36 puertos de 800GE por chip, pensado para construir *fabrics* tipo data center en la WAN o en clústeres de IA.
- La memoria externa admite hasta **16 millones de rutas IPv4 o IPv6** y 8 millones de contadores.
- **Arquitectura**: el *pipeline* de Express está formado por bloques especializados (*parsing*: leer las cabeceras; *lookup*: buscar en las tablas; *next-hop*: decidir el siguiente salto; filtrado; encapsulado) que el paquete recorre en un orden predefinido, con la opción de volver a pasar por ellos sin salir del procesador de ingreso (con impacto en rendimiento). Es decir, es un *pipeline* programable, no *run-to-completion* como Trio. DENOG12 lo describe igual: "Trio (run to completion)" frente a "Express (programmable pipeline)" [9].
- La memoria se asigna a los bloques en tiempo de ejecución (memorias "fungibles"), por lo que no hay perfiles fijos de rutas o contadores.
- Filtrado con cinco motores de *lookup* en paralelo y una clave de 736 bits; en Express 5 también se puede filtrar por contenido del *payload* (los datos del paquete detrás de las cabeceras), pensado contra DDoS.
- MACsec en todos los puertos y velocidades, incluido 800GE; jerarquía de colas de cuatro niveles con miles de colas.
- Juniper cita más del doble de eficiencia energética frente a la generación anterior.

**(Interpretación)** Express ocupa un punto intermedio: mucha más capacidad por chip que Trio (28,8 Tbps frente a 1,6 Tbps) con escala de FIB y *buffer* de router, a cambio de un modelo de procesamiento menos flexible (*pipeline*). Es el contraste "MX frente a PTX" que Pepelnjak menciona [1].

---

## 8. ACX7000: un router construido con *merchant silicon* (Broadcom DNX)

- Los ACX7100-32C y ACX7100-48L (2021) fueron los primeros ACX con **Jericho2**; el ACX7509 (2022) usa **Jericho2c** [16], dos por cada placa de reenvío (FEB), conectados *back-to-back* (unidos directamente entre sí, sin chip de *fabric*) [18].
- Familia Jericho2/Qumran2: desde 100 Gbps (Qumran2n) hasta 7,2 Tbps (Jericho2c+). Las variantes Qumran no tienen puertos de *fabric* y se usan como "sistema en un chip" (todo el equipo resuelto con un solo chip) [16].
- **Tablas**: las rutas se guardan en la LPM, dentro de la **MDB** (*Modular Database*: la memoria de tablas del chip), que se reparte en el arranque según un **perfil de hardware** (por ejemplo L3-XL para priorizar LPM). Una TCAM externa opcional (OP2, chip adicional junto al Jericho2) amplía FIB y contadores. Orientativamente: Qumran2 para roles sin tabla completa de Internet, Jericho2 hasta 2,2M/2,4M entradas, Jericho2 con OP2 para más [16].
- **Buffer** [17]: modelo *ingress-only* (o "ingress-mostly") con **VOQ**. En condiciones normales los paquetes están en el *buffer* on-chip de ingreso; solo cuando una cola se congestiona pasan al ***Delay Bandwidth Buffer* externo** (HBM o DDR, la DRAM convencional). Ejemplo: 32 MB on-chip de ingreso (16 por *core*, cada una de las dos mitades del chip), **8 GB** off-chip compartidos y 12 MB on-chip de salida (6 por *core*).
- Con VOQ, el número de colas es un recurso **global** del router: si el ASIC admite 64.000 VOQ, todos los puertos comparten ese total; Fevrier lo contrasta con Trio, que almacena en ingreso y egreso [17]. Según el ASIC, de 32K a 128K colas [16].

**(Interpretación)** El ACX7000 muestra que la línea entre "switch" y "router" no es *merchant* frente a propio, sino qué familia de chip se elige: DNX (Jericho/Qumran, *deep buffer* externo, VOQ, MDB más grande) frente a XGS (Trident/Tomahawk, *buffer* on-chip, UFT). Al mismo tiempo, el uso de perfiles de hardware para repartir la MDB recuerda a la UFT de los QFX5K: sigue siendo memoria finita que hay que repartir, aunque mucho más grande.

---

## 9. Resumen para recordar

Tiempo de *buffer* que cita cada fuente (no son comparables al 100 %: unas son por cola, otras por puerto o por chip):

| Plataforma | Dato | Fuente |
| --- | --- | --- |
| QFX5120 (Trident 3) | 542 µs para una cola de 25G | [6] |
| Trio 6, on-chip | ~320 µs | [12] |
| Trio 6, HBM | ~20 ms | [12] |
| QFX10002 (Q5 + HMC) | hasta 100 ms por puerto | [11] |

**(Interpretación)**

1. **"Switch" y "router" son etiquetas comerciales**; lo que importa es la memoria del ASIC (tablas y *buffer*) y su flexibilidad de procesamiento.
2. **QFX5000** (Trident/Tomahawk): de 12 a 165 MB de *buffer* on-chip y una tabla compartida (UFT) con perfiles → leaf/spine de DC, no tabla de Internet completa.
3. **QFX10000** (Q5 + HMC) y **EX9200** (Trio): "switches" con hardware de router.
4. **MX** (Trio): *run-to-completion* programable, 128K colas, GB de *buffer* y FIB en memoria externa → borde de servicios.
5. **PTX** (Express): *pipeline* programable, decenas de Tbps por chip, hasta 16M rutas → core, peering, *fabrics* WAN e IA.
6. **ACX7000** (Jericho2/Qumran2): *merchant silicon* de clase router con VOQ y *buffer* externo → metro.

### Preguntas para autoevaluarte

- ¿Por qué un QFX5120 puede ir bien como leaf pero mal como router de borde hacia Internet? (Piensa en tablas y en tiempo de *buffer*.)
- ¿Qué gana y qué pierde Trio (*run-to-completion*) frente a Express (*pipeline* programable)?
- ¿Qué tienen en común un QFX10002 y un ACX7509 que no tiene un QFX5120?
- En un sistema VOQ, ¿por qué el número de colas es un recurso global? ¿Qué implica para un router con muchos clientes?
- Si eliges `l2-profile-one` en un QFX5120, ¿qué pierdes?
- Según Pepelnjak [5], ¿cuándo **no** necesitas *deep buffers*?

---

## Referencias en las que se basa este documento

Leídas completas el 12 de diciembre de 2026.

1. Ivan Pepelnjak — [Hardware Differences between Routers and Switches](https://blog.ipspace.net/2021/11/router-switch-hardware/) (ipSpace, 18 nov. 2021)
2. Dmytro Shypovalov, en ipSpace — [Response: Hardware Differences between Routers and Switches](https://blog.ipspace.net/2021/12/response-router-switch-hardware/) (9 dic. 2021)
3. Aaron Glenn, en ipSpace — [More: Hardware Differences between Routers and Switches](https://blog.ipspace.net/2022/01/more-router-switch-hardware/) (25 ene. 2022)
4. Ivan Pepelnjak — [Data Center Switching ASICs Tradeoffs](https://blog.ipspace.net/2022/06/data-center-switching-asic-tradeoffs/) (ipSpace, 2 jun. 2022)
5. Ivan Pepelnjak — [Beware of Vendors Bringing White Papers](https://blog.ipspace.net/2022/06/beware-vendors-bringing-whitepapers/) (ipSpace, 15 jun. 2022)
6. Parthipan TS — [QFX5K Series Switches Packet Buffer Architecture](https://community.juniper.net/blogs/parthipan-ts/2025/04/25/qfx5k-series-switches-packet-buffer-architecture) (Juniper Community, 25 abr. 2025)
7. Juniper — [Understanding CoS Buffer Configuration (QFX/EX4600)](https://www.juniper.net/documentation/us/en/software/junos/traffic-mgmt-qfx/topics/concept/cos-qfx-series-buffer-configuration-understanding.html) (documentación de Junos)
8. Juniper — [Layer 2 Forwarding Tables / Understanding the Unified Forwarding Table](https://juniper.net/documentation/us/en/software/junos/multicast-l2/topics/topic-map/layer-2-forwarding-tables.html) (documentación de Junos)
9. Tobias Heister (Xantaro) — [Forwarding Hardware in Networking, DENOG12 Day0 workshop](https://www.denog.de/media/DENOG12/Day0_workshop_ASIC.pdf) (transparencias, PDF)
10. Juniper — [QFX10002 System Overview](https://www.juniper.net/documentation/us/en/hardware/qfx10002/topics/topic-map/qfx10002-system-overview.html) (documentación de hardware)
11. Jim Warner (UCSC) — [Juniper QFX10002-36Q](https://people.ucsc.edu/~warner/Bufs/QFX10002.html) (ficha de *buffers*, con un correo de Juniper de 2015)
12. David Roy y Nicolas Fevrier — [Trio 6 Packet Walkthrough](https://community.juniper.net/blogs/david-roy/2024/10/31/trio-6-packet-walkthrough) (Juniper Community, 31 oct. 2024)
13. Juniper Community (autor con usuario `deepaktr`) — [MX10000 LC9600 Deepdive](https://community.juniper.net/blogs/deepaktr/2022/06/29/mx10000-lc9600-deepdive) (29 jun. 2022)
14. Juniper — [EX9200 Line Cards](https://www.juniper.net/documentation/us/en/hardware/ex9208/ex9204/topics/topic-map/ex9200-line-cards.html) (documentación de hardware)
15. Dmitry Shokarev — [Express 5 Overview](https://community.juniper.net/blogs/dmitry-shokarev1/2024/03/12/express-5-overview) (Juniper Community, 12 mar. 2024)
16. Nicolas Fevrier — [Building the ACX7000 Series: the PFE](https://community.juniper.net/blogs/nicolas-fevrier/2022/06/25/building-the-acx7000-series-the-pfe) (Juniper Community, 26 jun. 2022)
17. Nicolas Fevrier — [VOQ and DNX Pipeline](https://community.juniper.net/blogs/nicolas-fevrier/2022/07/27/voq-and-dnx-pipeline) (Juniper Community, 27 jul. 2022)
18. Nicolas Fevrier — [ACX7509 Deepdive](https://community.juniper.net/blogs/nicolas-fevrier/2022/11/14/acx7509-deepdive) (Juniper Community, 14 nov. 2022)

Consultadas solo a través de extractos del buscador (sus páginas redirigen a HPE y no se pudieron descargar):

- [S1] Juniper — [EX9200 Ethernet Switch Datasheet](https://www.juniper.net/gb/en/products/switches/ex-series/ex9200-ethernet-switch-datasheet.html)
- [S2] Computerworld NZ — [Juniper uncorks its core SDN switch earlier than expected](https://www2.computerworld.co.nz/article/457605/juniper_uncorks_its_core_sdn_switch_earlier_than_expected/) (2013)

## Para profundizar

Lecturas que no he usado como base y que amplían el tema, ordenadas de más general a más específica. Las marcadas con (†) no las he podido leer completas, solo comprobar que existen.

**Conceptos generales de ASIC**

- ipSpace — [Video: Types of Switching ASICs](https://blog.ipspace.net/2023/05/video-types-asics/) (2023) (†)
- ipSpace — siguiente post de la serie de [4] y [5]: *Select the Best Switching ASIC For the Job*, enlazado al final de ambos artículos
- ipSpace — [Worth Reading: Understanding Table Sizes on the Arista 7050QX-32](https://blog.ipspace.net/2021/01/worth-reading-7050qx-table-sizes/) (2021): el mismo problema de tablas compartidas que la UFT, en otro fabricante (†)
- Tom Strickx (Cloudflare) — [ASICs at the Edge](https://blog.cloudflare.com/asics-at-the-edge): recomendado por Aaron Glenn en [3]
- Russ White — [Used to mean, now means](https://rule11.tech/used-to-mean-now-means/): enlazado en los comentarios de [1] sobre cómo cambian de significado términos como "switch" (†)
- people.ucsc.edu — [Tabla de tamaños de *buffer* por switch](https://people.ucsc.edu/~warner/buffer.html): comparativa entre fabricantes, del mismo autor que [11]
- NANOG — [400G forwarding - how does it work?](https://mailman.nanog.org/pipermail/nanog/2022-August/220224.html) (hilo de 2022 sobre *pipeline* frente a *run-to-completion*; es una lista de correo y hay afirmaciones que otros participantes rebaten) (†)
- Chang-Hong Wu — [Juniper's Express 5: A 28.8Tbps Network Routing ASIC and Variations](https://hc34.hotchips.org/assets/program/conference/day2/Network%20and%20Switches/HC2022.Juniper.ChangHong_Wu.v03.pdf) (Hot Chips 34, 2022), citada en [15] (†)

**Juniper Trio y MX**

- O'Reilly — [Juniper MX Series, 2.ª ed., cap. 1: Juniper MX Architecture](https://www.oreilly.com/library/view/juniper-mx-series/9781491932711/ch01.html) (de pago) (†)
- Juniper Forums — [An Informal Guide to the Engines of Packet Forwarding](https://forums.juniper.net/t5/Routing/An-Informal-Guide-to-the-Engines-of-Packet-Forwarding/ta-p/401192) (†)
- Juniper Community — [MPC10E Deepdive](https://community.juniper.net/blogs/deepaktr/2023/03/13/mpc10e-deepdive) y [MX10000 LC480 Deepdive](https://community.juniper.net/blogs/deepaktr/2022/08/02/mx10000-lc480-deepdive) (†)
- Eswaran Srinivasan — [MX10000 LC4800 Deepdive](https://community.juniper.net/blogs/eswaran-srinivasan/2024/12/03/mx10000-lc4800-deepdive) y [LC4802 Deepdive](https://community.juniper.net/blogs/eswaran-srinivasan/2025/07/25/mx10000-lc4802-deepdive) (†)
- David Roy — [MX301 Deepdive](https://community.juniper.net/blogs/david-roy/2025/11/24/mx301-deepdive) (nov. 2025) (†)
- Los siguientes artículos de la serie de [12] (camino al host, túneles, multicast), anunciados al principio de ese post

**Juniper Express y PTX**

- Nicolas Fevrier — [Introducing PTX10002-36QDD](https://community.juniper.net/blogs/nicolas-fevrier/2024/03/19/introducing-ptx10002-36qdd) (mar. 2024) (†)
- Juniper — [PTX10002-36QDD Packet Transport Router](https://www.juniper.net/gb/en/products/routers/ptx-series/ptx10002-36qdd-packet-transport-router.html) (página de producto) (†)

**Juniper ACX7000 y Broadcom DNX**

- Nicolas Fevrier — [Everything about ACX7000](https://community.juniper.net/blogs/nicolas-fevrier/2024/03/06/everything-about-acx7000) (mar. 2024) (†)
- Nicolas Fevrier — [ACX7000 Hardware Profiles](https://community.juniper.net/blogs/nicolas-fevrier/2024/01/24/acx7000-hardware-profiles) (ene. 2024): cómo se reparte la MDB, el equivalente a los perfiles UFT (†)
- Broadcom — [88690/88800/88480/88280 Packet Processing Programming Guide](https://docs.broadcom.com/doc/88690-88800-88480-88280-Packet-Processing-Programming-Guide), enlazada en [16] (†)

**Juniper QFX**

- Parthipan TS — [Microburst Detection and Avoidance on QFX5K](https://community.juniper.net/blogs/parthipan-ts/2025/08/22/microburst-detection-and-avoidance-on-qfx5k) (ago. 2025) (†)
- Juniper Blog — [Post sobre Q5 y HMC en QFX10000](https://blogs.juniper.net/?p=20215) (†)
- O'Reilly — [Juniper QFX10000 Series, cap. 4: Performance and Scale](https://www.oreilly.com/library/view/juniper-qfx10000-series/9781491922248/ch04.html) (de pago) (†)
- Riti Sharma — [Post sobre el switch refrigerado por líquido QFX5250-64OE-L](https://community.juniper.net/blogs/riti-sharma/2026/06/17/industry-first-16t-liquid-cooled-sw-qfx5250-64oe-l/) (jun. 2026) (†)
