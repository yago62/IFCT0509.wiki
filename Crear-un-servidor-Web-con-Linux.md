Vamos a crear un Servidor Web con apache en una máquina virtual con Linux Ubuntu. Si estamos virtualizando con vmware o virtualbox debemos poner la red en modo bridge o modo puente respectivamente.

# refrescar listado de paquetes
sudo apt-get update
# actualizar paquetes
sudo apt-get upgrade
#instalar apache
sudo apt-get install apache2
#comprobar nuestra ip
ifconfig 