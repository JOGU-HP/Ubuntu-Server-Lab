# Hardening SSH

Documentacion de como se aseguro SSH en el servidor que se esta creando de manera local

# Instalacion del servicio SSH

Para comenzar con el hardening de SSH primeramente es necesario descargar el servicio SSH en el servidor Ubuntu, con el comando

```bash
sudo apt install openssh-server
```

Una vez instalado el servicio SSH en el servidor Ubuntu, se verifica el estado del servicio con el comando

```bash
sudo systemctl status ssh
```

Por defecto el servicio estara activo, de no ser el caso, con el comando

```bash
sudo systemctl start ssh
```

Se puede iniciar el proceso y verificar su estatus con el comando status

# Generacion de llaves SSH

Comunmente, se puede conectar a un servidor remotamente mediante el comando

```bash
ssh usuario@IP-SERVIDOR
```
El usuario debe ser creado por el administrador del servidor, si no se tiene creado un usuario se puede acceder con el usuario administrador pero se requiere conocer la contrasena del administrador, lo cual no es seguro ni practico

A esto, se realiza la generacion de llaves SSH

Las llaves SSH son identificadores encriptados y largos que se generan en un equipo, estos identificadores siempre generan 2 archivos, uno publico y otro privado

Las llaves SSH eliminan el pedir contrasena al usuario que se conectara lo que ayuda enormemente en la seguridad, sin embargo, el proceso es bastante diferente a como se puede imaginar, sin embargo, aqui se muestra el procedimiento tanto del lado del servidor como del lado del cliente

# Cliente

Para este escenario, el cliente es un usuario con un sistema Linux (Debian)

En el sistema Debian, al escribir el comando 
```bash
ls -la
```
Debe mostrar las diferentes carpetas ocultas dentro del directorio donde se esta actualmente, se debe encontrar el directorio .ssh/

Dentro de este directorio, no habra nada asi que se procede a crear la llave ssh mediante el comando

```bash
ssh-keygen
```
Como informacion, mostrara el directorio donde se requiera guardar las llaves generadas, colocar una passphrase, etc. Por ahora no se generara nada de esta informacion pero estas son algunas capas de proteccion mas para el reforzamiento de SSH y no deben tomarse a la ligera

!generacion llave ssh

Mediante el comadno ls -la ahora se puede observar que el directorio tiene la llave publica y la llave privada

!llaves en directorio

Ahora, se abre otra pestana en la terminal, en esta segunda pestana, se realizara la conexion mediante ssh al servidor Ubuntu, como ahora se agregara la llave publica y es el primer acceso si se requiere acceder con contrasena

!conexion desde terminal 2

Una vez realizada la conexion en la segunda terminal, en la primer terminal mediante el comando cat se lee el archivo de llave publica como muestra la siguiente imagen

!cat a llave publica

Se selecciona el texto y se copia en el portapapeles

Ahora, se regresa a la segunda pestana de la terminal con conexion mediante SSH, navegando entre directorios, se tiene que acceder al directorio con el nombre .ssh/

Dentro de este directorio, se crea el archivo authorized_keys (si al momento de acceder al directorio .ssh/ y listar los archivos mediante ls -la ya existe el archivo authorized_keys no es necesario crear uno nuevo)

!archivo sin crear


Para crear el archivo authorized_keys se aplica el comando
```bash
sudo nano authorized_keys
```

!creacion del archivo

Dentro de este archivo, se pega el texto de la llave publica que se creo

Si el archivo authorized_keys ya existe, de igual manera con sudo nano authorized_keys se pega el texto, se guardan cambios y se cierra el editor nano

De esta manera ya se ha configurado de manera correcta la llave SSH

Al cerrar la conexion con el servidor y escribir ahora el comando

```bash
ssh -i .ssh/nombredelallaveprivada usuario@IPSERVIDOR
```

Ahora ya no pedira la contrasena sino que directamente, se accede al servidor sin la necesidad de escribir la contrasena

!acceso con llave privada

# Mejoras

Escribir todo este comando es dificil, quita tiempo para conexiones que requieren ser rapidas, pero hay una forma de disminuir el comando a solo 2 argumentos, a continuacion se presenta una mejora del servicio ssh manteniendo las llaves y manteniendo la seguridad

