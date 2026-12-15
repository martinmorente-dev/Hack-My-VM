# Grenade

🌐 [English](README.md) | [Spanish](README.es.md) | [Back](https://github.com/martinmorente-dev/Hack-My-VM/blob/main)

<img width="1327" height="1185" alt="image" src="https://github.com/user-attachments/assets/4eef1966-4075-4fae-a734-9182a7bd13a4" />


<br><br>
## About this machine

**Grenade** is a Hack My VM machine centered around exploiting a vulnerable **WordPress** installation and then escalating privileges through a **Linux kernel vulnerability**.

Initial access is gained through an unauthenticated remote code execution vulnerability in the GiveWP WordPress plugin, which allows running commands as the web server user. From there, user credentials are found in a backup file encoded in a non-standard format, allowing login via SSH. Root access is finally achieved by exploiting a kernel-level privilege escalation flaw.

**Main topics covered:**

- WordPress enumeration with WPScan
- Exploiting a WordPress plugin RCE vulnerability
- Credential discovery and decoding
- Linux kernel privilege escalation

For the full step-by-step walkthrough, check out the write-up included in this folder.

## 📄 Writeup

- 🇬🇧 [English version](Grenade_EN.pdf)
- 🇪🇸 [Versión en español](Grenade.pdf)
