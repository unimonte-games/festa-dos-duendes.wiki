# Descrição
É simples, é um minijogo em que cada jogador deve apertar repetidamente um botão específico o máximo que puder, cada apertar move o jogador "pra frente".

O jogo tem um tempo limitado, ao acabar o tempo, ganha quem estiver mais longe do início.

# Implementação
o gerenciador de minijogo vai adicionar para cada personagem um componente controlador específico do minijogo (o tal do Controlador _X_), esse controlador vai, para cada apertar de botão, definir uma posição alvo, e fará um _Lerp_ rápido pelo Movimentador (talvez esse Lerp possa estar no Movimentador mesmo) para que o personagem ande até esse ponto alvo.

O gerenciador também terá um cronômetro, quando o tempo acabar, os controladores não poderão fazer mais nada, o vencedor será computado e anunciado ao jogador.

Após isso o resultado é dado ao Gerenciador Geral e o mesmo troca as cenas, como descrito na página de [minijogos](https://github.com/unimonte-games/festa-dos-duendes/wiki/Minijogos)