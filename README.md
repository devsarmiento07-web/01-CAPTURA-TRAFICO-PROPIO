<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1d4ed8,100:06b6d4&height=150&section=header&text=Proyecto%201%3A%20Tr%C3%A1fico%20Propio&fontSize=36&fontColor=ffffff&fontAlignY=40&desc=Wireshark%20SOC%20Labs%20%7C%20DNS%2C%20HTTP%2C%20TLS%20y%20Endpoints&descAlignY=65&descSize=15" alt="Proyecto 1 Banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Herramienta-Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Protocolos-DNS%20%7C%20HTTP%20%7C%20TLS-0EA5E9?style=for-the-badge" alt="Protocolos" />
  <img src="https://img.shields.io/badge/Nivel-B%C3%A1sico%20(SOC%20L1)-10B981?style=for-the-badge" alt="Nivel Básico" />
</p>

---

## 🎯 Objetivo

Capturar tráfico de red real desde mi computadora con **Wireshark** y analizar protocolos fundamentales (**DNS**, **HTTP** y **TLS**) junto con las direcciones IP contactadas, para ganar práctica leyendo paquetes como en un análisis inicial de SOC Nivel 1.

> **Nota de privacidad:** el archivo `.pcapng` original se mantuvo en local (excluido con `.gitignore`) para no exponer tráfico personal de mi red.

---

## 🧭 Qué hice

1. **Captura:** registré unos minutos de navegación normal sobre mi interfaz activa (`en0`) abriendo sitios HTTPS y un sitio HTTP sin cifrar (`http://neverssl.com`).
2. **Análisis DNS:** filtré consultas y respuestas para ver qué dominios resolvió mi equipo y qué direcciones IPv4 devolvió el servidor DNS.
3. **Análisis HTTP:** revisé tráfico en texto plano para identificar encabezados (`Host`, `User-Agent`) y códigos de respuesta.
4. **Análisis TLS:** inspeccioné paquetes `Client Hello` para ver los dominios destino (SNI) y la versión de TLS negociada.
5. **Revisión de Endpoints:** listé las direcciones IP con más tráfico en `Statistics > Endpoints > IPv4` para identificar los destinos principales.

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

### 1. DNS (dominios resueltos)

| Dominio consultado | Alias (`CNAME`) | Dirección IPv4 (`A`) |
|---|---|---|
| `www.wikipedia.org` | `dyna.wikimedia.org` | `195.200.68.224` |
| `[pendiente: dominio 2]` | `[pendiente o N/A]` | `[pendiente]` |
| `[pendiente: dominio 3]` | `[pendiente o N/A]` | `[pendiente]` |
| `[pendiente: dominio 4]` | `[pendiente o N/A]` | `[pendiente]` |
| `[pendiente: dominio 5]` | `[pendiente o N/A]` | `[pendiente]` |

![Análisis DNS - Paquete 5343](screenshots/01-dns.png)
*Respuesta DNS (`0xe297`, paquete 5343 vinculado a la consulta 5338) mostrando la resolución de `www.wikipedia.org` a `195.200.68.224` por UDP puerto 53.*

---

### 2. HTTP (tráfico sin cifrar)

- **Sitio analizado:** `neverssl.com`
- **Método y ruta:** `[pendiente, ej. GET /]`
- **Host:** `[pendiente]`
- **User-Agent:** `[pendiente]`
- **Código de respuesta:** `[pendiente, ej. 200 OK]`

![Tráfico HTTP en texto plano](screenshots/02-http.png)

---

### 3. TLS (tráfico cifrado)

| Dominio (`server_name` / SNI) | Versión de TLS |
|---|---|
| `[pendiente: dominio HTTPS 1]` | `[pendiente, ej. TLS 1.3]` |
| `[pendiente: dominio HTTPS 2]` | `[pendiente]` |
| `[pendiente: dominio HTTPS 3]` | `[pendiente]` |

**Diferencia clave con HTTP:** en HTTP el contenido y las cabeceras viajan en texto plano y cualquiera en la red puede leerlos. En TLS el contenido viaja cifrado, pero desde Wireshark igual se pueden ver las IPs, los puertos y el dominio al que se conecta el cliente mediante el campo `server_name` (SNI).

![Handshake TLS Client Hello](screenshots/03-tls.png)

---

### 4. Endpoints principales (IPv4)

- **IP local analizada:** `192.168.100.143`

| # | IP externa | Paquetes / Bytes | Organización (opcional, `ipinfo.io`) |
|---|---|---|---|
| 1 | `[pendiente]` | `[pendiente]` | `[pendiente]` |
| 2 | `[pendiente]` | `[pendiente]` | `[pendiente]` |
| 3 | `[pendiente]` | `[pendiente]` | `[pendiente]` |
| 4 | `[pendiente]` | `[pendiente]` | `[pendiente]` |
| 5 | `[pendiente]` | `[pendiente]` | `[pendiente]` |

![Tabla de Endpoints IPv4](screenshots/04-endpoints.png)

---

## 🛡️ Conclusión (enfoque SOC Nivel 1)

Este laboratorio me permitió ver en la práctica cómo se relacionan las capas de red (Ethernet, IPv4, UDP/TCP y protocolos de aplicación) y cómo aislar tráfico rápido con display filters. Para un rol de **SOC Analyst Nivel 1**, saber leer resoluciones DNS, distinguir tráfico HTTP en texto plano de conexiones TLS con SNI y revisar los endpoints más activos es la base para hacer triage inicial, detectar conexiones a dominios sospechosos y documentar hallazgos con evidencia clara.
