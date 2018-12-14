# Instalación PuTTY.
Lo primero que debemos realizar para conectarnos con la instancia de linux de mathTrainingVCamp desde Windows es a través de PuTTY.
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html
## Prerrequisitos
Antes de conectarse con la instancia de Linux utilizando PuTTY, se deben completar los siguientes prerrequisitos:

* **Instalar PuTTY**

Descargue e instale PuTTY desde la [página de descargas de PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/). Si ya se ha instalado una versión anterior de PuTTY, es recomendable que descargue la última versión e instalar la suite completa.

[Ver video de ejemplo](https://youtu.be/cjU5AefsI_g)

* **Obtener el ID de la instancia**

Puede obtener el ID de su instancia utilizando la consola de [Amazon](https://aws.amazon.com/es/) EC2 (en la columna **Instance ID**). Si lo prefiere, puede usar el comando [describe-instance](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html) (AWS CLI) o [Get-EC2Instance](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2Instance.html) (AWS Tools para Windows PowerShell).

[Ver video de ejemplo](https://youtu.be/Ucz9eJLRuHE)

* **Obtener el nombre DNS público de la instancia**

Puede obtener el DNS público para su instancia utilizando la consola de Amazon EC2. Compruebe la columna **Public DNS (IPv4)**. Si esta columna está oculta, elija el icono **Show/Hide** y seleccione **Public DNS (IPv4)**. Si lo prefiere, puede usar el comando [describe-instance](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html) (AWS CLI) o [Get-EC2Instance](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2Instance.html) (AWS Tools para Windows PowerShell).

[Ver video de ejemplo](https://youtu.be/QQDlV3sNm4E)

* **Obtener la dirección IPv6 de la instancia (Sólo IPv6)**

Si ha asignado una dirección IPv6 a su instancia, puede conectarse opcionalmente a la instancia utilizando su dirección IPv6 en lugar de una dirección IPv4 pública o un nombre de host DNS público IPv4. Su computadora local debe tener una dirección IPv6 y debe estar configurada para usar IPv6. Puede obtener la dirección IPv6 de su instancia utilizando la consola de Amazon EC2. Compruebe el campo IPv6 IPs. Si lo prefiere, puede usar el comando [describe-instance](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html) (AWS CLI) o [Get-EC2Instance](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-EC2Instance.html) (AWS Tools para Windows PowerShell). Para obtener más información sobre IPv6, consulte [Direcciones IPv6](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/using-instance-addressing.html).

*  **Localizar la clave privada**

Obtenga la ruta completa a la ubicación en su computadora del archivo .pem para el par de claves que especificó al iniciar la instancia.

* **Obtener el nombre de usuario predeterminado para la AMI que utilizó para iniciar su instancia**

  * Para Amazon Linux 2 o la AMI de Amazon Linux, el nombre de usuario es ec2-user.
  * Para un AMI de Centos, el nombre de usuario es centos.
  * Para una AMI de Debian, el nombre de usuario es admin o root.
  * Para una AMI de Fedora, el nombre de usuario es ec2-user o fedora.
  * Para una AMI de RHEL, el nombre de usuario es ec2-user o root.
  * Para una AMI de SUSE, el nombre de usuario es ec2-user o root.
  * Para una AMI de Ubuntu, el nombre de usuario es ubuntu.
De lo contrario, si ec2-user y root no funcionan, consulte con el proveedor de AMI.

* **Habilitar el tráfico SSH entrante desde su dirección IP a su instancia**

Asegúrese de que el grupo de seguridad asociado con su instancia permita el tráfico SSH entrante desde su dirección IP. El grupo de seguridad predeterminado para la VPC no permite el tráfico SSH entrante de forma predeterminada. El grupo de seguridad creado por el asistente de inicio habilita el tráfico SSH de forma predeterminada. Para obtener más información, consulte Autorización de tráfico entrante para sus instancias de Linux.

https://www.minecraftforum.net/forums/support/server-support-and/1893038-putty-there-are-several-suitable-screens-on