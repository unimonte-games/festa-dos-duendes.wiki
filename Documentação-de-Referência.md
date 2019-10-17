Página com tabela documentando todas as sub-rotinas do jogo!

# Gerenciadores
## Gerenciador Geral
* Arquivo: gerenciadores/GerenciadorGeral.cs
* Tipo: Classe MonoBehaviour
### Variáveis
|Modificadores|Tipo|Nome|Descrição|
|:---:|:---:|:---:|:---:|
|public static|int|qtdJogadores|Quantidade de jogadores em jogo, apesar de possível, **não o modifique**|
|public const|int|PONTOS_POR_VENCEDOR_MJ|Pontos para serem dados ao jogador que ganhar um minijogo.|
|private static|GerenciadorGeral|instancia|instância de um GerenciadorGeral, sempre só tem um em jogo, é útil pra acessar um método não estático|
### Sub-rotinas
|Modificadores|Retorna com|Nome|Parâmetros|Descrição|
|:---:|:---:|:---:|:---:|:---:|
|private|void|Start|void|_Callback_ do Unity, executa-se na inicialização do componente, inicializa a variável instancia e define a si mesmo como não destrutível na troca de cenas.|
|public static|bool|PodeCadastrar|void|Retorna com uma booliana que diz se há espaço para mais um jogador.|
|public static|bool|PodeDecadastrar|void|Retorna com uma booliana que diz se há um jogador que pode ser descadastrado.|
|public static|void|CadastrarJogador|void|Se possível, cadastra um jogador.|
|public static|void|DecadastrarJogador|void|Se possível, descadastra um jogador.|
|public static|void|PontuarCampeaoMJ|JogadorID|Pontua o jogador correspondente ao parâmetro com _PONTOS_POR_VENCEDOR_MJ_ pontos.|
|public static|void|TransitarParaMJ|CenaID|Transitará para a cena correspondente ao parâmetro|