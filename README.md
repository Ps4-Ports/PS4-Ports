English | [Español](https://github.com/Ps4-Ports/PS4-Ports#espa%C3%B1ol)

# PS4 Ports

Native ports of classic games for PS4 with GoldHEN, built with OpenOrbis. These are not emulators: they run open-source C reimplementations and static recompilations adapted to the console.

Fan project, non-profit. It is not sold and no payment is requested for it.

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
Based on [999sian/tmc](https://github.com/999sian/tmc) (Project Picori), built on the zeldaret/tmc decompilation.

- Full-screen 1080p with three screen modes (sharp integer scale, 3:2 full height, stretched)
- Original-compatible saves with automatic backup
- Built-in menu (L3 + R3) with remappable controls and adjustable volume
- 2x fast-forward with R2
- English and Spanish in a single PKG, built on the European version

### EarthBound (PS4 Port)
Based on [BrianPugh/earthbound](https://github.com/BrianPugh/earthbound), a C reimplementation of the game.

- Native 60 FPS, full-screen 1080p with three screen modes (integer scale, full height 4:3, stretched)
- Original in-game save, kept separate from the save states
- 8 save states you can create anywhere in the game (separate per language)
- Built-in menu (L3 + R3) with remappable controls and adjustable volume
- Optional smooth camera
- 3x fast-forward with R2 (on/off)
- English and Spanish in a single PKG, with the Spanish translation by ShadowOne333 and contributors

### Donkey Kong Country Trilogy (PS4 Ports)
Three independent ports (Donkey Kong Country, Donkey Kong Country 2: Diddy's Kong Quest and Donkey Kong Country 3: Dixie Kong's Double Trouble!), based on the DKC1Recomp, DKC2Recomp and DKC3Recomp static recompilations by elliotttate, running on the snesrecomp engine.

- 60 FPS, full-screen 1080p with three screen modes
- Own save file, plus 8 save states you can create anywhere in the game
- Built-in menu (L3 + R3) with remappable controls and adjustable volume
- 2x fast-forward with R2
- Two-player modes (Team and Contest), using a second controller
- Game text in English; the port menu is in English or Spanish
- Each game is a separate PKG with its own data folder

## Downloads

Go to the Releases section and download the ZIP for the game you want. Each one includes the PKG and a README. The Donkey Kong Country ZIP contains the three PKGs.

## Installation

1. Extract the PKG from the ZIP.
2. Transfer it to your PS4 via USB or FTP.
3. Install it with GoldHEN (Package Installer).
4. Launch the game. The first time, it creates its data folder under /data (for example /data/smw, /data/zelda3, /data/sm, /data/tmc, /data/eb, /data/dkc1, /data/dkc2 or /data/dkc3).

Updating from a previous version: install the new PKG over the old one. Your saves and settings are kept.

## Compatibility

Tested on a PS4 Fat with firmware 12.50 and GoldHEN. Other models or firmware versions may behave differently.

## Exiting the game

L1 + R1 + L2 + R2 + Options

## Language

Super Mario World, A Link to the Past, Super Metroid, The Minish Cap and EarthBound include English and Spanish. The first time you open the game, a screen asks you to choose the language (EarthBound asks twice: first the port menu language, then the game language). You can change it later in the port menu (L3 + R3), under Idioma / Language. The port menu, the credits and the error screens follow the chosen language.

The Donkey Kong Country games are in English only; the language choice applies to the port menu, the credits and the error screens.

| Game | Changing language |
|---|---|
| Super Mario World | Closes the game once; open it again to use the new language |
| Super Metroid | Closes the game once; saves are shared between both languages |
| Zelda: A Link to the Past | Instant, no restart needed |
| The Minish Cap | Instant, no restart needed |
| EarthBound | Game language applies the next time you open the game; the normal save is shared between both languages |
| Donkey Kong Country 1, 2 and 3 | Instant (port menu only), no restart needed |

Notes:

- A Link to the Past: some in-game graphics (for example the Start item screen) are images and stay in English in both languages.
- Super Metroid: the first intro screen in the Spanish version stays in English; this comes from the translation itself.
- EarthBound: in Spanish, some texts that are graphics stay in English (for example "YOU WON" in battles, the town maps, the title and the ending credits). Save states are separate per language.

## Found a bug?

Join the Discord and report it, attaching the log.txt file from the game's folder under /data.

## Credits

- snesrev and elzo_d: smw, zelda3 and sm projects (MIT license).
- 999sian: tmc port project, Project Picori (GPL-3.0 license).
- zeldaret: The Minish Cap decompilation.
- BrianPugh: EarthBound C reimplementation (no license declared in the project).
- Herringway and the EarthBound community: ebsrc disassembly and game data.
- LakeSNES: audio emulation (SPC700/DSP) used by the EarthBound port.
- elliotttate: DKC1Recomp, DKC2Recomp and DKC3Recomp (MIT license).
- Matthew Stan: snesrecomp engine (PolyForm Noncommercial 1.0.0).
- H4v0c21 and Yoshifanatic1: Donkey Kong Country disassemblies used for the recompilation metadata.
- agbplay: sound engine (LGPL-3.0).
- OpenOrbis: PS4 toolchain.
- SlayerIbn: Super Mario World Spanish translation (v1.2).
- D_Skywalk: Zelda: A Link to the Past Spanish translation (Castilian), based on the translation by Pablito (Sayans Traductions).
- Klint: Super Metroid Spanish translation.
- ShadowOne333 and contributors: EarthBound Spanish translation.

## License

The ports based on snesrev projects are MIT. The Minish Cap port is free software under GPL-3.0; its source code is in this repository. The Donkey Kong Country ports use the MIT-licensed DKC recompilations on top of snesrecomp, which is licensed for non-commercial use only (PolyForm Noncommercial 1.0.0): they must never be sold or distributed for payment, and no donations may be requested for them. The EarthBound port is based on BrianPugh/earthbound, which does not declare a license; it is shared strictly as a non-profit fan project and must never be sold or distributed for payment.

## Legal notice

Super Mario World, The Legend of Zelda, Super Metroid, Donkey Kong Country and EarthBound are © Nintendo (Donkey Kong Country © Nintendo / Rare; EarthBound © Nintendo / Ape / HAL). This project is independent, is not affiliated with or endorsed by Nintendo, and is shared solely for preservation and non-profit entertainment purposes. The Donkey Kong Country PKGs contain a copy of the game ROM, and the EarthBound PKG contains game data extracted from the original ROM, which belong to their rights holders.

---

# Español

[English](https://github.com/Ps4-Ports/PS4-Ports#ps4-ports) | Español

# PS4 Ports

Ports nativos de juegos clásicos para PS4 con GoldHEN, hechos con OpenOrbis. No son emuladores: ejecutan reimplementaciones en C y recompilaciones estáticas de código abierto, adaptadas a la consola.

Proyecto de fans, sin fines de lucro. No se vende ni se cobra por él.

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
Basado en [999sian/tmc](https://github.com/999sian/tmc) (Project Picori), construido sobre la decompilación de zeldaret/tmc.

- Pantalla completa a 1080p con tres modos de pantalla (escala entera nítida, 3:2 a toda la altura, estirada)
- Guardado compatible con el original y copia de seguridad automática
- Menú propio (L3 + R3) con controles reasignables y volumen ajustable
- Avance rápido 2x con R2
- Español e inglés en un solo PKG, sobre la versión europea

### EarthBound (PS4 Port)
Basado en [BrianPugh/earthbound](https://github.com/BrianPugh/earthbound), una reimplementación en C del juego.

- 60 FPS nativos, pantalla completa a 1080p con tres modos de pantalla (escala entera, alto completo 4:3, estirada)
- Guardado original del juego, separado de los estados guardados
- 8 estados guardados que puedes crear en cualquier punto del juego (separados por idioma)
- Menú propio (L3 + R3) con controles reasignables y volumen ajustable
- Cámara suave opcional
- Avance rápido 3x con R2 (se activa y desactiva)
- Español e inglés en un solo PKG, con la traducción al español de ShadowOne333 y colaboradores

### Donkey Kong Country Trilogy (PS4 Ports)
Tres ports independientes (Donkey Kong Country, Donkey Kong Country 2: Diddy's Kong Quest y Donkey Kong Country 3: Dixie Kong's Double Trouble!), basados en las recompilaciones estáticas DKC1Recomp, DKC2Recomp y DKC3Recomp de elliotttate, sobre el motor snesrecomp.

- 60 FPS, pantalla completa a 1080p con tres modos de pantalla
- Guardado propio y 8 estados guardados que puedes crear en cualquier punto del juego
- Menú propio (L3 + R3) con controles reasignables y volumen ajustable
- Avance rápido 2x con R2
- Modos de dos jugadores (Team y Contest), con un segundo mando
- Juego en inglés; el menú del port está en inglés o español
- Cada juego es un PKG aparte, con su propia carpeta de datos

## Descargas

Ve a la sección Releases y baja el ZIP del juego que quieras. Cada uno incluye el PKG y un LEEME. El ZIP de Donkey Kong Country contiene los tres PKG.

## Instalación

1. Extrae el PKG del ZIP.
2. Pásalo a tu PS4 por USB o FTP.
3. Instálalo con GoldHEN (Package Installer).
4. Abre el juego. La primera vez crea su carpeta de datos en /data (por ejemplo /data/smw, /data/zelda3, /data/sm, /data/tmc, /data/eb, /data/dkc1, /data/dkc2 o /data/dkc3).

Si actualizas desde una versión anterior: instala el PKG nuevo encima del viejo. Tus partidas y tu configuración se conservan.

## Compatibilidad

Probados en PS4 Fat con firmware 12.50 y GoldHEN. En otros modelos o firmware puede variar.

## Salir del juego

L1 + R1 + L2 + R2 + Options

## Idioma

Super Mario World, A Link to the Past, Super Metroid, The Minish Cap y EarthBound incluyen español e inglés. La primera vez que abras el juego, una pantalla te pide elegir el idioma (EarthBound lo pide dos veces: primero el idioma del menú del port y después el del juego). Después puedes cambiarlo en el menú del port (L3 + R3), en Idioma / Language. El menú del port, los créditos y las pantallas de error siguen el idioma elegido.

Los juegos de Donkey Kong Country están solo en inglés; la elección de idioma se aplica al menú del port, los créditos y las pantallas de error.

| Juego | Cambio de idioma |
|---|---|
| Super Mario World | Cierra el juego una vez; ábrelo de nuevo y usa el idioma nuevo |
| Super Metroid | Cierra el juego una vez; las partidas se comparten entre los dos idiomas |
| Zelda: A Link to the Past | Inmediato, no hace falta reiniciar |
| The Minish Cap | Inmediato, no hace falta reiniciar |
| EarthBound | El idioma del juego se aplica al volver a abrirlo; la partida normal se comparte entre los dos idiomas |
| Donkey Kong Country 1, 2 y 3 | Inmediato (solo el menú del port), no hace falta reiniciar |

Notas:

- A Link to the Past: algunos gráficos del juego (por ejemplo la pantalla de objetos de Start) son imágenes y se quedan en inglés en los dos idiomas.
- Super Metroid: la primera pantalla de la introducción en la versión en español queda en inglés; viene de la propia traducción.
- EarthBound: en español, algunos textos que son gráficos siguen en inglés (por ejemplo "YOU WON" en los combates, los mapas de los pueblos, el título y los créditos finales). Los estados guardados son distintos para cada idioma.

## ¿Encontraste un error?

Entra al Discord y repórtalo adjuntando el archivo log.txt de la carpeta del juego en /data.

## Créditos

- snesrev y elzo_d: proyectos smw, zelda3 y sm (licencia MIT).
- 999sian: proyecto del port de tmc, Project Picori (licencia GPL-3.0).
- zeldaret: decompilación de The Minish Cap.
- BrianPugh: reimplementación en C de EarthBound (el proyecto no declara licencia).
- Herringway y la comunidad de EarthBound: desensamblado ebsrc y datos del juego.
- LakeSNES: emulación del audio (SPC700/DSP) usada por el port de EarthBound.
- elliotttate: DKC1Recomp, DKC2Recomp y DKC3Recomp (licencia MIT).
- Matthew Stan: motor snesrecomp (PolyForm Noncommercial 1.0.0).
- H4v0c21 y Yoshifanatic1: desensamblados de Donkey Kong Country usados para los metadatos de la recompilación.
- agbplay: motor de sonido (LGPL-3.0).
- OpenOrbis: toolchain para PS4.
- SlayerIbn: traducción al español de Super Mario World (v1.2).
- D_Skywalk: traducción al español (castellano) de Zelda: A Link to the Past, basada en la traducción de Pablito (Sayans Traductions).
- Klint: traducción al español de Super Metroid.
- ShadowOne333 y colaboradores: traducción al español de EarthBound.

## Licencia

Los ports basados en proyectos de snesrev son MIT. El port de The Minish Cap es software libre bajo GPL-3.0; su código fuente está en este repositorio. Los ports de Donkey Kong Country usan las recompilaciones DKC (MIT) sobre snesrecomp, que tiene licencia solo para uso no comercial (PolyForm Noncommercial 1.0.0): nunca deben venderse ni distribuirse a cambio de dinero, y no se pueden pedir donaciones por ellos. El port de EarthBound se basa en BrianPugh/earthbound, que no declara licencia; se comparte estrictamente como proyecto de fans sin fines de lucro y nunca debe venderse ni distribuirse a cambio de dinero.

## Aviso legal

Super Mario World, The Legend of Zelda, Super Metroid, Donkey Kong Country y EarthBound son © Nintendo (Donkey Kong Country © Nintendo / Rare; EarthBound © Nintendo / Ape / HAL). Este proyecto es independiente, no está afiliado ni respaldado por Nintendo y se comparte únicamente con fines de preservación y entretenimiento sin fines de lucro. Los PKG de Donkey Kong Country incluyen una copia de la ROM del juego, y el PKG de EarthBound incluye datos del juego extraídos de la ROM original, que pertenecen a sus dueños.
