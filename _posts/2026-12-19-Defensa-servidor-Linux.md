---
layout: post
title: "Defender un servidor Linux: del hardening a un script que une los logs de cinco defensas"
date: 2026-12-19 10:00:00 +0100
categories: [Blue Team, Sistemas]
tags: [Hardening, Lynis, SSH, Fail2ban, iptables, Suricata, IDS, Python, Linux, Blue Team]
destacado:
  Blue Team: 4
description: "Un servidor Linux con siete puertos abiertos: lo audito con Lynis, lo endurezco, escribo reglas de Suricata y correlaciono los logs de cinco defensas en una puntuación por IP. Y la parte más útil: una regla drop que no bloqueaba, doce CVE críticas que ya estaban corregidas y un usuario SSH capaz de engañar a mi propio script."
image:
  path: /assets/img/posts/covers/Defensa-servidor-Linux.webp
  alt: "Defender un servidor Linux — Hardening, detección y correlación de logs"
---

En el [pentest de una red desde cero](/posts/Pentest-laboratorio-red/) me tocó atacar. Este es el laboratorio contrario, también del máster: un servidor Ubuntu 22.04 con SSH, web, DNS, FTP y Samba a la vista, y el encargo de **defenderlo**.

Instalar defensas es la parte fácil. Lo interesante vino después, al comprobar si hacían lo que yo creía. **Tres veces la respuesta fue que no**, y esas tres son las que más me han enseñado.

> Laboratorio aislado con contenedores en mi propio equipo: los ataques van contra mi propio servidor. He anonimizado usuarios y nombres de equipo. Las IP `172.x` son de redes internas de Docker.
{: .prompt-info }

---

## Punto de partida: medir antes de tocar

Antes de cambiar nada, una auditoría con **Lynis**: 244 pruebas, un índice de *hardening* de **58 sobre 100**, 2 avisos y 54 sugerencias.

![Resultado inicial de Lynis](/assets/img/posts/defensa-servidor-linux/01-lynis-inicial.webp){: .shadow }
_La foto inicial: sin ella no hay forma de saber si algo mejora_

El aviso importante eran paquetes con vulnerabilidades conocidas, y se resolvió actualizando el sistema. El resto es trabajo por capas.

---

## Endurecer: menos puertas y mejor cerradas

**SSH** es la puerta principal, así que fue lo primero:

- Sin acceso directo de `root`, sin túneles ni X11, y 3 intentos por conexión.
- Solo entran los usuarios de un grupo concreto (`AllowGroups`).
- **Sin contraseñas:** solo clave pública, y la clave privada protegida con *passphrase*. Contra esto, la fuerza bruta no tiene nada que adivinar.
- `LogLevel VERBOSE`, porque lo que no se registra no se puede investigar.

![Lynis sobre SSH, antes y después](/assets/img/posts/defensa-servidor-linux/02-ssh-antes-despues.webp){: .shadow }

El **cortafuegos** pasó a denegar todo por defecto y abrir solo lo necesario. De siete puertos abiertos quedaron tres:

![Escaneo con nmap antes y después del cortafuegos](/assets/img/posts/defensa-servidor-linux/03-nmap-antes-despues.webp){: .shadow }
_Escanear los 65.535 puertos pasó de 1,8 a 90 segundos: descartar en silencio también le cuesta tiempo al atacante_

Un detalle que me gusta: SSH escucha en el 4004, así que **nadie legítimo llama al 22**. En vez de ignorarlo, ese puerto registra y rechaza cada intento. Es una alarma casi gratis y con muy pocos falsos positivos.

---

## Detectar y frenar

| Prueba que lancé | Defensa | Resultado | MITRE |
|---|---|---|---|
| Escaneo de puertos con nmap | Suricata | Alerta al superar 20 SYN en 10 s | T1046 |
| Conexión al puerto 22 | iptables | Registrada y rechazada | T1046 |
| Inicios de sesión SSH fallidos | fail2ban | IP bloqueada 5 minutos al tercer fallo | T1110 |
| 200 peticiones web de golpe | mod_evasive | 170 rechazadas con un 403 | T1499 |
| Cambios en `/etc/ssh` | inotify | Cada modificación, con fecha y hora | T1556 |

![fail2ban bloqueando la IP tras tres fallos](/assets/img/posts/defensa-servidor-linux/04-fail2ban.webp){: .shadow }
_Tres «Found» y un «Ban»_

La regla de Suricata para el escaneo:

```text
alert tcp 172.17.0.1 any -> 172.17.0.2 any ( \
    msg:"Posible escaneo de puertos TCP detectado"; flags:S; \
    threshold: type threshold, track by_src, count 20, seconds 10; \
    sid:1000001; rev:1;)
```

![Alertas de Suricata durante el escaneo](/assets/img/posts/defensa-servidor-linux/05-suricata-escaneo.webp){: .shadow }

---

## Unir las piezas: un guardián de logs

Cada herramienta ve solo su trozo. fail2ban no sabe que la IP que falla en SSH acaba de escanear los puertos, y Suricata no sabe que luego atacó la web. Para verlo junto, el laboratorio termina con `guardian.py`, un script en Python que lee los logs de las cinco defensas, agrupa los eventos por IP y los puntúa:

```python
def puntuar(tipos):
    """Gravedad x recurrencia (logarítmica) y un multiplicador por fases correlacionadas."""
    base = sum(g * (1 + math.log2(n)) for n, g, _ in tipos.values())
    vistas = {f for _, _, f in tipos.values()}
    fases = [f for f in ("reconocimiento", "acceso", "explotación") if f in vistas]
    factor = {1: 1.0, 2: 1.5}.get(len(fases), 2.0)
    ...
```

Hay dos decisiones detrás de esa fórmula:

- **El logaritmo** evita que gane el más ruidoso. 216 alertas de un mismo escaneo no son 216 veces más graves que una.
- **El multiplicador por fases** es la correlación: una IP que reconoce, intenta entrar y además ataca la web es una intrusión en marcha, no tres sustos sueltos.

![Informe del guardián con la IP bloqueada](/assets/img/posts/defensa-servidor-linux/06-guardian.webp){: .shadow }
_Nueve tipos de evento, tres fases y una sola conclusión. Con `--aplicar`, la IP queda bloqueada en el cortafuegos_

---

## Lo que no funcionaba como yo creía

Con todo en verde, monté un segundo laboratorio para poner a prueba mis propias conclusiones.

### 1. La regla `drop` no bloqueaba nada

Tenía una regla `drop` contra las ráfagas de peticiones web. Suricata la cargaba sin errores y saltaba. Pero, escuchando con `-i eth0`, Suricata es un **IDS**: ve una copia del tráfico y no puede parar el original. El propio log lo dice, si sabes leerlo:

```text
[wDrop] [**] [1:1000002:1] Posible ataque Brute Force/DoS HTTP detectado
```

`wDrop` es *would drop*: **lo habría descartado**. De 200 peticiones, pasaron las 200.

Para bloquear, el tráfico tiene que atravesar Suricata (modo IPS, con NFQUEUE). Y ni así bastaba, porque `type threshold` solo actúa una vez por cada 20 coincidencias. Con `type both` actúa durante el resto de la ventana:

| Configuración | Peticiones que pasan, de cada 100 |
|---|---|
| IDS (`-i eth0`) + `drop` | 100 |
| IPS + `drop` con `type threshold` | 96–99 |
| IPS + `drop` con `type both` | **4–6** |

Además, mis reglas para ApacheBench y para gobuster tenían **la misma condición**, así que saltaban las dos con cualquiera de las herramientas. Las reescribí para que cada una mire lo que le toca:

```text
alert http any any -> $HOME_NET any ( \
    msg:"Web: herramienta gobuster"; flow:established,to_server; \
    http.user_agent; content:"gobuster"; startswith; \
    threshold: type both, track by_src, count 20, seconds 10; \
    sid:1000013; rev:1;)

alert http $HOME_NET any -> any any ( \
    msg:"Web: rafaga de 404, posible busqueda de directorios"; \
    flow:established,to_client; http.stat_code; content:"404"; \
    threshold: type both, track by_dst, count 20, seconds 10; \
    sid:1000014; rev:1;)
```

La segunda es la buena. El *user agent* se cambia con una opción; **la ráfaga de errores 404, no**. Con gobuster disfrazado de navegador, la primera calla y la segunda salta.

### 2. Doce CVE críticas que ya estaban corregidas

El escáner de vulnerabilidades de nmap encontró Apache 2.4.52 y una lista enorme de fallos, **doce CVE con un 9,8 de gravedad**. `apt upgrade` decía que no había nada que actualizar. ¿Servidor vulnerable sin solución?

No. El script `vulners` **solo compara el número de versión**, y Ubuntu no lo cambia: aplica los parches de seguridad sobre la misma 2.4.52. El registro de cambios del paquete (`apt changelog apache2`) lo aclara:

| CVE (todas con 9,8) | Corregida en el paquete | Fecha |
|---|---|---|
| CVE-2022-22720, CVE-2022-23943 | `2.4.52-1ubuntu2` | marzo de 2022 |
| CVE-2022-31813 | `2.4.52-1ubuntu4.1` | junio de 2022 |
| CVE-2023-25690 | `2.4.52-1ubuntu4.4` | marzo de 2023 |
| CVE-2024-38474, CVE-2024-38476 | `2.4.52-1ubuntu4.10` | julio de 2024 |
| CVE-2026-28780 | `2.4.52-1ubuntu4.20` | mayo de 2026 |
| CVE-2026-29167, CVE-2026-44631 | `2.4.52-1ubuntu4.23` | julio de 2026 |
| CVE-2026-56154, CVE-2026-57941, CVE-2026-59797 | `2.4.52-1ubuntu4.24` | octubre de 2026 |

Mi servidor tenía la `ubuntu4.29`, de diciembre: **las doce estaban cerradas**. También probé a pasar a Apache 2.4.71 con un repositorio de terceros y la lista se redujo mucho, pero a cambio de depender de otro mantenedor. En un servidor real me quedaría con el paquete de Ubuntu.

Un escáner por versiones da **hipótesis, no hallazgos**. Por la misma razón, ocultar la versión con `ServerTokens Prod` está bien para no dar pistas, pero no corrige nada.

### 3. Un nombre de usuario que engañaba al guardián

Este es mi favorito, porque el fallo estaba en mi propia herramienta. El guardián buscaba los usuarios inexistentes así:

```python
r"Invalid user \S+ from " + IP
```

El nombre de usuario lo elige el atacante. ¿Y si intenta entrar como `x from 198.51.100.7`? El log real queda así:

```text
sshd[94]: Invalid user x from 198.51.100.7 from 172.21.0.2 port 49944
```

La expresión se quedaba con la **primera** IP: la inventada. Las consecuencias eran dos:

- El guardián **acusaba a una IP inocente**.
- Con `x from 127.0.0.1`, la IP caía en la lista blanca y ese aviso **desaparecía del informe**.

Es una **inyección de logs**. El arreglo consiste en anclar la expresión al formato completo de la línea, de modo que solo valga la IP que escribe el propio `sshd` al final:

```python
r"sshd\[\d+\]: Invalid user .* from " + IP + r" port \d+$"
```

| Avisos de «usuario inexistente» (cinco intentos desde una IP) | Antes | Después |
|---|---|---|
| Atribuidos al atacante | 1 | **5** |
| Atribuidos a una IP inocente | 2 | 0 |
| Desaparecidos por la lista blanca | 2 | 0 |

---

## Lo que haría distinto

- **Bloqueos con caducidad.** fail2ban libera la IP a los 5 minutos; el guardián la bloquea para siempre. Y detrás de una IP puede haber una oficina entera, así que `--aplicar` necesita cuidado.
- **Una ventana de tiempo.** El script suma todo el log. Un fallo de hoy y otro de hace tres meses no deberían contar igual.
- **Una auditoría final.** Guardé el 58 inicial, pero no el índice de después. Medir solo el principio es medir a medias.
- **Enviar los logs fuera.** Si alguien se hace con el servidor, también se hace con sus logs. En mi [SOC con Wazuh](/posts/SOCWazuh/) ese problema ya está resuelto: se guardan en otra máquina.

---

## Lo que me llevo

- **Una defensa sin probar es una suposición.** «Carga sin errores» y «bloquea» son cosas distintas; solo se sabe atacándola.
- **Detecta comportamientos, no nombres.** El *user agent* miente; la ráfaga de 404, no.
- **Los logs los escribe, en parte, el atacante.** Cualquier herramienta que los lea tiene que tratarlos como entrada no fiable.
