<p align="center"><img src="icon.png" width="256" alt="Double Vengeance icon"></p>

# Double Vengeance

**Co-op mod for Kingdom Rush Vengeance**

Play **Kingdom Rush Vengeance** with a friend: **2 players, online through Steam or on the same PC**.

**[Download the latest version](../../releases/latest)** · [Português](#português)

> **Nexus Mods: not authorized.** I do not authorize anyone to upload this mod to Nexus Mods. This covers the original files, modified versions and any part of the mod.

## Features

- **Online co-op over Steam:** press "Invite friend" on the map and play the same battle together.
- **Local co-op:** press "Add local player" on the map, and player 2 joins with a controller or a second mouse.
- **One hero each:** every player chooses and controls their own hero and its special. A blue border marks P1's hero and a red one P2's, on the map, in the hero room and in battle.
- **Separate gold:** each player gets half of the level's gold and has their own panel, build menu and aim markers.
- **Pay together:** both players can put gold into the same tower, upgrade or ability. When it is sold, each gets their part back.
- **Difficulty for two:** more enemies, tougher bosses and a bit more gold. You can change it in the settings file.
- **Your progress is safe:** online progress is added to your own save, and stars only change when they are better.
- **The original game when you play alone:** if a friend leaves in the middle of a level, the next waves go back to normal without a restart.

## Requirements

- Windows 10 or 11, 64-bit.
- Your own copy of Kingdom Rush Vengeance on Steam. Made for game version **1.16.4.0**; other versions may not work.
- Nothing else to install.
- Online: both players need **exactly the same version** of the mod.

## How to install

1. Close the game. Make a copy of your save first: `%LOCALAPPDATA%\Kingdom Rush Vengeance`
2. In Steam, right-click the game > **Manage** > **Browse local files**.
3. Extract **everything** in the zip into that folder. `version.dll` and the `CoopMod` folder must be next to `Kingdom Rush Vengeance.exe`.
4. Start the game from Steam.

## How to play

**Online:** open the map and press **Invite friend** (or **F7**), then choose a friend in the Steam window. The host chooses the levels. Each player uses a hero from their own hero room.

**Same PC:** on the map, before the level starts, press **Add local player**. Then player 2 presses **A** on a controller or clicks a second mouse. The same button removes player 2, and **F8** does the same. Each player chooses a hero and spends its points in the hero room, with their own cursor. With only one mouse, **F9** changes which player it controls.

The mod skips the game's launcher. Hold **Shift** while the game starts to see it.

## Settings

Open `CoopMod\coop.ini` with Notepad. You can change each player's share of the gold, the number of enemies, boss health, the strength of the heroes' specials and the cursor speed. Online, the host's difficulty is used for both players.

## Known limits

- 2 players at most.
- If a friend leaves an online battle, they can only come back in the next level.
- If player 2 joins on the same PC in the middle of a level that started alone, they get a hero only in the next level.
- Heroic and Iron challenges have not been tested much.
- Some antivirus programs may warn about `version.dll`, because it is an unsigned file that changes how the game works.

## How to remove

Close the game and delete `version.dll` and the `CoopMod` folder. The mod does not change the game's own files.

## Reporting a problem

Open an [issue](../../issues) and say what happened and whether it was online or on the same PC. Attach `CoopMod\coop.log`, copied right after closing the game (online: from both PCs, if possible).

---

## Português

Jogue **Kingdom Rush Vengeance** com um amigo: **2 jogadores, online pela Steam ou no mesmo PC**.

**[Baixar a versão mais recente](../../releases/latest)**

> **Nexus Mods: não autorizado.** Eu não autorizo ninguém a publicar este mod no Nexus Mods. Isso vale para os arquivos originais, versões modificadas e qualquer parte do mod.

### Recursos

- **Co-op online pela Steam:** aperte o botão de convidar amigo no mapa e joguem a mesma batalha.
- **Co-op local:** aperte "Jogador local" no mapa, e o jogador 2 entra com um controle ou um segundo mouse.
- **Um herói para cada:** cada jogador escolhe e controla o próprio herói e o especial dele. A borda azul marca o herói do P1 e a vermelha o do P2, no mapa, na sala dos heróis e na batalha.
- **Ouro separado:** cada um recebe metade do ouro da fase e tem o próprio painel, menu de construção e marcadores de mira.
- **Pagar juntos:** os dois podem colocar ouro na mesma torre, melhoria ou habilidade. Na venda, cada um recebe a sua parte.
- **Dificuldade para dois:** mais inimigos, chefes mais fortes e um pouco mais de ouro. Dá para mudar no arquivo de configurações.
- **Seu progresso fica seguro:** o progresso online é somado ao seu próprio save, e as estrelas só mudam quando são melhores.
- **O jogo original quando você joga sozinho:** se o amigo sair no meio da fase, as próximas ondas voltam ao normal sem reiniciar.

### Requisitos

- Windows 10 ou 11, 64 bits.
- Sua própria cópia do Kingdom Rush Vengeance na Steam. Feito para a versão **1.16.4.0**; outras versões podem não funcionar.
- Não precisa instalar mais nada.
- Online: os dois jogadores precisam ter **exatamente a mesma versão** do mod.

### Como instalar

1. Feche o jogo. Antes, guarde uma cópia do seu save: `%LOCALAPPDATA%\Kingdom Rush Vengeance`
2. Na Steam, clique com o botão direito no jogo > **Gerenciar** > **Explorar arquivos locais**.
3. Extraia **tudo** o que está no zip para essa pasta. O `version.dll` e a pasta `CoopMod` devem ficar ao lado de `Kingdom Rush Vengeance.exe`.
4. Abra o jogo pela Steam.

### Como jogar

**Online:** abra o mapa e aperte o botão de convidar amigo (ou **F7**) e escolha o amigo na janela da Steam. O anfitrião escolhe as fases. Cada jogador usa um herói da própria sala de heróis.

**No mesmo PC:** no mapa, antes de a fase começar, aperte **Jogador local**. Depois o jogador 2 aperta **A** no controle ou clica com um segundo mouse. O mesmo botão remove o jogador 2, e **F8** faz o mesmo. Cada jogador escolhe um herói e gasta os pontos dele na sala dos heróis, com o próprio cursor. Com um mouse só, **F9** troca o jogador que ele controla.

### Como remover

Feche o jogo e apague `version.dll` e a pasta `CoopMod`. O mod não altera os arquivos do próprio jogo.

---

## Credits and license

- [MinHook](https://github.com/TsudaKageyu/minhook) (BSD 2-Clause).
- Mod by robertojun22, made with the help of AI (Claude, by Anthropic). Icon made with ChatGPT.
- You can use this mod for free and share copies of it with credit, but not sell it or upload it to Nexus Mods. See `LICENSE.txt`.
- This is a free fan-made mod, not made or supported by Ironhide Game Studio. Kingdom Rush Vengeance and its art belong to Ironhide Game Studio.
