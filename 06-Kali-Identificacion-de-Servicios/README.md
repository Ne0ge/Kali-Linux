Kali Linux - Identificación de Servicios con Nmap
Objetivo
Aprender a identificar servicios y versiones utilizando Nmap.

Herramientas utilizadas
Nmap
OpenSSH
Escaneo de Servicios
Comando
nmap -sV localhost
Hallazgos
Puerto identificado:

22/tcp open ssh
Versión detectada:

OpenSSH 10.4p1 Debian 5
Información adicional:

OS: Linux
Análisis
Nmap identificó correctamente el servicio SSH y obtuvo información detallada de la versión del software.

Conceptos Aprendidos
Service Detection
Funcionalidad que permite identificar servicios y versiones.

Banner Grabbing
Obtención de información sobre servicios a partir de sus respuestas.

Aprendizajes
Uso de Nmap con detección de servicios.
Identificación de versiones.
Relación entre puertos y software.
Conclusión
La detección de servicios permite conocer qué aplicaciones se encuentran expuestas en un sistema y sus versiones asociadas.
