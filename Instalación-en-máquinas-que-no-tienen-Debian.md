Instalación en máquinas que no tienen Debian.

Pre-requesitos:
* Tener instalado NodeJS. (https://nodejs.org/en/download/package-manager/)
* Tener instalada la librería ForeverJS. (https://github.com/foreverjs/forever)

Pasos:
1. Crear un usuario para ubykuo-ci y loguearse con el mismo.
2. Descargar el repositorio de ubykuo-ci (git clone https://github.com/ubykuo/ubykuo-ci.git) en el directorio deseado de instalación. (Se recomienda instalarlo en el directorio /var/lib)
3. Pasarse a la branch amazon-linux. (git checkout amazon-linux)
4. Crear los siguientes directorios en el directorio de ubykuo-ci: 'data', 'logs' y 'conf'.
5. Seguir los pasos del README para configurar ubykuo-ci. (configuración general, webhooks, ssh, etc.)
6. npm install sobre ubykuo-ci
7. Iniciar el daemon de ubykuo-ci con la herramienta foreverjs. Para esto ejecutar: forever start daemon.js
8. Setear las claves ssh encontradas en ./data/.ssh

Notas
- Cada vez que se realice un cambio en la configuración, tenes que reiniciar el daemon para que tome los nuevos cambios (forever restartall)