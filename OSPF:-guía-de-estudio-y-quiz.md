# OSPF: guía de estudio y quiz
 
**IF6000 Redes en los negocios · Semana 11 · Universidad de Costa Rica, Sede de Guanacaste**
Basado en la presentación «OSPF: el mapa completo de la red» y en las consultas de repaso sobre estado de enlace, tablas, Hello, Router ID y DR/BDR.
 
---
 
## Índice
 
- [Parte 1. Resumen de la materia](#parte-1-resumen-de-la-materia)
  - [1. Tipos de protocolos de enrutamiento dinámico](#1-tipos-de-protocolos-de-enrutamiento-dinámico)
  - [2. Del rumor al mapa: vector distancia frente a estado de enlace](#2-del-rumor-al-mapa-vector-distancia-frente-a-estado-de-enlace)
  - [3. Cinco pasos para construir el mapa](#3-cinco-pasos-para-construir-el-mapa)
  - [4. SPF: el algoritmo de Dijkstra](#4-spf-el-algoritmo-de-dijkstra)
  - [5. OSPF en contexto](#5-ospf-en-contexto)
  - [6. Las tres tablas de OSPF](#6-las-tres-tablas-de-ospf)
  - [7. Los cinco paquetes OSPF](#7-los-cinco-paquetes-ospf)
  - [8. El paquete Hello: lo que debe coincidir](#8-el-paquete-hello-lo-que-debe-coincidir)
  - [9. Router ID](#9-router-id)
  - [10. Estados de vecino](#10-estados-de-vecino)
  - [11. DR y BDR en redes multiacceso](#11-dr-y-bdr-en-redes-multiacceso)
  - [12. LSA y LSDB](#12-lsa-y-lsdb)
  - [13. Taller resuelto: SPF a mano](#13-taller-resuelto-spf-a-mano)
  - [14. El costo OSPF](#14-el-costo-ospf)
  - [15. Configuración de OSPFv2](#15-configuración-de-ospfv2)
  - [16. Verificación y lectura de salidas](#16-verificación-y-lectura-de-salidas)
  - [17. Solución de problemas](#17-solución-de-problemas)
  - [18. OSPF multiárea (conceptual)](#18-ospf-multiárea-conceptual)
  - [19. OSPFv3 y doble pila](#19-ospfv3-y-doble-pila)
  - [20. Reflexión](#20-reflexión)
  - [21. Síntesis y datos para memorizar](#21-síntesis-y-datos-para-memorizar)
- [Parte 2. Quiz (66 preguntas)](#parte-2-quiz)
- [Parte 2B. Respuesta corta y desarrollo (15 preguntas)](#parte-2b-respuesta-corta-y-desarrollo)
- [Parte 3. Hoja de respuestas y explicaciones](#parte-3-hoja-de-respuestas-y-explicaciones)
- [Parte 3B. Soluciones de respuesta corta](#parte-3b-soluciones-de-respuesta-corta)
---
 
# Parte 1. Resumen de la materia
 
## 1. Tipos de protocolos de enrutamiento dinámico
 
Un router aprende rutas de tres formas: **conectadas** (sus propias interfaces), **estáticas** (escritas a mano) o **dinámicas** (aprendidas de otros routers con un protocolo de enrutamiento). Los protocolos dinámicos se dividen así:
 
- **IGP (*Interior Gateway Protocol*)**: dentro de una organización. Tienen dos grandes familias:
  - **Vector distancia**: RIPv1, RIPv2, IGRP y EIGRP (este último como «vector distancia avanzado»).
  - **Estado de enlace**: **OSPF** e IS-IS.
- **EGP (*Exterior Gateway Protocol*)**: entre organizaciones en Internet. Usa el tipo **vector de ruta** (*path vector*), cuyo ejemplo es **BGP**: guarda la lista de sistemas autónomos por los que pasa cada ruta.
## 2. Del rumor al mapa: vector distancia frente a estado de enlace
 
La idea central de la semana se resume en tres palabras:
 
- **Rumor (vector distancia):** cada router conoce solo lo que le cuenta su vecino. Es barato, pero lento y propenso a datos viejos.
- **Mapa (estado de enlace):** cada router tiene el mapa completo del área y calcula por su cuenta. Es rápido y sin bucles, a cambio de más memoria y CPU.
- **Inundación:** un cambio se avisa a todos de inmediato; no se espera al siguiente ciclo de actualizaciones.
| Aspecto | Vector distancia (RIP) | Estado de enlace (OSPF) |
|---|---|---|
| ¿Qué comparte? | Su tabla de rutas: «a la red X llego a tal distancia» | El estado de **sus propios enlaces**: vecinos y costos |
| ¿Con quién? | Solo con sus vecinos directos | Con **todos los routers del área** (inundación) |
| ¿Cuándo? | Periódicamente (RIP: cada 30 s) | Al ocurrir un cambio, más un **refresco cada 30 min** |
| Visión de la red | Parcial: «por ahí se llega» | Completa: el mapa del área (**LSDB**) |
| Algoritmo | Bellman-Ford | **SPF de Dijkstra** |
| Convergencia | Lenta; riesgo de conteo a infinito | Rápida; sin bucles por diseño |
| Recursos | Poca memoria y CPU | Más memoria (LSDB) y CPU (SPF) |
 
**Analogía:** el vector distancia es como preguntarle a un vecino «¿qué tan lejos está San José?» y creerle. El estado de enlace es tener el mapa de carreteras y trazar uno mismo la ruta.
 
## 3. Cinco pasos para construir el mapa
 
1. **Descubrir vecinos:** cada router envía paquetes **Hello** por cada interfaz habilitada en OSPF y forma relaciones con los routers directamente conectados.
2. **Medir enlaces:** cada interfaz tiene un **costo** (la métrica de OSPF, basada en el ancho de banda).
3. **Armar su LSA:** cada router crea un **LSA** (*Link-State Advertisement*), su «tarjeta de presentación»: *«Soy R1, tengo estos vecinos y estos costos»*. Solo describe **sus propios enlaces**.
4. **Inundar:** la LSA de cada router se reenvía de vecino en vecino hasta **llegar a todos los routers del área**.
5. **Calcular SPF:** con todas las LSA, cada router ejecuta **Dijkstra** y arma su **árbol de caminos más cortos**.
**Resultado:** todos los routers del área tienen **la misma base de datos (LSDB)**, pero **cada uno se coloca como raíz** y obtiene **su propio** árbol. Por eso **la misma LSDB no implica la misma tabla de enrutamiento**: el mapa es igual, pero cada uno calcula desde su posición. (Como dos personas con el mismo mapa de Guanacaste, una en Liberia y otra en Nicoya: trazan rutas distintas.)
 
## 4. SPF: el algoritmo de Dijkstra
 
Propuesto por Edsger W. Dijkstra en **1959** para hallar el camino más corto en un grafo con pesos no negativos. Pasos:
 
1. El router se pone como **raíz con costo 0**; todo lo demás empieza **«en el infinito»**.
2. En cada paso **confirma el nodo más barato** que aún no esté confirmado.
3. Desde ese nodo **actualiza a sus vecinos**: si llegar por ahí sale más barato, anota el nuevo costo y por dónde.
4. Repite hasta confirmar todos los nodos. El resultado es el **árbol SPF**.
5. Las rutas del árbol se copian a la tabla de enrutamiento con el código **O**.
Un nodo confirmado **ya no cambia**.
 
**Idea clave:** OSPF **no le cree a su vecino una distancia ya calculada**, como hace RIP. Con el mapa completo, cada router hace su propio cálculo, así que un dato viejo de un vecino no puede crear un bucle.
 
### Ejemplo de la presentación (4 routers)
 
Enlaces: A–B = 10, A–C = 50, B–C = 20, B–D = 60, C–D = 10. Cálculo desde A (Liberia):
 
| Paso | Se confirma | B | C | D |
|---|---|---|---|---|
| 0 | A (0) | ∞ | ∞ | ∞ |
| 1 | — | 10 vía A | 50 vía A | ∞ |
| 2 | B (10) | ✓ | **30 vía B** | 70 vía B |
| 3 | C (30) | | ✓ | **40 vía C** |
| 4 | D (40) | | | ✓ |
 
**Tabla resultante en A:** B = 10, C = 30, D = 40, con **siguiente salto B en los tres**.
- **El directo pierde:** A–C directo cuesta 50; por B cuesta 30.
- **Más saltos, menos costo:** A→B→C→D tiene 3 saltos y cuesta 40; le gana a A→B→D, con 2 saltos y costo 70.
## 5. OSPF en contexto
 
| Dato | Valor |
|---|---|
| Nombre | **Open Shortest Path First** |
| Estatus | **Estándar abierto del IETF**, implementado por todos los fabricantes |
| OSPFv2 (IPv4) | **RFC 2328** (Moy, 1998) |
| OSPFv3 (IPv6) | **RFC 5340** (Coltun et al., 2008) |
| Distancia administrativa | **110** |
| Protocolo IP | **89** |
| Refresco de cada LSA | **30 min** |
| Métrica | **Costo** (según el ancho de banda) |
| Sin clase | Lleva la máscara en sus anuncios; soporta **VLSM y CIDR** |
| Multidifusión IPv4 | **224.0.0.5** (todos los routers OSPF) y **224.0.0.6** (DR y BDR) |
| Multidifusión IPv6 | **FF02::5** y **FF02::6** |
| Escalabilidad | Con **áreas**: jerarquía de dos niveles (área 0 y áreas regulares) |
 
### ¿Cuándo le conviene OSPF a una empresa?
 
| Lo que gana | Lo que cuesta |
|---|---|
| Convergencia en segundos | Más memoria y CPU en cada router |
| Rutas sin bucles por diseño | Diseño de áreas y documentación |
| Estándar abierto: mezcla de fabricantes | Configuración y diagnóstico más exigentes |
| Crece con áreas sin rediseñar todo | Personal capacitado |
 
Una pyme con una sola sede y dos routers probablemente **no** necesita OSPF. Una cooperativa con sucursales en Liberia, Nicoya y Cañas, con **enlaces redundantes** y **equipos de distintas marcas**, sí empieza a justificarlo.
 
## 6. Las tres tablas de OSPF
 
| Tabla | Qué contiene | Comando (OSPFv2) | Comando (OSPFv3) |
|---|---|---|---|
| **Vecinos** | Con quién se formó adyacencia, en qué estado y por qué interfaz | `show ip ospf neighbor` | `show ipv6 ospf neighbor` |
| **Base de datos topológica (LSDB)** | Todas las LSA del área: el mapa completo. **Idéntica en todos los routers del área** | `show ip ospf database` | `show ipv6 ospf database` |
| **Enrutamiento** | Las mejores rutas que resultan del cálculo SPF, marcadas con **O** | `show ip route ospf` | `show ipv6 route ospf` |
 
El flujo es el mismo que en EIGRP: **vecinos → base de datos → cálculo → tabla de enrutamiento**. Lo que cambia es la tabla del medio:
 
| | EIGRP | OSPF |
|---|---|---|
| Tabla intermedia | Topología: lo que dijo **cada vecino** (FD/RD); distinta en cada router | LSDB: **mapa completo**, igual en toda el área |
| Algoritmo | DUAL | SPF (Dijkstra) |
| Código y DA en la tabla | `D`, DA 90 | `O`, DA 110 |
 
## 7. Los cinco paquetes OSPF
 
| Tipo | Paquete | ¿Para qué sirve? | Analogía |
|---|---|---|---|
| 1 | **Hello** | Descubrir vecinos, mantener la adyacencia y elegir DR/BDR | — |
| 2 | **DBD** (*Database Description*) | Resumen de la LSDB: lista de encabezados de LSA | El **índice** de un libro |
| 3 | **LSR** (*Link-State Request*) | Pedir el detalle de las LSA que faltan | «Me falta el capítulo 4» |
| 4 | **LSU** (*Link-State Update*) | Enviar las LSA completas (como respuesta o como aviso de cambio) | Enviar el capítulo |
| 5 | **LSAck** (*Link-State Acknowledgment*) | Confirmar que una LSU llegó | «Recibido, gracias» |
 
## 8. El paquete Hello: lo que debe coincidir
 
Dos routers **solo forman adyacencia** si en sus Hello coinciden **todos** estos valores. Si uno solo difiere, se ignoran mutuamente:
 
1. **Número de área.**
2. **Intervalos Hello y Dead.** ⚠️ Gran diferencia con EIGRP: en EIGRP los temporizadores pueden ser distintos en cada extremo; en OSPF **deben ser idénticos**.
3. **Red y máscara de la interfaz** (en OSPFv2). En OSPFv3 no se revisa, porque los vecinos se comunican con direcciones link-local.
4. **Tipo y clave de autenticación.**
5. **Indicador de área *stub*** (área «terminal» que no recibe ciertas rutas externas).
6. **MTU de la interfaz.** No se revisa en el Hello sino en el intercambio de **DBD**. Si no coincide, los routers se ven, pero la adyacencia se queda **atascada en EXSTART/EXCHANGE**.
**Además, cada router necesita un Router ID único**: aquí la regla es la inversa, **no debe coincidir**.
 
| Tipo de red | Hello | Dead |
|---|---|---|
| Multiacceso (Ethernet) | 10 s | 40 s |
| Punto a punto (serial) | 10 s | 40 s |
| NBMA (*Non-Broadcast Multi-Access*) | 30 s | 120 s |
 
**Dead = 4 × Hello.** Si pasan 40 s sin oír un Hello, el vecino se da por caído y se **recalcula SPF**.
 
| | EIGRP | OSPF |
|---|---|---|
| Hello / espera en LAN | 5 s / 15 s (hold = 3 × Hello) | 10 s / 40 s (dead = 4 × Hello) |
| ¿Los temporizadores deben coincidir? | No | **Sí** |
| Qué debe coincidir | Número de AS y valores K | Área, Hello/Dead, subred y máscara, autenticación, stub, MTU |
 
## 9. Router ID
 
El **Router ID (RID)** es la «cédula» del router: un identificador único.
 
**Cómo se elige (se usa la primera opción que exista):**
1. **Configurado a mano**: `router-id 1.1.1.1`.
2. **La mayor IP de una loopback**, si no hay `router-id`. Se prefiere porque una loopback es virtual y nunca se cae.
3. **La mayor IP de una interfaz física activa**, si no hay loopback.
«Mayor IP» se compara octeto por octeto: 192.168.1.1 es mayor que 10.255.255.255, porque 192 > 10.
 
**Características:**
- Es un número de **32 bits** escrito **como una IPv4**, **también en OSPFv3**. Es solo una etiqueta: no necesita existir en ninguna interfaz.
- **Identifica al router en la LSDB** (cada LSA dice quién la originó) y **desempata la elección de DR/BDR**.
- Si se cambia en un proceso **ya activo**, no se aplica hasta reiniciar el proceso con `clear ip ospf process`. Esto reinicia todas las adyacencias OSPF de ese router.
- Un router **solo con IPv6** no tiene de dónde tomar el RID: **hay que configurarlo a mano** o OSPFv3 no arranca.
**Buena práctica:** fijarlo siempre a mano. En el curso: **R1 = 1.1.1.1, R2 = 2.2.2.2, R3 = 3.3.3.3**.
 
## 10. Estados de vecino
 
**Descubrimiento:**
 
| Estado | Qué pasa |
|---|---|
| **Down** | Aún no ha recibido Hello |
| **Init** | Recibió un Hello, pero **no se ve en él** (el vecino aún no lo lista) |
| **2-Way** | Se ve en el Hello del vecino: comunicación en ambos sentidos. **Aquí se elige DR/BDR** |
 
**Sincronización de bases de datos:**
 
| Estado | Qué pasa |
|---|---|
| **ExStart** | Deciden quién manda el intercambio (gana el **mayor RID**) |
| **Exchange** | Intercambian **DBD** (el índice) |
| **Loading** | Piden con **LSR** lo que falta y lo reciben en **LSU** |
| **Full** | LSDB sincronizada: **adyacencia completa** |
 
- En un enlace **punto a punto** y entre DR/BDR y los demás, lo normal es **FULL**.
- Entre **dos DROTHER** del mismo segmento, lo normal es quedarse en **2-WAY**: **no es una falla**.
- Un vecino **atascado en INIT, EXSTART o EXCHANGE** apunta a parámetros distintos (timers, máscara, MTU).
## 11. DR y BDR en redes multiacceso
 
### ¿Qué son?
 
En una red **multiacceso** (varios routers conectados al mismo switch Ethernet), OSPF asigna cargos:
 
- **DR (*Designated Router*, router designado):** el **coordinador** del segmento. Todos le envían sus LSA y él las reparte.
- **BDR (*Backup DR*):** el **suplente**. Recibe lo mismo que el DR, así que si el DR falla, lo reemplaza de inmediato.
- **DROTHER:** los demás routers, sin cargo.
**Analogía:** un grupo de 30 compañeros. En lugar de que cada uno le escriba en privado a los otros 29, todos le avisan al **delegado** (DR), que comunica a todos. El **subdelegado** (BDR) está al tanto de todo por si el delegado falta.
 
### El problema que resuelven
 
Sin DR, todos formarían adyacencia completa con todos (malla completa):
 
**Adyacencias = n(n−1)/2**
 
| Routers | Sin DR | Con DR y BDR (2n − 3) |
|---|---|---|
| 5 | 10 | 7 |
| 6 | 15 | 9 |
| 10 | 45 | 17 |
 
Con DR/BDR, cada DROTHER solo llega a **FULL** con el DR y el BDR; entre DROTHER quedan en **2-WAY**.
 
### Direcciones de multidifusión
 
| Dirección | Quién escucha | Uso |
|---|---|---|
| **224.0.0.6** (AllDRouters) | Solo el DR y el BDR | Los DROTHER envían aquí sus LSA |
| **224.0.0.5** (AllSPFRouters) | Todos los routers OSPF | El DR reparte aquí las LSA; también se usa para Hello |
 
### Elección del DR y el BDR
 
**Reglas:**
- Gana la **mayor prioridad de interfaz** (0–255; **por omisión 1**).
- **Empate:** gana el **mayor Router ID**.
- **Prioridad 0:** nunca será DR ni BDR.
- El **segundo lugar** queda como BDR.
**Lo que sorprende:**
- La elección **no es preferente**: un router «mejor» que llega tarde **no desplaza** al DR actual.
- Por eso **el orden de encendido importa**.
- Para repetir la elección: `clear ip ospf process`.
```
R2(config)# interface g0/1
R2(config-if)# ip ospf priority 100
```
Con prioridad 100 en G0/1, R2 será DR de ese segmento **en la próxima elección**.
 
**Para el laboratorio:** un enlace **Ethernet entre dos routers también elige DR/BDR**. En el enlace **serial (punto a punto) no hay elección** y el vecino aparece como **`FULL/ -`**.
 
## 12. LSA y LSDB
 
| LSA | Nombre | ¿Quién la genera? | Alcance |
|---|---|---|---|
| 1 | **Router** | **Cada router**: sus enlaces y costos | Su área |
| 2 | **Network** | **El DR** de un segmento multiacceso | Su área |
| 3 | **Summary** | **El ABR**: redes de otras áreas | Entre áreas |
| 4 | **ASBR Summary** | **El ABR**: cómo llegar al ASBR | Entre áreas |
| 5 | **External** | **El ASBR**: rutas externas (p. ej. la ruta por omisión) | Todo el dominio |
 
- **ABR** (*Area Border Router*): router con interfaces en el área 0 y en otra área.
- **ASBR** (*Autonomous System Boundary Router*): router que inyecta rutas externas.
- **OSPFv3 agrega:** tipo 8 (**Link**) y tipo 9 (**Intra-Area Prefix**).
- En **área única**, como en el laboratorio, verá sobre todo **LSA 1 y 2**, y **una 5** por la ruta por omisión.
**Vida de una LSA:** tiene **número de secuencia** (para saber cuál es la más reciente), **se refresca cada 30 min** y **expira a los 60 min** si no se refresca.
 
## 13. Taller resuelto: SPF a mano
 
Topología (costos OSPF de cada enlace), calculando desde **A (Liberia)**:
 
| Enlace | Costo |
|---|---|
| A–B (Liberia–Bagaces) | 10 |
| A–E (Liberia–Santa Cruz) | 64 |
| B–C (Bagaces–Cañas) | 10 |
| B–E (Bagaces–Santa Cruz) | 50 |
| C–D (Cañas–Tilarán) | 1 |
| C–F (Cañas–Nicoya) | 20 |
| E–F (Santa Cruz–Nicoya) | 1 |
 
**Tabla de trabajo** (costo/vía; ✓ = confirmado):
 
| Paso | Confirmado | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 0 | A (0) | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | — (revisa vecinos de A) | 10/B | ∞ | ∞ | 64/E | ∞ |
| 2 | B (10) | ✓ | 20/B | ∞ | **60/B** | ∞ |
| 3 | C (20) | | ✓ | 21/B | 60/B | 40/B |
| 4 | D (21) | | | ✓ | 60/B | 40/B |
| 5 | F (40) | | | | **41/B** | ✓ |
| 6 | E (41) | | | | ✓ | |
 
**Resultado final:** B = 10, C = 20, D = 21, F = 40, E = 41. **Siguiente salto: B para todos.**
 
**¿Por qué A no usa su enlace directo a E?** El directo cuesta 64. El camino A→B→C→F→E cuesta 10 + 10 + 20 + 1 = **41**, que es menor (y A→B→E cuesta 60, también menor que 64).
 
**Si falla el enlace B–C:** el árbol se recalcula sin ese enlace:
 
| Destino | Nuevo costo | Camino |
|---|---|---|
| B | 10 | A→B |
| E | 60 | A→B→E (60 < 64 directo) |
| F | 61 | A→B→E→F |
| C | 81 | A→B→E→F→C |
| D | 82 | A→B→E→F→C→D |
 
El siguiente salto **sigue siendo B** en todos los casos.
 
## 14. El costo OSPF
 
$$\text{costo} = \frac{\text{ancho de banda de referencia}}{\text{ancho de banda de la interfaz}}$$
 
- **Referencia por omisión: 100 Mb/s.** El resultado se trunca a entero, y **el mínimo es 1**.
- **El costo de una ruta es la suma de los costos de las interfaces de salida** hacia el destino.
| Interfaz | Ancho de banda | Costo (ref. 100 Mb/s) |
|---|---|---|
| Serial (`bandwidth 128`) | 128 kb/s | **781** |
| Serial T1 | 1,544 Mb/s | **64** |
| Ethernet | 10 Mb/s | **10** |
| FastEthernet | 100 Mb/s | **1** |
| GigabitEthernet | 1 Gb/s | **1** |
| 10 GigabitEthernet | 10 Gb/s | **1** |
 
**El problema:** con la referencia de 100 Mb/s, **FastEthernet, Gigabit y 10 Gigabit valen 1**: OSPF no distingue entre ellos.
 
**Las soluciones:**
- `auto-cost reference-bandwidth 10000` (en Mb/s) **en todos los routers** (si no, los costos quedan inconsistentes). Con esa referencia: 10G = 1, Gigabit = 10, FastEthernet = 100.
- `ip ospf cost N` en una interfaz, para fijar el costo a mano.
### ¿Qué camino elige LIB-R1 hacia la LAN2?
 
Topología: LIB-R1 — LIB-R2 — LIB-R3 por Gigabit (costo 1 cada uno), y un **serial directo LIB-R1 — LIB-R3 de 128 kb/s (costo 781)**. LAN2 (192.168.70.192/26) está en LIB-R3.
 
| Camino | Costo | Saltos | Resultado |
|---|---|---|---|
| Por LIB-R2 | 1 + 1 + 1 = **3** | más saltos | **Se instala ✓** |
| Por el serial | 781 + 1 = **782** | menos saltos | Queda de respaldo |
 
En el Laboratorio 09, **RIP escogía el serial porque solo cuenta saltos**. OSPF mira el ancho de banda.
 
Si el serial se cambiara por un enlace FastEthernet (costo 1), el camino directo costaría 1 + 1 = **2** y le ganaría a 3.
 
## 15. Configuración de OSPFv2
 
```
R1(config)# router ospf 10
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.70.0 0.0.0.127 area 0
R1(config-router)# network 192.168.70.172 0.0.0.3 area 0
R1(config-router)# network 192.168.70.164 0.0.0.3 area 0
R1(config-router)# passive-interface g0/1
R1(config-router)# exit
! Alternativa en IOS 15: habilitar desde la interfaz
R1(config)# interface g0/2
R1(config-if)# ip ospf 10 area 0
```
 
| Elemento | Significado |
|---|---|
| `router ospf 10` | **10 es el ID de proceso**: solo tiene sentido **local**, puede ser distinto en cada router (a diferencia del AS de EIGRP, que debe coincidir) |
| `network <red> <wildcard> area <n>` | Decide **qué interfaces participan y en qué área** |
| `passive-interface g0/1` | Anuncia la LAN, pero **no envía Hello** hacia las PC |
| `ip ospf 10 area 0` (en la interfaz) | Alternativa al `network`: habilita OSPF directamente en esa interfaz |
 
### La máscara wildcard
 
**wildcard = 255.255.255.255 − máscara de subred**
 
| Prefijo | Máscara | Wildcard | Uso típico |
|---|---|---|---|
| /25 | 255.255.255.128 | 0.0.0.127 | LAN de 126 hosts |
| /26 | 255.255.255.192 | 0.0.0.63 | LAN de 62 hosts |
| /27 | 255.255.255.224 | 0.0.0.31 | LAN de 30 hosts |
| /28 | 255.255.255.240 | 0.0.0.15 | LAN de 14 hosts |
| /30 | 255.255.255.252 | 0.0.0.3 | Enlace entre routers |
| /32 | 255.255.255.255 | 0.0.0.0 | Una interfaz exacta |
 
Un bit en **0** en la wildcard obliga a que ese bit **coincida**; un bit en **1** dice «me da igual». **Truco:** `network 192.168.70.173 0.0.0.0 area 0` activa **solo esa interfaz**.
 
### Propagar la ruta por omisión
 
```
! En el router de borde (LIB-R1)
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.33
R1(config)# router ospf 10
R1(config-router)# default-information originate
```
 
```
R3# show ip route | include 0.0.0.0
O*E2 0.0.0.0/0 [110/1] via 192.168.70.169, 00:02:10, GigabitEthernet0/0
```
 
- LIB-R1 se convierte en **ASBR**: inyecta una ruta externa (**LSA tipo 5**).
- Los demás la reciben como **O*E2**, sin configurar nada más. El `*` indica que es candidata a ruta por omisión.
| Tipo externo | Cómo se calcula el costo | Cuándo conviene |
|---|---|---|
| **E2** (por omisión) | El costo externo **se mantiene fijo (1)** en toda el área | Una sola salida |
| **E1** | Al costo externo **se le suma el costo interno** hasta el ASBR | Varias salidas a Internet y se quiere usar la más cercana |
 
## 16. Verificación y lectura de salidas
 
| Comando | ¿Qué responde? |
|---|---|
| `show ip protocols` | Proceso, Router ID, redes anunciadas, interfaces pasivas, DA |
| `show ip ospf neighbor` | Vecinos, estado (FULL, 2WAY), rol DR/BDR y tiempo Dead |
| `show ip ospf interface brief` | Interfaces en OSPF, área, costo, estado (DR, BDR, P2P) |
| `show ip route ospf` | Rutas aprendidas por OSPF con su [DA/costo] |
| `show ip ospf database` | Las LSA de la LSDB |
 
### Leer `show ip ospf neighbor`
 
```
R1# show ip ospf neighbor
Neighbor ID   Pri State      Dead Time  Address          Interface
2.2.2.2         1 FULL/DR    00:00:36   192.168.70.174   GigabitEthernet0/2
3.3.3.3         0 FULL/ -    00:00:31   192.168.70.166   Serial0/0/0
```
 
- **Neighbor ID**: el Router ID del vecino.
- **Pri**: su prioridad. En el serial aparece 0 porque en punto a punto no hay elección.
- **State**: `FULL/DR` = adyacencia completa y ese vecino es el DR del segmento. `FULL/ -` = adyacencia completa en un enlace punto a punto, sin DR.
- **Dead Time**: cuenta regresiva desde 40 s; se reinicia con cada Hello.
- **Address**: la IP de la interfaz del vecino.
### Leer la tabla de enrutamiento de LIB-R1
 
```
R1# show ip route
Gateway of last resort is 203.0.113.33 to network 0.0.0.0
     192.168.70.0/24 is variably subnetted, 9 subnets, 4 masks
C       192.168.70.0/25 is directly connected, GigabitEthernet0/1
O       192.168.70.168/30 [110/2] via 192.168.70.174, 00:04:21, GigabitEthernet0/2
C       192.168.70.172/30 is directly connected, GigabitEthernet0/2
O       192.168.70.177/32 [110/2] via 192.168.70.174, 00:04:21, GigabitEthernet0/2
O       192.168.70.192/26 [110/3] via 192.168.70.174, 00:04:21, GigabitEthernet0/2
S*   0.0.0.0/0 [1/0] via 203.0.113.33
```
 
| Elemento | Significado |
|---|---|
| `O` | Ruta **intra-área** aprendida por OSPF |
| `[110/3]` | DA 110 / **costo acumulado** 3 |
| `via 192.168.70.174` | Siguiente salto: la IP del vecino |
| `O IA` | Ruta **entre áreas** (*inter-area*) |
| `O E2` / `O E1` | Ruta **externa** tipo 2 o tipo 1 |
| `.177/32` | La **loopback se anuncia como ruta de host** |
| `S*` | En R1 la ruta por omisión es estática (DA 1), porque R1 es quien la originó |
 
**¿Por qué la Loopback0 de LIB-R2 aparece como /32 si se configuró /28?** OSPF anuncia las loopback como **rutas de host /32**. Si se quiere anunciar la /28, se configura `ip ospf network point-to-point` en la loopback. No es un error de configuración.
 
## 17. Solución de problemas
 
| Síntoma | Causa probable | Comando para comprobar |
|---|---|---|
| No aparece ningún vecino | Área, timers o máscara distintos; **interfaz pasiva en un enlace entre routers**; `network` mal escrito | `show ip ospf interface` · `show ip protocols` |
| Vecino en **INIT** | Solo un lado recibe Hello (ACL, enlace a medias) | `show ip ospf neighbor` · `debug ip ospf adj` |
| Vecino en **EXSTART/EXCHANGE** | **MTU distinta** en los extremos | `show interfaces` · `show ip ospf neighbor` |
| Falta una red en las tablas | La interfaz no entró al proceso (wildcard o área) | `show ip ospf interface brief` |
| Rutas que «saltan» | **Router ID duplicado** | `show ip protocols` en cada router |
 
## 18. OSPF multiárea (conceptual)
 
En el curso y el laboratorio se trabaja en **área única (área 0)**, pero conviene entender por qué existen las áreas:
 
- **Por qué dividir:** **LSDB más pequeñas**, **SPF que se recalcula solo dentro del área afectada** y **resúmenes de rutas** entre áreas.
- **Área 0 (backbone):** todas las demás áreas **se conectan a ella**.
- **ABR:** router con interfaces en el área 0 y en otra área; genera **LSA tipo 3**.
- **ASBR:** router que inyecta rutas externas (**LSA tipo 5**).
- En la tabla, las rutas de otras áreas aparecen como **O IA**.
Ejemplo de la presentación: área 0 en Liberia (backbone), área 1 en Nicoya y área 2 en Cañas, cada una unida al backbone por un ABR.
 
## 19. OSPFv3 y doble pila
 
### OSPFv2 frente a OSPFv3
 
| Aspecto | OSPFv2 | OSPFv3 |
|---|---|---|
| Rutas que anuncia | IPv4 | IPv6 |
| Documento | RFC 2328 (1998) | RFC 5340 (2008) |
| Dirección de origen de los paquetes | IPv4 de la interfaz | **Link-local (FE80::/10)** |
| Multidifusión | 224.0.0.5 · 224.0.0.6 | FF02::5 · FF02::6 |
| Cómo se habilita | `network` + wildcard en el proceso | **En cada interfaz**: `ipv6 ospf 10 area 0` |
| Router ID | 32 bits | 32 bits (**a mano si no hay IPv4**) |
| Siguiente salto en la tabla | IPv4 del vecino | **Link-local del vecino** |
| Igual en ambos | Costo, SPF, DR/BDR, estados, áreas, DA 110 | Costo, SPF, DR/BDR, estados, áreas, DA 110 |
 
### Doble pila: dos procesos que no se mezclan
 
En un mismo router y con los mismos cables corren **dos procesos independientes**:
- OSPFv2 (IPv4): su tabla de vecinos, su LSDB y la tabla `ip route`.
- OSPFv3 (IPv6): su tabla de vecinos, su LSDB y la tabla `ipv6 route`.
Consecuencias:
- Una **falla de cable afecta a ambos** procesos, y **cada uno converge por su cuenta**.
- Un **error de configuración de OSPFv3 no afecta a IPv4**, y viceversa: se diagnostican por separado.
- Por eso en el laboratorio se verifica **dos veces**: `ping` y `ping ipv6`, `show ip route` y `show ipv6 route`.
### Configuración de OSPFv3 (LIB-R1)
 
```
R1(config)# ipv6 unicast-routing
R1(config)# ipv6 router ospf 10
R1(config-rtr)# router-id 1.1.1.1
R1(config-rtr)# passive-interface g0/1
R1(config-rtr)# default-information originate
R1(config-rtr)# exit
R1(config)# ipv6 route ::/0 2001:DB8:FFFF:4::1
R1(config)# interface g0/1
R1(config-if)# ipv6 ospf 10 area 0
R1(config-if)# interface g0/2
R1(config-if)# ipv6 ospf 10 area 0
R1(config-if)# interface s0/0/0
R1(config-if)# ipv6 ospf 10 area 0
```
 
Detalles que cuentan:
- **Sin `ipv6 unicast-routing`**, el router no enruta IPv6 ni levanta OSPFv3.
- **No hay comando `network`**: se habilita en cada interfaz.
- **Fijar las link-local** (FE80::1, ::2, ::3) hace las tablas mucho más fáciles de leer.
- **La interfaz hacia el ISP no entra a OSPF**: la salida a Internet se maneja con la ruta estática por omisión (`::/0`) y `default-information originate`.
### Verificación de OSPFv3
 
```
R3# show ipv6 ospf neighbor
Neighbor ID   Pri State      Dead Time  Interface ID  Interface
2.2.2.2         1 FULL/BDR   00:00:34   4             GigabitEthernet0/0
1.1.1.1         0 FULL/ -    00:00:38   6             Serial0/0/0
 
R3# show ipv6 route ospf
OE2 ::/0 [110/1]
      via FE80::2, GigabitEthernet0/0
O    2001:DB8:B0CA:10::/64 [110/3]
      via FE80::2, GigabitEthernet0/0
O    2001:DB8:B0CA:A1::/64 [110/2]
      via FE80::2, GigabitEthernet0/0
```
 
- El vecino se identifica por su **Router ID** (formato IPv4).
- El **siguiente salto es la link-local** FE80::2.
- **Los costos son los mismos** que en IPv4.
## 20. Reflexión
 
Entre el 21 y el 22 de junio de 2026, un corte de fibra en el operador Karib Cable dejó su tráfico casi en cero, y el tráfico nacional de Santa Lucía cayó cerca de un 60 % (fuente: Cloudflare Radar, usada solo como disparador).
 
**Conexión con OSPF:** un protocolo rápido **no sirve si no existe un camino alterno**. OSPF converge en segundos **solo si la topología le ofrece un plan B**, como el serial del laboratorio. Primero va la **redundancia física**; el protocolo la aprovecha. Negocios como hoteles, datáfonos o clínicas no pueden esperar los minutos de convergencia de RIP.
 
## 21. Síntesis y datos para memorizar
 
### Los tres protocolos del curso
 
| | RIPv2 | EIGRP | OSPF |
|---|---|---|---|
| Tipo | Vector distancia | Vector distancia avanzado | Estado de enlace |
| Métrica | Saltos (máx. 15) | Compuesta (ancho de banda y retardo) | Costo (ancho de banda) |
| Algoritmo | Bellman-Ford | DUAL | SPF (Dijkstra) |
| Distancia administrativa | 120 | 90 interna · 170 externa | 110 |
| Actualizaciones | Periódicas, cada 30 s | Parciales, por evento | Por evento + refresco 30 min |
| Convergencia | Lenta | Muy rápida (sucesor factible) | Rápida |
| Estándar | Abierto (RFC 2453) | Cisco, publicado en RFC 7868 | Abierto (RFC 2328 / 5340) |
| Versión IPv6 | RIPng | EIGRP para IPv6 | OSPFv3 |
 
### Números clave de OSPF
 
| Dato | Valor |
|---|---|
| Distancia administrativa | 110 |
| Protocolo IP | 89 |
| Multidifusión IPv4 | 224.0.0.5 (todos) · 224.0.0.6 (DR/BDR) |
| Multidifusión IPv6 | FF02::5 · FF02::6 |
| Hello / Dead (Ethernet y punto a punto) | 10 s / 40 s |
| Hello / Dead (NBMA) | 30 s / 120 s |
| Refresco / expiración de LSA | 30 min / 60 min |
| Referencia de costo por omisión | 100 Mb/s |
| Costo serial 128 kb/s / T1 / Ethernet / Fast / Gigabit | 781 / 64 / 10 / 1 / 1 |
| Prioridad DR por omisión / rango | 1 / 0–255 |
| Adyacencias en malla completa | n(n−1)/2 |
| Router ID del curso | R1 = 1.1.1.1 · R2 = 2.2.2.2 · R3 = 3.3.3.3 |
| RFC | OSPFv2: 2328 (1998) · OSPFv3: 5340 (2008) |
| Dijkstra | 1959 |
 
---
 
# Parte 2. Quiz
 
**Instrucciones:** marque con una **x** la única opción correcta de cada pregunta, cambiando `[ ]` por `[x]`. Son 66 preguntas. Las respuestas y sus explicaciones están en la **Parte 3**, separadas del quiz. En las preguntas de costo, use la referencia de 100 Mb/s salvo que se indique otra, trunque a entero y recuerde que el costo mínimo es 1.
 
---
 
## Sección A. Estado de enlace y SPF
 
**1.** ¿Qué comparte un router que usa un protocolo de estado de enlace?
 
- [ ] a) Su tabla de rutas completa con los vecinos directos
- [ ] b) El estado de sus propios enlaces: vecinos y costos
- [ ] c) Solo las rutas que cambiaron desde la última vez
- [ ] d) La distancia que su vecino le reportó a cada red
**2.** ¿Cuáles son las dos grandes familias de protocolos de enrutamiento dinámico interior (IGP)?
 
- [ ] a) Estático y dinámico
- [ ] b) Vector distancia y estado de enlace
- [ ] c) Vector de ruta y estado de enlace
- [ ] d) Con clase y sin clase
**3.** BGP, el protocolo que se usa entre organizaciones en Internet, es de tipo:
 
- [ ] a) Vector distancia avanzado
- [ ] b) Estado de enlace puro
- [ ] c) Vector distancia clásico
- [ ] d) Vector de ruta
**4.** ¿Qué algoritmo usa OSPF para calcular las rutas?
 
- [ ] a) SPF de Dijkstra
- [ ] b) Bellman-Ford
- [ ] c) DUAL
- [ ] d) Split horizon
**5.** ¿Cuándo envía OSPF información de enrutamiento?
 
- [ ] a) La tabla completa cada 30 s a sus vecinos
- [ ] b) Al ocurrir un cambio, más un refresco cada 30 min
- [ ] c) Solo cuando un vecino se la solicita con una Query
- [ ] d) Cada 60 minutos, cuando expira cada LSA del área
**6.** Si todos los routers de un área OSPF tienen exactamente la misma LSDB, ¿todos tienen la misma tabla de enrutamiento?
 
- [ ] a) Sí, porque todos comparten exactamente el mismo mapa
- [ ] b) Sí, siempre que todos los enlaces tengan igual costo
- [ ] c) No: cada router se pone como raíz y calcula su árbol
- [ ] d) No: cada router guarda una LSDB distinta en su área
**7.** ¿Cuál es el orden correcto de los cinco pasos para construir el mapa?
 
- [ ] a) Inundar → descubrir vecinos → armar LSA → medir → SPF
- [ ] b) Medir enlaces → SPF → descubrir vecinos → LSA → inundar
- [ ] c) Descubrir vecinos → SPF → inundar → medir → armar LSA
- [ ] d) Descubrir vecinos → medir → armar LSA → inundar → SPF
**8.** En OSPF, ¿qué es la inundación?
 
- [ ] a) Enviar la tabla de rutas completa a cada vecino directo
- [ ] b) Hacer llegar la LSA de un router a todos los del área
- [ ] c) Enviar Hello por todas las interfaces cada 10 segundos
- [ ] d) Reenviar consultas a los vecinos cuando no hay respaldo
**9.** ¿Por qué en OSPF un dato viejo de un vecino no puede crear un bucle?
 
- [ ] a) Porque OSPF admite como máximo 15 saltos
- [ ] b) Porque el vecino debe cumplir la condición de factibilidad
- [ ] c) Porque cada router calcula sus rutas con el mapa completo
- [ ] d) Porque las LSA expiran a los 30 segundos
**10.** En el algoritmo de Dijkstra, ¿qué nodo se confirma en cada paso?
 
- [ ] a) El vecino directo con el enlace de menor costo
- [ ] b) El pendiente con el menor costo acumulado
- [ ] c) El nodo con más enlaces hacia otros routers
- [ ] d) El nodo con el mayor Router ID del área
**11.** Al iniciar el cálculo SPF, ¿qué costo tienen los nodos?
 
- [ ] a) La raíz tiene costo 1 y los demás costo 0
- [ ] b) La raíz tiene costo 0 y los demás infinito
- [ ] c) Todos empiezan con el costo de su enlace
- [ ] d) La raíz tiene infinito y los demás costo 0
**12.** Según la presentación, ¿en cuál escenario empieza a justificarse OSPF?
 
- [ ] a) Varias sucursales, enlaces redundantes y equipos de varias marcas
- [ ] b) Una sola sede con dos routers del mismo fabricante y sin respaldo
- [ ] c) Una red pequeña donde lo más importante es usar poca memoria
- [ ] d) Cualquier red, porque OSPF no tiene ningún costo adicional
## Sección B. Paquetes, Hello, Router ID y estados
 
**13.** ¿Cuál es la distancia administrativa de OSPF?
 
- [ ] a) 90
- [ ] b) 120
- [ ] c) 170
- [ ] d) 110
**14.** ¿Qué número de protocolo IP usa OSPF?
 
- [ ] a) 88
- [ ] b) 520
- [ ] c) 179
- [ ] d) 89
**15.** ¿Qué paquete OSPF funciona como «el índice de un libro» (lista de encabezados de LSA)?
 
- [ ] a) Hello
- [ ] b) LSR
- [ ] c) DBD
- [ ] d) LSAck
**16.** ¿Qué paquete se usa para pedir el detalle de las LSA que faltan?
 
- [ ] a) LSU
- [ ] b) DBD
- [ ] c) LSAck
- [ ] d) LSR
**17.** ¿Qué paquete transporta las LSA completas?
 
- [ ] a) LSU
- [ ] b) LSR
- [ ] c) Hello
- [ ] d) DBD
**18.** ¿Cuál de estos valores **no** debe coincidir entre dos vecinos OSPF?
 
- [ ] a) Número de área
- [ ] b) Router ID
- [ ] c) Intervalos Hello y Dead
- [ ] d) Red y máscara (OSPFv2)
**19.** ¿Cuáles son los temporizadores Hello y Dead en una red Ethernet?
 
- [ ] a) Hello 5 s y Dead 15 s
- [ ] b) Hello 30 s y Dead 120 s
- [ ] c) Hello 10 s y Dead 30 s
- [ ] d) Hello 10 s y Dead 40 s
**20.** A diferencia de EIGRP, en OSPF los temporizadores Hello y Dead:
 
- [ ] a) Pueden ser distintos en cada extremo del enlace
- [ ] b) Solo deben coincidir en los enlaces seriales
- [ ] c) Se negocian y ambos adoptan el valor menor
- [ ] d) Deben ser idénticos o no se forma la adyacencia
**21.** Un vecino se queda atascado en EXSTART/EXCHANGE. ¿Cuál es la causa más probable?
 
- [ ] a) MTU distinta en los extremos
- [ ] b) Router ID duplicado en el área
- [ ] c) Interfaz pasiva hacia la LAN
- [ ] d) Falta la ruta por omisión
**22.** Un router no tiene `router-id`. Tiene Loopback0 = 10.1.1.1, Loopback1 = 172.16.0.1 y una interfaz física activa con 192.168.1.1. ¿Cuál será su Router ID?
 
- [ ] a) 192.168.1.1
- [ ] b) 10.1.1.1
- [ ] c) 0.0.0.0
- [ ] d) 172.16.0.1
**23.** Se cambia el `router-id` en un proceso OSPF que ya está activo. ¿Qué hay que hacer?
 
- [ ] a) Ejecutar `clear ip ospf process` para aplicarlo
- [ ] b) Nada: se aplica de inmediato en todos los vecinos
- [ ] c) Nada: el router se reinicia de forma automática
- [ ] d) Apagar y encender solo la interfaz de la LAN
**24.** ¿En qué estado de vecino se elige el DR y el BDR?
 
- [ ] a) 2-Way
- [ ] b) Init
- [ ] c) Loading
- [ ] d) Full
**25.** ¿Qué significa que un vecino esté en estado INIT?
 
- [ ] a) Las bases de datos ya están sincronizadas
- [ ] b) Se intercambian los paquetes DBD (el índice)
- [ ] c) Recibió un Hello, pero no se ve listado en él
- [ ] d) Se decide quién manda el intercambio de bases
**26.** ¿Qué ocurre en el estado LOADING?
 
- [ ] a) Aún no se ha recibido ningún Hello del vecino
- [ ] b) Se decide quién manda según el mayor Router ID
- [ ] c) La LSDB ya quedó sincronizada por completo
- [ ] d) Se pide con LSR lo que falta y llega en LSU
## Sección C. DR/BDR y LSA
 
**27.** Seis routers comparten un mismo segmento Ethernet. Sin DR, ¿cuántas adyacencias completas habría?
 
- [ ] a) 12
- [ ] b) 15
- [ ] c) 30
- [ ] d) 9
**28.** ¿A qué dirección envían los DROTHER sus LSA para que las reciban el DR y el BDR?
 
- [ ] a) 224.0.0.5
- [ ] b) 224.0.0.9
- [ ] c) 224.0.0.6
- [ ] d) 224.0.0.10
**29.** En LIB-R2, `show ip ospf neighbor` muestra un vecino en estado `2WAY/DROTHER` dentro de una LAN con cinco routers. ¿Qué significa?
 
- [ ] a) Es normal: dos DROTHER no forman adyacencia completa
- [ ] b) Es un error: todos los vecinos deben estar en FULL
- [ ] c) El vecino tiene un Router ID duplicado en el área
- [ ] d) La MTU de los dos extremos no coincide
**30.** Tres routers con prioridad 1 y Router ID 1.1.1.1, 2.2.2.2 y 3.3.3.3 se encienden al mismo tiempo en una LAN. ¿Cuál será el DR?
 
- [ ] a) 3.3.3.3
- [ ] b) 1.1.1.1
- [ ] c) 2.2.2.2
- [ ] d) Ninguno, porque la prioridad es baja
**31.** R2 ya es el DR de un segmento. Se conecta R4 con prioridad 200. ¿Qué pasa?
 
- [ ] a) R2 sigue como DR: la elección no es preferente
- [ ] b) R4 se vuelve DR de inmediato por su prioridad
- [ ] c) R4 se vuelve BDR y R2 pasa a ser un DROTHER
- [ ] d) Se repite la elección cada vez que llega un router
**32.** ¿Qué significa configurar `ip ospf priority 0` en una interfaz?
 
- [ ] a) Que siempre ganará la elección de DR
- [ ] b) Que se desempata solo con el Router ID
- [ ] c) Que quedará siempre como BDR
- [ ] d) Que nunca será DR ni BDR
**33.** En un enlace serial punto a punto entre dos routers OSPF:
 
- [ ] a) No hay elección y el vecino aparece como `FULL/ -`
- [ ] b) Se elige el DR por prioridad y el BDR por Router ID
- [ ] c) Ambos quedan en 2-WAY como DROTHER entre sí
- [ ] d) Se elige un DR, pero no se elige ningún BDR
**34.** ¿Quién genera la LSA tipo 1 (Router)?
 
- [ ] a) El DR del segmento
- [ ] b) El ABR del área
- [ ] c) Cada router del área
- [ ] d) El ASBR del dominio
**35.** ¿Qué describe la LSA tipo 5 (External)?
 
- [ ] a) El DR describe un segmento multiacceso
- [ ] b) El ABR anuncia las redes de otras áreas
- [ ] c) Cada router describe sus propios enlaces
- [ ] d) El ASBR anuncia rutas externas al dominio
**36.** ¿Cuál es la vida de una LSA?
 
- [ ] a) Se refresca cada 30 min y expira a los 60 min
- [ ] b) Se refresca cada 30 s y expira a los 180 s
- [ ] c) Se refresca cada 10 s y expira a los 40 s
- [ ] d) Se refresca cada 60 min y expira a los 30 min
## Sección D. Costo y configuración de OSPFv2
 
**37.** ¿Cuál es la fórmula del costo OSPF?
 
- [ ] a) Ancho de banda de la interfaz ÷ ancho de banda de referencia
- [ ] b) Ancho de banda de referencia ÷ ancho de banda de la interfaz
- [ ] c) 256 × (10⁷ ÷ ancho de banda mínimo + suma de retardos ÷ 10)
- [ ] d) Número de saltos entre el router y la red de destino
**38.** Con la referencia por omisión de 100 Mb/s, ¿cuál es el problema?
 
- [ ] a) Las interfaces seriales quedan con costo cero
- [ ] b) FastEthernet, Gigabit y 10 Gigabit valen 1
- [ ] c) Gigabit queda con más costo que FastEthernet
- [ ] d) OSPF no puede calcular el costo de las seriales
**39.** ¿Cuál es una solución correcta a ese problema?
 
- [ ] a) Cambiar `bandwidth` solo en el router central
- [ ] b) Usar `variance` para separar los enlaces rápidos
- [ ] c) `auto-cost reference-bandwidth` en todos los routers
- [ ] d) Configurar `clock rate` en las interfaces Gigabit
**40.** En `router ospf 10`, ¿qué representa el 10?
 
- [ ] a) Un número que debe coincidir en todo el área
- [ ] b) Un ID de proceso local, que puede variar por router
- [ ] c) El número de área en que entran las interfaces
- [ ] d) El número de AS público asignado a la empresa
**41.** ¿Qué hace `network 192.168.70.0 0.0.0.127 area 0`?
 
- [ ] a) Activa OSPF en todas las interfaces del router en el área 0
- [ ] b) Activa OSPF en las interfaces de 192.168.70.0/25 en el área 0
- [ ] c) Anuncia una ruta estática hacia 192.168.70.0/25 en el área 0
- [ ] d) Activa OSPF en 192.168.70.0/24 dentro del área número 127
**42.** En IOS 15, ¿cuál es la alternativa para habilitar OSPFv2 directamente en una interfaz?
 
- [ ] a) `network 0.0.0.0 area 0`
- [ ] b) `ipv6 ospf 10 area 0`
- [ ] c) `ip ospf 10 area 0`
- [ ] d) `router ospf 10 area 0`
**43.** ¿Cuál es la wildcard de una LAN /27?
 
- [ ] a) 0.0.0.63
- [ ] b) 0.0.0.15
- [ ] c) 0.0.0.31
- [ ] d) 255.255.255.224
**44.** LIB-R1 tiene una ruta estática por omisión hacia el ISP. ¿Qué hace `default-information originate` en su proceso OSPF?
 
- [ ] a) Crea la ruta estática por omisión hacia el ISP
- [ ] b) Inyecta esa ruta por omisión a OSPF como externa
- [ ] c) Convierte a R1 en el DR de todos sus segmentos
- [ ] d) Hace que R1 deje de usar su ruta estática
**45.** En LIB-R3 aparece `O*E2 0.0.0.0/0 [110/1]`. ¿Qué indica el «E2»?
 
- [ ] a) Ruta externa con costo externo fijo en toda el área
- [ ] b) Ruta externa a la que se suma el costo interno
- [ ] c) Ruta aprendida desde otra área del mismo OSPF
- [ ] d) Ruta aprendida de EIGRP como una externa tipo 2
**46.** Al inyectar la ruta por omisión con `default-information originate`, LIB-R1 se convierte en:
 
- [ ] a) ABR
- [ ] b) DR
- [ ] c) ASBR
- [ ] d) BDR
**47.** En LIB-R1, la Loopback0 de LIB-R2 aparece como 192.168.70.177/32, aunque se configuró con máscara /28. ¿Por qué?
 
- [ ] a) La máscara de la loopback se configuró mal en R2
- [ ] b) OSPF anuncia las loopback como rutas de host /32
- [ ] c) Packet Tracer no admite loopbacks con máscara /28
- [ ] d) La wildcard usada en el `network` era 0.0.0.0
**48.** ¿Qué comando muestra las interfaces en OSPF con su área, costo y estado (DR, BDR, P2P)?
 
- [ ] a) `show ip protocols`
- [ ] b) `show ip ospf interface brief`
- [ ] c) `show ip ospf neighbor detail`
- [ ] d) `show ip ospf database router`
**49.** Las rutas OSPF «saltan» (aparecen y desaparecen). ¿Cuál es la causa probable?
 
- [ ] a) MTU distinta en un enlace
- [ ] b) Área distinta en un vecino
- [ ] c) Interfaz pasiva en la LAN
- [ ] d) Router ID duplicado
**50.** ¿Cuál de estas situaciones impide que aparezca un vecino en un enlace entre dos routers?
 
- [ ] a) Interfaz pasiva en ese enlace
- [ ] b) Un vecino DROTHER en estado 2-WAY
- [ ] c) Una ruta O*E2 presente en la tabla
- [ ] d) Una loopback anunciada como /32
## Sección E. Áreas, OSPFv3 y doble pila
 
**51.** ¿Cómo se llama el área 0?
 
- [ ] a) Área stub
- [ ] b) Área regular
- [ ] c) Backbone
- [ ] d) Área externa
**52.** ¿Qué es un ABR?
 
- [ ] a) Un router que inyecta rutas externas al dominio
- [ ] b) El coordinador de un segmento Ethernet
- [ ] c) Un router con interfaces en el área 0 y en otra
- [ ] d) El router de respaldo del DR en una LAN
**53.** ¿Cómo aparecen en la tabla las rutas aprendidas de otra área OSPF?
 
- [ ] a) O E2
- [ ] b) O*E1
- [ ] c) O IA
- [ ] d) D EX
**54.** ¿Qué dirección de origen usan los paquetes de OSPFv3?
 
- [ ] a) La IPv4 de la interfaz
- [ ] b) La global unicast 2001:DB8::
- [ ] c) La multidifusión FF02::5
- [ ] d) La link-local FE80::/10
**55.** ¿Cómo se habilita OSPFv3 en las interfaces?
 
- [ ] a) En cada interfaz con `ipv6 ospf 10 area 0`
- [ ] b) Con `network` y wildcard dentro del proceso
- [ ] c) Con `network` y el prefijo IPv6 en el proceso
- [ ] d) Solo con activar `ipv6 unicast-routing`
**56.** Un router configurado solo con IPv6 (sin ninguna dirección IPv4) no logra levantar su proceso OSPFv3. ¿Cuál es la causa más probable?
 
- [ ] a) Le falta el comando `network` en el proceso
- [ ] b) OSPFv3 necesita que OSPFv2 esté activo antes
- [ ] c) No tiene Router ID: hay que configurarlo a mano
- [ ] d) La interfaz hacia el ISP no está en el área 0
**57.** ¿Qué ocurre si falta `ipv6 unicast-routing` en el router?
 
- [ ] a) OSPFv3 funciona, pero sin la ruta por omisión
- [ ] b) Solo se pierden las rutas de las link-local
- [ ] c) El router no enruta IPv6 ni levanta OSPFv3
- [ ] d) OSPFv2 también deja de funcionar en IPv4
**58.** En una red de doble pila con OSPFv2 y OSPFv3, ¿qué afirmación es correcta?
 
- [ ] a) Ambos comparten una sola LSDB para IPv4 e IPv6
- [ ] b) Un error de OSPFv3 también tumba las rutas IPv4
- [ ] c) OSPFv3 reutiliza la tabla de vecinos de OSPFv2
- [ ] d) Son dos procesos independientes, con su LSDB
## Sección F. Problemas de cálculo y Dijkstra
 
**59.** ¿Cuál es el costo OSPF de una serial con `bandwidth 128` (referencia 100 Mb/s)?
 
- [ ] a) 78
- [ ] b) 1
- [ ] c) 128
- [ ] d) 781
**60.** ¿Cuál es el costo OSPF de una serial T1 de 1,544 Mb/s (referencia 100 Mb/s)?
 
- [ ] a) 64
- [ ] b) 65
- [ ] c) 6 476
- [ ] d) 15
**61.** Todos los routers tienen `auto-cost reference-bandwidth 10000` (10 Gb/s). ¿Cuál es el costo de una interfaz Gigabit?
 
- [ ] a) 1
- [ ] b) 10
- [ ] c) 100
- [ ] d) 1 000
**62.** En la topología de LIB-R1, LIB-R2 y LIB-R3 (Gigabit de costo 1 entre R1–R2 y R2–R3, LAN2 de costo 1 en R3), se cambia el serial R1–R3 por un enlace FastEthernet (costo 1). ¿Por dónde sale LIB-R1 hacia la LAN2?
 
- [ ] a) Sigue por LIB-R2, con un costo de 3
- [ ] b) Reparte el tráfico entre los dos caminos
- [ ] c) Por el enlace directo a LIB-R3, costo 2
- [ ] d) Por LIB-R2, con un nuevo costo de 2
Para las preguntas 63 a 65 use esta topología (costos OSPF de cada enlace), calculando desde el router **A**:
 
| Enlace | A–B | A–E | B–C | B–E | C–D | C–F | E–F |
|---|---|---|---|---|---|---|---|
| Costo | 10 | 64 | 10 | 50 | 1 | 20 | 1 |
 
**63.** ¿Cuál es el costo y el siguiente salto de A hacia E?
 
- [ ] a) 41 vía B
- [ ] b) 64 vía E
- [ ] c) 60 vía B
- [ ] d) 42 vía B
**64.** ¿Por qué A no usa su enlace directo hacia E?
 
- [ ] a) Porque el enlace A–E está fuera del área 0
- [ ] b) Porque E tiene un Router ID menor que B
- [ ] c) Porque por B, C y F el costo total es 41 < 64
- [ ] d) Porque OSPF siempre prefiere menos saltos
**65.** Si falla el enlace B–C, ¿cuál es el nuevo costo y siguiente salto de A hacia D?
 
- [ ] a) 21 vía B
- [ ] b) 61 vía B
- [ ] c) 86 vía E
- [ ] d) 82 vía B
**66.** En el ejemplo de la presentación (A–B = 10, A–C = 50, B–C = 20, B–D = 60, C–D = 10), ¿cuál es el costo de A hacia D y su siguiente salto?
 
- [ ] a) 70 vía B
- [ ] b) 40 vía B
- [ ] c) 60 vía C
- [ ] d) 50 vía C
---
 
# Parte 2B. Respuesta corta y desarrollo
 
**Instrucciones:** responda en una o dos líneas. En los cálculos, escriba el procedimiento (no solo el resultado). Use la referencia de 100 Mb/s salvo que se indique otra, trunque a entero y recuerde que el costo mínimo es 1. Las soluciones están en la **Parte 3B**, al final del documento.
 
**RC1.** Defina en una oración qué es una LSA y qué es la LSDB.
 
> Respuesta: ______________________________________________
 
**RC2.** Si todos los routers del área tienen la misma LSDB, ¿por qué sus tablas de enrutamiento son distintas?
 
> Respuesta: ______________________________________________
 
**RC3.** Calcule el costo OSPF de una interfaz de 512 kb/s.
 
> Respuesta: ______________________________________________
 
**RC4.** Todos los routers tienen `auto-cost reference-bandwidth 1000`. Calcule el costo de una FastEthernet y de una Gigabit.
 
> Respuesta: ______________________________________________
 
**RC5.** En un segmento Ethernet hay 8 routers. Calcule cuántas adyacencias completas habría sin DR y cuántas con DR y BDR.
 
> Respuesta: ______________________________________________
 
**RC6.** Escriba la wildcard y el comando para meter en el área 0 la red 10.5.5.32/28.
 
> Respuesta: ______________________________________________
 
**RC7.** Un router no tiene `router-id`. Tiene Loopback0 = 192.168.10.1, Loopback1 = 10.10.10.10 y G0/0 activa con 200.1.1.1. ¿Cuál es su Router ID? Justifique.
 
> Respuesta: ______________________________________________
 
**RC8.** Cuatro routers se encienden a la vez en una LAN:
 
| Router | Prioridad | Router ID |
|---|---|---|
| R1 | 1 | 1.1.1.1 |
| R2 | 0 | 9.9.9.9 |
| R3 | 50 | 3.3.3.3 |
| R4 | 50 | 4.4.4.4 |
 
¿Quién será DR, quién BDR y qué pasa con R2?
 
> Respuesta: ______________________________________________
 
**RC9.** En una interfaz Ethernet se configura `ip ospf hello-interval 15`. ¿Cuál debería ser el intervalo Dead según la regla de la presentación, y qué debe hacerse en el router vecino?
 
> Respuesta: ______________________________________________
 
**RC10.** Escriba en orden los siete estados de vecino OSPF e indique en cuál se elige el DR/BDR.
 
> Respuesta: ______________________________________________
 
**RC11.** Aplique Dijkstra desde A en esta topología y complete costo y siguiente salto hacia B, C, D y E.
 
| Enlace | A–B | A–C | C–B | B–D | C–D | D–E |
|---|---|---|---|---|---|---|
| Costo | 5 | 2 | 1 | 4 | 8 | 3 |
 
> Respuesta: ______________________________________________
 
**RC12.** Un camino sale por una serial T1 (1,544 Mb/s), luego por una Gigabit y llega a una LAN FastEthernet. Calcule el costo total.
 
> Respuesta: ______________________________________________
 
**RC13.** En `show ip ospf neighbor`, dos DROTHER del mismo segmento aparecen en `2WAY/DROTHER`. ¿Es una falla? Explique.
 
> Respuesta: ______________________________________________
 
**RC14.** ¿Qué comando propaga la ruta por omisión de LIB-R1 a los demás routers OSPF, qué requisito tiene y cómo aparece la ruta en LIB-R3?
 
> Respuesta: ______________________________________________
 
**RC15.** Escriba los comandos mínimos para habilitar OSPFv3 con proceso 10 y Router ID 2.2.2.2 en la interfaz G0/0, área 0.
 
> Respuesta: ______________________________________________
 
---
 
# Parte 3. Hoja de respuestas y explicaciones
 
## Clave rápida
 
| # | R | # | R | # | R | # | R | # | R | # | R |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | b | 12 | a | 23 | a | 34 | c | 45 | a | 56 | c |
| 2 | b | 13 | d | 24 | a | 35 | d | 46 | c | 57 | c |
| 3 | d | 14 | d | 25 | c | 36 | a | 47 | b | 58 | d |
| 4 | a | 15 | c | 26 | d | 37 | b | 48 | b | 59 | d |
| 5 | b | 16 | d | 27 | b | 38 | b | 49 | d | 60 | a |
| 6 | c | 17 | a | 28 | c | 39 | c | 50 | a | 61 | b |
| 7 | d | 18 | b | 29 | a | 40 | b | 51 | c | 62 | c |
| 8 | b | 19 | d | 30 | a | 41 | b | 52 | c | 63 | a |
| 9 | c | 20 | d | 31 | a | 42 | c | 53 | c | 64 | c |
| 10 | b | 21 | a | 32 | d | 43 | c | 54 | d | 65 | d |
| 11 | b | 22 | d | 33 | a | 44 | b | 55 | a | 66 | b |
 
## Explicaciones
 
### Sección A
 
**1 → b.** En estado de enlace cada router describe sus propios enlaces (vecinos y costos) en su LSA. Compartir la tabla de rutas o la distancia que reportó un vecino es lo que hace el vector distancia.
 
**2 → b.** Los IGP se dividen en vector distancia (RIP, EIGRP) y estado de enlace (OSPF, IS-IS). El vector de ruta (c) es el tipo de BGP, que es un EGP, no un IGP.
 
**3 → d.** BGP es de vector de ruta (*path vector*): guarda la lista de sistemas autónomos por los que pasa cada ruta.
 
**4 → a.** OSPF usa SPF de Dijkstra. Bellman-Ford es de RIP y DUAL es de EIGRP. Split horizon es una regla para evitar bucles, no un algoritmo de cálculo de rutas.
 
**5 → b.** OSPF avisa por evento (cuando algo cambia) y además refresca cada LSA cada 30 min. La tabla completa cada 30 s es RIP, la Query es de EIGRP y 60 min es la expiración de una LSA, no su envío.
 
**6 → c.** El mapa (LSDB) es el mismo, pero cada router se coloca como raíz y calcula su propio árbol, así que las tablas son distintas. La opción d es falsa: dentro del área la LSDB es idéntica.
 
**7 → d.** Primero se descubren vecinos (Hello), luego se mide el costo de cada enlace, se arma la LSA, se inunda al área y finalmente se ejecuta SPF.
 
**8 → b.** Inundar es reenviar cada LSA de vecino en vecino hasta que llegue a todos los routers del área. Las consultas a vecinos (d) son el estado activo de EIGRP.
 
**9 → c.** OSPF no le cree a su vecino una distancia ya calculada: cada router hace su propio cálculo con el mapa completo. La condición de factibilidad (b) es de EIGRP, y el límite de 15 saltos (a) es de RIP.
 
**10 → b.** En cada paso se confirma el nodo pendiente de menor costo acumulado (no el del enlace directo más barato). Después se revisan sus vecinos.
 
**11 → b.** La raíz (el propio router) empieza con costo 0 y todos los demás nodos «en el infinito».
 
**12 → a.** OSPF se justifica con varias sucursales, enlaces redundantes y equipos de distintas marcas (es un estándar abierto). Una pyme con una sola sede y dos routers probablemente no lo necesita, y OSPF sí tiene costos: memoria, CPU, diseño y personal capacitado.
 
### Sección B
 
**13 → d.** OSPF tiene DA 110. 90 es EIGRP interno, 120 es RIP y 170 es EIGRP externo.
 
**14 → d.** OSPF usa el protocolo IP 89. El 88 es EIGRP, UDP 520 es RIP y TCP 179 es BGP.
 
**15 → c.** El DBD (*Database Description*) es el resumen de la LSDB: la lista de encabezados de LSA, como el índice de un libro.
 
**16 → d.** El LSR (*Link-State Request*) pide las LSA que faltan: «me falta el capítulo 4».
 
**17 → a.** El LSU (*Link-State Update*) lleva las LSA completas, como respuesta a un LSR o como aviso de un cambio.
 
**18 → b.** El Router ID debe ser único: no debe coincidir. Área, temporizadores, red y máscara, autenticación, indicador stub y MTU sí deben coincidir.
 
**19 → d.** En Ethernet (y en punto a punto) son Hello 10 s y Dead 40 s (Dead = 4 × Hello). 30/120 es NBMA y 5/15 son los valores de EIGRP en LAN.
 
**20 → d.** En OSPF los temporizadores deben ser idénticos o no hay adyacencia. En EIGRP sí pueden diferir en cada extremo.
 
**21 → a.** La MTU se revisa en el intercambio de DBD; si no coincide, la adyacencia se queda en EXSTART/EXCHANGE. Un Router ID duplicado provoca rutas que «saltan», no este síntoma.
 
**22 → d.** Sin `router-id`, se usa la mayor IP de una loopback, aunque haya una interfaz física con IP mayor. Entre 10.1.1.1 y 172.16.0.1 gana 172.16.0.1 (172 > 10). La 192.168.1.1 solo se usaría si no hubiera loopbacks.
 
**23 → a.** El cambio de Router ID en un proceso activo no se aplica hasta ejecutar `clear ip ospf process`, que reinicia las adyacencias OSPF de ese router.
 
**24 → a.** En 2-Way cada router ya se ve en el Hello del otro, y ahí se elige DR/BDR.
 
**25 → c.** En INIT el router recibió un Hello del vecino, pero todavía no se ve listado en él (comunicación en un solo sentido). Si se queda ahí, solo un lado recibe Hello.
 
**26 → d.** En LOADING se piden con LSR las LSA que faltan y llegan en LSU. Decidir quién manda (b) es EXSTART, y la LSDB sincronizada (c) es FULL.
 
### Sección C
 
**27 → b.** n(n−1)/2 = 6 × 5 / 2 = **15**. La opción c (30) olvida dividir entre 2.
 
**28 → c.** Los DROTHER envían a 224.0.0.6 (AllDRouters), que solo escuchan el DR y el BDR. El DR reparte después a 224.0.0.5 (todos los routers OSPF). 224.0.0.9 es RIPv2 y 224.0.0.10 es EIGRP.
 
**29 → a.** Entre dos DROTHER lo normal es quedarse en 2-WAY: solo forman adyacencia completa (FULL) con el DR y el BDR. No es una falla.
 
**30 → a.** Con prioridades iguales se desempata por el mayor Router ID: 3.3.3.3 será DR y 2.2.2.2 será BDR. La prioridad 1 es la de por omisión, no impide la elección.
 
**31 → a.** La elección no es preferente: un router «mejor» que llega tarde no desplaza al DR actual. R4 solo sería DR si R2 cae o se repite la elección con `clear ip ospf process`.
 
**32 → d.** Con prioridad 0 el router nunca participa como DR ni BDR; será siempre DROTHER en ese segmento.
 
**33 → a.** En punto a punto no hay elección de DR/BDR, y el vecino aparece como `FULL/ -`.
 
**34 → c.** La LSA tipo 1 (Router) la genera cada router con sus enlaces y costos. El DR genera la tipo 2, el ABR la 3 y la 4, y el ASBR la 5.
 
**35 → d.** La LSA tipo 5 la genera el ASBR para rutas externas, como la ruta por omisión, y se difunde a todo el dominio.
 
**36 → a.** Cada LSA se refresca cada 30 min y expira a los 60 min si no se refresca. Además lleva número de secuencia.
 
### Sección D
 
**37 → b.** Costo = referencia ÷ ancho de banda de la interfaz. La opción c es la métrica de EIGRP y la d es la de RIP.
 
**38 → b.** Con 100 Mb/s de referencia, todo lo que sea de 100 Mb/s o más da 1 o menos, y el mínimo es 1: OSPF no distingue entre FastEthernet, Gigabit y 10 Gigabit.
 
**39 → c.** `auto-cost reference-bandwidth` sube la referencia, y debe aplicarse en todos los routers para que los costos sean coherentes. La otra opción válida es `ip ospf cost` por interfaz. `variance` es de EIGRP.
 
**40 → b.** El ID de proceso solo tiene sentido local y puede ser distinto en cada router. Es una diferencia con EIGRP, donde el número de AS sí debe coincidir.
 
**41 → b.** La wildcard 0.0.0.127 corresponde a /25, así que se activa OSPF en las interfaces dentro de 192.168.70.0/25 y se colocan en el área 0. No crea rutas estáticas.
 
**42 → c.** En la interfaz: `ip ospf 10 area 0`. `ipv6 ospf 10 area 0` es el equivalente de OSPFv3.
 
**43 → c.** /27 = 255.255.255.224 → 255 − 224 = 31 → 0.0.0.31. La opción d es la máscara, no la wildcard.
 
**44 → b.** La ruta estática se crea aparte con `ip route 0.0.0.0 0.0.0.0 ...`. `default-information originate` la inyecta en OSPF como ruta externa (LSA tipo 5).
 
**45 → a.** E2 (el tipo por omisión) mantiene fijo el costo externo (1) en toda el área. E1 (b) le suma el costo interno hasta el ASBR.
 
**46 → c.** Al inyectar una ruta externa, R1 se convierte en ASBR. El ABR conecta áreas, y el DR/BDR son roles de un segmento multiacceso.
 
**47 → b.** OSPF anuncia las loopback como rutas de host /32. Para anunciar la /28 se usa `ip ospf network point-to-point` en la loopback. No es un error.
 
**48 → b.** `show ip ospf interface brief` muestra interfaces, área, costo y estado (DR, BDR, P2P).
 
**49 → d.** Un Router ID duplicado confunde la LSDB (no se sabe de quién es cada LSA) y hace que las rutas aparezcan y desaparezcan. Se revisa con `show ip protocols` en cada router.
 
**50 → a.** Una interfaz pasiva no envía Hello, así que en un enlace entre routers impide la adyacencia. `passive-interface` solo debe usarse hacia las LAN de usuarios.
 
### Sección E
 
**51 → c.** El área 0 es el backbone: todas las demás áreas deben conectarse a ella.
 
**52 → c.** El ABR (*Area Border Router*) tiene interfaces en el área 0 y en otra área, y genera LSA tipo 3. El que inyecta rutas externas (a) es el ASBR.
 
**53 → c.** Las rutas de otras áreas aparecen como O IA (*inter-area*). O E2 y O E1 son externas, y D EX es de EIGRP.
 
**54 → d.** OSPFv3 usa como origen la dirección link-local (FE80::/10). Por eso el siguiente salto en la tabla IPv6 también es una link-local. FF02::5 es el destino de multidifusión, no el origen.
 
**55 → a.** En OSPFv3 no hay comando `network`: se habilita en cada interfaz con `ipv6 ospf 10 area 0`.
 
**56 → c.** El Router ID es de 32 bits con formato IPv4. Sin ninguna IPv4 no hay de dónde tomarlo, así que hay que configurar `router-id` a mano. OSPFv3 no depende de OSPFv2.
 
**57 → c.** Sin `ipv6 unicast-routing` el router no enruta IPv6 ni levanta OSPFv3. No afecta a OSPFv2.
 
**58 → d.** Son dos procesos independientes, cada uno con su tabla de vecinos, su LSDB y su tabla de enrutamiento. Un error en uno no afecta al otro; una falla física sí afecta a ambos.
 
### Sección F
 
**59 → d.** 100 000 kb/s ÷ 128 kb/s = 781,25 → se trunca a **781**. La opción a confunde las unidades.
 
**60 → a.** 100 Mb/s ÷ 1,544 Mb/s = 64,77 → se trunca a **64**. La opción b redondea en lugar de truncar, y 6 476 sería con referencia de 10 Gb/s.
 
**61 → b.** 10 000 Mb/s ÷ 1 000 Mb/s = **10**. Con esa referencia, 10G = 1, Gigabit = 10 y FastEthernet = 100: ahora sí se distinguen.
 
**62 → c.** El directo cuesta 1 (enlace R1–R3) + 1 (LAN2) = **2**, que es menor que 3 por LIB-R2. No hay balanceo porque los costos no son iguales (2 frente a 3).
 
**63 → a.** A→B→C→F→E = 10 + 10 + 20 + 1 = **41**, con siguiente salto B. Es menor que A→B→E (60) y que el directo A–E (64).
 
**64 → c.** El enlace directo cuesta 64, pero el camino A→B→C→F→E cuesta 41. OSPF elige el menor costo, no el menor número de saltos (por eso d es falsa).
 
**65 → d.** Sin B–C, el mejor camino es A→B→E→F→C→D = 10 + 50 + 1 + 20 + 1 = **82**, siguiente salto B. El camino por el enlace directo (A→E→F→C→D) cuesta 64 + 1 + 20 + 1 = 86, así que pierde.
 
**66 → b.** A→B→C→D = 10 + 20 + 10 = **40**, con siguiente salto B. A→B→D cuesta 70 y A→C→D cuesta 60: el camino con más saltos es el más barato.
 
---
 
# Parte 3B. Soluciones de respuesta corta
 
**RC1.** Una **LSA** (*Link-State Advertisement*) es el anuncio que describe los enlaces de un router (sus vecinos y costos), como una «tarjeta de presentación». La **LSDB** es la base de datos con todas las LSA del área: el mapa completo, idéntico en todos los routers del área.
 
**RC2.** Porque cada router se coloca como **raíz** al ejecutar SPF y calcula los caminos **desde su propia posición**. El mapa es el mismo, pero el punto de partida es distinto.
 
**RC3 → 195.** 100 000 kb/s ÷ 512 kb/s = 195,31 → se trunca a **195**.
 
**RC4.** La referencia es 1 000 Mb/s:
- FastEthernet: 1 000 ÷ 100 = **10**
- Gigabit: 1 000 ÷ 1 000 = **1**
Así ya se distinguen, aunque una 10 Gigabit también daría 1 (el mínimo).
 
**RC5.**
- Sin DR: n(n−1)/2 = 8 × 7 / 2 = **28**
- Con DR y BDR: 2n − 3 = 2 × 8 − 3 = **13** (cada uno de los 6 DROTHER con el DR y el BDR = 12, más la adyacencia DR–BDR = 13)
**RC6.** /28 = 255.255.255.240 → wildcard **0.0.0.15**.
Comando: `network 10.5.5.32 0.0.0.15 area 0`
 
**RC7 → 192.168.10.1.** Sin `router-id` se usa la **mayor IP de una loopback**, aunque haya una interfaz física con IP mayor (200.1.1.1). Entre las loopbacks gana 192.168.10.1, porque 192 > 10.
 
**RC8.**
- **R2** tiene prioridad 0: **nunca** será DR ni BDR.
- R3 y R4 empatan con prioridad 50, la mayor; se desempata por Router ID: **R4 (4.4.4.4) es DR** y **R3 (3.3.3.3) es BDR**.
- R1 queda como DROTHER.
**RC9.** Por la regla Dead = 4 × Hello, el Dead debería ser **60 s**. En el **vecino hay que configurar exactamente los mismos valores** (Hello 15 y Dead 60), porque en OSPF los temporizadores deben coincidir o no se forma la adyacencia.
 
**RC10.** **Down → Init → 2-Way → ExStart → Exchange → Loading → Full.** El DR/BDR se elige en **2-Way**.
 
**RC11.**
 
| Paso | Confirmado | B | C | D | E |
|---|---|---|---|---|---|
| 0 | A (0) | ∞ | ∞ | ∞ | ∞ |
| 1 | — | 5/A | 2/A | ∞ | ∞ |
| 2 | C (2) | **3/C** | ✓ | 10/C | ∞ |
| 3 | B (3) | ✓ | | **7/B** | ∞ |
| 4 | D (7) | | | ✓ | 10/D |
| 5 | E (10) | | | | ✓ |
 
Resultado: **B = 3, C = 2, D = 7, E = 10**, con **siguiente salto C para todos**. Detalle: el enlace directo A–B (5) pierde contra A→C→B (2 + 1 = 3).
 
**RC12 → 66.** T1: 100 ÷ 1,544 = 64,77 → **64**; Gigabit: **1**; FastEthernet: **1**. Total = 64 + 1 + 1 = **66**.
 
**RC13.** **No es una falla.** En una red multiacceso, los DROTHER solo forman adyacencia completa (FULL) con el DR y el BDR. Entre ellos se quedan en 2-WAY, que es justamente lo que reduce el número de adyacencias.
 
**RC14.** `default-information originate`, dentro de `router ospf`. Requisito: **LIB-R1 debe tener ya una ruta por omisión** en su tabla (por ejemplo, `ip route 0.0.0.0 0.0.0.0 203.0.113.33`), salvo que se use la variante `always`. En LIB-R3 aparece como **`O*E2 0.0.0.0/0 [110/1]`**: externa tipo 2, inyectada por R1 como ASBR mediante una LSA tipo 5.
 
**RC15.**
```
ipv6 unicast-routing
ipv6 router ospf 10
 router-id 2.2.2.2
interface GigabitEthernet0/0
 ipv6 ospf 10 area 0
```
Sin `ipv6 unicast-routing` el router no enruta IPv6 ni levanta OSPFv3. En OSPFv3 no hay comando `network`: se habilita en cada interfaz.
 