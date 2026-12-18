---
title: "Devices and device page"
description: "Inventory of every managed device, with its backup status, model, firmware version and group."
curso: ["3.2","3.3","3.4"]
---

![Device list with status filters. The "Unsaved" and "Differs from baseline" tags point out conflicts.](../../../../assets/manual/03-dispositivos.png)

## How to use it

-   **Search and filter:** by name, IP, model, serial, version or location; by group, [node](/en/observar/analisis/#nodes) and brand; and by status (ok, error, pending, startup ≠ running, off baseline). Each device carries its brand logo (also on the device page, the map, the console and Ctrl K); the **BRAND** row shows how many there are of each and filters with one tap. The **Brand** menu shows about 12 at a time, with a scroll bar and a search box at the top ("Search brand").
-   **Back up all:** backs up every device (or those of the filtered group, or the ticked ones), 4 at a time (changed in [Administration › Capacity](/en/administracion/sistema/#capacity), up to 16). You see the progress with its percentage: a panel with the bar, how many succeeded, failed, are being backed up and are queued, and which one is being backed up now; each row of the list shows its step ("Connecting…", "Reading the configuration…", "Saving…") and updates by itself when done. The backup runs on the server: you can leave the page (the pill with the percentage stays next to "Devices" in the menu) and it lets you know when it finishes. **Cancel** does not start the remaining ones; at the end, the failed ones are listed with their reason and **Retry** backs up only those. A backup that fails for something transient (the device cut the session while the port answers, OpenNCCM's database busy) is checked and retried by itself; if the device rejects the password, you are told without a retry. **Backup after coming back online:** if a backup failed because the device did not answer (or accepted the connection and cut it right away), every hour OpenNCCM checks whether it answers again and, when it does, backs it up by itself; the event "Backup after coming back online" is recorded. It does not apply to disabled devices, devices in maintenance, devices of a [collector](/en/pro/recolectores/) or devices with credential errors.
-   **Row actions:** hovering a row shows back up, console, web interface and ping for the device.
-   **Bulk actions:** select several rows and use the bottom bar to back them up, audit them, move them to a group, assign them to a node (**Assign to node**), enable, disable or delete them (administrators). With [Site collectors](/en/pro/recolectores/), **Assign to a site…** chooses which site backs them up.
-   **\+ Add** (admin): **Add a device** opens the form in a side panel; **Import CSV** opens the bulk import; **Import from Zabbix** brings in the Zabbix hosts.

**Large networks:** with more than 400 devices, the list arrives in pages from the server (15, 25, 50 or 100 per page), so it opens instantly even with thousands. The search box then searches every device when you press Enter.

## Import from CSV

The panel explains the columns (`name,host,device_type,credential,group,port,protocol,location`; only the first three are required) and offers a template to download. When you choose the file it shows a **preview** with each valid row or its error (unknown platform, missing credential, invalid port or protocol, duplicate name). Rows with errors are skipped and the valid ones are imported; groups that do not exist are created.

![CSV import with its help.](../../../../assets/manual/04b-importar-csv.png)

## Import from Zabbix

If the devices are already in Zabbix (6.0 or later), **\+ Add › Import from Zabbix** creates them without typing them one by one:

1.  **Connect:** the address of the Zabbix web interface and an **API token** (in Zabbix 7: Users › API tokens; in 6.0: Administration › General › API tokens), or a user and password. A read-only user that can see the hosts is enough. The token and password are not stored; the address is. If Zabbix uses a self-signed certificate, untick *Verify the certificate*.
2.  **Choose the groups:** the Zabbix groups appear with how many hosts each one has and how many are new. Tick the ones you want to migrate (or *Select all*); only devices in those groups are imported.
3.  **Remove devices:** the list shows the hosts in the ticked groups with their name, address (IP of the main interface, or its DNS name), description, Zabbix groups and the **platform** deduced from the Zabbix templates and inventory (for example "Mikrotik by SNMP" → MikroTik RouterOS). Those not recognized stay as "Generic" with a *review* mark; each one can be changed. Untick those you do not want to bring in; you can filter by text. Devices that already exist in OpenNCCM (same name or address), those without an address and those disabled in Zabbix are not ticked.
4.  **Import:** the name, address (SSH, port 22) and description (in *Notes*) are saved and, if Zabbix has inventory, the model, serial number and location. Optionally, one credential and one group for all of them.

SSH credentials are not in Zabbix. If you do not choose one for all, the devices are created **disabled** (they are not backed up and raise no errors) until you edit each one, assign its credential and group, and enable it. To enable several at once, tick them in the Devices list and click **Enable**. Importing again later only adds the new hosts.

## Adding a device

| Field | Description |
| --- | --- |
| Name | Unique identifier (for example the hostname). |
| IP / hostname | Management address. It must be the same one the device sends syslog from. |
| Vendor / operating system | Platform profile (134 options grouped by vendor). It defines the commands used. |
| Protocol and port | SSH (22) or Telnet (23). Telnet only on platforms that support it. |
| Credential and group | User/password profile and the device's group. You can create a new group right here with "…or create a new group". They are also managed in **Devices → Groups**. |
| Node | The device's place (tower, branch, data center). Pick it from the list or with "+ Create new node…". See [Nodes](/en/observar/analisis/#nodes). |
| Type on the map | (Administrators) Router, switch, antenna / AP or firewall, if the map puts it in the wrong column. **Automatic** works it out from the model; MikroTik antennas (RB911, SXT, LHG…) and a MikroTik with an active wlan or wifi count as wireless. |
| Does it have a web interface? | **Yes** (default) shows the device's **Web interface** button; you can give its address if it is not `https://IP/`. **No** hides the button for devices without an admin page (many access switches, Linux servers…). It can be changed later in **Edit**. |
| Custom backup command | Optional: replaces the profile's command (useful with the "Generic SSH" profile or versions with a different syntax). |
| Enabled | If unticked, the device is **isolated**: OpenNCCM does not connect to it in any way (backups, console, Multi-device, recipes, change requests, firmware, .fxi image or the API) until it is enabled again. Its backups and history are kept. |
| Revert automatically | Undoes unauthorized changes when they are detected (see [Rollback](/en/cambios/reversion/)). |

![Add device form.](../../../../assets/manual/04-dispositivo-nuevo.png)

## Device page

It brings together everything about a device in tabs: **Summary** (inventory, baseline, lifecycle and latest versions), **Versions**, **Compliance**, **Vulnerabilities**, **Firmware** and **Events**, plus **Backups** on [MikroTik](#mikrotik-backup-and-rsc) and [WatchGuard](#watchguard-configuration-xml-and-full-image-fxi) devices. At the top are **Console**, **Web interface** and **Back up now**; the **⋯** menu groups audit, look up CVEs, upgrade firmware, edit, compare with another device, see the differences with the baseline, go back to it or **remove it** (if the device has no baseline yet, it lets you mark the latest version) and delete. **Remove baseline…** (also in the "Differs from baseline" notice) turns it off the same way it was turned on, by hand: the device stops warning until another one is marked, no version is deleted, nothing is changed on the device, and it is recorded in Audit. To delete a device you have to type its name, because it is removed with its whole history.

**Disabled device.** Instead of "Online" it says **Disabled** and does not offer Console, Web interface or Back up now: the device is isolated and OpenNCCM does not connect to it. An administrator enables it again with **Enable**, on the device page itself. In the Devices list, when you tick several devices, **Enable** and **Disable** act on all of them at once (administrators only; it is logged in Audit). **Delete…**, in the same bar, deletes the ticked devices (one or several) with their versions, results and events: you have to type DELETE to confirm, and it cannot be undone.

**Ping from the list.** When you hover over a device, next to Console, Web interface and Back up now there is **Ping**: the OpenNCCM server sends it three packets and a small window says whether it **Replies** or gives **No reply**, with the loss and the average time. It is also there when the device has a backup error, to see with one click whether it is still on the network.

### Device health

Since 2.46, each backup also reads, with read-only commands, how long the device has been up, CPU use, disk or flash use and temperature. The **Summary** tab shows it in the **Health** card, together with the power supplies and fans from the [back view](#back-view-power-supplies-and-fans) ("2 OK", or which ones are failing). A value over the limit is shown in red.

![The "Health" card on a device page: uptime, CPU, disk, temperature, power supplies and fans.](../../../../assets/manual/salud-ficha.png)

It is read on MikroTik, Cisco IOS, IOS-XE and NX-OS, Junos, Huawei, Extreme EXOS, FortiGate, Linux, pfSense and OPNsense, airOS, EdgeRouter, VyOS and FastPath. Not every device gives every value: the card shows what the device reports.

The bell alerts once per change, not on every backup:

-   **Reboot:** the device has been up for less time than at the previous reading. If the firmware version changed in the same backup, it is informational only (info); otherwise, a warning.
-   **Disk or flash** over the limit: 90 % by default (warning; major from 97 %).
-   **Temperature** over the limit: 80 °C by default (warning).
-   **A power supply or fan** that starts failing (major).

CPU use is shown but does not alert: a single reading per backup does not tell whether the device is really loaded. The limits and the switch for these alerts are in [Settings → Notifications](/en/administracion/ajustes/#device-health).

### Retired devices (damaged or replaced)

When a device is damaged, replaced by another that will do the same job or decommissioned, there is no need to delete it: on its page, **⋯ → Retire or replace…** menu (administrators only). You choose the reason (damaged, replaced, returned or other) and, if you like, a note.

-   The device is renamed with a sequence number per name: the first one retired from `SW-CORE-01` becomes `SW-CORE-01 (1)`, the next `SW-CORE-01 (2)`, and so on.
-   It is left **without an address**: the name and IP become free for the new device. The original name and IP are kept and you can search by them (in Devices, in Retired and with Ctrl K).
-   It is **disabled and isolated** (OpenNCCM does not connect to it) and out of everything active: dashboard, map, alarms, reports, tasks and the API. Its open alarms are closed and its versions are not purged.
-   It keeps **all its history** for auditing: versions and backups, compliance, vulnerabilities, events and ports.
-   With **Add the replacement device** (on by default), the new device is created in the same step with the retired one's name, IP, type, credential, group, node and location, and its first backup starts. Its page says which device it replaces and offers **Compare** its backup with the retired one's last, to check it was configured the same way.

Retired devices are listed in **Devices › Retired**, with their original name and IP, the reason, who retired them and when, and which device replaced them. A retired device cannot be edited: **Reinstate** brings it back into service with the name and IP you give (by default the original ones, if free) and, if ticked, enabled.

![Device page for R1, Summary tab.](../../../../assets/manual/05-dispositivo.png)

### Swapped or replaced unit on the same device page

The device page belongs to the place (name, IP, location) and keeps its whole history; the unit is recognised by its **serial number**, stored with every copy (versions, .fxi, .backup/.rsc). If the serial changes in a backup (an RMA, or two devices that swapped places):

-   The new version is saved even if the configuration is the same, marked "new unit · serial …", and the **Device replaced** notice appears. If that serial was on another device page, it says **where it comes from**; when the other one is backed up, both say **swapped with**. The timeline shows where the unit changed.
-   The latest text copy and the latest full copy of the previous unit are **protected**.
-   **You cannot roll back to a copy from another unit**: not when requesting it, not when approving a request, not automatically. Before sending a rollback OpenNCCM reads the serial again; if another unit answers, nothing is sent. The previous unit's copies can still be viewed, downloaded and compared.
-   Nothing is inherited from the previous unit: the baseline (if that unit comes back, so does its baseline), the ports seen, the license and the checked permissions. A full copy of the new unit is made right away.
-   On a ZTE C300/C320 OLT the serial is the control card's: if most of the other cards are unchanged, it warns "Control card changed" and treats it as the same OLT.

![Notice on the device page when the unit changes: previous and new serial.](../../../../assets/manual/equipo-reemplazado.png)

To retire a device and add another one with a new device page, use [Retire or replace](#retired-devices-damaged-or-replaced).

### Device ports

Between the header and the tabs, a **port strip** draws the front of the device with one icon per port in its physical order: RJ45 for copper and an SFP cage for fiber (empty if it has no module). On large devices they go in two rows, odd ones on top and even ones below. Tapping a port shows its status, type, description, speed, address and neighbor; "See all ports" opens the **Ports** tab, with the *Interfaces* table (filters All, Up, Down, Fiber and, on large devices, Disabled and Copper; **Export CSV**) and a port card with **What the backup says**: the configuration line and the status line that explain its color.

| Color | Meaning |
| --- | --- |
| Green | Up: it has link. |
| Gray | Enabled without link (or, if the platform does not report status, simply enabled). |
| Amber with a dashed border | Disabled in the configuration (`disabled=yes`, `shutdown`). |
| Empty cage | Fiber port without an SFP module. |

The front is drawn like the model's: one row on routers and small switches (hEX, RB4011 with its gap after port 5, US-8, desktop firewalls) and two rows on large ones, in blocks as on the device (CRS326 in groups of 4 with the SFP+ at the bottom right; 24/48-port UniFi and EdgeSwitch and Cisco in groups of 6 with the SFPs in pairs). Models OpenNCCM does not know are drawn according to how many ports they have.

The configuration only says whether a port is disabled; the link is read in the same connection as the backup ("read in the backup from … ago"), with each platform's command:

| Platform | Command |
| --- | --- |
| MikroTik RouterOS | `/interface ethernet print` and `monitor` (status, speed, SFP module) |
| Cisco IOS/IOS-XE, Arista, Dell, TP-Link, Ruckus and most switches with a Cisco-style CLI | `show interfaces status` (or `show interface status/brief`) |
| Ubiquiti EdgeSwitch and UniFi (FastPath) | `show interfaces status all` |
| Huawei, H3C, HPE Comware | `display interface brief` |
| HPE ProCurve / Aruba OS-Switch · Aruba AOS-CX | `show interfaces brief` · `show interface brief` |
| Cisco NX-OS · ASA/FTD · WLC | `show interface status` · `show interface ip brief` · `show port summary` |
| Juniper · Extreme EXOS · Nokia SR OS | `show interfaces terse` · `show ports no-refresh` · `show port` |
| ZTE ZXA10 OLT (C300, C320…) | PON: `show gpon onu state` (active if it has at least one ONU online; says "12 of 14 ONUs online" and how many are in LOS, DyingGasp or OffLine) · uplinks: `show interface gei_…/xgei_…`. Only the count per PON is stored, not customer data. |
| Extreme VOSS / Fabric Engine (VSP) | `show interfaces gigabitEthernet` (OPERATE column of STATUS) |
| EdgeRouter, USG, VyOS | `show interfaces` (S/L column) |
| FortiGate · Palo Alto · Check Point | `get system interface physical` · `show interface all` · `show interfaces all` |
| WatchGuard Fireware | `show status-report` (only the "Physical Interfaces Link Status" section; Device Monitor is enough) |
| Linux, Ubuntu, airOS, airFiber, UniFi AP · pfSense, OPNsense | `/sys/class/net` · `ifconfig -a` |

If the device answers none of them, the ports come from the configuration in gray (disabled or enabled) with the notice "no link status".

### ZTE C300 and C320 OLTs: the whole chassis

On ZXA10 C300 and C320 OLTs the header shows the complete chassis, with no scroll bar: the C300 with its cards standing up (slots 2 to 20, each with its number, its ports and its type: GTGH, SCXN, HUVQ, GUFQ…) and the C320 lying down, in rows, with the power supply at the bottom. The controllers (SCXN, SMXA) carry a light: **green** if active and **amber** if on standby (from `show card`); empty slots have a dotted border. A slot's number turns **red** when the ONUs without signal exceed 10 % of those registered in it (those on a disabled PON do not count).

Tapping a slot shows, on the right, its ports with the online / registered ONUs on each, and below, the chosen port ("15 of 22 ONUs online · 7 without signal"). **See the N ONUs on this port** opens the **Ports** tab on that port, whose card lists its ONUs from the backup (number, type and serial). **See all ports** opens **Ports** filtered by the chosen slot; the filter's ✕ clears it. Other ZTE OLTs (C220, C350…) keep the strip of ports.

### Back view: power supplies and fans

The strip's **Back** button shows the device's **power supplies** and **fans**: in green those working (supply with power, fan spinning) and in red those failing or without power; with a dashed border, those not installed. So you can see at a glance whether a device with two supplies has both connected. If one fails, the strip also warns from the front ("No power or failed: PSU 2", "Fan stopped: Fan 3") and the Back button gets a red dot. It is read in the backup with each vendor's command: MikroTik `/system health print`, Cisco `show environment all`, Juniper `show chassis environment`, Huawei `display power` and `display fan`, HPE `show system fans/power-supply`, Aruba AOS-CX and Arista `show environment …`, FastPath `show environment`, Extreme EXOS `show fans/power`, Extreme VOSS / Fabric Engine `show sys-info` ("Power Supply Info" and "Fan Info" sections) and FortiGate `execute sensor list`. Devices that do not report it over SSH (for example small fanless routers) say so in the Back view.

On devices with their ports at the back, such as the **WatchGuard Firebox T40**, the device page opens on **Back** and shows the device as it is: serial console, the two USB ports, the ports with their labels (0/WAN, 1/LAN, 2, 3, 4-PoE), Reset, the power switch and the power input. **Front** shows its lights (Failover, each port's lights, Status, Mode, Attn and power); clicking a port's lights selects it. On WatchGuard the interface name, whether it is enabled and its IP or the VLANs that pass through the port come from the configuration; the link and speed come from `show status-report`. At the back, a port with link shows in green; at the front its speed light comes on: the 1000 one in yellow and the 10/100 one in green, as on the device. **Mode** shows green if any external interface has link and blinks if none does; **Status** stays off, because on the Firebox it only lights for 30 seconds when someone logs in through the Web UI or the CLI. Each light explains its state on hover.

![Compliance tab: rules grouped by policy, with "Fix N".](../../../../assets/manual/05c-dispositivo-cumplimiento.png)

## MikroTik: .backup and .rsc

A MikroTik's device page has the **Backups** tab with RouterOS's three kinds of backup, and OpenNCCM keeps all three:

| | Configuration (text) | .backup | .rsc |
| --- | --- | --- | --- |
| **What it is** | `/export terse` on every backup: compared version by version, with an alert for each change | Binary, encrypted copy of the whole device, with users, passwords and certificates | The script from `/export file=`. It reads as text |
| **Use it for** | Seeing what changed, compliance, configlets | Only this same device or an identical one | This device or another one (check the interface names) |
| **Credential** | A read-only one is enough | With permission to create it | With permission to create it |

**Device files (.backup and .rsc):**

-   **When:** **On change** (default, see [Full copies "On change"](#full-copies-on-change-and-protected-copies)), **Weekly**, **Daily** or **Manual only**, with **Create now** to make them right away. Weekly and daily ones are created at 03:30, three devices at a time.
-   **Credential:** the device's own or another one just for this. Before creating anything, OpenNCCM reads the permissions (policy) of the account's group on the device and the free space: with a read-only account it does not touch the device and says so; if it can only make the .rsc, it brings that one. **Check permissions** checks this without creating anything.
-   **.backup key:** RouterOS encrypts the .backup with it (8 to 32 letters, numbers, `.` `_` `-`); if left empty, OpenNCCM generates one. It is stored encrypted with each .backup. Without it the backup cannot be restored.
-   **What it does on the device:** creates both files, waits until they are fully written, brings them over SFTP (inside SSH: it opens no ports), deletes them from the device and checks that nothing was left. It only deletes its own files. A device managed over Telnet needs to move to SSH.
-   **How many:** the latest N are kept, the .backup encrypted with its key; older ones are deleted by themselves, except protected ones (padlock).

In the backup list, each copy can be downloaded (**.backup** and **.rsc**) and has **How to restore**; administrators can also **Protect** it (or remove the protection) and **Delete** it. Text versions have **View**, **Compare** and **Download**. **How to restore** explains the steps: upload the .backup to the device (in WinBox, drag it to Files, or over SFTP) and load it with its key (**Show the key**; [Audit](/en/administracion/auditoria/) records who viewed it, and the key never goes inside any downloaded file), or apply the .rsc on an empty configuration or on top of the current one. Use the copy from the same firmware version as the device you restore to (the Version column shows it): between different versions, RouterOS may not load all of it.

:::caution[The .backup carries the device's identity]
It also brings the original device's MAC addresses, users and certificates: do not use it on another device that is still on the same network.
:::

Tested with RouterOS 6.49 and 7.24, restoring the .backup on the device.

![Backups tab of a MikroTik: text configuration, .backup and .rsc.](../../../../assets/manual/mikrotik-respaldos.png)

![How to restore a .backup or an .rsc.](../../../../assets/manual/mikrotik-restaurar.png)

## WatchGuard: configuration (XML) and full image (.fxi)

A Firebox's device page has the **Backups** tab with WatchGuard's two kinds of backup:

| | Configuration (XML) | Full image (.fxi) |
| --- | --- | --- |
| **What it stores** | Policies, interfaces, VLANs, NAT, VPN, aliases, users and settings | All of the above, plus the certificates with their private keys, the feature key, the passwords and that Firebox's own information. Not the operating system: since Fireware 12.2.1 the image does not include it, which is why it is about 1 MB; to restore it, the Firebox needs a compatible Fireware version |
| **What it does not store** | The feature key (OpenNCCM stores it separately), the certificates with their keys, the device's own passwords and Fireware OS | — |
| **When** | On every backup; it changes nothing on the Firebox | On change (default), weekly, daily (at 03:00) or manually only |
| **Credential** | A read-only one (Device Monitor) is enough | Administrator (Device Administrator) |
| **Use it to** | See what changed, audit compliance and move the configuration to another Firebox (a replacement or another model) with Policy Manager | Recover the same Firebox after a failure, a factory reset or an upgrade that went wrong. It does not work for another device: WatchGuard treats it as unique to each Firebox |

When setting up the image you choose the administrator credential, the **encryption key** (8 to 15 characters, the most Fireware accepts; **Generate** creates a 15-character one; without it the image cannot be restored), the address the Firebox uses to reach OpenNCCM (detected automatically) and how many images to keep; the latest ones are kept. **Test connection** asks the Firebox to upload its configuration to the receiver, without creating any image.

Fireware only delivers the image by uploading it over FTP. For that, OpenNCCM opens a **temporary FTP receiver** only while the backup runs (port 2121 and passive ports 50000–50010, configurable): it accepts only the Firebox's IP, with a one-time user and password, and closes when it receives the file or after 5 minutes. If the server uses `ufw`, it opens those ports for the Firebox only and closes them when done (if the service stopped, the rule removes itself after 6 minutes). On the Firebox it runs `backup image`, `export image … to ftp://…` and `delete backup`: no copy is left on the device.

:::caution[Another firewall in the way]
If there is a firewall between the Firebox and OpenNCCM, allow port 2121 and passive ports 50000–50010 (TCP) from the Firebox to the server.
:::

If the image fails, the screen shows the Firebox's exact message and what to check (firewall, address, Firebox policy or a credential without permission). If it fails twice in a row the **".fxi image not created"** alarm opens; the XML backup is not affected.

Each file downloads in its own format (`DEVICE_v48.xml`, `DEVICE_img-12.fxi`), never as a .zip; **Download .xml and .fxi** gets both. The key never goes inside a file: only administrators see it, in **How to restore**, and [Audit](/en/administracion/auditoria/) records who viewed it. To restore the image: Fireware Web UI › **System › Backup and Restore Image**, import the .fxi and enter its key.

## Full copies "On change" and protected copies

Since 2.45.5, the WatchGuard .fxi and the MikroTik .backup/.rsc are made **On change** by default: after every configuration backup that finds changes (or the first one, or with another firmware or another unit). With no changes they are not made, except the first one and a safety copy every 30 days (these files hold passwords, certificates and the feature key, which the text backup does not see change). Two are never made less than 10 minutes apart. Devices set to "Weekly" were moved once to "On change"; "Daily" and "Manual only" are kept.

When a backup brings **another firmware version**, the latest text copy of the previous version is labelled ("Before firmware …") and protected, and so is its latest full copy. Protected copies carry a padlock, do not count towards "Keep the latest N" and are not deleted by retention: a replacement device may come with another version and it is best to restore the copy from the same one. Only an administrator protects, unprotects or deletes them (recorded in [Audit](/en/administracion/auditoria/)). This also applies when firmware is upgraded from OpenNCCM.

## Device web interface

The globe icon (next to the console one) and the **Web interface** button on the device page open its admin page in a separate window. By default `https://device-IP/` is used; if the device uses another address or port (for example `http://10.0.0.1:8080`), enter it in **Edit → Does the device have a web interface? → Address**. If the device has no web interface, choose **No** in that same question and the button is no longer shown. OpenNCCM does not take part in that connection: the browser connects directly to the device.

:::note[Security]
The console uses the same session as the page (it does not work from other websites), closes after 15 minutes without typing (4 hours at most), and every opening, failed attempt, forbidden or dangerous command, shared link and closing is recorded in the **Audit log**. It only works with devices configured for SSH.
:::
