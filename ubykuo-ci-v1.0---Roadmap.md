# Phase 1 - Ajustes y documentación
    El objetivo de esta fase consiste en la corrección y ajustes en lo desarrollado hasta el momento en ubykuo-ci y la mejora de la documentación. Estos ajustes son:
    * Unificar el uso de Paths (absolutos)
    * Mejorar el manejo de errores.
    * Revisar la utilización de HTTPS en el webhook.
    * CLI
    * Documentación:
         * Restart para los cambios en la configuración.
         * Recomendaciones en la instalación (/opt)
         * Forever.js -> permisos
         * Explicacion del procesos de credenciales SSH (repositorio)
         * Requerimientos
         * Scripts para testing
         * .env

# Phase 2 - Dockerización 
    Esta fase tiene como objetivo proveer una forma de instalar ubykuo-ci mediante una imagen de Docker ya preparada para funcionar en un proyecto existente o uno nuevo mediante un link brindado por un volumen de Docker.

# Phase 3 - Docker to docker
    Una vez que este lo posibilidad de instalar ubykuo-ci mediante Docker, se verá la forma de instalar ubykuo-ci en una arquitectura ya armada con Docker, con la posibilidad de usar nginx-proxy, docker-letsencrypt y virtualhost. La principal ventaja de esta fase es poder buildear y reiniciar otros containers a traves del socket de docker.