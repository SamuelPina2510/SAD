# Respuestas · Práctica 2 · Bodegas Atlántico

> Rellena este fichero en tu ordenador. Va en la entrega (`./lab.sh entregar`) y en la defensa te pueden preguntar por él.

## Bloque A · Piensa como un atacante (nmap)

Desde la calle: `./lab.sh cliente` y dentro `nmap -Pn -p 22,80,443,5432,8080 198.51.100.254`. Pega la salida:

```text
root@cliente:/# nmap -Pn -p 22,80,443,5432,8080 198.51.100.254
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-02 10:49 UTC
Nmap scan report for sad-p2-fw.sad-p2_calle (198.51.100.254)
Host is up (0.000030s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   open     http
443/tcp  open     https
5432/tcp filtered postgresql
8080/tcp filtered http-proxy
MAC Address: EE:77:22:D6:91:A7 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.39 seconds

```

## Bloque A · El contador

Después de `./lab.sh comprobar`, mira `./lab.sh ver`. ¿Cuántos paquetes lleva el contador de A6? ¿Quién los ha mandado?

>

## Bloque B · La prueba del cifrado

En el firewall (`./lab.sh fw`): `tcpdump -ni wan host 198.51.100.62 -c 6`. Mientras, en otra terminal, el comercial
(`./lab.sh comercial`) hace `curl http://172.16.10.20:8080`. Pega lo que sale en el firewall:

```text
root@fw:/# tcpdump -ni wan host 198.51.100.62 -c 6
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wan, link-type EN10MB (Ethernet), snapshot length 262144 bytes
11:58:56.240435 IP 198.51.100.62.38281 > 198.51.100.254.51820: UDP, length 32
11:59:01.358317 ARP, Request who-has 198.51.100.254 tell 198.51.100.62, length 28
11:59:01.358327 ARP, Reply 198.51.100.254 is-at f2:0f:fa:5c:35:00, length 28
11:59:21.326529 IP 198.51.100.62.38281 > 198.51.100.254.51820: UDP, length 32
11:59:46.415421 IP 198.51.100.62.38281 > 198.51.100.254.51820: UDP, length 32
11:59:51.535415 ARP, Request who-has 198.51.100.254 tell 198.51.100.62, length 28
6 packets captured
7 packets received by filter
0 packets dropped by kernel

```

En dos líneas: ¿qué se ve por la calle y qué NO se ve?

>

## Bloque C · Para la defensa (C4)

Del **mismo ataque** (la inyección a la web): ¿qué ve el vigilante de la red (el IDS) y qué ve el portero de la web? ¿Por
qué hacen falta los dos?
Suricata analiza el tráfico de red en la interfaz wan (antes del DNAT, viendo paquetes/flujos a nivel de red/transporte como escaneos o SYN al puerto 22), mientras que el WAF inspecciona el contenido de las peticiones HTTP/aplicación que pasan por el puerto 80 (detectando cargas útiles web como inyecciones SQL y devolviendo 403 cuando supera el umbral); ambos son necesarios porque la red y la capa web revelan amenazas distintas.
>

## Bloque D · La nota del servidor (D0 y D4)

Nota del análisis **antes** de bastionar (D0):

>

Nota **después** (D4). ¿Por qué no llega a 100? ¿Significa que el servidor sigue inseguro? Comenta un aviso que siga saliendo.
▶ El inspector revisa el servidor de reservas (tarda un minuto)…
Nota del servidor (hardening index): 63 / 100
Sugerencias de lo que se toca en el bloque D (SSH, Nginx):
  HTTP-6710 · Add HTTPS to nginx virtual hosts for enhanced protection of sensitive data and privacy
  SSH-7408 · Consider hardening SSH configuration · AllowTcpForwarding (set YES to NO)
  SSH-7408 · Consider hardening SSH configuration · ClientAliveCountMax (set 3 to 2)
  SSH-7408 · Consider hardening SSH configuration · LogLevel (set INFO to VERBOSE)
  SSH-7408 · Consider hardening SSH configuration · MaxSessions (set 10 to 2)
  SSH-7408 · Consider hardening SSH configuration · Port (set 22 to )
  SSH-7408 · Consider hardening SSH configuration · TCPKeepAlive (set YES to NO)
  SSH-7408 · Consider hardening SSH configuration · AllowAgentForwarding (set YES to NO)
(en total: 47 sugerencias; todas en /var/log/lynis-report.dat)

>
