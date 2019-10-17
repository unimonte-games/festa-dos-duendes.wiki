# Jogador

1. **Identificador Jogador:** Dados de identificação do jogador, como seu JogadorID, podendo ser J1, J2, J3 ou J4. Não há processamento aqui.

2. **Controles Jogador:** Só contém dados públicos, que no caso serão strings e se refere aos [eixos do Unity](https://docs.unity3d.com/Manual/ConventionalGameInput.html), é por ele que se configura quais eixos serão lidos pelas funções da classe Input no Controlador. Cada variante de personagem contém dados diferentes. Não há processamento aqui.

_(a partir daqui a ordem reflete a ordem de execução)_

3. **Controlador:** Lê os dados do Controles Jogador e pelas funções da classe Input obtém as informações de entrada do SO, os resultados são acessíveis externamente.

4. **Controlador _X_:** _X_ pode se tratar de _tabuleiro_ ou _minijogo_, trata-se de um componente que lê pelo Controlador os comandos do jogador e escreve o resultado pelo Movimentador, mas isso pode variar.

5. **Movimentador:** Lê seus próprios dados (que foram previamente escritos pelo Controlador _X_), e escreve sobre o componente de Transformação.

# Gerenciadores

1. **Gerenciador Geral**: Gerencia os aspectos gerais do jogo, como quantidade de jogadores e suas pontuações. Contém funções de de (des)cadastramento de jogadores e gerenciamento de cenas. Por ser um componente importante, há uma página de documentação dedicada ao [Gerenciador Geral](https://github.com/unimonte-games/festa-dos-duendes/wiki/Gerenciador-Geral).

2. **Gerenciador MJ Lib**: Componente com funcionalidades gerais de minijogo, sendo eles referências aos prefabs dos duendes, sua instanciação no início de partida, término da partida após a duração máxima passar, e execução de _callbacks_ por eventos ao início e término da partida.

3. **Gerenciador X**: Sendo _X_ o nome do minijogo, se trata do gerenciador do minijogo em execução, com seu algoritmo para a execução do minijogo, além das regras de quem é o vendedor, ele utiliza o Gerenciador MJ Lib.

# Tabuleiro

1. **Gerador Tabuleiro**: Componente que instancia as casas e faz um link entre elas utilizando uma lista duplamente encadeada circular com bifurcações. É possível "Resetar o Tabuleiro" através do menu de contexto e "Gerar o Tabuleiro" pelo botão do componente (esta função automaticamente reseta o tabuleiro).

2. **Casa Base**: Contém uma lista de casas anteriores e uma de casas seguintes, assim como métodos para adicionar casas às listas. Também há a variável Tipo Casa para identificar a cor (Ex: 1-Vermelho, 2-Roxo, 3-Amarelo...).

3. **Conector**: Deriva da Casa Base, ou seja, contém as mesmas variáveis e funções. O Tipo Casa do conector é sempre 0. Utiliza a classe Rota para definir os caminhos no tabuleiro, indicando o próximo conector e a quantidade de casas até ele.

# Objetos

1. **Balde das Maçãs - Maçã**: Objeto com o intuito de inicializar-se em uma posição horizontalmente aleatória dentro do campo e cair, ao atingir um jogador, acrescenta-lhe um ponto e se destrói.

2. **Cogumelo Quente - Cogumelo**: Sempre está se tentando se aproximar de forma suave (através de Vector3.Slerp) à um Transform alvo, que neste caso é o jogador com o cogumelo quente em mãos. Contém uma função pública para se definir o alvo.

3. **Pesca Escorrega - Pescado**: Sempre observa se está em contato "físico" com um jogador e se o mesmo está com o botão de ação pressionada, se for o caso, acrescenta-lhe um ponto, informa ao Gerenciador Pesca Escorrega que de um "pescado" a menos ao mar e se destrói.