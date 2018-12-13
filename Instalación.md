# Instalación PuTTY.
Lo primero que debemos realizar para conectarnos con la instancia de linux de mathTrainingVCamp desde Windows es a través de PuTTY.
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html
## Prerrequisitos
Antes de conectarse con la instancia de Linux utilizando PuTTY, se deben completar los siguientes prerrequisitos:

* **Instalar PuTTY**

Descargue e instale PuTTY desde la [página de descargas de PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/). Si ya se ha instalado una versión anterior de PuTTY, es recomendable que descargue la última versión e instalar la suite completa.

* **Obtener el ID de la instancia**

Puede obtener el ID de su instancia utilizando la consola de Amazon EC2 (de la columna ID de instancia). Si lo prefiere, puede usar el comando describe-instance (AWS CLI) o Get-EC2Instance (AWS Tools para Windows PowerShell).

* **Obtener el nombre DNS público de la instancia**

Puede obtener el DNS público para su instancia utilizando la consola de Amazon EC2. Compruebe la columna de DNS público (IPv4). Si esta columna está oculta, elija el icono Mostrar / Ocultar y seleccione DNS público (IPv4). Si lo prefiere, puede usar el comando describe-instance (AWS CLI) o Get-EC2Instance (AWS Tools para Windows PowerShell).

https://www.minecraftforum.net/forums/support/server-support-and/1893038-putty-there-are-several-suitable-screens-on