# mk8d-edit

[English](README.md) · [Español](README.es.md) · **[Français](README.fr.md)** · [Português](README.pt.md)

Éditeur de sauvegardes Mario Kart 8 Deluxe. Modifie `userdata.dat`
(pièces, VR, dérapages, Miis, déblocages) et recalcule le CRC32 pour
que l'émulateur continue de charger la sauvegarde.

## Téléchargement

### Windows

Téléchargez `mk8d-gui.exe` (ou le dossier complet) depuis
[Releases](../../releases). Double-cliquez sur `mk8d-gui.exe` pour
lancer. Le premier démarrage peut prendre quelques secondes pendant
que le binaire se décompresse.

### macOS

Téléchargez `mk8d-gui.app` depuis [Releases](../../releases).
Glissez-le dans `/Applications` et double-cliquez. Si Gatekeeper le
bloque la première fois : clic droit sur l'app → **Ouvrir** →
**Ouvrir** à nouveau.

## Comment l'utiliser

1. Glissez `userdata.dat` dans la fenêtre (ou cliquez sur la zone
   grise pour le choisir via le sélecteur de fichier). La fenêtre
   affiche l'état actuel de votre sauvegarde (taille, CRC, nom du
   profil, section Mii, unlock flags).

2. Cliquez sur un des trois boutons pour appliquer un changement.
   Une boîte de dialogue de confirmation affiche exactement ce qui
   va se passer avant toute écriture.

3. Avant le premier changement sur un fichier chargé, l'original
   est copié vers `<fichier>.bak`. La boîte de dialogue demande
   avant d'écraser une sauvegarde existante.

> **Note** : l'application modifie le fichier sur place — elle
> réécrit le même `userdata.dat` que vous avez ouvert, dans le même
> dossier. Elle ne copie ni ne déplace jamais le fichier. Le `.bak`
> est le seul moyen de revenir en arrière.

### Ce que fait chaque bouton

- **Erase Miis** — efface toute la section Mii
  (`0x023F8..0x10000`, ~56 Ko). Chaque Mii sauvegardé, chaque
  joueur enregistré, chaque fantôme est supprimé. Les stats et les
  déblocages restent intacts.

- **Unlock All** — met les 200 octets d'unlock flags à `0x2128` à
  `1`, écrit les 3-étoiles sur chaque groupe de pistes, et met au
  maximum les Main Stats (pièces, dérapages, mini-turbos, etc.)
  ainsi que les tournament battles. Le VR (race rating / battle
  rating) n'est pas touché.

- **Reset ELO** — met le race rating et le battle rating tous deux
  à 1000 (la valeur initiale). Utilisez-le quand vous voulez
  commencer une progression en ligne depuis zéro.

## Comment ça marche

`userdata.dat` contient un CRC32 stocké à l'offset `0x38` couvrant
`0x48..EOF`. Chaque bouton recalcule ce CRC après l'écriture —
sans cela, l'émulateur rejette la sauvegarde. L'application ne
touche jamais aucun autre fichier du dossier de sauvegardes.

Faites une sauvegarde avant toute modification :

```bash
cp userdata.dat userdata.dat.bak
```