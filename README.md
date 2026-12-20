# NeuroCore ML

Um mecanismo de redes neurais desenvolvido do zero em **Rattle**, utilizando inicialmente o dialeto Rust para a implementação numérica.

> **Estado: projeto experimental de pesquisa.** O código atual ainda não foi compilado nem executado com a ferramenta oficial do Rattle. Portanto, não há alegações de precisão de treinamento ou de correção formal até que o projeto seja compilado e seus testes sejam aprovados.

## Experimento atual: classificação multiclasse profunda

A demonstração inicial de XOR evoluiu para um Perceptron Multicamadas (MLP) mais profundo e reutilizável, treinado com um conjunto de dados sintético de espirais com três classes.

### Arquitetura

`2 → 32 → 32 → 3`

- 2 características de entrada;
- 2 camadas ocultas densas, cada uma com 32 neurônios;
- 3 classes de saída;
- Função de ativação ReLU nas camadas ocultas;
- Softmax numericamente estabilizada na camada de saída;
- Função de perda entropia cruzada categórica;
- Treinamento por retropropagação (backpropagation);
- Otimizador Adam com correção de viés;
- Inicialização determinística de pesos no estilo Xavier;
- Separação determinística entre treino e validação;
- Cálculo de acurácia e perda na validação;
- Matriz de confusão 3 × 3.

O conjunto de dados em espiral é gerado diretamente pelo código. Assim, o primeiro experimento não depende do download de dados externos.

## Estrutura do projeto

```text
.
├── BUILD.bazel
├── MODULE.bazel
├── README.md
└── src/
    ├── activation.rt
    ├── dataset.rt
    ├── main.rt
    ├── metrics.rt
    └── network.rt
```

## Ambiente de compilação

Rattle ainda está em fase experimental de pesquisa. Siga as instruções oficiais de instalação e verifique se o ambiente atende aos requisitos upstream de Linux x86-64 e AVX2.

Este projeto espera que o repositório do Rattle esteja clonado ao lado deste repositório:

```sh
git clone https://github.com/anthropics/rattle.git ../rattle
bazel build //:neurocore_ml
```

A configuração local do módulo Bazel em `MODULE.bazel` utiliza o caminho `../rattle`.

## Limitações atuais

- O código ainda não foi compilado com a ferramenta oficial do Rattle.
- A implementação utiliza o dialeto Rust; ainda não é uma implementação totalmente nativa de Rattle.
- Atualmente, o otimizador aplica atualizações Adam por amostra (Adam online), sem acumular gradientes em mini-lotes.
- O conjunto de dados é sintético e determinístico; ainda não existe um carregador de bases externas.
- Ainda não foram adicionadas provas formais com AnTT.
- A convergência e a capacidade de generalização precisam ser avaliadas após a execução do experimento.

## Próximas etapas

1. Compilar o projeto e corrigir incompatibilidades com a versão oficial do Rattle.
2. Adicionar testes de gradiente por diferenças finitas.
3. Implementar embaralhamento determinístico e acumulação de gradientes em mini-lotes.
4. Adicionar leitura de conjuntos de dados CSV e uma base real para benchmark.
5. Implementar serialização do modelo e um modo exclusivo para inferência.
6. Especificar e provar invariantes selecionados com contratos AnTT.
7. Medir o desempenho e documentar resultados reproduzíveis.

## Referências

- [Anthropic Rattle](https://github.com/anthropics/rattle)
- [Guia do Rattle](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
- [Exemplos do Rattle](https://github.com/anthropics/rattle/tree/main/rattle/examples)
