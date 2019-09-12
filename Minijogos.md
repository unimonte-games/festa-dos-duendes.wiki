Cada minijogo é uma cena isolada, os personagens, claro, são dos prefabs dos [personagens](https://github.com/unimonte-games/festa-dos-duendes/wiki/Personagens).

Cada minijogo contém as seguintes características:

Ao abrir o minijogo, a cena do tabuleiro é fechada e a cena do minijogo é aberta, quem faz isso é o [Gerenciador Geral](https://github.com/unimonte-games/festa-dos-duendes/wiki/Gerenciador-Geral) que vive no [DontDestroyOnLoad](https://docs.unity3d.com/ScriptReference/Object.DontDestroyOnLoad.html).

Cada minijogo tem seu próprio gerenciador, que é responsável por gerir os dados gerais do minijogo, como pontuação por exemplo.

Durante a partida, o gerenciador do minijogo não interage com o Gerenciador Geral que também não interage com o minijogo, isso só ocorre quando o minijogo acaba, nisso o gerenciador do minijogo envia pro Gerenciador Geral quem ganhou a partida.

Após isso, a sua própria cena é fechada pelo Gerenciador Geral e a cena do tabuleiro é reaberta.

Logo, em resumo:

- AO INICIAR MINIJOGO
  - Gerenciador Geral fecha cena do tabuleiro e abre cena do minijogo
  - gerenciador do minijogo inicia o minijogo em si
  - FIM

- AO TERMINAR MINIJOGO 
  - gerenciador do minijogo anuncia vencedor ao Gerenciador Geral 
  - Gerenciador Geral fecha cena do minijogo e abre cena do tabuleiro 
  - FIM
