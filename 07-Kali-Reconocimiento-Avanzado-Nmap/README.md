Kali Linux - Reconocimiento Avanzado con Nmap

Objetivo

Aprender a utilizar las capacidades avanzadas de reconocimiento de Nmap para identificar servicios,
versiones y características del sistema operativo.

Herramientas utilizadas

Nmap
OpenSSH
Escaneo Avanzado

Comando

sudo nmap -A localhost

Funciones Utilizadas
Detección de servicios.
Detección de versiones.

Identificación de sistema operativo.
Scripts NSE básicos.

Traceroute.
Servicios Detectados

Hallazgos
22/tcp open ssh
OpenSSH 10.4p1 Debian 5 (protocol 2.0)

Análisis
Nmap identificó correctamente el servicio SSH activo en el sistema.

Información del Sistema Operativo
Hallazgos
OS: Linux
Análisis
Nmap fue capaz de determinar características compatibles con sistemas Linux mediante fingerprinting.

Fingerprinting
Concepto
Técnica utilizada para analizar respuestas de red e identificar sistemas operativos y servicios.

Aplicación

Auditorías de seguridad.
Reconocimiento.
Inventario de activos.
Aprendizajes
Uso avanzado de Nmap.
Identificación de sistema operativo.
Interpretación de servicios y versiones.
Introducción al fingerprinting.

Conclusión

Durante esta práctica se utilizó Nmap en modo avanzado para identificar servicios, ve
ones y características del sistema operativo Linux.
