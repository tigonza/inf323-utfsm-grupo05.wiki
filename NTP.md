Welcome to the inf323-utfsm-grupo05 wiki!
## 1. Configuración NTP
 NTP (Network time protocol) es el servicio que se utilizara para mantener sincronizada la fecha y hora de la maquina. Lo realizado fue los siguiente:
### a) revisar el estado del paquete ntp necesario

    $ yum list ntp
    Loaded plugins: fastestmirror
    Loading mirror speeds from cached hostfile
    * epel: ftp.inf.utfsm.cl
    Installed Packages
    ntp.x86_64                            4.2.6p5-22.el7.centos                               @base

### b) habilitar e iniciar el daemon usando la opcion enable y start de systemctl
    $ systemctl start ntpd
    $ systemctl enable ntpd
ahora la maquina contara con el servicio ntpd desde el booteo.

### c) cambiar la configuracion default 
entramos al archivo de configuracion en /etc/ntpd.conf, comentamos la pool actual de servidores y agregamos los siguiente:
    server 0.cl.pool.ntp.org
    server 1.south-america.pool.ntp.org
    server 0.south-america.pool.ntp.org

### d) reiniciar/recargar el daemon para que acepte la nueva configuracion
    systemctl restart ntpd

