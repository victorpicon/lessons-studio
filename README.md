# Estruturas de dados e algoritmos em Python

Uma série de 23 aulas, uma aula avulsa e 43 exercícios práticos sobre estruturas de dados e algoritmos em Python. São páginas HTML estáticas: não precisa de build nem de servidor.

## Como usar

Abra `index.html` no navegador. Dali você chega a todas as aulas e aos exercícios.

Siga as aulas pela numeração. Cada aula mostra os pré-requisitos dela, e cada pré-requisito é um link para a aula correspondente.

## Estrutura

```
.
├── index.html              # Índice da série, com as aulas separadas por módulo
├── exercicios.html         # 43 exercícios práticos
├── assets/
│   └── neo-pastel.css      # Tema visual que todas as aulas carregam
└── lessons/
    ├── 01-array/lesson.html
    ├── ...
    ├── 23-union-find/lesson.html
    └── python-arrays/lesson.html   # Aula avulsa sobre o módulo array
```

## Aulas

| Módulo | Aulas |
|---|---|
| Estruturas de dados | 01 Array · 02 Linked list · 03 Stack e Queue · 04 Hash table · 05 Graph · 06 Tree e BST · 07 Heap |
| Ponteiros e janelas | 08 Two pointers · 09 Sliding window · 10 Prefix sum · 11 Binary search · 12 Fast & slow pointers |
| Pilha e recursão | 13 Monotonic stack · 14 Recursão |
| Grafos | 15 BFS · 16 DFS · 17 Topological sort · 18 Dijkstra |
| Heap e ordenação | 19 Top-K com heap · 20 Merge sort e Quick sort |
| Técnicas avançadas | 21 Backtracking · 22 Programação dinâmica · 23 Union-Find |

O índice mostra um módulo por vez. A busca procura em todos os módulos. O endereço guarda o módulo aberto: `index.html#4` abre Grafos.

## Exercícios

Os exercícios estão divididos em categorias. Cada categoria corresponde a uma aula, que tem um link para ela no fim da página.

| Categoria | Exercícios | Aula |
|---|---|---|
| Array | 11 | 01 |
| Linked List | 7 | 02 |
| Stack and Queue | 8 | 03 |
| Hash Table | 7 | 04 |
| Graph | 5 | 05 |
| Heap | 5 | 07 |

Cada exercício traz o enunciado, a entrada, o resultado esperado e uma dica. Algumas dicas têm termos clicáveis que abrem uma explicação do conceito.

Você pode marcar cada exercício como concluído. O progresso fica salvo só no navegador em que você marcou (`localStorage`).

Para abrir uma categoria direto, use o nome da pasta da aula no endereço, por exemplo `exercicios.html#03-stack-queue`.

## Visual

O projeto usa neobrutalismo pastel: fundo creme, contornos pretos grossos, sombras sólidas e cores pastel.

- **Aulas:** cada aula tem o próprio `<style>`. Depois dele, carrega `assets/neo-pastel.css`, que sobrescreve esse estilo. Para mudar o visual de todas as aulas, edite só esse arquivo.
- **Índice e exercícios:** `index.html` e `exercicios.html` têm o estilo dentro do próprio arquivo, com a mesma paleta.
- **Fontes:** Space Grotesk para o texto e JetBrains Mono para código, carregadas do Google Fonts.

### Paleta

| Cor | Valor |
|---|---|
| Fundo creme | `#FDF6EC` |
| Contornos e texto | `#1A1A1A` |
| Amarelo | `#FFE8A3` |
| Rosa | `#FFC8DD` |
| Azul | `#BDE0FE` |
| Menta | `#C1F0D8` |
| Lavanda | `#D9CCFF` |
| Pêssego | `#FFD6BA` |

## Como adicionar uma aula

1. Crie `lessons/NN-nome/lesson.html`.
2. Coloque `<link rel="stylesheet" href="../../assets/neo-pastel.css">` antes de `</head>`.
3. No `index.html`, adicione a aula ao array `L` e o número dela ao módulo certo em `groups`.
