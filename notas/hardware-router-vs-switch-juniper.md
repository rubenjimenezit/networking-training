# Hardware de routers vs. switches: el caso Juniper

Actualizado: 12 de diciembre de 2026

Punto de partida: [Hardware Differences between Routers and Switches](https://blog.ipspace.net/2021/11/router-switch-hardware/) (Ivan Pepelnjak, ipSpace, noviembre de 2021), en la Fase 0 del [training](../README.md).

> **Cómo se ha construido este documento.** Desde la sesión donde lo he redactado, la red no permitía descargar páginas de `juniper.net`, `community.juniper.net` ni `blog.ipspace.net`. Los datos proceden de los extractos que devolvía el buscador web para cada artículo, no de una lectura completa. Cada dato lleva su fuente. Los apartados marcados como **(interpretación)** son conclusiones mías a partir de esas fuentes, no afirmaciones de los autores. Las cifras de producto proceden casi siempre de Juniper (fabricante): son fiables para el detalle técnico, pero no son neutrales. Antes de usar una cifra para dimensionar un diseño, contrástala con el datasheet o la documentación de tu versión de Junos.

---

## 1. La pregunta de partida: ¿hay diferencia de hardware?

Según el artículo de ipSpace [1], la respuesta corta es **sí**, aunque la frontera es difusa:

- Los dispositivos que no necesitan funciones complejas a alta velocidad (por ejemplo, miles de colas de salida con clasificadores por flujo) usan ASIC más sencillos. Los fabricantes que quieren cobrar un precio *premium* construyen el ASIC más complejo que pueden y llaman al equipo "router".
- Pepelnjak cita el **Juniper EX9200** como contraejemplo: un "switch" con silicio de clase router (ver apartado 6).
- Dentro del mundo *merchant silicon* también hay diferencias: Broadcom **Tomahawk** (pensado para *spine*) tiene soporte limitado de VXLAN, mientras que **Trident-3** (pensado para *leaf*) hace *bridging* y *routing* VXLAN.
- Un ASIC de data center con *buffers* profundos como Broadcom **Jericho** podría hacer de router de borde WAN, pero con capacidades bastante limitadas.

Dos artículos de seguimiento matizan la idea:

- **Dmytro Shypovalov** (diciembre de 2021) [2] recuerda el origen histórico: un router se definía como el equipo que reenvía según información de capa 3, y un switch según capa 2. Pepelnjak concluye en ese post que no tiene ni idea de dónde cae la línea.
- **Aaron Glenn** (enero de 2022) [3] resume que añadir memoria y *pipelines* algo más largos o complejos convierte un ASIC de *switching* en uno de "*routing*".

### Las tres dimensiones que separan un ASIC de "switch" de uno de "router" (interpretación)

A partir de [1]–[3] y de los casos Juniper de los apartados siguientes, las diferencias se concentran en tres ejes:

| Eje | ASIC típico de switch | ASIC típico de router |
| --- | --- | --- |
| **Memoria para tablas (FIB, MAC, filtros)** | On-chip (SRAM/TCAM), compartida entre tablas; decenas o cientos de miles de entradas | Memoria externa o en el encapsulado (DRAM, HBM) además de cachés on-chip; millones de rutas |
| **Buffer de paquetes** | Shallow buffer on-chip (decenas de MB por chip) | Deep buffer externo (GB por chip), medible en decenas de milisegundos por puerto |
| **Flexibilidad del procesamiento** | *Pipeline* fijo de etapas; las funciones vienen dadas por el silicio | Procesadores programables (microcódigo, *run-to-completion*) o *pipelines* más largos; más colas, más encapsulados, más contadores |

Más memoria y más flexibilidad cuestan área de silicio, consumo y dinero; por eso un switch de data center ofrece más Tbps por euro y por vatio, y un router más escala y funciones por puerto.

---

## 2. Mapa del portfolio Juniper por silicio

| Familia | Rol típico | Silicio | Origen | Fuente |
| --- | --- | --- | --- | --- |
| QFX5000 (QFX5100, 5110, 5120, 5130, 5200, 5210, 5220…) | Leaf / spine de data center | Broadcom Trident y Tomahawk | *Merchant* | [4], [5] |
| QFX10000 (QFX10002, 10008, 10016) | Spine / core de DC con *deep buffer* | Juniper Q5 + memoria HMC | Propio | [8], [9], [10] |
| EX9200 | Core de campus | Juniper One (según el datasheet) | Propio | [16], [17] |
| MX (MX304, MX10004, MX10000 con LC9600/LC4800, MPC…) | Borde de servicios (PE, BNG, peering) | Juniper Trio | Propio | [11]–[14] |
| PTX (PTX10002-36QDD, PTX10000…) | Core / transporte, DCI, peering | Juniper Express | Propio | [18], [19] |
| ACX7000 (ACX7100, ACX7509…) | Metro / acceso de operador | Broadcom Jericho2 / Qumran2 (familia DNX) | *Merchant* | [20], [21] |

**(Interpretación)** Juniper ilustra bien el argumento de Pepelnjak: usa *merchant silicon* de Broadcom en los extremos donde el coste por puerto manda (QFX5000 en DC, ACX7000 en metro) y silicio propio donde vende escala o funciones (MX, PTX, QFX10000). El ACX7000 muestra además que un router puede construirse con *merchant silicon* si el chip es de la familia *deep buffer* (Jericho), justo el caso que [1] menciona.

---

## 3. QFX5000: el switch "de libro" (Broadcom Trident/Tomahawk)

### 3.1 Buffer pequeño, on-chip y compartido

- Los QFX5K usan ASIC Broadcom de las series Trident y Tomahawk, con un *buffer* on-chip poco profundo que ofrece baja latencia [4].
- Todo paquete que entra en el *pipeline* de ingreso se guarda en el *buffer* central de la **MMU** (*Memory Management Unit*) hasta su salida. El *buffer* se asigna en **celdas** cuyo tamaño depende de la plataforma [4].
- El *buffer* se divide en un **pool dedicado** (reservado por puerto/cola) y un **pool compartido**. Cuanto mayor es el compartido, menor es el dedicado y más flujos agotan su reserva y compiten por el compartido; la reserva dedicada evita la competencia permanente [4].
- Ejemplo citado en la versión de 2023 del post: un **QFX5120 tiene 32 MB de *buffer*** (27 MB compartidos + 5 MB dedicados) [4].
- La documentación de Junos da **12 MB** de *buffer* común para QFX5100 y EX4600. Cuando el pool dedicado de un puerto se agota, el switch absorbe las ráfagas con el compartido, y cambiar la configuración de *buffers* es disruptivo [6].
- Cuando la capacidad del *buffer* se agota, el switch empieza a descartar paquetes; Juniper trata la detección de *microbursts* en QFX5220/5130/5230/5240 en un post dedicado [5].

Como referencia de órdenes de magnitud en el silicio Broadcom: unas transparencias del taller de ASIC de DENOG12 dan **Trident2: 1,2 Tbit/s con 12 MB de *buffer*** y **Trident3: 3,2 Tbit/s con 32 MB** [7]. Son cifras de generaciones antiguas.

**(Interpretación)** 32 MB repartidos entre todos los puertos de un switch de 100G equivalen a muy poco tiempo de cola por puerto: es la razón por la que estos equipos son excelentes para tráfico este-oeste con RTT de microsegundos y poco adecuados para absorber congestión en enlaces WAN con RTT de decenas de milisegundos.

### 3.2 Tablas: la Unified Forwarding Table (UFT)

- En los QFX5K, la memoria de tablas es **una sola tabla compartida** que agrupa entradas **MAC**, **host L3** y **LPM** (*longest prefix match*), con reparto configurable mediante **perfiles** [22].
- La documentación de UFT habla de cinco perfiles, cada uno con máximos distintos por tipo de entrada. El QFX5120 figura entre las plataformas soportadas; los perfiles se configuran bajo `[edit chassis forwarding-options]` [22].
- Las rutas IPv4 /32 e IPv6 /128 se guardan en la tabla de host, no en la LPM; existe una opción (`no-host-as-lpm`) que impide que entradas de host desborden hacia la LPM [22].
- Hay perfiles específicos para EVPN-VXLAN con GBP (por ejemplo `vxlan-gbp-l3-profile`) que soportan el QFX5120 [23].

No he podido obtener las cifras exactas por perfil del QFX5120: consúltalas en la página "Understanding the Unified Forwarding Table" de la documentación de tu release.

**(Interpretación)** Este es el compromiso clásico de un ASIC de switch: la memoria está dentro del chip y es finita, así que ampliar la tabla MAC reduce la de prefijos y viceversa. Un QFX5K no puede llevar una tabla de Internet completa, cosa que un MX o un PTX sí hacen.

---

## 4. QFX10000: un "switch" con memoria de router (Q5 + HMC)

- El QFX10000 usa el ASIC propio **Q5** acoplado a memoria externa **HMC** (*Hybrid Memory Cube*, una memoria 3D), lo que permite *buffering* de hasta **100 ms por puerto de salida** [8].
- La página del QFX10002 habla de hasta **24 GB de *buffer*** total [9].
- Un *solution brief* de 2017 explica el porqué: con la tecnología de memoria anterior solo se podía escalar una dimensión, o la E/S o la memoria de *buffer* y FIB; la combinación Q5 + HMC permite escalar ambas a la vez [10].
- Las dos fuentes de Juniper no coinciden en el *throughput* por chip Q5: el blog dice 500 Gbps (con 1,25 Tbps de interfaz hacia la HMC) [8] y el datasheet del QFX10002 dice 1 Tbps [9]. No puedo confirmar cuál es correcta.

**(Interpretación)** El QFX10000 es la prueba de que la etiqueta "switch" no define el hardware: por memoria de *buffer* y de tablas está más cerca de un router que de un QFX5K. Esto encaja con la conclusión de [2] y [3].

---

## 5. MX y Trio: el procesador de red programable

### 5.1 Modelo *run-to-completion*

- Trio es un PFE (*Packet Forwarding Engine*) **run-to-completion**: los paquetes se procesan en **PPE** (*Packet Processing Engines*) programados con **microcódigo**; un paquete se queda en un PPE hasta completar su tarea o ceder el control explícitamente [11], [12].
- Los PPE hacen el *parsing*, la búsqueda (*lookup*), el filtrado, la clasificación y la encapsulación [12].
- En la primera generación de Trio, descrita en el libro de O'Reilly sobre el MX, el **Lookup Block** tenía procesadores multinúcleo y multihilo, hacía todo el procesamiento de cabeceras (rutas, MAC) en una sola pasada sin importar su complejidad, usaba **RLDRAM** y devolvía las cabeceras modificadas al **Buffering Block** [13].
- Como el microcódigo es actualizable, se pueden añadir funciones y extensiones de protocolo sin cambiar el hardware (según resúmenes del anuncio de Trio 6 recopilados por el buscador; no he podido leer el anuncio original) [14].

**(Interpretación)** Este es el contraste con el *pipeline* fijo de un Trident/Tomahawk: en un *pipeline* cada etapa hace una cosa y el número de etapas es fijo; en *run-to-completion* el mismo motor puede hacer más trabajo por paquete (más encapsulados, más búsquedas) a costa de procesar menos paquetes por segundo. Es lo que necesita un router de borde con miles de clientes, colas y filtros.

### 5.2 Trio 6 en cifras

Datos del *walkthrough* de Trio 6 de David Roy y Nicolas Fevrier (octubre de 2024) [11] y del *deep dive* del LC9600 [12]:

| Elemento | Dato |
| --- | --- |
| Estructura | Cada encapsulado Trio 6 tiene **2 slices** (PFE) de **800 Gbps** cada uno [11] |
| Fabric | El reenvío dentro de un slice no pasa por *fabric*; entre slices sí, sin camino directo [11] |
| Lookup | **80 PPE**, cada uno con **20 contextos** (hilos) [11] |
| Buffer on-chip | **OCPMem**: 32 MB por slice [11] |
| Buffer externo | **Pmem**: 4 GB por Trio 6, en HBM (*High Bandwidth Memory*) dentro del encapsulado [11] |
| Memoria de tablas | Cachés SRAM on-chip para accesos rápidos; **DDMem** (en DRAM) para FIB y tablas MAC a gran escala [11] |
| Proceso | 7 nm, 1,2 GHz [12] |
| LC9600 | 6 ASIC Trio 6 → **9,6 Tbps** por slot [12] |
| Plataformas | MX304, MX10004, MX10000 LC9600 y LC4800 [11], [14] |

**(Cálculo propio)** 2 slices × 800 Gbps = 1,6 Tbps por chip, y 6 chips × 1,6 Tbps = 9,6 Tbps, lo que cuadra con la cifra de 1,6 Tb/s por Trio 6 que publicó SDxCentral [15] y con los 9,6 Tbps del LC9600.

**(Interpretación)** Compara los 32 MB de OCPMem por slice con los 4 GB de Pmem en HBM: el chip combina un *buffer* rápido on-chip (similar al de un switch) con un *delay bandwidth buffer* externo dos órdenes de magnitud mayor. Esa memoria externa es exactamente el "añadir memoria" que describe Aaron Glenn [3].

---

## 6. EX9200: el contraejemplo de Pepelnjak

- El datasheet de Juniper dice que el EX9200 se basa en el silicio propio **Juniper One** y que su Routing Engine usa la misma arquitectura que los routers de Juniper [16].
- Computerworld (2013) afirmaba que el EX9200 se basa en el MX y usa el mismo ASIC One/Trio, aunque chasis, tarjetas, *fabric*, Routing Engines y software no son intercambiables con el MX [17].

No he podido confirmar con documentación técnica actual la relación exacta entre Juniper One y Trio. Lo que sí está documentado es que el EX9200 no usa *merchant silicon* de switch, y por eso [1] lo pone como ejemplo de "switch" con hardware de router.

---

## 7. PTX y Express: router de core de alta densidad

- **Express 5** es una familia de ASIC basada en **chiplets**, que Juniper describe como la primera de la industria con ese diseño. Tiene dos chiplets principales (X y F) combinables en distintos encapsulados; el chiplet X ofrece 14,4 Tbps de SerDes WAN [18].
- El encapsulado **BXX** (dos chiplets X) da **28,8 Tbps** y se usa en sistemas fijos como el **PTX10002-36QDD** (36×800GbE o 72×400GbE) [18], [19].
- MACsec en todos los puertos a cualquier velocidad, incluido 800GE [18].
- Juniper cita una mejora del 49 % en vatios por gigabit frente a Express 4 [18].
- Escala citada por Juniper: más de **10 millones de entradas de FIB**, 8 millones de contadores y más de 100.000 túneles SR [18], [19].
- El datasheet menciona una "arquitectura de memoria 3D" integrada en el diseño base [19]. No he podido confirmar en una fuente fiable si Express 5 usa HBM ni cómo reparte esa memoria entre *buffer* y tablas.

**(Interpretación)** Express ocupa un punto intermedio: mucha más capacidad (Tbps) por chip que Trio, con escala de FIB de router (millones de rutas), pero orientado a transporte eficiente y no a la riqueza de servicios por cliente del MX. Juniper lo posiciona para core y DCI [14].

---

## 8. ACX7000: un router construido con *merchant silicon* (Broadcom DNX)

- El ACX7100-32C y el ACX7100-48L fueron los primeros ACX con la generación **Jericho2** [20]. El ACX7509 usa dos **Jericho2c** con Junos EVO y se posiciona por su *deep buffer* y su escala de routing [21].
- Arquitectura de *buffer* del Jericho2 [20]:
  - Los paquetes se guardan normalmente en el *buffer* on-chip de ingreso; solo cuando una cola se congestiona pasan al ***Delay Bandwidth Buffer* (DBB)** externo.
  - Ejemplo: 32 MB on-chip de ingreso (16 MB por *core*), **8 GB** off-chip compartidos y 12 MB on-chip de salida (6 MB por *core*).
  - La **MDB** (*Modular DataBase*) almacena información de operación (tablas), no paquetes.
- Los posts de Nicolas Fevrier describen además la arquitectura **VOQ** (*Virtual Output Queues*) del *pipeline* DNX [24].

**(Interpretación)** El ACX7000 muestra que la línea entre "switch" y "router" no es *merchant* vs. propio, sino qué familia de chip se elige: Jericho (DNX, *deep buffer*, VOQ, memoria externa) frente a Trident/Tomahawk (XGS, *shallow buffer* on-chip). Es el caso que [1] señala cuando habla de usar Jericho en el borde WAN.

---

## 9. Resumen para recordar (interpretación)

1. **"Switch" y "router" son etiquetas comerciales**; lo que importa es qué memoria tiene el ASIC (tablas y *buffer*) y cuánta flexibilidad de procesamiento ofrece.
2. **QFX5000** (Trident/Tomahawk): MB de *buffer* on-chip y una tabla compartida (UFT) → leaf/spine de DC, no tabla de Internet completa.
3. **QFX10000** (Q5 + HMC) y **EX9200** (Juniper One): "switches" con hardware de router.
4. **MX** (Trio): *run-to-completion* programable, GB de *buffer* en HBM, FIB en DRAM → borde de servicios.
5. **PTX** (Express): Tbps por chip con escala de FIB de router → core.
6. **ACX7000** (Jericho2): *merchant silicon* de clase router → metro.

### Preguntas para autoevaluarte

- ¿Por qué un QFX5120 con 32 MB de *buffer* puede ir bien como leaf pero mal como router de borde hacia Internet?
- ¿Qué gana y qué pierde Trio frente a un *pipeline* fijo?
- ¿Qué tienen en común un QFX10002 y un ACX7509 que no tiene un QFX5120?
- Si eliges un perfil UFT que prioriza MAC, ¿qué pierdes?

---

## Referencias en las que se basa este documento

Todas consultadas a través de búsqueda web el 12 de diciembre de 2026 (ver la nota del principio).

1. Ivan Pepelnjak — [Hardware Differences between Routers and Switches](https://blog.ipspace.net/2021/11/router-switch-hardware/) (ipSpace, nov. 2021)
2. ipSpace — [Response: Hardware Differences between Routers and Switches](https://blog.ipspace.net/2021/12/response-router-switch-hardware/) (aportación de Dmytro Shypovalov, dic. 2021)
3. ipSpace — [More: Hardware Differences between Routers and Switches](https://blog.ipspace.net/2022/01/more-router-switch-hardware/) (aportación de Aaron Glenn, ene. 2022)
4. Parthipan TS — [QFX5K Series Switches Packet Buffer Architecture](https://community.juniper.net/blogs/parthipan-ts/2025/04/25/qfx5k-series-switches-packet-buffer-architecture) (Juniper Community, abr. 2025) y su versión anterior [QFX5K packet buffer architecture tech post](https://community.juniper.net/discussion/qfx5k-packet-buffer-architecture-tech-post)
5. Parthipan TS — [Microburst Detection and Avoidance on QFX5K](https://community.juniper.net/blogs/parthipan-ts/2025/08/22/microburst-detection-and-avoidance-on-qfx5k) (Juniper Community, ago. 2025)
6. Juniper — [Understanding CoS Buffer Configuration (QFX)](https://www.juniper.net/documentation/us/en/software/junos/traffic-mgmt-qfx/topics/concept/cos-qfx-series-buffer-configuration-understanding.html)
7. DENOG12 — [Day0 workshop: ASIC](https://www.denog.de/media/DENOG12/Day0_workshop_ASIC.pdf) (transparencias)
8. Juniper Blog — [Post sobre Q5 y HMC en QFX10000](https://blogs.juniper.net/?p=20215)
9. Juniper — [QFX10002 Switch](https://www.juniper.net/gb/en/products/switches/qfx-series/qfx10002-spine-and-core-switches.html) y [QFX10002 Datasheet](https://www.juniper.net/gb/en/products/switches/qfx-series/qfx10002-fixed-ethernet-switches-datasheet.html)
10. Juniper — [100 Gigabit Ethernet for High Performance Computing with QFX10000 Switches](https://techwiki.juniper.net/content/dam/www/assets/solution-briefs/br/pt/100-gigabit-ethernet-for-high-performance-computing-with-qfx10000-switches.pdf) (solution brief, 2017)
11. David Roy y Nicolas Fevrier — [Trio 6 Packet Walkthrough](https://community.juniper.net/blogs/david-roy/2024/10/31/trio-6-packet-walkthrough) (Juniper Community, oct. 2024)
12. Autor con usuario `deepaktr` — [MX10000 LC9600 Deepdive](https://community.juniper.net/blogs/deepaktr/2022/06/29/mx10000-lc9600-deepdive) (Juniper Community, jun. 2022)
13. O'Reilly — [Juniper MX Series (1.ª ed.), sección sobre Trio](https://www.oreilly.com/library/view/juniper-mx-series/9781449358143/ch01s03.html) (describe la primera generación de Trio)
14. Juniper — [Juniper Scales Edge and Core Routing with Next-gen Trio and Express ASICs](https://juniper.net/us/en/the-feed/topics/metro/juniper-scales-edge-and-core-routing-with-next-gen-trio-and-expr.html) y la cobertura de [TechTarget](https://techtarget.com/searchnetworking/news/252512454/Juniper-announces-routers-line-card-using-new-Trio-6-ASIC) (ene. 2022)
15. SDxCentral — [Juniper guns for Cisco, Nokia with revamped routing silicon](https://www.sdxcentral.com/articles/news/juniper-guns-for-cisco-nokia-with-revamped-routing-silicon/2022/01/) (ene. 2022)
16. Juniper — [EX9200 Ethernet Switch Datasheet](https://www.juniper.net/gb/en/products/switches/ex-series/ex9200-ethernet-switch-datasheet.html)
17. Computerworld NZ — [Juniper uncorks its core SDN switch earlier than expected](https://www2.computerworld.co.nz/article/457605/juniper_uncorks_its_core_sdn_switch_earlier_than_expected/) (2013)
18. Dmitry Shokarev — [Express 5 Overview](https://community.juniper.net/blogs/dmitry-shokarev1/2024/03/12/express-5-overview) (Juniper Community, mar. 2024) y Shreeram Siddhaye — [Introducing the PTX10002-36QDD Packet Transport Router](https://www.juniper.net/us/en/the-feed/topics/400g-and-800g/introducing-the-ptx10002-36qdd-packet-transport-router.html)
19. Juniper — [PTX10002-36QDD Packet Transport Router](https://www.juniper.net/gb/en/products/routers/ptx-series/ptx10002-36qdd-packet-transport-router.html) y [PTX10002 Datasheet](https://juniper.net/br/pt/products/routers/ptx-series/ptx10002-fixed-configuration-packet-transport-routers-datasheet.html)
20. Nicolas Fevrier — [Building the ACX7000 Series: the PFE](https://community.juniper.net/blogs/nicolas-fevrier/2022/06/25/building-the-acx7000-series-the-pfe) (Juniper Community, jun. 2022)
21. Nicolas Fevrier — [ACX7509 Deepdive](https://community.juniper.net/blogs/nicolas-fevrier/2022/11/14/acx7509-deepdive) (Juniper Community, nov. 2022)
22. Juniper — [Layer 2 Forwarding Tables / Unified Forwarding Table](https://juniper.net/documentation/us/en/software/junos/multicast-l2/topics/topic-map/layer-2-forwarding-tables.html) y [QFX5120 Switch](https://www.juniper.net/gb/en/products/switches/qfx-series/qfx5120-data-center-switches.html)
23. Juniper — [EVPN-VXLAN GBP Profiles](https://www.juniper.net/documentation/us/en/software/junos/evpn/topics/concept/evpn-vxlan-gbp-profiles.html)
24. Nicolas Fevrier — [VOQ and DNX Pipeline](https://community.juniper.net/blogs/nicolas-fevrier/2022/07/27/voq-and-dnx-pipeline) (Juniper Community, jul. 2022)

## Para profundizar

Lecturas que no he usado como base (o solo de forma marginal) y que amplían el tema. Están ordenadas de más general a más específica.

**Conceptos generales de ASIC**

- ipSpace — [Video: Types of Switching ASICs](https://blog.ipspace.net/2023/05/video-types-asics/) (2023)
- ipSpace — [Data Center Switching ASICs Tradeoffs](https://blog.ipspace.net/2022/06/data-center-switching-asic-tradeoffs/) (2022)
- ipSpace — [Beware of Vendors Bringing White Papers](https://blog.ipspace.net/2022/06/beware-vendors-bringing-whitepapers/) (2022): crítica a un white paper de Juniper sobre *buffers*; útil para leer con espíritu crítico las fuentes de fabricante de este documento
- ipSpace — [Worth Reading: Understanding Table Sizes on the Arista 7050QX-32](https://blog.ipspace.net/2021/01/worth-reading-7050qx-table-sizes/) (2021): el mismo problema de tablas compartidas que la UFT, en otro fabricante
- Cloudflare — [ASICs at the Edge](https://blog.cloudflare.com/asics-at-the-edge): la visión de un operador
- people.ucsc.edu — [Tabla de tamaños de buffer por switch](https://people.ucsc.edu/~warner/buffer.html) y la ficha del [QFX5120-48T](https://people.ucsc.edu/~warner/Bufs/qfx5120.html): comparativa de tamaños de *buffer* entre fabricantes
- NANOG — [400G forwarding - how does it work?](https://mailman.nanog.org/pipermail/nanog/2022-August/220224.html) (hilo de 2022 sobre *pipeline* vs. *run-to-completion*; es una lista de correo y hay afirmaciones que otros participantes rebaten)

**Juniper Trio y MX**

- O'Reilly — [Juniper MX Series, 2.ª ed., cap. 1: Juniper MX Architecture](https://www.oreilly.com/library/view/juniper-mx-series/9781491932711/ch01.html)
- Juniper Forums — [An Informal Guide to the Engines of Packet Forwarding](https://forums.juniper.net/t5/Routing/An-Informal-Guide-to-the-Engines-of-Packet-Forwarding/ta-p/401192)
- Usuario `deepaktr` — [MPC10E Deepdive](https://community.juniper.net/blogs/deepaktr/2023/03/13/mpc10e-deepdive) y [MX10000 LC480 Deepdive](https://community.juniper.net/blogs/deepaktr/2022/08/02/mx10000-lc480-deepdive)
- Eswaran Srinivasan — [MX10000 LC4800 Deepdive](https://community.juniper.net/blogs/eswaran-srinivasan/2024/12/03/mx10000-lc4800-deepdive) y [LC4802 Deepdive](https://community.juniper.net/blogs/eswaran-srinivasan/2025/07/25/mx10000-lc4802-deepdive)
- David Roy — [MX301 Deepdive](https://community.juniper.net/blogs/david-roy/2025/11/24/mx301-deepdive) (nov. 2025)
- Juniper — [MX Series QoS on Trio FAQ](https://juniper.net/documentation/en_US/junos13.1/topics/reference/general/mx-series-qos-trio-faq.html) (Junos 13.1; antiguo pero explica las colas en Trio)

**Juniper Express y PTX**

- Nicolas Fevrier — [Introducing PTX10002-36QDD](https://community.juniper.net/blogs/nicolas-fevrier/2024/03/19/introducing-ptx10002-36qdd) (mar. 2024)
- Juniper — [PTX 800GE (and Double Density 400GE) Routing Solutions](https://juniper.net/us/en/the-feed/topics/400g-and-800g/juniper-networks-ptx-800ge-and-double-density-400ge-routing-solutions.html)

**Juniper ACX7000 y Broadcom DNX**

- Nicolas Fevrier — [Everything about ACX7000](https://community.juniper.net/blogs/nicolas-fevrier/2024/03/06/everything-about-acx7000) (mar. 2024)
- Nicolas Fevrier — [ACX7000 Hardware Profiles](https://community.juniper.net/blogs/nicolas-fevrier/2024/01/24/acx7000-hardware-profiles) (ene. 2024): el equivalente a los perfiles UFT en Jericho2

**Juniper QFX**

- Juniper — [QFX10002 Datasheet](https://www.juniper.net/gb/en/products/switches/qfx-series/qfx10002-fixed-ethernet-switches-datasheet.html) y [QFX10000 Modular Datasheet](https://www.juniper.net/gb/en/products/switches/qfx-series/qfx10000-modular-ethernet-switches-datasheet.html)
- Juniper — [QFX5120 System Overview](https://juniper.net/documentation/us/en/hardware/qfx5120/topics/topic-map/qfx5120-system-overview.html)
- Riti Sharma — [Post sobre el switch refrigerado por líquido QFX5250-64OE-L](https://community.juniper.net/blogs/riti-sharma/2026/06/17/industry-first-16t-liquid-cooled-sw-qfx5250-64oe-l/) (jun. 2026): un QFX5K reciente
