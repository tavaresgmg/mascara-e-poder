# Máscara e Poder

O jogo se passa no Arraial do Cabresto, em uma versão distópica de Goiás. A história começa no [prólogo](../scenes/menu.lua). O jogador usa uma máscara e enfrenta os capangas de Coronellis até chegar a João Facão.

## Progressão

A [sequência de fases](../data/levels/index.lua) liga cinco mapas. Cada trecho verifica os inimigos e chefes que precisam ser derrotados antes de liberar a passagem. A vida, as habilidades, as cargas de especial e o histórico das máscaras passam de uma fase para a seguinte.

No modo ofensivo, derrotar inimigos comuns absorve máscaras. Três absorções carregam o especial. O modo defensivo liberta as máscaras e exige cinco libertações. A [regra do desfecho](../systems/progression.lua) compara os dois contadores após a derrota de João Facão.

**Limitação conhecida.** O ponto de interação para retirar a máscara foi definido na [base dos mapas](../data/levels/base.lua). Ele cairia no início da [segunda fase](../data/levels/level02.lua), que o desativa. Na [quinta fase](../data/levels/level05.lua), ele fica além do limite da arena. Por isso, a campanha normal não oferece a escolha a tempo de acumular libertações. O código contém dois desfechos, mas só o caminho ofensivo foi confirmado em uma partida contínua.

## Onde encontrar cada sistema

| Área | Arquivos |
| --- | --- |
| Entrada do jogo e controles | [main.lua](../main.lua) e [core/app.lua](../core/app.lua) |
| Fases, arenas e transições | [data/levels](../data/levels/) e [scenes/level.lua](../scenes/level.lua) |
| Pulo duplo, tolerância ao salto e avanço rápido | [systems/movement.lua](../systems/movement.lua) |
| Ataques e habilidades | [systems/combat.lua](../systems/combat.lua) e [data/abilities.lua](../data/abilities.lua) |
| Chefes e padrões de ataque | [data/bosses.lua](../data/bosses.lua) e [entities/boss.lua](../entities/boss.lua) |
| Vida, armas e especial na tela | [ui/hud.lua](../ui/hud.lua) |
| Fim de jogo e nova tentativa | [scenes/final.lua](../scenes/final.lua) e [scenes/gameover.lua](../scenes/gameover.lua) |

## Teste da campanha

Uma partida automatizada no LÖVE 11.5 simulou o teclado desde o menu, com as regras de combate originais. Passou pelas cinco fases sem reiniciar, acumulou 30 máscaras absorvidas e terminou com 10 pontos de vida. Os mapas usam aleatoriedade, então a disposição das plataformas pode variar.

[Voltar ao README](../README.md)
