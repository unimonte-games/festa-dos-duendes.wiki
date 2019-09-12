# Descrição
## Jogador 1
## Jogador 2
## Jogador 3
## Jogador 4

## Não jogáveis
### Caracol
Chefe da floresta

### Coruja
Guia da floresta

# Implementação
## Personagens
Um "personagem" é um prefab com o mínimo de componentes para seu funcionamento.
Cada personagem específico é uma variante do prefab de personagem, com dados específicos para seu personagem.

Todo prefab contém um GameObject filho, responsável pela estética, no ponto 0 (relativo ao prefab).

### Componentes de Personagem
Os componentes estéticos como os de malha e seu renderizador estarão no objeto de jogo filho descrito logo acima, já o "processamento" ficará no objeto raiz mesmo.
Os componentes do prefab são:
  - Controles Jogador (lê entrada do SO via class Input).
  - Controlador (lê Controles Jogador, logo será executado depois do 1º).
  - @
  - Movimentador.

Esse _@_ se refere ao _ControladorX_, onde X seria o _contexto_, isso é, tabuleiro, um minijogo específico, etc; ele lerá controlador e escreverá sobre Movimentador.

Mais detalhes de cada um estará na página de [Componentes](https://github.com/unimonte-games/festa-dos-duendes/wiki/Componentes)

## Não jogáveis
Mesmo esquema de "personagem", há um prefab para "NPC" e cada personagem não jogável seria um variante.
