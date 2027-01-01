# Detecção de fraude em cartão de crédito

Projeto do desafio da DIO: treinar, comparar e explicar modelos que identificam fraude em transações reais de cartão de crédito.

Todo o código, com tabelas e gráficos, está em [`deteccao_fraude_cartao.ipynb`](deteccao_fraude_cartao.ipynb).

## O problema

Cerca de 0,17% das transações da base são fraude. Responder "normal" para todas passa de 99,8% de acurácia e não encontra nenhuma fraude. Por isso a avaliação olha só para a classe fraude:

- **Recall:** das fraudes reais, quantas foram encontradas.
- **Precisão:** das transações marcadas, quantas eram fraude.
- **F1:** equilíbrio entre as duas.
- **AP (average precision):** resumo da curva precisão-recall, sem depender de um limiar.

## Dados

O notebook lê a base direto de [creditcard.csv](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv). O arquivo não está no repositório porque passa do limite de 100 MB do GitHub. As variáveis V1 a V28 são componentes de PCA, sem significado de negócio divulgado.

## Preparação

1. Linhas duplicadas removidas antes da divisão, para não haver cópias no treino e no teste.
2. `LogAmount`, com `np.log1p`, para reduzir a assimetria do valor.
3. `Hora`, posição no ciclo de 24 horas, no lugar de `Time`.
4. Divisão 80/20 com `stratify`.
5. `StandardScaler` dentro do Pipeline, ajustado só com dados de treino.

## Resultados

<!-- PREENCHER: cole aqui a primeira tabela e a lista impressas na seção 9 do notebook -->

Pendente: será preenchido após a execução do notebook com a base real.

## Limiar de decisão

O limiar foi o de maior recall com precisão de pelo menos 80% na validação cruzada do treino. Os valores 0,5 e 0,3 aparecem na tabela para comparação. Os 80% são uma premissa deste projeto: em uma operação real, dependeriam de quantos alertas a equipe consegue analisar.

## O que o SHAP mostrou

<!-- PREENCHER: variáveis que mais pesaram, em que direção, e o que explica a fraude não detectada (seção 8) -->

Pendente: será preenchido após a execução do notebook com a base real.

## O que mudou em relação à aula

<!-- PREENCHER: confira esta lista com as aulas e apague o que a Expert também fez -->

- Remoção de duplicatas antes da divisão.
- Limiar escolhido na validação cruzada, por uma regra de precisão mínima, em vez de fixado em 0,3.
- `GridSearchCV` com recall e AP lado a lado, e escolha final pelo AP.
- Comparação de undersampling, oversampling e peso na classe, com a reamostragem só no treino de cada dobra.
- Teste com divisão temporal: treino no passado, avaliação no futuro.
- Intervalo de 95% para o recall.

## Limitações

- O teste tem poucas fraudes, então diferenças pequenas entre modelos podem ser acaso.
- A base cobre dois dias e não identifica o cartão. Não dá para criar histórico por cliente nem medir a perda de desempenho ao longo de meses.

## Como executar

Abra o notebook no Google Colab e use **Ambiente de execução > Executar tudo**. A primeira célula instala as dependências.
