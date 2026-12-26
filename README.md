<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1d4ed8,100:06b6d4&height=150&section=header&text=Lab%2001%3A%20Traffic%20Analysis&fontSize=38&fontColor=ffffff&fontAlignY=40&desc=Wireshark%20SOC%20Labs%20%7C%20DNS%2C%20HTTP%2C%20TLS%20%26%20Endpoints&descAlignY=65&descSize=15" alt="Lab 01 Banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Protocols-DNS%20%7C%20HTTP%20%7C%20TLS-0EA5E9?style=for-the-badge" alt="Protocols" />
  <img src="https://img.shields.io/badge/Level-Beginner%20(SOC%20L1)-10B981?style=for-the-badge" alt="Beginner SOC L1" />
</p>

<p align="center">
  <a href="#-español">🇪🇸 Español</a> · <a href="#-english">🇺🇸 English</a>
</p>

---

# 🇪🇸 Español

## 🎯 Objetivo

Capturar tráfico de red real desde mi computadora con **Wireshark** y analizar protocolos fundamentales (**DNS**, **HTTP** y **TLS**) junto con las direcciones IP contactadas, para ganar práctica leyendo paquetes como en un análisis inicial de SOC Nivel 1.

> **Nota de privacidad:** el archivo `.pcapng` original se mantuvo en local y no se subió al repositorio, y las direcciones MAC locales se ocultan en las capturas para no exponer datos de mi red.

---

## 🧭 Qué hice

1. **Captura:** registré unos minutos de navegación normal sobre mi interfaz activa (`en0`) abriendo sitios HTTPS y un sitio HTTP sin cifrar (`http://neverssl.com`).
2. **Análisis DNS:** filtré consultas y respuestas para documentar 3 dominios resueltos por mi equipo y las direcciones IPv4 (y alias `CNAME`, cuando corresponde) que devolvió el servidor DNS.
3. **Análisis HTTP:** revisé tráfico en texto plano para identificar encabezados (`Host`, `User-Agent`) y códigos de respuesta.
4. **Análisis TLS:** inspeccioné paquetes `Client Hello` para ver los dominios destino (SNI) y la versión de TLS negociada.
5. **Revisión de Endpoints:** verifiqué en `Statistics > Endpoints > IPv4` el tráfico asociado a mi IP local y a los 3 destinos analizados en DNS y TLS.

---

## 🔍 Filtros usados

| Protocolo / Objetivo | Filtro en Wireshark |
|---|---|
| Consultas y respuestas DNS | `dns` y `dns.a` |
| Tráfico HTTP en texto plano | `http` |
| Inicio de conexiones HTTPS (`Client Hello`) | `tls.handshake.type == 1` |
| Estadísticas de IPs contactadas | `Statistics > Endpoints > IPv4` |

---

## 📊 Hallazgos

### 1. DNS (3 dominios resueltos)

| Dominio consultado | Alias (`CNAME`) | Dirección IPv4 (`A`) |
|---|---|---|
| `www.wikipedia.org` | `dyna.wikimedia.org` | `195.200.68.224` |
| `www.youtube.com` | N/A | `142.251.157.4` *(+ 7 IPs por balanceo de carga)* |
| `github.com` | N/A | `4.228.31.150` |

![Análisis DNS - Wikipedia (Paquete 5343)](screenshots/01-dns.png)
*Respuesta DNS (`0xe297`, paquete 5343 vinculado a la consulta 5338) mostrando la resolución de `www.wikipedia.org` a `195.200.68.224` por UDP puerto 53.*

![Análisis DNS - YouTube (Paquete 10046)](screenshots/01-dns-youtube.png)
*Respuesta DNS (`0x5117`, paquete 10046 vinculado a la consulta 10037) devolviendo 8 registros `A` para `www.youtube.com` empezando por `142.251.157.4`.*

![Análisis DNS - GitHub (Paquete 15172)](screenshots/01-dns-github.png)
*Respuesta DNS (`0xf1b4`, paquete 15172 vinculado a la consulta 15148) resolviendo `github.com` directamente a `4.228.31.150`.*

---

### 2. HTTP (tráfico sin cifrar)

- **Sitio analizado:** `http://neverssl.com/` (`100.20.100.155`, TCP puerto `80`, solicitud en paquete `2716`)
- **Método y ruta:** `GET / HTTP/1.1`
- **Host:** `neverssl.com`
- **User-Agent:** `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) ...` *(Chrome en macOS)*
- **Código de respuesta (paquete `2841`):** `304 Not Modified`
- **Nota:** como el navegador envió cabeceras de caché (`If-None-Match` e `If-Modified-Since`), el servidor respondió `304 Not Modified` indicando que el contenido no cambió y evitó reenviar el cuerpo de la página.

![Tráfico HTTP en texto plano - neverssl.com (Paquete 2716)](screenshots/02-http.png)
*Solicitud HTTP `GET /` en texto plano hacia `neverssl.com` (`100.20.100.155:80`) mostrando cabeceras legibles (`Host`, `User-Agent`, `If-None-Match`) y vínculo a la respuesta `304 Not Modified` en el paquete `2841`.*

---

### 3. TLS (tráfico cifrado)

| Dominio (`server_name` / SNI) | Versión de TLS |
|---|---|
| `github.com` | `TLS 1.3` |
| `www.youtube.com` | `TLS 1.3` |
| `www.wikipedia.org` | `TLS 1.3` |

**Diferencia clave con HTTP:** en HTTP el contenido y las cabeceras viajan en texto plano y cualquiera en la red puede leerlos. En TLS el contenido viaja cifrado, pero desde Wireshark igual se pueden ver las IPs, los puertos y el dominio al que se conecta el cliente mediante el campo `server_name` (SNI).

![Handshake TLS Client Hello - github.com (Paquete 15236)](screenshots/03-tls.png)
*Paquete `Client Hello` (paquete `15236`, TCP puerto `443` hacia `4.228.31.150`) mostrando `Extension: server_name` con `github.com` y soporte de `TLS 1.3` en `supported_versions`.*

---

### 4. Endpoints (IPv4)

- **IP local analizada:** `192.168.100.143` (`16.411` paquetes totales en la captura)
- **Nota:** la tabla siguiente enfoca los 3 endpoints externos correspondientes a los dominios analizados en las secciones de DNS y TLS.

| # | IP externa | Dominio asociado | Paquetes totales |
|---|---|---|---|
| 1 | `142.251.157.4` | `www.youtube.com` | `308` |
| 2 | `4.228.31.150` | `github.com` | `282` |
| 3 | `195.200.68.224` | `www.wikipedia.org` | `210` |

![Tabla de Endpoints IPv4](screenshots/04-endpoints.png)
*Resumen de endpoints IPv4 en Wireshark mostrando la IP local (`192.168.100.143`) y los endpoints externos registrados durante la captura.*

---

## 🛡️ Conclusión (enfoque SOC Nivel 1)

Este laboratorio me permitió ver en la práctica cómo se relacionan las capas de red (Ethernet, IPv4, UDP/TCP y protocolos de aplicación) y cómo aislar tráfico rápido con display filters. Para un rol de **SOC Analyst Nivel 1**, saber leer resoluciones DNS, distinguir tráfico HTTP en texto plano de conexiones TLS con SNI y revisar los endpoints más activos es la base para hacer triage inicial, detectar conexiones a dominios sospechosos y documentar hallazgos con evidencia clara.

---

# 🇺🇸 English

## 🎯 Objective

Capture real network traffic from my own computer using **Wireshark** and analyze core protocols (**DNS**, **HTTP**, and **TLS**) along with contacted IP addresses, building hands-on packet analysis skills for an entry-level **SOC Analyst (L1)** role.

> **Privacy note:** the original `.pcapng` file is kept locally and not uploaded to this repository, and local MAC addresses are redacted in screenshots to avoid exposing personal network details.

---

## 🧭 What I Did

1. **Capture:** recorded a few minutes of regular browsing on my active interface (`en0`), visiting HTTPS sites and an unencrypted HTTP site (`http://neverssl.com`).
2. **DNS Analysis:** filtered queries and responses to document 3 domains resolved by my machine along with their IPv4 addresses (and `CNAME` aliases where present).
3. **HTTP Analysis:** inspected plaintext traffic to identify headers (`Host`, `User-Agent`) and status codes.
4. **TLS Analysis:** inspected `Client Hello` packets to identify destination domains (SNI) and negotiated TLS versions.
5. **Endpoints Review:** checked `Statistics > Endpoints > IPv4` to review traffic for my local host and the 3 external destinations analyzed in DNS and TLS.

---

## 🔍 Display Filters Used

| Protocol / Goal | Wireshark Filter |
|---|---|
| DNS queries and responses | `dns` and `dns.a` |
| Plaintext HTTP traffic | `http` |
| HTTPS handshake start (`Client Hello`) | `tls.handshake.type == 1` |
| Contacted IP statistics | `Statistics > Endpoints > IPv4` |

---

## 📊 Findings

### 1. DNS (3 Resolved Domains)

| Queried Domain | Alias (`CNAME`) | IPv4 Address (`A`) |
|---|---|---|
| `www.wikipedia.org` | `dyna.wikimedia.org` | `195.200.68.224` |
| `www.youtube.com` | N/A | `142.251.157.4` *(+ 7 load-balanced IPs)* |
| `github.com` | N/A | `4.228.31.150` |

![DNS Analysis - Wikipedia (Packet 5343)](screenshots/01-dns.png)
*DNS response (`0xe297`, packet 5343 linked to query 5338) resolving `www.wikipedia.org` to `195.200.68.224` over UDP port 53.*

![DNS Analysis - YouTube (Packet 10046)](screenshots/01-dns-youtube.png)
*DNS response (`0x5117`, packet 10046 linked to query 10037) returning 8 `A` records for `www.youtube.com` starting with `142.251.157.4`.*

![DNS Analysis - GitHub (Packet 15172)](screenshots/01-dns-github.png)
*DNS response (`0xf1b4`, packet 15172 linked to query 15148) resolving `github.com` directly to `4.228.31.150`.*

---

### 2. HTTP (Plaintext Traffic)

- **Target site:** `http://neverssl.com/` (`100.20.100.155`, TCP port `80`, request in packet `2716`)
- **Method & path:** `GET / HTTP/1.1`
- **Host:** `neverssl.com`
- **User-Agent:** `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) ...` *(Chrome on macOS)*
- **Status code (packet `2841`):** `304 Not Modified`
- **Note:** because the browser sent cache headers (`If-None-Match` and `If-Modified-Since`), the server replied `304 Not Modified`, meaning the content had not changed and the response body was not resent.

![Plaintext HTTP Traffic - neverssl.com (Packet 2716)](screenshots/02-http.png)
*Plaintext HTTP `GET /` request to `neverssl.com` (`100.20.100.155:80`) showing readable headers (`Host`, `User-Agent`, `If-None-Match`) and a link to the `304 Not Modified` response in frame `2841`.*

---

### 3. TLS (Encrypted Traffic)

| Domain (`server_name` / SNI) | TLS Version |
|---|---|
| `github.com` | `TLS 1.3` |
| `www.youtube.com` | `TLS 1.3` |
| `www.wikipedia.org` | `TLS 1.3` |

**Key difference vs. HTTP:** in HTTP, headers and payload travel in plaintext and anyone on the network can read them. In TLS, the content is encrypted, but Wireshark still shows IPs, ports, and the destination domain via the `server_name` (SNI) extension.

![TLS Client Hello Handshake - github.com (Packet 15236)](screenshots/03-tls.png)
*`Client Hello` packet (frame `15236`, TCP port `443` to `4.228.31.150`) showing `Extension: server_name` with `github.com` and `TLS 1.3` in `supported_versions`.*

---

### 4. Endpoints (IPv4)

- **Analyzed local IP:** `192.168.100.143` (`16,411` total packets in the capture)
- **Note:** the table below focuses on the 3 external endpoints matching the domains analyzed in the DNS and TLS sections.

| # | External IP | Associated Domain | Total Packets |
|---|---|---|---|
| 1 | `142.251.157.4` | `www.youtube.com` | `308` |
| 2 | `4.228.31.150` | `github.com` | `282` |
| 3 | `195.200.68.224` | `www.wikipedia.org` | `210` |

![IPv4 Endpoints Table](screenshots/04-endpoints.png)
*Wireshark IPv4 Endpoints summary showing the local host (`192.168.100.143`) and external endpoints recorded during the capture.*

---

## 🛡️ Conclusion (SOC Level 1 Perspective)

This lab helped me see how network layers work together in practice (Ethernet, IPv4, UDP/TCP, and application protocols) and how to isolate traffic quickly using display filters. For a **SOC Analyst Level 1** role, reading DNS resolutions, telling plaintext HTTP apart from TLS with SNI, and reviewing top endpoints are core skills for initial alert triage, spotting suspicious domains, and documenting clear evidence.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:1d4ed8,100:0f172a&height=80&section=footer" alt="Footer" />
</p>
