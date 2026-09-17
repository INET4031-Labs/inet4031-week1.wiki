# Week 1 Lab: Hypervisor Setup, Ubuntu Server, and SSH Access

## What you'll be able to do after this lab

- Install a Type 2 hypervisor and create a virtual machine from scratch
- Install Ubuntu Server (no GUI) and understand why a server distro skips the desktop
- Configure NAT port forwarding so a VM on your computer is reachable over SSH on local network
- Connect to that VM from your own terminal, not the VirtualBox window
- Install and configure Git locally

This VM is the box you will keep using all semester. Treat this setup like you're standing up a real server, not a throwaway sandbox.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
|------|----------------|
| **VM (Virtual Machine)** | A full computer that runs inside your real computer, in software. It has its own operating system, storage, and network settings, separate from your actual device. |
| **Hypervisor** | The software that creates and runs VMs. VirtualBox is the hypervisor you're installing in this lab. |
| **ISO** | A single file that's an exact copy of an installation disc. You "boot" a VM from an ISO the same way you'd boot a real computer from a USB installer. |
| **GUI (Graphical User Interface)** | The visual, point-and-click desktop most operating systems have. Ubuntu Server has none, you interact with it entirely through typed commands. |
| **CLI (Command Line)** | The text-only interface you use instead of a GUI, typing commands and reading text output. This is how you'll interact with your VM all semester. |
| **CPU** | Short for Central Processing Unit, basically how many processor "cores" you're giving your VM to work with. |
| **RAM / Memory** | Short-term working memory your VM uses while it's running. More RAM means it can comfortably run more things at once without slowing down or crashing. |
| **VDI (Virtual Disk Image)** | The file format VirtualBox uses to store your VM's hard drive as a single file on your actual computer. |
| **x86-64 / amd64** | The standard 64-bit processor architecture used by Intel and AMD chips. Ubuntu calls this architecture "amd64" on its download page. |
| **ARM64 / arm64** | A different processor architecture used by Apple Silicon chips (M1/M2/M3/M4) and some other devices. A VM built for x86-64 will not run on ARM64 hardware, and vice versa. |
| **LTS (Long-Term Support)** | An operating system release that gets years of updates and security patches, instead of being phased out after a few months. Ubuntu Server LTS releases are the stable, recommended choice for real servers. |
| **NAT (Network Address Translation)** | The default way VirtualBox connects your VM to the internet. Your VM can reach out to the internet, but nothing outside your computer can reach in, unless you explicitly open a path with port forwarding. |
| **Port Forwarding** | A rule that says "traffic hitting this port on my computer should be redirected to this port inside the VM." It's how you get through NAT's default do-not-enter-from-outside behavior for one specific service, like SSH. |
| **SSH (Secure Shell)** | A secure way to remotely log into and control another computer's command line over a network, in this case, your VM, from your own computer's terminal. |
| **OpenSSH** | The actual software that runs on your VM and listens for incoming SSH connections. Without it installed and running, SSH has nothing to connect to. |
| **IP Address** | The numeric address a device uses to identify itself on a network, similar to a street address for a house. |

---

## Before You Begin: Create Your Google Docs & Check Your Platform

Create a Google Docs for Lab 1. This is what you will submit by the end of the lab, which will contain your discussion question answers and screenshots.

VirtualBox and the Ubuntu ISO you need both depend on your CPU architecture. Getting this wrong at download time is the most common way to lose an hour before you've even started.

**Windows:**
Settings → System → About → look at "System type." You're looking for **x64-based processor** (standard Intel/AMD) vs. **ARM-based processor** (rare, mostly newer Surface/Snapdragon devices). Almost everyone in this class is x64.

<img width="712" height="495" alt="image" src="https://github.com/user-attachments/assets/21f604d7-3b71-4d76-80b0-004363023814" />


**Mac:**
 → About This Mac. Look at the "Chip" line:
- **Apple M1 / M2 / M3 / M4** → Apple Silicon (ARM64)
- **Intel Core i5/i7/i9** → Intel (x86-64)

<img width="275" height="481" alt="image" src="https://github.com/user-attachments/assets/69619936-fd03-47ca-95f7-e2d9a597ea9c" />


**Why this matters:** an Apple Silicon Mac can only run ARM64 guest operating systems in VirtualBox. If you download the standard x86-64 Ubuntu Server ISO on an M-series Mac, the VM will not boot at all. This isn't a settings problem, it's an architecture mismatch, so get this right before you download anything.


In your Google Docs, write down your answer to the following question. If you're unsure, we encourage you to check outside sources for all of the questions!

> **Discussion Q1:** Two students in the same room, same lab, same instructions, can end up needing completely different files depending on hardware they didn't choose. Where else in IT work does "the platform you happen to be on" quietly change what the correct procedure even is? Can you think of a case from an internship, job, or even just your own devices?

---

## Part 1: Install VirtualBox

Download VirtualBox from the [official site](https://www.virtualbox.org/wiki/Downloads), matching your architecture from above:

- Windows (x64)
- macOS Intel
- macOS Apple Silicon

Run the installer with default settings. No custom configuration needed at this stage.

<img width="976" height="652" alt="image" src="https://github.com/user-attachments/assets/df1b1cf3-2b17-46d0-905e-2de5b3e9f495" />

After finishing the installation, open VirtualBox and you should see this screen pop up. This is the homepage of VirtualBox and where you can manage any VMs you create in the application.

In your Google Docs, write down your answer to the following question.

> **Discussion Q2:** VirtualBox is one of several hypervisors (VMware, Hyper-V, Parallels, and others exist too). Why might a company standardize its whole engineering team on one specific hypervisor instead of letting each engineer pick their favorite? What would that freedom actually cost the team? Each of these tools has its own menus for things like network settings and port forwarding, meaning the steps you just followed in this lab would look completely different on VMware or Hyper-V.

---

## Part 2: Download the Correct Ubuntu Server ISO

You need the **Server (non-GUI)** install image, not Desktop. This is intentional: everything you do this semester happens at the command line, and a server distro doesn't waste resources on a GUI it will never use.

Match the ISO architecture to your host:
- [Intel/AMD Windows, Intel Mac](https://ubuntu.com/download/server#release-notes-tab-lts) → **amd64** Ubuntu Server ISO **26.04.1 LTS**
- [Apple Silicon Mac hosts](https://ubuntu.com/download/server/arm) → **arm64** Ubuntu Server ISO **26.04.1 LTS**

Download it and store it somewhere in your computer. You'll eventually use this file to configure a VM with Ubuntu Server, but we'll get to that soon.

In your Google Docs, write down your answer to the following question.

> **Discussion Q3:** Ubuntu ships a new LTS (Long-term Support) release roughly every two years and supports each one for years afterward, rather than pushing everyone to the newest release immediately. Non-LTS releases only get 9 months of support versus the years for LTS. Why would a server distro (distribution) optimize for that kind of stability instead of shipping the latest features as fast as possible?

---

## Part 3: Create and Configure the VM

In VirtualBox Manager:

1. **New** → name the VM, find and select your Ubuntu Server ISO you just downloaded. This should automatically populate the OS type, distribution, and version. Then ensure that **"Proceed with Unattended Installation"** is unchecked. Depending on your platform, you may either need to hit "Next" to configure the VM or you'll need to navigate through a drop-down menu of "Specify virtual hardware" and "Specify virtual hard disk."
2. Configure the base memory to be at least 4 GB (4096 MB) [If you can spare it, I'd recommend upping it to 6 GB instead (6144 MB)!]
3. Then, configure the number of CPUs to be at least 2. The application stack we'll be working with this semester shouldn't demand too much.
4. Create a virtual hard disk in VDI file type & format at **40 GB** (matches the disk sizing used for the rest of the course, so you don't hit storage problems by Week 9)
5. Afterwards, click "Finish" and you should see your VM populate on the home page.
6. **Take a screenshot of your VM configuration similar to the example below and paste it into your Google Docs.**
<img width="1069" height="777" alt="image" src="https://github.com/user-attachments/assets/d7870f82-5cae-463c-9eb9-51ef057adec0" />

Start the VM and walk through the Ubuntu Server installer: language, keyboard layout, network (leave default NAT settings as-is for now), disk (use the whole guided/default layout), and profile setup. This is where you create the username and password you'll use to log in and SSH later. It is important that you remember your login details. **Keep in mind that throughout this entire process, the VM won't accept your mouse and you'll have to navigate through the GUI with your keyboard. This is something that you'll get comfortable with when interacting with VMs.**

> **⚠️ Do not skip:** the installer will ask whether to install OpenSSH server, usually as a checkbox on the "Featured Server Snaps" or SSH setup screen. **Check this box.** If you skip it, the VM has no SSH service running at all, and you will get connection refused in Part 5 with no obvious reason why. If you already finished the install without checking it, you can fix it from inside the VM's own console with `sudo apt update && sudo apt install openssh-server -y`, but it's one less thing to debug if you catch it during install.

<img width="1003" height="635" alt="image" src="https://github.com/user-attachments/assets/96b85f0d-0680-4e0a-a897-32e89506f315" />

Let the install finish and reboot. It may take a second for it to finish the installation. You should land at a plain text login prompt, no desktop, no GUI. That's expected.

In your Google Docs, write down your answer to the following question.

> **Discussion Q4:** You just installed a full operating system without ever seeing a desktop or using a mouse. What are the benefits of not having a desktop GUI attached to the server? Why might teams opt for this instead of using the desktop version of a distro?

---

## Part 4: Configure Host-only Network & Port Forwarding for SSH

Right now the VM can reach the internet, but nothing outside the VM can reach it, on purpose. That's how VirtualBox's default NAT networking is designed to work.

1. **Shut down the VM** (close the window and ensure that you select "Send the shutdown signal." You never want to select "Power off Machine" because that's the equivalent of yanking the power cord out of a desktop tower.)
2. Hover over one of the icons on the left side of the VirtualBox Manager. One of the icons should be "Network."
3. Ensure you're on the Host-only Network tab then create a new network. Leave it at the default values.
4. Then go back into your VM Manager, select the VM → **Settings → Network → Adapter 2**
5. Enable **Network Adapter** and attach it to your Host-only Network.
<img width="940" height="565" alt="image" src="https://github.com/user-attachments/assets/9edae6e6-715b-4cfd-be3c-d9aa64e677ca" />

6. Go back to **Adapter 1** and ensure it's attached to **NAT.**
7. Click **Port Forwarding.**
8. Add a rule:

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|------|----------|---------|-----------|----------|------------|
| SSH  | TCP      | (blank) | 2222      | (blank)  | 22         |

<img width="558" height="349" alt="image" src="https://github.com/user-attachments/assets/373a0365-3971-4fda-b1c3-2951bd243b69" />

This maps port 2222 on your own computer to port 22 (the guest's SSH port) inside the VM. Guest port stays the standard 22; host port is 2222 so it doesn't collide with anything your own machine might already be using on port 22.

**Take a screenshot of your port forwarding rule configured and paste it into your Google Docs.**

Boot the VM back up.

In your Google Docs, write down your answer to the following question.

> **Discussion Q5:** Your SSH connection only works from your own computer right now, because it's going through a NAT rule that only exists on your machine. If this VM were a real team server that three other people also needed to reach, what would have to change about this network setup? Why do you think most companies don't just port-forward every internal server out to the open internet the way you just did for yourself?

---

## Part 5: SSH into the VM

From a terminal on your **host** machine (not the VirtualBox window):

```
ssh <your-username>@127.0.0.1 -p 2222
```

- **Mac/Linux:** use the built-in Terminal app.
- **Windows:** use CMD or PowerShell.

Accept the host key fingerprint prompt (first connection only), enter your password, and confirm you land at your VM's shell prompt, not your host's.

If the address `127.0.0.1` doesn't work for you, then log into your VM using the VirtualBox window and type in `ip address` into the command line. You should see a few listings for potential addresses that may help you SSH into your VM. Replace the IP address in your SSH command and see which addresses allow you access into your VM.

Run `whoami` and `hostname` to confirm you're actually inside the guest. **Take a screenshot of both commands' outputs and paste it into your Google Doc.**

<img width="222" height="93" alt="image" src="https://github.com/user-attachments/assets/6812d4c1-cd8a-4cdc-819d-ef3e3d4926b6" />

---

## Part 6: Install and Configure Git

From your SSH session, inside the VM, input the following commands:

```
sudo apt update
sudo apt install git -y
git config --global user.name "Your Name"
git config --global user.email "your-email@personal.com"
git config --list
git --version
```

Ensure that when you're configuring your user name and user email, you put in your full name and the email address that's associated with your GitHub account.

<img width="547" height="126" alt="image" src="https://github.com/user-attachments/assets/82bb2bcc-c779-498f-898b-9be058c87776" />

---

## Deliverables

Screenshots showing:
1. VM created in VirtualBox with correct settings
2. Port forwarding rule configured
3. Successful SSH session with `whoami` and `hostname` output
4. `git config --list` and `git --version` output

Plus answers to the discussion questions above.

Submit your Google Doc into the corresponding Lab Assignment in Canvas.

---

## Preparing for Next Week

Next week's focus is Git and GitHub fundamentals, plus your first hands-on work with Docker. You'll be given a working IT ticket incident-tracking application built with Flask, a Python web framework, and your job is to containerize it. This same application and repository carry through the rest of the semester: each week you'll build directly on what you set up the week before, adding a new layer of infrastructure and picking up the practices that go with it in real environments.