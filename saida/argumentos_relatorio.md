# Argumentos técnicos para o relatório

## Base experimental

- A base processada contém 77,831 registros; a validação cruzada usa 12,000 instâncias e 14 atributos após engenharia dentro dos folds.
- A classe baixa execução representa 11.93% da amostra da validação cruzada.
- A amostra foi estratificada pela variável alvo com semente aleatória 42.
- Foram excluídos Valor Pago, Valor Liquidado e campos de restos a pagar dos preditores.
- A validação cruzada usa 10 folds estratificados e semente 42.
- Engenharia de atributos, agrupamento de categorias raras, imputação, escalonamento, seleção, PCA e oversampling são ajustados dentro dos folds.

## Melhor configuração na validação cruzada aleatória

- Maior ROC-AUC: experimento 76, 0.7932 ± 0.0172.
- F1 e recall desse modelo: 0.2767 ± 0.0402; 0.1774 ± 0.0279.
- Configuração: imputação=mean; escala=standard; seleção=top50; PCA=False; balanceamento=none; k=15; pesos=uniform.

- Maior F1: experimento 137, F1=0.3783 ± 0.0312; ROC-AUC=0.7785 ± 0.0215; recall=0.5971 ± 0.0570.

## Teste temporal

- Treino: 12,000 instâncias dos anos 2015–2024; teste: 6,310 registros de 2025.
- A escolha das configurações foi feita por validação cruzada apenas no período de treino; os agregados autor/ano foram excluídos deste teste por não estarem disponíveis no treino histórico.
- Maior ROC-AUC na validação histórica (experimento 142): ROC-AUC=0.7602; F1=0.0262; recall=0.0133; precisão=0.7647.
- Maior F1 na validação histórica (experimento 45): ROC-AUC=0.6551; F1=0.3651; recall=0.3818; precisão=0.3499.

## Limitações atualizadas

- A seleção da configuração dentro da validação cruzada aleatória pode produzir estimativa otimista; o teste temporal de 2025 complementa essa avaliação.
- O teste temporal é de um único ano e usa um conjunto de atributos sem agregações autor/ano, portanto não é diretamente comparável à validação aleatória.
- A amostra de treino de até 12.000 linhas não cobre todas as observações históricas.
- Os resultados de 2025 não autorizam inferência causal nem garantem desempenho em anos posteriores.
