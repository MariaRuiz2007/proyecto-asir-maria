# DeployLab: Centro de despliegue automatizado de infraestructura
## Descripción:

DeployLab es una plataforma de automatización de infraestructuras de red y despliegue.

## Justificación:

La gestión tradicional y manual de servidores implica tiempos de despliegue elevados, inconsistencias entre equipos y un alto riesgo de fallos humanos durante la configuración. DeployLab soluciona estos problemas mediante herramientas de código abierto, con lo que proporciona:
* **Rapidez y reproducibilidad:** Despliega entornos completos y funcionales en menos de 5 minutos.
* **Cero errores humanos:** Toda la configuración queda definida en código versionado en Git.
* **Seguridad desde el diseño:** Endurecimiento y reglas de cortafuegos aplicados automáticamente antes de levantar cualquier servicio.
* **Portabilidad total:** Independencia de proveedor, operando tanto en servidores locales como en entornos en la nube.

## Objetivos:

El objetivo de DeployLab es aprovisionar servidores Linux, aplicar configuraciones de seguridad y orquestar servicios web mediante contenedores de forma desatendida, rápida y repetible.

## Tecnologías:

* Lenguajes de programación:
YAML
Bash
Markdown

* Sistemas operativos:
Ubuntu Server
Ubuntu/Windows

* Plataformas de virtualización:
Docker Engine
Docker Compose
GitHub Codespace

* Servicios en red:
Nginx
SSH
UFW
MySQL / MariaDB

* Frameworks y herramientas de desarrollo:
Ansible
Git
GitHub
GitHub Actions
Visual Studio Code

## Funcionalidad:

* **Endurecimiento automatizado:** Actualización de paquetes, bloqueo de acceso mediante root por SSH y configuración restrictiva de cortafuegos mediante Playbooks de Ansible*.
* **Aprovisionamiento de motor de contenedores:** Instalación y puesta en marcha automática de Docker Engine y Docker Compose en nodos destino Ubuntu Server.
* **Orquestación multicontenedor aislada:** Despliegue simultáneo de proxy inverso, aplicación web y base de datos en una subred privada virtualizada con volúmenes de datos para mantener la información ante fallos o desconexiones.
* **Integración y Despliegue Continuos:** Validación automática de sintaxis YAML y ejecución remota de extremo a extremo disparada mediante GitHub Actions** tras cada git push.

## Planificación:

## Estado actual:

Actualmente el proyecto está terminando de planificarse y dentro de poco empezaré con el desarrollo

## Diseño técnico:

## Enlaces:
**Automatización:**
* Ansible: 
https://docs.ansible.com/
* YAML:
https://yaml.org/
**Virtualización:**
* Docker Engine, Docker Compose y Docker Hub:
https://docs.docker.com/
https://docs.docker.com/compose/
https://hub.docker.com
**Control de versiones:**
* Git, GitHub, GitHub Actions, GitHub Codespaces:
https://git-scm.com/doc
https://github.com/
https://docs.github.com/es/actions
https://docs.github.com/es/codespaces
**Sistemas Operativos:**
* Ubuntu Server
https://ubuntu.com/server/docs
**Entornos de desarrollo**
* Visual Studio Code
https://code.visualstudio.com/docs
* GNU Bash
https://www.gnu.org/software/bash/manual/
**Servicios de Red**
* Nginx
https://nginx.org/en/docs/
* OpenSSH
https://www.openssh.com/manual.html
* UFW
https://help.ubuntu.com/community/UFW
* MySQL
https://dev.mysql.com/doc/
