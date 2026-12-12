Kali Linux - Reconocimiento Básico
Objetivo
Realizar un reconocimiento inicial del entorno Kali Linux para identificar sus características principales, recursos disponibles y configuración básica del sistema.

Herramientas utilizadas
hostname
pwd
cat /etc/os-release
uname -a
free -m
df -h
ip addr
Información del Equipo
Hostname
Comando:

hostname
Resultado:

kali
Directorio Actual
Comando:

pwd
Resultado:

/home/kali
Sistema Operativo
Comando
cat /etc/os-release
Hallazgos
Kali GNU/Linux Rolling
Versión 2026.3
Basado en Debian
Análisis
Kali Linux está orientado a pruebas de seguridad, análisis de redes y auditoría de sistemas.

Información del Kernel
Comando
uname -a
Hallazgos
Sistema Linux
Arquitectura x86_64
Kernel 7.1.5
Análisis
El kernel es el núcleo del sistema operativo y administra los recursos de hardware.

Memoria RAM
Comando
free -m
Hallazgos
RAM aproximada: 2 GB
Swap habilitada
Análisis
La memoria disponible es suficiente para prácticas básicas de laboratorio y reconocimiento.

Almacenamiento
Comando
df -h
Hallazgos
Disco principal de aproximadamente 79 GB
Espacio libre disponible para laboratorios
Análisis
El almacenamiento disponible permite instalar herramientas y realizar prácticas sin limitaciones iniciales.

Configuración de Red
Comando
ip addr
Hallazgos
Interfaz loopback (lo)
Interfaz principal de red
Configuración IPv4 activa
Configuración IPv6 activa
Análisis
Las interfaces de red permiten la comunicación con otros dispositivos dentro de una red.

Aprendizajes
Reconocimiento básico de Kali Linux.
Identificación del sistema operativo.
Verificación de recursos del sistema.
Comprensión básica de la configuración de red.
Conclusión
Durante esta práctica se realizó un reconocimiento inicial de Kali Linux identificando recursos, sistema operativo, red y características generales del laboratorio.
