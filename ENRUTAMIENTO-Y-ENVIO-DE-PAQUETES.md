# Introducción, Enrutamiento y Envío de Paquetes — Resumen

*IF6000 · Redes en los Negocios · Semana 1 — Basado en Cisco CCNA v7 (ITN / ENSA)*

## 1. Introducción: el enrutamiento como base de los negocios digitales

- Las organizaciones dependen de **redes interconectadas** (LAN, WAN e Internet) para explotar su materia prima: **la información**.
- Los **routers** son los dispositivos que hacen posible la interconexión entre redes distintas, dando forma a la llamada **"Red de Redes"**.
- Comprender el enrutamiento permite dimensionar **continuidad, escalabilidad y seguridad** para la infraestructura tecnológica de una empresa.
- Una empresa interconectada típica combina: sucursal, oficina, centro de datos e Internet.

---

## 2. ¿Qué es un router y qué función cumple?

- Es un **dispositivo de Capa 3 (red)** del modelo OSI.
- **Interconecta redes distintas**: LAN–LAN, LAN–WAN, LAN–Internet.
- **Toma decisiones de envío** con base en la **dirección IP de destino**.
- **Combina dos funciones esenciales**:
  - **Enrutamiento (routing)**: determinar la mejor ruta.
  - **Conmutación de paquetes (switching)**: reenviar el paquete por la interfaz correcta.
- Actúa como el **gateway** que conecta a la organización con el resto de la "Red de Redes" (Internet).

---

## 3. Componentes internos de un router

| Componente | Función |
|---|---|
| **CPU** | Ejecuta las instrucciones del sistema operativo IOS y procesa el enrutamiento |
| **RAM** | Almacena la running-config, las tablas de enrutamiento y los búferes. Es **volátil** |
| **ROM** | Contiene el bootstrap y una versión mínima del IOS para recuperación |
| **NVRAM** | Guarda la startup-config; **conserva su contenido al reiniciar** el equipo |
| **Memoria Flash** | Almacena la imagen del sistema operativo IOS (uno o varios archivos) |

---

## 4. Proceso de arranque de un router (bootup)

1. **POST** (Power-On Self Test): el router verifica su hardware (CPU, memorias, interfaces).
2. **Bootstrap**: el código en ROM localiza el sistema operativo que se cargará.
3. **Carga del IOS**: el sistema operativo se carga generalmente desde la memoria **Flash**.
4. **Carga de configuración**: se busca la **startup-config** en NVRAM y se aplica como **running-config**.

> Si **no existe** una startup-config en la NVRAM, el router ingresa al **diálogo de configuración inicial (Setup Mode)**.

---

## 5. Modos de operación — Jerarquía de modos Cisco IOS

| Modo | Prompt |
|---|---|
| **Modo usuario** | `Router>` |
| **Modo privilegiado** | `Router#` |
| **Configuración global** | `Router(config)#` |
| **Sub-modos** (interfaz, línea, etc.) | `Router(config-if)#` |

**Secuencia de navegación:** `enable` → `configure terminal` → `interface` / `line` → `exit` / `end`

### Comandos de configuración inicial

| Comando | Función |
|---|---|
| `hostname R1` | Asigna el nombre del dispositivo |
| `enable secret <clave>` | Contraseña cifrada de modo privilegiado |
| `line console 0` / `password` / `login` | Protege el acceso por consola |
| `line vty 0 4` / `password` / `login` | Protege el acceso remoto (Telnet/SSH) |
| `banner motd # mensaje #` | Muestra un aviso legal al conectarse |
| `service password-encryption` | Cifra las contraseñas en texto plano |
| `copy running-config startup-config` | Guarda la configuración en NVRAM |

---

## 6. Configuración de interfaces y verificación

### Configurar una interfaz (ejemplo)
```
interface g0/0/0
description Enlace a LAN de Ventas
ip address 192.168.10.1 255.255.255.0
no shutdown
```

### Verificar el estado
- `show ip interface brief`
- `show running-config`
- **Estado esperado** de la interfaz: `Status = up`, `Protocol = up`.

### Ejemplo de direccionamiento

| Dispositivo | Interfaz | Dirección IP |
|---|---|---|
| PC-A | NIC | 192.168.10.10 /24 |
| R1 | G0/0/0 | 192.168.10.1 /24 |
| R1 | G0/0/1 | 10.0.0.1 /30 |
| R2 | G0/0/0 | 10.0.0.2 /30 |

---

## 7. Contenido y función de la tabla de enrutamiento

Cada entrada de la tabla de enrutamiento (`show ip route`) describe:

- **Código de origen de la ruta** (C, L, S, O, D…)
- **Red de destino y máscara / prefijo**
- **Distancia administrativa y métrica**
- **Dirección del siguiente salto (next-hop)**
- **Interfaz de salida asociada**

### Códigos de origen de ruta

| Código | Significado |
|---|---|
| **C** | Conectada (directly connected) |
| **L** | Local |
| **S** | Estática |
| **O** | OSPF |
| **D** | EIGRP |
| **S\*** | Ruta por omisión (ej. `0.0.0.0/0`) |

**Ejemplos de salida `show ip route`:**
```
C   192.168.10.0/24 is directly connected, G0/0/0
L   192.168.10.1/32 is directly connected, G0/0/0
S   172.16.0.0/16 [1/0] via 10.0.0.2
O   10.1.1.0/24 [110/2] via 10.0.0.6
D   192.168.20.0/24 [90/156160] via 10.0.0.10
S*  0.0.0.0/0 [1/0] via 10.0.0.2  (ruta por omisión)
```

---

## 8. ¿Cómo se puebla la tabla de enrutamiento? (Origen de las rutas)

| Fuente | Descripción | Código |
|---|---|---|
| **Redes conectadas directamente** | Se agregan de forma automática al activar una interfaz con IP | C y L |
| **Rutas estáticas** | El administrador las define manualmente con el comando `ip route` | S |
| **Rutas dinámicas** | Se aprenden mediante protocolos de enrutamiento como RIP, EIGRP u OSPF | O, D, etc. |

---

## 9. Determinación de ruta: la coincidencia más específica (longest match)

- El router **compara la IP de destino** del paquete contra **cada entrada** de la tabla de enrutamiento.
- Selecciona la ruta con la **coincidencia más larga (longest match)**, es decir, la **más específica**.
- Si **no existe coincidencia** y tampoco una **ruta por omisión**, el paquete se **descarta**.

**Ejemplo:** paquete con destino `192.168.10.35`, con estas entradas candidatas:
- `0.0.0.0/0` → ruta por omisión
- `192.168.0.0/16` → coincide, prefijo /16
- `192.168.10.0/24` → coincide, prefijo /24 (**más específica**)

**Resultado:** el router reenvía el paquete usando la ruta `192.168.10.0/24`, por ser la coincidencia más específica.

---

## 10. Conmutación de paquetes: el proceso de envío

En **cada salto**, el router repite el mismo ciclo hasta entregar el paquete al destino:

1. **Desencapsula**: retira el encabezado de Capa 2 de la trama recibida.
2. **Consulta la tabla**: busca la coincidencia más específica para la IP destino.
3. **Reencapsula**: genera un nuevo encabezado de Capa 2 para el siguiente salto.
4. **Reenvía**: envía el paquete por la interfaz de salida determinada.

### Puntos clave
- En el trayecto de extremo a extremo (PC-1 → R1 → R2 → R3 → PC-2), cada salto genera una **trama distinta** (Trama 1, 2, 3, 4) con **encabezados de Capa 2 diferentes**.
- La **dirección IP de origen y destino NO cambia** durante el trayecto.
- El **encabezado de Capa 2 se reescribe en cada salto**.

---

## Mapa Conceptual

```
INTRODUCCIÓN, ENRUTAMIENTO Y ENVÍO DE PAQUETES
│
├── El router: dispositivo de Capa 3
│   ├── Interconecta LAN-LAN, LAN-WAN, LAN-Internet
│   ├── Routing + Switching
│   └── Gateway hacia Internet
│
├── COMPONENTES INTERNOS
│   CPU | RAM (volátil) | ROM | NVRAM (persiste) | Flash (IOS)
│
├── ARRANQUE (bootup)
│   POST → Bootstrap → Carga IOS (Flash) → Carga config (NVRAM)
│
├── MODOS DE OPERACIÓN (IOS)
│   Usuario > → Privilegiado # → Config global (config)# → Sub-modos (config-if)#
│
├── CONFIGURACIÓN DE INTERFACES
│   interface → ip address → no shutdown → verificar (show ip interface brief)
│
├── TABLA DE ENRUTAMIENTO
│   ├── Contenido: código, red destino, distancia/métrica, next-hop, interfaz
│   ├── Códigos: C, L, S, O, D, S*
│   └── Origen: conectadas (C/L) | estáticas (S) | dinámicas (O, D...)
│
└── ENVÍO DE PAQUETES
    ├── Determinación de ruta: coincidencia más específica (longest match)
    └── Conmutación: desencapsula → consulta tabla → reencapsula → reenvía
        (IP origen/destino no cambia; Capa 2 se reescribe en cada salto)
```

---

# Quiz de Autoevaluación — 30 Preguntas de Opción Múltiple

*Instrucciones: selecciona la alternativa correcta (a, b, c o d) para cada pregunta.*

**1.** Según el material, ¿de qué dependen las organizaciones para explotar su materia prima, la información?
- a) De un solo servidor central
- b) De redes interconectadas: LAN, WAN e Internet
- c) Únicamente de aplicaciones móviles
- d) De sistemas operativos de escritorio

**2.** ¿Qué dispositivos hacen posible la interconexión entre redes distintas, dando forma a la "Red de Redes"?
- a) Los switches
- b) Los routers
- c) Los firewalls
- d) Los servidores DNS

**3.** Comprender el enrutamiento permite dimensionar, según el material:
- a) Solo el costo de los equipos
- b) Continuidad, escalabilidad y seguridad de la infraestructura tecnológica
- c) Únicamente la velocidad de internet
- d) Solo la cantidad de usuarios conectados

**4.** Un router es un dispositivo que opera en:
- a) Capa 1 (física)
- b) Capa 2 (enlace de datos)
- c) Capa 3 (red)
- d) Capa 7 (aplicación)

**5.** ¿Con base en qué toma el router sus decisiones de envío?
- a) La dirección MAC de origen
- b) La dirección IP de destino
- c) El nombre de dominio
- d) El puerto TCP de origen

**6.** Un router combina dos funciones esenciales, que son:
- a) Enrutamiento (routing) y conmutación de paquetes (switching)
- b) Cifrado y compresión
- c) DNS y DHCP
- d) VLAN y NAT

**7.** El router actúa como gateway porque:
- a) Almacena archivos de los usuarios
- b) Conecta a la organización con el resto de la "Red de Redes"
- c) Genera direcciones IP aleatorias
- d) Bloquea todo el tráfico externo

**8.** ¿Qué componente del router ejecuta las instrucciones del sistema operativo IOS y procesa el enrutamiento?
- a) RAM
- b) ROM
- c) CPU
- d) NVRAM

**9.** ¿Qué componente almacena la running-config, las tablas de enrutamiento y los búferes, y es volátil?
- a) RAM
- b) ROM
- c) NVRAM
- d) Memoria Flash

**10.** ¿Qué componente contiene el bootstrap y una versión mínima del IOS para recuperación?
- a) RAM
- b) ROM
- c) NVRAM
- d) Memoria Flash

**11.** ¿Qué componente conserva su contenido al reiniciar el equipo y guarda la startup-config?
- a) RAM
- b) ROM
- c) NVRAM
- d) CPU

**12.** ¿Qué componente almacena la imagen del sistema operativo IOS?
- a) RAM
- b) ROM
- c) NVRAM
- d) Memoria Flash

**13.** ¿Cuál es el primer paso del proceso de arranque (bootup) de un router?
- a) Bootstrap
- b) Carga del IOS
- c) POST (Power-On Self Test)
- d) Carga de configuración

**14.** En el proceso de arranque, ¿qué hace el paso "Bootstrap"?
- a) Verifica el hardware del router
- b) El código en ROM localiza el sistema operativo que se cargará
- c) Aplica la running-config
- d) Carga la startup-config

**15.** ¿Desde qué memoria se carga generalmente el sistema operativo IOS?
- a) NVRAM
- b) ROM
- c) Memoria Flash
- d) RAM

**16.** En el último paso del arranque, ¿qué se busca en la NVRAM y se aplica como running-config?
- a) La imagen del IOS
- b) La startup-config
- c) El bootstrap
- d) Los búferes

**17.** Si no existe una startup-config en la NVRAM, el router:
- a) Se apaga automáticamente
- b) Ingresa al diálogo de configuración inicial (Setup Mode)
- c) Genera un error irreversible
- d) Carga una configuración aleatoria

**18.** ¿Cuál es el prompt del modo usuario en Cisco IOS?
- a) Router#
- b) Router(config)#
- c) Router>
- d) Router(config-if)#

**19.** ¿Cuál es el prompt del modo privilegiado en Cisco IOS?
- a) Router>
- b) Router#
- c) Router(config)#
- d) Router(config-if)#

**20.** ¿Qué comando asigna el nombre del dispositivo?
- a) enable secret
- b) hostname R1
- c) banner motd
- d) service password-encryption

**21.** ¿Qué comando establece una contraseña cifrada de modo privilegiado?
- a) hostname
- b) enable secret <clave>
- c) line console 0
- d) copy running-config startup-config

**22.** ¿Qué comando cifra las contraseñas que están en texto plano?
- a) banner motd
- b) service password-encryption
- c) hostname
- d) line vty 0 4

**23.** ¿Qué comando guarda la configuración actual en la NVRAM?
- a) copy running-config startup-config
- b) show running-config
- c) show ip route
- d) no shutdown

**24.** Al configurar una interfaz, ¿qué comando es necesario para activarla?
- a) shutdown
- b) no shutdown
- c) description
- d) hostname

**25.** ¿Qué comando permite verificar rápidamente el estado de todas las interfaces de un router?
- a) show running-config
- b) show ip route
- c) show ip interface brief
- d) copy running-config startup-config

**26.** El estado esperado de una interfaz correctamente configurada y funcionando es:
- a) Status = down, Protocol = down
- b) Status = up, Protocol = up
- c) Status = administratively down
- d) Status = up, Protocol = down

**27.** En la tabla de enrutamiento, el código "C" significa:
- a) Ruta estática
- b) Red conectada directamente
- c) Ruta OSPF
- d) Ruta EIGRP

**28.** En la tabla de enrutamiento, el código "S" significa:
- a) Red conectada
- b) Ruta local
- c) Ruta estática
- d) Ruta OSPF

**29.** ¿Qué código representa las rutas aprendidas mediante EIGRP?
- a) C
- b) L
- c) O
- d) D

**30.** Cuando el router debe elegir entre varias rutas que coinciden con la IP de destino, selecciona:
- a) La primera ruta de la tabla
- b) La ruta con la coincidencia más específica (longest match)
- c) La ruta con menor distancia administrativa siempre, sin importar el prefijo
- d) Una ruta aleatoria

---

## Clave de Respuestas

| # | Resp. | # | Resp. | # | Resp. |
|---|---|---|---|---|---|
| 1 | b | 11 | c | 21 | b |
| 2 | b | 12 | d | 22 | b |
| 3 | b | 13 | c | 23 | a |
| 4 | c | 14 | b | 24 | b |
| 5 | b | 15 | c | 25 | c |
| 6 | a | 16 | b | 26 | b |
| 7 | b | 17 | b | 27 | b |
| 8 | c | 18 | c | 28 | c |
| 9 | a | 19 | b | 29 | d |
| 10 | b | 20 | b | 30 | b |
