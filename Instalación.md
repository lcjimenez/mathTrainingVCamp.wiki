# Instalación Git
Descargue e instale Git desde la página de descargas de Git.

https://www.linode.com/docs/development/version-control/how-to-install-git-on-linux-mac-and-windows/. 

Para instalar Git en Windows, deberá descargar el instalador del [sitio web de Git](http://git-scm.com/downloads):

1. Descargue la versión más actualizada para su sistema operativo haciendo doble clic en el nombre del paquete.
2. Seleccione **Ejecutar** para comenzar la instalación.
3. Haga clic en **Next** para los valores predeterminados y continuar.
4. Si necesita cambiar la carpeta de instalación, haga clic en **Browse** y seleccione una nueva ubicación. Para aceptar la ubicación predeterminada, haga clic en **Next**.
5. Para aceptar los componentes predeterminados que se instalarán, haga clic en **Next**. De lo contrario, seleccione los componentes adicionales que se instalarán antes de hacer clic en el botón **Next**.
6. Acepte la carpeta de menú de inicio predeterminada haciendo clic en **Next** o use **Browse** para seleccionar una nueva ubicación de carpeta:
7. Seleccione la carpeta del menú de inicio.

   **Nota:** Se recomienda que se mantenga la configuración predeterminada para las conversiones de final de línea. Cambiar el valor predeterminado puede provocar problemas de formato cuando se ve en su Linode.
8. El programa se comenzará a instalar.
9. Haga clic en Finish para salir del instalador.
10. Una vez que abra Git, puede seleccionar **Create New**, **Clone Existing** o **Open Existing Repository**.
11. Para crear un nuevo repositorio, ingrese un nombre de directorio o haga clic en **Browse** para navegar a un directorio.
12. Al seleccionar un directorio para un nuevo repositorio, se crea un repositorio en blanco.

[Ver video de ejemplo](https://youtu.be/rm9U7ZBinLI)

# Instalación Node.js
Descargue el código fuente de Node.js o un instalador pre-construido para su plataforma.

https://nodejs.org/es/download/

Para instalar Node.js en Windows, deberá descargar el instalador de la versión 6.11.5 [sitio web de Node.js](https://nodejs.org/es/download/):

1. Descargue la versión más actualizada para su sistema operativo haciendo doble clic en el nombre del paquete.
2. Seleccione **Ejecutar** para comenzar la instalación.
3. Haga clic en **Next** para los valores predeterminados y continuar.
4. Si necesita cambiar la carpeta de instalación, haga clic en **Browse** y seleccione una nueva ubicación. Para aceptar la ubicación predeterminada, haga clic en **Next**.
5. Para aceptar los componentes predeterminados que se instalarán, haga clic en **Next**. De lo contrario, seleccione los componentes adicionales que se instalarán antes de hacer clic en el botón **Next**.
6. Acepte la carpeta de menú de inicio predeterminada haciendo clic en **Next** o use **Browse** para seleccionar una nueva ubicación de carpeta:
7. Seleccione la carpeta del menú de inicio.

   **Nota:** Se recomienda que se mantenga la configuración predeterminada para las conversiones de final de línea. Cambiar el valor predeterminado puede provocar problemas de formato cuando se ve en su Linode.
8. El programa se comenzará a instalar.
9. Haga clic en Finish para salir del instalador.
10. Una vez que abra Git, puede seleccionar **Create New**, **Clone Existing** o **Open Existing Repository**.
11. Para crear un nuevo repositorio, ingrese un nombre de directorio o haga clic en **Browse** para navegar a un directorio.
12. Al seleccionar un directorio para un nuevo repositorio, se crea un repositorio en blanco.

[Ver video de ejemplo](https://youtu.be/kwFrpMiGKZo)

# Instalación MongoDB

Instalar MongoDB Community Edition en Windows

https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/

Para el siguiente proceso se utiliza el instalador de MongoDB .msi para instalar MongoDB Community Edition 3.6.2 en Windows. 

Para instalar MongoDB en Windows, deberá descargar el instalador de la versión 3.6.2 en el [sitio web de MongoDB](https://www.mongodb.com/download-center/community).

## Obtener MongoDB Community Edition

1. Determine qué compilación de MongoDB necesita.
2. Descargar MongoDB para Windows.

   Descargue la versión de producción de MongoDB desde la [página de descargas de MongoDB](https://www.mongodb.com/download-center). Asegúrese de descargar la versión correcta de MongoDB para su sistema Windows. Las versiones de 64 bits de MongoDB no funcionan con Windows de 32 bits.

## Instalar MongoDB Community Edition

1. Instalar MongoDB para Windows.

   En el Explorador de Windows, localice el archivo .msi de MongoDB descargado, que normalmente se encuentra en la carpeta de descargas predeterminada. Haga doble clic en el archivo .msi. Aparecerá un conjunto de pantallas para guiarlo a través del proceso de instalación.

[Ver video de ejemplo](https://youtu.be/0__YsvW5yc0)

## Ejecutar MongoDB Community Edition

1. Configurar el entorno MongoDB

   MongoDB requiere un [directorio de datos](https://docs.mongodb.com/v3.2/reference/glossary/#term-dbpath) para almacenar todos los datos. La ruta del directorio de datos por defecto de MongoDB es `\data\db`. Puede crear esta carpeta usando los siguientes comandos de un símbolo del sistema:

   `md \data\db`

   Puede especificar una ruta alternativa para los archivos de datos usando la opción `--dbpath para mongod.exe`, por ejemplo:

   `"C:\Program Files\MongoDB\Server\3.6\bin\mongod.exe" --dbpath C:\data`

   También puede especificar el dbpath en un [archivo de configuración](https://docs.mongodb.com/v3.2/reference/configuration-options/).


2. Iniciar MongoDB.

   Para iniciar MongoDB, ejecute mongod.exe. Por ejemplo, desde el **Símbolo del sistema**:

   `"C:\Program Files\MongoDB\Server\3.6\bin\mongod.exe"`

   Esto inicia el proceso principal de la base de datos MongoDB. El mensaje `The waiting for connections` en la salida de la consola indica que el proceso mongod.exe se está ejecutando correctamente.

   Según el nivel de seguridad de su sistema, Windows puede abrir un cuadro de diálogo de **alerta de seguridad** sobre el bloqueo de "algunas características" de `C:\Program Files\MongoDB\Server\3.6\bin\mongod.exe` para que no se comuniquen en las redes. Todos los usuarios deben seleccionar `Private Networks, such as my home or work network` y hacer clic en `Allow access`. Para obtener información adicional sobre seguridad y MongoDB, consulte la [Documentación de seguridad](https://docs.mongodb.com/v3.2/security/).

3. Conéctate a MongoDB.

   Para conectarse a MongoDB a través del shell `~bin.mongo.exe`, abra otro símbolo del sistema.

   `"C:\Program Files\MongoDB\Server\3.6\mongo.exe`


[Ver video de ejemplo](https://youtu.be/ntIfbM_uUA4)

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

[Ver video de ejemplo](https://youtu.be/LJfdFcXCyf8)

[Enlace Google Drive archivo .pem](https://drive.google.com/open?id=12QVR2e6oNWqilassVFNJfKT_gykzcidY)

* **Obtener el nombre de usuario predeterminado para la AMI que utilizó para iniciar su instancia**

Para Amazon Linux 2 o la AMI de Amazon Linux, el nombre de usuario es ec2-user.

* **Habilitar el tráfico SSH entrante desde su dirección IP a su instancia**

Asegúrese de que el grupo de seguridad asociado con su instancia permita el tráfico SSH entrante desde su dirección IP. El grupo de seguridad predeterminado para la VPC no permite el tráfico SSH entrante de forma predeterminada. El grupo de seguridad creado por el asistente de inicio habilita el tráfico SSH de forma predeterminada. Para obtener más información, consulte [Autorización de tráfico entrante para sus instancias de Linux](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/authorizing-access-to-an-instance.html).

[Ver video de ejemplo](https://youtu.be/0296l3N6X9Y)


## Convertir tu clave privada usando PuTTYgen

PuTTY no admite de forma nativa el formato de clave privada (.pem) generado por Amazon EC2. PuTTY tiene una herramienta llamada PuTTYgen, que puede convertir claves al formato PuTTY requerido (.ppk). Debe convertir su clave privada a este formato (.ppk) antes de intentar conectarse a su instancia utilizando PuTTY.

**Convertir la clave privada**

1. Inicie PuTTYgen (por ejemplo, desde el menú **Inicio**, elija **Todos los programas > PuTTY > PuTTYgen**).
2. En **Type of key to generate**, elija **RSA**.
3. Elija **Load**. De forma predeterminada, PuTTYgen muestra solo archivos con la extensión .ppk. Para localizar su archivo .pem, seleccione la opción para mostrar archivos de todos los tipos.
4. Seleccione su archivo .pem para el par de claves que especificó cuando lanzó su instancia, y luego elija **Open**. Seleccione **Ok** para descartar el cuadro de diálogo de confirmación.
5. Elija **Save private key** para guardar la clave en el formato que PuTTY puede usar. PuTTYgen muestra una advertencia acerca de guardar la clave sin una frase de contraseña. Elija **Yes**. 

**Nota:** Una frase de contraseña en una clave privada es una capa adicional de protección, por lo que incluso si se descubre su clave privada, no se puede usar sin la frase de contraseña. La desventaja de usar una frase de contraseña es que hace que la automatización sea más difícil porque se necesita la intervención humana para iniciar sesión en una instancia o copiar archivos en una instancia.

6.  Especifique el mismo nombre para la clave que usó para el par de claves (por ejemplo, my-key-pair). PuTTY agrega automáticamente la extensión de archivo .ppk.

Su clave privada ahora está en el formato correcto para su uso con PuTTY. Ahora puede conectarse a su instancia utilizando el cliente SSH de PuTTY.

[Ver video de ejemplo](https://youtu.be/OOfBMPf0wq4)


## Comenzando una Sesión PuTTY

Use el siguiente procedimiento para conectarse a su instancia de Linux usando PuTTY. Necesita el archivo .ppk que creó para su clave privada. Si recibe un error al intentar conectarse a su instancia, consulte [Solución de problemas con la conexión a la instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html).

**Iniciar una sesión PuTTY**

1. (Opcional) Puede verificar la huella digital de la clave RSA en su instancia mediante el comando get-console-output (AWS CLI) en su sistema local (no en la instancia). Esto es útil si ha iniciado su instancia desde una AMI pública de un tercero. Localice la sección HUELAS DE HUELLA DEL HOST DE SSH y anote la huella digital RSA (por ejemplo, 1f: 51: ae: 28: bf: 89: e9: d8: 1f: 25: 5d: 37: 2d: 7d: b8: ca: 9f : f5: f1: 6f) y compárelo con la huella digital de la instancia.

2. Inicie PuTTY (en el menú **Inicio**, elija **Todos los programas > PuTTY > PuTTY**).

3. En el panel **Category**, elija **Session** y complete los siguientes campos:
  
   a. En el cuadro **Host Name**, ingrese _user_name_@_public_dns_name_. Asegúrese de especificar el nombre de usuario apropiado para su AMI.

   b. (Solo IPv6) Para conectarse usando la dirección IPv6 de su instancia, ingrese _user_name_@_ipv6_address_. Asegúrese de especificar el nombre de usuario apropiado para su AMI.

   c. En **Connection type**, seleccione **SSH**.

   d. Asegúrese de que **Port** es 22.

4. (Opcional) Puede configurar PuTTY para enviar automáticamente datos de 'keepalive' a intervalos regulares para mantener la sesión activa. Esto es útil para evitar desconectarse de su instancia debido a la inactividad de la sesión. En el panel **Category**, elija **Connection** y luego ingrese el intervalo requerido en el campo **Seconds between keepalives**. Por ejemplo, si su sesión se desconecta después de 10 minutos de inactividad, ingrese 180 para configurar PuTTY para enviar datos de actividad cada 3 minutos.

5. En el panel **Category**, expanda **Connection**, expanda **SSH** y luego elija **Auth**. Complete lo siguiente:

   a. Seleccione **Browse**.

   b. Seleccione el archivo .ppk que generó para su par de claves y luego elija **Open**.

   c. (Opcional) Si planea comenzar esta sesión nuevamente más tarde, puede guardar la información de la sesión para su uso futuro. Elija **Session** en el árbol de **Category**, ingrese un nombre para la sesión en **Saved Sessions** y luego seleccione **Save**.

   d. Seleccione **Open** para iniciar la sesión de PuTTY.

6. Si es la primera vez que se conecta a esta instancia, PuTTY muestra un cuadro de diálogo de alerta de seguridad que le pregunta si confía en el host al que se está conectando.

7. (Opcional) Verifique que la huella digital en el cuadro de diálogo de alerta de seguridad coincida con la huella digital que obtuvo anteriormente en el paso 1. Si estas huellas digitales no coinciden, es posible que alguien esté intentando un ataque "man-in-the-middle". Si coinciden, continúe con el siguiente paso.

8. Elija **Yes**. Se abre una ventana y está conectado a su instancia.

   **Nota**

   Si especificó una frase de contraseña cuando convirtió su clave privada al formato de PuTTY, debe proporcionar esa frase de contraseña cuando inicie sesión en la instancia.

Si recibe un error al intentar conectarse a su instancia, consulte [Solución de problemas de conexión a su instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html).

[Ver video de ejemplo](https://youtu.be/Y4eDmwbVz3I)

https://www.minecraftforum.net/forums/support/server-support-and/1893038-putty-there-are-several-suitable-screens-on