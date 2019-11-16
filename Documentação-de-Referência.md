Página com tabela documentando todas as variáveis, tipos e  sub-rotinas dos componentes do jogo.

# Sumário
* [Gerenciadores](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#gerenciadores)
    * [Gerenciador Geral](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#gerenciador-geral)
        * [Variáveis](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#vari%C3%A1veis)
        * [Sub-Rotinas](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#sub-rotinas)
    * [Gerenciador MJ Lib](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#gerenciador-mj-lib)
        * [Variáveis](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#vari%C3%A1veis-1)
* [Componentes Jogador](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#componentes-jogador)
    * [Controlador](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#controlador)
        * [Declarações de Tipos](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#declara%C3%A7%C3%B5es-de-tipos)
        * [Sub-rotinas](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#sub-rotinas-1)
    * [Controles Jogador](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#controles-jogador)
        * [Variáveis](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#vari%C3%A1veis-2)
    * [Identificador Jogador](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#identificador-jogador)
        * [Variáveis](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#vari%C3%A1veis-3)
    * [Movimentador Jogador](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#movimentador)
        * [Variáveis](https://github.com/unimonte-games/festa-dos-duendes/wiki/Documenta%C3%A7%C3%A3o-de-Refer%C3%AAncia#vari%C3%A1veis-4)

# Gerenciadores
## Gerenciador Geral
* Arquivo: gerenciadores/GerenciadorGeral.cs
* Tipo: Classe MonoBehaviour
### Variáveis
|Modificadores|Tipo|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public static|int|qtdJogadores|Quantidade de jogadores em jogo, apesar de possível; **não o modifique externamente**.|
|public const|int|PONTOS_POR_VENCEDOR_MJ|Pontos para serem dados ao jogador que ganhar um minijogo.|
|public static|int[]|pontuacao|inicializado com tamanho 4, armazena pontuação de cada jogador; **não o modifique externamente**.|
### Sub-rotinas
|Modificadores|Retorna com|Nome|Parâmetros|Descrição|
|:---:|:---:|:---:|:---:|:---:|
|public static|bool|PodeCadastrar|void|Retorna com uma booliana que diz se há espaço para mais um jogador.|
|public static|bool|PodeDecadastrar|void|Retorna com uma booliana que diz se há um jogador que pode ser descadastrado.|
|public static|void|CadastrarJogador|void|Se possível, cadastra um jogador.|
|public static|void|DecadastrarJogador|void|Se possível, descadastra um jogador.|
|public static|void|PontuarCampeaoMJ|JogadorID|Pontua o jogador correspondente ao parâmetro com ``PONTOS_POR_VENCEDOR_MJ`` pontos.|
|public static|void|TransitarParaMJ|CenaID|Transitará para a cena correspondente ao parâmetro|

## Gerenciador MJ Lib
* Arquivo: gerenciadores/GerenciadorMJLib.cs
* Tipo: Classe MonoBehaviour
### Variáveis
|Modificadores|Tipo|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public|Text|txtTela|Texto para fazer contagem regressiva e indicar jogador vencedor|
|public|JogadorID|jogadorCampeao|JogadorID do jogador vencedor|
|public|GameObject[]|duendesPrefab|Corresponde aos prefabs dos 4 personagens jogáveis que serão instanciados em jogo; deve ser preenchido na edição da cena do minijogo.|
|public|float|duracaoPartida|quando a diferença entre o tempo de jogo e o tempo do início da partida do minijogo ultrapassar esse número, a partida do minijogo se finalizará definindo partidaEncerrada como verdadeiro e a chamada de ``evtAoTerminar``.|
|public|Transform[]|tr_jogadores|Componentes de transformação dos jogadores instanciados, é gerenciado automaticamente e **não deve ser modificado externamente**.|
|public|float|tempoPartida|É a diferença entre o tempo de jogo e o tempo do início da partida do minijogo; **não deve ser modificada externamente**.|
public|bool|partidaIniciada|Indica se a partida do minijogo foi iniciada; **não deve ser modificada externamente**.|
|public|bool|partidaEncerrada|Indica se a partida do minijogo foi iniciada; **não deve ser modificada externamente**.|
|public|UnityEvent|evtAoIniciar|Evento que é chamado ao se iniciar a partida.|
|public|UnityEvent|evtAoTerminar|Evento que é chamado ao se encerrar a partida|

# Componentes Jogador
## Controlador
* Arquivo: Componentes/Jogador/Controlador.cs
* Tipo: Classe MonoBehaviour
### Declarações de tipos
|Modificadores|Tipo|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public|struct|EntradaJogador|Contém os valores que representam os comandos do jogador, no caso, eixos horizontal e vertical para movimentação e botão de ação.|
|public|float|EntradaJogador.eixoH|Valor do eixo horizontal.|
|public|float|EntradaJogador.eixoV|Valor do eixo vertical.|
|public|bool|EntradaJogador.acao1|Valor booliano indicando se o botão de ação foi pressionado (através do ``GetButtonDown``).|

### Sub-rotinas
|Modificadores|Retorna com|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public|EntradaJogador|ObterEntradaJogador|Retorna com a informação dos comandos do jogador.|


## Controles Jogador
* Arquivo: Componentes/Jogador/ControlesJogador.cs
* Tipo: Classe MonoBehaviour
### Variáveis
|Modificadores|Tipo|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public|string|eixoH|Qual o nome do eixo horizontal para ler da lista Axis do sistema de entrada do Unity.|
|public|string|eixoV|Qual o nome do eixo vertical para ler da lista Axis do sistema de entrada do Unity.|
|public|string|acao1|Qual o nome do eixo do botão de ação para ler (da lista Axis do sistema de entrada do Unity).|


## Identificador Jogador
* Arquivo: Componentes/Jogador/IdentificadorJogador.cs
* Tipo: Classe MonoBehaviour
### Variáveis
|Modificadores|Tipo|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public|JogadorID|jogadorId|A qual jogador esse personagem pertence.|

## Movimentador
* Arquivo: Componentes/Jogador/Movimentador.cs
* Tipo: Classe MonoBehaviour
### Variáveis
|Modificadores|Tipo|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public|float|velocidade|Velocidade de movimento; se é por sefundo ou por quadro de jogo depende do ``usarDeltaTime``.|
|public|Vector3|direcao|Direção do movimento; deve se tomar o cuidado para deixar a magnitude = 1.|
|public|bool|usarDeltaTime|Define se a velocidade de movimento é por quadro ou por segundo, por padrão é verdadeiro (por segundo)|
|public|bool|relativoAoGlobal|Se a movimentação deve usar os eixos locais ou globais|