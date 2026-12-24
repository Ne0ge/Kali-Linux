# Proyecto 09 - Análisis de TCP y HTTPS con Wireshark

## 1. Descripción

Este proyecto documenta una práctica de análisis de tráfico TCP y HTTPS utilizando Wireshark en un entorno virtualizado con Kali Linux.

Durante el laboratorio se observó el establecimiento de una conexión TCP y el intercambio de mensajes TLS 1.3.

El objetivo fue comprender cómo se establecen las conexiones de red y cómo se protege la información durante las comunicaciones HTTPS.

---

## 2. Objetivo general

Analizar el establecimiento de conexiones TCP y la comunicación cifrada mediante TLS utilizando Wireshark.

### Objetivos específicos

- Capturar tráfico de red.
- Identificar el protocolo TCP.
- Reconocer el proceso Three-Way Handshake.
- Analizar los mensajes SYN, SYN-ACK y ACK.
- Identificar tráfico TLS.
- Comprender el funcionamiento básico de HTTPS.
- Reconocer la importancia del cifrado.
- Documentar resultados sin exponer información sensible.

---

## 3. Entorno del laboratorio

| Componente | Descripción |
|---|---|
| Sistema operativo | Kali GNU/Linux |
| Virtualización | Oracle VirtualBox |
| Herramienta principal | Wireshark |
| Herramienta auxiliar | curl |
| Interfaz utilizada | eth0 |
| Protocolos analizados | TCP y TLS 1.3 |
| Puerto de destino | 443 |
| Dirección IP local | [IP_LABORATORIO_OCULTA] |
| Dirección IP remota | [IP_REMOTA_OCULTA] |

### Consideraciones de seguridad

La práctica consistió en analizar tráfico generado desde una máquina virtual de laboratorio.

No se realizaron pruebas de explotación, ataques ni escaneos de vulnerabilidades.

Por motivos de privacidad, se omitieron direcciones IP específicas, direcciones MAC, credenciales y otros identificadores de red.

---

## 4. Herramientas utilizadas

### Wireshark

Analizador de protocolos utilizado para capturar e interpretar paquetes de red.

### curl

Herramienta de línea de comandos utilizada para generar una solicitud HTTPS.

### Terminal Linux

Interfaz utilizada para ejecutar los comandos del laboratorio.

---

## 5. Procedimiento

### Paso 1. Iniciar Wireshark

Se ejecutó:

```bash
wireshark
```

### Paso 2. Seleccionar la interfaz

Se seleccionó la interfaz de red:

```text
eth0
```

Posteriormente, se inició la captura de paquetes.

### Paso 3. Generar tráfico HTTPS

Desde otra terminal se ejecutó:

```bash
curl -I https://example.com
```

Este comando realiza una solicitud para obtener las cabeceras HTTP del sitio mediante HTTPS.

### Paso 4. Analizar tráfico TCP

Se aplicó el filtro:

```text
tcp
```

Esto permitió identificar los paquetes relacionados con el establecimiento de conexiones TCP.

### Paso 5. Analizar tráfico TLS

Se utilizó el filtro:

```text
tls
```

Se observaron mensajes relacionados con la negociación TLS y el intercambio de datos protegidos.

---

## 6. Resultados del análisis TCP

Durante la captura se identificó el proceso conocido como TCP Three-Way Handshake.

### Secuencia observada

| Etapa | Mensaje | Función |
|---|---|---|
| 1 | SYN | Solicitud para establecer una conexión |
| 2 | SYN-ACK | Respuesta del servidor |
| 3 | ACK | Confirmación del establecimiento |

### Análisis

El proceso Three-Way Handshake permite establecer una conexión TCP entre dos sistemas.

Durante la práctica se identificaron los tres mensajes correspondientes a este procedimiento.

Esto permitió comprender cómo se inicia una comunicación antes del intercambio de información de aplicación.

---

## 7. Análisis de puertos

Durante la práctica se identificó una conexión hacia el puerto:

```text
443/TCP
```

### Interpretación

El puerto 443 se utiliza habitualmente para comunicaciones HTTPS.

El puerto de origen fue asignado temporalmente por el sistema operativo.

### Datos protegidos

Por seguridad, no se publican:

- Dirección IP de origen.
- Dirección IP de destino.
- Dirección MAC.
- Identificadores específicos de la sesión.

---

## 8. Análisis del protocolo TLS

Se aplicó el filtro:

```text
tls
```

### Mensajes observados

- Client Hello.
- Server Hello.
- Application Data.

### Client Hello

Mensaje enviado por el cliente para iniciar la negociación TLS.

### Server Hello

Mensaje utilizado por el servidor para responder y negociar los parámetros de seguridad.

### Application Data

Registros que transportan datos de aplicación protegidos mediante TLS.

### Versión identificada

```text
TLS 1.3
```

### Análisis

Durante la captura se observó el establecimiento de una comunicación protegida mediante TLS 1.3.

Wireshark permitió identificar mensajes del protocolo y registros de datos de aplicación.

El contenido de aplicación protegido no se analizó ni se descifró durante esta práctica.

---

## 9. Diferencias entre TCP, TLS y HTTPS

### TCP

Protocolo de transporte que permite establecer conexiones y transmitir información de manera confiable.

### TLS

Protocolo de seguridad utilizado para proteger comunicaciones mediante mecanismos criptográficos.

### HTTPS

Protocolo utilizado para intercambiar información HTTP a través de una conexión protegida.

### Relación entre protocolos

En una comunicación HTTPS tradicional sobre TCP:

1. Se establece la conexión TCP.
2. Se realiza la negociación TLS.
3. Se intercambia información HTTP protegida.

---

## 10. Aplicación en ciberseguridad

El análisis de tráfico TCP y TLS permite:

- Comprender el establecimiento de conexiones.
- Identificar protocolos utilizados.
- Analizar puertos de comunicación.
- Investigar problemas de conectividad.
- Reconocer patrones de tráfico.
- Desarrollar habilidades de monitoreo de red.
- Comprender la importancia de las comunicaciones cifradas.

Estas habilidades son relevantes para el aprendizaje de análisis de redes y monitoreo de seguridad.

---

## 11. Evidencias

La práctica fue documentada mediante capturas de pantalla de Wireshark.

Antes de publicar evidencias se deben ocultar:

- Direcciones IP específicas.
- Direcciones MAC.
- Nombres de usuarios.
- Identificadores de equipos.
- Información personal.
- Credenciales.
- Tokens y claves.
- Información de redes privadas o corporativas.

No se publican archivos PCAP originales, ya que podrían contener información adicional de las comunicaciones.

---

## 12. Aprendizajes

Durante esta práctica aprendí a:

1. Capturar tráfico utilizando Wireshark.
2. Seleccionar una interfaz de red.
3. Aplicar filtros TCP y TLS.
4. Identificar mensajes SYN, SYN-ACK y ACK.
5. Comprender el TCP Three-Way Handshake.
6. Identificar el puerto HTTPS.
7. Reconocer mensajes Client Hello y Server Hello.
8. Identificar registros TLS Application Data.
9. Comprender la relación entre TCP, TLS y HTTPS.
10. Documentar resultados técnicos protegiendo información sensible.

---

## 13. Conclusión

Durante este laboratorio se realizó un análisis de tráfico TCP y HTTPS utilizando Kali Linux y Wireshark.

Se identificó el establecimiento de una conexión TCP mediante el proceso Three-Way Handshake.

Posteriormente, se observaron mensajes correspondientes a TLS 1.3, incluyendo Client Hello, Server Hello y Application Data.

La práctica permitió comprender cómo se establecen conexiones de red y cómo TLS protege las comunicaciones de aplicación.

Este proyecto contribuye al desarrollo de habilidades fundamentales de análisis de tráfico, monitoreo de redes y ciberseguridad.

---
