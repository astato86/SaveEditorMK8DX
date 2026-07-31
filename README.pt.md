# mk8d-edit

[English](README.md) · [Español](README.es.md) · [Français](README.fr.md) · **[Português](README.pt.md)**

Editor de partidas guardadas de Mario Kart 8 Deluxe. Modifica o
`userdata.dat` (moedas, VR, derrapagens, Miis, desbloqueios) e
recalcula o CRC32 para que o emulador continue aceitando o save.

## Download

### Windows

Baixe `mk8d-gui.exe` (ou a pasta completa) em
[Releases](../../releases). Duplo-clique em `mk8d-gui.exe` para
rodar. A primeira inicialização pode demorar alguns segundos enquanto
o binário se descompacta.

### macOS

Baixe `mk8d-gui.app` em [Releases](../../releases). Arraste para
`/Applications` e dê duplo-clique. Se o Gatekeeper bloquear na
primeira vez: clique direito no app → **Abrir** → **Abrir**
novamente.

## Como usar

1. Arraste o `userdata.dat` para a janela (ou clique na caixa
   cinza para escolher via diálogo). A janela mostra o estado atual
   do seu save (tamanho, CRC, nome do perfil, seção Mii, unlock
   flags).

2. Clique num dos três botões para aplicar uma mudança. Um diálogo
   de confirmação mostra exatamente o que vai acontecer antes de
   escrever qualquer coisa.

3. Antes da primeira mudança num arquivo carregado, o original é
   copiado para `<arquivo>.bak`. O diálogo pergunta antes de
   sobrescrever um backup existente.

> **Nota**: o app modifica o arquivo no mesmo lugar — sobrescreve o
> mesmo `userdata.dat` que você abriu, na mesma pasta. Nunca copia
> nem move o arquivo. O `.bak` é a única forma de reverter.

### O que cada botão faz

- **Erase Miis** — apaga toda a seção Mii
  (`0x023F8..0x10000`, ~56 KB). Cada Mii salvo, cada jogador
  registrado, cada fantasma é removido. Stats e desbloqueios ficam
  intactos.

- **Unlock All** — coloca todos os 200 bytes de unlock flags em
  `0x2128` como `1`, escreve 3-estrelas em cada grupo de pistas,
  e maximiza os Main Stats (moedas, derrapagens, mini-turbos, etc.)
  mais tournament battles. VR (race rating / battle rating) não é
  tocado.

- **Reset ELO** — coloca race rating e battle rating ambos em 1000
  (o valor inicial). Use quando quiser começar um climb online
  zerado.

## Como funciona

O `userdata.dat` tem um CRC32 guardado no offset `0x38` que cobre
`0x48..EOF`. Cada botão recalcula esse CRC depois de escrever —
sem isso, o emulador rejeita o save. O app nunca toca em nenhum
outro arquivo na pasta de saves.

Faça backup antes de mexer em qualquer coisa:

```bash
cp userdata.dat userdata.dat.bak
```