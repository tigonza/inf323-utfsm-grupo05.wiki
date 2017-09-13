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

## 2. OpenSSH
instalar el paquete open-ssh, para poder inicializar el daemon sshd. Este nos permitira abilitar la opcion de logear de forma remota usando llaves ssh.
### a) instalacion e inicializacion.
    $ yum install -y openssh
    $ systemctl enable sshd
    $ systemctl start sshd

### b) configuracion
El archivo de configuracion esta en _/etc/ssh/sshd_config_, y se deben cambiar las siguientes lineas para que no esten comentadas:
    
    PubkeyAuthentication yes
    AuthorizedKeyFile  .ssh/authorized_keys
    PasswordAuthentication no
    ChallengeResponseAuthentication no

### c) generacion de llaves:
Se generan laves publicas y privadas para cada usuario

    $ ssh-keygen -t rsa

y despues se agrega el texto de la llave publica del cliente al archivo _.ssh/authorized_keys_ en el servidor(nuestra maquina). Teniendo esto listo, solo queda recargar la configuracion de sshd en el servidor y podremos loguear usando una llave publica.