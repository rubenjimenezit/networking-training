# Training de networking: blogs técnicos organizados por temática y nivel

Actualizado: 18 de diciembre de 2026 (añadidos artículos de HPE Juniper Techpost y track de miscelánea)

## Cómo usar este training

Cada track temático va de L1 a L4 y se lee en ese orden; no hace falta terminar un track para empezar otro, pero sí respetar el orden dentro de cada uno.

| Nivel | Qué significa | Cómo trabajarlo |
| --- | --- | --- |
| L1 — Conceptos | El “por qué” y la idea general; poco detalle de implementación | Lectura rápida, una frase de resumen por artículo |
| L2 — Mecánica | Cómo funciona el protocolo paso a paso (mensajes, estados, tablas) | Reproducirlo en el lab y mirar la salida de `show` |
| L3 — Diseño | Trade-offs, escalado, arquitecturas reales, errores habituales | Escribir una decisión de diseño propia con pros y contras |
| L4 — Internals | Casos límite, RFCs, interoperabilidad, comportamiento de vendor | Contrastar con RFC/documentación Juniper y con capturas de paquetes |

Reglas prácticas:

- Cada artículo L2 o superior se cierra con un lab, aunque sea mínimo (EVE-NG con Junos, o containerlab/netlab para iterar rápido).
- Las fuentes con más antigüedad siguen siendo válidas para fundamentos de protocolo; para sintaxis y features de vendor, verifica siempre contra la documentación actual.
- Los enlaces de este documento apuntan a páginas comprobadas el día de la fecha; donde un artículo concreto no se ha podido verificar, se indica la página de categoría o serie en su lugar.

## Directorio de blogs

Estas once fuentes cubren la mayor parte del training: ipSpace como columna vertebral, Network Fun-Times y HPE Juniper Techpost para trasladar conceptos a Junos, y Routingcraft/Vincent Bernat para los niveles L4. Todas se han comprobado activas o accesibles a fecha de este documento.

| Fuente | Autor | Foco principal | Niveles | Por qué te encaja |
| --- | --- | --- | --- | --- |
| [ipSpace.net blog — Technology Resources](https://blog.ipspace.net/series/) | Ivan Pepelnjak | Routing, BGP, EVPN, DC, automatización, fundamentos | L1–L4 | Las páginas de tag y serie ya agrupan cientos de posts por tema; es el índice maestro de este training |
| [Network Fun-Times](https://www.networkfuntimes.com) | Chris Parker (JNCIE-SP, instructor Juniper) | Junos, BGP, MPLS, SR-MPLS, CoS | L1–L3 | Explica en Junos lo que ipSpace explica de forma agnóstica; muy didáctico |
| [Routingcraft](https://routingcraft.net/generating-an-optimal-segment-list-for-sr-te/) | Dmytro Shypovalov (ex-TAC Arista y Cisco) | Internals de OSPF/IS-IS/BGP, EVPN, SR-TE | L3–L4 | Pocas entradas, pero de profundidad excepcional; Ivan lo recomienda repetidamente |
| [Vincent Bernat](https://vincent.bernat.ch/en/blog/2017-vxlan-bgp-evpn) | Vincent Bernat | Networking en Linux, VXLAN/EVPN con FRR, BGP al host, STP | L2–L4 | Reproduce EVPN en Linux paso a paso; ideal para entender qué hace el plano de datos |
| [Lost in Transit](https://lostintransit.se/) | Daniel Dib (CCDE, CCIE) | Diseño, QoS, vPC/EVPN, mentalidad de arquitecto | L1–L3 | Notas de estudio CCDE muy claras; buena categoría de QoS |
| [Rule 11](https://rule11.tech/) | Russ White (CCDE, IETF) | Teoría de protocolos, complejidad, diseño | L3 | Enseña a razonar trade-offs en lugar de recetas |
| [APNIC Blog](https://blog.apnic.net/) | Varios (operadores, IXPs, investigadores) | BGP en Internet, seguridad de routing, EVPN en IXPs | L2–L4 | Agrega posts invitados de autores de esta lista con revisión editorial |
| [Network to Code blog](https://networktocode.com/blog/) | Equipo NTC | Automatización, Source of Truth, Nautobot, telemetría | L1–L3 | Series progresivas (principios, datos estructurados); conecta con tu trabajo con NetBox |
| [netdevops.me](https://netdevops.me) | Roman Dodin (mantenedor de containerlab) | containerlab, gNMI, YANG | L2–L3 | Laboratorios reproducibles y telemetría moderna |
| [HPE Juniper Techpost](https://techpost.hpe.com/) | Ingenieros de HPE Juniper (Nicolas Fevrier, David Roy, Moshiko Nayman, Karel Hendrych, Sharada Yeluri, entre otros) | Junos y Junos EVO (la versión de Junos sobre Linux de PTX, ACX y los QFX recientes): hardware, BGP, SR/SRv6, SRX, telemetría, IA | L2–L4 | Detalle de implementación en Junos que no cubre ningún blog independiente; es un fabricante, así que no es neutral en las comparativas |
| [Engineering at Meta — Networking](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/) | Ingenieros de red de Meta | Redes RoCE para entrenamiento de IA a escala | L3–L4 | Caso real y documentado de fabric de GPUs con RoCE |

Laboratorios gratuitos que acompañan a las lecturas de ipSpace: [netlab](https://netlab.tools/), [BGP labs](https://bgplabs.net/), [IS-IS labs](https://isis.bgplabs.net/) y [VXLAN/EVPN labs](https://evpn.bgplabs.net/). Para QoS en Junos, el libro gratuito [Day One: Advanced Junos CoS Troubleshooting Cookbook](https://www.juniper.net/documentation/en_US/day-one-books/AdvancedJunosCoSCookbook_v2.pdf) cubre el nivel L4.

Los tracks de cloud, seguridad y observabilidad añaden tres fuentes de fabricante, útiles para detalle vigente: [Microsoft Learn — Azure Virtual WAN](https://learn.microsoft.com/en-gb/Azure/virtual-wan/about-virtual-hub-routing), la [documentación de PAN-OS](https://docs.paloaltonetworks.com/pan-os/11-0/pan-os-networking-admin/configure-interfaces/virtual-wire-interfaces/layer-2-and-layer-3-packets-over-a-virtual-wire) y el [blog de Kentik](https://www.kentik.com/kentipedia/network-telemetry/).

## Fase 0 — Fundamentos y routing genérico

Esta fase es corta (1–2 semanas) y sirve de base común a todos los tracks: cómo se reenvía un paquete, qué pasa cuando falla un enlace y por qué los protocolos de routing son complejos.

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Networking Fundamentals (índice)](https://blog.ipspace.net/tag/networking-fundamentals/) | ipSpace | Elegir 5 posts que cubran huecos propios |
| L1 | [Packet Forwarding Basics (serie)](https://blog.ipspace.net/series/forwarding/) | ipSpace | Dibujar RIB → FIB → plano de datos |
| L2 | [Hardware Differences between Routers and Switches](https://blog.ipspace.net/2021/11/router-switch-hardware) | ipSpace (con aportación de Dmytro Shypovalov) | Relacionarlo con tus QFX/EX/MX; ampliación en [notas/hardware-router-vs-switch-juniper.md](notas/hardware-router-vs-switch-juniper.md) |
| L2 | [What Exactly Happens after a Link Failure?](https://blog.ipspace.net/2020/12/what-happens-after-link-failure/) | ipSpace | Tirar un enlace en el lab y cronometrar la convergencia |
| L2 | [Packet Forwarding and Routing over Unnumbered Interfaces](https://blog.ipspace.net/2021/05/routing-unnumbered-interfaces/) | ipSpace | Comparar con `unnumbered-address` en Junos |
| L3 | [Why Is OSPF (and BGP) More Complex than STP?](https://blog.ipspace.net/2023/04/stp-ospf-bgp-complexity/) | ipSpace | Resumir el argumento en 5 líneas |
| L3 | [Link-State Routing Protocols Are Eventually Consistent](https://blog.ipspace.net/2021/02/routing-protocols-eventually-consistent/) | ipSpace | — |
| L3 | [Rapid Convergence After a Failure (serie)](https://blog.ipspace.net/series/fast-failover/) | ipSpace | Probar BFD en el lab |
| L3 | [Rule 11](https://rule11.tech/) — posts de diseño y complejidad | Russ White | Leer en paralelo, 1 post por semana |
| L4 | [Routing Protocols: Perfect Example of RFC 1925 Rule 5](https://blog.ipspace.net/2017/10/routing-protocols-perfect-example-of/) | ipSpace | Leer RFC 1925 (es corto) |

**Silicio y hardware de reenvío (HPE Techpost)**

Amplían la lectura de hardware de router vs. switch y las notas de [notas/hardware-router-vs-switch-juniper.md](notas/hardware-router-vs-switch-juniper.md).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Networking Chips vs GPUs/CPUs](https://techpost.hpe.com/articles/networking-chips-vs-gpuscpus/article/) | HPE Techpost (Sharada Yeluri) | Resumir qué hace distinto a un ASIC (chip diseñado para una sola función) de red frente a una CPU o una GPU |
| L1 | [From QFX5100 to QFX5120](https://techpost.hpe.com/articles/from-qfx5100-to-qfx5120/article/) | HPE Techpost (Nicole Henry) | Útil si aún quedan QFX5100 (ya sin soporte) por sustituir |
| L3 | [Longest Prefix Matching in Networking Chips](https://techpost.hpe.com/articles/longest-prefix-matching-in-networking-chips/article/) | HPE Techpost (Sharada Yeluri) | Cómo implementa el hardware el LPM (longest prefix match: elegir la ruta más específica que contiene la IP destino) |
| L3 | [Flexible pipeline](https://techpost.hpe.com/articles/flexible-packet-processing-pipelines/article/) | HPE Techpost (Sharada Yeluri) | Comparar pipeline fijo (switch) con procesamiento programable (router) |
| L3 | [Tearing down the memory wall](https://techpost.hpe.com/articles/tearing-down-memory-wall/article/) | HPE Techpost (Sharada Yeluri) | Relacionar la HBM (memoria apilada junto al chip, de gran ancho de banda) con los buffers profundos de MX/PTX |
| L4 | [Trio 6 Packet Walkthrough](https://techpost.hpe.com/articles/trio-6-packet-walkthrough/article/) | HPE Techpost (David Roy) | Seguir un paquete en tránsito por el PFE (Packet Forwarding Engine: el chip que reenvía los paquetes) de un MX |
| L4 | [PTX FIB Compression](https://techpost.hpe.com/articles/ptx-fib-compression/article/) | HPE Techpost (Nicolas Fevrier) | Cómo cabe la tabla de Internet en menos memoria del chip |
| L4 | [Differentiate with Filters](https://techpost.hpe.com/articles/packet-filtering-on-juniper-silicon/article/) | HPE Techpost (Nicolas Fevrier y David Roy) | Comparar con los firewall filters (ACL sin estado de Junos) que ya usáis |

## Track OSPF / IS-IS

El track parte de por qué OSPF es como es y termina en NSSA, forwarding address y comportamientos de implementación; IS-IS se añade en L2 para comparar ambos link-state. Índice completo: [OSPF en ipSpace](https://blog.ipspace.net/tag/ospf/) e [IS-IS en ipSpace](https://blog.ipspace.net/tag/is-is/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Why Is OSPF not Using TCP?](https://blog.ipspace.net/2020/11/ospf-not-using-tcp/) | ipSpace | — |
| L1 | [Do We Still Need OSPF Areas and Summarization?](https://blog.ipspace.net/2016/09/do-we-still-need-ospf-areas-and/) | ipSpace | — |
| L1 | [OSPF Route Selection Rules (E1/E2)](https://blog.ipspace.net/2008/01/e1-and-e2-routes-in-ospf/) | ipSpace | Verificar el orden de preferencia en Junos |
| L2 | [Troubleshooting OSPF Adjacencies](https://blog.ipspace.net/2008/10/troubleshooting-ospf-adjacencies/) | ipSpace | `show ospf neighbor extensive` en cada estado |
| L2 | [OSPF Neighbors Stuck in EXSTART](https://blog.ipspace.net/2007/10/ospf-neighbors-stuck-in-exstart/) | ipSpace | Forzar un MTU mismatch en el lab |
| L2 | [Type-1 (Router) LSA in OSPF Topology Database](https://blog.ipspace.net/kb/tag/OSPF/Type-1-LSA/) | ipSpace | `show ospf database router extensive` |
| L2 | [LSA/LSP Flooding in OSPF and IS-IS](https://blog.ipspace.net/2021/09/ospf-is-is-flooding/) | ipSpace | Primer contacto con IS-IS |
| L2 | [SPF Events in OSPF and IS-IS](https://blog.ipspace.net/2009/04/spf-events-in-ospf-and-is-is/) | ipSpace | — |
| L2 | [IS-IS configuration labs](https://isis.bgplabs.net/) | ipSpace | Hacer los primeros labs |
| L3 | [OSPF Areas and Summarization: Theory and Reality](https://blog.ipspace.net/2016/09/ospf-areas-and-summarization-theory-and/) | ipSpace | — |
| L3 | [OSPF External Routes (Type-5 LSA) Mysteries](https://blog.ipspace.net/2022/10/ospf-external-routes/) | ipSpace | — |
| L3 | [OSPF Default Route: Design Scenarios](https://blog.ipspace.net/2007/06/ospf-default-route-design-scenarios/) | ipSpace | Implementar default condicional en Junos |
| L3 | [Unexpected Interactions Between OSPF and BGP](https://blog.ipspace.net/2021/06/interactions-ospf-bgp/) | ipSpace | — |
| L3 | [What I've Learned About Scaling OSPF in Data Centers](https://blog.ipspace.net/2020/08/worth-reading-ospf-scales-well/) | ipSpace (enlace a autor externo) | Relacionar con tu underlay EVPN |
| L4 | [OSPF Summary LSA Loop Prevention](https://blog.ipspace.net/2025/04/ospf-summary-lsa-loop-prevention/) | ipSpace | — |
| L4 | [Why OSPF Needs Forwarding Address With NSSA Areas](https://blog.ipspace.net/2017/02/why-ospf-needs-forwarding-address-with/) | ipSpace | Leer antes la serie Forwarding Address enlazada desde el índice |
| L4 | [Quality of OSPFv2 NSSA Implementations](https://blog.ipspace.net/2025/06/ospf-nssa-implementations/) | ipSpace | — |
| L4 | [Redistributing Full BGP Feed into OSPF](https://blog.ipspace.net/2020/10/redistributing-bgp-into-ospf) | ipSpace → artículo de Dmytro Shypovalov | Leer el artículo original enlazado |
| L4 | [Unequal-Cost Multipath in Link State Protocols](https://blog.ipspace.net/2021/03/ucmp-link-state-protocols/) | ipSpace | — |
| L4 | [Dear Junos, Tunnels Are Not Virtual Links](https://blog.ipspace.net/2026/08/junos-ospfv3-tunnels/) | ipSpace | Comportamiento específico de Junos |
| L4 | [The OSPF MTU Mismatch Saga](https://blog.ipspace.net/2026/09/ospf-mtu-saga/) | ipSpace | — |

## Track BGP

BGP es el track más largo porque es prerequisito de EVPN: termina L2 antes de empezar L2 de EVPN. ipSpace agrupa ya sus casi 400 posts de BGP en series temáticas ([índice BGP](https://blog.ipspace.net/tag/bgp/)); aquí se ordenan por nivel.

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [BGP Essentials: Attributes and Mechanisms (serie)](https://blog.ipspace.net/series/bgp-essentials/) | ipSpace | Tabla propia de atributos y orden de selección en Junos |
| L1 | [The BGP Origin Attribute](https://blog.ipspace.net/2023/12/bgp-origin-attribute/) | ipSpace | — |
| L1 | [Default Routes or Full BGP Table for Internet Access?](https://blog.ipspace.net/2026/12/partial-or-full-internet-routing/) | ipSpace | — |
| L1 | [Default Routes (serie)](https://blog.ipspace.net/series/bgp-default/) | ipSpace | — |
| L2 | [BGP Next Hop Processing (serie)](https://blog.ipspace.net/series/bgp_nh/) | ipSpace | `next-hop self` en el lab y observar el efecto |
| L2 | [Route Reflectors (serie)](https://blog.ipspace.net/series/bgp-rr/) | ipSpace | — |
| L2 | [The BGP Multi-Exit Discriminator (MED) Saga](https://blog.ipspace.net/2023/11/bgp-med-saga/) | ipSpace | — |
| L2 | [History of IP TTL in EBGP Sessions](https://blog.ipspace.net/2023/03/ebgp-ttl-history) | ipSpace + post de Chris Parker | Leer el post original de Network Fun-Times enlazado |
| L2 | [BGP configuration labs](https://bgplabs.net/) — en especial [route reflectors](https://blog.ipspace.net/2023/12/bgp-labs-route-reflectors/) y [communities](https://blog.ipspace.net/2023/12/bgp-labs-use-bgp-community/) | ipSpace | Hacer los labs con vJunos |
| L2 | Serie Mastering Local AS: [Default](https://techpost.hpe.com/articles/mastering-local-as-default-mode/article/) → [Alias](https://techpost.hpe.com/articles/mastering-local-as-alias-mode/article/) → [Private](https://techpost.hpe.com/articles/mastering-local-as-private-mode/article/) → [No-prepend-global-AS](https://techpost.hpe.com/articles/mastering-local-as-no-prepend-global-as/article/) → [Private No-prepend-global-AS](https://techpost.hpe.com/articles/mastering-local-as-private-no-prepend-global-as/article/) | HPE Techpost (Juhie Mohan Motiani) | Probar cada modo de `local-as` (presentarse a un vecino con un AS distinto del real) y comparar el AS_PATH resultante |
| L2 | [AS Path Manipulation in Junos OS — Introducing as-path-replace](https://techpost.hpe.com/articles/as-path-manipulation-in-junos-os---introducing-as-path-replace/article/) | HPE Techpost (Moshiko Nayman) | Disponible desde Junos 25.4R1 |
| L3 | [Site and Host Multihoming (serie)](https://blog.ipspace.net/series/multihoming/) | ipSpace | — |
| L3 | [BGP in Data Center Fabrics (serie)](https://blog.ipspace.net/series/dcbgp/) | ipSpace | Puente directo al track EVPN |
| L3 | [BGP Route Reflectors Considered Harmful](https://blog.ipspace.net/2024/05/bgp-rr-considered-harmful/) | ipSpace | Contrastar con tu diseño actual |
| L3 | [Scalable BGP Route-Reflector](https://techpost.hpe.com/articles/scalable-bgp-route-reflector/article/) | HPE Techpost (Anton Elita) | Leer justo después del anterior: la visión del fabricante |
| L3 | [BGP Link-Bandwidth with JunOS](https://techpost.hpe.com/articles/bgp-link-bandwidth-with-junos/article/) | HPE Techpost (Moshiko Nayman) | Relacionar con UCMP (multipath con reparto proporcional a la capacidad de cada camino) |
| L3 | [BGP Minimum ECMP](https://techpost.hpe.com/articles/bgp-minimum-ecmp/article/) | HPE Techpost (Himanshu Tambakuwala) | ¿Cuándo convendría que un spine que ha perdido enlaces deje de anunciar rutas en vuestro fabric? |
| L3 | [Enhancing Route Manipulation](https://techpost.hpe.com/articles/enhancing-route-manipulation/article/) | HPE Techpost (Moshiko Nayman) | `rib-groups`, `vpn-global-import` y `rib-export`: revisar cómo hacéis el leaking (copiar rutas entre tablas) hacia la Security VRF |
| L3 | [Valley-Free Routing (serie)](https://blog.ipspace.net/series/valley-free/) | ipSpace | — |
| L3 | [BGP Security (serie)](https://blog.ipspace.net/series/bgp-security/) | ipSpace | — |
| L3 | [BGP Routing Security: Making Routing Information Trustworthy](https://techpost.hpe.com/articles/bgp-routing-security-making-routing-information-trustworthy/article/) | HPE Techpost (Santosh Kolenchery) | Complementa la serie anterior con la configuración en Junos |
| L3 | [Secure BGP with ASPA: Preventing and Fixing Route Leaks](https://techpost.hpe.com/articles/secure-bgp-aspa-preventing-and-fixing-route-leak/article/) | HPE Techpost (Anton Elita) | ASPA (registro RPKI que declara los proveedores de un AS, para detectar route leaks) y BGP Roles (RFC 9234: cada sesión declara si el vecino es cliente, proveedor o peer) |
| L3 | [Interdomain BGP policies — do not transit](https://blog.apnic.net/2022/09/30/interdomain-bgp-policies-do-not-transit) | Russ White en APNIC Blog | — |
| L3 | [BFD on IBGP Sessions? Why Exactly?](https://blog.ipspace.net/2026/11/bfd-ibgp/) | ipSpace | — |
| L4 | [Implementation Quirks (serie)](https://blog.ipspace.net/series/bgp-quirks/) | ipSpace | — |
| L4 | [Optimizing the Size of the BGP Table (serie)](https://blog.ipspace.net/series/vagg/) | ipSpace | — |
| L4 | [Building VPN Services with BGP (serie)](https://blog.ipspace.net/series/bgp-vpn/) | ipSpace | Repasa RD/RT antes de EVPN L3 |
| L4 | [Mastering BGP PIC on Junos](https://techpost.hpe.com/articles/mastering-bgp-pic-on-junos/article/) | HPE Techpost (Moshiko Nayman) | Probar PIC (Prefix Independent Convergence: conmutar a un next hop de respaldo ya precalculado, sin reprogramar cada prefijo) en MX virtual |
| L4 | [Preserving the Nexthop Hierarchy](https://techpost.hpe.com/articles/preserving-the-nexthop-hierarchy/article/) | HPE Techpost (N. K. Vasudevan, K. Vairavakkalai, Ravi MR) | Leer después de PIC: es la indirección de next hops que lo hace posible |
| L4 | [L3VPN to Global RIB Leaking](https://techpost.hpe.com/articles/l3vpn-to-global-rib-leaking/article/) | HPE Techpost (Moshiko Nayman) | Continuación de *Enhancing Route Manipulation* |
| L4 | [Boosting Route Scale and Performance with JunOS](https://techpost.hpe.com/articles/boosting-route-scale-and-performance-with-junos/article/) | HPE Techpost (Moshiko Nayman) | — |
| L4 | [BGP RIB Sharding](https://techpost.hpe.com/articles/bgp-rib-sharding/article/) | HPE Techpost (Ravindran Thangarajah) | RIB sharding (repartir la tabla BGP entre varios hilos de proceso) |
| L4 | [Egress Peer Engineering y traffic engineering](https://blog.ipspace.net/tag/traffic-engineering/) | ipSpace → serie de Dmytro Shypovalov | Leer la serie EPE enlazada |

## Track Switching, L2 y diseño de data center

Este track cubre lo que EVPN viene a sustituir (STP, MLAG, bridging) y las decisiones de diseño de fabric; conviene hacerlo en paralelo a BGP L2–L3.

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [An interactive tour of the spanning tree protocol](https://vincent.bernat.ch/en/blog/2026-spanning-tree) | Vincent Bernat | Jugar con las simulaciones interactivas de RSTP |
| L1 | [Interfaces and Ports (serie)](https://blog.ipspace.net/series/if_port/) | ipSpace | — |
| L2 | [Multi-Chassis Link Aggregation Basics](https://blog.ipspace.net/2010/10/multi-chassis-link-aggregation-basics.html) (título deducido de la URL) | ipSpace | Comparar con ESI-LAG que ya usas |
| L2 | [Multi-Chassis Link Aggregation (serie)](https://blog.ipspace.net/series/mlag/) | ipSpace | — |
| L2 | [High Availability Switching (serie)](https://blog.ipspace.net/series/ha-switching/) | ipSpace | — |
| L2 | [ESI-LAG Made Easier with EZ-LAG](https://techpost.hpe.com/articles/esi-lag-made-easier-with-ez-lag/article/) | HPE Techpost (Ridha Hamidi) | EZ-LAG (forma abreviada de configurar ESI-LAG en Junos): comparar con vuestra configuración actual |
| L3 | [Integrated Routing and Bridging (IRB) Designs (serie)](https://blog.ipspace.net/series/irb/) | ipSpace | Base para symmetric/asymmetric IRB |
| L3 | [EVPN/VXLAN or Bridged Data Center Fabric?](https://blog.ipspace.net/2022/09/mlag-bridging-evpn/) | ipSpace | Escribir cuándo NO usarías EVPN |
| L3 | [Is OSPF or IS-IS good enough for my… (título deducido de la URL)](https://blog.ipspace.net/2018/05/is-ospf-or-is-is-good-enough-for-my.html) | ipSpace | — |
| L3 | [Implications of Valley-Free Routing in Data Center Fabrics](https://blog.ipspace.net/2018/09/implications-of-valley-free-routing-in/) | ipSpace | — |
| L3 | [Data Center Interconnect Design Considerations](https://networkcomputing.com/networking/data-center-interconnect-design-considerations) | Daniel Dib en Network Computing | — |
| L4 | [MLAG Deep Dive: LAG Member Failures in VXLAN Fabrics](https://blog.ipspace.net/2024/05/mlag-vxlan-rerouting) | ipSpace | Simular el fallo de un miembro de ESI-LAG |

## Track EVPN-VXLAN

Tras el curso basado en Chatterjee, L1 te servirá de repaso rápido; el valor nuevo está en L3–L4 (diseños de sesiones BGP, multihoming, ARP con anycast gateway, multi-pod). Índice completo: [EVPN en ipSpace](https://blog.ipspace.net/tag/evpn/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [What Is EVPN?](https://blog.ipspace.net/2018/05/what-is-evpn/) | ipSpace | Repaso |
| L1 | [EVPN Is More than VPLS on Steroids](https://blog.ipspace.net/2018/02/evpn-is-more-than-vpls-on-steroids/) | ipSpace | — |
| L1 | [Comparing EVPN with Flood-and-Learn Fabrics](https://blog.ipspace.net/2021/06/comparing-evpn-with-flood-learn/) | ipSpace | — |
| L1 | [Why Are We Using EVPN Instead of SPB or TRILL?](https://blog.ipspace.net/2024/04/spb-trill-evpn/) | ipSpace | — |
| L1 | [Public Videos: EVPN Fundamentals](https://blog.ipspace.net/2025/04/evpn-fundamentals-videos) | ipSpace | Vídeos gratuitos del webinar |
| L2 | [VXLAN & Linux](https://vincent.bernat.ch/en/blog/2017-vxlan-linux) y [VXLAN: BGP EVPN with FRR](https://vincent.bernat.ch/en/blog/2017-vxlan-bgp-evpn) | Vincent Bernat | Montar dos VTEP Linux y ver las FDB |
| L2 | [EVPN Route Targets, Route Distinguishers, and VXLAN Network IDs](https://blog.ipspace.net/2019/12/evpn-route-targets-route-distinguishers/) | ipSpace | Contrastar con tus notas RD/RT |
| L2 | Serie EVPN Designs: [VXLAN Leaf-and-Spine](https://blog.ipspace.net/2024/04/evpn-designs-vxlan-leaf-spine-fabric/) → [IBGP Full Mesh](https://blog.ipspace.net/2024/05/evpn-designs-ibgp-full-mesh/) → [IBGP con RR](https://blog.ipspace.net/2024/09/evpn-designs-ibgp-rr/) → [EBGP Everywhere](https://blog.ipspace.net/2024/10/evpn-designs-ebgp/) → [EVPN EBGP over IPv4 EBGP](https://blog.ipspace.net/2024/10/evpn-designs-ebgp-ebgp/) → [EVPN IBGP over IPv4 EBGP](https://blog.ipspace.net/2024/11/evpn-designs-ibgp-ebgp/) | ipSpace | Leer en este orden; cada post tiene topología netlab |
| L2 | Labs: [single VLAN](https://blog.ipspace.net/2025/10/vxlan-evpn-labs/) → [EVPN bridging](https://blog.ipspace.net/2026/01/lab-evpn-bridging/) → [routing entre segmentos](https://blog.ipspace.net/2026/02/lab-vxlan-irb/) → [IRB con MAC-VRF](https://blog.ipspace.net/2026/04/lab-evpn-irb/) | ipSpace / [evpn.bgplabs.net](https://evpn.bgplabs.net/) | Hacerlos con vJunos |
| L2 | Montar el fabric virtual: [vJunos-switch y Containerlab](https://techpost.hpe.com/articles/virtual-fabrics-vjunos-switch-and-containerlab/article/), [vJunos en EVE-NG bare metal](https://techpost.hpe.com/articles/deploying-vjunos-in-a-bare-metal-eve-ng-server/article/) o [vJunos en KVM](https://techpost.hpe.com/articles/vjunos-deployment-on-kvm/article/) | HPE Techpost (Aninda Chatterjee; Shalini Mukherjee; Ridha Hamidi) | Elegir uno según tu entorno de lab y usarlo para los labs anteriores |
| L3 | [Dissecting IBGP+EBGP Junos Configuration](https://blog.ipspace.net/2018/05/dissecting-ibgpebgp-junos-configuration/) | ipSpace | Comparar con la config de tu fabric |
| L3 | [Using 4-Byte BGP AS Numbers With EVPN on Junos](https://blog.ipspace.net/2018/05/using-4-byte-bgp-as-numbers-with-evpn/) | ipSpace | — |
| L3 | [EVPN Route Target Considerations in EBGP Environment](https://blog.ipspace.net/2018/04/evpn-route-target-considerations-in/) | ipSpace | — |
| L3 | [Next-Hop and VTEP Reachability in EVPN Networks](https://blog.ipspace.net/2020/04/next-hop-vtep-reachability-evpn/) | ipSpace | — |
| L3 | [The EVPN Dilemma](https://blog.ipspace.net/2019/11/the-evpn-dilemma/) | ipSpace | Argumentar IBGP-over-EBGP vs EBGP-only |
| L3 | [Layer-3-Only EVPN: Behind the Scenes](https://blog.ipspace.net/2024/08/layer-3-only-evpn-behind-scenes/) | ipSpace | Relacionar con Type-5 |
| L3 | [Common Services VRF with EVPN Control Plane](https://blog.ipspace.net/2024/08/evpn-common-services-vrf/) | ipSpace | Comparar con tu topología de Security VRF |
| L3 | [Layer-3 WAN Handoff (L3Out) in VXLAN/EVPN Fabrics](https://blog.ipspace.net/2023/09/evpn-wan-handoff-l3out/) | ipSpace | — |
| L3 | [Silent Hosts in EVPN Fabrics](https://blog.ipspace.net/2023/05/silent-hosts-evpn/) | ipSpace | — |
| L3 | Vídeos de multihoming: [Taxonomy](https://blog.ipspace.net/2022/10/video-evpn-multihoming-overview/), [Deep Dive](https://blog.ipspace.net/2022/11/video-evpn-multihoming-deep-dive/), [Advantages and Drawbacks](https://blog.ipspace.net/2023/04/video-evpn-mlag-comparison/) | ipSpace | Relacionar con ESI-LAG en Junos |
| L3 | [Multi-Pod Fabrics](https://blog.ipspace.net/2025/10/evpn-designs-multi-pod/) | ipSpace | — |
| L3 | [EVPN on the Stick](https://techpost.hpe.com/articles/evpn-on-a-stick/article/) | HPE Techpost (Francois Lecavalier) | Integrar funciones de servicio directamente en el fabric |
| L4 | [ARP Problems in EVPN](https://blog.ipspace.net/2021/10/worth-reading-arp-problems-evpn/) | ipSpace → artículo de Dmytro Shypovalov | Leer el original enlazado |
| L4 | [ARP Challenges in EVPN/VXLAN Symmetric IRB](https://blog.ipspace.net/2025/04/evpn-symmetric-irb-arp/) | ipSpace | Reproducirlo con symmetric IRB en el lab |
| L4 | [Duplicate ARP Replies with Anycast Gateways](https://blog.ipspace.net/2022/03/duplicate-arp-reply-anycast-gateway/) | ipSpace | — |
| L4 | [EVPN Auto-Rd and Duplicate MAC Addresses](https://blog.ipspace.net/2020/01/evpn-auto-rd-and-duplicate-mac-addresses/) | ipSpace | — |
| L4 | [Using Multiple Transit VNIs per EVPN VRF](https://blog.ipspace.net/2024/08/multiple-transit-vni-evpn-vrf/) | ipSpace | — |
| L4 | Troubleshooting multi-pod: [Overview](https://blog.ipspace.net/2025/10/troubleshoot-multi-pod-evpn/), [Route Targets](https://blog.ipspace.net/2025/11/evpn-multi-pod-tshoot-rt/), [Extended Communities](https://blog.ipspace.net/2025/12/evpn-multi-pod-tshoot-xc/) | ipSpace | — |
| L4 | [Inter-AS Option C](https://blog.ipspace.net/2025/10/evpn-designs-inter-as-c/) | ipSpace | — |
| L4 | [Dear Vendors, EVPN Route Attributes Matter](https://blog.ipspace.net/2025/06/evpn-route-attributes-matter/) | ipSpace | — |
| L4 | [Guide to the EVPN VXLAN-based OISM on PTX](https://techpost.hpe.com/articles/evpn-vxlan-oism-on-ptx-routers/article/) | HPE Techpost (Ramdas Machat) | OISM (Optimized Inter-Subnet Multicast: multicast entre VLANs resuelto en los propios leaf); lectura larga |

## Track QoS

Los artículos de QoS de ipSpace son de los años 2000 y con ejemplos Cisco IOS, pero los principios de colas no han cambiado; la parte Junos se cubre con Network Fun-Times y la documentación de Juniper. QoS sin pérdidas (PFC/ECN) se trata en el track de AI fabrics.

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Queuing Principles](https://blog.ipspace.net/kb/tag/QoS/Queuing_Principles/) | ipSpace | — |
| L1 | [FIFO Queuing](https://blog.ipspace.net/kb/tag/QoS/FIFO_Queuing/) | ipSpace | — |
| L1 | [Categoría QoS](https://lostintransit.se/category/qos) — empezar por las notas de diseño QoS (CCDE) | Daniel Dib | Resumir objetivos de negocio → clases |
| L2 | [Fair Queuing](https://blog.ipspace.net/kb/tag/QoS/Fair_Queuing/) | ipSpace | — |
| L2 | [QoS Policing](https://blog.ipspace.net/kb/tag/QoS/QoS_Policing/) y [Traffic Shaping](https://blog.ipspace.net/kb/tag/QoS/Traffic_Shaping/) | ipSpace | Policer vs shaper en Junos |
| L2 | [Default Junos CoS Settings](https://www.juniper.net/documentation/us/en/software/junos/cos/topics/concept/default-cos-settings-cos-config-guide.html) | Juniper TechLibrary | `show class-of-service` en tus equipos |
| L2 | “How To Read A Junos Class-Of-Service Configuration” (enero 2025) en [Network Fun-Times](https://www.networkfuntimes.com) | Chris Parker | Buscarlo desde la portada: no he podido verificar la URL exacta |
| L3 | [Impact of Transmit Ring Size (tx-ring-limit)](https://blog.ipspace.net/kb/tag/QoS/TX-Ring-Limit/) | ipSpace | — |
| L3 | Posts de colas de egress en [Lost in Transit](https://lostintransit.se/category/qos) | Daniel Dib | Comparar buffers de Catalyst con QFX |
| L3 | [QoS (tag con posts de diseño)](https://blog.ipspace.net/tag/qos/) | ipSpace | — |
| L3 | [QFX5K-Series Switches Packet Buffer Architecture](https://techpost.hpe.com/articles/qfx5k-series-switches-packet-buffer-architecture/article/) | HPE Techpost (Parthipan Ts) | Revisar el reparto de buffer de vuestros QFX5k; sirve para la comparación con Catalyst de la fila anterior |
| L3 | [Microburst Detection and Avoidance on QFX5k](https://techpost.hpe.com/articles/microburst-detection-and-avoidance-on-qfx5k/article/) | HPE Techpost (Parthipan Ts) | Microburst (ráfaga de microsegundos que llena el buffer aunque el tráfico medio sea bajo) |
| L3 | [Sizing Router Buffers — Small is the New Big](https://techpost.hpe.com/articles/sizing-router-buffers/article/) | HPE Techpost (Sharada Yeluri) | — |
| L3 | [Wholistic Design Approach for MPLS Backbone Class of Service](https://techpost.hpe.com/articles/wholistic-design-approach-for-mpls-backbone-cos/article/) | HPE Techpost (Kashif Nawaz) | Diseño de CoS (Class of Service: QoS en terminología Junos) extremo a extremo |
| L4 | [Let's Talk About VOQ and DNX Pipeline](https://techpost.hpe.com/articles/voq-and-dnx-pipeline/article/) | HPE Techpost (Nicolas Fevrier) | VOQ (virtual output queue: la cola de cada puerto de salida se mantiene en el chip de entrada) |
| L4 | [Day One: Advanced Junos CoS Troubleshooting Cookbook](https://www.juniper.net/documentation/en_US/day-one-books/AdvancedJunosCoSCookbook_v2.pdf) | Juniper (Javed Syed, Nick Okerberg) | Reproducir las recetas en vMX/vJunos |

## Track Automatización de red (NetDevOps)

Ya automatizas con Python, Ansible, Terraform y AWX, así que L1 es opcional; el foco útil está en modelo de datos, Source of Truth, CI/CD y telemetría moderna.

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [CLI versus API (serie)](https://blog.ipspace.net/series/cli/) | ipSpace | — |
| L1 | Series “Network Automation Principles” en el [blog de NTC](https://networktocode.com/blog/) | Network to Code | Repaso rápido |
| L2 | [Single Source of Truth (SSoT) in Network Automation (serie)](https://blog.ipspace.net/series/ssot/) | ipSpace | Contrastar con tu uso de NetBox |
| L2 | Serie “Introduction to Structured Data” en el [blog de NTC](https://networktocode.com/blog/) | Network to Code | — |
| L2 | [Generating OSPF, BGP and MPLS/VPN Configurations from Network Data Model](https://blog.ipspace.net/2016/12/generating-ospf-bgp-and-mplsvpn/) | ipSpace | Diseñar un modelo de datos mínimo para un leaf |
| L2 | [netlab](https://blog.ipspace.net/tag/netlab/) y [network automation labs](https://ipspace.github.io/netops-labs/) | ipSpace | Montar un lab reproducible desde YAML |
| L2 | [netdevops.me](https://netdevops.me) — posts de containerlab | Roman Dodin | Alternativa ligera a EVE-NG para CI |
| L2 | [Red Hat and Juniper Merge Ansible Collections](https://techpost.hpe.com/articles/red-hat-and-juniper-merge-ansible-collections/article/) | HPE Techpost (Jessica Garrison) | Comprobar qué colección de Ansible usan vuestros playbooks y si os afecta la fusión |
| L3 | [Network Infrastructure as Code (serie)](https://blog.ipspace.net/series/niac/) | ipSpace | — |
| L3 | [CI/CD in Networking (serie)](https://blog.ipspace.net/series/cicd/) | ipSpace | Pipeline: lint → lab containerlab → validación → despliegue |
| L3 | [Intent-Based Networking](https://blog.ipspace.net/tag/intent-based-networking/) | ipSpace | — |
| L3 | [Juniper Apstra: Introducing a True IBNS](https://techpost.hpe.com/articles/juniper-apstra-introducing-a-true-ibns/article/) | HPE Techpost (Aninda Chatterjee) | La visión del fabricante sobre IBN (intent-based networking: declarar el estado deseado y que el sistema lo despliegue y verifique); contrastar con ipSpace |
| L3 | [Automating 3-stage Clos fabric with Terraform and Apstra](https://techpost.hpe.com/articles/automating-clos-fabric-with-terraform-and-apstra/article/) | HPE Techpost (Vivek V) | Comparar con vuestro uso de Terraform |
| L3 | Serie “Writing Your First Nautobot Job” en el [blog de NTC](https://networktocode.com/blog/) | Network to Code | Equivalente conceptual a scripts de NetBox |
| L4 | Serie de telemetría en el [blog de NTC](https://networktocode.com/blog/) | Network to Code | — |
| L4 | Posts de gNMI/YANG en [netdevops.me](https://netdevops.me) | Roman Dodin | Probar gNMIc contra vJunos |
| L4 | Repositorios [NetOpsWorkshop](https://github.com/ipspace/NetOpsWorkshop) y [ansible-examples](https://github.com/ipspace/ansible-examples) | ipSpace | Comparar patrones con tus playbooks |

## Track AI NetOps y fabrics para IA

Este track tiene dos caras: usar IA para operar redes (agentes, LLM, MCP) y diseñar redes para cargas de IA (RoCE, backend de GPUs). ipSpace aporta una mirada deliberadamente escéptica, útil como contrapeso a tu trabajo con agentes; Meta aporta el caso real a escala.

**IA aplicada a operaciones de red**

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Opinion: Impact of AI on Networking Engineers](https://blog.ipspace.net/2026/01/ai-impact-networking-engineers/) | ipSpace | — |
| L1 | [Introduction to AI/ML Hype](https://blog.ipspace.net/2021/10/video-ai-ml-introduction/) y [Machine Learning 101](https://blog.ipspace.net/2021/12/video-machine-learning-101/) | Javier Antich en ipSpace | — |
| L1 | [Reimagining Network Operations with AI](https://techpost.hpe.com/articles/reimagining-network-operations-with-ai/article/) | HPE Techpost (Jose Miguel Izquierdo) | — |
| L1 | [Benchmarking LLMs against Networking Certification Exams](https://techpost.hpe.com/articles/benchmarking-llms-against-networking-certification/article/) | HPE Techpost (Julian Lucek) | Contrastar con el escepticismo de ipSpace |
| L2 | [Use Cases for AI/ML in Networking](https://blog.ipspace.net/2022/02/video-ml-in-networking/) | Javier Antich en ipSpace | Mapear los casos a tu stack (Kentik, Graylog, Zabbix) |
| L2 | [Language Model Basics](https://blog.ipspace.net/2023/12/video-llm-basics/) | Javier Antich en ipSpace | — |
| L3 | [Ugly Challenges of Using AI/ML in Networking](https://blog.ipspace.net/2022/05/video-ml-ai-ugly/) | Javier Antich en ipSpace | Lista de riesgos para tus agentes |
| L3 | [PCAP Analysis with Generative AI](https://blog.ipspace.net/2024/03/worth-reading-chatgpt-packet-buddy/) | ipSpace (enlace externo) | — |
| L3 | [Agentic AI Setup: Sandboxes and Worktrees](https://blog.ipspace.net/2026/05/worth-reading-agentic-ai-sandboxes-worktrees/) | ipSpace (enlace externo) | Aplicable a tu uso de Claude Code |
| L3 | [Network Automation with AI and Junos MCP Server](https://techpost.hpe.com/articles/network-automation-with-ai-and-junos-mcp-server/article/) | HPE Techpost (Victor Ganjian) | Probar el servidor MCP (Model Context Protocol: estándar para conectar un LLM con herramientas externas) de Junos contra vJunos |
| L3 | [LLM Connector — a Conversational AI Assistant for Your Network](https://techpost.hpe.com/articles/llm-connector-a-conversational-ai-assistant/article/) | HPE Techpost (Julian Lucek) | — |
| L3 | [AI-Driven Brownfield Migration to Juniper Routing Director](https://techpost.hpe.com/articles/ai-driven-brownfield-migration-to-jrd/article/) | HPE Techpost (Weiguo Lu) | Caso real de IA aplicada a una migración de red existente |
| L4 | Serie Context-File y JMCP: [1. Introducción](https://techpost.hpe.com/articles/managing-junos-devices-with-context-file/article/) → [2. Tokens y memoria](https://techpost.hpe.com/articles/context-file-basics-tokens-and-memory-management/article/) → [3. Optimización y alertas](https://techpost.hpe.com/articles/context-file-optimization-and-alerting-strategies/article/) → [4. Gestión de ficheros](https://techpost.hpe.com/articles/file-management-and-data-collection-strategies/article/) → [5. Redis](https://techpost.hpe.com/articles/context-file-redis-and-high-performance-storage/article/) → [6. Arquitectura híbrida LLM + Python](https://techpost.hpe.com/articles/hybrid-llm-python-architecture/article/) | HPE Techpost (Christian Graf) | Ideas para gestionar contexto y tokens en tus propios agentes |
| L4 | [Debugging PFE Exceptions with Natural Language and MCP](https://techpost.hpe.com/articles/debugging-pfe-exceptions-with-mcp/article/) | HPE Techpost (Pablo Sagrera Garcia) | — |
| L4 | [Testing BGP Roles (RFC 9234) with the JMCP Server](https://techpost.hpe.com/articles/testing-bgp-roles-rfc-9234-with-the-jmcp-server/article/) | HPE Techpost (Julian Lucek) | Enlaza con la lectura de ASPA del track BGP |
| L4 | [Interesting: an MCP Agent for Link-State Routing Protocols](https://blog.ipspace.net/2025/11/mcp-agent-link-state-protocols/) | ipSpace (enlace externo) | Inspiración para un MCP sobre OSPF/IS-IS |
| L4 | [On AI Agents Speaking BGP](https://blog.ipspace.net/2026/02/ai-speaking-bgp/) | ipSpace | — |

**Redes para cargas de IA (RoCE, backend de GPUs)**

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Networking for AI Workloads](https://blog.ipspace.net/2023/08/worth-reading-networking-for-ai-workloads/) | ipSpace (enlace externo) | — |
| L1 | [Large Language Models: the Hardware Connection](https://techpost.hpe.com/articles/large-language-models-the-hardware-connection/article/) (publicado como “ML Post from Linkedin”) | HPE Techpost (Sharada Yeluri) | — |
| L1 | [Connecting AI: The Network Behind Every Inference](https://techpost.hpe.com/articles/connecting-ai-the-network-behind-every-inference/article/) | HPE Techpost (Cherishma Potluri) | — |
| L2 | [GPU Fabrics for GenAI Workloads](https://techpost.hpe.com/articles/gpu-fabrics-for-genai-workloads/article/) | HPE Techpost (Sharada Yeluri) | Patrones de tráfico entre GPUs durante el entrenamiento |
| L2 | [The Hidden Cost of Jitter in AI/ML Training Fabrics](https://techpost.hpe.com/articles/the-hidden-cost-of-jitter-in-aiml-training-fabrics/article/) | HPE Techpost (Mohan Kumar M V) | — |
| L2 | [Watch Meta’s engineers on building network infrastructure for AI](https://engineering.fb.com/2023/11/15/networking-traffic/watch-metas-engineers-on-building-network-infrastructure-for-ai) | Engineering at Meta | Ver “Scaling RoCE Networks for AI Training” |
| L3 | [RoCE networks for distributed AI training at scale](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/) | Engineering at Meta | Dibujar frontend vs backend y la capa ATSW |
| L3 | [To Spray or Not to Spray](https://techpost.hpe.com/articles/to-spray-or-not-to-spray/article/) | HPE Techpost (Dmitry Shokarev) | Packet spraying (repartir los paquetes de un mismo flujo por todos los caminos) frente a ECMP por flujo |
| L3 | [Selective Dynamic Load Balancing](https://techpost.hpe.com/articles/selective-dynamic-load-balancing/article/) | HPE Techpost (Sanoop Rajan) | DLB (dynamic load balancing: elegir enlace según su carga real, no solo por hash) aplicado a RDMA |
| L3 | [Overlay Networking in AI Era](https://techpost.hpe.com/articles/overlay-networking-in-ai-era/article/) | HPE Techpost (Kashif Nawaz) | DPU (tarjeta de red con procesadores propios que descarga al servidor del trabajo de red) |
| L4 | [RDMA over Ethernet for Distributed AI Training at Meta Scale (SIGCOMM 2024)](https://engineering.fb.com/wp-content/uploads/2024/08/sigcomm24-final246.pdf) | Paper de Meta | Leer la sección de congestión (DCQCN vs control en la librería colectiva) |
| L4 | [MetaRoCE: A New RDMA Transport Built for AI-Scale Ethernet](https://engineering.fb.com/2026/08/24/networking-traffic/metaroce-rdma-transport-ai-ethernet/) | Engineering at Meta | Comparar con RoCEv2 + PFC |
| L4 | Front-end de IA con PTX: [Juniper PTX Routers in Front-End Network](https://techpost.hpe.com/articles/juniper-ptx-routers-in-front-end-network/article/) → [DCI Edge for AI Front End Clusters](https://techpost.hpe.com/articles/dci-edge-for-ai-front-end-clusters-part3/article/) | HPE Techpost (Kashif Nawaz) | Continúan *Overlay Networking in AI Era* |
| L4 | Entrenamiento entre sedes: [Long-Distance Lossless Scale-Across](https://techpost.hpe.com/articles/long-distance-lossless-scale-across/article/) y [Training over 50km 800GE Links with PTX Routers](https://techpost.hpe.com/articles/training-over-50km-800ge-links-with-ptx-routers/article/) | HPE Techpost (Kashif Nawaz; Dmitry Shokarev) | Qué pasa con PFC y los buffers cuando la distancia añade latencia |

## Track MPLS, SR-MPLS y SRv6

Este track cierra el círculo con EVPN, que se diseñó sobre MPLS: va de MPLS clásico (LDP, PHP) a SR-MPLS y termina en SRv6. Ojo: Ivan es abiertamente escéptico con SRv6, así que contrasta sus posts con la documentación de Juniper. Índices: [MPLS y MPLS/VPN](https://blog.ipspace.net/kb/tag/MPLS/), [SR-MPLS](https://blog.ipspace.net/tag/sr-mpls/) y [SRv6](https://blog.ipspace.net/tag/srv6/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [MPLS and MPLS/VPN Details (artículos)](https://blog.ipspace.net/kb/tag/MPLS/) | ipSpace | Repaso de lo visto en tu curso de L3VPN |
| L1 | [Penultimate-Hop Popping (PHP) Demystified](https://blog.ipspace.net/2011/07/penultimate-hop-popping-php-demystified/) | ipSpace | Ver PHP en `show route table mpls.0` |
| L1 | [Why Is MPLS Segment Routing Better than LDP?](https://blog.ipspace.net/2019/04/why-is-mpls-segment-routing-better-than/) | ipSpace | — |
| L2 | [LDP-IGP Synchronization in MPLS Networks](https://blog.ipspace.net/2011/11/ldp-igp-synchronization-in-mpls/) | ipSpace | Entender el problema que resuelve SR |
| L2 | [Segment Routing Segment IDs and MPLS Labels](https://blog.ipspace.net/2021/05/segment-routing-ids-mpls-labels/) | ipSpace | — |
| L2 | [Seamless MPLS LDP-Signaled with OSPF IGP Underlay](https://techpost.hpe.com/articles/seamless-mpls-ldp-with-ospf/article/) | HPE Techpost (Kevin Brown) | Seamless MPLS (LSP extremo a extremo entre dominios IGP separados, unidos con BGP-LU: BGP que anuncia etiquetas MPLS) |
| L2 | [SRv6 basic — SRv6 locator and End SIDs](https://techpost.hpe.com/articles/srv6-basics-locator-and-end-sids/article/) → [L3VPN over SRv6](https://techpost.hpe.com/articles/l3vpn-over-srv6/article/) | HPE Techpost (Krzysztof Szarkowicz) | Primeros posts de la serie SRv6 de Techpost: leerlos antes que el resto de SRv6 |
| L2 | [SRv6 Micro-SID (uSID) Basics](https://techpost.hpe.com/articles/srv6-micro-sid-basics/article/) | HPE Techpost (Krzysztof Szarkowicz) | uSID (SID comprimido de 16 bits; caben varios en una sola dirección IPv6) |
| L2 | Labs del workshop: [Intro](https://blog.ipspace.net/2026/04/sr-mpls-workshop/) → [Hands-On Introduction](https://blog.ipspace.net/2026/05/sr-mpls-intro/) → [SR-MPLS with OSPFv2](https://blog.ipspace.net/2026/06/sr-mpls-ospf/) → [BGP-Free Core](https://blog.ipspace.net/2026/09/sr-mpls-bgp-free/) | ipSpace | Reproducir con vJunos en netlab |
| L3 | [MPLS/VPN with SR-MPLS Core](https://blog.ipspace.net/2026/09/sr-mpls-vpn/) y [EVPN with SR-MPLS Core](https://blog.ipspace.net/2026/09/sr-mpls-evpn/) | ipSpace | Conectar con tu track EVPN |
| L3 | [On Applicability of MPLS Segment Routing (SR-MPLS)](https://blog.ipspace.net/2022/10/applicability-sr-mpls/) | ipSpace | — |
| L3 | [Scalability Aspects of SR-MPLS](https://blog.ipspace.net/2022/11/sr-mpls-scalability/) | ipSpace | — |
| L3 | [SR-MPLS or SRv6 for Greenfield Networks](https://blog.ipspace.net/2022/09/greenfield-sr-mpls-srv6/) | ipSpace | — |
| L3 | [The Benefits of SRv6](https://blog.ipspace.net/2024/08/srv6-benefits/) | ipSpace | Leer junto a una fuente favorable a SRv6 (la serie SRv6 de Techpost de este track sirve) |
| L3 | [Migrating from OSPF/LDP to OSPF/SR-MPLS](https://techpost.hpe.com/articles/migrating-from-ospf-ldp-to-ospf-sr-mpls/article/) | HPE Techpost (Ricardo Dominguez) | Reproducir la migración sobre el lab del workshop SR-MPLS |
| L3 | [SRv6 locator summarization](https://techpost.hpe.com/articles/srv6-summarization/article/) | HPE Techpost (Krzysztof Szarkowicz) | — |
| L3 | [Building Border Agnostic Architectures with Seamless MPLS](https://techpost.hpe.com/articles/border-agnostic-architectures-with-seamless-mpls/article/) | HPE Techpost (Kevin Brown) | Continuación de *Seamless MPLS* (L2) |
| L3 | [Service Mapping to Colored MPLS Paths](https://techpost.hpe.com/articles/service-mapping-to-colored-mpls-paths/article/) y [BGP CT Use-Cases](https://techpost.hpe.com/articles/bgp-ct-use-cases/article/) | HPE Techpost (Anton Elita; Julian Lucek) | BGP-CT (Classful Transport: BGP anuncia caminos de transporte de distintas “clases” o colores y cada servicio elige el suyo) |
| L3 | [FBF/CBF — Traffic-Engineering for Outstanding Services](https://techpost.hpe.com/articles/fbf-cbf-te-for-outstanding-services/article/) y [Class Based Forwarding over RSVP LSPs Design Consideration](https://techpost.hpe.com/articles/class-based-forwarding-over-rsvp-lsps-design/article/) | HPE Techpost (Anton Elita; Kashif Nawaz) | CBF (class-based forwarding: elegir el LSP según la clase de servicio del paquete) |
| L3 | [VPLS (LDP/BGP) to EVPN migration](https://techpost.hpe.com/articles/vpls-to-evpn-vpls-seamless-migration-on-mx-routers/article/) | HPE Techpost (Ramdas Machat) | EVPN sobre MPLS en MX; conecta con el track EVPN |
| L3 | [State, Signaling, and the Cost of Simplified Narratives](https://techpost.hpe.com/articles/state-signaling-and-the-cost-of-simplification/article/) | HPE Techpost (Cbarth) | Reflexión sobre RSVP-TE vs SR; leer en paralelo a Rule 11 |
| L4 | [Traffic Engineering with SR-MPLS on Junos and SR Linux](https://blog.ipspace.net/2022/01/netsim-example-sr-mpls-junos-srlinux/) | ipSpace | — |
| L4 | [Generating an optimal segment list for SR-TE](https://routingcraft.net/generating-an-optimal-segment-list-for-sr-te/) | Routingcraft (Dmytro Shypovalov) | — |
| L4 | [Configuring SRv6 on Junos (Locator and IGP)](https://blog.ipspace.net/2026/09/srv6-junos/) y [SRv6 Layer-3 Services on Junos](https://blog.ipspace.net/2026/10/junos-srv6-layer3-services/) | ipSpace | Montar SRv6 en vJunos |
| L4 | [SR/MPLS Security Framework](https://blog.ipspace.net/2024/04/sr-mpls-security-framework/) | ipSpace | — |
| L4 | [SRv6 SID Encoding and Transposition](https://techpost.hpe.com/articles/srv6-sid-encoding-and-transposition/article/) | HPE Techpost (Krzysztof Szarkowicz) | — |
| L4 | Inter-AS Option C con SRv6: [SRv6 L3VPN Inter-AS Option-C](https://techpost.hpe.com/articles/srv6-l3vpn-inter-as-option-c/article/) y [IPv4 L3VPN Inter-AS (Option C) over an IPv6-only SRv6 uSID Core](https://techpost.hpe.com/articles/inter-as-option-c-with-srv6-usid/article/) | HPE Techpost (Krzysztof Szarkowicz; Pankaj Kumar) | Comparar con *Inter-AS Option C* del track EVPN |
| L4 | Túneles TE con SRv6: [SRv6 Explicit LSPs](https://techpost.hpe.com/articles/srv6-static-lsps/article/) → [Dynamic SRv6 TE Tunnels in a Multi-Domain Network](https://techpost.hpe.com/articles/dynamic-srv6-te-tunnels-in-a-multi-domain-network/article/) | HPE Techpost (Ricardo Dominguez) | — |
| L4 | SR-TE entre dominios: [SR-TE LSPs Through a Multi-Domain Network](https://techpost.hpe.com/articles/sr-te-lsps-through-a-multi-domain-network/article/) y [Inter-domain On-demand SR-TE LSPs with BGP-LS](https://techpost.hpe.com/articles/inter-domain-on-demand-sr-te-lsps-with-bgp-ls/article/) | HPE Techpost (Ricardo Dominguez; Anton Elita) | BGP-LS (BGP que transporta la topología del IGP a un controlador o a otro dominio) |
| L4 | [SR Tactical Traffic Engineering in Junos](https://techpost.hpe.com/articles/sr-tactical-traffic-engineering-in-junos/article/) | HPE Techpost (Moshiko Nayman) | — |
| L4 | RSVP-TE adaptativo: [Adaptive Resource Control in TE Networks](https://techpost.hpe.com/articles/adaptive-resource-control-in-te-networks/article/) → [with Container LSPs](https://techpost.hpe.com/articles/adaptive-resource-control-with-container-lsps/article/) | HPE Techpost (Kashif Nawaz) | — |
| L4 | [Migrating Colored Resolution from inetcolor to Classful Transport](https://techpost.hpe.com/articles/migrating-colored-resolution-from-inetcolor-to-ct/article/) | HPE Techpost (Anton Elita) | Leer después de los posts de BGP-CT (L3) |
| L4 | [Link Slicing with MPLS and SRv6 Underlays](https://techpost.hpe.com/articles/link-slicing-with-mpls-and-srv6-underlays/article/) y [Part 2](https://techpost.hpe.com/articles/link-slicing-with-mpls-and-srv6-underlays-part-2/article/) | HPE Techpost (Krzysztof Szarkowicz) | — |
| L4 | [MPLS Label Anti-Spoofing](https://techpost.hpe.com/articles/mpls-label-anti-spoofing/article/) | HPE Techpost (Moshiko Nayman) | Proteger Inter-AS Option B; complementa el framework de seguridad anterior |
| L4 | [IPv6 Observability](https://techpost.hpe.com/articles/srv6-observability/article/) | HPE Techpost (David Roy) | Monitorizar el plano de datos SRv6 con IPFIX (estándar de exportación de flujos, sucesor de NetFlow) |

## Track IPv6

IPv6 es transversal: este track da la base (direccionamiento, SLAAC, seguridad de primer salto) y enlaza con OSPFv3, SR-MPLS dual-stack y cloud. Índice: [IPv6 en ipSpace](https://blog.ipspace.net/tag/ipv6/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Teach IPv6 First and Automate the Deployment](https://blog.ipspace.net/2017/08/teach-ipv6-first-and-automate-deployment/) | ipSpace | — |
| L1 | [IPv6 Address Allocation Is Operating System-Specific](https://blog.ipspace.net/2016/01/ipv6-address-allocation-is-operating/) | ipSpace | — |
| L2 | [Unintended Consequences of IPv6 SLAAC](https://blog.ipspace.net/2024/04/ipv6-slaac-unintended-consequences/) | ipSpace | Observar RA y SLAAC en el lab |
| L2 | [Disabling SLAAC in Data Center Subnets](https://blog.ipspace.net/2016/01/disabling-slaac-in-data-center-subnets/) | ipSpace | Equivalente en Junos (`router-advertisement`) |
| L2 | [OSPFv3 Router ID: the Long Shadow of IPv4](https://blog.ipspace.net/2008/04/ipv4-forever/) | ipSpace | — |
| L2 | [Detecting NAT64 Prefix](https://blog.ipspace.net/2015/12/detecting-nat64-prefix/) | ipSpace | — |
| L2 | [DNS64 and NAT64 on SRX Series](https://techpost.hpe.com/articles/dns64-and-nat64-on-srx-series/article/) | HPE Techpost (Steven Jacques) | Leer justo después del anterior: la misma idea configurada en un firewall |
| L3 | [MAP-T with Junos](https://techpost.hpe.com/articles/map-t-with-junos/article/) y [MAP-E](https://techpost.hpe.com/articles/map-e-with-junos-os/article/) | HPE Techpost (Moshiko Nayman) | MAP-T/MAP-E (mecanismos sin estado para dar servicio IPv4 sobre una red solo IPv6, por traducción o por encapsulado) |
| L3 | [IPv6 Microsegmentation in Data Center Environments](https://blog.ipspace.net/2016/01/ipv6-microsegmentation-in-data-center/) | ipSpace | — |
| L3 | [MUST READ: Operational Security Considerations for IPv6 Networks](https://blog.ipspace.net/2018/10/must-read-operational-security/) | ipSpace → documento IETF | Leer el documento enlazado |
| L3 | [IPv6 Support in Microsoft Azure](https://blog.ipspace.net/2019/05/ipv6-support-in-microsoft-azure/) | ipSpace (2019) | Contrastar con la documentación actual de Azure |
| L3 | [State of LDPv6 and 6PE](https://blog.ipspace.net/2023/01/state-of-ldpv6-6pe/) | ipSpace | — |
| L4 | [The Never-Ending IPv6 Loopback Prefix Saga](https://blog.ipspace.net/2026/08/ipv6-loopback-saga/) | ipSpace | — |
| L4 | [IPv6 and the Revenge of the Stupid Bridges](https://blog.ipspace.net/2025/03/stupid-bridges-strike-again/) | ipSpace | — |
| L4 | [Dual-Stack SR-MPLS](https://blog.ipspace.net/2026/05/sr-mpls-dual-stack/) | ipSpace | — |
| L4 | [OSPFv3 on Bird Needs IPv6 LLA on the Loopback Interface](https://blog.ipspace.net/2025/01/bird-ospfv3-ipv6-lla-loopback/) | ipSpace | — |

## Track Cloud networking (Azure y AWS)

ipSpace explica por qué la red en la nube rompe las suposiciones on-prem (no hay L2 en Azure, el reenvío lo decide el orquestador); para vWAN, routing intent y detalles vigentes manda Microsoft Learn, porque los posts de ipSpace sobre Azure son de 2020–2021. Índice: [High Availability in Private and Public Clouds](https://blog.ipspace.net/series/ha-cloud/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Why Is Public Cloud Networking So Different?](https://blog.ipspace.net/2020/11/why-public-cloud-networking-so-different/) | ipSpace | — |
| L1 | [AWS Networking 101](https://blog.ipspace.net/2020/05/aws-networking-101.html) | ipSpace | — |
| L1 | [Azure Networking 101](https://blog.ipspace.net/2020/05/azure-networking-101) | ipSpace | Comparar con lo que ves en vuestros VNets |
| L2 | [About virtual hub routing](https://learn.microsoft.com/en-gb/Azure/virtual-wan/about-virtual-hub-routing) | Microsoft Learn | Dibujar las route tables, asociaciones y propagaciones de vuestro vWAN |
| L2 | [Renumbering Public Cloud Address Space](https://blog.ipspace.net/2020/11/renumbering-public-cloud-address-space/) | ipSpace | — |
| L2 | [Public cloud labs](https://ipspace.github.io/cloud-labs/) y [ejemplos AWS/Azure](https://github.com/ipspace/pubcloud) | ipSpace | Desplegar un VNet con Terraform desde cero |
| L3 | [How to configure Virtual WAN Hub routing intent and routing policies](https://learn.microsoft.com/en-us/AZURE/virtual-wan/how-to-routing-policies) | Microsoft Learn | Revisar las limitaciones frente a vuestro diseño |
| L3 | [Azure Virtual WAN now supports full mesh secure hub connectivity](https://azure.microsoft.com/en-us/blog/azure-virtual-wan-now-supports-full-mesh-secure-hub-connectivity/) | Azure Blog | — |
| L3 | [High Availability in Private and Public Clouds (serie)](https://blog.ipspace.net/series/ha-cloud/) | ipSpace | — |
| L4 | [EVPN Control Plane in Infrastructure Cloud Networking](https://blog.ipspace.net/2020/10/cloud-networking-evpn/) | ipSpace | Cómo podría implementarse la red por debajo |
| L4 | [About virtual hub routing preference](https://learn.microsoft.com/azure/virtual-wan/about-virtual-hub-routing-preference) | Microsoft Learn | Relacionarlo con la selección de ruta BGP |

## Track Seguridad y firewalls

El track se centra en la intersección red–seguridad (estado, reglas, segmentación, HA de clusters), que es donde ipSpace es fuerte; para la operación diaria de PAN-OS la referencia sigue siendo la documentación de Palo Alto. La seguridad de protocolos de routing ya está en los tracks BGP y OSPF. Los artículos de HPE Techpost usan firewalls SRX de Juniper: se incluyen por los conceptos (HA, integración con EVPN, escalado), que se trasladan a Palo Alto. Índices: [firewall](https://blog.ipspace.net/tag/firewall/) y [security](https://blog.ipspace.net/tag/security/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [The Spectrum of Firewall Statefulness](https://blog.ipspace.net/2013/03/the-spectrum-of-firewall-statefulness.html) | ipSpace | — |
| L1 | [Stateful Firewalls: When You Get to a Fork in the Road, Take It](https://blog.ipspace.net/2019/03/stateful-firewalls-when-you-get-to-fork) | ipSpace | — |
| L1 | [The Evolution of Network Security](https://techpost.hpe.com/articles/the-evolution-of-network-security/article/) | HPE Techpost (Sharada Yeluri) | Panorama histórico; lectura larga |
| L2 | [Multi-Node High Availability Basics](https://techpost.hpe.com/articles/multi-node-high-availability-basics/article/) | HPE Techpost (Steven Jacques) | MNHA (alta disponibilidad de SRX con nodos independientes unidos por L3, en lugar de un chassis cluster): comparar con el HA de Palo Alto |
| L2 | [SRX clustering: From Chassis Cluster to MNHA](https://techpost.hpe.com/articles/srx-from-chassis-cluster-to-mnha/article/) → [configuraciones lado a lado](https://techpost.hpe.com/articles/from-srx-chassis-cluster-to-mnha-configurations/article/) | HPE Techpost (Laurent Paumelle) | — |
| L2 | [Considerations for Host-based Firewalls (Part 1)](https://blog.ipspace.net/2020/09/considerations-host-based-firewalls/) y [(Part 2)](https://blog.ipspace.net/2021/01/considerations-host-based-firewalls-pt2/) | Matthias Luft en ipSpace | — |
| L2 | [IPv6 Security in Layer-2 Firewalls](https://blog.ipspace.net/2023/04/palo-alto-ipv6-firewalling/) | ipSpace (caso PAN-OS) | Contrastar con la [doc de PAN-OS sobre virtual wire](https://docs.paloaltonetworks.com/pan-os/11-0/pan-os-networking-admin/configure-interfaces/virtual-wire-interfaces/layer-2-and-layer-3-packets-over-a-virtual-wire) |
| L3 | [Worth Reading: Off-Path Firewall with Traffic Engineering](https://blog.ipspace.net/2023/03/worth-reading-off-path-firewall/) | ipSpace → Andrea Dainese | Comparar con tu diseño de Security VRF |
| L3 | [Using Flow Tracking to Build Firewall Rulesets... and Halting Problem](https://blog.ipspace.net/2020/09/flow-tracking-halting-problem/) | ipSpace | — |
| L3 | [Fixing Firewall Ruleset Problem For Good](https://blog.ipspace.net/2020/10/fixing-firewall-ruleset-problem/) | ipSpace | — |
| L3 | [Why Don't We Have Dynamic Firewall Policies](https://blog.ipspace.net/2020/09/dynamic-firewall-policies/) | ipSpace | — |
| L3 | [SRX Dynamic IP Objects aka Feed-server](https://techpost.hpe.com/articles/srx-dynamic-ip-objects-aka-feed-server/article/) | HPE Techpost (Karel Hendrych) | Equivalente a las External Dynamic Lists de PAN-OS; leer junto al anterior |
| L3 | [Hybrid MNHA with eBGP](https://techpost.hpe.com/articles/hybrid-mnha-with-ebgp/article/) | HPE Techpost (James Rathbun) | Firewalls en HA integrados en el routing con eBGP |
| L3 | [Secure Active/Active Multivendor Fabrics with MNHA](https://techpost.hpe.com/articles/secure-activeactive-multivendor-fabrics-with-mnha/article/) | HPE Techpost (James Rathbun) | Firewalls activo/activo en un fabric EVPN-VXLAN: comparar con vuestra Security VRF; lectura muy larga |
| L3 | [Micro-Segmentation in DC with Apstra and Junos](https://techpost.hpe.com/articles/micro-segmentation-in-dc-with-apstra-and-junos/article/) | HPE Techpost (Adam Jarvis) | GBP (Group-Based Policy: etiqueta de grupo en la cabecera VXLAN para aplicar política en el propio switch) |
| L3 | [VXLANsec: Securing Modern Data Centers, One Tunnel at a Time](https://techpost.hpe.com/articles/vxlansec-securing-the-modern-data-center/article/) | HPE Techpost (Riti Sharma) | VXLANsec (cifrado de los túneles VXLAN entre VTEP) |
| L4 | [Stateful Firewall Cluster High Availability Theater](https://blog.ipspace.net/2024/04/firewall-ha-theater/) | ipSpace (con Dmitry Perets) | Relacionar con vuestro HA de Palo Alto y graceful restart |
| L4 | [Configuring NSX-T Firewall with a CI/CD Pipeline](https://blog.ipspace.net/2021/09/nsxt-firewall-ci-cd-pipeline/) | ipSpace | Ideas para versionar políticas de firewall |
| L4 | Firewall dentro del fabric EVPN: [SRX EVPN/VXLAN T5 over IPsec](https://techpost.hpe.com/articles/srx-evpnvxlan-t5-oipsec/article/) y [SRX Secure Fabric Entry Point](https://techpost.hpe.com/articles/srx-secure-fabric-entry-point/article/) | HPE Techpost (Karel Hendrych) | Firewall que participa en EVPN con rutas Type-5 por tenant; comparar con vuestra Security VRF |
| L4 | [INET.0 – What? MNHA, IPSec and Multiple Routing Instances](https://techpost.hpe.com/articles/mnha-ipsec-and-multiple-routing-instances/article/) | HPE Techpost (James Rathbun) | — |
| L4 | [SRX Multi-Node High Availability (MNHA) with VRRP](https://techpost.hpe.com/articles/srx-mnha-vrrp/article/) | HPE Techpost (Karel Hendrych) | — |
| L4 | Scale-out de firewalls: [Scale-Out Security Services with Auto-FBF](https://techpost.hpe.com/articles/scale-out-security-services-with-auto-fbf/article/) → [Operating 1Tbps MX304/SRX4600 Firewall Scale-Out System](https://techpost.hpe.com/articles/operating-1tbps-firewall-scale-out-system/article/) → [Bulk Junos Config Changes](https://techpost.hpe.com/articles/mx-srx-scale-out-system-bulk-junos-config-changes/article/) | HPE Techpost (Karel Hendrych) | Alternativa a los clusters: muchos firewalls detrás de un router que reparte el tráfico |

## Track Alta disponibilidad y disaster recovery

La tesis central de ipSpace es que los dominios de fallo pequeños y la recuperación planificada valen más que los trucos de infraestructura (VLANs extendidas, clusters estirados). Índices: [Disaster Recovery](https://blog.ipspace.net/series/dr/), [High-Availability Solutions](https://blog.ipspace.net/tag/high-availability/) y [High Availability Service Clusters](https://blog.ipspace.net/series/ha-cluster/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Disasters Happen ... It’s the Recovery that Matters](https://blog.ipspace.net/2011/07/disasters-happen-its-recovery-that/) | ipSpace | — |
| L1 | [Keep Your Failure Domains Small](https://blog.ipspace.net/2014/02/keep-your-failure-domains-small/) | ipSpace | Identificar los dominios de fallo de vuestros DC |
| L1 | [Designing Active-Active and Disaster Recovery Data Centers](https://blog.ipspace.net/2015/10/designing-active-active-and-disaster/) | ipSpace | — |
| L2 | [You Don't Need IP Renumbering for Disaster Recovery](https://blog.ipspace.net/2019/12/you-dont-need-ip-renumbering-for/) | ipSpace | — |
| L2 | [Stretched VLANs: What Problem Are You Trying to Solve?](https://blog.ipspace.net/2021/06/stretched-vlan-define-problem/) | ipSpace | — |
| L2 | [Disaster Recovery and Failure Domains](https://blog.ipspace.net/2019/12/disaster-recover-and-failure-domains/) | ipSpace | — |
| L3 | [Are VXLAN-Based Large Layer-2 Domains Safer?](https://blog.ipspace.net/2017/09/are-vxlan-based-large-layer-2-domains/) | ipSpace | Aplicarlo a vuestros segmentos EVPN extendidos |
| L3 | [Stretched VLANs and Failing Firewall Clusters](https://blog.ipspace.net/2019/11/stretched-vlans-and-failing-firewall/) | ipSpace | — |
| L3 | [Designing a Simple Disaster Recovery Solution](https://blog.ipspace.net/2021/02/simple-dr-design/) | ipSpace | Esbozar un plan de DR para un servicio vuestro |
| L3 | [High Availability Service Clusters (serie)](https://blog.ipspace.net/series/ha-cluster/) | ipSpace | — |
| L4 | [Real-Life Data Center Meltdown](https://blog.ipspace.net/2019/05/real-life-data-center-meltdown/) y [Bridging Loops in Disaster Recovery Designs](https://blog.ipspace.net/2020/06/bridging-loops-dr-designs/) | ipSpace | Post-mortem: qué lo habría evitado |
| L4 | [Unexpected Recovery Might Kill Your Data Center](https://blog.ipspace.net/2016/05/unexpected-recovery-might-kill-your/) | ipSpace | — |
| L4 | [Distributed Systems (serie)](https://blog.ipspace.net/series/distributed-systems/) | ipSpace | — |

## Track Observabilidad y gestión de red

Aquí la mejor fuente divulgativa verificada es el blog de Kentik, que es un fabricante: úsalo para conceptos (tipos de telemetría, flow, enriquecimiento) y descarta la parte comercial. Encaja con tu stack (Kentik, Zabbix, Graylog, NetBox); la telemetría por gNMI ya está en el track de automatización.

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Network telemetry (Kentipedia)](https://www.kentik.com/kentipedia/network-telemetry/) | Kentik | Clasificar vuestras fuentes: SNMP, flow, syslog, gNMI |
| L1 | [The Network Also Needs to be Observable](https://kentik.com/blog/the-network-also-needs-to-be-observable) | Kentik (Avi Freedman) | — |
| L2 | [Part 3: Network Telemetry Types](https://kentik.com/blog/the-network-also-needs-to-be-observable-part-3-network-telemetry-types) | Kentik (Avi Freedman) | — |
| L2 | [Categoría NetFlow analysis](https://www.kentik.com/blog/category/netflow-analysis/) — empezar por el post de protocolos de flow | Kentik | Revisar qué exportáis (J-Flow/IPFIX) y con qué muestreo |
| L2 | [Network management](https://blog.ipspace.net/tag/network-management/), [logging](https://blog.ipspace.net/tag/logging/) y [syslog](https://blog.ipspace.net/tag/syslog/) | ipSpace | Elegir posts relevantes para Graylog |
| L2 | [Sampling Evolution](https://techpost.hpe.com/articles/sampling-evolution/article/) | HPE Techpost (Dmitry Shokarev) | IPFIX sin caché de flujos en PTX/ACX: relacionar con lo que recibe Kentik |
| L2 | [Tap Aggregation](https://techpost.hpe.com/articles/tap-aggregation-for-network-observability/article/) | HPE Techpost (Ridha Hamidi) | — |
| L2 | [Control and Data Plane Traffic Capture on QFX Switches](https://techpost.hpe.com/articles/control-and-data-plane-traffic-capture-on-qfx-swit/article/) | HPE Techpost (Ridha Hamidi) | Hacer una captura de cada tipo en un QFX de lab |
| L3 | [Best Practices for Enriching Network Telemetry](https://www.kentik.com/blog/best-practices-enrich-network-telemetry-to-support-network-observability) | Kentik | Ideas de enriquecimiento desde NetBox |
| L3 | [OSPF Watcher](https://blog.ipspace.net/2023/03/worth-reading-ospf-watcher/) | ipSpace (enlace externo) | Monitorizar la LSDB, no solo los vecinos |
| L3 | [Categoría Streaming telemetry](https://www.kentik.com/blog/category/streaming-telemetry/) | Kentik | — |
| L3 | [OpenJTS: Network Observability with Streaming Telemetry](https://techpost.hpe.com/articles/introducing-openjts-telemetry-stack/article/) y [Telemetry Collector and Graphical Frontend on Junos Evolved](https://techpost.hpe.com/articles/telemetry-collector-and-dataviz-on-junos-evo/article/) | HPE Techpost (David Roy; Anton Elita) | Montar una pila open source de telemetría gNMI (protocolo de telemetría en streaming sobre gRPC) contra vJunos |
| L3 | [From sFlow to IMON Flow Sampling on MX10K Platforms](https://techpost.hpe.com/articles/from-sflow-to-imon-sampling-on-mx10k-platforms/article/) | HPE Techpost (David Roy) | IMON (inline monitoring: el PFE exporta muestras de paquetes por IPFIX sin pasar por la CPU) |
| L3 | [Traffic Accounting with MX Features](https://techpost.hpe.com/articles/traffic-accounting-with-mx-features/article/) | HPE Techpost (David Roy) | Contabilizar tráfico por origen/destino en el propio router; comparar con lo que da Kentik |
| L3 | [Monitoring PFE Resources on EVO Routers](https://techpost.hpe.com/articles/monitoring-pfe-resources-on-evo-routers/article/) y [Using Junos SNMP Utility MIB on Juniper SRX](https://techpost.hpe.com/articles/using-junos-snmp-utility-mib-on-juniper-srx/article/) | HPE Techpost (David Roy; Karel Hendrych) | Utility MIB (MIB donde un script local publica contadores propios para leerlos por SNMP): idea aplicable a Zabbix |
| L3 | [Monitoring L3VPN SLAs with RPM TWAMP on Junos and EVO](https://techpost.hpe.com/articles/monitoring-l3vpn-slas-with-rpm-twamp-on-junos-and-evo-using-routing-director/article/) | HPE Techpost (Abhishek S Bagalad) | TWAMP (protocolo estándar de medida activa de latencia y pérdida entre dos equipos); la parte de Routing Director es opcional |
| L4 | [Guía técnica de O'Reilly publicada por Kentik (PDF)](https://www.kentik.com/pdfs/Kentik-Oreilly-Technical-Guide.pdf) | Kentik / O'Reilly | Lectura larga de fondo |
| L4 | [Packets Lost in Transit?](https://techpost.hpe.com/articles/packets-lost-in-transit/article/) | HPE Techpost (Anton Elita) | Ver por qué se descartó un paquete en tránsito, con su cabecera |
| L4 | [Detection of Blackholes Using Juniper Resiliency Interface](https://techpost.hpe.com/articles/detection-of-blackholes-in-networks-using-jri/article/) → [Open-Source Monitoring of Network Forwarding Exceptions](https://techpost.hpe.com/articles/open-source-monitoring-of-forwarding-exceptions/article/) | HPE Techpost (Julian Lucek; Pablo Sagrera Garcia) | JRI (Juniper Resiliency Interface: exporta las excepciones de reenvío del PFE para detectar pérdidas silenciosas) |
| L4 | [In-Band Flow Analyzer 2.0 on QFX524x](https://techpost.hpe.com/articles/in-band-flow-analyzer-2.0-on-qfx524x/article/) | HPE Techpost (Sarath Gonugunta) | IFA (telemetría en banda: cada salto añade al paquete metadatos como latencia y cola) |
| L4 | Charla “Network Observability for AI/HPC Training Workflows” en la [página de vídeos de Meta](https://engineering.fb.com/2023/11/15/networking-traffic/watch-metas-engineers-on-building-network-infrastructure-for-ai) | Engineering at Meta | Enlaza con el track de AI fabrics |

## Track SD-WAN y load balancing

Track secundario para tu rol: ipSpace trata SD-WAN con escepticismo (convergencia, lock-in, seguridad) y aporta una buena base de arquitectura con los vídeos de Pradosh Mohapatra. El reparto de carga se aborda desde el routing (ECMP/UCMP, anycast). Índices: [SD-WAN](https://blog.ipspace.net/tag/sd-wan/), [load balancing](https://blog.ipspace.net/tag/load-balancing/) y [Anycast Resources](https://blog.ipspace.net/series/anycast/).

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [What Is SD-WAN?](https://blog.ipspace.net/2018/09/video-what-is-sdwan/) | Pradosh Mohapatra en ipSpace | — |
| L1 | [Business Case for SD-WAN](https://blog.ipspace.net/2015/07/business-case-for-sd-wan/) | ipSpace | — |
| L1 | [Anycast Resources (serie)](https://blog.ipspace.net/series/anycast/) | ipSpace | — |
| L2 | [SD-WAN Reference Design](https://blog.ipspace.net/2018/11/video-sdwan-reference-design/) | Pradosh Mohapatra en ipSpace | — |
| L2 | [SD-WAN Backend Architecture](https://blog.ipspace.net/2023/03/video-sdwan-backend-architecture/) y [CPE Architecture](https://blog.ipspace.net/2023/04/video-sdwan-cpe-architecture/) | Pradosh Mohapatra en ipSpace | — |
| L2 | [Routing Protocols and SD-WAN: Apples and Furbies](https://blog.ipspace.net/2015/07/routing-protocols-and-sd-wan-apples-and/) | ipSpace | — |
| L3 | [Fast Failover in SD-WAN Networks](https://blog.ipspace.net/2020/01/fast-failover-in-sd-wan-networks/) | ipSpace | — |
| L3 | [Security Aspects of SD-WAN](https://blog.ipspace.net/2023/06/video-sdwan-security/) | Pradosh Mohapatra en ipSpace | — |
| L3 | [Does Unequal-Cost Multipathing Make Sense?](https://blog.ipspace.net/2021/02/does-ucmp-make-sense/) | ipSpace | — |
| L3 | [Topology- and Congestion-Driven Load Balancing](https://blog.ipspace.net/2021/03/topology-congestion-driven-load-balancing/) | ipSpace | — |
| L3 | [Filter-Based Forwarding on MX](https://techpost.hpe.com/articles/filter-based-forwarding-on-mx/article/) | HPE Techpost (David Roy) | FBF (filter-based forwarding: el nombre de Junos para policy-based routing) en escenarios habituales |
| L3 | [Large Enterprises WAN Landscape](https://techpost.hpe.com/articles/large-enterprises-wan-landscape-in-ai-era/article/) | HPE Techpost (Kashif Nawaz) | Diseño de backbone WAN empresarial cuando hay que conectar clusters de IA |
| L4 | [Azure Route Server: The Challenge](https://blog.ipspace.net/2021/03/azure-route-server-101/) y [Behind the Scenes](https://blog.ipspace.net/2021/03/azure-route-server-behind-the-scenes/) | ipSpace | Útil también para el track de cloud |
| L4 | [Does EVPN/VXLAN over SD-WAN Make Sense?](https://blog.ipspace.net/2023/09/evpn-vxlan-over-sdwan/) | ipSpace | — |
| L4 | [Scalable Policy Routing](https://blog.ipspace.net/2021/12/scalable-policy-routing/) | ipSpace | — |
| L4 | [Junos Symmetrical Load Balancing](https://techpost.hpe.com/articles/junos-symmetrical-load-balancing/article/) | HPE Techpost (Moshiko Nayman) | Reparto de carga en el que ida y vuelta de un flujo usan el mismo camino: clave para poner firewalls en ECMP |

## Track Miscelánea

Lecturas de HPE Techpost que no encajan en ningún track pero tocan temas cercanos a tu trabajo (óptica para DCI, energía, sincronización, criptografía). Se pueden leer en cualquier orden; el nivel indica la profundidad.

| Nivel | Lectura | Fuente | Acción |
| --- | --- | --- | --- |
| L1 | [Post-Quantum Cryptography: Why the AI Era Is Forcing Us to Rethink Digital Security](https://techpost.hpe.com/articles/post-quantum-cryptography-why-the-ai-era-is-forcing-us-to-rethink-digital-security/article/) | HPE Techpost (Farooq Chaudhary) | Qué afectará a VPN IPsec y TLS cuando llegue la criptografía post-cuántica (algoritmos resistentes a ordenadores cuánticos) |
| L1 | [Liquid Cooling — The Inflection Point](https://techpost.hpe.com/articles/liquid-cooling-the-inflection-point/article/) | HPE Techpost (Sharada Yeluri) | — |
| L2 | [Silicon Photonics and Integrated Optics](https://techpost.hpe.com/articles/silicon-photonics-and-integrated-optics/article/) | HPE Techpost (Sharada Yeluri) | CPO (co-packaged optics: la óptica integrada junto al chip de red en lugar de en un transceptor enchufable) |
| L2 | [Precision Timing in Modern Data Center](https://techpost.hpe.com/articles/precision-timing-in-modern-data-center/article/) | HPE Techpost (Ssatheesh) | PTP (Precision Time Protocol: sincronización de reloj con precisión de nanosegundos) en el DC |
| L3 | [Navigating the Shadows of Dark Fiber Connectivity](https://techpost.hpe.com/articles/navigating-the-shadows-of-dark-fiber-connectivity/article/) y [ZR/ZR+ Coherent Optics in ACX7100-32C](https://techpost.hpe.com/articles/zr-optics-in-acx7100-32c/article/) | HPE Techpost (Jad Dimabuyu; Antu Chatterjee) | DCI sobre fibra oscura con ópticas ZR/ZR+ (transceptores coherentes que van directamente en el router, sin equipos DWDM aparte) |
| L3 | [Optimizing Power Consumption in High-End Routers](https://techpost.hpe.com/articles/optimizing-power-consumption-in-high-end-routers/article/) | HPE Techpost (Sharada Yeluri) | Qué componentes de un router consumen más energía |
| L4 | [Power Observability](https://techpost.hpe.com/articles/juniper-routers-switches-power-observability/article/) | HPE Techpost (Nicolas Fevrier) | ¿Se puede confiar en los contadores de consumo que muestran routers y switches? |

## Notas de verificación

- Los enlaces de ipSpace proceden de sus páginas índice de [EVPN](https://blog.ipspace.net/tag/evpn/), [BGP](https://blog.ipspace.net/tag/bgp/), [OSPF](https://blog.ipspace.net/tag/ospf/), [AI](https://blog.ipspace.net/tag/ai/), [QoS](https://blog.ipspace.net/kb/tag/QoS/), [SR-MPLS](https://blog.ipspace.net/tag/sr-mpls/), [SRv6](https://blog.ipspace.net/tag/srv6/), [firewall](https://blog.ipspace.net/tag/firewall/), [Disaster Recovery](https://blog.ipspace.net/series/dr/) y [SD-WAN](https://blog.ipspace.net/tag/sd-wan/), y de resultados de búsqueda, consultados el 11 de diciembre de 2026.
- Dos títulos del track de Switching están deducidos de la URL y se marcan como tales.
- Kentik, Microsoft y Palo Alto son fabricantes: sus textos son fiables para detalle de producto, pero no son neutrales en comparativas.
- No he podido verificar la URL exacta del post de Network Fun-Times sobre CoS en Junos, ni las URL individuales de las series del blog de Network to Code (sí que esas series existen).
- Los artículos de HPE Juniper Techpost salen de su [sitemap](https://techpost.hpe.com/sitemap.xml) (270 artículos), consultado el 18 de diciembre de 2026; todos los enlaces respondían ese día. Se han incluido los que encajan en un track existente o en la miscelánea; se han dejado fuera a propósito las fichas de producto (ACX, PTX, MX, QFX), las validaciones de escala, BNG (Broadband Network Gateway: el router que da acceso a los clientes de banda ancha), backhaul móvil, sincronización para 5G, CGNAT, BIER/multicast, JCNR (el router de Juniper en contenedores) y casi todo Apstra.
- Si llegáis a usar Apstra en vuestros data centers, Techpost tiene una serie operativa completa (configlets, drain mode, Freeform, actualizaciones) en la sección Apstra de su índice [250 Articles on TechPost](https://techpost.hpe.com/articles/250-articles-on-techpost/article/).
- Blogs conocidos que no he podido verificar en esta revisión y por eso no están incluidos: packetlife.net (Jeremy Stretch), pynet (Kirk Byers), karneliuk.com (Anton Karneliuk) y Packet Pushers. No puedo confirmar su estado actual.
