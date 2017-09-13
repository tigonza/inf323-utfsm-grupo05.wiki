# 5. Multiples discos
Segundo disco formateado y montado en /srv/. Debe mantener montado después de un reinicio.

### a) crear partición con el disco vacío.
Lo primero que se

Mediante el comando lsblk se obtiene la información de los discos y sus particiones, así sabemos que el disco a trabajar es /deb/sdb. Luego para particionar el disco se utilizan los siguientes comandos:

$# parted /dev/sdb
$# print