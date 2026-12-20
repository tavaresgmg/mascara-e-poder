# Máscara e Poder

**Global Game Jam 2026 · Goiás · Lua e LÖVE**

No Arraial do Cabresto, Coronellis mantém o povo sob controle com máscaras. Você pode absorver as máscaras dos capangas para recuperar vida e carregar um ataque especial. Mas, se o poder vem das máscaras, o que acontece com quem usa todas elas?

![O protagonista salta diante de João Facão na quinta fase de Máscara e Poder](docs/images/joao-facao.png)

Jogo de ação e plataforma em 2D. Atravesse cinco fases, aprenda a escapar das investidas dos capangas e enfrente João Facão. As plataformas mudam de posição entre partidas.

[Como jogar](#como-jogar) · [Controles](#controles) · [Por dentro do jogo](docs/PROJECT.md) · [Menu inicial](docs/images/menu.png)

## Como jogar

Instale o [LÖVE](https://love2d.org/). A versão testada foi a **11.5**. Com o comando `love` disponível no terminal, rode os comandos abaixo.

```sh
git clone https://github.com/tavaresgmg/mascara-e-poder.git
cd mascara-e-poder
love .
```

No macOS, também dá para arrastar a pasta que contém `main.lua` sobre o aplicativo LÖVE.

Selecione **Iniciar** e use **Enter** para avançar pelo prólogo. Na primeira fase, derrote os seis inimigos para liberar a saída à direita. Quando o indicador de especial acender, chegue perto do alvo e pressione **R**.

## Pelo Arraial

| Fase 1 · Primeiros confrontos | Fase 2 · Capanga do Ferro |
| --- | --- |
| ![Protagonista diante dos primeiros inimigos mascarados](docs/images/arraial.png) | ![Encontro com o Capanga do Ferro](docs/images/capanga-do-ferro.png) |
| **Fase 3 · Capanga da Noite** | **Fase 4 · Salto entre plataformas** |
| ![Capanga da Noite na arena da terceira fase](docs/images/capanga-da-noite.png) | ![Protagonista no ar sobre as plataformas da quarta fase](docs/images/plataformas.png) |

## Controles

| Ação | Teclas |
| --- | --- |
| Mover | A e D ou ← e → |
| Pular | Espaço, W ou ↑. Pressione de novo para o segundo salto |
| Avançar rapidamente | Shift |
| Atacar | J, K ou X |
| Usar o especial | R |
| Trocar de arma | Q |
| Interagir | E |
| Pausar ou voltar | Esc |
| Alternar tela cheia | F11 ou Alt + Enter |

## Estado da versão

A campanha é jogável do prólogo ao confronto final. As capturas vêm do jogo em execução. O caminho ofensivo foi testado do início ao fim. Há uma limitação na escolha do caminho defensivo, descrita nas [notas de progressão](docs/PROJECT.md#progressão).

## Desenvolvimento

O [guia do projeto](docs/PROJECT.md) explica como as fases, o combate e as escolhas se conectam. Consulte também o [histórico](docs/CHANGELOG.md) e os [planos da época da jam](docs/ROADMAP.md).

Com StyLua, Luacheck e Make instalados, use `make check` para verificar o código e `make fmt` para formatá-lo.
