# Tetris Stack - Simulador de Gerenciamento de Peças

Este projeto implementa um simulador completo do sistema de gerenciamento de peças do Tetris em linguagem C, utilizando estruturas de dados fundamentais como **fila** e **pilha**.

## 📋 Características Principais

### Estruturas de Dados Implementadas
- **Fila (Queue)**: Gerencia as peças futuras usando array circular
- **Pilha (Stack)**: Gerencia as peças reservadas usando lista ligada
- **Structs aninhadas**: Organização hierárquica dos dados do jogo

### Funcionalidades do Jogo
1. **Pegar próxima peça**: Remove peça da fila e torna-a atual
2. **Jogar peça**: Remove a peça atual do jogo
3. **Reservar peça**: Move peça atual para a pilha de reservas
4. **Recuperar peça**: Remove peça da pilha e torna-a atual
5. **Visualizar estado**: Mostra todas as peças e estatísticas

### Peças do Tetris Implementadas
- **I** (Ciano) - 100 pontos
- **O** (Amarelo) - 50 pontos  
- **T** (Roxo) - 80 pontos
- **S** (Verde) - 70 pontos
- **Z** (Vermelho) - 70 pontos
- **J** (Azul) - 90 pontos
- **L** (Laranja) - 90 pontos

## 🚀 Como Compilar e Executar

### Pré-requisitos
- Compilador GCC
- Sistema operacional Linux/Unix ou Windows com MinGW

### Compilação
```bash
# Usando Makefile (recomendado)
make

# Ou compilação manual
gcc -o tetris_stack tetris_stack.c -std=c99 -Wall
```

### Execução
```bash
./tetris_stack
```

## 🎮 Como Usar

### Menu Principal
O programa apresenta um menu interativo com as seguintes opções:

```
=== MENU TETRIS STACK ===
1. Pegar próxima peça
2. Jogar peça atual
3. Reservar peça atual
4. Recuperar peça da reserva
5. Ver estado do jogo
6. Sair
```

### Fluxo de Jogo Típico
1. **Iniciar**: O jogo começa com uma fila preenchida de peças aleatórias
2. **Pegar peça**: Use a opção 1 para obter a próxima peça da fila
3. **Decidir ação**: Você pode jogar (opção 2) ou reservar (opção 3) a peça
4. **Usar reserva**: Use a opção 4 para recuperar peças previamente reservadas
5. **Monitorar**: Use a opção 5 para ver o estado completo do jogo

### Regras e Limitações
- **Máximo 3 peças** podem ser reservadas simultaneamente
- Você só pode ter **uma peça atual** por vez
- A fila é **automaticamente reabastecida** quando fica com poucas peças
- **Todas as operações** têm validação de erro

## 🏗️ Estrutura do Código

### Arquivos Principais
- `tetris_stack.c` - Implementação principal com todas as funções
- `tetris_stack.h` - Arquivo de cabeçalho com definições de estruturas
- `Makefile` - Configuração de build
- `README.md` - Documentação

### Conceitos de Programação Utilizados

#### Estruturas de Dados
```c
// Fila para peças futuras (array circular)
typedef struct {
    TetrisPiece* pieces;
    int front, rear, size, capacity;
} Queue;

// Pilha para peças reservadas (lista ligada)
typedef struct {
    StackNode* top;
    int size, max_size;
} Stack;
```

#### Operações Principais
- **Enqueue/Dequeue**: Inserção e remoção na fila
- **Push/Pop**: Inserção e remoção na pilha
- **Validações**: Verificações de estados vazios/cheios
- **Geração aleatória**: Criação dinâmica de peças

#### Funcionalidades Avançadas
- **Gerenciamento de memória**: Alocação e liberação dinâmica
- **Interface de usuário**: Menu interativo com validação de entrada
- **Estatísticas**: Contadores de ações realizadas
- **Estado do jogo**: Visualização completa em tempo real

## 📊 Exemplo de Saída

```
=== TETRIS STACK - Estado do Jogo ===
Peça Atual: T (Roxo, 80 pts)

Próximas Peças (Fila):
  1. I (Ciano, 100 pts)
  2. O (Amarelo, 50 pts)
  3. S (Verde, 70 pts)
  4. J (Azul, 90 pts)
  5. L (Laranja, 90 pts)

Peças Reservadas (Pilha): 2/3
  1. Z (Vermelho, 70 pts)
  2. T (Roxo, 80 pts)

Estatísticas:
  Peças jogadas: 5
  Peças reservadas: 3
  Peças recuperadas: 1
=====================================
```

## 🔧 Recursos Técnicos Implementados

### Estruturas e Variáveis
- ✅ **Structs** para organização de dados
- ✅ **Enums** para tipos de peças
- ✅ **Arrays** para templates de peças
- ✅ **Ponteiros** para estruturas dinâmicas

### Operadores e Condicionais
- ✅ **Operadores aritméticos** para cálculos de índices
- ✅ **Operadores lógicos** para validações
- ✅ **Condicionais if/else** para controle de fluxo
- ✅ **Switch/case** para menu de opções

### Estruturas Aninhadas
- ✅ **Structs dentro de structs** (TetrisGame contém Queue e Stack)
- ✅ **Listas ligadas** para implementação da pilha
- ✅ **Arrays circulares** para implementação da fila

### Funções de Entrada/Saída
- ✅ **printf()** para saída formatada
- ✅ **scanf()** para entrada de dados
- ✅ **getchar()** para controle de buffer
- ✅ **Validação de entrada** para robustez

## 🎯 Objetivos Pedagógicos Alcançados

Este projeto demonstra efetivamente:
1. **Implementação prática** de estruturas de dados fundamentais
2. **Gerenciamento de memória** em C
3. **Programação modular** com funções especializadas
4. **Interface de usuário** em linha de comando
5. **Validação e tratamento de erros**
6. **Organização de código** em múltiplos arquivos

## 📝 Licença

Este projeto é desenvolvido para fins educacionais e está disponível sob licença MIT.
