# Christmas Clicker

> Jogo *clicker* natalino feito na **Godot Engine** como parte do especial de Natal de 2025 do canal **Guará Programador**, com loja de upgrades, geradores automáticos de presentes, transições de interface animadas e menu completo de opções.

**Versão do Godot:** Godot 4.8 (`GL Compatibility`)

![Menu principal do Christmas Clicker](docs/media/menu.png)

## Sobre o jogo

Este jogo nasceu no especial de Natal de 2025 do canal — você pode assistir ao vídeo da live [aqui](https://www.youtube.com/watch?v=oAudic_HPek). Na transmissão foi criado o MVP com as mecânicas principais, e esta versão expande e refina a experiência com novos upgrades, efeitos sonoros, animações e menu de configurações.

Clique na pilha de presentes para acumular pontos, abra a loja natalina e desbloqueie itens e geradores automáticos (flocos de neve, biscoitos, bengalas doces, elfos, renas, fábrica e Papai Noel) para multiplicar sua produção de presentes!

Tanto a versão MVP quanto a versão mais recente também estão disponíveis na aba de [Releases](https://github.com/GuaraProductions/christmas-clicker/releases).

### Capturas de tela

| Gameplay principal | Loja de presentes e upgrades |
| --- | --- |
| ![Gameplay](docs/media/gameplay.png) | ![Loja de presentes](docs/media/loja.png) |

## Controles

| Ação | Mouse / Toque |
| --- | --- |
| Coletar presentes | Clique na pilha central de presentes |
| Abrir loja de upgrades | Clique no ícone de presente no canto inferior esquerdo |
| Abrir opções | Clique na engrenagem no canto superior esquerdo |

## Estrutura do projeto

- [`project.godot`](project.godot) — configuração do projeto (Godot 4.8, tema customizado e plugin `SimpleGUITransitions`)
- [`Cena/CenaPrincipal.tscn`](Cena/CenaPrincipal.tscn) ([`Script/cena_principal.gd`](Script/cena_principal.gd)) — cena principal que coordena menu inicial, tela de gameplay, loja, opções e créditos
- [`Cena/LojaDePresentes/TelaLojinha.tscn`](Cena/LojaDePresentes/TelaLojinha.tscn) ([`Script/LojaDePresentes/LojaDePresentes.gd`](Script/LojaDePresentes/LojaDePresentes.gd)) — interface da loja de presentes e desbloqueio de upgrades
- [`Cena/LojaDePresentes/Presente/`](Cena/LojaDePresentes/Presente/) ([`PresenteCena.gd`](Script/LojaDePresentes/Presente/PresenteCena.gd), [`PresenteResource.gd`](Script/LojaDePresentes/Presente/PresenteResource.gd)) — cenas e recursos dos itens compráveis e geradores automáticos
- [`Cena/options_menu/`](Cena/options_menu/) — menu de opções (áudio, vídeo e controles) baseado em `maaacks_options_menus`
- [`Cena/SFXPlayer/SFXPlayer.tscn`](Cena/SFXPlayer/SFXPlayer.tscn) ([`SFXPlayer.gd`](Script/SFXPlayer/SFXPlayer.gd)) — reprodutor de efeitos sonoros (*dink* e sino)
- [`Theme/`](Theme/) e [`assets/`](assets/) — tema visual natalino, sprites, fontes e áudios
- [`addons/`](addons/) — plugins [`simple-gui-transitions`](addons/simple-gui-transitions/) e [`maaacks_options_menus`](addons/maaacks_options_menus/)

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/christmas-clicker.git
   ```
2. Abra a **Godot 4.8**, clique em **Importar** e selecione [`project.godot`](project.godot).
3. Pressione `F5` para executar [`Cena/CenaPrincipal.tscn`](Cena/CenaPrincipal.tscn).

## Créditos

### Desenvolvimento
- **Guará Programador** — programação e design do jogo

### Plugins
- **Maaack's Options Menus**
- **SimpleGUITransitions**

### Áudio
- **Música:** *Holly Dazed* — RKVC
- **Efeitos sonoros:**
  - *Tiny Dink* — Idsqui
  - *Small Bell* — steffcaffrey

### Visual
- Todas as ilustrações foram geradas com Inteligência Artificial.

## Licença

Este projeto está licenciado sob a licença MIT. Veja [`LICENSE`](LICENSE) para mais detalhes.
