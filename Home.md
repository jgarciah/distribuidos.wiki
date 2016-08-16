  			 
ESCUELA SUPERIOR POLITÉCNICA DEL LITORAL 
# FACULTAD DE INGENIERÍA EN ELECTRICIDAD Y COMPUTACIÓN
 
 
 
### ## ## Sistemas Distribuidos
### ## ## Proyecto Final
### ## ##  
### ## ## Proyecto
### ## ## Sistema de mensajería 
### ## ## Librería SMACK-XMPP
### ## ##  
### ## ##  
### ## ## Grupo
### ## ## William Coronel Delgado
### ## ## Jorge García Hinojosa

### ## ##  
### ## ##  Guayaquil, Agosto 16, 2016
### ## ## 1st Term

### ## ## Definición del problema
 
Definir un sistema de mensajería instantánea con la habilidad de almacenar remotamente un log de conversaciones, teniendo en cuenta el problema que es definir el mejor middleware a usar en el proyecto para su diseño, elaboracion e implementacion de acuerdo a los parámetros realizados en la propuesta del proyecto.

## Solución Propuesta

Basándonos en el middleware XMPP, utilizamos la librería SMACK para Java ya que según las investigaciones realizadas posee un alto desarrollo del protocolo. Además de que esta librería se encuentra basado en XML. Además se utilizara PUB/SUB para generar las consultas realizadas por los usuarios de los mensajes enviados o mensajes en los grupos en que estén suscritos.

## Alcance

Sistema de mensajería realizado en Java el cual permite iniciar sesión y enviar mensajes a los usuarios dentro de la lista de contactos disponibles. Además del almacenamiento en archivos XML de los logs de conversaciones con estampas de hora y fecha para futuras referencias.

## Marco Teórico 	 		
			
Extensible Messaging and Presence Protocol, más conocido como XMPP (Protocolo extensible de mensajería y comunicación de presencia), es un protocolo abierto y extensible basado en XML, originalmente ideado para mensajería instantánea.
Con el protocolo XMPP queda establecida una plataforma para el intercambio de datos XML que puede ser usada en aplicaciones de mensajería instantánea. Las características en cuanto a adaptabilidad y sencillez del XML son heredadas de este modo por el protocolo XMPP.
Se encuentra documentado y se insta a utilizarlo en cualquier proyecto. Existen servidores y clientes libres que pueden ser usados sin coste alguno y sus ventajas son.
Descentralización: La arquitectura de las redes XMPP es similar a la del correo electrónico; cualquiera puede poner en marcha su propio servidor XMPP, sin que haya ningún servidor central.
Estándares abiertos La Internet Engineering Task Force ha formalizado el protocolo XMPP como una tecnología de mensajería instantánea estándar.
Seguridad: Los servidores XMPP pueden estar aislados de la red pública XMPP, y poseen robustos sistemas de seguridad. 
Flexibilidad: Se pueden hacer funcionalidades a medida sobre XMPP; para mantener la interoperabilidad, las extensiones más comunes son gestionadas por la XMPP Software Foundation.

Openfire es una poderosa plataforma de mensajería instantánea y servidor Chat que implementa el protocolo XMPP/Jabber. Openfire destaca por su simplicidad a la hora de instalarlo y administrarlo, también destaca su flexibilidad a la hora de personalización y integrabilidad con otras aplicaciones.		
Las características principales son las siguientes:	
Servidor Jabber implementado en Java.
Administración basada en un interface Web amigable.
Características adicionales desarrolladas e integradas a través de plugins. Plataforma independiente desarrollada puramente en Java.
Personalizable.
Seguro (SSL/TLS).
Abierto e ínter operable con otras plataformas XMPP.
Permite el registro de usuarios SIP desde cliente Jabber.

Smack es una API Open Source para clientes XMPP que está siendo usada tanto en dispositivos móviles como en grandes servidores.
Las principales ventajas son
Extremadamente fácil de usar pero al mismo momento con una poderosa API.
No hace falta programar al nivel de paquetes como otras librerías. Smack provee una interfaz para trabajar a alto nivel como por ejemplo las clases Chat y GroupChat, lo cual permite desarrollar de modo eficiente.
No hace falta estar familiarizado con el formato XMPP XML ni siquiera con XML.
Open Source bajo la licencia de Apache, lo cual habilita para poder incluir a Smack en aplicaciones comerciales y no-comerciales.
Desarrollada en Java aprovechando las características propias del lenguaje
Metodología 

Todo el proyecto es desarrollado sobre un servidor local, para lo cual se instaló el servidor OPENFIRE que es el que se encargará de manejar las conexiones entrantes, así como los mensajes enviados y recibidos.

La librería SMACK (XMPP para java) nos permitirá tener comunicación con el servidor OPENFIRE a través de distintos protocolos. Adicionalmente, esta librería nos provee de métodos para poder interceptar los mensajes enviados y recibidos desde y hacia el usuario que se encuentra loggeado a través de nuestra aplicación. Ya que contamos con acceso a los mensajes entrantes y salientes, en el código de la aplicación procesaremos cada uno de estos mensajes y luego de enviarlos a su destinatario final, los almacenaremos en un archivo XML para conservar un historial de cada conversación. El archivo XML nos servirá como una base de datos de clave-valor en la que el nombre del archivo es REMITENTE-DESTINATARIO y dentro del archivo se distinguirá quién envía el mensaje, la fecha y hoya y finalmente el mensaje como tal. 

El manejo de errores presentados en el desarrollo de la aplicación de mensajería instantánea fueron al necesitar los requerimientos para poder ejecutar la misma y con respecto a la sincronización no fue necesaria ya que la librería se encarga de realizar este proceso, la cual realiza un thread para cada conexión.

## Ejecución de la aplicación

Para la ejecución del proyecto, es necesario contar con la dirección de un servidor Openfire; en nuestro caso como el servidor es local, la dirección del mismo será “localhost”.

Por tratarse de una aplicación Java, sólo hace falta tener instalado JRE y la aplicación se ejecuta sin ningún problema, las dependencias se incluyen en la carpeta.

## Referencias

Bas Junquera, M. D. (2014). Implementación de un gadget OpenSocial para mensajería instantánea.
Villacampa Redón, J. L. (2010). Estudio integración sistema de mensajería instantánea en plataforma comunicaciones unificadas UPCcom.
Campuzano, R., & Pacalla, E. Servidor de Mensajería Instantánea en una Red de Área Local
Cano, A. F. (2007). Jabber & XMPP: protocolo de mensajería. Mundo Linux: Sólo programadores Linux, (95), 56-61.
López, J. (2009). Configuración de un servidor de chat. Todo linux: la revista mensual para entusiastas de GNU/LINUX, (105), 21-24.
Benages Pons, E. (2011). Aplicación web para la estimulación cognitiva.

## Repositorio

