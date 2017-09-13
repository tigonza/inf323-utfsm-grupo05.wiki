# 5. Multiples discos
Segundo disco formateado y montado en /srv/. Debe mantener montado después de un reinicio.

### a) crear partición con el disco vacío y formatearla.
Mediante el comando **lsblk** se obtiene la información de los discos y sus particiones, así sabemos que el disco a trabajar es /deb/sdb. Luego para seleccionar el disco el disco se utiliza el siguiente comando:

    # parted /dev/sdb 
    (parted) print
Si, **print** entrega el error _unrecognised disk label_ entonces se debe ejecutar el comando

    (parted) mklabel msdos  

con esto ya se puede crear la partición:

    (parted) mkpart primary 1024 5120
se cierra **parted**, se formatea la partición nueva y se le da un nombre:

    # mkfs.ext4 /dev/sdb1
    # e2label /dev/sdb1 /nuevodisco

### b) 

