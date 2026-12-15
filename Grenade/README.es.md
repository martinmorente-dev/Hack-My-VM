# Grenade

🌐 [Inglés](README.md) | [Español](README.es.md) | [Volver](../README.md)


<img width="1327" height="1185" alt="image" src="https://github.com/user-attachments/assets/4eef1966-4075-4fae-a734-9182a7bd13a4" />

<br><br>
## Sobre esta máquina

**Grenade** es una máquina de Hack My VM centrada en explotar una instalación vulnerable de **WordPress** y, posteriormente, escalar privilegios aprovechando una **vulnerabilidad del kernel de Linux**.

El acceso inicial se consigue mediante una vulnerabilidad de ejecución remota de código sin autenticación en el plugin GiveWP de WordPress, que permite ejecutar comandos como el usuario del servidor web. A partir de ahí, se encuentran las credenciales del usuario en un archivo de backup codificado en un formato no estándar, lo que permite iniciar sesión por SSH. El acceso a root se consigue finalmente explotando un fallo de escalada de privilegios a nivel de kernel.

**Temas principales que se tratan:**

- Enumeración de WordPress con WPScan
- Explotación de una vulnerabilidad RCE en un plugin de WordPress
- Descubrimiento y decodificación de credenciales
- Escalada de privilegios en el kernel de Linux

Para ver el proceso completo paso a paso, consulta el writeup incluido en esta carpeta.


## 📄 Writeup

- 🇬🇧 [Versión Inglés](Grenade_EN.pdf)
- 🇪🇸 [Versión Español](Grenade.pdf)
