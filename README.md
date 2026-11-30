<p align="center">
  <img src="bin/banner.png" alt="Kiri 3ds Universal Translator" width="100%">
</p>

# Kiri 3ds Universal Translator

**Ver 1.1.1**

[Español](#español) · [English](#english) · [Descargar / Download](../../releases/latest) · [Issues](../../issues) · kiri3ds@gmail.com

---

## Español

Hola! Esto es **Kiri**, un programa para traducir juegos de 3DS al idioma que tu quieras.
Lo haces con tus propios juegos, que tienes que sacar tu mismo de tu consola y desencriptar.

Lo hice yo, KiriLUL ([mi canal de YouTube](https://www.youtube.com/@KiriLUL)). El programa esta en español y en ingles (se cambia con el selector ES / EN de la barra superior).

### Que hace

- Saca los textos de los juegos y los puedes traducir uno por uno.
- Tiene una pantallita que enseña como se vera el texto en el juego, con su letra y su cuadro.
  Si el texto es muy largo, la flechita pasa a la pagina siguiente, como en el juego.
- Aprende como es el cuadro de texto de cada juego sacando fotos del emulador (tecla F9).
- Puede traducir solo con un modelo que corre en tu PC (se descarga desde el programa).
- Pone las letras que le faltan a la fuente del juego (por ejemplo la ñ y las tildes).
- Cambia las imagenes y los videos del juego, y el nombre que sale en el menu HOME.
- Convierte juegos entre .cci, .3ds y .cia, y los desencripta por el camino.
- Al final te crea el juego traducido para el emulador o para tu 3DS.

### Como se usa

1. Baja el zip de [Releases](../../releases/latest) y descomprimelo donde quieras.
2. Mete tu juego desencriptado en la carpeta "Decrypted games".
3. Abre `Kiri.exe`, elige el juego y dale a "Crear proyecto".

No hay que instalar nada. Tus proyectos se guardan en "output\Projects" y los juegos que traduzcas salen en "output\Translated games".

### Requisitos

**Minimos** (para que el programa se ejecute, sin las opciones extras)

| Componente | Especificacion |
|---|---|
| Sistema operativo | Windows 10 version 1607 o posterior, 64 bits |
| Procesador | x64, 2 nucleos |
| Memoria RAM | 4 GB |
| Graficos | Compatible con DirectX 9 o superior |
| Pantalla | 1366 x 768 |
| Almacenamiento | 500 MB, mas unos 3-5 GB por proyecto de juego completo |
| Software | Ninguno (el entorno .NET va incluido) |

**Recomendados** (para usar todo el programa)

| Componente | Especificacion |
|---|---|
| Sistema operativo | Windows 10 (22H2) o Windows 11, 64 bits |
| Procesador | x64, 6 nucleos o mas |
| Memoria RAM | 16 GB |
| Graficos | Tarjeta dedicada con Vulkan 1.2 (NVIDIA, AMD o Intel) y 8 GB de memoria de video |
| Pantalla | 1920 x 1080 |
| Almacenamiento | SSD con 30 GB libres |
| Red | Conexion a internet para descargar las cosas extra (una sola vez) |
Ojo: Windows puede decir que el programa es peligroso porque no esta firmado. Es normal en programas pequeños.

### Importante

- No trae ningun juego. Tienes que usar los tuyos.
- No trae programas de otras personas. Las cosas extra (el modelo para traducir, Whisper, ffmpeg, el emulador
  y las herramientas de conversion) se bajan desde el programa y se guardan en la carpeta "bin\Programs".
- No tiene nada que ver con Nintendo.
- Es gratis, pero el codigo es cerrado.

### Algo no va bien o tienes una idea?

Cuentamelo de una de estas dos formas:

- En el panel de **[Issues](../../issues)** de GitHub (boton "New issue").
- Mandandome un email a **kiri3ds@gmail.com**.

Dime que juego es, que paso y, si puedes, mandame el informe del analizador (esta en el menu de explorar del programa).

Todo lo que me cuentes, tus ideas y las cosas que no funcionan, me ayuda a que Kiri funcione con el tiempo al 100%. Gracias por ayudar!

### Condiciones de uso

- Es gratis y puedes usarlo para tus traducciones.
- Los juegos que traduzcas llevan una linea que dice "Traducido por Kiri & (tu nombre)". Por favor no la quites.
- No se puede vender el programa ni subirlo como si fuera tuyo.
- El programa se da tal cual, sin garantia. Usalo bajo tu responsabilidad.

Mas detalles en [LICENSE.txt](LICENSE.txt).

---

## English

Hi! This is **Kiri**, a program to translate 3DS games into any language you want.
You use your own games: you have to dump them from your own console and decrypt them yourself.

I made it, KiriLUL ([my YouTube channel](https://www.youtube.com/@KiriLUL)). The program is available in Spanish and English (change it with the ES / EN switch in the top bar).

### What it does

- It pulls the texts out of the games so you can translate them one by one.
- It has a little screen that shows how the text will look in the game, with its font and its box.
  If the text is very long, the little arrow turns the page, just like in the game.
- It learns what each game's text box looks like by taking photos of the emulator (F9 key).
- It can translate by itself with a model that runs on your PC (downloaded from inside the program).
- It adds the letters the game's font is missing (like the ñ and accents).
- It changes the game's images and videos, and the name shown in the HOME menu.
- It converts games between .cci, .3ds and .cia, and decrypts them along the way.
- At the end it makes the translated game for the emulator or for your 3DS.

### How to use it

1. Download the zip from [Releases](../../releases/latest) and unzip it anywhere.
2. Put your decrypted game in the "Decrypted games" folder.
3. Open `Kiri.exe`, pick the game and press "Crear proyecto".

Nothing to install. Your projects are saved in "output\Projects" and the games you translate come out in "output\Translated games".

### Requirements

**Minimum** (to run the program, without the extra options)

| Component | Specification |
|---|---|
| Operating system | Windows 10 version 1607 or later, 64-bit |
| Processor | x64, 2 cores |
| Memory (RAM) | 4 GB |
| Graphics | DirectX 9 compatible or higher |
| Display | 1366 x 768 |
| Storage | 500 MB, plus about 3-5 GB per full-game project |
| Software | None (the .NET runtime is included) |

**Recommended** (to use the whole program)

| Component | Specification |
|---|---|
| Operating system | Windows 10 (22H2) or Windows 11, 64-bit |
| Processor | x64, 6 cores or more |
| Memory (RAM) | 16 GB |
| Graphics | Dedicated card with Vulkan 1.2 (NVIDIA, AMD or Intel) and 8 GB of video memory |
| Display | 1920 x 1080 |
| Storage | SSD with 30 GB free |
| Network | Internet connection to download the extra things (one time only) |
Heads up: Windows may say the program is dangerous because it is not signed. That is normal for small programs.

### Important

- It comes with no games. You have to use your own.
- It comes with no programs from other people. The extra things (the translation model, Whisper, ffmpeg, the emulator
  and the conversion tools) are downloaded from inside the program and kept in the "bin\Programs" folder.
- It has nothing to do with Nintendo.
- It is free, but the code is closed.

### Something is wrong, or you have an idea?

Tell me in one of these two ways:

- In the **[Issues](../../issues)** panel on GitHub ("New issue" button).
- By sending me an email at **kiri3ds@gmail.com**.

Tell me which game it is, what happened and, if you can, send me the analyser report (it is in the program's explore menu).

Everything you tell me, your ideas and the things that do not work, helps Kiri eventually work 100%. Thanks for helping!

### Terms of use

- It is free and you can use it for your translations.
- The games you translate carry a line that says "Traducido por Kiri & (your name)". Please do not remove it.
- You may not sell the program or upload it as if it were yours.
- The program is provided as it is, with no warranty. Use it at your own risk.

More details in [LICENSE.txt](LICENSE.txt).
