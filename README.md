#include <stdio.h>
#include <stdlib.h>

#define tamanho 5
#define barcos 5

int main() {
    int opcao;

    do {
        // Menu
        printf("\n== MENU ==\n");
        printf("1 - JOGAR\n");
        printf("2 - SAIR\n");
        printf("ESCOLHA: ");
        scanf("%d", &opcao);

        if (opcao == 1) {
            char tabuleiro[tamanho][tamanho];
            int oculto[tamanho][tamanho];
            int i, j;
            int acertos = 0;

            // Inicializar tabuleiro e oculto
            for (i = 0; i < tamanho; i++) {
                for (j = 0; j < tamanho; j++) {
                    tabuleiro[i][j] = '_';
                    oculto[i][j] = 0;
                }
            }

            // Pedir número para sortear os barcos
            int semente;
            printf("Digite um numero para sortear os barcos: ");
            scanf("%d", &semente);
            srand(semente);

            // Posicionar barcos aleatórios
            int sorteio = 0;
            while (sorteio < barcos) {
                int linha = rand() % tamanho;
                int coluna = rand() % tamanho;
                if (oculto[linha][coluna] == 0) {
                    oculto[linha][coluna] = 1;
                    sorteio++;
                }
            }

            // Jogo
            while (acertos < barcos) {
                // Mostrar tabuleiro
                printf("\n");
                for (i = 0; i < tamanho; i++) {
                    for (j = 0; j < tamanho; j++) {
                        printf("%c ", tabuleiro[i][j]);
                    }
                    printf("\n");
                }

                int linha, coluna;
                printf("Digite linha (0 a 4): ");
                scanf("%d", &linha);
                printf("Digite coluna (0 a 4): ");
                scanf("%d", &coluna);

                // Verificações
                if (linha < 0 || linha >= tamanho || coluna < 0 || coluna >= tamanho) {
                    printf("Posicao invalida!\n");
                    continue;
                }
                if (tabuleiro[linha][coluna] != '_') {
                    printf("Voce ja atirou aqui!\n");
                    continue;
                }

                // Jogada
                if (oculto[linha][coluna] == 1) {
                    tabuleiro[linha][coluna] = 'x';
                    acertos++;
                    printf("Acertou!\n");
                } else {
                    tabuleiro[linha][coluna] = 'o';
                    printf("Errou!\n");
                }
            }

            printf("\nParabens! Voce afundou todos os barcos!\n");

            // Contar posições não atingidas
            int naoAtingidas = 0;
            for (i = 0; i < tamanho; i++) {
                for (j = 0; j < tamanho; j++) {
                    if (tabuleiro[i][j] == '_')
                        naoAtingidas++;
                }
            }
            printf("Total de posicoes nao atingidas: %d\n", naoAtingidas);
        }

    } while (opcao != 2);

    printf("Fim do jogo.\n");
    return 0;
}
