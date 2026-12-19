# Playlist com lista circular duplamente encadeada

Trabalho prático da disciplina de **Estruturas de Dados**.

**Grupo:** Emily Tamires, Guilherme George, Jennifer Caroline & Rayssa Myrelle.

## Sobre o projeto

Sistema de **playlist de músicas** que roda no terminal. O usuário monta uma lista de músicas (título, artista e duração) e controla a reprodução: adicionar, remover, buscar, listar e navegar entre as músicas.

A estrutura central é uma **lista circular duplamente encadeada**, implementada do zero pelo grupo (classes `No` e `Playlist`), sem usar estruturas prontas da biblioteca padrão do Python.

### Por que essa estrutura?

- Navegar para a próxima ou para a anterior é só seguir um ponteiro, em tempo constante.
- Por ser circular, depois da última música a reprodução volta à primeira, sem tratamento especial.
- O fim da lista é acessado direto por `inicio.anterior`, então adicionar ao fim não exige percorrer a lista.
- Remover um nó só exige religar dois ponteiros, sem deslocar elementos.

## Operações implementadas

| Função | Descrição | Complexidade (pior caso) |
|---|---|---|
| `adicionar` | Adiciona uma música ao fim da playlist | O(1) |
| `buscar` | Procura uma música pelo título | O(n) |
| `remover` | Remove uma música pelo título | O(n) |
| `listar` | Mostra todas as músicas, marcando a atual | O(n) |
| `proxima` | Avança para a próxima música | O(1) |
| `anterior` | Volta para a música anterior | O(1) |
| `duracao_total` | Soma a duração de todas as músicas | O(n) |

A análise completa (melhor, médio e pior caso, com justificativas) está no relatório em PDF.

## Casos de borda tratados

- Playlist vazia
- Música inexistente na busca e na remoção
- Remoção do único elemento
- Remoção da primeira música e da música que está tocando

## Como executar

**No Google Colab:** copie o conteúdo de `playlist.py` para uma célula e execute. As opções do menu são digitadas na caixa de texto que aparece abaixo da célula.

**No computador:**

```bash
python playlist.py
```

## Arquivos do repositório

- `playlist.py`: código-fonte (estrutura e menu de terminal)
- `relatorio_complexidade_playlist.pdf`: relatório com a análise de complexidade
