# Descrição
## Jogadores
Existem 4 jogadores, que são duendes, eles são feitos de vários recortes sprite, sendo assim animado pela técnica de _cut out_. Também há um contorno em seu sprite.
A única diferença entre os jogadores são seus controles, como detalhado em [Controles](), e a cor de suas roupas, que são respectivamente, vermelho, azul, verde e amarelo.

# Implementação
## Personagens
Um "personagem" é um prefab com o mínimo de componentes para seu funcionamento.
Cada personagem específico é uma variante do prefab de personagem, com dados específicos para seu personagem.

Todo prefab contém um GameObject filho, responsável pela estética, no ponto 0 (relativo ao prefab).

### Componentes de Personagem
Os componentes estéticos como os de malha e seu renderizador estarão no objeto de jogo filho descrito logo acima, já o "processamento" ficará no objeto raiz mesmo.
Os componentes do prefab são:
  - Controles Jogador (lê entrada do SO via classe Input).
  - Controlador (lê Controles Jogador).
  - _Controlador X* (lê Controlador e escreve sobre Movimentador)_ 
  - Movimentador (escreverá sobre Transformação).
  - Identificador Jogador

Esses componentes devem ser executados um após o outro.

*Esse _ControladorX_ se refere ao componente inserido pelo gerenciador local da cena; onde setá _X_ seria o _contexto_, isso é, tabuleiro ou um minijogo específico.

Mais detalhes de cada um estará na página de [Componentes](https://github.com/unimonte-games/festa-dos-duendes/wiki/Componentes)

## Não jogáveis
Mesmo esquema de "personagem", há um prefab para "NPC" e cada personagem não jogável seria um variante.
