<p align="center">
  <b>English</b> | <a href="#español">Español</a>
</p>

# PS4 Ports

Native ports of classic games for PS4 with GoldHEN, built with OpenOrbis. These are **not emulators**: they run open-source C reimplementations adapted to the console.

> Fan project, non-profit. It is not sold and no payment is requested for it.

## Available ports

### Super Mario World (PS4 Port)
Based on [snesrev/smw](https://github.com/snesrev/smw).
- Full-screen 1080p
- Save game with automatic backup
- 2-player mode
- Built-in menu (L3 + R3)
- Turbo with R2 and rumble
- English and Spanish (Latin American) in a single PKG

### The Legend of Zelda: A Link to the Past (PS4 Port)
Based on [snesrev/zelda3](https://github.com/snesrev/zelda3).
- Full-screen 1080p
- Original in-game saves with backup
- Built-in menu (L3 + R3)
- Turbo with R2 and rumble
- Optional enhancements: switch items with L/R, turn while dashing, collect items with the sword
- English and Spanish (Castilian) in a single PKG

### Super Metroid (PS4 Port)
Based on [snesrev/sm](https://github.com/snesrev/sm).
- Full-screen 1080p with three screen modes (stretched, 4:3 with bars, sharp integer scale)
- Save game with automatic backup, shared between both languages
- Built-in menu (L3 + R3)
- Three button layouts and adjustable stick deadzone
- Turbo with R2 and rumble
- No sprite limits (no sprite flicker)
- English and Spanish in a single PKG

### The Legend of Zelda: The Minish Cap (PS4 Port)
Based on [999sian/tmc](https://github.com/999sian/tmc) (Project Picori), built on the [zeldaret/tmc](https://github.com/zeldaret/tmc) decompilation.
- Full-screen 1080p with three screen modes (sharp integer scale, 3:2 full height, stretched)
- Original-compatible saves with automatic backup
- Built-in menu (L3 + R3) with remappable controls and adjustable volume
- 2x fast-forward with R2
- English and Spanish in a single PKG, built on the European version

## Downloads

Go to the [Releases](../../releases) section and download the ZIP for the game you want. Each one includes the PKG, a README and the license.

## Installation

1. Extract the PKG from the ZIP.
2. Transfer it to your PS4 via USB or FTP.
3. Install it with GoldHEN (Package Installer).
4. Launch the game. The first time, it creates its data folder under `/data` (for example `/data/smw`, `/data/zelda3`, `/data/sm` or `/data/tmc`).

**Updating from a previous version:** install the new PKG over the old one. Your saves and settings are kept.

## Compatibility

Tested on a PS4 Fat with firmware 12.50 and GoldHEN. Other models or firmware versions may behave differently.

## Exiting the game

`L1 + R1 + L2 + R2 + Options`

## Language

All four ports include English and Spanish. The first time you open the game, a screen asks you to choose the language. You can change it later in the port menu (L3 + R3), under **Idioma / Language**. The port menu, the credits and the error screens follow the chosen language.

| Game | Changing language |
|---|---|
| Super Mario World | Closes the game once; open it again to use the new language |
| Super Metroid | Closes the game once; saves are shared between both languages |
| Zelda: A Link to the Past | Instant, no restart needed |
| The Minish Cap | Instant, no restart needed |

Notes:
- A Link to the Past: some in-game graphics (for example the Start item screen) are images and stay in English in both languages.
- Super Metroid: the first intro screen in the Spanish version stays in English; this comes from the translation itself.

## Found a bug?

Join the [Discord](https://discord.gg/KZgG2Cx9tV) and report it, attaching the `log.txt` file from the game's folder under `/data`.

## Credits

- **snesrev and elzo_d:** smw, zelda3 and sm projects (MIT license).
- **999sian:** tmc port project, Project Picori (GPL-3.0 license).
- **zeldaret:** The Minish Cap decompilation.
- **agbplay:** sound engine (LGPL-3.0).
- **OpenOrbis:** PS4 toolchain.
- **SlayerIbn:** Super Mario World Spanish translation (v1.2).
- **D_Skywalk:** Zelda: A Link to the Past Spanish translation (Castilian), based on the translation by Pablito (Sayans Traductions).
- **Klint:** Super Metroid Spanish translation.

The original licenses (MIT for smw, zelda3 and sm; GPL-3.0 for The Minish Cap) are included in each download, along with the readmes of the translations where the authors provide them.

## License

The ports based on snesrev projects are MIT. The Minish Cap port is free software under GPL-3.0; its source code is in this repository.

## Legal notice

Super Mario World, The Legend of Zelda and Super Metroid are © Nintendo. This project is independent, is not affiliated with or endorsed by Nintendo, and is shared solely for preservation and non-profit entertainment purposes.

---

# Español

<p align="center">
  <a href="#ps4-ports">English</a> | <b>Español</b>
</p>

Ports nativos de juegos clásicos para PS4 con GoldHEN, hechos con OpenOrbis. **No son emuladores**: ejecutan reimplementaciones en C de código abierto, adaptadas a la consola.

> Proyecto de fans, sin fines de lucro. No se vende ni se cobra por él.

## Ports disponibles

### Super Mario World (PS4 Port)
Basado en [snesrev/smw](https://github.com/snesrev/smw).
- Pantalla completa a 1080p
- Guardado con copia de seguridad automática
- Modo de 2 jugadores
- Menú propio (L3 + R3)
- Turbo con R2 y vibración
- Español latino e inglés en un solo PKG

### The Legend of Zelda: A Link to the Past (PS4 Port)
Basado en [snesrev/zelda3](https://github.com/snesrev/zelda3).
- Pantalla completa a 1080p
- Guardado original con copia de seguridad
- Menú propio (L3 + R3)
- Turbo con R2 y vibración
- Mejoras opcionales: cambiar de objeto con L/R, girar mientras corres, recoger objetos con la espada
- Español (castellano) e inglés en un solo PKG

### Super Metroid (PS4 Port)
Basado en [snesrev/sm](https://github.com/snesrev/sm).
- Pantalla completa a 1080p con tres modos de pantalla (estirada, 4:3 con barras, escala entera nítida)
- Guardado con copia de seguridad automática, compartido entre los dos idiomas
- Menú propio (L3 + R3)
- Tres esquemas de botones y zona muerta del stick ajustable
- Turbo con R2 y vibración
- Sin límite de sprites (sin parpadeo de sprites)
- Español e inglés en un solo PKG

### The Legend of Zelda: The Minish Cap (PS4 Port)
Basado en [999sian/tmc](https://github.com/999sian/tmc) (Project Picori), construido sobre la decompilación de [zeldaret/tmc](https://github.com/zeldaret/tmc).
- Pantalla completa a 1080p con tres modos de pantalla (escala entera nítida, 3:2 a toda la altura, estirada)
- Guardado compatible con el original y copia de seguridad automática
- Menú propio (L3 + R3) con controles reasignables y volumen ajustable
- Avance rápido 2x con R2
- Español e inglés en un solo PKG, sobre la versión europea

## Descargas

Ve a la sección [Releases](../../releases) y baja el ZIP del juego que quieras. Cada uno incluye el PKG, un LEEME y la licencia.

## Instalación

1. Extrae el PKG del ZIP.
2. Pásalo a tu PS4 por USB o FTP.
3. Instálalo con GoldHEN (Package Installer).
4. Abre el juego. La primera vez crea su carpeta de datos en `/data` (por ejemplo `/data/smw`, `/data/zelda3`, `/data/sm` o `/data/tmc`).

**Si actualizas desde una versión anterior:** instala el PKG nuevo encima del viejo. Tus partidas y tu configuración se conservan.

## Compatibilidad

Probados en PS4 Fat con firmware 12.50 y GoldHEN. En otros modelos o firmware puede variar.

## Salir del juego

`L1 + R1 + L2 + R2 + Options`

## Idioma

Los cuatro ports incluyen español e inglés. La primera vez que abras el juego, una pantalla te pide elegir el idioma. Después puedes cambiarlo en el menú del port (L3 + R3), en **Idioma / Language**. El menú del port, los créditos y las pantallas de error siguen el idioma elegido.

| Juego | Cambio de idioma |
|---|---|
| Super Mario World | Cierra el juego una vez; ábrelo de nuevo y usa el idioma nuevo |
| Super Metroid | Cierra el juego una vez; las partidas se comparten entre los dos idiomas |
| Zelda: A Link to the Past | Inmediato, no hace falta reiniciar |
| The Minish Cap | Inmediato, no hace falta reiniciar |

Notas:
- A Link to the Past: algunos gráficos del juego (por ejemplo la pantalla de objetos de Start) son imágenes y se quedan en inglés en los dos idiomas.
- Super Metroid: la primera pantalla de la introducción en la versión en español queda en inglés; viene de la propia traducción.

## ¿Encontraste un error?

Entra al [Discord](https://discord.gg/KZgG2Cx9tV) y repórtalo adjuntando el archivo `log.txt` de la carpeta del juego en `/data`.

## Créditos

- **snesrev y elzo_d:** proyectos smw, zelda3 y sm (licencia MIT).
- **999sian:** proyecto del port de tmc, Project Picori (licencia GPL-3.0).
- **zeldaret:** decompilación de The Minish Cap.
- **agbplay:** motor de sonido (LGPL-3.0).
- **OpenOrbis:** toolchain para PS4.
- **SlayerIbn:** traducción al español de Super Mario World (v1.2).
- **D_Skywalk:** traducción al español (castellano) de Zelda: A Link to the Past, basada en la traducción de Pablito (Sayans Traductions).
- **Klint:** traducción al español de Super Metroid.

Las licencias originales (MIT para smw, zelda3 y sm; GPL-3.0 para The Minish Cap) se incluyen en cada descarga, junto con los LEEME de las traducciones cuando los autores los proporcionan.

## Licencia

Los ports basados en proyectos de snesrev son MIT. El port de The Minish Cap es software libre bajo GPL-3.0; su código fuente está en este repositorio.

## Aviso legal

Super Mario World, The Legend of Zelda y Super Metroid son © Nintendo. Este proyecto es independiente, no está afiliado ni respaldado por Nintendo y se comparte únicamente con fines de preservación y entretenimiento sin fines de lucro.
