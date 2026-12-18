---
title: "Dispositivos y ficha"
description: "Inventario de todos los equipos gestionados, con su estado de respaldo, modelo, versión de firmware y grupo."
curso: ["3.2","3.3","3.4"]
---

![Lista de dispositivos con filtros por estado. Las etiquetas «Sin guardar» y «Difiere de la base» señalan conflictos.](../../../assets/manual/03-dispositivos.png)

## Cómo usarlo

-   **Buscar y filtrar:** por nombre, IP, modelo, serie, versión o ubicación; por grupo, [nodo](/observar/analisis/#nodos) y marca; y por estado (ok, error, pendiente, startup ≠ running, fuera de línea base). Cada equipo lleva el logo de su marca (también en la ficha, el mapa, la consola y Ctrl K); la fila **MARCA** muestra cuántos hay de cada una y filtra con un toque. El menú **Marca** muestra unas 12 a la vista, con barra para bajar y un buscador arriba («Buscar marca»).
-   **Respaldar todos:** respalda todos los equipos (o los del grupo filtrado, o los marcados), 4 a la vez (se cambia en [Administración › Capacidad](/administracion/sistema/#capacidad), hasta 16). Se ve el progreso con su porcentaje: un panel con la barra, cuántos van correctos, con error, respaldándose y en cola, y quién se respalda ahora; cada fila de la lista dice su paso («Conectando…», «Leyendo la configuración…», «Guardando…») y se actualiza sola al terminar. El respaldo corre en el servidor: se puede salir de la página (la píldora con el porcentaje queda junto a «Dispositivos» en el menú) y al terminar avisa. **Cancelar** no lanza los que faltan; al terminar, los que dieron error salen con su motivo y **Reintentar** respalda solo esos. Un respaldo que falla por algo pasajero (el equipo cortó la sesión con el puerto respondiendo, la base de OpenNCCM ocupada) se comprueba y se reintenta solo; si el equipo rechaza la contraseña, se avisa sin reintentar. **Respaldo al volver a responder:** si un respaldo falló porque el equipo no respondía (o aceptaba la conexión y la cortaba enseguida), cada hora OpenNCCM mira si ya responde y, cuando vuelve, lo respalda solo; queda el evento «Respaldo al volver a responder». No se aplica a equipos desactivados, en mantenimiento, de un [recolector](/pro/recolectores/) ni con errores de credenciales.
-   **Acciones de la fila:** al pasar el ratón aparecen respaldar, consola, interfaz web y ping del equipo.
-   **Acciones masivas:** marque varias filas y use la barra inferior para respaldarlas, auditarlas, moverlas a un grupo, asignarlas a un nodo (**Asignar al nodo**), activarlas, desactivarlas o eliminarlas (administradores). Con [Recolectores por sede](/pro/recolectores/), **Asignar a una sede…** elige desde qué sede se respaldan.
-   **\+ Agregar** (admin): **Agregar un equipo** abre el formulario de alta en un panel lateral; **Importar CSV** abre la importación masiva; **Importar desde Zabbix** trae los hosts de Zabbix.

**Redes grandes:** con más de 400 equipos, la lista llega por páginas desde el servidor (15, 25, 50 o 100 por página), para que abra al instante aunque haya miles. El buscador busca entonces en todos los equipos al pulsar Intro.

## Importar desde CSV

El panel explica las columnas (`name,host,device_type,credential,group,port,protocol,location`; solo las tres primeras son obligatorias) y ofrece una plantilla para descargar. Al elegir el archivo muestra una **vista previa** con cada fila válida o su error (plataforma desconocida, credencial inexistente, puerto o protocolo no válidos, nombre repetido). Las filas con error se omiten y las válidas se importan; los grupos que no existen se crean.

![Importación desde CSV con su ayuda.](../../../assets/manual/04b-importar-csv.png)

## Importar desde Zabbix

Si los equipos ya están en Zabbix (6.0 o posterior), **\+ Agregar › Importar desde Zabbix** los crea sin escribirlos uno a uno:

1.  **Conectar:** la dirección de la interfaz web de Zabbix y un **token de API** (en Zabbix 7: Usuarios › Tokens de API; en 6.0: Administración › General › Tokens de API), o un usuario y su contraseña. Basta con un usuario de solo lectura que vea los hosts. El token y la contraseña no se guardan; la dirección sí. Si Zabbix usa un certificado autofirmado, desmarque *Verificar el certificado*.
2.  **Elegir los grupos:** salen los grupos de Zabbix con cuántos hosts tiene cada uno y cuántos son nuevos. Marque los que quiere migrar (o *Marcar todos*); solo se importan los equipos de esos grupos.
3.  **Quitar equipos:** la lista muestra los hosts de los grupos marcados con su nombre, dirección (IP de la interfaz principal, o su nombre DNS), descripción, grupos de Zabbix y la **plataforma** deducida de las plantillas y el inventario de Zabbix (por ejemplo «Mikrotik by SNMP» → MikroTik RouterOS). Las que no se reconocen quedan como «Genérico» con la marca *revisar*; cada una se puede cambiar. Desmarque los que no quiera traer; se puede filtrar por texto. No se marcan los que ya existen en OpenNCCM (mismo nombre o dirección), los que no tienen dirección ni los desactivados en Zabbix.
4.  **Importar:** se guardan el nombre, la dirección (SSH, puerto 22), la descripción en *Notas* y, si Zabbix tiene inventario, el modelo, el n.º de serie y la ubicación. Opcionalmente, una credencial y un grupo para todos.

Las credenciales SSH no están en Zabbix. Si no elige una para todos, los equipos se crean **desactivados** (no se respaldan ni generan errores) hasta que edite cada uno, le asigne su credencial y su grupo, y lo active. Para activar varios a la vez, márquelos en la lista de Dispositivos y pulse **Activar**. Volver a importar más adelante solo añade los hosts nuevos.

## Alta de un dispositivo

| Campo | Descripción |
| --- | --- |
| Nombre | Identificador único (por ejemplo el hostname). |
| IP / hostname | Dirección de gestión. Debe ser la misma desde la que el equipo envía syslog. |
| Fabricante / sistema operativo | Perfil de la plataforma (134 opciones agrupadas por fabricante). Define los comandos que se usan. |
| Protocolo y puerto | SSH (22) o Telnet (23). Telnet solo en plataformas que lo admiten. |
| Credencial y grupo | Perfil de usuario/contraseña y grupo del equipo. Puede crear un grupo nuevo desde aquí mismo con «…o crear un grupo nuevo». También se administran en **Dispositivos → Grupos**. |
| Nodo | Lugar del equipo (torre, sucursal, centro de datos). Se elige de la lista o con «+ Crear nodo nuevo…». Ver [Nodos](/observar/analisis/#nodos). |
| Tipo en el mapa | (Administradores) Router, switch, antena / AP o firewall, si el mapa lo pone en la columna equivocada. **Automático** lo deduce del modelo; las antenas MikroTik (RB911, SXT, LHG…) y un MikroTik con una wlan o wifi activa cuentan como inalámbricos. |
| ¿Tiene interfaz web? | **Sí** (por omisión) muestra el botón **Interfaz web** del equipo; se puede indicar su dirección si no es `https://IP/`. **No** oculta el botón para los equipos sin página de administración (muchos switches de acceso, servidores Linux…). Se puede cambiar después en **Editar**. |
| Comando de respaldo personalizado | Opcional: sustituye al comando del perfil (útil con el perfil «Genérico SSH» o versiones con otra sintaxis). |
| Habilitado | Si se desmarca, el equipo queda **aislado**: OpenNCCM no se conecta con él por ninguna vía (respaldos, consola, Multi-equipo, recetas, solicitudes de cambio, firmware, imagen .fxi ni la API) hasta que se vuelva a activar. Sus respaldos y su historial se conservan. |
| Revertir automáticamente | Deshace los cambios no autorizados que se detecten (ver [Reversión](/cambios/reversion/)). |

![Formulario de alta.](../../../assets/manual/04-dispositivo-nuevo.png)

## Ficha del dispositivo

Reúne todo sobre un equipo en pestañas: **Resumen** (inventario, línea base, ciclo de vida y últimas versiones), **Versiones**, **Cumplimiento**, **Vulnerabilidades**, **Firmware** y **Eventos**, y **Respaldos** en los [MikroTik](#mikrotik-backup-y-rsc) y [WatchGuard](#watchguard-configuración-xml-e-imagen-completa-fxi). Arriba están **Consola**, **Interfaz web** y **Respaldar ahora**; el menú **⋯** agrupa auditar, buscar CVE, actualizar firmware, editar, comparar con otro equipo, ver las diferencias con la línea base, volver a ella o **quitarla** (si el equipo aún no tiene línea base, permite marcar la última versión) y eliminar. **Quitar línea base…** (también en el aviso «Difiere de la base») la desactiva igual que se activó, a mano: el equipo deja de avisar hasta que se marque otra, no se borra ninguna versión ni se toca el equipo, y queda en Auditoría. Para eliminar un equipo hay que escribir su nombre, porque se borra con todo su historial.

**Equipo desactivado.** En lugar de «En línea» dice **Desactivado** y no ofrece Consola, Interfaz web ni Respaldar ahora: el equipo está aislado y OpenNCCM no se conecta con él. Un administrador lo vuelve a activar con **Activar**, en la propia ficha. En la lista de Dispositivos, al marcar varios equipos, **Activar** y **Desactivar** lo hacen con todos a la vez (solo administradores; queda en Auditoría). **Eliminar…**, en la misma barra, borra los equipos marcados (uno o varios) con sus versiones, resultados y eventos: hay que escribir ELIMINAR para confirmar y no se puede deshacer.

**Ping desde la lista.** Al pasar el puntero sobre un equipo, junto a Consola, Interfaz web y Respaldar ahora está **Ping**: el servidor de OpenNCCM le envía tres paquetes y una ventanita dice si **Responde** o **No responde**, con la pérdida y el tiempo medio. Está también cuando el equipo tiene error de respaldo, para ver de un clic si sigue en la red.

### Salud del equipo

Desde la 2.46, cada respaldo lee también, con órdenes de solo lectura, cuánto tiempo lleva encendido el equipo, el uso de CPU, el uso del disco o la flash y la temperatura. La pestaña **Resumen** lo muestra en la tarjeta **Salud**, junto con las fuentes y los ventiladores de la [parte de atrás](#parte-de-atrás-fuentes-y-ventiladores) («2 bien», o cuáles fallan). Un valor por encima del límite sale en rojo.

![Tarjeta «Salud» en la ficha de un equipo: encendido, CPU, disco, temperatura, fuentes y ventiladores.](../../../assets/manual/salud-ficha.png)

Se lee en MikroTik, Cisco IOS, IOS-XE y NX-OS, Junos, Huawei, Extreme EXOS, FortiGate, Linux, pfSense y OPNsense, airOS, EdgeRouter, VyOS y FastPath. No todos los equipos dan todos los datos: la tarjeta muestra lo que el equipo informa.

La campana avisa una vez por cambio, no en cada respaldo:

-   **Reinicio:** el equipo lleva encendido menos que en la lectura anterior. Si en el mismo respaldo cambió la versión de firmware, es solo informativo (info); si no, un aviso (warning).
-   **Disco o flash** por encima del límite: 90 % de fábrica (warning; major desde el 97 %).
-   **Temperatura** por encima del límite: 80 °C de fábrica (warning).
-   **Una fuente o un ventilador** que pasa a fallar (major).

El uso de CPU se muestra pero no avisa: una sola lectura en cada respaldo no dice si el equipo está cargado de verdad. Los límites y el interruptor de estos avisos están en [Ajustes → Notificaciones](/administracion/ajustes/#salud-de-los-equipos).

### Equipos retirados (dañados o reemplazados)

Cuando un equipo se daña, se reemplaza por otro que hará su misma función o se da de baja, no hace falta borrarlo: en su ficha, menú **⋯ → Retirar o reemplazar…** (solo administradores). Se elige el motivo (dañado, reemplazado, devuelto u otro) y, si se quiere, una nota.

-   El equipo se renombra con un número de secuencia por nombre: el primero que se retira de `SW-CORE-01` queda como `SW-CORE-01 (1)`, el siguiente como `SW-CORE-01 (2)`, y así.
-   Queda **sin dirección**: el nombre y la IP quedan libres para el equipo nuevo. El nombre y la IP originales se guardan y se puede buscar por ellos (en Dispositivos, en Retirados y con Ctrl K).
-   Queda **desactivado y aislado** (OpenNCCM no se conecta con él) y fuera de todo lo activo: panel, mapa, alarmas, informes, tareas y la API. Sus alarmas abiertas se cierran y sus versiones no se purgan.
-   Conserva **todo su historial** para auditarlo: versiones y respaldos, cumplimiento, vulnerabilidades, eventos y puertos.
-   Con **Dar de alta el equipo que lo reemplaza** (activado por omisión), en el mismo paso se crea el equipo nuevo con el nombre, la IP, el tipo, la credencial, el grupo, el nodo y la ubicación del retirado, y se lanza su primer respaldo. Su ficha dice a quién reemplaza y ofrece **Comparar** su respaldo con el último del retirado, para ver si quedó configurado igual.

Los retirados se ven en **Dispositivos › Retirados**, con su nombre e IP originales, el motivo, quién y cuándo lo retiró y qué equipo lo reemplazó. Un retirado no se edita: con **Reincorporar** vuelve al servicio con el nombre y la IP que se indiquen (por omisión, los originales, si están libres) y, si se marca, activado.

### Intercambio o reemplazo del aparato en la misma ficha

La ficha es la del lugar (nombre, IP, ubicación) y conserva todo su historial; el aparato se reconoce por su **número de serie**, que se guarda en cada copia (versiones, .fxi, .backup/.rsc). Si en un respaldo cambia la serie (un RMA, o dos equipos que se cambiaron de lugar):

-   La versión nueva se guarda aunque la configuración sea igual, marcada «equipo nuevo · serie …», y sale el aviso **Equipo reemplazado**. Si esa serie estuvo en otra ficha, dice **de dónde viene**; cuando se respalda la otra, las dos dicen **intercambiado con**. En la línea de tiempo se ve dónde cambió el aparato.
-   La última copia de texto y la última copia completa del aparato anterior quedan **protegidas**.
-   **No se puede revertir a una copia de otro aparato**: ni al pedirlo, ni al aprobar una solicitud, ni automáticamente. Antes de enviar una reversión OpenNCCM vuelve a leer la serie; si contesta otro aparato, no envía nada. Las copias del anterior se pueden ver, descargar y comparar.
-   No se hereda lo del aparato anterior: la línea base (si ese aparato vuelve, vuelve la suya), los puertos vistos, la licencia y los permisos comprobados. Se hace enseguida una copia completa del aparato nuevo.
-   En una OLT ZTE C300/C320 la serie es la de la tarjeta de control: si la mayoría de las demás tarjetas sigue igual, avisa «Tarjeta de control cambiada» y la trata como la misma OLT.

![Aviso en la ficha cuando cambia el aparato: serie anterior y nueva.](../../../assets/manual/equipo-reemplazado.png)

Para dar de baja un equipo y dar de alta otro con otra ficha, use [Retirar o reemplazar](#equipos-retirados-dañados-o-reemplazados).

![Ficha del dispositivo R1, pestaña Resumen.](../../../assets/manual/05-dispositivo.png)

### Puertos del equipo

Entre la cabecera y las pestañas, una **franja de puertos** dibuja el frente del equipo con un icono por puerto en su orden físico: RJ45 para cobre y jaula SFP para fibra (vacía si no tiene módulo). En los equipos grandes van en dos filas, los impares arriba y los pares abajo. Al tocar un puerto se ven su estado, tipo, descripción, velocidad, dirección y vecino; «Ver todos los puertos» abre la pestaña **Puertos**, con la tabla *Interfaces* (filtros Todos, Activos, Inactivos, Fibra y, en equipos grandes, Apagados y Cobre; **Exportar CSV**) y una tarjeta del puerto con **Lo que dice el respaldo**: la línea de la configuración y la línea de estado que explican su color.

| Color | Significa |
| --- | --- |
| Verde | Activo: tiene enlace. |
| Gris | Habilitado sin enlace (o, si la plataforma no da el estado, habilitado sin más). |
| Ámbar con borde discontinuo | Apagado en la configuración (`disabled=yes`, `shutdown`). |
| Jaula vacía | Puerto de fibra sin módulo SFP. |

El frente se dibuja como el del modelo: una fila en routers y switches pequeños (hEX, RB4011 con su separación tras el puerto 5, US-8, firewalls de escritorio) y dos filas en los grandes, en bloques como en el equipo (CRS326 de 4 en 4 con los SFP+ abajo a la derecha; UniFi y EdgeSwitch de 24/48 y Cisco de 6 en 6 con los SFP de dos en dos). Los modelos que OpenNCCM no conoce se dibujan según cuántos puertos tienen.

La configuración solo dice si un puerto está apagado; el enlace se lee en la misma conexión del respaldo («leído en el respaldo de hace…»), con la orden de cada plataforma:

| Plataforma | Orden |
| --- | --- |
| MikroTik RouterOS | `/interface ethernet print` y `monitor` (estado, velocidad, módulo SFP) |
| Cisco IOS/IOS-XE, Arista, Dell, TP-Link, Ruckus y la mayoría de switches con CLI tipo Cisco | `show interfaces status` (o `show interface status/brief`) |
| Ubiquiti EdgeSwitch y UniFi (FastPath) | `show interfaces status all` |
| Huawei, H3C, HPE Comware | `display interface brief` |
| HPE ProCurve / Aruba OS-Switch · Aruba AOS-CX | `show interfaces brief` · `show interface brief` |
| Cisco NX-OS · ASA/FTD · WLC | `show interface status` · `show interface ip brief` · `show port summary` |
| Juniper · Extreme EXOS · Nokia SR OS | `show interfaces terse` · `show ports no-refresh` · `show port` |
| OLT ZTE ZXA10 (C300, C320…) | PON: `show gpon onu state` (activo si tiene al menos una ONU en línea; dice «12 de 14 ONU en línea» y cuántas en LOS, DyingGasp u OffLine) · uplinks: `show interface gei_…/xgei_…`. Solo se guarda la cuenta por PON, no los datos de los clientes. |
| Extreme VOSS / Fabric Engine (VSP) | `show interfaces gigabitEthernet` (columna OPERATE de STATUS) |
| EdgeRouter, USG, VyOS | `show interfaces` (columna S/L) |
| FortiGate · Palo Alto · Check Point | `get system interface physical` · `show interface all` · `show interfaces all` |
| WatchGuard Fireware | `show status-report` (solo la sección «Physical Interfaces Link Status»; basta Device Monitor) |
| Linux, Ubuntu, airOS, airFiber, UniFi AP · pfSense, OPNsense | `/sys/class/net` · `ifconfig -a` |

Si el equipo no responde a ninguna, los puertos salen de la configuración en gris (apagado o habilitado) con el aviso «sin estado de enlace».

### OLT ZTE C300 y C320: el chasis entero

En las OLT ZXA10 C300 y C320 la cabecera muestra el chasis completo, sin barra de desplazamiento: la C300 con las tarjetas de pie (ranuras 2 a 20, cada una con su número, sus puertos y su tipo: GTGH, SCXN, HUVQ, GUFQ…) y la C320 acostada, en filas, con la fuente abajo. Las controladoras (SCXN, SMXA) llevan una luz: **verde** si está activa y **ámbar** si está en espera (de `show card`); las ranuras vacías salen con borde punteado. El número de una ranura va en **rojo** cuando las ONU sin señal pasan del 10 % de las dadas de alta en ella (las de un PON apagado no cuentan).

Al tocar una ranura, a la derecha salen sus puertos con las ONU en línea / dadas de alta de cada uno, y debajo el puerto elegido («15 de 22 ONU en línea · 7 sin señal»). **Ver las N ONU de este puerto** abre la pestaña **Puertos** con ese puerto, cuya tarjeta lista sus ONU del respaldo (número, tipo y serie). **Ver todos los puertos** abre **Puertos** filtrada por la ranura elegida; la ✕ del filtro la quita. Las demás OLT ZTE (C220, C350…) siguen con la franja de puertos.

### Parte de atrás: fuentes y ventiladores

El botón **Atrás** de la franja muestra las **fuentes de alimentación** y los **ventiladores** del equipo: en verde los que funcionan (fuente con corriente, ventilador girando) y en rojo los que fallan o están sin corriente; con borde discontinuo, los que no están instalados. Así se ve de un vistazo si un equipo con dos fuentes tiene las dos conectadas. Si alguna falla, la franja lo avisa también desde el frente («Sin corriente o con fallo: PSU 2», «Ventilador parado: Fan 3») y el botón Atrás lleva un punto rojo. Se lee en el respaldo con la orden de cada fabricante: MikroTik `/system health print`, Cisco `show environment all`, Juniper `show chassis environment`, Huawei `display power` y `display fan`, HPE `show system fans/power-supply`, Aruba AOS-CX y Arista `show environment …`, FastPath `show environment`, Extreme EXOS `show fans/power`, Extreme VOSS / Fabric Engine `show sys-info` (secciones «Power Supply Info» y «Fan Info») y FortiGate `execute sensor list`. Los equipos que no informan de ello por SSH (por ejemplo, los routers pequeños sin ventiladores) lo indican en la vista Atrás.

En los equipos que tienen los puertos detrás, como el **WatchGuard Firebox T40**, la ficha se abre por **Atrás** y muestra el equipo como es: consola serie, los dos USB, los puertos con su rótulo (0/WAN, 1/LAN, 2, 3, 4-PoE), Reset, el interruptor y la entrada de corriente. **Frente** muestra sus luces (Failover, las de cada puerto, Status, Mode, Attn y encendido); pulsar las luces de un puerto lo elige. En WatchGuard el nombre de la interfaz, si está habilitada y su IP o las VLAN que pasan por el puerto salen de la configuración; el enlace y la velocidad, de `show status-report`. Atrás, el puerto con enlace sale en verde; delante se enciende la luz de su velocidad: la de 1000 en amarillo y la de 10/100 en verde, como en el equipo. **Mode** se ve verde si alguna interfaz externa tiene enlace y parpadea si ninguna lo tiene; **Status** queda apagada, porque en el Firebox solo se enciende 30 segundos cuando alguien entra por la Web UI o la CLI. Cada luz explica su estado al pasar el ratón.

![Pestaña Cumplimiento: reglas agrupadas por política, con «Corregir N».](../../../assets/manual/05c-dispositivo-cumplimiento.png)

## MikroTik: .backup y .rsc

La ficha de un MikroTik tiene la pestaña **Respaldos** con las tres formas de respaldo de RouterOS, y OpenNCCM guarda las tres:

| | Configuración (texto) | .backup | .rsc |
| --- | --- | --- | --- |
| **Qué es** | `/export terse` en cada respaldo: se compara versión a versión y avisa de cada cambio | Copia binaria y cifrada de todo el equipo, con usuarios, contraseñas y certificados | El script de `/export file=`. Se lee como texto |
| **Sirve para** | Ver qué cambió, cumplimiento, configlets | Solo este mismo equipo o uno idéntico | Este equipo u otro (revise los nombres de las interfaces) |
| **Credencial** | Basta una de solo lectura | Con permisos para crearlo | Con permisos para crearlo |

**Archivos del equipo (.backup y .rsc):**

-   **Cuándo:** **Al cambiar** (de fábrica, ver [Copias completas «Al cambiar»](#copias-completas-al-cambiar-y-copias-protegidas)), **Semanal**, **Diario** o **Solo manual**, con **Crear ahora** para hacerlo en el momento. Los semanales y diarios se crean a las 03:30, de a tres equipos a la vez.
-   **Credencial:** la del equipo u otra solo para esto. Antes de crear nada, OpenNCCM lee los permisos (policy) del grupo de la cuenta en el equipo y el espacio libre: con una cuenta de solo lectura no toca el equipo y lo avisa; si solo puede el .rsc, trae ese. **Comprobar permisos** lo revisa sin crear nada.
-   **Clave del .backup:** RouterOS cifra el .backup con ella (8 a 32 letras, números, `.` `_` `-`); vacía, OpenNCCM genera una. Se guarda cifrada junto a cada .backup. Sin ella no se puede restaurar.
-   **Qué hace en el equipo:** crea los dos archivos, espera a que terminen de escribirse, los trae por SFTP (dentro de SSH: no abre puertos), los borra del equipo y comprueba que no quedó nada. Solo borra sus propios archivos. Un equipo gestionado por Telnet necesita pasar a SSH.
-   **Cuántos:** se guardan los últimos N, el .backup cifrado con su clave; los más viejos se borran solos, salvo los protegidos (candado).

En la lista de respaldos, cada copia se descarga (**.backup** y **.rsc**) y tiene **Cómo restaurar**; los administradores además la pueden **Proteger** (o quitarle la protección) y **Borrar**. Las versiones de texto tienen **Ver**, **Comparar** y **Descargar**. **Cómo restaurar** explica los pasos: subir el .backup al equipo (en WinBox, arrastrarlo a Files, o por SFTP) y cargarlo con su clave (**Mostrar la clave**; queda en [Auditoría](/administracion/auditoria/) quién la vio, y la clave nunca va dentro de ningún archivo descargado), o aplicar el .rsc sobre una configuración vacía o encima de lo que tiene. Use la copia de la misma versión de firmware que tenga el equipo donde va a restaurar (la columna Versión la dice): entre versiones distintas, RouterOS puede no cargarla entera.

:::caution[El .backup trae la identidad del equipo]
Trae también las direcciones MAC, usuarios y certificados del equipo original: no lo use en otro equipo que siga en la misma red.
:::

Probado con RouterOS 6.49 y 7.24, restaurando el .backup en el equipo.

![Pestaña Respaldos de un MikroTik: configuración en texto, .backup y .rsc.](../../../assets/manual/mikrotik-respaldos.png)

![Cómo restaurar un .backup o un .rsc.](../../../assets/manual/mikrotik-restaurar.png)

## WatchGuard: configuración (XML) e imagen completa (.fxi)

La ficha de un Firebox tiene la pestaña **Respaldos** con los dos tipos de respaldo de WatchGuard:

| | Configuración (XML) | Imagen completa (.fxi) |
| --- | --- | --- |
| **Qué guarda** | Políticas, interfaces, VLAN, NAT, VPN, alias, usuarios y ajustes | Todo lo anterior, más los certificados con sus claves privadas, la feature key, las contraseñas y la información propia de ese Firebox. No el sistema operativo: desde Fireware 12.2.1 la imagen no lo incluye, y por eso pesa alrededor de 1 MB; para restaurarla, el Firebox debe tener una versión de Fireware compatible |
| **Qué no guarda** | La feature key (OpenNCCM la guarda aparte), los certificados con sus claves, las contraseñas propias del equipo y el Fireware OS | — |
| **Cuándo** | En cada respaldo; no cambia nada en el Firebox | Al cambiar (de fábrica), semanal, diaria (a las 03:00) o solo a mano |
| **Credencial** | Basta una de solo lectura (Device Monitor) | De administrador (Device Administrator) |
| **Úsela para** | Ver qué cambió, auditar el cumplimiento y llevar la configuración a otro Firebox (de reemplazo o de otro modelo) con Policy Manager | Recuperar el mismo Firebox tras un fallo, un restablecimiento de fábrica o una actualización que salió mal. No sirve para otro equipo: WatchGuard la considera única de cada Firebox |

Al configurar la imagen se elige la credencial de administrador, la **clave de cifrado** (8 a 15 caracteres, el máximo que admite Fireware; **Generar** crea una de 15; sin ella no se puede restaurar), la dirección por la que el Firebox llega a OpenNCCM (se detecta sola) y cuántas imágenes guardar; se conservan las últimas. **Probar conexión** pide al Firebox que suba su configuración al receptor, sin crear ninguna imagen.

Fireware solo entrega la imagen subiéndola por FTP. Para eso OpenNCCM abre un **receptor FTP temporal** solo mientras dura el respaldo (puerto 2121 y pasivos 50000–50010, configurables): acepta únicamente la IP del Firebox, con usuario y contraseña de un solo uso, y se cierra al recibir el archivo o a los 5 minutos. Si el servidor usa `ufw`, abre esos puertos solo para el Firebox y los cierra al terminar (si el servicio se detuviera, la regla se quita sola a los 6 minutos). En el Firebox se ejecuta `backup image`, `export image … to ftp://…` y `delete backup`: no queda ninguna copia en el equipo.

:::caution[Otro cortafuegos en el camino]
Si hay un cortafuegos entre el Firebox y OpenNCCM, permita el puerto 2121 y los pasivos 50000–50010 (TCP) desde el Firebox hacia el servidor.
:::

Si la imagen falla, la pantalla muestra el mensaje exacto del Firebox y qué revisar (cortafuegos, dirección, política del Firebox o credencial sin permiso). Si falla dos veces seguidas se abre la alarma **«Imagen .fxi sin crear»**; el respaldo XML no se ve afectado.

Cada archivo se descarga en su formato (`EQUIPO_v48.xml`, `EQUIPO_img-12.fxi`), nunca en .zip; **Descargar .xml y .fxi** baja los dos. La clave no va dentro de ningún archivo: solo los administradores la ven, en **Cómo restaurar**, y queda en [Auditoría](/administracion/auditoria/) quién la vio. Para restaurar la imagen: Fireware Web UI › **Sistema › Backup and Restore Image**, importar el .fxi y escribir su clave.

## Copias completas «Al cambiar» y copias protegidas

Desde la 2.45.5, el .fxi de WatchGuard y el .backup/.rsc de MikroTik se hacen por omisión **Al cambiar**: después de cada respaldo de configuración que encuentra cambios (o el primero, o con otro firmware u otro aparato). Si no hubo cambios no se hacen, salvo la primera y una de seguridad cada 30 días (estos archivos guardan contraseñas, certificados y la feature key, que el respaldo de texto no ve cambiar). Nunca se hacen dos en menos de 10 minutos. Los equipos que tenían «Semanal» pasaron una sola vez a «Al cambiar»; «Diario» y «Solo manual» se respetan.

Cuando un respaldo trae **otra versión de firmware**, la última copia de texto de la versión anterior queda etiquetada («Antes de firmware …») y protegida, y su última copia completa también. Las protegidas llevan un candado, no cuentan para «Guardar los N últimos» ni se borran con la retención: un equipo de reemplazo puede venir con otra versión y conviene restaurar la copia de la misma. Solo un administrador las protege, les quita la protección o las borra (queda en [Auditoría](/administracion/auditoria/)). Vale también cuando el firmware se actualiza desde OpenNCCM.

## Interfaz web del equipo

El icono de globo (junto al de la consola) y el botón **Interfaz web** de la página del equipo abren su página de administración en una ventana aparte. Por omisión se usa `https://IP-del-equipo/`; si el equipo usa otra dirección o puerto (por ejemplo `http://10.0.0.1:8080`), escríbala en **Editar → ¿El equipo tiene interfaz web? → Dirección**. Si el equipo no tiene web, marque **No** en esa misma pregunta y el botón deja de mostrarse. OpenNCCM no interviene en esa conexión: el navegador se conecta directamente al equipo.

:::note[Seguridad]
La consola usa la misma sesión que la página (no funciona desde otros sitios web), se cierra tras 15 minutos sin escribir (máximo 4 horas), y cada apertura, intento fallido, comando prohibido o peligroso, enlace compartido y cierre queda en **Auditoría**. Solo funciona con equipos configurados por SSH.
:::
