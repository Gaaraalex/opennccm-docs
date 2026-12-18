---
title: "Informes"
curso: ["10.5"]
---

Cada informe es una tarjeta con **Ver** (en pantalla, con el periodo de 7, 30, 90 días o un año cuando aplica) y **CSV** (UTF-8, se abre directamente en Excel). Los administradores pueden **enviarlos por correo ahora** o **programar el envío**.

| Informe | Contenido |
| --- | --- |
| Inventario | Nombre, IP, fabricante, modelo, serie, versión, grupo, estado, conflictos y línea base |
| Cambios de configuración | Cada versión nueva con fecha, origen, usuario y líneas |
| Cumplimiento | Resultado por equipo, política y regla |
| Conflictos startup ≠ running | Equipos con cambios sin guardar |
| Fuera de línea base | Equipos con línea base y si se desviaron |
| Fin de vida (EOL/EOS) | Fechas y estado de cada equipo |
| Vulnerabilidades | CVE por equipo |
| Licencias por vencer | Servicios de la licencia de cada equipo (hoy, la feature key de WatchGuard) que vencen en los próximos 90 días o ya vencieron, lo más urgente primero |
| Puertos sin uso | Puertos de acceso de los switches sin enlace hace más de 30, 60 o 90 días ([ver abajo](#puertos-sin-uso)) |
| Documento de la red | PDF o Word con lo que OpenNCCM sabe de la red. Desde la 2.45 es parte de [Informes profesionales](/pro/informes/) ([ver abajo](#documento-de-la-red)) |
| Equipos del mapa | Los equipos que se ven en el mapa (vecinos LLDP/CDP/MNDP y RoMON) cruzados con Dispositivos: cuáles ya están agregados y respaldados y cuáles no, con el alta automática de los que faltan ([ver abajo](#equipos-del-mapa)) |
| Solicitudes de cambio | Quién pidió, quién aprobó y el resultado |
| Auditoría de usuarios | Inicios de sesión y acciones (solo administradores) |

![Lista de informes.](../../../assets/manual/23-informes.png)

![Informe de inventario en pantalla.](../../../assets/manual/24-informe-inventario.png)

## Equipos del mapa

**Informes → Equipos del mapa** dice, de cada equipo que aparece en el [mapa de la red](/observar/analisis/), si **no está agregado**, si está **agregado y respaldado**, **agregado con el último respaldo fallido** o **agregado sin respaldo todavía**, y desde qué equipo y puerto se ve. No muestra IP ni MAC. Los que faltan se agregan [solos](#alta-automática) o a mano: escriba la IP en la página y use **Agregar** (abre el alta del equipo con el nombre y la IP), o descargue el **PDF para llenar**, que trae un campo para escribir la IP de cada uno desde la PC (o imprimirlo y escribirla a mano).

### Alta automática

Desde la 2.46, los que todavía no están agregados y tienen una IP conocida (la que anunciaron por LLDP, CDP o MNDP) se agregan solos. Junto a la IP dicen **Se agrega sola** y tienen una casilla. Márquelos (o use **Marcar todos los que tienen IP**), elija si quiere un grupo para los nuevos y pulse **Agregar los marcados**. En cada uno, OpenNCCM:

1.  entra por la IP que anunció en el mapa, por SSH (o por Telnet, si el tipo de equipo lo admite y no tiene SSH);
2.  prueba las credenciales guardadas, de la que más equipos usan a la que menos. Prueba como mucho 5 y se para en la primera que entra, para no bloquear cuentas;
3.  reconoce el tipo de equipo por lo que anuncia (plataforma o modelo) o, si eso no alcanza, con la detección por SSH;
4.  lo agrega a Dispositivos (con el nombre de su prompt, si no anunciaba nombre) y hace su primer respaldo, que deja programados los siguientes como en cualquier alta.

Solo lee: no cambia nada en el equipo. Los que no tienen IP conocida se agregan a mano, escribiendo la IP.

![Equipos del mapa: cuatro equipos marcados para «Agregar los marcados».](../../../assets/manual/mapinv-marcados.png)

Mientras corre, la página muestra cada equipo: en cola, probando, **Agregado** (con enlace a su ficha), **Agregado, respaldo con error**, **Ya estaba** (ya hay un equipo con esa IP en Dispositivos) o **No se agregó**, con el motivo:

-   no responde por SSH;
-   ninguna de las credenciales guardadas entró;
-   entró, pero no se reconoció qué equipo es: hay que agregarlo a mano y elegir el tipo;
-   es un MikroTik SwitchOS, que no tiene SSH: se agrega a mano y se respalda por HTTP.

![Resultado del alta automática: dos agregados y dos que no se pudieron agregar, cada uno con su motivo.](../../../assets/manual/mapinv-resultado.png)

Solo los administradores la usan, y hay un alta automática a la vez. Cada equipo agregado queda en [Auditoría](/administracion/auditoria/) y, al terminar, una alarma informativa **Alta desde el mapa** dice cuántos se agregaron y cuántos no. En el [mapa de la red](/observar/analisis/#mapa-de-la-red), cada vecino que no está en OpenNCCM tiene además **Agregar automáticamente**, que hace lo mismo con ese solo equipo.

## Puertos sin uso

**Informes → Puertos sin uso** muestra, por switch, cuántos puertos de acceso están en uso, sin enlace hace más de 30, 60 o 90 días y libres (apagados o marcados «SIN-USO»), con los **switches casi llenos** (menos del 10 % libre). Se filtra por sitio (la «Ubicación» de cada equipo) y VLAN, y se exporta en CSV.

-   No cuenta los uplinks (puertos con un vecino LLDP/CDP que es switch, router o firewall), las troncales, los puertos con 802.1X ni los que tienen una excepción (**Marcar como excepción**).
-   OpenNCCM anota en cada respaldo la última vez que cada puerto tuvo enlace, desde la versión 2.24.0. No hay historial anterior: el informe dice desde cuándo hay datos y, mientras no pase el plazo elegido, no presenta un puerto como «sin enlace hace 90 días» ni muestra más días de los que hay datos.
-   **Preparar «shutdown» como solicitud de cambio** arma la configuración de cada fabricante (descripción `SIN-USO-AAAA-MM` y apagado), guarda la descripción anterior para revertir y la envía a aprobación, con su [análisis de impacto](/cambios/solicitudes/#análisis-de-impacto-qué-se-cae-si-toco-este-equipo). Está para Cisco IOS/IOS-XE/NX-OS, Arista, EdgeSwitch y similares, Aruba, HPE ProCurve, Huawei/Comware, Juniper, Extreme EXOS y MikroTik.

Apagar los puertos sin uso también es una mejora de seguridad: nadie puede conectar un equipo en un puerto olvidado.

## Documento de la red

Desde la versión 2.45, el Documento de la red es parte de [Informes profesionales](/pro/informes/#documento-de-la-red), un módulo de [OpenNCCM Pro](/pro/licencia/). Con ese módulo, la tarjeta dice **Ver en Profesionales**.

Los documentos que ya generaste antes se siguen viendo y descargando sin licencia: **Informes › Mis documentos**.

## Informes profesionales

Con [Informes profesionales](/pro/informes/) la pestaña **Informes › Profesionales** suma el informe ejecutivo mensual, la auditoría de cumplimiento firmada, el inventario para gerencia con el costo de renovación, los envíos programados con enlace y la plantilla de marca.
