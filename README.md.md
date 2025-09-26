README.md

\# Super Trunfo - Versão em C



Pequeno projeto em C implementando uma versão do jogo Super Trunfo (Top Trumps) para linha de comando — pronto para ser entregue como trabalho acadêmico.



\## Funcionalidades

\- Baralho com cartas (nome + 4 atributos numéricos)

\- Embaralhar e distribuir cartas igualmente entre jogador e CPU

\- Jogador escolhe um atributo; CPU escolhe aleatoriamente quando for a vez dela

\- Comparação de atributos: vencedor leva as cartas para o fim do seu deck

\- Jogo termina quando um jogador fica sem cartas ou quando atinge um número máximo de rodadas

\- Mensagens claras no terminal e instruções para compilar



\## Como compilar



```bash

\\# usando gcc

gcc -std=c11 -O2 -o super\\\_trunfo src/main.c



\\# executar

./super\\\_trunfo


