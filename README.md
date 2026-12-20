# Global Game Jam

Base para um jogo 2D de rolagem lateral, desenvolvida em Lua com LÖVE. Inclui movimentação, combate e troca de cenas.

[Visão geral](docs/PROJECT.md) · [Próximos passos](docs/ROADMAP.md) · [Histórico](docs/CHANGELOG.md)

## Execução local

Com LÖVE instalado, execute na raiz do projeto.

```sh
love .
```

## Qualidade

```
make fmt
make lint
make check
```

## Controles

- Mover: A/D ou setas
- Pulo: Space
- Dash: Shift
- Ataque: J, K ou X
- Especial: R
- Trocar arma: Q
- Interagir: E
- Voltar ao menu: Esc
- Tela cheia: F11 ou Alt+Enter

## Guia do código

```
assets/        Áudio, sprites e tiles
config/        Constantes e settings
core/          Loop, input, câmera, física, cenas
data/          Definição de bosses e habilidades
entities/      Player, inimigos, bosses
systems/       Movimento, combate, AI, progressão
scenes/        Menu, fase e final
ui/            HUD
support/       Funções matemáticas
main.lua       Entrada do jogo
```

## Como adaptar o jogo

- Trocar sprites do player/inimigo
- Ajustar constantes em config/constants.lua
- Adicionar novas fases em scenes/
