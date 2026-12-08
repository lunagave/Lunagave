![Luna mosaico de bienvenida](luna-mosaico-bienvenida.webp)

## ¡Bienvenido a Luna! 🌙

¡Hola! Soy Luna. Aquí comparto mis proyectos para hacer Linux más fácil y bonito, sin complicaciones.

### Mis repositorios

- [Lunagave](https://github.com/lunagave/Lunagave) — Cambia tu wallpaper fácilmente, basado en pacman y deb.
- [grub-luna](https://github.com/lunagave/grub-luna) — Cambia tu grub fácilmente.
- [flathub](https://github.com/lunagave/flathub) — Mi fork de Flathub, el repositorio de aplicaciones Flatpak.

---



<div align="center">


# 🌙 LUNA


### Fondos de pantalla animados en Linux, fácil y sin plugins


**Pica, elige tu fondo… y listo. Sin terminal, sin complicarte es un plugins basico espero ayude les guste es mi primer aporte .**


`v1.0` &nbsp;•&nbsp; 🐧 Linux &nbsp;•&nbsp; 🟡 Arch / Pacman &nbsp;•&nbsp; 🌀 Debian / Ubuntu (.deb) &nbsp;•&nbsp; 📜 MIT


> **✨ Estable:** Luna v1.0. Versión estable, ya funciona bien.


<img src="luna_terminal.png" alt="Luna — terminal de bienvenida" width="640">


</div>


---


## 🌙 ¿Qué es Luna?


Luna es una app para poner **fondos de pantalla animados**, fácil y sin plugins, para el **usuario común** en Linux.


Pones un **video o una foto como fondo** de tu escritorio, sin terminal y sin complicarte. Solo picas, no escribes comandos.


---


## ✨ ¿Qué hace Luna?


| | Función |
|---|---|
| 🎬 | **Video como fondo** de pantalla, automáticamente |
| 🖼️ | **Imagen como fondo** de pantalla, automáticamente |
| 🎠 | **Carrusel 3D** para elegir tu fondo, con vista grande |
| 🖱️ | **Clic derecho** en una imagen o video: **Poner con Luna** lo pone como fondo, y **Abrir Luna** abre la ventana |
| 🧰 | Luna va directo al menú **Inicio > Utilidades** |
| ⏸️ | **Pausa inteligente**: al maximizar, a pantalla completa, por la batería y si se apaga la pantalla |
| 🔊 | **Volumen y silencio** |
| 🖥️ | **Multi-monitor** |
| 🚀 | **Inicio automático** |
| 🎞️ | **Mejoras de video**: escalado IA, nitidez, estabilización, reducción de ruido, HDR y desenfoque |
| 🐱 | **Acerca de Luna**, en su propia ventana, con el póster y toda la información — y **Funciones** adentro, como submenú |


---

## 📦 AppImage

[![Descargar AppImage](https://lunagave.info/wp-content/uploads/2026/12/appimage-boton.png)](https://lunagave.info/wp-content/uploads/2026/12/Luna-1.0-x86_64.appimage)

**AppImage:** un solo archivo, sin instalar y sin comandos. Bájalo, dale permiso de ejecución y doble clic. Funciona en cualquier distro Linux.

## 📦 Repositorio propio

El repositorio propio ya está en vivo: https://lunagave.info/repo/

**Paso 1: registra el repositorio**

Arch — agrega a `/etc/pacman.conf`:

```
[luna]
SigLevel = Optional TrustAll
Server = https://lunagave.info/repo/arch/$arch
```

Debian:

```bash
echo "deb [trusted=yes] https://lunagave.info/repo/debian stable main" | sudo tee /etc/apt/sources.list.d/luna.list && sudo apt update
```

**Paso 2: instala**

Arch:

```bash
sudo pacman -Sy luna-wallpaper grub-luna
```

Debian:

```bash
sudo apt install luna grub-luna
```

## 🖼️ Formatos
