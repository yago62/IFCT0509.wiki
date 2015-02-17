Diferencia entre SMTP y POP, POP3 IMAP:

El protocolo SMTP sería el análogo al cartero o a los servicios de transporte de cartas. El o ella entrega y recoge el correo para transferirlo a otra localización. El protocolo POP3 y el protocolo IMAP serían como el buzón de correos de tu casa o un apartado postal. Es el sitio dónde el correo es enviado y dónde permanece hasta que el receptor está listo para leerlo. El correo saliente también puede ser puesto en el buzón de correo, es decir, los protocolos POP3 e IMAP también se utilizan para almacenar el correo enviado.

SMTP:
La inmensa mayoría de emails que viajan por internet lo hacen utilizando el estándar SMTP, un protocolo de transferencia.No obstante, SMTP presenta algunos inconvenientes.El protocolo SMTP no tiene forma de verificar si el remitente de un e-mail es realmente quien dice ser.
A partir de los años 1990 la incapacidad de verificación del remitente comenzó a ser un problema importante y lo que ha permitido el continuo incremento del SPAM y otros usos malintencionados del email, como la transferencia de virus o el email spoofing (suplantación de identidad). Por ejemplo, un programa puede buscar en el buzón de email y enviar un virus como archivo adjunto a toda la lista de contactos de una persona en nombre de esa persona en la que los receptores confían. Se han realizado avances para mejorar la seguridad del estándar SMTP pero está aún muy lejos de ser verdaderamente seguro.Éste es un protocolo que funciona en línea, encapsulado en una trama TCP/IP. El correo se envía directamente al servidor de correo del destinatario. El protocolo SMTP funciona con comandos de textos enviados al servidor SMTP. A cada comando enviado por el cliente (validado por la cadena de caracteres ASCII CR/LF, que equivale a presionar la tecla Enter) le sigue una respuesta del servidor SMTP compuesta por un número y un mensaje descriptivo. 
A continuación se describe una situación en la que se realiza una solicitud para enviar correos a un servidor SMTP:

Al abrir la sesión SMTP, el primer comando que se envía es el comando HELO seguido por un espacio (escrito <SP>) y el nombre de dominio de su equipo (para decir "hola, soy este equipo"), y después validado por Enter (escrito <CRLF>). Desde abril de 2001, las especificaciones para el protocolo SMTP, definidas en RFC 2821, indican que el comando HELO sea remplazado por el comando EHLO.
El segundo comando es "MAIL FROM:" seguido de la dirección de correo electrónico del remitente. Si se acepta el comando, el servidor responde con un mensaje "250 OK".
El siguiente comando es "RCPT TO:" seguido de la dirección de correo electrónico del destinatario. Si se acepta el comando, el servidor responde con un mensaje "250 OK".
El comando DATA es la tercera etapa para enviar un correo electrónico. Anuncia el comienzo del cuerpo del mensaje. Si se acepta el comando, el servidor responde con un mensaje intermediario numerado 354 que indica que puede iniciarse el envío del cuerpo del mensaje y considera el conjunto de líneas siguientes hasta el final del mensaje indicado con una línea que contiene sólo un punto. El cuerpo del correo electrónico eventualmente contenga algunos de los siguientes encabezados:
Date (Fecha)
Subject (Asunto)
Cc
Bcc (Cco)
From (De)



POP:
El estándar POP es el protocolo utilizado para el almacenamiento y organización de los correos electrónicos.
Se diseñó con la idea de permitir a los usuarios tener acceso a un servidor de correo, recibir los mensajes y almacenarlos en una carpeta local del ordenador propio y poder desconectarse de Internet para leer y escribir mensajes. 
Actualmente la mayoría de servidores de correo utilizan POP3, la tercera versión del estándar POP que fue desarrollada en 1988, o el estándar IMAP.

POP3:
Como su nombre lo indica, permite recoger el correo electrónico en un servidor remoto (servidor POP). Es necesario para las personas que no están permanentemente conectadas a Internet, ya que así pueden consultar sus correos electrónicos recibidos sin que ellos estén conectados. 
Al igual que con el protocolo SMTP, el protocolo POP (POP2 y POP3) funciona con comandos de texto enviados al servidor POP.Por lo tanto, el protocolo POP3 administra la autenticación utilizando el nombre de usuario y la contraseña. Sin embargo, esto no es seguro, ya que las contraseñas, al igual que los correos electrónicos, circulan por la red como texto sin codificar (de manera no cifrada). En realidad, según RFC 1939, es posible cifrar la contraseña utilizando un algoritmo MD5 y beneficiarse de una autenticación segura. Sin embargo, debido a que este comando es opcional, pocos servidores lo implementan. Además, el protocolo POP3 bloquea las bandejas de entrada durante el acceso, lo que significa que es imposible que dos usuarios accedan de manera simultánea a la misma bandeja de entrada. 

VENTAJAS:
Poder utilizar un cliente de correo para descargarlos en nuestro dispositivo u ordenador, y poder leerlos posteriormente, aún sin tener conexión a Internet.
No es necesario tener un gran espacio de almacenamiento en el servidor de correo, ya que al descargar los correos se borran del mismo.

DESVENTAJAS:
Si el dispositivo donde están almacenados los correos descargados tiene una avería, es extraviado, o robado se pierden los correos.
Enviar un mensaje desde el cliente puede tardar el doble del tiempo.
Dependiendo del mensaje, puede consumir recursos del sistema.
 
IMAP:
El protocolo IMAP es más moderno y ofrece más posibilidades que POP3. Por ejemplo, permite administrar varias bandejas de entrada, varios accesos a la vez o múltiples criterios de organización. 
El protocolo IMAP (Protocolo de acceso a mensajes de Internet) es un protocolo alternativo al de POP3, pero que ofrece más posibilidades:
IMAP permite administrar diversos accesos de manera simultánea
IMAP permite administrar diversas bandejas de entrada
IMAP brinda más criterios que pueden utilizarse para ordenar los correos electrónicos

VENTAJAS:
Comunicación bidireccional entre el servidor de correo y el cliente de correo electrónico, lo que permite que varios dispositivos trabajen con una misma cuenta viendo los cambios realizados por todos.
Los correos están en todo momento en el servidor, por lo que se puede acceder a ellos desde cualquier lugar, teniendo un dispositivo con acceso a Internet.
En caso de una avería en el ordenador en el que esté configurado el buzón, o si por cualquier razón se elimina la cuenta, siempre es posible recuperar los correos.
Al no descargarse los correos directamente en el dispositivo que accede al servidor de correo no consume espacio local.
Es posible gestionar carpetas locales y archivos desde el servidor
Permite la búsqueda de mensajes por medio de palabras claves.

DESVENTAJAS:
No es posible acceder a los correos sin acceso a Internet
En caso de hacer un uso intensivo del servicio de correo, es necesaria una gran cantidad de espacio de almacenamiento en el servidor.
Las carpetas que se hayan creado con IMAP no podrán ser leídas usando POP (la única excepción es la carpeta de la Bandeja de entrada)

Enlaces:
( https://webmail.gandi.net )


2. Definir las características principales de los servidores de correo Microsoft Exchange, Exim, Postfix, Qmail y Sendmail:

Exchange es un servidor de comunicación basado en el correo electrónico de colaboración empresarial Microsoft Exchange es un sistema de correo con características de colaboración empresarial, que añade al correo tradicional otras funcionalidades como:
o Elementos de calendario, contactos, notas o tareas
o Posibilidad de compartir carpetas, tanto personales como en un espacio común
(carpetas públicas)
o Convocatorias de reuniones, con consulta de disponibilidad de asistentes,
aceptaciones o rechazos, etc.
o Sincronización con dispositivos móviles como PDAs.

Seguridad:
Debido a la reciente actividad de los gusanos de correos electrónicos masivos, queremos informarle de unas buenas prácticas de seguridad en Exchange que puede usar para mejorar su seguridad y disponibilidad. Específicamente, queremos darle a conocer algunas buenas prácticas entorno a:
Configuración de bloqueo de adjuntos en Microsoft Outlook
Excluir ciertos directorios desde los niveles de archivo de antivirus
Preparación para una Recuperación de desastres de Microsoft Exchange
Abrir y Cerrar retransmisiones.

ESET Mail Security para Microsoft Exchange Server bloquea todos los tipos de malware y spam provenientes del correo electrónico. Explora el tráfico del correo electrónico con la mayor precisión del mercado, el menor uso de recursos del sistema y una elevada tasa de exploración – por lo que la ralentización de los sistemas será cosa del pasado.

Rendimiento:
Al tener uno o más subsistemas con un rendimiento inferior al normal, se alteran las respuestas y el comportamiento de un servidor. Normalmente, esto significa que el servidor deja de responder o que disminuye su rendimiento por debajo de lo que se considera un comportamiento operativo aceptable. Esta disminución del rendimiento pone en peligro el acuerdo de nivel de servicio (SLA), lo que en último lugar significa que la propia organización puede tener problemas.
Estos temas proporcionan a los administradores de Microsoft® Exchange Server 2003 información acerca de cómo aislar las degradaciones del rendimiento y cómo utilizar con este fin las herramientas y los productos existentes, como la herramienta de Rendimiento, Load Simulator, Exchange Stress and Performance 2003, Monitor de red y Filemon. La información de estos temas también se puede utilizar para garantizar que un servidor no se degrada con el tiempo debido a problemas de hardware o a un mal funcionamiento del mismo.
Es importante tener en cuenta que no entra dentro del alcance de estos temas el garantizar el buen estado de un servidor, ni diagnosticar o solucionar los problemas experimentados por el usuario. Aunque los problemas de rendimiento del servidor suelen traducirse en una mala experiencia para el usuario (por ejemplo, con respuestas lentas del cliente), esto no siempre es cierto ni se cumple necesariamente. Antes de llegar a la conclusión de que una mala experiencia del usuario es el resultado de un servidor con un rendimiento deficiente, es importante correlacionar los problemas del usuario con las degradaciones observadas en el servidor.


Configuración:
Para la creación de la VM seguiremos el procedimiento de creación de máquina virtual detallado aquí con los siguientes datos:
[Nombre del equipo] EX01.nuestro nombre.
[IP address] 192.168.0.88
[Subnet Mask] 255.255.255.0
[Default Gateway] 192.168.0.72
[Preferred DNS server] 192.168.0.86 

Exchange 2010 es un gran consumidor de RAM asignarle 8GB sería un buen punto de partida y seguramente más que suficiente en la mayoría de escenarios pequeños y medianos.

Empezamos con la configuración de nuestro Exchange 2010. Configuramos un nombre a nuestro servidor [EX01]  y lo unimos al dominio [nuestro nombre] hacemos clic en OK, nos pedirá credenciales de administrador del dominio y una vez aceptadas tendremos que reiniciar el equipo.

Iniciamos la sesión como administrador del dominio, usuario: administrador y configuramos una ip fija.

Interacción con bases de datos:
En algunas ocasiones, las organizaciones que utilizan MicrosoftExchange Server deben integrar información sobre correo electrónico, directorios y calendarios con Lotus Notes. Esta situación se puede dar cuando las empresas se fusionan durante una migración desde Lotus Notes a Exchange.
Microsoft proporciona una herramienta para configurar la sincronización de directorios y la interacción de disponibilidad entre Lotus Notes y Exchange. Las herramientas y pautas relacionadas se encuentran disponibles en el sitio web de Recursos para moverse a la plataforma de Microsoft Collaboration.
Puede configurar la sincronización de directorios entre Lotus Dominio Directory y el servicio de directorio Active Directory para que se realice de acuerdo a un programa o según se solicite. La información sobre directorios está sincronizada en un uno o ambos directorios. Los campos que se sincronizan se pueden configurar para lograr una personalización mayor.
El enrutamiento de correo para los mensajes de correo electrónico y elementos de calendario (como los elementos de Tareas pendientes asignados y citas) se enrutan entre los servidores Lotus Domino 6.x y 7.x y los servidores Exchange 2007 mediante el enrutamiento de correo SMTP. SMTP proporciona escalabilidad sin herramientas adicionales que se deban instalar, supervisión, administración y resolución de problemas. Debido a que Lotos Dominio 5.x no es plenamente compatible con SMTP, la interoperabilidad entre Lotus Dominio 5.x y Exchange Server 2003 requiere una herramienta de conexión para correo, la cual se encuentra disponible en el sitio web de la plataforma de Microsoft Collaboration.
Con las herramientas de Microsoft, los usuarios de Lotus Notes y de Microsoft Office Outlook pueden realizar búsquedas de disponibilidad entre sus calendarios. Los usuarios no necesitan llevar a cabo funciones o tareas especiales para mostrar la información de disponibilidad de otros usuarios, independientemente de la plataforma de correo del otro usuario.

Integración con smtp: