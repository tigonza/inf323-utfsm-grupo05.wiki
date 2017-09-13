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