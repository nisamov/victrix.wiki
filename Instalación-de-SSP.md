El sistema operativo compatible es Ubuntu, siendo compatible tanto con Desktop como con Server, no obstante los servicios no serán los mismos, esto puede ser comprobado en: `/etc/ssp/allowed_services.txt`

Proceso de Instalación:

**Opción 1:** Mediante GitHub
- `sudo apt install git` # Instalar Git
- `sudo git clone https://github.com/Nisamov/ssp` # Clonar repositorio

**Opción 2:** Mediante launchpad
- `sudo apt install git` # Instalar Git
- `sudo git clone https://git.launchpad.net/sesepr` # Clonar repositorio

`cd ssp` # Acceder al repositorio clonado

`sudo bash install.sh` # Ejecutar instalador