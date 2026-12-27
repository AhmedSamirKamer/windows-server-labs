# Windows Deployment Services lab

I set up Windows Deployment Services (WDS) on my lab server so a new PC can install Windows over the network, with no USB stick and no ISO. The client machine boots from the network card, the server sends it the Windows files, and the machine comes out of the install already joined to my domain. Everything below runs on my own laptop in VMware, and every screenshot is from my lab.

## The lab

| Part | Details |
| --- | --- |
| Domain | test.local |
| Server | pdc.test.local, 192.168.1.2 |
| Server OS | Windows Server 2025, build 10.0.26100 |
| Services on the server | Windows Deployment Services and DHCP |
| Client | wdc-pc001, one 60 GB virtual disk |
| Boot image | Microsoft Windows Setup (x64), 1774 MB |
| Install images | Windows 10 Pro and Windows 10 Enterprise, in ImageGroup1 |
| Installed on the client | Windows 10 Pro, version 2004, build 19041.450 |
| Runs on | VMware Workstation on my laptop |

The client starts as an empty virtual disk with no operating system. That is the point of the lab: a machine with nothing on it gets a full Windows install from the server alone.

## What Windows Deployment Services does

WDS is a role on Windows Server that keeps Windows images on the server and hands them to a machine that boots from the network. When the client powers on, it asks DHCP for an address, then asks the server for the boot files. That first boot from the network card is called PXE boot.

There are two different images in the lab, and I had to keep them apart in my head:

- The **boot image** is the small Windows PE environment that starts the setup wizard on the client.
- The **install image** is the real Windows that ends up on the disk.

A client can only boot if the boot image exists. Having the install images alone is not enough, which is the mistake I made first.

## The server's network

![ipconfig on the server](images/17-server-ipconfig.jpg)

The server is 192.168.1.2 with mask 255.255.255.0 and no default gateway. There is no gateway because this lab network is closed: the client only has to reach the server, and both are on the same subnet. The address is fixed, because the client boots from it.

## The images on the server

![Boot images](images/13-boot-images.jpg)

There is one boot image: Microsoft Windows Setup (x64), architecture x64, status Online, 1774 MB, OS version 10.0.19041, priority 500000. The status has to say Online, otherwise the client is not offered it.

![Install images](images/14-install-images.jpg)

ImageGroup1 holds two install images: Windows 10 Pro at 13899 MB and Windows 10 Enterprise at 13889 MB, both x64, both Online, both OS version 10.0.19041. The date column shows 12/27/2026, the day I added them. Because both images are in the group, the client gets a menu and I pick one during setup.

## The DHCP settings

![DHCP tab of the WDS server properties](images/15-dhcp-tab.jpg)

Both boxes are checked: "Do not listen on DHCP ports" and "Configure DHCP options to indicate that this is also a PXE server".

DHCP and WDS run on the same server here, so they cannot both answer on the same DHCP ports. The first box stops WDS from listening there and lets the normal DHCP service do its job. The second box writes the DHCP options that point the client at this server as its PXE server. Checking both is the normal setup when the two roles share one machine.

## The PXE response setting, and the F12 problem

My first boot failed. The client downloaded the boot program from the server and then printed "Press F12 for network service boot". I did not press it in time, so it gave up with "PXE Boot Aborted" and "Operating System not found", because there was nothing on its disk to fall back to.

![PXE response settings](images/12-pxe-response.jpg)

The fix is on the PXE Response tab. For known clients and for unknown clients the policy is set to "Continue the PXE boot unless the user presses the ESC key", so the machine carries on by itself and nobody has to catch an F12 prompt. The other two options on that tab would either always wait for F12 or always continue without any way to stop it; this one is the middle setting, and it is what I use in the lab.

## Prestaging the computer in Active Directory

![WDS console and prestaged devices](images/11-wds-console-and-prestaged-devices.jpg)

The console shows one prestaged device in the TEST domain, with the device name wdc-pc001.

![The computer in Active Directory Users and Computers](images/16-computers-in-aduc.jpg)

Prestaging means the computer account exists in Active Directory before the machine is installed. I created the account in a folder called WDS, so WDS knows the name I want and where the machine belongs. That is why the client came out called wdc-pc001 instead of a random name like DESKTOP-1234ABC.

## Deploying the client, step by step

**1. The client loads the boot files from the server**

![PXE loading the boot image](images/01-pxe-loading-boot-image.jpg)

"Loading files..." with the server address 192.168.1.2 and the file path `\Boot\x64\Images\boot.wim`. This is the client pulling the boot image over the network, so DHCP, PXE and the boot image are all working at this point.

**2. Windows PE starts**

![Windows PE starting](images/02-winpe-starting.jpg)

The boot image is a small Windows that runs in memory. It has no desktop and no Start menu; it exists only to run the setup wizard.

**3. The deployment wizard opens**

![WDS wizard, locale and keyboard](images/03-wds-wizard-locale.jpg)

The wizard is titled Windows Deployment Services. Locale is English (United States) and the keyboard is US. The two steps at the bottom, Collecting information and Installing Windows, are the whole deployment.

**4. I sign in to the domain**

![Connecting to pdc.test.local](images/04-domain-credentials.jpg)

The client has no account of its own yet, so the wizard asks for a domain account that is allowed to deploy images. The user name goes in as domain\user, and the box is titled with the server name, pdc.test.local. This is also the check that the client can reach the domain controller.

**5. I pick the image**

![Selecting the operating system](images/05-select-image.jpg)

Both install images are listed: Windows 10 Pro and Windows 10 Enterprise, en-US, x64. I chose Windows 10 Pro. The description under the list changes with the selection, so I could confirm what I was about to install before pressing Next.

**6. I pick the disk**

![Selecting the disk](images/06-select-disk.jpg)

One disk, Drive 0, showing as Unallocated Space with 60.0 GB total and 60.0 GB free. I let setup use the whole disk instead of making partitions by hand.

**7. Windows installs**

![Installing Windows](images/07-installing-windows.jpg)

"Getting files ready for installation (1%)". Copying Windows files is already ticked, and installing features, drivers and finishing up come next. The files come from the install image on the server, not from a DVD.

**8. Getting devices ready**

![Getting devices ready, 93%](images/08-getting-devices-ready.jpg)

The disk work is done and Windows is preparing the drivers. This is the slow part on a virtual machine.

**9. The first account**

![Who's going to use this PC](images/09-first-account.jpg)

The setup asks for a name for the first account on the machine. I typed ahmed samir. This account is local to this PC; the computer is already a member of the domain at this point, which the next screenshot shows.

**10. The machine is in the domain**

![System Properties](images/10-system-properties.jpg)

Full computer name wdc-pc001.test.local, domain test.local. I did not join this machine by hand: it came out of the deployment with the name from the prestaged account and already in the domain.

## The result

![About Windows on the deployed client](images/18-winver.jpg)

About Windows on the new machine: Windows 10 Pro, version 2004, OS build 19041.450, the same build as the install image on the server.

## What I learned

- The boot image and the install image are two separate things. A client that downloads the boot program but then has nothing to boot from is usually a missing or offline boot image.
- When DHCP and WDS share a server, both DHCP boxes on the WDS properties have to be checked. Otherwise the client never learns where the PXE server is.
- "Continue the PXE boot unless the user presses the ESC key" removes the F12 race. The machine boots on its own every time.
- Prestaging the computer account in Active Directory decides the machine's name and its folder before the machine exists, instead of leaving it to a random name.
- One deployment produced a named, domain-joined, fully installed Windows 10 machine without anyone touching the client. That is the whole reason WDS exists in an IT department.
