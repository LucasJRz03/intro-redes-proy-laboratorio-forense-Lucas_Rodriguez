# Proyecto: Diagnóstico Forense (TUDA - UNTDF)

**Materia:** Introducción a las Redes.

**Alumno:** Lucas Rodríguez.

_UPDATE:_ 
**Requisitos Previos:**
-  Contar con el ambiente de dos Máquinas Virtuales Linux configuradas en modo Bridge (red
interna funcional).
- Disponer de los scripts srv_shell.py (ejecutándose en la VM 1) y cli_shell.py (ejecutándose
en la VM 2) desarrollados en clases anteriores.

**Intrucciones de Laboratorio:** Para iniciar el diagnóstico, abran una terminal secundaria en cualquiera de las dos VM y ejecuten el
siguiente comando para capturar el tráfico crudo orientado al puerto del servicio:
- ` sudo tcpdump -i any port 5000 -X -vv -l | tee captura_shell.txt`

_Nota: en mi caso utilice `sudo tcpdump -i any port 5000 -w capturas_shell.pcap` para utilizarlo en wireshark directamente._ 

## Estación 1: Auditoría de Seguridad e Intercepción de Tráfico ( Sniffing )
El módulo de autenticación desarrollado en la Fase I procesa las credenciales de acceso de los
usuarios.

1. Realicen un inicio de sesión exitoso desde el script cliente.
2. Analicen la salida en texto plano (columna derecha del comando tcpdump).
3. **Preguntas de investigación:**
- ¿Es posible identificar el usuario y la contraseña tipeados? Justifiquen observando la salida de la captura.
- Expliquen el riesgo técnico que esto representa en entornos de producción y propongan qué mecanismos de la capa de aplicación o transporte mitigan este problema.

**Respuesta** Si, se puede ver el usuario y la contraseña de usuario en texto plano.  
### Mensaje de entrada

### Le pide al usuario su nombre.

<p align="center">
 <img src="capturas/intro.png" width="400" alt="mensaje de entrada">
</p>

### Se muestra el nombre de usuario 

<p align="center">
 <img src="capturas/nombreusuario.png" width="400" alt="nombre del usuario">
</p>

### Le pide su contraseña

<p align="center">
 <img src="capturas/pedirContra.png" width="400" alt="contraseña del usuario">
</p>

### Se muestra la contraseña del usuario

<p align="center">
 <img src="capturas/contraUsuario.png" width="400" alt="contraseña del usuario">
</p>

**Riesgo:** El riesgo es que podes ver datos sensibles como la contraseña del usuario, ya que se envían como texto plano. Así que cualquiera podría capturar el tráfico y robar accesos sin que el cliente o el servidor se den cuenta. Cualquiera con un poco de conocimiento y uso de IA podría hacer Sniffing.

**Solución:** Usar cifrado de extremo a extremo envolviendo el socket con TLS. Así el atacante vería datos cifrados nomas. 

____

## Estación 2: Análisis del Three-Way Handshake y Parámetros del Header TCP.
TCP es un protocolo orientado a la conexión que negocia sus capacidades antes del envío de datos.
1. Cierren la sesión existente (exit) y vuelvan a ejecutar el cliente para iniciar una nueva
conexión.
2. Localicen los tres primeros paquetes capturados correspondientes al saludo de tres vías
(paquetes con banderas `[S]` para SYN, `[S.]` para SYN-ACK, y `[.]` para ACK).
3. **Preguntas de investigación:**
- Identifiquen el valor del campo `MSS (Maximun Segment Size)` negociado en los paquetes SYN. ¿Qué indica técnicamente este valor y qué relación matemática tiene con la MTU de su interfaz de red? 
- Identifiquen el valor del campo `Window Size (win)` inicial provisto por el receptor. ¿Cuál es su función en el control de flujo? 

## Captura:

<p align="center">
 <img src="capturas/estacion2-datos.png" width="600" alt="captura de la estación 2">
</p>

**MSS:** Tiene un valor de MSS (Maximum Segment Size) es de 1460. El MSS indica la cantidad máxima de datos que esta dispuesta a recibir la interfaz en un sólo segmento TCP (excluyendo cualquier tipo de header). La MTU (Maximum Transmission Unit) tiene atado a él a MSS, la relación matemática exacta es de MSS = MTU - (Header`IP` + Header`TCP`). 
Ya que la MTU estándar de una interfaz (Ethernet) es de 1500 bytes y los encabezados estándar de IPv4 y TCP ocupan 20 bytes, la ecuación es 1500 - (20 + 20) = 1460. 

**Win:** El campo win en wireshark tiene un valor de win=64240 cuando empieza con el cliente, luego el servidor responde con un win=65160. Este parámetro es el núcleo de control del flujo TCP. Le comunica a la otra máquina cuántos bytes puede recibir y almacenar temporalmente antes de saturarse.  

____

## Estación 3: saturación de Buffers y Fragmentación.
El comando cat implementado lee archivos del sistema y los transmite a través del socket TCP
utilizando un buffer de recepción estándar.
1.  En el servidor, generen un archivo de texto de gran tamaño ejecutando el siguiente comando
en la terminal nativa:
 - `base64 /dev/urandom |head -c 50000 > archivo_grande.txt`

Desde el cliente del shell remoto, soliciten la lectura del archivo: cat archivo_grande.txt.
- Observen el comportamiento de las ráfagas de paquetes en tcpdump. 
- **Preguntas de investigación:** 
1.  Al ejecutar un único comando cat, ¿cuántos segmentos TCP se dispararon en la red? ¿Por
qué la salida no viajó en un solo paquete? _nota: en tcpdump es [P.] y en wireshark [PSH, ACK]_
2.  Observen el comportamiento dinámico del parámetro win (Window Size) del cliente a
medida que ingresan los datos. ¿Se mantiene fijo o varía? Expliquen cómo opera el buffer
del sistema operativo en este escenario.

**1.Respuesta:** La salida se divide en varios paquetes con las flags [PSH, ACK] y [ACK] (18 en total). Pero viendo mejor el tráfico, el contenido del archivo_grande.txt, se fragmentó en 9 segmentos, mientras que los restantes son segmentos de recibo de la capa de transporte. De una forma más simple, explicada con peras:
- CASO La (VM1) es un verdulero mayorista. Tiene un camión cargado con 50.000 peras (archivo_grande_txt). El (VM2) es el cliente, está a una cuadra con una caja en manos (el buffer de recepción).
La idea es que para pasarle la mercadería, el verdulero se las va a tirar.
- El Paquete de datos `[PSH, ACK]`: el verdulero agarra una caja, le mete 1460 de peras (el MSS máximo que puede tener la caja) y se la tira al cliente (vm2). Este sería el paquete con datos reales. 
- El recibo `[ACK]`: Ahora de parte del cliente, ataja la caja que le tira el verdulero y se pone a acomodar las peras en su caja personal. Pero el verdulero no le ve bien porque está chicato, así que no sabe si agarro la caja o qué, si él verdulero le empieza a tirar más cajas sin parar, al cliente se le van a caer (perdida de paquetes). 
- Entonces para evitar esto, el cliente le tira un pedazo de papel escrito con "tengo la 1ra caja, tirame la 2da" y así se evita una situación... ¿conflictiva?.

**2.Respuesta:** No, van cambiando, se achican o aumentan durante la ráfaga de paquetes. Explicando cómo opera el buffer, pero de nuevo con la analogía del verdulero. El Buffer: La compu tiene una memoria temporal donde ataja las cosas antes de procesarlas (la caja del cliente).
- El parámetro `win`(es como anotar "me queda x espacio en la caja" en el papel para el verdulero), ese número es el parámetro win (Window Size).

**Por qué sube y baja el número?**
1. El problema es el verdulero, le tira cajas de peras rapidísimo al cliente, una detrás de la otra. Entonces el programa (el comando `cat`) tiene que ir agarrando esas peras de la caja y mostrarlas en la pantalla, pero es medio lento. 
2. Se llena la caja (el `win` baja): El verdulero se calma un poco y ahí el cliente puede procesar algunas peras para sacarlas de la caja. Ahí le manda el recibo diciendo "che, ahora tengo más espacio" y de nuevo el verdulero se motiva tirandole muchas peras.

<p align="center">
 <img src="capturas/estacion3.png" width="700" alt="captura de la estacion 3">
</p>

_En resumen: El parámetro `win` varía todo el tiempo porque es un freno de mano automático. Sirve para que el servidor nunca mande más información de la que puede procesar tu compu. Baja cuando te quedas sin memoria temporal (`buffer`), y sube de nuevo cuando el sistema hace espacio._







