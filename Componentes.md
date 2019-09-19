# Jogador
1. **Controles Jogador:** Só contém dados públicos, que no caso serão strings e se refere aos [eixos do Unity](https://docs.unity3d.com/Manual/ConventionalGameInput.html), é por ele que se configura quais eixos serão lidos pelas funções da classe Input no Controlador. Cada variante de personagem contém dados diferentes.

2. **Controlador:** Lê os dados do Controles Jogador e pelas funções da classe Input obtém as informações de entrada do SO, os resultados são acessíveis externamente.

3. **Controlador _X_:** _X_ pode se tratar de _tabuleiro_ ou _minijogo_, trata-se de um componente que lê pelo Controlador os comandos do jogador e escreve o resultado pelo Movimentador, mas isso pode variar.

4. **Movimentador:** Lê seus próprios dados (que foram previamente escritos pelo Controlador _X_), e escreve sobre o componente de Transformação. É o componente mais complexo entre todos, pois pode ter diversas funções externas para o Controlador _X_ usar, como IrPara, Passo, etc.

5. **Identificador Jogador:** Dados de identificação do jogador, como seu JogadorID, podendo ser J1, J2, J3 ou J4.