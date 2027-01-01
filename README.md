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

Medidos no conjunto de teste: 56.746 transações, das quais 95 são fraude. Todos os valores são da classe fraude.

| Modelo (limiar) | Recall | Precisão | F1 | AP |
|---|---|---|---|---|
| Regressão logística (0,5) | 0,874 | 0,055 | 0,103 | 0,681 |
| Random Forest (0,5) | 0,737 | 0,986 | 0,843 | 0,811 |
| XGBoost (0,5) | 0,779 | 0,925 | 0,846 | 0,824 |
| XGBoost + ajuste (0,5) | 0,768 | 0,880 | 0,820 | 0,801 |
| XGBoost + ajuste (0,3) | 0,779 | 0,822 | 0,800 | 0,801 |
| **XGBoost + ajuste (0,206, escolhido)** | **0,789** | **0,735** | **0,761** | **0,801** |

- **A regressão logística tem o maior recall e é a menos útil.** Só cerca de 5 em cada 100 alertas dela são fraude.
- **O XGBoost foi escolhido na validação cruzada**, onde teve o maior AP (0,845, contra 0,837 do Random Forest e 0,742 da regressão logística).
- **O modelo final encontrou 75 das 95 fraudes**, com 27 alarmes falsos em 56.651 transações normais. O intervalo de 95% do recall vai de 0,705 a 0,874.
- **O ajuste de hiperparâmetros não melhorou o teste.** O ganho de AP na validação cruzada foi pequeno, e no teste o XGBoost sem ajuste foi melhor em AP e F1. Mantive a escolha feita na validação, porque trocar de modelo depois de ver o teste invalidaria a avaliação.

### Undersampling, oversampling e peso na classe

Comparação do XGBoost na validação cruzada, com limiar 0,5:

| Técnica | Recall | Precisão | AP |
|---|---|---|---|
| Sem tratamento | 0,799 | 0,941 | 0,844 |
| Peso na classe | 0,815 | 0,903 | 0,845 |
| Undersampling | 0,915 | 0,036 | 0,703 |
| Oversampling | 0,820 | 0,912 | 0,852 |

O undersampling tem o maior recall, mas descarta quase todas as transações normais e a precisão cai para 3,6%. O oversampling ficou um pouco à frente do peso na classe, com diferença pequena demais para uma conclusão firme.

### Divisão temporal

Treinando nos primeiros 80% do período e avaliando nos 20% finais, o recall ficou quase igual (0,784) e a precisão caiu de 0,735 para 0,659. A avaliação com divisão aleatória é um pouco otimista em relação ao uso real.

## Limiar de decisão

O limiar escolhido foi **0,206**: o de maior recall com precisão de pelo menos 80% na validação cruzada do treino. Os 80% são uma premissa deste projeto. Em uma operação real, dependeriam de quantos alertas a equipe consegue analisar.

No teste, a precisão ficou em 73,5%, abaixo da meta. Passar de 0,5 para 0,206 encontrou 2 fraudes a mais e gerou 17 alarmes falsos a mais. Se vale a pena depende do custo de uma fraude perdida em relação ao de analisar um alerta.

## O que o SHAP mostrou

- **V14 é a variável que mais pesa**, seguida de V12, V4, V10 e V17 nas fraudes do teste.
- **Direção:** valores baixos de V14, V12, V10 e V17 empurram a decisão para fraude. Em V4 é o contrário: valores altos aumentam a suspeita.
- **Fraude mais evidente** (probabilidade 0,999): V14 em -13,7 foi o que mais pesou, com V12, V17 e V10 também muito negativos.
- **Fraude não detectada** (valor 549,06, probabilidade 0,0001): V4 e V14 tinham valores típicos de transação normal e puxaram a previsão para baixo. Para este modelo, ela se parece com uma compra comum, e só um limiar próximo de zero a marcaria.

Como V1 a V28 são componentes de PCA, não dá para traduzir esses pesos em comportamento do cliente.

## O que mudou em relação ao que a Expert fez

| Na abordagem da Expert | Neste projeto |
|---|---|
| Limiar fixo em 0,3 | Limiar de 0,206, definido por uma regra de precisão mínima na validação cruzada |
| `GridSearchCV` escolhendo pelo recall | Recall e AP lado a lado, com escolha final pelo AP. A opção de maior recall (0,844) tinha precisão menor (0,753) e o pior AP da busca |

Acréscimos ao roteiro do desafio:

- Remoção de 1.081 duplicatas antes da divisão.
- Comparação de undersampling, oversampling e peso na classe, sugerida no desafio como evolução, com a reamostragem só no treino de cada dobra.
- Teste com divisão temporal: treino no passado, avaliação no futuro.
- Intervalo de 95% para o recall.

## Limitações

- O teste tem só 95 fraudes: cada uma vale cerca de 1 ponto percentual de recall, e diferenças pequenas entre modelos podem ser acaso.
- A base cobre dois dias e não identifica o cartão. Não dá para criar histórico por cliente nem medir a perda de desempenho ao longo de meses.

## Como executar

Abra o notebook no Google Colab e use **Ambiente de execução > Executar tudo**. A primeira célula instala as dependências.
