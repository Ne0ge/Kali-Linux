Kali Linux - Servicios y Puertos Locales
Objetivo
Aprender a identificar servicios en ejecución y puertos abiertos utilizando herramientas nativas de Linux.

Herramientas utilizadas
ss -tuln
ss -tulnp
Enumeración de Puertos
Comando
ss -tuln
Resultado
No se encontraron puertos TCP o UDP en estado de escucha.

Análisis
El sistema no presentaba servicios expuestos en la red local.

Enumeración de Procesos Asociados
Comando
sudo ss -tulnp
Resultado
No se encontraron procesos asociados a puertos abiertos.

Análisis
No existían aplicaciones escuchando conexiones entrantes.

Conceptos Aprendidos
Puerto
Identificador lógico utilizado por aplicaciones para comunicarse a través de una red.

Servicio
Aplicación que permanece esperando conexiones o solicitudes.

Superficie de Ataque
Conjunto de servicios y recursos accesibles desde una red.

Aprendizajes
Uso de la herramienta ss.
Identificación de puertos abiertos.
Enumeración de servicios.
Comprensión de la superficie de ataque.
Conclusión
Durante la práctica se verificó que la instalación inicial de Kali Linux no presentaba servicios escuchando conexiones de red.
