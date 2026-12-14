# 🟩 Tetris 2050 — Nova Versão do Tetris

Versão do clássico jogo **Tetris** desenvolvida em Python, para rodar no terminal, como solução do **Problema 2** do componente curricular **MI Algoritmos 1** (UEFS, semestre 2024.2).

O desafio simulava o processo seletivo de estágio da Blizzard Entertainment: criar uma versão do Tetris com **peças em posições e rotações aleatórias** e uma **peça bomba**, usando modularização e **sem bibliotecas de jogos** (pygame, Panda3D, Godot etc.).

- **Autor:** Tairone de Jesus Lima
- **Instituição:** Universidade Estadual de Feira de Santana (UEFS)
- **Concluído em:** 28/10/2024
- **Linguagem:** Python 3.12.7 ou superior
- **Bibliotecas:** `curses`, `random`, `time` (e `windows-curses` no Windows)

---

## 📋 Sumário

1. [Funcionalidades](#-funcionalidades)
2. [Regras do jogo](#-regras-do-jogo)
3. [Requisitos](#-requisitos)
4. [Como executar](#-como-executar)
5. [Controles](#-controles)
6. [Pontuação](#-pontuação)
7. [Estrutura do código](#-estrutura-do-código)
8. [Testes e depuração](#-testes-e-depuração)
9. [Limitações conhecidas](#-limitações-conhecidas)
10. [Solução de problemas](#-solução-de-problemas)
11. [Melhorias futuras](#-melhorias-futuras)
12. [Referências](#-referências)

---

## ✨ Funcionalidades

- Tabuleiro de **10 colunas × 20 linhas**.
- As **7 peças clássicas** (tetrominós): `I`, `O`, `T`, `S`, `Z`, `J` e `L`.
- **Peça bomba** (🟦), que explode ao tocar o fundo do tabuleiro ou outra peça fixa, limpando uma área de 3×3 ao redor.
- Peças que surgem no topo em **coluna e rotação aleatórias**.
- Movimentação para a esquerda, direita e para baixo, além de **rotação** de 90°.
- **Remoção de linhas completas**, com as linhas acima descendo uma posição.
- **Pontuação** crescente conforme o número de linhas removidas ao mesmo tempo.
- **Game over** quando as peças fixas alcançam o topo do tabuleiro.
- Menu inicial com instruções.
- Entrada por teclado **sem precisar apertar Enter**.

---

## 🎮 Regras do jogo

1. **Tabuleiro:** 10 colunas (largura) por 20 linhas (altura). Cada posição pode estar vazia ou ocupada por parte de uma peça.
2. **Peças:** existem 7 tipos de tetrominós. Cada um pode aparecer em diferentes rotações, mas o formato básico permanece o mesmo.
3. **Movimentação:** as peças caem do topo em uma posição aleatória. O jogador pode movê-las para a esquerda, direita, para baixo ou rotacioná-las. Elas continuam caindo até encontrarem outra peça ou o fundo.
4. **Remoção de linhas:** uma linha totalmente preenchida é removida e todas as linhas acima descem uma posição.
5. **Fim de jogo:** o jogo termina quando o topo do tabuleiro é alcançado por peças fixas.
6. **Pontuação:** o jogador ganha pontos a cada linha removida, e a remoção de várias linhas simultaneamente rende pontuações maiores.

### 💣 Peça bomba

A peça bomba (🟦) é a novidade desta versão. Quando chega ao fundo do tabuleiro ou encosta em uma peça já fixada, ela detona e **apaga os blocos na área ao redor** (3×3), independentemente de haver peças ali.

---

## 🧰 Requisitos

| Item | Detalhe |
|---|---|
| Sistema operacional | Windows ou Linux |
| Python | 3.12.7 ou superior |
| Windows | `pip install windows-curses` |
| Linux | `curses` já vem incluído no Python |
| Terminal | Janela **ampla**, com suporte a emojis (recomendado: Windows Terminal) |

---

## 🚀 Como executar

1. Instale o Python 3.12.7 ou superior.
2. No **Windows**, instale o `curses`:

   ```bash
   pip install windows-curses
   ```

3. **Aumente a janela do terminal** (o tabuleiro e o menu precisam de espaço).
4. Execute o jogo:

   ```bash
   python PBL2.py
   ```

   Em alguns ambientes (como o MSYS2), o comando é `python3 PBL2.py`.

5. No menu, pressione **1** para jogar ou **2** para sair.

> 💡 Se aparecer algum erro no Windows, teste o código no Linux, como indicado no cabeçalho do arquivo.

---

## ⌨️ Controles

| Tecla | Ação |
|:---:|---|
| `1` | Iniciar o jogo (no menu) |
| `2` | Sair do jogo (no menu) |
| `A` | Move a peça para a **esquerda** |
| `D` | Move a peça para a **direita** |
| `S` | Move a peça para **baixo** |
| `Espaço` | **Rotaciona** a peça |
| `Esc` | Sai do jogo durante a partida |

---

## 🏆 Pontuação

A pontuação de cada jogada é calculada por `linhas × (linhas × 100)`, ou seja, quanto mais linhas são removidas de uma vez, maior é o ganho:

| Linhas removidas de uma vez | Pontos |
|:---:|:---:|
| 1 | 100 |
| 2 | 400 |
| 3 | 900 |
| 4 | 1600 |

---

## 🧩 Estrutura do código

O programa é modularizado em funções, cada uma com uma responsabilidade:

| Função | O que faz |
|---|---|
| `criar_tabuleiro()` | Cria a matriz 20×10 que representa o tabuleiro, com todas as células vazias (⬛). |
| `exibir_tabuleiro(win, tabuleiro)` | Percorre as linhas da matriz, junta as células com `join` e desenha o resultado na tela com `curses`. |
| `escolha()` | Sorteia uma peça da lista `pecas` usando `random`. |
| `verificar_colisao(tabuleiro, peca, posicao)` | Verifica se a peça cabe dentro dos limites do tabuleiro e se as posições desejadas estão livres. |
| `colocar_peca(tabuleiro, peca, posicao)` | Desenha a peça no tabuleiro, copiando apenas os blocos preenchidos. |
| `remover_peca(tabuleiro, peca, posicao)` | Apaga a peça da posição anterior, transformando as células em vazias. |
| `rotacionar_pecas(tabuleiro, peca, posicao)` | Gira a peça em 90° com `zip`, só aplicando a rotação se não houver colisão. |
| `rotacionar_n_vezes(peca, n)` | Aplica a rotação `n` vezes, usada para gerar rotações aleatórias no topo. |
| `limpar_linha(tabuleiro)` | Detecta linhas completas, remove, insere linhas vazias no topo e retorna a pontuação. |
| `detonar_bomba(tabuleiro, posicao)` | Limpa a área de explosão da peça bomba. |
| `game_over(tabuleiro)` | Verifica se há blocos na primeira linha do tabuleiro. |
| `jogo(win)` | Função principal: exibe o menu, lê o teclado, move e rotaciona peças, faz a peça cair, trata bomba, pontuação e fim de jogo. |

### Peças

Cada peça é uma matriz de células, onde `🟩` é um bloco preenchido e `⬛` é um espaço vazio. A peça bomba é representada por `🟦`.

```
I: 🟩🟩🟩🟩

O: 🟩🟩      T: 🟩🟩🟩
   🟩🟩         ⬛🟩⬛

S: ⬛🟩🟩      Z: 🟩🟩⬛
   🟩🟩⬛         ⬛🟩🟩

J: 🟩⬛⬛      L: ⬛⬛🟩
   🟩🟩🟩         🟩🟩🟩
```

---

## 🔍 Testes e depuração

Durante o desenvolvimento foram usados:

- **`print` em várias etapas do código**, para conferir se o tabuleiro era criado corretamente e se as peças eram colocadas dentro dos limites;
- **`assert`**, para garantir que o comportamento esperado estava acontecendo.

---

## ⚠️ Limitações conhecidas

- A **pontuação "pisca"** na tela, porque o `win.clear()` é chamado a cada atualização do tabuleiro.
- Existe um **pequeno atraso (delay)** ao pressionar as teclas de movimento (esquerda, direita e para baixo).

---

## 🛠️ Solução de problemas

**Os quadrados (emojis) não aparecem**
- Adicione `import locale` e `locale.setlocale(locale.LC_ALL, '')` antes de usar o `curses`.
- Use o **Windows Terminal** (ou o terminal do MSYS2 UCRT64) em vez do terminal integrado do VS Code.
- Como alternativa, troque os emojis por texto: `⬛` → `". "`, `🟩` → `"[]"`, `🟦` → `"<>"`.

**Erro ao desenhar na tela (`addstr`)**
A janela do terminal está pequena demais. Aumente-a e execute novamente.

---

## 🔮 Melhorias futuras

- Eliminar o efeito de "piscar" da pontuação (por exemplo, usando `win.erase()` em vez de `win.clear()` ou atualizando apenas a região da pontuação).
- Reduzir o delay na leitura das teclas de movimento.

---

## 📚 Referências

- Python Software Foundation. [How to use curses](https://docs.python.org/pt-br/3/howto/curses.html). Documentação do Python. Acesso em: 25 out. 2024.
- Hashtag Programação. [Estrutura de Repetição For no Python](https://youtu.be/m4XgtArpc-8?si=zhR5KMU5H7gpnaKT). YouTube. Acesso em: 23 out. 2024.
- Hashtag Programação. [For no Python - Criando Loop com For no Python](https://youtu.be/d3q--ybmb9o?si=_kNvpTic5wOz6pOt). YouTube. Acesso em: 23 out. 2024.

---

## 📝 Declaração de autoria

Este código foi elaborado de forma individual, sem trechos de outros colegas ou autores. Qualquer trecho de outra autoria está destacado com citação do autor e da fonte.
