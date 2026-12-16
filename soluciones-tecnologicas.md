# Estudio de soluciones tecnológicas

## Proyecto Noroeste Diseño S.L.

## 1. Criterios de elección

Se busca la solución que mejor encaja con el cliente, no la más avanzada. Se tienen en cuenta estas restricciones:

| Restricción | Qué implica para la elección |
| --- | --- |
| Máximo 8.000 € | Mejor software libre y sin pagar por usuario. |
| Máximo seis semanas | Soluciones conocidas y fáciles de montar. |
| Reutilizar servidor y NAS | Que funcionen con los equipos actuales. |
| No hay departamento informático | Que sea fácil de mantener y avise si falla. |
| Poder ampliarse | Que se puedan añadir trabajadores sin cambiarlo todo. |

## 2. Almacenamiento centralizado de documentos

| Característica | Samba | Nextcloud |
| --- | --- | --- |
| Finalidad | Compartición de archivos en red | Plataforma de almacenamiento y colaboración |
| Licencia | Software libre | Edición comunitaria de código abierto |
| Coste | Gratis | Gratis |
| Acceso mediante navegador | No de forma nativa | Sí |
| Integración con Windows | Mediante SMB, como unidad de red | Mediante cliente de sincronización o WebDAV |
| Recursos | Pocos | Más, necesita servidor web y base de datos |
| Complejidad | Depende de la configuración | Requiere desplegar y mantener una aplicación web |

- Samba: es sencillo y va bien con archivos grandes en la red de la oficina. No se puede usar desde el navegador.
- Nextcloud: se puede usar desde el navegador y el móvil. Con archivos muy grandes sincronizar en cada equipo es incómodo y hay más cosas que mantener.

Se elige Samba. Cumple lo que se pide, una ubicación compartida desde los equipos, y es más fácil de mantener.

Enlaces: [Samba](https://www.samba.org/) y [Nextcloud](https://nextcloud.com/)

## 3. Gestión de usuarios y permisos

| Característica | Samba como controlador de dominio | Active Directory en Windows Server |
| --- | --- | --- |
| Finalidad | Cuentas y grupos centralizados | Cuentas y grupos centralizados |
| Licencia | Software libre | Licencia de pago |
| Coste | Gratis | Licencia del servidor y una por cada usuario |
| Baja de un trabajador | Se hace en un solo sitio | Se hace en un solo sitio |
| Permisos por grupo | Sí | Sí |
| Integración con Windows | Los equipos Windows 11 Pro se unen al dominio | Nativa |
| Complejidad | Más difícil de configurar | Más fácil y con más documentación |

- Samba como controlador de dominio: no tiene coste y va unido al almacenamiento. Es más difícil de configurar.
- Windows Server: es lo más habitual y tiene más ayuda, pero las licencias gastan buena parte del presupuesto.

Se elige Samba como controlador de dominio. Cada trabajador tiene su cuenta, se retira el acceso en un solo sitio y se crean grupos (administración, dirección y técnico) para que facturación y nóminas solo las vea quien debe.

Enlaces: [Samba como controlador de dominio](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller) y [Windows Server](https://www.microsoft.com/es-es/windows-server)

## 4. Copias de seguridad automatizadas

| Característica | restic | Veeam Agent (versión gratuita) |
| --- | --- | --- |
| Finalidad | Copias cifradas con comandos | Copias con interfaz gráfica |
| Licencia | Software libre | Gratuita con límites |
| Coste | Gratis | Gratis. La gestión central es de pago. |
| Copia diaria | Sí, programada | Sí |
| Restaurar 30 días | Sí | Sí |
| Destinos | NAS y nube | NAS, disco y algunas nubes |
| Complejidad | Hay que preparar un script | Fácil de usar |

- restic: copia cifrada y se puede enviar a la nube sin problemas. No tiene interfaz gráfica.
- Veeam: es fácil de usar, pero la versión gratuita tiene límites.

Se elige restic. Se hace una copia al día en el NAS actual y otra en la nube, para no perder la información de los clientes aunque pase algo en la oficina. La nube tiene un pequeño coste al mes.

Enlaces: [restic](https://restic.net/), [Veeam Agent](https://www.veeam.com/products/free/backup-recovery.html) y [Backblaze B2](https://www.backblaze.com/cloud-storage)

## 5. Acceso remoto seguro

| Característica | WireGuard | OpenVPN |
| --- | --- | --- |
| Finalidad | VPN sencilla para conectar desde fuera | VPN muy extendida |
| Licencia | Software libre | Edición comunitaria libre |
| Coste | Gratis | Gratis |
| Cifrado | Sí | Sí |
| 6 conexiones a la vez | Sí | Sí |
| Cliente para Windows 11 | Oficial | Oficial |
| Complejidad | Configuración corta. Las claves se crean a mano. | Más opciones y certificados, más difícil |

- WireGuard: es rápido y fácil de configurar. Las claves de cada usuario se gestionan a mano.
- OpenVPN: es más flexible, pero más complicado.

Se elige WireGuard. Cifra las comunicaciones, aguanta las 6 conexiones y no cuesta nada. Como hay pocos usuarios remotos, gestionar las claves a mano es aceptable.

Enlaces: [WireGuard](https://www.wireguard.com/) y [OpenVPN](https://openvpn.net/community/)

## 6. Monitorización de sistemas y servicios

| Característica | Zabbix | Uptime Kuma |
| --- | --- | --- |
| Finalidad | Vigilar servidores, red y servicios | Comprobar si un servicio responde |
| Licencia | Software libre | Software libre |
| Coste | Gratis | Gratis |
| Avisos por correo | Sí | Sí |
| Panel de estado | Sí | Sí, muy sencillo |
| Disco, memoria y NAS | Sí | No |
| Complejidad | Más largo de configurar | Se instala en poco tiempo |

- Zabbix: avisa y tiene panel, y además vigila el espacio en disco y el NAS. Tarda más en montarse.
- Uptime Kuma: es muy fácil, pero no detecta problemas internos como un disco casi lleno.

Se elige Zabbix. Con una sola herramienta se tienen los avisos y el panel. Si no diera tiempo, Uptime Kuma sería la opción más sencilla.

Enlaces: [Zabbix](https://www.zabbix.com/) y [Uptime Kuma](https://github.com/louislam/uptime-kuma)

## 7. Propuesta tecnológica global

| Ámbito | Tecnología | Finalidad | Requisitos |
| --- | --- | --- | --- |
| Almacenamiento | Samba | Guardar los documentos en una ubicación compartida | RF01, RNF01, RNF05 |
| Usuarios y permisos | Samba como controlador de dominio | Una cuenta por trabajador y permisos por grupo | RF02, RF03 |
| Copias de seguridad | restic | Copia diaria y restauración de 30 días | RF04, RF05 |
| Acceso remoto | WireGuard | Conexión cifrada desde fuera | RF06, RNF03, RNF04 |
| Monitorización | Zabbix | Avisos y panel de estado | RF07, RF08 |

### 7.1. Integración

Las soluciones se pueden integrar en la misma infraestructura:

- Los usuarios y el almacenamiento son el mismo Samba, así que los grupos se usan directamente como permisos de las carpetas.
- restic copia los datos del servidor al NAS y a la nube.
- WireGuard permite entrar a la red de la oficina y allí se usa la misma cuenta y los mismos permisos.
- Zabbix vigila todo lo anterior.
- Todo es software libre y funciona sobre Linux, lo que facilita el trabajo a los tres técnicos.

### 7.2. Puntos a tener en cuenta

- Los 4 TB del NAS son en total. Con RAID no hay 4 TB útiles, así que habrá que comprar discos. Hay que confirmar si los 8.000 € incluyen hardware.
- Restaurar 2 TB por una red Gigabit tarda varias horas. Para cumplir RNF02 hace falta una copia local lista para usar.
- Todo depende de un servidor de cinco años. Hay que comprobar su estado.
- Los equipos necesitan Windows 11 Pro para unirse al dominio.
