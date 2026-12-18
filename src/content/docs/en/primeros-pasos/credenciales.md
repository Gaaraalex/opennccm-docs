---
title: "Credentials and groups"
description: "The users OpenNCCM signs in to each device with, and how to group devices."
curso: ["3.1"]
---

## Device credentials

**Credentials** menu. Create one profile for each user/password combination your devices use (for example "net-admin" and "firewalls"). If your Cisco devices require `enable`, also fill in "Enable / secret". Passwords are stored encrypted and are never shown again.

On the same page create the device **groups** (site, role or customer). Groups are used by tasks, policies and filters, and to limit which devices each user sees.

![Credentials and groups.](../../../../assets/manual/25-credenciales.png)

**Credentials:** profiles with the user, password and privileged password (*enable*) used to connect to devices. If the device logs in at user mode (">") and the credential has no *enable*, OpenNCCM tries the login password; if that does not work, the error says which credential to enter it in. They are stored encrypted with AES-256-GCM and, unless Settings allows it (see below), never shown. They are in **Administration → Credentials**: the table shows how many devices use each one and its status (works, fails on N devices or unused). **Create credential** and **Update** open a side panel; when updating, leave blank whatever you do not want to change.

**Viewing a credential.** In **Administration → Settings → Security and access → Who can view device credentials** an administrator chooses **Nobody** (the default), **Administrators only** or **Administrators and operators**. Anyone allowed sees **View** next to the credential on the device page (and administrators also in this list). To view it:

-   Their account must have two-step verification turned on. If it does not, they are told to turn it on first in **My account**.
-   Each time they click **View** they confirm with their OpenNCCM username and password (Active Directory accounts with the directory one; Microsoft accounts with the code from their authenticator app).
-   The username, password and *enable* are shown with a **Copy** button and hidden after 60 seconds.
-   Each view and each failed attempt is recorded in [Audit](/en/administracion/auditoria/). Failed attempts count toward account lockout just as at sign-in, and when the account locks its sessions are closed. An operator only sees those of the devices in their groups, and readers never do. They cannot be viewed with an API token.

**Groups** (**Administration → Groups** tab): group devices (site, role, customer) to filter, schedule tasks, apply policies and restrict users. The table shows how many devices each one has, with **See devices**; they are created with **Create group**, always at the top, which opens a panel on the right as in Credentials; each row has **Edit** and **Delete**. You also get here from the **Groups** button on the Devices page, and a group can be created while editing a device. To assign a device to a group: open it and click **assign group** (or **Edit**). When a group is deleted, its devices are left without a group.

![Credentials with their status.](../../../../assets/manual/25-credenciales.png)

![Device groups.](../../../../assets/manual/25b-grupos.png)

## Change the password on the devices

Since 2.46, each credential used by some device has **Change on devices**: it changes the password of its user on every device that uses that credential. The page lists those devices, whether their type is supported and whether they will be changed: disabled devices and devices of a type not supported yet are left untouched.

:::caution[Try it on a test device first]
The feature is new and was not tested with every device. It was verified on real MikroTik RouterOS devices; on Cisco IOS/IOS-XE, Junos and Huawei only with simulated devices, and each model or firmware version may respond differently. The page warns about it and you must tick **I read the notice…** before using it. Try it first with a credential of a lab or test device before using it on production devices.
:::

![Changing the password of a credential on its devices, with the notice you must accept.](../../../../assets/manual/credenciales-cambiar.png)

Type the new password twice or use **Generate a strong one**. It must have 12 to 64 characters, with lowercase, uppercase and digits; `. _ @ % + = * : , -` are allowed (no spaces, quotes or "?", which some devices do not accept). Tick the confirmation and click **Change on N devices**. On each device, OpenNCCM:

1.  logs in with the current password and keeps that session open;
2.  sets the new password for the user and saves it on the device;
3.  opens a new connection with the new password to check that it logs in;
4.  if it does not, puts the previous one back through the session that stayed open: the device is never left without access.

Each device says **Changed and verified**, **Not changed (previous one restored)**, **Failed** (with the reason) or **Left untouched**. When it finishes:

-   if all of them changed, the credential has the new password;
-   if not, the ones that changed move to a new credential (the previous name and the date) with the new password, and the rest stay in the usual credential, with the previous password.

The new password is stored in the credential and you can see it later with **View**. It is never written to Audit, to the alerts or to the progress screen: Audit and the bell say who did it, on how many devices and how many failed. You need to be an administrator with permission to view credentials and to push configurations to devices. Only one password change runs at a time.
