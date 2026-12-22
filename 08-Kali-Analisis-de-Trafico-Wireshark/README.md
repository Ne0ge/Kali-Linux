# Proyecto 08 - Análisis de Tráfico ICMP con Wireshark

## 1. Descripción

Este proyecto documenta una práctica de análisis de tráfico de red utilizando Wireshark en un entorno virtualizado con Kali Linux.

El laboratorio se realizó sobre la interfaz Loopback, permitiendo generar y analizar tráfico local sin interactuar con otros dispositivos de la red.

La práctica está enfocada en comprender el funcionamiento del protocolo ICMP y desarrollar habilidades iniciales de análisis de paquetes.

---

## 2. Objetivo

Capturar e interpretar paquetes ICMP para comprender cómo funcionan las solicitudes y respuestas de conectividad.

### Objetivos específicos

- Identificar la interfaz de red adecuada.
- Generar tráfico ICMP controlado.
- Capturar paquetes utilizando Wireshark.
- Aplicar filtros de visualización.
- Diferenciar Echo Request y Echo Reply.
- Interpretar los campos de un paquete ICMP.
- Relacionar solicitudes con sus respuestas.

---

## 3. Entorno del laboratorio

| Componente | Descripción |
|---|---|
| Sistema operativo | Kali GNU/Linux |
| Virtualización | Oracle VirtualBox |
| Herramienta | Wireshark |
| Interfaz | Loopback (lo) |
| Protocolo | ICMP |
| Dirección de prueba | 127.0.0.1 |
| Tipo de práctica | Laboratorio local |

### Consideraciones de seguridad

La práctica se realizó exclusivamente sobre la interfaz Loopback del sistema.

No se realizaron escaneos sobre redes externas ni dispositivos de terceros.

No se incluyen direcciones IP privadas de la red doméstica, direcciones MAC reales, credenciales ni información personal.

---

## 4. Herramientas utilizadas

### Wireshark

Herramienta de análisis de protocolos que permite capturar e inspeccionar paquetes de red.

### Ping

Utilidad utilizada para comprobar conectividad mediante mensajes ICMP.

### Terminal Linux

Interfaz utilizada para ejecutar los comandos del laboratorio.

---

## 5. Procedimiento

### Paso 1. Abrir Wireshark

Desde la terminal de Kali Linux:

```bash
wireshark
```

### Paso 2. Seleccionar la interfaz

Se seleccionó la interfaz:

```text
Loopback: lo
```

Esta interfaz permite observar comunicaciones internas del sistema.

### Paso 3. Generar tráfico ICMP

Se ejecutó el siguiente comando:

```bash
ping -c 5 127.0.0.1
```

El parámetro `-c 5` limita la prueba a cinco solicitudes.

### Paso 4. Capturar los paquetes

Se inició la captura en Wireshark antes de ejecutar el comando ping.

Posteriormente, se detuvo la captura para analizar los resultados.

### Paso 5. Aplicar un filtro

Se utilizó el siguiente filtro de visualización:

```text
icmp
```

Esto permitió mostrar únicamente los paquetes ICMP capturados.

---

## 6. Resultados obtenidos

### Prueba de conectividad

| Indicador | Resultado |
|---|---|
| Solicitudes enviadas | 5 |
| Respuestas recibidas | 5 |
| Pérdida de paquetes | 0 % |
| Dirección utilizada | 127.0.0.1 |

### Captura en Wireshark

Se identificaron:

- 5 mensajes ICMP Echo Request.
- 5 mensajes ICMP Echo Reply.
- 10 paquetes ICMP en total.

Los paquetes observados tenían una longitud de 98 bytes en la captura.

---

## 7. Análisis de un paquete ICMP

Se seleccionó el primer paquete Echo Request para examinar su estructura.

### Campos identificados

| Campo | Resultado |
|---|---|
| Protocolo | ICMP |
| Origen | 127.0.0.1 |
| Destino | 127.0.0.1 |
| Type | 8 |
| Code | 0 |
| Checksum | Correcto |
| Sequence Number | 1 |
| Response Frame | 2 |
| Longitud capturada | 98 bytes |

### Interpretación

**Type 8**

Identifica un mensaje Echo Request.

**Code 0**

Código correspondiente a la solicitud Echo.

**Checksum**

Permite detectar errores en el mensaje ICMP.

En esta práctica, Wireshark indicó que la comprobación fue correcta.

**Sequence Number**

Permite identificar la posición de una solicitud dentro de una secuencia de mensajes.

**Response Frame**

Wireshark relacionó la primera solicitud con su respuesta correspondiente, ubicada en el segundo paquete.

---

## 8. Diferencia entre Echo Request y Echo Reply

### Echo Request

Es un mensaje ICMP utilizado para solicitar una respuesta a un destino.

Su valor Type es:

```text
8
```

### Echo Reply

Es el mensaje de respuesta a una solicitud Echo Request.

Su valor Type es:

```text
0
```

### Resultado del laboratorio

Las cinco solicitudes generadas recibieron sus respectivas respuestas.

Esto permitió comprobar la comunicación interna del sistema.

---

## 9. Aplicación en ciberseguridad

El análisis de paquetes ICMP es útil para:

- Diagnosticar problemas de conectividad.
- Comprender el comportamiento de protocolos.
- Identificar solicitudes y respuestas.
- Analizar comunicaciones de red.
- Desarrollar habilidades de monitoreo.
- Familiarizarse con herramientas utilizadas en análisis de seguridad.

Estas habilidades forman parte de los fundamentos necesarios para avanzar hacia el análisis de tráfico y la investigación de incidentes.

---

## 10. Evidencias

La práctica fue documentada mediante capturas de pantalla del laboratorio.

Antes de publicar cualquier evidencia se revisará que no contenga:

- Direcciones IP privadas o públicas personales.
- Direcciones MAC identificables.
- Contraseñas.
- Credenciales.
- Tokens.
- Información personal.
- Datos de redes corporativas.

Las evidencias deberán mostrar únicamente información relevante para el aprendizaje.

---

## 11. Aprendizajes

Durante esta práctica aprendí a:

1. Identificar la interfaz Loopback.
2. Generar tráfico ICMP controlado.
3. Capturar paquetes con Wireshark.
4. Utilizar filtros de visualización.
5. Diferenciar solicitudes y respuestas ICMP.
6. Interpretar campos de paquetes.
7. Relacionar solicitudes con respuestas.
8. Documentar resultados técnicos de forma organizada.

---

## 12. Conclusión

Durante este laboratorio se realizó una captura y análisis de tráfico ICMP utilizando Kali Linux y Wireshark.

Se generaron cinco solicitudes de conectividad hacia la dirección Loopback y se identificaron sus cinco respuestas correspondientes.

El análisis permitió comprender la estructura básica de los mensajes ICMP, interpretar campos relevantes y relacionar solicitudes con respuestas.

Esta práctica representa un avance en el aprendizaje de análisis de tráfico de red y constituye una base para futuros laboratorios de monitoreo y ciberseguridad.
