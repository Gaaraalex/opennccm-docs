---
title: "Reports"
curso: ["10.5"]
---

Each report is a card with **View** (on screen, with a period of 7, 30, 90 days or a year where it applies) and **CSV** (UTF-8, opens directly in Excel). Administrators can **email them now** or **schedule the sending**.

| Report | Contents |
| --- | --- |
| Inventory | Name, IP, vendor, model, serial, version, group, status, conflicts and baseline |
| Configuration changes | Each new version with date, source, user and lines |
| Compliance | Result per device, policy and rule |
| Startup ≠ running conflicts | Devices with unsaved changes |
| Off baseline | Devices with a baseline and whether they drifted |
| End of life (EOL/EOS) | Dates and status of each device |
| Vulnerabilities | CVEs per device |
| Licenses about to expire | Each device's license services (today, the WatchGuard feature key) that expire in the next 90 days or already expired, most urgent first |
| Unused ports | Switch access ports without link for more than 30, 60 or 90 days ([see below](#unused-ports)) |
| Network document | PDF or Word with what OpenNCCM knows about the network. Since 2.45 it is part of [Professional reports](/en/pro/informes/) ([see below](#network-document)) |
| Map devices | The devices seen on the map (LLDP/CDP/MNDP and RoMON neighbors) checked against Devices: which ones are already added and backed up and which are not, with the automatic add of the missing ones ([see below](#map-devices)) |
| Change requests | Who asked, who approved and the result |
| User audit | Sign-ins and actions (administrators only) |

CSV column headers stay in Spanish so integrations keep working.

![Report list.](../../../../assets/manual/23-informes.png)

![Inventory report on screen.](../../../../assets/manual/24-informe-inventario.png)

## Map devices

**Reports → Map devices** tells you, for each device that appears on the [network map](/en/observar/analisis/), whether it is **not added**, **added and backed up**, **added with the last backup failed** or **added with no backup yet**, and from which device and port it is seen. It shows no IP or MAC. The missing ones are added [automatically](#automatic-add) or manually: type the IP on the page and use **Add** (it opens the new-device form with the name and IP), or download the **fillable PDF**, which has a field to type each one's IP on the PC (or print it and write it by hand).

### Automatic add

Since 2.46, the ones not added yet that have a known IP (the one they announced over LLDP, CDP or MNDP) can be added automatically. Next to the IP they say **Added automatically** and have a checkbox. Select them (or use **Select all with a known IP**), choose a group for the new ones if you want and click **Add the selected ones**. On each one, OpenNCCM:

1.  logs in through the IP it announced on the map, over SSH (or Telnet, if the device type supports it and has no SSH);
2.  tries the saved credentials, from the one used by the most devices to the least. It tries at most 5 and stops at the first one that works, so accounts are not locked;
3.  recognizes the device type from what it announces (platform or model) or, if that is not enough, with SSH detection;
4.  adds it to Devices (with the name of its prompt, if it announced no name) and takes its first backup, which schedules the next ones like any new device.

Read only: nothing is changed on the device. Devices without a known IP are added manually by typing the IP.

![Map devices: four devices selected for "Add the selected ones".](../../../../assets/manual/mapinv-marcados.png)

While it runs, the page shows each device: queued, trying, **Added** (with a link to its page), **Added, backup failed**, **Already there** (a device with that IP is already in Devices) or **Not added**, with the reason:

-   no SSH response;
-   none of the saved credentials logged in;
-   it logged in, but the device type was not recognized: add it manually and choose the type;
-   it is a MikroTik SwitchOS, which has no SSH: add it manually and it is backed up over HTTP.

![Result of the automatic add: two added and two that could not be added, each with its reason.](../../../../assets/manual/mapinv-resultado.png)

Only administrators can use it, and only one automatic add runs at a time. Each added device is recorded in [Audit](/en/administracion/auditoria/) and, when it finishes, an informational **Added from the map** alarm says how many were added and how many were not. On the [network map](/en/observar/analisis/#network-map), each neighbor not in OpenNCCM also has **Add automatically**, which does the same for that one device.

## Unused ports

**Reports → Unused ports** shows, per switch, how many access ports are in use, without link for more than 30, 60 or 90 days, and free (shut down or marked "SIN-USO"), with the **nearly full switches** (less than 10% free). It can be filtered by site (each device's "Location") and VLAN, and exported to CSV.

-   It does not count uplinks (ports with an LLDP/CDP neighbor that is a switch, router or firewall), trunks, ports with 802.1X or those with an exception (**Mark as exception**).
-   On each backup OpenNCCM records the last time each port had link, starting with version 2.24.0. There is no earlier history: the report says since when there is data and, until the chosen period has passed, it does not show a port as "no link for 90 days" or more days than there is data for.
-   **Prepare "shutdown" as a change request** builds each vendor's configuration (description `SIN-USO-YYYY-MM` and shutdown), keeps the previous description to roll back, and sends it for approval with its [impact analysis](/en/cambios/solicitudes/#impact-analysis-what-goes-down-if-i-touch-this-device). It is available for Cisco IOS/IOS-XE/NX-OS, Arista, EdgeSwitch and similar, Aruba, HPE ProCurve, Huawei/Comware, Juniper, Extreme EXOS and MikroTik.

Shutting unused ports is also a security improvement: nobody can plug a device into a forgotten port.

## Network document

Since version 2.45, the Network document is part of [Professional reports](/en/pro/informes/#network-document), an [OpenNCCM Pro](/en/pro/licencia/) module. With that module, the card says **See in Professional**.

Documents you generated before can still be viewed and downloaded without a license: **Reports › My documents**.

## Professional reports

With [Professional reports](/en/pro/informes/), the **Reports › Professional** tab adds the monthly executive report, the signed compliance audit, the management inventory with the renewal cost, scheduled deliveries with a link and the brand template.
