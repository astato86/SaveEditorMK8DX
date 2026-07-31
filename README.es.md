# mk8d-edit

[English](README.md) · **[Español](README.es.md)** · [Français](README.fr.md) · [Português](README.pt.md)

Editor de partidas guardadas de Mario Kart 8 Deluxe. Modifica
`userdata.dat` (monedas, VR, derapes, Miis, desbloqueables) y
arregla el CRC32 para que el emulador siga aceptando la save.

## Descarga

### Windows

Bajá `mk8d-gui.exe` (o la carpeta completa) desde
[Releases](../../releases). Doble-click en `mk8d-gui.exe` para
correr. El primer arranque puede tardar unos segundos mientras se
desempaqueta el binario.

### macOS

Bajá `mk8d-gui.app` desde [Releases](../../releases). Arrastralo a
`/Applications` y doble-click. Si Gatekeeper lo bloquea la primera
vez: click derecho sobre la app → **Abrir** → **Abrir** de nuevo.

## Cómo se usa

1. Arrastrá `userdata.dat` a la ventana (o click en el cuadro gris
   para elegirlo con el file dialog). La ventana muestra el estado
   actual de tu save (tamaño, CRC, nombre del perfil, sección Mii,
   unlock flags).

2. Click en uno de los tres botones para aplicar un cambio. Un
   dialog de confirmación muestra exactamente qué va a pasar antes
   de escribir nada.

3. Antes del primer cambio sobre un archivo cargado, el original
   se copia a `<archivo>.bak`. El dialog pregunta antes de
   sobrescribir un backup existente.

> **Nota**: la app modifica el archivo en el mismo lugar —
> sobrescribe el mismo `userdata.dat` que abriste, en la misma
> carpeta. Nunca copia ni mueve el archivo. El `.bak` es la única
> forma de revertir.

### Qué hace cada botón

- **Erase Miis** — borra toda la sección Mii
  (`0x023F8..0x10000`, ~56 KB). Cada Mii guardado, cada jugador
  registrado, cada fantasma se elimina. Stats y desbloqueables
  quedan intactos.

- **Unlock All** — pone todos los 200 bytes de unlock flags en
  `0x2128` a `1`, escribe 3-estrellas en cada grupo de pistas, y
  maximiza los Main Stats (monedas, derapes, mini-turbos, etc.) más
  tournament battles. VR (race rating / battle rating) no se toca.

- **Reset ELO** — pone race rating y battle rating ambos en 1000
  (el valor inicial). Usalo cuando quieras empezar un climb online
  fresco de cero.

## Cómo funciona

`userdata.dat` tiene un CRC32 guardado en el offset `0x38` que cubre
`0x48..EOF`. Cada botón recalcula ese CRC después de escribir — sin
eso, el emulador rechaza la save. La app nunca toca ningún otro
archivo en la carpeta de saves.

Hacé backup antes de tocar nada:

```bash
cp userdata.dat userdata.dat.bak
```