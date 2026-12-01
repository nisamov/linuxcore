# Teoría `nftables`

## Arquitectura básica

A diferencia de `iptables`, donde existen tablas y cadenas predefinidas, en `nftables` se construye la estructura dentro de una tabla. La jerarquía principal es la siguiente:

* Una **tabla** agrupa las cadenas y las reglas de una familia de protocolos.
* Una **cadena** organiza las reglas y puede estar asociada a un punto de control del kernel.
* Una **regla** define las condiciones que debe cumplir un paquete y la acción que se aplica.

Las familias de tablas más habituales son:

- `ip`: tráfico IPv4.
- `ip6`: tráfico IPv6.
- `inet`: IPv4 e IPv6 en la misma tabla. Es la opción recomendada para la mayoría de reglas que deben aplicarse a ambas versiones del protocolo.
- `arp`: resolución de direcciones mediante ARP.
- `bridge`: tráfico que atraviesa una interfaz de puente a nivel de enlace.

Las cadenas se dividen en dos tipos:

- **Cadenas base**: están conectadas directamente a un *hook* del flujo de paquetes del kernel.
- **Cadenas regulares**: no tienen *hook*. Organizan reglas reutilizables a las que se puede llegar mediante `jump` o `goto` desde otra cadena.

## Recorrido de un paquete

Un paquete pasa por distintos puntos de control, llamados *hooks*, según su origen y destino:

- `ingress`: justo al entrar por una interfaz de red. Permite aplicar reglas antes de las fases habituales de encaminamiento.
- `prerouting`: después de recibir el paquete y antes de decidir si el destino es local o requiere reenvío. Es habitual realizar DNAT en este punto.
- `input`: el paquete tiene como destino final el propio servidor.
- `forward`: el paquete atraviesa el servidor hacia otro destino. Por ejemplo, puede pertenecer a una máquina virtual o a un contenedor.
- `output`: el paquete se origina en el propio servidor y se dirige a otro equipo.
- `postrouting`: justo antes de que el paquete salga por una interfaz. Es habitual aplicar SNAT o masquerading en este punto.

### Evaluación de reglas

Las reglas de una cadena se evalúan de arriba abajo. Una coincidencia con un veredicto terminal puede detener el procesamiento del paquete:

- `accept`: permite continuar con el paquete.
- `drop`: descarta el paquete sin enviar una respuesta.
- `reject`: descarta el paquete y envía una respuesta de rechazo cuando el protocolo permite hacerlo.

Acciones como `counter` o `log` no terminan la evaluación por sí mismas. El paquete continúa hasta encontrar un veredicto terminal o hasta llegar al final de la cadena.

Si el paquete llega al final de una cadena base sin una coincidencia terminal, se aplica su política predeterminada, expresada mediante `policy accept` o `policy drop`.

## Estado de las conexiones

La expresión `ct state` permite reconocer la relación entre un paquete y una conexión ya conocida:

- `established`: la conexión ya fue iniciada y aprobada.
- `related`: el paquete pertenece a una conexión secundaria asociada con otra, como los errores o canales secundarios de determinados protocolos.
- `new`: el paquete inicia una nueva conexión.
- `invalid`: el paquete no puede asociarse a una conexión válida conocida.

Las reglas de conexión establecida y relacionada pueden colocarse al principio de una cadena base para evitar evaluar el resto de reglas en el tráfico legítimo que ya forma parte de una sesión. Los paquetes en estado `invalid` deben descartarse si no existe una razón concreta para permitirlos.

## Ejemplo básico de configuración

El siguiente ejemplo aplica una política restrictiva al tráfico dirigido al servidor. Antes de cargarlo en una máquina real, debe revisarse la conectividad disponible y comprobarse que el acceso por SSH continúa funcionando.

> **Advertencia:** cargar una cadena `input` con `policy drop` puede desconectar una sesión SSH si no existe una regla que permita el puerto 22 desde la ubicación de administración. También puede bloquear IPv4 o IPv6 si faltan reglas esenciales de control.

El código puede guardarse en un archivo con permisos administradores y cargarse con:

```bash
nft -f /ruta/al/archivo.nft
```

Este comando altera directamente las reglas activas del sistema y necesita permisos de administrador. La persistencia de las reglas depende del gestor de arranque o del servicio de la distribución utilizada.

```nftables
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;

        # Permitir el tráfico asociado a conexiones ya aprobadas.
        ct state established,related accept

        # Descarta paquetes que no pertenecen a una conexión válida.
        ct state invalid drop

        # Permitir el tráfico interno del sistema.
        iifname "lo" accept

        # Permitir mensajes ICMP esenciales en IPv4.
        icmp type echo-request accept

        # Permitir mensajes ICMPv6 esenciales para el funcionamiento de IPv6.
        icmpv6 type {
            destination-unreachable,
            packet-too-big,
            time-exceeded,
            parameter-problem,
            echo-request,
            echo-reply
        } accept

        # Permitir Neighbor Discovery Protocol en paquetes procedentes de la red local.
        icmpv6 type {
            nd-neighbor-solicit,
            nd-neighbor-advert,
            nd-router-solicit,
            nd-router-advert
        } ip6 hoplimit 255 accept

        # Permitir acceso SSH por el puerto TCP 22.
        tcp dport 22 accept

        # Para restringir SSH a una dirección IPv4 concreta:
        # ip saddr 192.0.2.50 tcp dport 22 accept

        # Registrar una muestra de paquetes rechazados antes de la política drop:
        # limit rate 5/minute log prefix "[NFT-INPUT-DROP]: "
    }

    chain forward {
        type filter hook forward priority 0; policy drop;

        # Permitir respuestas asociadas a conexiones iniciadas desde este servidor.
        ct state established,related accept

        # Los paquetes sin estado válido no deben reenviarse.
        ct state invalid drop

        # Permitir que contenedores accedan a servicios web concretos.
        iifname { "docker0", "br-*" } tcp dport { 80, 81, 443, 8008 } accept

        # Permitir DNS para contenedores si necesitan resolver nombres:
        # iifname { "docker0", "br-*" } meta l4proto { tcp, udp } th dport 53 accept

        # Permitir comunicación entre redes privadas usadas por contenedores.
        ip saddr 172.16.0.0/12 ip daddr 172.16.0.0/12 accept
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

Al modificar el archivo real, evita incluir la política `drop` hasta haber probado todas las dependencias del servicio. DNS, DHCP, NTP y servicios de gestión pueden necesitar excepciones dependiendo de la configuración del equipo.

## Diferencias clave de sintaxis

| Concepto | Sintaxis | Diferencia y uso |
| --- | --- | --- |
| `iif` frente a `iifname` | `iifname "lo"` o `iifname { "docker0", "br-*" }` | `iifname` compara el nombre textual de la interfaz y permite comodines. Es útil para interfaces dinámicas, como los puentes creados por contenedores. |
| `drop` frente a `reject` | `tcp dport 23 drop` o `tcp dport 23 reject` | `drop` descarta el paquete sin respuesta. `reject` devuelve una respuesta de rechazo adecuada al protocolo y puede ser preferible en redes administradas internamente. |
| Conjuntos anónimos | `{ 80, 443, 8008 }` | Agrupan varios valores dentro de una regla. Si se reutilizan en varias reglas, conviene definir un conjunto nombrado. |
| `meta l4proto` | `meta l4proto { tcp, udp } th dport 53` | Permite aplicar una regla a múltiples protocolos de transporte sin duplicar la expresión. |

## Conjuntos nombrados

Un conjunto nombrado permite reutilizar valores y puede modificarse sin repetir su definición en todas las reglas:

```nftables
set administradores {
    type ipv4_addr
    flags interval
    elements = { 192.0.2.0/24 }
}
```

Ejemplo de uso dentro de una cadena:

```nftables
ip saddr @administradores tcp dport 22 accept
```

No se debe sustituir el rango de documentación `192.0.2.0/24` por una red real sin comprobar que contiene únicamente las direcciones que necesitan acceso administrativo.
