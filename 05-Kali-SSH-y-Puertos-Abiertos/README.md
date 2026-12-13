Kali Linux - SSH y Puertos Abiertos
Objetivo
Comprender cómo la activación de un servicio modifica la superficie de ataque de un sistema Linux.

Herramientas utilizadas
systemctl
ss
nmap
Activación del Servicio SSH
Comando
sudo systemctl start ssh
Resultado
Servicio SSH iniciado correctamente.

Verificación de Puertos
Comando
ss -tulnp
Hallazgos
Puerto identificado:

22/tcp
Análisis
El servicio SSH comenzó a escuchar conexiones entrantes.

Confirmación mediante Nmap
Comando
nmap localhost
Resultado
22/tcp open ssh
Análisis
Nmap identificó correctamente el puerto abierto asociado al servicio SSH.

Conceptos Aprendidos
SSH
Protocolo utilizado para administración remota segura.

Puerto 22
Puerto estándar utilizado por OpenSSH.

Aprendizajes
Administración de servicios mediante systemctl.
Uso de ss para identificar puertos.
Verificación mediante Nmap.
Relación entre servicios y puertos.
Conclusión
La activación del servicio SSH generó la apertura del puerto 22, permitiendo que Nmap lo detectara correctamente.
