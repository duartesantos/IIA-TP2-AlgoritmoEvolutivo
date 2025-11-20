# TP2 - Inteligência Artificial

**Trabalho Prático 2** da disciplina de Inteligência Artificial (IIA)

**Autores:**
- Duarte Santos (2022149622)
- Gustavo Costa (2023145800)

---

## 📋 Descrição

Este projeto implementa um **Algoritmo Evolutivo (Algoritmo Genético)** para resolver o problema de seleção de moedas, combinado com técnicas de otimização local (Trepa-Colinas).

## 🎯 Objetivo

O objetivo é encontrar a melhor combinação de moedas que minimize o custo total, respeitando uma restrição de valor total (V).

## 🏗️ Estrutura do Projeto

```
.
├── TP2_IIA/              # Código fonte
│   ├── main.c           # Função principal
│   ├── algoritmo.c/h    # Implementação do algoritmo evolutivo
│   ├── funcao.c/h       # Funções de avaliação
│   └── utils.c/h        # Utilitários e funções auxiliares
├── docs/
│   ├── enunciado/       # Enunciado do trabalho
│   └── relatorio/       # Relatório e resultados
├── CMakeLists.txt       # Configuração CMake
└── README.md           # Este ficheiro
```

## 🔧 Compilação

### Pré-requisitos
- CMake (versão 3.26 ou superior)
- Compilador C (com suporte para C11)
- GCC ou Clang (Windows: MinGW ou MSVC)

### Compilar o projeto

```bash
# Criar diretório de build
mkdir build
cd build

# Configurar CMake
cmake ..

# Compilar
cmake --build .
```

Ou usando o diretório padrão do CLion:
```bash
cmake -S . -B cmake-build-debug
cmake --build cmake-build-debug
```

## 🚀 Execução

O programa aceita um ficheiro de entrada com os dados do problema:

```bash
# Execução básica (2 runs por padrão)
./TP2_IIA <ficheiro_entrada>

# Especificar número de runs
./TP2_IIA <ficheiro_entrada> <num_runs>
```

### Exemplo:
```bash
./TP2_IIA file1.txt 10
```

## ⚙️ Parâmetros do Algoritmo

Os parâmetros do algoritmo evolutivo podem ser configurados no ficheiro `main.c`:

```c
EA_param.popsize = 100;         // Tamanho da população
EA_param.numGenerations = 2500; // Número de gerações
EA_param.pr = 0.7;             // Probabilidade de recombinação
EA_param.pm = 0.001;           // Probabilidade de mutação
EA_param.crossover_type = 1;   // Tipo de crossover (1 = 1 ponto, 2 = uniforme)
EA_param.mutation_type = 1;    // Tipo de mutação (1 = simples, 2 = troca)
EA_param.tsize = 2;            // Tamanho do torneio
```

## 🔬 Funcionalidades Implementadas

### Algoritmo Evolutivo
- **Seleção**: Torneio (com n elementos)
- **Recombinação**: 
  - Crossover de 1 ponto
  - Crossover uniforme
- **Mutação**:
  - Mutação simples
  - Mutação por troca
- **Reparação**: Correção de soluções inválidas
- **Avaliação**: Função de fitness com penalização

### Otimização Local
- **Trepa-Colinas**: Integrado no algoritmo evolutivo para melhorar soluções

### Abordagens Implementadas
1. **Abordagem 1**: Aplicação de trepa-colinas na população inicial
2. **Abordagem 2**: Aplicação de trepa-colinas no melhor indivíduo de cada geração (comentado)

## 📊 Formato de Entrada

O ficheiro de entrada deve conter:
- Número de moedas (n)
- Valor total desejado (V)
- Lista de valores das moedas

## 📈 Saída

O programa exibe:
- Melhor solução encontrada em cada geração
- Melhor solução de cada run
- MBF (Mean Best Fitness) - média do melhor fitness
- Melhor solução global encontrada

## 📁 Ficheiros de Resultados

Os resultados detalhados estão disponíveis em:
- `docs/relatorio/IIA_TP2_Resultados.xlsx` - Resultados experimentais
- `docs/relatorio/DuarteSantos_2022149622_GustavoCosta_2023145800_TP2.pdf` - Relatório completo

## 🛠️ Tecnologias Utilizadas

- **Linguagem**: C (C11)
- **Build System**: CMake
- **IDE**: CLion (recomendado)

## 📝 Notas

- O código contém implementações comentadas de trepa-colinas standalone
- Múltiplas abordagens de integração estão disponíveis no código
- Os parâmetros podem ser ajustados conforme necessário para diferentes instâncias do problema

## 👥 Contribuidores

- Duarte Santos
- Gustavo Costa

## 📄 Licença

Este projeto foi desenvolvido no âmbito académico da disciplina de Inteligência Artificial.

---

**ISEC - Instituto Superior de Engenharia de Coimbra**  
**Ano Letivo 2024/2025**

