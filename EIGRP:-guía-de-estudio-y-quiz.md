<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EIGRP: guía de estudio y quiz</h1>
<p><strong>IF6000 Redes en los negocios · Semana 10 · Universidad de Costa Rica, Sede de Guanacaste</strong>
Basado en la presentación «EIGRP: el vector distancia que piensa por adelantado» y en las consultas de repaso sobre RIPv2 y EIGRP.</p>
<hr>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#parte-1-resumen-de-la-materia">Parte 1. Resumen de la materia</a>
<ul>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#1-conceptos-base">1. Conceptos base</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#2-por-qu%C3%A9-hace-falta-eigrp-las-limitaciones-de-ripv2">2. Por qué hace falta EIGRP: las limitaciones de RIPv2</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#3-qu%C3%A9-es-eigrp">3. Qué es EIGRP</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#4-las-tres-tablas">4. Las tres tablas</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#5-rtp-paquetes-y-temporizadores">5. RTP, paquetes y temporizadores</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#6-la-m%C3%A9trica-compuesta">6. La métrica compuesta</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#7-dual-sucesor-y-sucesor-factible">7. DUAL: sucesor y sucesor factible</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#8-configuraci%C3%B3n-en-cisco-ios">8. Configuración en Cisco IOS</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#9-verificaci%C3%B3n">9. Verificación</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#10-el-router-de-borde-eigrprip">10. El router de borde EIGRP–RIP</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#11-taller-resuelto">11. Taller resuelto</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#12-reflexi%C3%B3n-un-plan-b-calculado-de-antemano">12. Reflexión: un plan B calculado de antemano</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#13-s%C3%ADntesis-y-datos-para-memorizar">13. Síntesis y datos para memorizar</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#parte-2-quiz">Parte 2. Quiz (64 preguntas)</a></li>
<li><a href="https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#parte-3-hoja-de-respuestas-y-explicaciones">Parte 3. Hoja de respuestas y explicaciones</a></li>
</ul>
<hr>
<h1>Parte 1. Resumen de la materia</h1>
<h2>1. Conceptos base</h2>
<h3>1.1 ¿Qué hace un protocolo de enrutamiento?</h3>
<p>Un router tiene que saber <strong>por dónde enviar cada paquete</strong> para que llegue a la red de destino. Esa información está en la <strong>tabla de enrutamiento</strong> (<code>show ip route</code>). Las rutas pueden llegar a la tabla de tres formas:</p>
<ul>
<li><strong>Conectadas</strong>: redes de las interfaces del propio router (marca <code>C</code>).</li>
<li><strong>Estáticas</strong>: escritas a mano por el administrador (<code>ip route ...</code>, marca <code>S</code>).</li>
<li><strong>Dinámicas</strong>: aprendidas automáticamente de otros routers mediante un <strong>protocolo de enrutamiento</strong> (RIP = <code>R</code>, EIGRP = <code>D</code>, OSPF = <code>O</code>).</li>
</ul>
<p>Un <strong>IGP</strong> (<em>Interior Gateway Protocol</em>) es un protocolo de enrutamiento que se usa <strong>dentro</strong> de una organización o sistema autónomo. RIP, EIGRP y OSPF son IGP.</p>
<h3>1.2 Vector distancia frente a estado de enlace</h3>

  | Vector distancia | Estado de enlace
-- | -- | --
Qué sabe el router | Solo lo que le cuentan sus vecinos: distancia (métrica) y dirección (siguiente salto) | Un mapa completo de la topología
Analogía | Preguntar a un vecino «¿qué tan lejos está San José?» y confiar en la respuesta («enrutamiento por rumor») | Tener el mapa de carreteras y calcular uno mismo la ruta
Algoritmo | Bellman-Ford (RIP) o DUAL (EIGRP) | SPF de Dijkstra
Ejemplos | RIP, IGRP, EIGRP | OSPF, IS-IS


<h2>Explicaciones</h2>
<h3>Sección A</h3>
<p><strong>1 → c.</strong> RIP solo cuenta saltos; ambos caminos valen 1, así que para RIP son iguales. Instala las dos rutas y hace balanceo de costo igual. RIP no considera el ancho de banda (a) ni el orden de configuración (b).</p>
<p><strong>2 → a.</strong> Se manda tráfico por igual al enlace de 1 Gbps y al serial lento, y el serial se satura. Las opciones b y c no aplican: 16 sería inalcanzable y el estado activo es de EIGRP, no de RIP.</p>
<p><strong>3 → d.</strong> <code>offset-list</code> suma saltos artificiales a las rutas que entran por una interfaz (por ejemplo, <code>offset-list 0 in 2 Serial0/0/0</code>), y la serial queda como respaldo. <code>bandwidth</code> no afecta la métrica de RIP, <code>variance</code> es de EIGRP y <code>maximum-paths</code> solo cambia cuántas rutas iguales se aceptan.</p>
<p><strong>4 → b.</strong> En RIP el máximo válido es 15; 16 equivale a infinito (inalcanzable).</p>
<p><strong>5 → a.</strong> RIPv2 envía la tabla completa cada 30 s. Enviar solo ante cambios (d) es lo que hace EIGRP.</p>
<p><strong>6 → d.</strong> EIGRP es un IGP de vector distancia avanzado, a veces llamado «híbrido». No es de estado de enlace puro ni EGP, y no usa saltos como métrica.</p>
<p><strong>7 → c.</strong> Conoce a sus vecinos, no el mapa completo: aprende lo que los vecinos le anuncian. No cuenta saltos, no envía la tabla periódicamente y no usa Dijkstra (eso es OSPF).</p>
<p><strong>8 → a.</strong> Cisco creó EIGRP a inicios de los 90 como evolución de IGRP.</p>
<p><strong>9 → b.</strong> Fue propietario hasta 2013 y en 2016 se publicó como RFC 7868, de carácter informativo (no estándar). El RFC 2453 es de RIPv2.</p>
<p><strong>10 → d.</strong> EIGRP va directamente sobre IP como protocolo 88 y usa su propio RTP. UDP 520 es RIP y TCP 179 es BGP.</p>
<p><strong>11 → c.</strong> 224.0.0.10 es EIGRP; 224.0.0.9 es RIPv2 y 224.0.0.5 es OSPF.</p>
<p><strong>12 → a.</strong> Entre protocolos distintos decide la distancia administrativa, y gana la menor: EIGRP interno (90) le gana a OSPF (110). La métrica solo compara rutas del mismo protocolo, por eso c es incorrecta.</p>
<h3>Sección B</h3>
<p><strong>13 → d.</strong> El sucesor factible vive en la tabla de topología. No pasa a la de enrutamiento mientras el sucesor esté activo (salvo con <code>variance</code>). Distractor típico: la tabla de enrutamiento.</p>
<p><strong>14 → b.</strong> La tabla de enrutamiento solo tiene el sucesor (la mejor ruta). Todas las rutas (a) o el sucesor más el FS (c) están en la topología.</p>
<p><strong>15 → c.</strong> Vecinos → alimentan la topología → DUAL elige → la mejor pasa a la tabla de enrutamiento.</p>
<p><strong>16 → a.</strong> Hello y ACK no son confiables. Update, Query y Reply sí lo son: el emisor espera un ACK.</p>
<p><strong>17 → d.</strong> Sin FS, la ruta pasa a activo y el router envía Query a sus vecinos, que responden con Reply.</p>
<p><strong>18 → c.</strong> RTP es confiable: el emisor espera ACK. Con esa certeza basta con enviar los cambios. EIGRP no usa TCP y no reenvía la tabla completa periódicamente.</p>
<p><strong>19 → b.</strong> En LAN y enlaces rápidos: Hello 5 s, Hold 15 s. 60/180 corresponde a enlaces lentos multipunto (≤ T1). 10/40 son los valores de OSPF en LAN.</p>
<p><strong>20 → a.</strong> Deben coincidir el número de AS y los valores K. Los temporizadores pueden ser distintos en cada extremo y los router-id deben ser diferentes, no iguales.</p>
<p><strong>21 → d.</strong> Hold es una cuenta regresiva (empieza en 15 en LAN) que se reinicia con cada Hello. Si llega a 0, el vecino se da por caído. El tiempo de adyacencia está en la columna Uptime.</p>
<p><strong>22 → c.</strong> El número de AS debe coincidir. Con AS distintos los routers nunca forman vecindad.</p>
<h3>Sección C</h3>
<p><strong>23 → a.</strong> Por omisión K1 = K3 = 1 (ancho de banda y retardo) y K2 = K4 = K5 = 0 (carga y confiabilidad no cuentan). Se ve en <code>show ip protocols</code>.</p>
<p><strong>24 → b.</strong> Se usa el ancho de banda mínimo del camino, el del cuello de botella. Usar el de la primera interfaz es uno de los errores comunes.</p>
<p><strong>25 → d.</strong> Los retardos son acumulativos: se suman los de todas las interfaces de salida del camino. Luego la suma se divide entre 10.</p>
<p><strong>26 → b.</strong> El retardo de EIGRP es un valor estático según el tipo de interfaz (campo <code>DLY</code> en <code>show interfaces</code>). EIGRP no mide la latencia real ni la congestión.</p>
<p><strong>27 → c.</strong> <code>bandwidth</code> solo informa a la métrica (y a otras funciones como QoS); no cambia la velocidad real. La velocidad real de la serial la fija el <code>clock rate</code>.</p>
<p><strong>28 → a.</strong> Serial: 20 000 µs. 1 544 es su ancho de banda en kbps, 100 es el retardo de FastEthernet y 5 000 el de una Loopback.</p>
<p><strong>29 → d.</strong> EIGRP heredó la escala de 24 bits de IGRP y la amplió a 32 bits multiplicando por 256.</p>
<p><strong>30 → c.</strong> El comando <code>delay</code> se configura en decenas de microsegundos: 2 000 × 10 = 20 000 µs.</p>
<h3>Sección D</h3>
<p><strong>31 → b.</strong> Un vecino es FS solo si su RD es menor que la FD actual. El total del vecino no interviene en la condición.</p>
<p><strong>32 → a.</strong> La RD (o AD, distancia anunciada) es lo que el vecino dice que le cuesta llegar al destino. La métrica total desde mi router (b) es la FD si se trata de la mejor ruta.</p>
<p><strong>33 → c.</strong> X: RD 4 800 &lt; 5 000, cumple. Y: RD 5 200 ≥ 5 000, no cumple, aunque su total (6 000) sea mejor que el de X (9 000). Es el error más frecuente: elegir por el total en vez de por la RD.</p>
<p><strong>34 → d.</strong> Con FS disponible, el router lo instala al instante sin consultar a nadie y la ruta sigue en estado P. El estado activo (a) solo ocurre cuando no hay FS.</p>
<p><strong>35 → a.</strong> P = <em>Passive</em>: ruta estable, sin consultas pendientes. Una ruta en consulta se marca A (<em>Active</em>).</p>
<p><strong>36 → b.</strong> SIA (<em>Stuck In Active</em>, atascado en activo) ocurre cuando un vecino no responde una Query a tiempo.</p>
<p><strong>37 → d.</strong> Diseñar redundancia (para que existan FS) y sumarizar acota hasta dónde viajan las consultas. Los temporizadores, las interfaces pasivas o los valores K no cumplen esa función.</p>
<p><strong>38 → c.</strong> El formato es (FD por ese vecino / RD del vecino). En el ejemplo: 130 816 es el total por ese camino y 128 256 es lo que reporta R2.</p>
<p><strong>39 → a.</strong> Si la RD del vecino es menor que mi FD, el vecino ya está más cerca del destino que yo. Por eso no puede estar usándome para llegar, y no me devolverá el paquete.</p>
<p><strong>40 → b.</strong> <code>variance</code> solo agrega rutas que sean sucesores factibles y cuyo total sea menor que variance × FD (2 × 2 500 = 5 000). C cumple ambas condiciones (es FS y 3 000 &lt; 5 000). D tiene menor total, pero no es FS, así que queda excluido.</p>
<h3>Sección E</h3>
<p><strong>41 → c.</strong> /26 = 255.255.255.192 → 255 − 192 = 63 → wildcard 0.0.0.63. 0.0.0.31 es de /27, 0.0.0.127 de /25, y d es la máscara, no la wildcard.</p>
<p><strong>42 → d.</strong> Con wildcard 0.0.0.0 deben coincidir los 32 bits, así que se activa exactamente la interfaz con esa IP. Es un truco válido para ser preciso.</p>
<p><strong>43 → b.</strong> <code>passive-interface</code> no envía Hello por esa interfaz (no hay routers en la LAN), pero la red sigue anunciándose a los vecinos. No bloquea el tráfico de los usuarios.</p>
<p><strong>44 → a.</strong> En RIP, <code>network</code> es con clase: <code>network 192.168.30.0</code> activa todas las interfaces de esa clase C. En EIGRP, la wildcard permite elegir interfaz por interfaz.</p>
<p><strong>45 → c.</strong> R1 tiene una ruta estática por omisión hacia el ISP (<code>ip route 0.0.0.0 0.0.0.0 203.0.113.17</code>). <code>redistribute static</code> la propaga al resto del dominio EIGRP.</p>
<p><strong>46 → d.</strong> <code>show ip protocols</code> muestra el AS, los valores K, las redes y la redistribución. <code>neighbors</code> muestra adyacencias y <code>show ip route</code> las rutas instaladas.</p>
<p><strong>47 → a.</strong> Siempre de abajo hacia arriba: vecinos → topología → tabla → protocolo. Sin vecinos nada más funciona, así que se revisan primero.</p>
<p><strong>48 → b.</strong> «via» indica el siguiente salto: la IP del vecino (el sucesor) en el enlace compartido. La interfaz de salida propia aparece al final como <code>GigabitEthernet0/2</code>, no como IP.</p>
<p><strong>49 → c.</strong> El formato es <code>[DA/métrica]</code>: 90 es la DA y 130 816 es la métrica (FD). 00:05:12 es el tiempo desde que se aprendió la ruta.</p>
<p><strong>50 → d.</strong> En 10.0.0.4/30, .4 es la red, .7 el broadcast y las IP utilizables son .5 y .6. Si su interfaz es .5, el vecino es .6, que es lo que aparece después de «via».</p>
<h3>Sección F</h3>
<p><strong>51 → b.</strong> 170 es la DA de EIGRP externa: la ruta entró por redistribución (<code>D EX</code>). La métrica es el segundo número (281 856). Un resumen tendría DA 5.</p>
<p><strong>52 → a.</strong> Sin semilla, EIGRP asume métrica infinita para rutas de otro protocolo y no las anuncia (RIP, en el sentido contrario, asume 16 saltos). La redistribución «parece» configurada, pero no pasa nada, y no aparece ningún error. Excepción: las conectadas y estáticas sí se redistribuyen sin semilla.</p>
<p><strong>53 → d.</strong> El orden es: ancho de banda (kbps), retardo (decenas de µs), confiabilidad (255 = 100 %), carga (1 = mínima) y MTU (bytes). 100 decenas de µs = 1 000 µs.</p>
<p><strong>54 → c.</strong> <code>network 192.168.30.0</code> en RIP es con clase y activó RIP en todas las interfaces de esa clase C, incluso las del lado EIGRP. <code>passive-interface</code> silencia a RIP hacia ese lado, donde nadie lo escucha.</p>
<p><strong>55 → b.</strong> R2 tiene una ruta por omisión aprendida de R1 (vía EIGRP) y con <code>default-information originate</code> la anuncia a R3 por RIP. En R3 aparece como <code>R* 0.0.0.0/0</code>.</p>
<p><strong>56 → a.</strong> Con varios puntos de redistribución, una ruta puede salir de RIP, entrar a EIGRP y regresar a RIP, lo que provoca bucles y caminos subóptimos. Se resuelve con filtros y etiquetas (tema de CCNP).</p>
<h3>Sección G</h3>
<p><strong>57 → c (28 416).</strong></p>
<ul>
<li>BW mínimo = min(1 000 000; 100 000) = 100 000 → 10 000 000 / 100 000 = <strong>100</strong></li>
<li>Retardos = 10 (G0/0 de R1) + 100 (FastEthernet de R2) = 110 → 110 / 10 = <strong>11</strong></li>
<li>Métrica = 256 × (100 + 11) = <strong>28 416</strong></li>
</ul>
<p>Distractores: a) usa solo valores de Gigabit (256 × (10 + 2)); b) toma 100 000 como BW pero suma 200 µs de retardo; d) no corresponde a ningún cálculo correcto.</p>
<p><strong>58 → d (2 170 112).</strong></p>
<ul>
<li>BW mínimo = 1 544 → 10 000 000 / 1 544 = 6 476,68 → se <strong>trunca</strong> a <strong>6 476</strong></li>
<li>Retardos = 20 000 + 10 = 20 010 → 20 010 / 10 = <strong>2 001</strong></li>
<li>Métrica = 256 × (6 476 + 2 001) = 256 × 8 477 = <strong>2 170 112</strong></li>
</ul>
<p>Distractores: a) redondea 6 476,68 a 6 477 en lugar de truncar; b) olvida dividir el retardo entre 10; c) omite el retardo de la Gigabit.</p>
<p><strong>59 → a (128 256).</strong> R2 mide desde sí mismo hasta su Loopback:</p>
<ul>
<li>10 000 000 / 8 000 000 = 1,25 → <strong>1</strong></li>
<li>5 000 / 10 = <strong>500</strong></li>
<li>RD = 256 × (1 + 500) = <strong>128 256</strong></li>
</ul>
<p>Distractores: b) es la FD de R1 por la Gigabit, no la RD; c) omite el término del ancho de banda; d) no trunca el 1,25.</p>
<p><strong>60 → b.</strong> Totales: B = 400 + 1 000 = <strong>1 400</strong>; C = 200 + 1 300 = 1 500; D = 900 + 900 = 1 800.</p>
<ul>
<li><strong>Sucesor: B</strong>, FD = 1 400.</li>
<li>C: RD 1 300 &lt; 1 400 → <strong>FS</strong>.</li>
<li>D: RD 900 &lt; 1 400 → <strong>FS</strong>.</li>
</ul>
<p>Ambos son FS aunque D tenga el peor total. Lo que cuenta es la RD frente a la FD.</p>
<p><strong>61 → c.</strong> D ya era sucesor factible, así que A lo instala de inmediato sin pasar a activo. La nueva distancia es su total, 900 + 900 = <strong>1 800</strong>. La ruta no pasa a activo (a) porque había FS, y 900 (d) es la RD de D, no el total desde A.</p>
<p><strong>62 → d (281 856).</strong></p>
<ul>
<li>BW de la semilla = 10 000 kbps → 10 000 000 / 10 000 = <strong>1 000</strong></li>
<li>Retardo de la semilla = 100 × 10 = 1 000 µs, más 10 µs de la G0/2 de R1 = 1 010 → / 10 = <strong>101</strong></li>
<li>Métrica = 256 × (1 000 + 101) = <strong>281 856</strong></li>
</ul>
<p>Distractores: a) olvida sumar los 10 µs de la Gigabit; b) solo toma el término del ancho de banda; c) olvida dividir el retardo entre 10.</p>
<p><strong>63 → b.</strong> /27 = 255.255.255.224 → wildcard 255 − 224 = <strong>31</strong> → <code>network 172.16.5.64 0.0.0.31</code>. La opción a usa la máscara en vez de la wildcard, c usa la wildcard de un /26 y d parte de una dirección de red equivocada.</p>
<p><strong>64 → b (40 512 256).</strong></p>
<ul>
<li>BW mínimo = 64 → 10 000 000 / 64 = <strong>156 250</strong></li>
<li>Retardos = 20 000 + 10 = 20 010 → / 10 = <strong>2 001</strong></li>
<li>Métrica = 256 × (156 250 + 2 001) = 256 × 158 251 = <strong>40 512 256</strong></li>
</ul>
<p>Distractores: a) omite los 10 µs de la Gigabit (256 × (156 250 + 2 000)); c) es el resultado si se ignora el comando <code>bandwidth 64</code> (usa 1 544); d) no corresponde a ningún cálculo correcto. Este ejercicio muestra cuánto pesa decirle la verdad a la métrica: con 64 kbps la ruta es casi 19 veces peor que con el valor por omisión.</p>
<p><strong>65 → d.</strong> Las WAN y la Loopback están dentro del <code>network</code> de RIP en R2 (son redes conectadas), así que RIP las anuncia normalmente con 1 salto. LAN1 entra a RIP por <code>redistribute eigrp 100 metric 2</code>, así que llega con la semilla de 2.</p>
<p><strong>66 → c.</strong> La semilla debe ser peor que cualquier ruta interna, para que el router nunca prefiera un camino externo cuando existe uno interno. Por eso 281 856 es mayor que cualquier ruta Gigabit interna. La DA externa (170) no la cambia la semilla.</p></body></html><!--EndFragment-->
</body>
</html># EIGRP: guía de estudio y quiz

**IF6000 Redes en los negocios · Semana 10 · Universidad de Costa Rica, Sede de Guanacaste**
Basado en la presentación «EIGRP: el vector distancia que piensa por adelantado» y en las consultas de repaso sobre RIPv2 y EIGRP.

---

## Índice

- [[Parte 1. Resumen de la materia](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#parte-1-resumen-de-la-materia)](#parte-1-resumen-de-la-materia)
  - [[1. Conceptos base](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#1-conceptos-base)](#1-conceptos-base)
  - [[2. Por qué hace falta EIGRP: las limitaciones de RIPv2](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#2-por-qu%C3%A9-hace-falta-eigrp-las-limitaciones-de-ripv2)](#2-por-qué-hace-falta-eigrp-las-limitaciones-de-ripv2)
  - [[3. Qué es EIGRP](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#3-qu%C3%A9-es-eigrp)](#3-qué-es-eigrp)
  - [[4. Las tres tablas](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#4-las-tres-tablas)](#4-las-tres-tablas)
  - [[5. RTP, paquetes y temporizadores](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#5-rtp-paquetes-y-temporizadores)](#5-rtp-paquetes-y-temporizadores)
  - [[6. La métrica compuesta](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#6-la-m%C3%A9trica-compuesta)](#6-la-métrica-compuesta)
  - [[7. DUAL: sucesor y sucesor factible](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#7-dual-sucesor-y-sucesor-factible)](#7-dual-sucesor-y-sucesor-factible)
  - [[8. Configuración en Cisco IOS](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#8-configuraci%C3%B3n-en-cisco-ios)](#8-configuración-en-cisco-ios)
  - [[9. Verificación](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#9-verificaci%C3%B3n)](#9-verificación)
  - [[10. El router de borde EIGRP–RIP](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#10-el-router-de-borde-eigrprip)](#10-el-router-de-borde-eigrprip)
  - [[11. Taller resuelto](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#11-taller-resuelto)](#11-taller-resuelto)
  - [[12. Reflexión: un plan B calculado de antemano](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#12-reflexi%C3%B3n-un-plan-b-calculado-de-antemano)](#12-reflexión-un-plan-b-calculado-de-antemano)
  - [[13. Síntesis y datos para memorizar](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#13-s%C3%ADntesis-y-datos-para-memorizar)](#13-síntesis-y-datos-para-memorizar)
- [[Parte 2. Quiz (64 preguntas)](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#parte-2-quiz)](#parte-2-quiz)
- [[Parte 3. Hoja de respuestas y explicaciones](https://claude.ai/chat/17f622f9-9351-4d12-afa9-8bf4d64ba932#parte-3-hoja-de-respuestas-y-explicaciones)](#parte-3-hoja-de-respuestas-y-explicaciones)

---

# Parte 1. Resumen de la materia

## 1. Conceptos base

### 1.1 ¿Qué hace un protocolo de enrutamiento?

Un router tiene que saber **por dónde enviar cada paquete** para que llegue a la red de destino. Esa información está en la **tabla de enrutamiento** (`show ip route`). Las rutas pueden llegar a la tabla de tres formas:

- **Conectadas**: redes de las interfaces del propio router (marca `C`).
- **Estáticas**: escritas a mano por el administrador (`ip route ...`, marca `S`).
- **Dinámicas**: aprendidas automáticamente de otros routers mediante un **protocolo de enrutamiento** (RIP = `R`, EIGRP = `D`, OSPF = `O`).

Un **IGP** (*Interior Gateway Protocol*) es un protocolo de enrutamiento que se usa **dentro** de una organización o sistema autónomo. RIP, EIGRP y OSPF son IGP.

### 1.2 Vector distancia frente a estado de enlace

| | Vector distancia | Estado de enlace |
|---|---|---|
| Qué sabe el router | Solo lo que le cuentan sus vecinos: **distancia** (métrica) y **dirección** (siguiente salto) | Un **mapa completo** de la topología |
| Analogía | Preguntar a un vecino «¿qué tan lejos está San José?» y confiar en la respuesta («enrutamiento por rumor») | Tener el mapa de carreteras y calcular uno mismo la ruta |
| Algoritmo | Bellman-Ford (RIP) o DUAL (EIGRP) | SPF de Dijkstra |
| Ejemplos | RIP, IGRP, EIGRP | OSPF, IS-IS |

### 1.3 Distancia administrativa (DA) frente a métrica

Son dos cosas distintas y es fundamental no confundirlas:

- **Distancia administrativa (DA)**: decide **entre protocolos distintos**. Si el router conoce la misma red por RIP y por EIGRP, gana la de **menor DA**. Mide qué tan confiable es la fuente.
- **Métrica**: decide **dentro del mismo protocolo**. Si EIGRP conoce dos caminos a la misma red, gana el de **menor métrica**.

| Origen de la ruta | DA |
|---|---|
| Conectada | 0 |
| Estática | 1 |
| Ruta resumen EIGRP | 5 |
| **EIGRP interna** (`D`) | **90** |
| OSPF | 110 |
| RIP | 120 |
| **EIGRP externa** (`D EX`, redistribuida) | **170** |

En la tabla de enrutamiento, los dos números entre corchetes son `[DA/métrica]`. Por ejemplo, `[90/130816]` significa DA 90 y métrica 130 816.

## 2. Por qué hace falta EIGRP: las limitaciones de RIPv2

RIPv2 tiene tres problemas principales:

1. **Métrica pobre.** RIP solo cuenta **saltos** (cuántos routers hay hasta el destino). Un enlace serial de 128 kbps «vale» lo mismo que uno Gigabit de 1 Gbps.
2. **Convergencia lenta.** Envía su **tabla completa cada 30 s**. Sus temporizadores de inválido y de purga (180 s y 240 s) hacen que, ante una falla, pasen **minutos** de incertidumbre.
3. **Techo de 15 saltos.** Un valor de **16 significa infinito** (inalcanzable). Una red que crece se topa con ese límite.

### 2.1 Caso práctico: dos enlaces con el mismo número de saltos en RIP

Supongamos que el router A tiene **dos enlaces hacia el router B**: uno GigabitEthernet y otro serial. Para RIP, las redes detrás de B están a **1 salto por ambos caminos**. RIP **no elige uno**: instala **las dos rutas** y hace **balanceo de carga de costo igual**.

```
R    192.168.3.0/24 [120/1] via 10.0.0.2, GigabitEthernet0/0
                    [120/1] via 10.0.1.2, Serial0/0/0
```

- En Cisco, por omisión se aceptan hasta **4 rutas de igual costo** (se cambia con `maximum-paths`).
- Con CEF (lo normal), el reparto es **por destino**: cada flujo va siempre por el mismo enlace. Con balanceo **por paquete**, los paquetes se alternan.
- **Problema:** se manda la misma cantidad de tráfico al enlace de 1 Gbps que al serial lento. El serial se convierte en un **cuello de botella**.
- **Soluciones:** con `offset-list` se le suman saltos artificiales a las rutas que llegan por la serial para que quede de respaldo (`offset-list 0 in 2 Serial0/0/0`). La otra opción es usar un protocolo que sí considere el ancho de banda, como **EIGRP** u OSPF.

### 2.2 Cómo responde EIGRP a cada problema

| Problema de RIPv2 | Respuesta de EIGRP |
|---|---|
| Métrica de saltos | Métrica **compuesta** basada en **ancho de banda y retardo** |
| Tabla completa cada 30 s | Actualizaciones **parciales y acotadas**, solo cuando algo cambia |
| Convergencia lenta | **Respaldo precalculado** (sucesor factible, gracias a DUAL) |
| Máximo 15 saltos | Hasta **255 saltos** (100 por omisión) |

**El precio:** EIGRP usa **más memoria y CPU**, y fue **propietario de Cisco** hasta 2013.

## 3. Qué es EIGRP

**EIGRP** = *Enhanced Interior Gateway Routing Protocol* (protocolo de enrutamiento de gateway interior mejorado).

| Característica | Detalle |
|---|---|
| Origen | Cisco lo crea a inicios de los 90 como evolución de **IGRP**, su vector distancia anterior |
| Estatus | Propietario hasta **2013**; desde **2016** publicado como **RFC 7868** (informativo, **no** es un estándar) |
| Clasificación | IGP de **vector distancia avanzado** (a veces llamado **«híbrido»**) |
| Algoritmo | **DUAL** (*Diffusing Update Algorithm*): rutas sin bucles y respaldo inmediato |
| Transporte | **Protocolo IP 88** (no usa TCP ni UDP), con su propio **RTP** (*Reliable Transport Protocol*) |
| Dirección de multidifusión | **224.0.0.10** |
| Sin clase | Soporta **VLSM y CIDR**. En IOS 15 la sumarización automática viene desactivada, pero igual se escribe `no auto-summary` |

### 3.1 ¿Por qué «vector distancia avanzado»?

**Sigue siendo vector distancia** porque:
- Aprende las rutas **por lo que le dicen sus vecinos** (distancia y dirección).
- **No conoce la topología completa**: no construye un mapa ni ejecuta SPF.
- Usa mecanismos típicos de vector distancia, como *split horizon*.

**Es «avanzado»** porque añade características parecidas a las de estado de enlace:
- Forma **relaciones de vecindad** con paquetes Hello.
- Envía **actualizaciones parciales** solo ante cambios, y solo a quien le afectan.
- Usa **DUAL**: rutas libres de bucles y respaldo precalculado para una convergencia casi instantánea.
- Mantiene **tres tablas** (vecinos, topología, enrutamiento).
- Usa una **métrica compuesta** (ancho de banda y retardo).
- Tiene **transporte confiable** propio (RTP).
- Permite **balanceo de carga de costo desigual** (`variance`), algo que ni RIP ni OSPF hacen.

Resumen en una frase: *EIGRP conoce a sus vecinos, no el mapa completo.*

### 3.2 Comparación directa RIPv2 frente a EIGRP

| Aspecto | RIPv2 | EIGRP |
|---|---|---|
| Tipo | Vector distancia | Vector distancia avanzado |
| Métrica | Saltos (máximo 15) | Compuesta: ancho de banda + retardo |
| Actualizaciones | Tabla completa cada 30 s | Parciales y acotadas, solo ante cambios |
| Dirección / transporte | 224.0.0.9 · UDP 520 | 224.0.0.10 · protocolo IP 88 |
| Convergencia | Lenta (temporizadores) | Rápida (sucesor factible) |
| Distancia administrativa | 120 | 90 interna · 170 externa |
| Balanceo de carga | Costo igual | Costo igual y desigual (`variance`) |
| Documento | RFC 2453 (estándar) | RFC 7868 (informativo, Cisco) |

## 4. Las tres tablas

EIGRP organiza lo que sabe en tres tablas, y la información fluye en este orden:

**Vecinos → alimentan la topología → DUAL elige → la mejor pasa a la tabla de enrutamiento**

### 4.1 Tabla de vecinos — `show ip eigrp neighbors`

- Lista de **routers adyacentes** (directamente conectados) que ejecutan EIGRP con el mismo número de AS y con los que se intercambian **Hello**.
- Si no se escucha a un vecino dentro del **tiempo de espera (hold)**, se da por caído y se borran las rutas aprendidas de él.
- Sin vecinos, no se intercambian rutas: es la base de todo.

### 4.2 Tabla de topología — `show ip eigrp topology`

- Guarda **todas las rutas aprendidas de todos los vecinos**, no solo la mejor.
- Para cada ruta guarda la **FD** (distancia factible) y la **RD** (distancia reportada).
- Aquí viven **el sucesor y el sucesor factible**. El sucesor factible (el «plan B») **solo** está aquí; no entra a la tabla de enrutamiento mientras el sucesor esté activo (salvo que se configure `variance`).

### 4.3 Tabla de enrutamiento — `show ip route`

- Solo contiene **la mejor ruta (el sucesor)**. Es la que el router **usa realmente** para reenviar paquetes.
- Las rutas EIGRP aparecen como **`D`** (internas) o **`D EX`** (externas, redistribuidas). La «D» viene de DUAL.

> Error frecuente: pensar que todo lo que el router «sabe» está en `show ip route`. El plan B está en la **topología**.

## 5. RTP, paquetes y temporizadores

### 5.1 RTP: transporte confiable

EIGRP no usa TCP ni UDP: va directamente sobre IP (protocolo **88**) con su propio **RTP**. **Confiable** significa que el emisor **espera un ACK**. Gracias a esa certeza, EIGRP puede enviar **solo los cambios**: sabe que el vecino recibió todo lo anterior.

### 5.2 Los cinco paquetes

| Paquete | Para qué sirve | ¿Confiable? |
|---|---|---|
| **Hello** | Descubrir y mantener vecinos | No |
| **Update** | Enviar información de rutas (solo lo que cambió) | Sí |
| **Query** | Preguntar a los vecinos por un camino cuando no hay plan B | Sí |
| **Reply** | Responder a una Query | Sí |
| **ACK** | Confirmar la recepción de un paquete confiable | No |

Truco para recordar: **Hello y ACK no son confiables**; los tres que llevan información de rutas (**Update, Query, Reply**) sí lo son.

### 5.3 Temporizadores

| Tipo de enlace | Hello | Hold |
|---|---|---|
| LAN y enlaces rápidos | 5 s | 15 s |
| Enlaces lentos multipunto (≤ T1) | 60 s | 180 s |

El hold es **tres veces** el Hello. En `show ip eigrp neighbors`, la columna **Hold** es una cuenta regresiva desde 15 que se reinicia con cada Hello recibido.

### 5.4 Requisitos para ser vecinos

- Mismo **número de AS** (sistema autónomo).
- Mismos **valores K**.
- Los **temporizadores pueden ser distintos** en cada extremo: no impiden la vecindad.

## 6. La métrica compuesta

### 6.1 Los dos ingredientes

**Ancho de banda (BW):** la capacidad del enlace en **kbps**. EIGRP usa el **mínimo** del camino, es decir, el enlace más lento (el cuello de botella).

**Retardo (delay):** en EIGRP, el retardo **no es la latencia real medida**. Es un **valor fijo** asignado a cada interfaz según su tipo, en **microsegundos (µs)**. EIGRP no hace pings ni cronometra paquetes. Se ve en `show interfaces` (campo `DLY`) y se **suma** en todas las interfaces de salida del camino.

> No confundir con el retardo «real» de redes en general, que tiene cuatro componentes: **propagación** (distancia física), **transmisión** (poner los bits en el cable, depende del ancho de banda), **encolamiento** (espera en búferes por congestión) y **procesamiento** (tiempo del router para decidir). El retardo de EIGRP es solo una aproximación estática: no cambia aunque el enlace esté congestionado.

### 6.2 La fórmula (valores K por omisión)

Los **valores K** son pesos de la fórmula. Por omisión: **K1 = K3 = 1** (ancho de banda y retardo cuentan) y **K2 = K4 = K5 = 0** (carga y confiabilidad no cuentan). Con esos valores la fórmula queda:

$$\text{métrica} = 256 \times \left( \frac{10\,000\,000}{\text{BW mínimo (kbps)}} + \frac{\sum \text{retardos (µs)}}{10} \right)$$

Reglas:
- **BW mínimo**: el más lento de **todo el camino**, no el de la primera interfaz.
- **Retardos**: se **suman** todas las interfaces de **salida** del camino.
- **Cada división se trunca a entero** (se eliminan los decimales, sin redondear).
- **¿Por qué 256?** EIGRP heredó la escala de 24 bits de IGRP y la amplió a 32 bits multiplicando por 256. (Hay «métricas anchas» en IOS recientes, pero en el curso se usa la clásica.)

### 6.3 Valores por omisión en IOS

| Interfaz | Ancho de banda (kbps) | Retardo (µs) |
|---|---|---|
| GigabitEthernet | 1 000 000 | 10 |
| FastEthernet | 100 000 | 100 |
| Serial | 1 544 | 20 000 |
| Loopback | 8 000 000 | 5 000 |

### 6.4 Los comandos `bandwidth` y `delay`

- En una serial, `clock rate 128000` fija la velocidad **real**, pero EIGRP sigue suponiendo **1 544 kbps**. Con **`bandwidth 128`** en la interfaz se le «dice la verdad» a la métrica. **No cambia la velocidad real: solo informa.**
- **`delay`** cambia el retardo de la interfaz. Se configura en **decenas de microsegundos**: `delay 5000` = 50 000 µs. Para manipular la elección de rutas se recomienda cambiar el retardo y no el ancho de banda, porque `bandwidth` afecta además a otras cosas (QoS, porcentaje de ancho de banda que EIGRP usa para sus mensajes).

### 6.5 Ejemplo paso a paso: LIB-R1 hacia la Loopback0 de LIB-R2 (192.168.30.176/28)

**Camino por WAN1 (Gigabit):** sale por G0/2 de R1 (Gigabit) y llega a la Lo0 de R2.

| Paso | Cálculo |
|---|---|
| BW mínimo | min(1 000 000; 8 000 000) = **1 000 000** |
| 10 000 000 / BW | 10 000 000 / 1 000 000 = **10** |
| Suma de retardos | 10 (G0/2 de R1) + 5 000 (Lo0 de R2) = **5 010** |
| Retardo / 10 | **501** |
| Métrica (FD) | 256 × (10 + 501) = **130 816** |

**Camino por la serial WAN3 (con `bandwidth 128`):**
256 × (10 000 000/128 + (20 000 + 5 000)/10) = 256 × (78 125 + 2 500) = **20 640 000**

**RD que anuncia R2** (R2 mide desde sí mismo hasta su Loopback):
256 × (10 000 000/8 000 000 + 5 000/10) = 256 × (1 + 500) = **128 256**
(10 000 000/8 000 000 = 1,25 → se trunca a 1). La RD es **la misma por ambos enlaces**, porque R2 mide desde sí mismo.

**Errores comunes:**
1. Usar el ancho de banda de la primera interfaz en vez del **mínimo**.
2. Olvidar **dividir el retardo entre 10**.
3. No **truncar** (por ejemplo, 1,25 → 1).

## 7. DUAL: sucesor y sucesor factible

### 7.1 Los cinco términos

| Término | Significado |
|---|---|
| **FD · Distancia factible** | La métrica **total de la mejor ruta**, desde este router hasta el destino |
| **RD · Distancia reportada** | La métrica que **el vecino** dice tener hasta el destino (también llamada **distancia anunciada, AD**) |
| **Sucesor** | El **vecino** por el que pasa la mejor ruta. Va a la **tabla de enrutamiento** |
| **Sucesor factible (FS)** | Un vecino de **respaldo**, garantizado **sin bucles**. Queda en la **tabla de topología** |
| **Condición de factibilidad** | Un vecino es FS **solo si su RD < FD actual** |

Relación clave: **total por un vecino = costo del enlace hacia ese vecino + RD del vecino**.

**¿Por qué la condición de factibilidad evita bucles?** Si la RD del vecino es menor que mi FD, el vecino **ya está más cerca del destino que yo**, así que no puede estar usándome a mí para llegar. Si su RD fuera mayor o igual, podría estar pasando por mí, y si le envío el paquete me lo devolvería (bucle).

> Error más frecuente: elegir el FS por su **total** en vez de por su **RD**. Para la condición solo importa **RD < FD**. Un vecino con mejor total puede no ser FS, y uno con peor total sí puede serlo.

### 7.2 Leer `show ip eigrp topology`

```
LIB-R1# show ip eigrp topology
P 192.168.30.176/28, 1 successors, FD is 130816
        via 192.168.30.174 (130816/128256), GigabitEthernet0/2
        via 192.168.30.166 (20640000/128256), Serial0/0/0
```

- **P** = *Passive*: la ruta está estable, sin consultas pendientes.
- **FD is 130816**: la FD de la mejor ruta.
- **(130816/128256)** = (FD por ese vecino / RD del vecino).

| Vecino (enlace) | Total por ese camino | RD del vecino | ¿RD < FD (130 816)? | Papel |
|---|---|---|---|---|
| 192.168.30.174 (WAN1 Gigabit) | 130 816 | 128 256 | — | **Sucesor** |
| 192.168.30.166 (WAN3 serial) | 20 640 000 | 128 256 | Sí: 128 256 < 130 816 | **Sucesor factible** |

Aunque el total por la serial es enorme, es FS porque lo que cuenta es la **RD**.

### 7.3 ¿Qué pasa cuando cae el sucesor?

**Escenario 1: hay sucesor factible.**
- El router instala el FS **de inmediato**, sin preguntar a nadie.
- La ruta sigue en estado **P (pasivo)**.
- Convergencia prácticamente **instantánea**. En la topología del curso, si cae WAN1, R1 usa la serial al instante y se pierden 0–1 pings.

**Escenario 2: no hay sucesor factible.**
- La ruta pasa a estado **A (activo)**.
- El router envía **Query** a todos sus vecinos y espera **Reply**.
- Si un vecino no responde a tiempo: **SIA (*Stuck In Active*, atascado en activo)**.
- El estado activo **no es un error**: es el mecanismo normal cuando no hay respaldo precalculado.
- Por eso conviene **diseñar redundancia y sumarizar**: así se acota hasta dónde viajan las consultas.

### 7.4 Balanceo de carga de costo desigual (`variance`)

Con `variance n`, EIGRP puede usar también rutas cuyo total sea **menor que n × FD**, **siempre que sean sucesores factibles**. Por ejemplo, con FD = 2 500 y `variance 2`, un FS con total 3 000 (menor que 5 000) también se instala y recibe tráfico proporcional a su métrica.

## 8. Configuración en Cisco IOS

### 8.1 Configuración básica en LIB-R1 (AS 100)

```
LIB-R1(config)# router eigrp 100
LIB-R1(config-router)# eigrp router-id 1.1.1.1
LIB-R1(config-router)# network 192.168.30.0 0.0.0.127
LIB-R1(config-router)# network 192.168.30.172 0.0.0.3
LIB-R1(config-router)# network 192.168.30.164 0.0.0.3
LIB-R1(config-router)# passive-interface GigabitEthernet0/1
LIB-R1(config-router)# no auto-summary
LIB-R1(config-router)# redistribute static
LIB-R1(config-router)# exit
LIB-R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.17
LIB-R1(config)# interface Serial0/0/0
LIB-R1(config-if)# bandwidth 128
```

| Línea | Qué hace |
|---|---|
| `router eigrp 100` | Crea el proceso. **100 = número de AS**, debe coincidir entre vecinos. Es local al dominio, no tiene relación con los AS públicos de Internet |
| `eigrp router-id 1.1.1.1` | Identificador fijo y legible del router |
| `network <red> <wildcard>` | Activa EIGRP **solo en las interfaces que coinciden** |
| `passive-interface G0/1` | **Anuncia** la LAN, pero **no envía Hello** hacia las PC |
| `no auto-summary` | Evita la sumarización automática por clase |
| `redistribute static` | Propaga la **ruta por omisión** (estática hacia el ISP) a los demás routers EIGRP |
| `bandwidth 128` | Informa a la métrica la velocidad real de la serial |

Si dos routers usan **AS distintos, nunca serán vecinos**. Nota: si en Packet Tracer la ruta por omisión no apareciera en R2, se agrega una métrica: `redistribute static metric 1000000 1 255 1 1500`.

### 8.2 La wildcard

**Wildcard = 255.255.255.255 − máscara.** Los bits en 0 deben coincidir; los bits en 1 «no importan».

| Red | Máscara | Wildcard | Comando |
|---|---|---|---|
| LAN1 /25 | 255.255.255.128 | 0.0.0.127 | `network 192.168.30.0 0.0.0.127` |
| Lo0 /28 | 255.255.255.240 | 0.0.0.15 | `network 192.168.30.176 0.0.0.15` |
| WAN /30 | 255.255.255.252 | 0.0.0.3 | `network 192.168.30.172 0.0.0.3` |

Otras wildcards útiles: /24 → 0.0.0.255 · /26 → 0.0.0.63 · /27 → 0.0.0.31 · /29 → 0.0.0.7 · /32 → 0.0.0.0.

**Truco:** `network 192.168.30.173 0.0.0.0` activa **exactamente** la interfaz con esa IP.

**Contraste con RIP:** en RIP el comando `network` es **con clase**: `network 192.168.30.0` activa RIP en **todas** las interfaces de esa red de clase C. EIGRP, con wildcard, permite elegir **interfaz por interfaz**. Esta diferencia es la clave del router de borde: con RIP, una interfaz puede quedar metida en ambos protocolos sin que usted lo quiera.

## 9. Verificación

Siempre **de abajo hacia arriba: vecinos → topología → tabla → protocolo**.

```
LIB-R1# show ip eigrp neighbors
H   Address          Interface   Hold Uptime   SRTT  RTO  Q  Seq
0   192.168.30.174   Gig0/2      13   00:04:11 1     200  0  9
1   192.168.30.166   Se0/0/0     12   00:04:05 25    200  0  10

LIB-R1# show ip route eigrp
D    192.168.30.176/28 [90/130816] via 192.168.30.174, GigabitEthernet0/2

LIB-R1# show ip protocols
Routing Protocol is "eigrp 100"
  EIGRP metric weight K1=1, K2=0, K3=1, K4=0, K5=0
  Redistributing: eigrp 100, static
```

| Comando | Pregunta que responde |
|---|---|
| `show ip eigrp neighbors` | ¿Hay adyacencia? Sin vecinos, nada más funciona |
| `show ip eigrp topology` | ¿Qué caminos conoce y cuál es el FS? |
| `show ip route` | ¿Qué instaló? `D` = interna, `D EX` = externa |
| `show ip protocols` | AS, valores K, redes, redistribución |

### 9.1 Anatomía de una entrada de la tabla de enrutamiento

```
D    192.168.30.176/28 [90/130816] via 192.168.30.174, 00:05:12, GigabitEthernet0/2
```

| Parte | Significado |
|---|---|
| `D` | Ruta EIGRP interna |
| `192.168.30.176/28` | Red de destino |
| `90` | Distancia administrativa |
| `130816` | Métrica (la FD) |
| `via 192.168.30.174` | **Siguiente salto**: la IP del vecino (sucesor) al que se entregan los paquetes |
| `00:05:12` | Tiempo desde que se aprendió o actualizó la ruta |
| `GigabitEthernet0/2` | Interfaz de **salida** de este router |

**Sobre el «via»:** es la **IP de la interfaz del otro router** en el enlace que los une (no la red del enlace ni la IP propia). Si el enlace es 192.168.30.172/30, la red es .172, la interfaz de R1 es .173 y la del vecino es **.174** (el «via»). Puede ser cualquier tipo de enlace (serial, Gigabit…). Es la misma IP que aparece en `show ip eigrp neighbors`.

### 9.2 `D` frente a `D EX`

```
D    192.168.30.176/28 [90/130816] via 192.168.30.174, 00:05:12, GigabitEthernet0/2
D EX 192.168.30.192/26 [170/281856] via 192.168.30.174, 00:02:40, GigabitEthernet0/2
```

| Elemento | `D` (interna) | `D EX` (externa) |
|---|---|---|
| Origen | Red anunciada por un `network` de EIGRP | Red que entró a EIGRP por **redistribución** |
| Distancia administrativa | 90 | 170 |
| Métrica | Calculada sobre el camino real | Parte de una **métrica semilla** definida por el administrador |
| Ejemplo | Loopback0 de LIB-R2 | LAN de LIB-R3, que vive en el dominio RIP |

**Una `D EX` es la pista de que existe un router de borde** en algún lugar de la red. La DA 170 hace que una ruta interna (90) siempre gane si existe.

## 10. El router de borde EIGRP–RIP

### 10.1 Escenario de negocio

Una distribuidora de Liberia (EIGRP en LIB-R1 y LIB-R2) compra una ferretería de Bagaces que llega con su red **RIPv2** (LIB-R3). Migrar todo de un día para otro es caro y riesgoso. **Solución temporal:** LIB-R2 será el **router de borde** y traducirá rutas entre los dos dominios. La serial WAN3 da respaldo dentro del dominio EIGRP.

**¿Por qué no activar RIP en todos los routers?** Se perderían la métrica compuesta, el respaldo inmediato de DUAL y se volvería al límite de 15 saltos. Además, el equipo de la ferretería quizá no soporte EIGRP. La redistribución es una **decisión de transición**, no un diseño ideal permanente.

### 10.2 La idea clave

**Los protocolos no se mezclan en el cable.** Cada interfaz habla el protocolo de su dominio; el router de borde ejecuta **los dos procesos** y la integración ocurre **dentro del router**, mediante **redistribución**.

| Interfaz de LIB-R2 | Dominio | Proceso EIGRP 100 | Proceso RIP |
|---|---|---|---|
| G0/0 (WAN1, hacia R1) | EIGRP | `network`, activa | pasiva (`passive-interface`) |
| S0/0/0 (WAN3, hacia R1) | EIGRP | `network`, activa | pasiva (`passive-interface`) |
| G0/1 (WAN2, hacia R3) | RIP | no; sus redes entran por `redistribute rip` | activa |
| Loopback0 | Ambos | `network`, anunciada | incluida por la clase C |

**Tres pasos:** 1) asignar interfaces a cada proceso; 2) redistribuir en ambos sentidos con métrica semilla; 3) llevar la ruta por omisión al dominio RIP.

Técnicamente se pueden activar ambos protocolos en la misma interfaz, pero no es recomendable: ambos enviarían actualizaciones y el router preferiría la ruta de menor DA. Lo correcto es que cada interfaz pertenezca a un dominio y que `passive-interface` silencie a RIP del lado EIGRP.

### 10.3 Configuración de LIB-R2

```
router eigrp 100
 eigrp router-id 2.2.2.2
 network 192.168.30.172 0.0.0.3
 network 192.168.30.164 0.0.0.3
 network 192.168.30.176 0.0.0.15
 redistribute rip metric 10000 100 255 1 1500
 no auto-summary
!
router rip
 version 2
 network 192.168.30.0
 passive-interface GigabitEthernet0/0
 passive-interface Serial0/0/0
 redistribute eigrp 100 metric 2
 default-information originate
 no auto-summary
```

| Comando | Para qué |
|---|---|
| `redistribute rip metric ...` | Lleva las redes RIP (LAN2 y WAN2) a EIGRP como `D EX` |
| `passive-interface` (en RIP) | `network 192.168.30.0` (con clase) activó RIP en **todas** las interfaces; se silencia hacia el dominio EIGRP |
| `redistribute eigrp 100 metric 2` | Lleva las redes EIGRP a RIP con 2 saltos |
| `default-information originate` | R2 tiene ruta por omisión (aprendida de R1) y la anuncia a R3 |

LIB-R3 solo necesita su configuración RIP normal (`router rip`, `version 2`, `network 192.168.30.0`, `passive-interface G0/1`, `no auto-summary`). **No sabe que EIGRP existe.**

Detalle: la red WAN2 (192.168.30.168/30) llega a R1 como `D EX` aunque está conectada a R2, porque solo está dentro del proceso RIP. `redistribute rip` incluye las redes conectadas cubiertas por el `network` de RIP.

### 10.4 La métrica semilla: traducir idiomas

Cada protocolo mide distinto (saltos frente a ancho de banda y retardo), así que **el administrador decide la equivalencia**.

`redistribute rip metric 10000 100 255 1 1500`

| Valor | 10000 | 100 | 255 | 1 | 1500 |
|---|---|---|---|---|---|
| Significado | Ancho de banda (kbps) | Retardo (**decenas** de µs) | Confiabilidad (255 = 100 %) | Carga (1 = mínima) | MTU (bytes) |

**Sin métrica semilla:** EIGRP asume **métrica infinita** para rutas de otro protocolo y no las anuncia; RIP asume **16 saltos** (inalcanzable). Resultado: la redistribución «parece» configurada, pero no pasa nada. Alternativa: `default-metric` en el proceso.

**Excepción en IOS:** las rutas **conectadas y estáticas** sí se redistribuyen sin semilla. Por eso `redistribute static` funcionó en R1 sin métrica.

**Buena práctica:** la semilla debe ser **peor que las rutas internas**, para que nunca se prefiera un camino externo cuando existe uno interno.

**Comprobación del 281 856:** la semilla aporta BW = 10 000 kbps y retardo = 100 × 10 = 1 000 µs. Desde R1, se suma el retardo de su G0/2 (10 µs):
256 × (10 000 000/10 000 + (1 000 + 10)/10) = 256 × (1 000 + 101) = **281 856**.

### 10.5 Resultado esperado a cada lado del borde

```
LIB-R1# show ip route | include D
D       192.168.30.176/28 [90/130816] via 192.168.30.174, GigabitEthernet0/2
D EX    192.168.30.168/30 [170/281856] via 192.168.30.174, GigabitEthernet0/2
D EX    192.168.30.192/26 [170/281856] via 192.168.30.174, GigabitEthernet0/2

LIB-R3# show ip route rip
R       192.168.30.0/25 [120/2] via 192.168.30.169, GigabitEthernet0/0
R       192.168.30.164/30 [120/1] via 192.168.30.169, GigabitEthernet0/0
R       192.168.30.172/30 [120/1] via 192.168.30.169, GigabitEthernet0/0
R       192.168.30.176/28 [120/1] via 192.168.30.169, GigabitEthernet0/0
R*      0.0.0.0/0 [120/1] via 192.168.30.169, GigabitEthernet0/0
```

**¿Por qué LAN1 llega a R3 con 2 saltos y las WAN con 1?** Las WAN y la Loopback están dentro del `network` de RIP en R2 (son conectadas, RIP las anuncia normalmente); LAN1 entra por redistribución con la semilla 2. `R*` es la ruta por omisión que generó `default-information originate`.

### 10.6 Buenas prácticas y riesgos

- **Un solo punto de redistribución es seguro.** Con dos o más routers de borde, una ruta puede salir de RIP, entrar a EIGRP y regresar a RIP: **bucles y caminos subóptimos**. (En CCNP se resuelve con filtros y etiquetas, *route tags*.)
- **Documentar la métrica semilla** y su porqué.
- **`passive-interface`** en el protocolo que no corresponde a cada lado.
- Ver la redistribución como **transición**: la meta debería ser **un solo IGP**.
- **Ruta por omisión:** un solo origen claro (R1 hacia el ISP), propagado explícitamente a cada dominio.

## 11. Taller resuelto

### Parte A: DUAL a mano

El router A tiene tres vecinos hacia la red N:

| Vecino | Costo del enlace A→vecino | RD del vecino | Total |
|---|---|---|---|
| B | 1 000 | 1 500 | **2 500** |
| C | 800 | 2 200 | 3 000 |
| D | 100 | 2 600 | 2 700 |

1. **Sucesor:** B, con **FD = 2 500** (menor total).
2. **Sucesor factible:** C, porque su RD 2 200 < 2 500.
3. **D no es FS** aunque su total (2 700) sea mejor que el de C (3 000): su RD 2 600 ≥ 2 500. DUAL no puede garantizar que D no use a A para llegar.
4. **Si cae B:** A instala C de inmediato, sin consultas; la ruta nunca pasa a activo.
   **Si caen B y C:** la ruta pasa a **activo**; A envía Query; D responde con 2 600 y A instala D con total 2 700.

### Parte B: router de borde de la cooperativa de Tilarán

Central con EIGRP AS 50; agencia de Abangares con RIPv2. G0/0 hacia EIGRP (10.90.1.0/30) y G0/1 hacia RIP (10.90.2.0/30).

```
router eigrp 50
 network 10.90.1.0 0.0.0.3
 redistribute rip metric 10000 100 255 1 1500
 no auto-summary
!
router rip
 version 2
 network 10.0.0.0
 passive-interface GigabitEthernet0/0
 redistribute eigrp 50 metric 2
 default-information originate
 no auto-summary
```

Lo indispensable: **AS correcto (50)**, **wildcard /30 (0.0.0.3)**, **`passive-interface G0/0` en RIP** (porque `network 10.0.0.0` es con clase y abarca ambas interfaces) y **métricas semilla en ambos sentidos**. Se acepta cualquier semilla razonable y peor que las rutas internas.

## 12. Reflexión: un plan B calculado de antemano

El 20 de octubre de 2025, una falla en la región **us-east-1** de AWS dejó sin servicio durante horas a miles de aplicaciones. El origen fue un error en la automatización de DNS de un servicio interno (no fue un problema de enrutamiento: se usa solo como **analogía**).

- **Un respaldo que comparte el mismo punto de falla no es un respaldo real**, igual que un «FS» que pasa por mí no es un FS válido.
- DUAL **gasta memoria** para tener el plan B listo antes de la falla. En una empresa, la redundancia (segundo proveedor, segundo enlace) también tiene un costo que debe justificarse ante la gerencia frente al costo de quedarse sin servicio.

## 13. Síntesis y datos para memorizar

| Concepto | En una línea |
|---|---|
| Métrica EIGRP | 256 × (10⁷ / BW mínimo + Σ retardo / 10): favorece enlaces rápidos |
| FD y RD | FD = mi distancia total; RD = lo que el vecino dice tener |
| Sucesor factible | Vecino con RD < FD: respaldo sin bucles, listo antes de la falla |
| Estado activo | Sin FS, el router consulta (Query) a sus vecinos |
| Configuración | `router eigrp AS` · `network` con wildcard · `no auto-summary` · `passive-interface` |
| `D` frente a `D EX` | DA 90 interna; DA 170 cuando la ruta viene de redistribución |
| Router de borde | Cada interfaz en su dominio; la integración se hace con `redistribute` y métrica semilla |

**Números clave:**

| Dato | Valor |
|---|---|
| Protocolo IP de EIGRP | 88 |
| Multidifusión EIGRP / RIPv2 | 224.0.0.10 / 224.0.0.9 |
| Puerto de RIP | UDP 520 |
| DA: resumen / interna / externa | 5 / 90 / 170 |
| DA de OSPF / RIP | 110 / 120 |
| Hello/Hold en LAN | 5 s / 15 s |
| Hello/Hold en enlaces lentos multipunto | 60 s / 180 s |
| Saltos máximos EIGRP | 255 (100 por omisión) |
| Saltos máximos RIP | 15 (16 = infinito) |
| Valores K por omisión | K1 = K3 = 1; K2 = K4 = K5 = 0 |
| BW / retardo Gigabit | 1 000 000 kbps / 10 µs |
| BW / retardo FastEthernet | 100 000 kbps / 100 µs |
| BW / retardo Serial | 1 544 kbps / 20 000 µs |
| BW / retardo Loopback | 8 000 000 kbps / 5 000 µs |
| Semilla del curso | `10000 100 255 1 1500` |
| RFC | RIPv2: 2453 · EIGRP: 7868 (2016, informativo) |

---

# Parte 2. Quiz

**Instrucciones:** marque con una **x** la única opción correcta de cada pregunta, cambiando `[ ]` por `[x]`. Son 66 preguntas. Las respuestas y sus explicaciones están en la **Parte 3**, separadas del quiz, para que pueda resolverlo sin verlas. En las preguntas de cálculo, use la fórmula con valores K por omisión y trunque cada división.

Valores de referencia (puede consultarlos):

| Interfaz | BW (kbps) | Retardo (µs) |
|---|---|---|
| GigabitEthernet | 1 000 000 | 10 |
| FastEthernet | 100 000 | 100 |
| Serial | 1 544 | 20 000 |
| Loopback | 8 000 000 | 5 000 |

---

## Sección A. Fundamentos y comparación con RIPv2

**1.** Con RIPv2, el router A tiene dos enlaces hacia el router B (uno Gigabit y otro serial) y las redes detrás de B quedan a 1 salto por ambos. ¿Qué hace A?

- [ ] a) Elige la Gigabit porque tiene mayor ancho de banda
- [ ] b) Elige la serial porque fue la primera en configurarse
- [ ] c) Instala ambas rutas y reparte el tráfico entre ellas
- [ ] d) Descarta ambas rutas hasta que una métrica cambie

**2.** En el escenario de la pregunta 1, ¿cuál es el principal problema práctico?

- [ ] a) El enlace serial se convierte en un cuello de botella
- [ ] b) RIP marca ambas rutas como inalcanzables (métrica 16)
- [ ] c) El router entra en estado activo y envía consultas
- [ ] d) Se forma un bucle permanente entre los routers A y B

**3.** En RIP, ¿qué herramienta permite que la serial de la pregunta 1 quede solo como respaldo?

- [ ] a) El comando `bandwidth 128` en la interfaz serial
- [ ] b) El comando `variance 2` dentro del proceso RIP
- [ ] c) El comando `maximum-paths 4` dentro del proceso RIP
- [ ] d) Un `offset-list` que sume saltos a la serial

**4.** En RIP, una métrica de 16 significa que:

- [ ] a) Es el máximo de rutas de igual costo permitidas
- [ ] b) La red es inalcanzable (equivale a infinito)
- [ ] c) La ruta fue redistribuida desde otro protocolo
- [ ] d) Es el valor del temporizador de actualización

**5.** ¿Cada cuánto envía RIPv2 su tabla de enrutamiento completa?

- [ ] a) Cada 30 segundos
- [ ] b) Cada 5 segundos
- [ ] c) Cada 90 segundos
- [ ] d) Solo cuando hay un cambio

**6.** ¿Cuál es la clasificación correcta de EIGRP?

- [ ] a) Protocolo de estado de enlace puro
- [ ] b) Protocolo de gateway exterior (EGP)
- [ ] c) Vector distancia con métrica de saltos
- [ ] d) Vector distancia avanzado (o «híbrido»)

**7.** ¿Por qué se dice que EIGRP sigue siendo de vector distancia, a pesar de sus mejoras?

- [ ] a) Porque su métrica se basa en contar saltos
- [ ] b) Porque envía la tabla completa cada 30 segundos
- [ ] c) Porque aprende de sus vecinos sin conocer el mapa
- [ ] d) Porque calcula rutas con el algoritmo de Dijkstra

**8.** EIGRP es la evolución de un protocolo anterior de Cisco. ¿Cuál?

- [ ] a) IGRP
- [ ] b) RIPv1
- [ ] c) OSPF
- [ ] d) BGP

**9.** ¿Cuál es el estatus actual de EIGRP?

- [ ] a) Estándar abierto del IETF publicado en el RFC 2453
- [ ] b) Publicado en el RFC 7868 como informativo, no estándar
- [ ] c) Totalmente propietario de Cisco y sin ningún RFC
- [ ] d) Estándar del IEEE dentro de la familia 802.1

**10.** ¿Sobre qué viajan los mensajes de EIGRP?

- [ ] a) UDP, puerto 520
- [ ] b) TCP, puerto 179
- [ ] c) UDP, puerto 88
- [ ] d) IP, protocolo 88

**11.** ¿Qué dirección de multidifusión usa EIGRP?

- [ ] a) 224.0.0.9
- [ ] b) 224.0.0.5
- [ ] c) 224.0.0.10
- [ ] d) 255.255.255.255

**12.** Un router conoce la red 10.1.1.0/24 por OSPF y por EIGRP (ruta interna). ¿Cuál instala?

- [ ] a) La de EIGRP, porque su DA (90) es menor que la de OSPF (110)
- [ ] b) La de OSPF, porque su DA (110) es mayor que la de EIGRP (90)
- [ ] c) La de menor métrica, sin importar el protocolo de origen
- [ ] d) Ambas, y balancea el tráfico entre los dos protocolos

## Sección B. Tablas, RTP y temporizadores

**13.** ¿En cuál tabla de EIGRP se encuentra el sucesor factible?

- [ ] a) Tabla de vecinos
- [ ] b) Tabla de enrutamiento
- [ ] c) Tabla ARP
- [ ] d) Tabla de topología

**14.** Sin `variance` configurado, ¿qué contiene la tabla de enrutamiento respecto a EIGRP?

- [ ] a) Todas las rutas aprendidas de todos los vecinos
- [ ] b) Solo la mejor ruta (el sucesor) de cada destino
- [ ] c) El sucesor y el sucesor factible de cada destino
- [ ] d) Solo los vecinos con los que existe adyacencia

**15.** ¿Cuál es el orden correcto en que fluye la información en EIGRP?

- [ ] a) Topología → vecinos → DUAL → enrutamiento
- [ ] b) Enrutamiento → DUAL → topología → vecinos
- [ ] c) Vecinos → topología → DUAL → enrutamiento
- [ ] d) DUAL → vecinos → enrutamiento → topología

**16.** ¿Cuál de estos paquetes EIGRP **no** es confiable?

- [ ] a) Hello
- [ ] b) Update
- [ ] c) Query
- [ ] d) Reply

**17.** Cuando una ruta pasa a estado activo, ¿qué paquete envía el router a sus vecinos?

- [ ] a) Hello
- [ ] b) Update
- [ ] c) ACK
- [ ] d) Query

**18.** ¿Por qué EIGRP puede darse el lujo de enviar solo los cambios y no la tabla completa?

- [ ] a) Porque usa TCP para garantizar la entrega de datos
- [ ] b) Porque reenvía la tabla completa cada 90 s como respaldo
- [ ] c) Porque RTP confirma con ACK que el vecino recibió todo
- [ ] d) Porque los vecinos se piden la tabla con paquetes Hello

**19.** ¿Cuáles son los temporizadores Hello y Hold por omisión en una LAN?

- [ ] a) Hello 10 s y Hold 40 s
- [ ] b) Hello 5 s y Hold 15 s
- [ ] c) Hello 30 s y Hold 180 s
- [ ] d) Hello 60 s y Hold 180 s

**20.** ¿Cuál es un requisito para que dos routers EIGRP sean vecinos?

- [ ] a) Mismo número de AS y mismos valores K
- [ ] b) Mismos temporizadores Hello y Hold
- [ ] c) Mismo router-id en ambos routers
- [ ] d) Misma métrica hacia todas las redes

**21.** En `show ip eigrp neighbors`, un vecino muestra 13 en la columna Hold. Esto significa que:

- [ ] a) Lleva 13 segundos de adyacencia con este router
- [ ] b) Se han recibido 13 paquetes Hello de ese vecino
- [ ] c) El vecino está a 13 saltos del router local
- [ ] d) Quedan 13 s antes de darlo por caído si no hay Hello

**22.** Un router tiene `router eigrp 100` y su vecino directo tiene `router eigrp 200`. ¿Qué ocurre?

- [ ] a) Forman vecindad, pero no intercambian rutas externas
- [ ] b) Forman vecindad y ambos adoptan el AS de menor número
- [ ] c) Nunca forman vecindad porque el AS no coincide
- [ ] d) Forman vecindad solo si sus temporizadores coinciden

## Sección C. La métrica compuesta

**23.** ¿Cuáles son los valores K por omisión?

- [ ] a) K1 = K3 = 1; K2 = K4 = K5 = 0
- [ ] b) K1 = K2 = K3 = 1; K4 = K5 = 0
- [ ] c) K1 = K2 = K3 = K4 = K5 = 1
- [ ] d) K1 = 1; K2 = K3 = K4 = K5 = 0

**24.** ¿Qué ancho de banda usa la fórmula de la métrica?

- [ ] a) El de la interfaz de salida del router local
- [ ] b) El mínimo de todo el camino hasta el destino
- [ ] c) El promedio de todos los enlaces del camino
- [ ] d) La suma de los anchos de banda del camino

**25.** ¿Cómo se trata el retardo en la fórmula?

- [ ] a) Se toma el mayor retardo de todo el camino
- [ ] b) Se toma solo el retardo del último enlace
- [ ] c) Se promedian los retardos de todas las interfaces
- [ ] d) Se suman los retardos de las interfaces de salida

**26.** En EIGRP, el «retardo» de una interfaz es:

- [ ] a) La latencia medida con pings cada 5 segundos
- [ ] b) Un valor fijo asignado según el tipo de interfaz
- [ ] c) El tiempo de encolamiento medido en el router
- [ ] d) El tiempo de ida y vuelta calculado por RTP

**27.** ¿Qué efecto tiene `bandwidth 128` en una interfaz serial?

- [ ] a) Reduce la velocidad real del enlace a 128 kbps
- [ ] b) Cambia el clock rate de la interfaz a 128 000
- [ ] c) Solo informa a la métrica; la velocidad no cambia
- [ ] d) Desactiva EIGRP en la interfaz hasta reiniciarla

**28.** ¿Cuál es el retardo por omisión de una interfaz serial?

- [ ] a) 20 000 µs
- [ ] b) 1 544 µs
- [ ] c) 100 µs
- [ ] d) 5 000 µs

**29.** ¿Por qué la fórmula multiplica por 256?

- [ ] a) Porque 256 es el máximo de saltos de EIGRP
- [ ] b) Porque 256 es el número de AS por omisión
- [ ] c) Porque convierte los microsegundos a milisegundos
- [ ] d) Porque amplía la escala de IGRP de 24 a 32 bits

**30.** En una interfaz se escribe `delay 2000`. ¿Qué retardo queda configurado?

- [ ] a) 2 000 µs
- [ ] b) 200 µs
- [ ] c) 20 000 µs
- [ ] d) 2 000 ms

## Sección D. DUAL

**31.** ¿Cuál es la condición de factibilidad?

- [ ] a) El total por el vecino es menor que la FD actual
- [ ] b) La RD del vecino es menor que la FD actual
- [ ] c) La RD del vecino es mayor que la FD actual
- [ ] d) El total por el vecino es igual a la FD actual

**32.** ¿Qué es la RD (distancia reportada)?

- [ ] a) La métrica que el vecino dice tener hasta el destino
- [ ] b) La métrica total desde mi router hasta el destino
- [ ] c) El costo del enlace entre mi router y ese vecino
- [ ] d) La distancia administrativa de una ruta externa

**33.** El sucesor tiene FD = 5 000. Vecino X: total 9 000, RD 4 800. Vecino Y: total 6 000, RD 5 200. ¿Cuál es sucesor factible?

- [ ] a) Solo Y
- [ ] b) Ambos
- [ ] c) Solo X
- [ ] d) Ninguno

**34.** Cae el sucesor y existe un sucesor factible. ¿Qué hace el router?

- [ ] a) Pasa la ruta a activo y envía Query a sus vecinos
- [ ] b) Espera que venza el hold time y luego recalcula
- [ ] c) Borra la ruta hasta la siguiente actualización
- [ ] d) Instala el FS de inmediato y la ruta sigue pasiva

**35.** En `show ip eigrp topology`, ¿qué significa la letra **P** al inicio de una ruta?

- [ ] a) Passive: la ruta está estable, sin consultas pendientes
- [ ] b) Primary: la ruta pertenece al sucesor principal de DUAL
- [ ] c) Pending: la ruta espera las respuestas de sus vecinos
- [ ] d) Permanent: la ruta es estática y fue redistribuida

**36.** ¿Qué significa SIA (*Stuck In Active*)?

- [ ] a) Un vecino respondió con métrica infinita
- [ ] b) Un vecino no respondió una Query a tiempo
- [ ] c) El router no encontró vecinos al iniciar
- [ ] d) La ruta quedó pasiva por un error de configuración

**37.** Según la presentación, ¿qué ayuda a acotar hasta dónde viajan las consultas (Query)?

- [ ] a) Aumentar el temporizador Hello a 60 segundos
- [ ] b) Configurar todos los enlaces como pasivos
- [ ] c) Cambiar el valor de K1 a cero en todos los routers
- [ ] d) Diseñar redundancia y sumarizar las rutas

**38.** En la línea `via 192.168.30.174 (130816/128256), GigabitEthernet0/2`, ¿qué representan los números entre paréntesis?

- [ ] a) (RD del vecino / FD por ese vecino)
- [ ] b) (distancia administrativa / métrica)
- [ ] c) (FD por ese vecino / RD del vecino)
- [ ] d) (métrica actual / métrica anterior)

**39.** ¿Por qué la condición de factibilidad garantiza que no haya bucles?

- [ ] a) Si el vecino está más cerca que yo, no puede depender de mí
- [ ] b) El vecino con el menor total siempre es el más confiable
- [ ] c) RTP descarta los paquetes que regresan al emisor original
- [ ] d) Split horizon bloquea todas las rutas de respaldo posibles

**40.** FD = 2 500. El vecino C es FS con total 3 000. El vecino D **no** es FS y tiene total 2 700. Con `variance 2`, ¿qué rutas adicionales al sucesor se instalan?

- [ ] a) Solo D, porque tiene el menor total de los dos
- [ ] b) Solo C, porque es FS y 3 000 es menor que 5 000
- [ ] c) C y D, porque ambos totales son menores que 5 000
- [ ] d) Ninguna, porque variance solo aplica a costo igual

## Sección E. Configuración y verificación

**41.** ¿Cuál es la wildcard de una red /26?

- [ ] a) 0.0.0.31
- [ ] b) 0.0.0.127
- [ ] c) 0.0.0.63
- [ ] d) 255.255.255.192

**42.** ¿Qué hace `network 192.168.30.173 0.0.0.0` dentro de `router eigrp 100`?

- [ ] a) Activa EIGRP en toda la red 192.168.30.0/24
- [ ] b) Da error porque la wildcard no puede ser cero
- [ ] c) Activa EIGRP en todas las interfaces del router
- [ ] d) Activa EIGRP solo en la interfaz con esa IP exacta

**43.** En LIB-R1, ¿qué efecto tiene `passive-interface GigabitEthernet0/1` (la LAN de las PC) en EIGRP?

- [ ] a) Deja de anunciar la red de esa LAN a los vecinos
- [ ] b) Sigue anunciando la LAN, pero no envía Hello por ahí
- [ ] c) Bloquea el tráfico de las PC hacia las demás redes
- [ ] d) Convierte esa interfaz en un sucesor factible

**44.** ¿Cuál es la diferencia clave del comando `network` entre RIP y EIGRP?

- [ ] a) En RIP es con clase; en EIGRP la wildcard elige interfaz por interfaz
- [ ] b) En RIP usa wildcard; en EIGRP solo se aceptan redes con clase
- [ ] c) Ambos usan wildcard, pero RIP la escribe con los bits invertidos
- [ ] d) Ninguno activa interfaces; ambos solo anuncian rutas estáticas

**45.** ¿Para qué se usa `redistribute static` en LIB-R1?

- [ ] a) Para convertir las rutas EIGRP en rutas estáticas
- [ ] b) Para anunciar las redes conectadas a los vecinos
- [ ] c) Para propagar la ruta por omisión hacia el ISP
- [ ] d) Para crear un sucesor factible hacia el ISP

**46.** ¿Qué comando muestra el AS, los valores K, las redes y la redistribución configurada?

- [ ] a) `show ip eigrp neighbors`
- [ ] b) `show ip route`
- [ ] c) `show interfaces`
- [ ] d) `show ip protocols`

**47.** ¿Cuál es el orden recomendado de verificación?

- [ ] a) Vecinos → topología → tabla de enrutamiento → protocolo
- [ ] b) Protocolo → tabla de enrutamiento → topología → vecinos
- [ ] c) Tabla de enrutamiento → vecinos → protocolo → topología
- [ ] d) Topología → protocolo → vecinos → tabla de enrutamiento

**48.** En `D 192.168.30.176/28 [90/130816] via 192.168.30.174, 00:05:12, GigabitEthernet0/2`, ¿qué es 192.168.30.174?

- [ ] a) La IP de la interfaz de salida de este router
- [ ] b) La IP del vecino que es el siguiente salto
- [ ] c) La dirección de red del enlace WAN entre ambos
- [ ] d) El router-id del router donde está el destino

**49.** En la misma entrada de la pregunta 48, ¿qué es 130816?

- [ ] a) La distancia administrativa
- [ ] b) El retardo total en microsegundos
- [ ] c) La métrica (FD) hacia el destino
- [ ] d) El tiempo de vida de la ruta

**50.** Un enlace entre dos routers usa la red 10.0.0.4/30 y su interfaz tiene 10.0.0.5. ¿Qué IP esperaría ver después de «via» en sus rutas EIGRP aprendidas por ese enlace?

- [ ] a) 10.0.0.4
- [ ] b) 10.0.0.7
- [ ] c) 10.0.0.5
- [ ] d) 10.0.0.6

## Sección F. Router de borde y redistribución

**51.** LIB-R1 muestra `D EX 192.168.30.192/26 [170/281856]`. ¿Qué indica el 170?

- [ ] a) Que la red de destino está a 170 saltos
- [ ] b) Que la ruta entró a EIGRP por redistribución
- [ ] c) Que el retardo total del camino es de 170 µs
- [ ] d) Que la ruta es un resumen creado por EIGRP

**52.** Si se redistribuye RIP en EIGRP **sin** métrica semilla ni `default-metric`, ¿qué ocurre?

- [ ] a) EIGRP asume métrica infinita y no anuncia las rutas
- [ ] b) EIGRP multiplica los saltos de RIP por 256 y las anuncia
- [ ] c) EIGRP las anuncia con métrica cero como rutas internas
- [ ] d) El router rechaza el comando con un mensaje de error

**53.** En `redistribute rip metric 10000 100 255 1 1500`, ¿qué representa el 100?

- [ ] a) El ancho de banda en Mbps
- [ ] b) La confiabilidad en porcentaje
- [ ] c) La MTU en bytes
- [ ] d) El retardo en decenas de µs

**54.** ¿Por qué en LIB-R2 se configura `passive-interface` para G0/0 y S0/0/0 dentro del proceso RIP?

- [ ] a) Para que EIGRP no anuncie esas redes hacia LIB-R1
- [ ] b) Para impedir que LIB-R3 forme vecindad EIGRP
- [ ] c) Porque `network 192.168.30.0` activó RIP en todas
- [ ] d) Porque RIP no puede funcionar en enlaces seriales

**55.** ¿Qué hace `default-information originate` en el proceso RIP de LIB-R2?

- [ ] a) Crea en LIB-R2 una ruta estática hacia LIB-R3
- [ ] b) Anuncia a LIB-R3 la ruta por omisión que tiene R2
- [ ] c) Redistribuye las rutas estáticas de R1 en EIGRP
- [ ] d) Convierte a R2 en el origen de las rutas EIGRP

**56.** ¿Cuál es el riesgo de redistribuir en dos o más routers de borde?

- [ ] a) Bucles y caminos subóptimos por rutas que regresan
- [ ] b) Los vecinos EIGRP dejan de formar adyacencias entre sí
- [ ] c) La DA de las rutas externas cambia a 90 sola
- [ ] d) RIP deja de reconocer los paquetes de versión 2

## Sección G. Problemas de cálculo y análisis

**57.** Calcule la métrica desde R1 hacia una LAN FastEthernet de R2. El camino sale por la G0/0 de R1 (Gigabit) y llega a la interfaz FastEthernet de R2 (la LAN).

- [ ] a) 3 072
- [ ] b) 30 720
- [ ] c) 28 416
- [ ] d) 256 000

**58.** Calcule la métrica de un camino que sale por una serial **con valores por omisión** (sin `bandwidth`) y llega a una LAN Gigabit del otro router.

- [ ] a) 2 170 368
- [ ] b) 6 780 416
- [ ] c) 2 169 856
- [ ] d) 2 170 112

**59.** LIB-R2 anuncia su Loopback0 a LIB-R1. ¿Cuál es la RD que reporta R2?

- [ ] a) 128 256
- [ ] b) 130 816
- [ ] c) 128 000
- [ ] d) 128 320

**60.** El router A tiene tres vecinos hacia la red Z:

| Vecino | Costo del enlace | RD |
|---|---|---|
| B | 400 | 1 000 |
| C | 200 | 1 300 |
| D | 900 | 900 |

¿Cuál es el sucesor y cuáles son sucesores factibles?

- [ ] a) Sucesor B; FS solo C
- [ ] b) Sucesor B; FS C y D
- [ ] c) Sucesor D; FS B y C
- [ ] d) Sucesor C; FS solo D

**61.** En el escenario de la pregunta 60, caen al mismo tiempo los enlaces hacia B y hacia C. ¿Qué ocurre?

- [ ] a) La ruta pasa a activo y A envía una Query a D
- [ ] b) La red queda inalcanzable hasta que venza el hold
- [ ] c) A instala D de inmediato con un total de 1 800
- [ ] d) A instala D de inmediato con un total de 900

**62.** LIB-R2 redistribuye RIP con `metric 10000 100 255 1 1500`. LIB-R1 recibe la ruta por su G0/2 (Gigabit). ¿Qué métrica ve R1 para la red externa?

- [ ] a) 281 600
- [ ] b) 256 000
- [ ] c) 2 816 000
- [ ] d) 281 856

**63.** Debe activar EIGRP solo en la red 172.16.5.64/27. ¿Cuál comando es correcto?

- [ ] a) `network 172.16.5.64 255.255.255.224`
- [ ] b) `network 172.16.5.64 0.0.0.31`
- [ ] c) `network 172.16.5.64 0.0.0.63`
- [ ] d) `network 172.16.5.0 0.0.0.31`

**64.** Un camino sale por una serial configurada con `bandwidth 64` (retardo por omisión) y llega a una LAN Gigabit del otro router. ¿Cuál es la métrica?

- [ ] a) 40 512 000
- [ ] b) 40 512 256
- [ ] c) 2 170 112
- [ ] d) 4 051 456

**65.** En LIB-R3 (dominio RIP), LAN1 aparece con `[120/2]` y las redes WAN con `[120/1]`. ¿Por qué?

- [ ] a) Porque LAN1 está detrás de dos routers EIGRP
- [ ] b) Porque la serial WAN3 suma un salto adicional
- [ ] c) Porque RIP cuenta la Loopback como un salto extra
- [ ] d) Porque LAN1 entra por redistribución con semilla 2

**66.** ¿Por qué la métrica semilla debe ser peor que las rutas internas?

- [ ] a) Para que la ruta externa reciba DA 90 en vez de 170
- [ ] b) Para que RIP acepte rutas con más de 15 saltos
- [ ] c) Para no preferir un camino externo si hay uno interno
- [ ] d) Para que el router de borde no forme vecindad RIP

---

# Parte 3. Hoja de respuestas y explicaciones

## Clave rápida

| # | R | # | R | # | R | # | R | # | R | # | R |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | c | 12 | a | 23 | a | 34 | d | 45 | c | 56 | a |
| 2 | a | 13 | d | 24 | b | 35 | a | 46 | d | 57 | c |
| 3 | d | 14 | b | 25 | d | 36 | b | 47 | a | 58 | d |
| 4 | b | 15 | c | 26 | b | 37 | d | 48 | b | 59 | a |
| 5 | a | 16 | a | 27 | c | 38 | c | 49 | c | 60 | b |
| 6 | d | 17 | d | 28 | a | 39 | a | 50 | d | 61 | c |
| 7 | c | 18 | c | 29 | d | 40 | b | 51 | b | 62 | d |
| 8 | a | 19 | b | 30 | c | 41 | c | 52 | a | 63 | b |
| 9 | b | 20 | a | 31 | b | 42 | d | 53 | d | 64 | b |
| 10 | d | 21 | d | 32 | a | 43 | b | 54 | c | 65 | d |
| 11 | c | 22 | c | 33 | c | 44 | a | 55 | b | 66 | c |

## Explicaciones

### Sección A

**1 → c.** RIP solo cuenta saltos; ambos caminos valen 1, así que para RIP son iguales. Instala las dos rutas y hace balanceo de costo igual. RIP no considera el ancho de banda (a) ni el orden de configuración (b).

**2 → a.** Se manda tráfico por igual al enlace de 1 Gbps y al serial lento, y el serial se satura. Las opciones b y c no aplican: 16 sería inalcanzable y el estado activo es de EIGRP, no de RIP.

**3 → d.** `offset-list` suma saltos artificiales a las rutas que entran por una interfaz (por ejemplo, `offset-list 0 in 2 Serial0/0/0`), y la serial queda como respaldo. `bandwidth` no afecta la métrica de RIP, `variance` es de EIGRP y `maximum-paths` solo cambia cuántas rutas iguales se aceptan.

**4 → b.** En RIP el máximo válido es 15; 16 equivale a infinito (inalcanzable).

**5 → a.** RIPv2 envía la tabla completa cada 30 s. Enviar solo ante cambios (d) es lo que hace EIGRP.

**6 → d.** EIGRP es un IGP de vector distancia avanzado, a veces llamado «híbrido». No es de estado de enlace puro ni EGP, y no usa saltos como métrica.

**7 → c.** Conoce a sus vecinos, no el mapa completo: aprende lo que los vecinos le anuncian. No cuenta saltos, no envía la tabla periódicamente y no usa Dijkstra (eso es OSPF).

**8 → a.** Cisco creó EIGRP a inicios de los 90 como evolución de IGRP.

**9 → b.** Fue propietario hasta 2013 y en 2016 se publicó como RFC 7868, de carácter informativo (no estándar). El RFC 2453 es de RIPv2.

**10 → d.** EIGRP va directamente sobre IP como protocolo 88 y usa su propio RTP. UDP 520 es RIP y TCP 179 es BGP.

**11 → c.** 224.0.0.10 es EIGRP; 224.0.0.9 es RIPv2 y 224.0.0.5 es OSPF.

**12 → a.** Entre protocolos distintos decide la distancia administrativa, y gana la menor: EIGRP interno (90) le gana a OSPF (110). La métrica solo compara rutas del mismo protocolo, por eso c es incorrecta.

### Sección B

**13 → d.** El sucesor factible vive en la tabla de topología. No pasa a la de enrutamiento mientras el sucesor esté activo (salvo con `variance`). Distractor típico: la tabla de enrutamiento.

**14 → b.** La tabla de enrutamiento solo tiene el sucesor (la mejor ruta). Todas las rutas (a) o el sucesor más el FS (c) están en la topología.

**15 → c.** Vecinos → alimentan la topología → DUAL elige → la mejor pasa a la tabla de enrutamiento.

**16 → a.** Hello y ACK no son confiables. Update, Query y Reply sí lo son: el emisor espera un ACK.

**17 → d.** Sin FS, la ruta pasa a activo y el router envía Query a sus vecinos, que responden con Reply.

**18 → c.** RTP es confiable: el emisor espera ACK. Con esa certeza basta con enviar los cambios. EIGRP no usa TCP y no reenvía la tabla completa periódicamente.

**19 → b.** En LAN y enlaces rápidos: Hello 5 s, Hold 15 s. 60/180 corresponde a enlaces lentos multipunto (≤ T1). 10/40 son los valores de OSPF en LAN.

**20 → a.** Deben coincidir el número de AS y los valores K. Los temporizadores pueden ser distintos en cada extremo y los router-id deben ser diferentes, no iguales.

**21 → d.** Hold es una cuenta regresiva (empieza en 15 en LAN) que se reinicia con cada Hello. Si llega a 0, el vecino se da por caído. El tiempo de adyacencia está en la columna Uptime.

**22 → c.** El número de AS debe coincidir. Con AS distintos los routers nunca forman vecindad.

### Sección C

**23 → a.** Por omisión K1 = K3 = 1 (ancho de banda y retardo) y K2 = K4 = K5 = 0 (carga y confiabilidad no cuentan). Se ve en `show ip protocols`.

**24 → b.** Se usa el ancho de banda mínimo del camino, el del cuello de botella. Usar el de la primera interfaz es uno de los errores comunes.

**25 → d.** Los retardos son acumulativos: se suman los de todas las interfaces de salida del camino. Luego la suma se divide entre 10.

**26 → b.** El retardo de EIGRP es un valor estático según el tipo de interfaz (campo `DLY` en `show interfaces`). EIGRP no mide la latencia real ni la congestión.

**27 → c.** `bandwidth` solo informa a la métrica (y a otras funciones como QoS); no cambia la velocidad real. La velocidad real de la serial la fija el `clock rate`.

**28 → a.** Serial: 20 000 µs. 1 544 es su ancho de banda en kbps, 100 es el retardo de FastEthernet y 5 000 el de una Loopback.

**29 → d.** EIGRP heredó la escala de 24 bits de IGRP y la amplió a 32 bits multiplicando por 256.

**30 → c.** El comando `delay` se configura en decenas de microsegundos: 2 000 × 10 = 20 000 µs.

### Sección D

**31 → b.** Un vecino es FS solo si su RD es menor que la FD actual. El total del vecino no interviene en la condición.

**32 → a.** La RD (o AD, distancia anunciada) es lo que el vecino dice que le cuesta llegar al destino. La métrica total desde mi router (b) es la FD si se trata de la mejor ruta.

**33 → c.** X: RD 4 800 < 5 000, cumple. Y: RD 5 200 ≥ 5 000, no cumple, aunque su total (6 000) sea mejor que el de X (9 000). Es el error más frecuente: elegir por el total en vez de por la RD.

**34 → d.** Con FS disponible, el router lo instala al instante sin consultar a nadie y la ruta sigue en estado P. El estado activo (a) solo ocurre cuando no hay FS.

**35 → a.** P = *Passive*: ruta estable, sin consultas pendientes. Una ruta en consulta se marca A (*Active*).

**36 → b.** SIA (*Stuck In Active*, atascado en activo) ocurre cuando un vecino no responde una Query a tiempo.

**37 → d.** Diseñar redundancia (para que existan FS) y sumarizar acota hasta dónde viajan las consultas. Los temporizadores, las interfaces pasivas o los valores K no cumplen esa función.

**38 → c.** El formato es (FD por ese vecino / RD del vecino). En el ejemplo: 130 816 es el total por ese camino y 128 256 es lo que reporta R2.

**39 → a.** Si la RD del vecino es menor que mi FD, el vecino ya está más cerca del destino que yo. Por eso no puede estar usándome para llegar, y no me devolverá el paquete.

**40 → b.** `variance` solo agrega rutas que sean sucesores factibles y cuyo total sea menor que variance × FD (2 × 2 500 = 5 000). C cumple ambas condiciones (es FS y 3 000 < 5 000). D tiene menor total, pero no es FS, así que queda excluido.

### Sección E

**41 → c.** /26 = 255.255.255.192 → 255 − 192 = 63 → wildcard 0.0.0.63. 0.0.0.31 es de /27, 0.0.0.127 de /25, y d es la máscara, no la wildcard.

**42 → d.** Con wildcard 0.0.0.0 deben coincidir los 32 bits, así que se activa exactamente la interfaz con esa IP. Es un truco válido para ser preciso.

**43 → b.** `passive-interface` no envía Hello por esa interfaz (no hay routers en la LAN), pero la red sigue anunciándose a los vecinos. No bloquea el tráfico de los usuarios.

**44 → a.** En RIP, `network` es con clase: `network 192.168.30.0` activa todas las interfaces de esa clase C. En EIGRP, la wildcard permite elegir interfaz por interfaz.

**45 → c.** R1 tiene una ruta estática por omisión hacia el ISP (`ip route 0.0.0.0 0.0.0.0 203.0.113.17`). `redistribute static` la propaga al resto del dominio EIGRP.

**46 → d.** `show ip protocols` muestra el AS, los valores K, las redes y la redistribución. `neighbors` muestra adyacencias y `show ip route` las rutas instaladas.

**47 → a.** Siempre de abajo hacia arriba: vecinos → topología → tabla → protocolo. Sin vecinos nada más funciona, así que se revisan primero.

**48 → b.** «via» indica el siguiente salto: la IP del vecino (el sucesor) en el enlace compartido. La interfaz de salida propia aparece al final como `GigabitEthernet0/2`, no como IP.

**49 → c.** El formato es `[DA/métrica]`: 90 es la DA y 130 816 es la métrica (FD). 00:05:12 es el tiempo desde que se aprendió la ruta.

**50 → d.** En 10.0.0.4/30, .4 es la red, .7 el broadcast y las IP utilizables son .5 y .6. Si su interfaz es .5, el vecino es .6, que es lo que aparece después de «via».

### Sección F

**51 → b.** 170 es la DA de EIGRP externa: la ruta entró por redistribución (`D EX`). La métrica es el segundo número (281 856). Un resumen tendría DA 5.

**52 → a.** Sin semilla, EIGRP asume métrica infinita para rutas de otro protocolo y no las anuncia (RIP, en el sentido contrario, asume 16 saltos). La redistribución «parece» configurada, pero no pasa nada, y no aparece ningún error. Excepción: las conectadas y estáticas sí se redistribuyen sin semilla.

**53 → d.** El orden es: ancho de banda (kbps), retardo (decenas de µs), confiabilidad (255 = 100 %), carga (1 = mínima) y MTU (bytes). 100 decenas de µs = 1 000 µs.

**54 → c.** `network 192.168.30.0` en RIP es con clase y activó RIP en todas las interfaces de esa clase C, incluso las del lado EIGRP. `passive-interface` silencia a RIP hacia ese lado, donde nadie lo escucha.

**55 → b.** R2 tiene una ruta por omisión aprendida de R1 (vía EIGRP) y con `default-information originate` la anuncia a R3 por RIP. En R3 aparece como `R* 0.0.0.0/0`.

**56 → a.** Con varios puntos de redistribución, una ruta puede salir de RIP, entrar a EIGRP y regresar a RIP, lo que provoca bucles y caminos subóptimos. Se resuelve con filtros y etiquetas (tema de CCNP).

### Sección G

**57 → c (28 416).**
- BW mínimo = min(1 000 000; 100 000) = 100 000 → 10 000 000 / 100 000 = **100**
- Retardos = 10 (G0/0 de R1) + 100 (FastEthernet de R2) = 110 → 110 / 10 = **11**
- Métrica = 256 × (100 + 11) = **28 416**

Distractores: a) usa solo valores de Gigabit (256 × (10 + 2)); b) toma 100 000 como BW pero suma 200 µs de retardo; d) no corresponde a ningún cálculo correcto.

**58 → d (2 170 112).**
- BW mínimo = 1 544 → 10 000 000 / 1 544 = 6 476,68 → se **trunca** a **6 476**
- Retardos = 20 000 + 10 = 20 010 → 20 010 / 10 = **2 001**
- Métrica = 256 × (6 476 + 2 001) = 256 × 8 477 = **2 170 112**

Distractores: a) redondea 6 476,68 a 6 477 en lugar de truncar; b) olvida dividir el retardo entre 10; c) omite el retardo de la Gigabit.

**59 → a (128 256).** R2 mide desde sí mismo hasta su Loopback:
- 10 000 000 / 8 000 000 = 1,25 → **1**
- 5 000 / 10 = **500**
- RD = 256 × (1 + 500) = **128 256**

Distractores: b) es la FD de R1 por la Gigabit, no la RD; c) omite el término del ancho de banda; d) no trunca el 1,25.

**60 → b.** Totales: B = 400 + 1 000 = **1 400**; C = 200 + 1 300 = 1 500; D = 900 + 900 = 1 800.
- **Sucesor: B**, FD = 1 400.
- C: RD 1 300 < 1 400 → **FS**.
- D: RD 900 < 1 400 → **FS**.

Ambos son FS aunque D tenga el peor total. Lo que cuenta es la RD frente a la FD.

**61 → c.** D ya era sucesor factible, así que A lo instala de inmediato sin pasar a activo. La nueva distancia es su total, 900 + 900 = **1 800**. La ruta no pasa a activo (a) porque había FS, y 900 (d) es la RD de D, no el total desde A.

**62 → d (281 856).**
- BW de la semilla = 10 000 kbps → 10 000 000 / 10 000 = **1 000**
- Retardo de la semilla = 100 × 10 = 1 000 µs, más 10 µs de la G0/2 de R1 = 1 010 → / 10 = **101**
- Métrica = 256 × (1 000 + 101) = **281 856**

Distractores: a) olvida sumar los 10 µs de la Gigabit; b) solo toma el término del ancho de banda; c) olvida dividir el retardo entre 10.

**63 → b.** /27 = 255.255.255.224 → wildcard 255 − 224 = **31** → `network 172.16.5.64 0.0.0.31`. La opción a usa la máscara en vez de la wildcard, c usa la wildcard de un /26 y d parte de una dirección de red equivocada.

**64 → b (40 512 256).**
- BW mínimo = 64 → 10 000 000 / 64 = **156 250**
- Retardos = 20 000 + 10 = 20 010 → / 10 = **2 001**
- Métrica = 256 × (156 250 + 2 001) = 256 × 158 251 = **40 512 256**

Distractores: a) omite los 10 µs de la Gigabit (256 × (156 250 + 2 000)); c) es el resultado si se ignora el comando `bandwidth 64` (usa 1 544); d) no corresponde a ningún cálculo correcto. Este ejercicio muestra cuánto pesa decirle la verdad a la métrica: con 64 kbps la ruta es casi 19 veces peor que con el valor por omisión.

**65 → d.** Las WAN y la Loopback están dentro del `network` de RIP en R2 (son redes conectadas), así que RIP las anuncia normalmente con 1 salto. LAN1 entra a RIP por `redistribute eigrp 100 metric 2`, así que llega con la semilla de 2.

**66 → c.** La semilla debe ser peor que cualquier ruta interna, para que el router nunca prefiera un camino externo cuando existe uno interno. Por eso 281 856 es mayor que cualquier ruta Gigabit interna. La DA externa (170) no la cambia la semilla.