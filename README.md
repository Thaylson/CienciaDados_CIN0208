# CIN0208 — Classificação de baixa execução de emendas com kNN

Projeto da disciplina CIN0208 — Ciência de Dados. O trabalho usa o algoritmo
k-Nearest Neighbors (kNN) para classificar emendas parlamentares como de baixa
execução ou execução não baixa.

**Repositório GitHub:** <https://github.com/Thaylson/CienciaDados_CIN0208>

## Objetivo e definição do alvo

A razão de execução é calculada por registro:

```text
execucao = (Valor Pago + Valor Restos a Pagar Pagos) / Valor Empenhado
```

O alvo `baixa_exec` é binário:

- `1`: razão de execução menor que `0,5`;
- `0`: razão de execução maior ou igual a `0,5`.

O projeto avalia 150 configurações do kNN, incluindo estratégias de imputação,
escalonamento, seleção de atributos, PCA e balanceamento. A validação principal
usa validação cruzada estratificada de 10 folds. Também é realizada uma avaliação
temporal: configurações são selecionadas com dados de 2015–2024 e avaliadas no
conjunto de 2025.

## Estrutura do projeto

```text
CienciaDados_CIN0208/
├── README.md                         # Instruções de instalação e reprodução
├── Projeto_CIN0208.ipynb             # EDA, processamento, experimentos e avaliação
└── saida/                            # Resultados gerados pelo notebook
    ├── emendas_proc.csv
    ├── resultados_knn.csv
    ├── selecao_temporal_2015_2024.csv
    ├── validacao_temporal_2025.csv
    └── figs/                         # Gráficos gerados durante a execução
```

O notebook é autocontido: não requer scripts Python externos. Por solicitação
de distribuição do projeto, o arquivo bruto `EmendasParlamentares.csv` não é
incluído no repositório. Obtenha-o na área de [download de dados do Portal da
Transparência](https://portaldatransparencia.gov.br/download-de-dados) e coloque-o
na raiz do projeto com esse nome antes de executar localmente.

## Requisitos

- Python 3.13 (ambiente usado na execução registrada);
- Jupyter Notebook ou Google Colab;
- Dependências listadas abaixo.

Versões utilizadas na execução registrada:

| Pacote | Versão |
|---|---:|
| NumPy | 2.3.5 |
| pandas | 2.3.3 |
| scikit-learn | 1.7.2 |
| imbalanced-learn | 0.14.0 |
| Matplotlib | 3.10.6 |
| Seaborn | 0.13.2 |

## Executar localmente

Clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/Thaylson/CienciaDados_CIN0208.git
cd CienciaDados_CIN0208
```

Crie e ative um ambiente virtual (opcional, mas recomendado).

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instale as dependências:

```bash
python -m pip install \
  numpy==2.3.5 \
  pandas==2.3.3 \
  scikit-learn==1.7.2 \
  imbalanced-learn==0.14.0 \
  matplotlib==3.10.6 \
  seaborn==0.13.2 \
  jupyter
```

Baixe `EmendasParlamentares.csv` do Portal da Transparência e coloque-o na raiz
do projeto. Inicie o Jupyter a partir dessa mesma pasta e abra o notebook:

```bash
jupyter notebook Projeto_CIN0208.ipynb
```

No notebook, escolha **Run All** (ou execute as células em ordem). Ele lê o CSV
da pasta de trabalho atual e cria/atualiza os arquivos em `saida/` e
`saida/figs/`.

Por padrão, `MAX_ROWS = 12000`: a validação principal e o treino da seleção
temporal usam amostras estratificadas de até 12.000 linhas. Para usar todas as
linhas disponíveis no período de treino, altere `MAX_ROWS = None` na célula de
configuração; isso aumenta o custo computacional. O teste temporal de 2025 usa
todos os registros desse ano.

## Executar no Google Colab

1. Abra `Projeto_CIN0208.ipynb` no Google Colab.
2. No Google Drive, crie a pasta `Ciencia_dados` dentro de `MyDrive`.
3. Coloque `EmendasParlamentares.csv` em
   `MyDrive/Ciencia_dados/EmendasParlamentares.csv`.
4. Execute o notebook em ordem e autorize a montagem do Drive quando solicitado.

No Colab, os resultados serão escritos em `MyDrive/Ciencia_dados/saida/`.

## Resultados gerados

O notebook cria, entre outros:

- `saida/emendas_proc.csv`: dados processados e campos auxiliares para a
  engenharia de atributos;
- `saida/resultados_knn.csv`: métricas dos 150 experimentos da validação
  cruzada principal;
- `saida/comparacao_tecnicas.csv`: comparação descritiva das estratégias;
- `saida/selecao_temporal_2015_2024.csv`: resultados de seleção das
  configurações usando somente o histórico até 2024;
- `saida/validacao_temporal_2025.csv`: métricas no teste temporal de 2025;
- `saida/predicoes_temporais_2025.csv`: rótulos e probabilidades previstos para
  2025;
- `saida/argumentos_relatorio.md`: resumo dos resultados para apoiar o relatório;
- `saida/figs/`: gráficos da EDA, validação cruzada e teste temporal.

## Notas metodológicas

- Os campos de pagamento que participam do cálculo do alvo não são usados como
  preditores.
- A engenharia de atributos, o agrupamento de categorias raras, a imputação,
  o escalonamento, a seleção de atributos, PCA e oversampling são ajustados
  dentro do pipeline e dos folds de treino.
- Na avaliação temporal de 2025, os agregados de autor/ano são omitidos, pois
  não estariam disponíveis no período de treino encerrado em 2024. Por isso,
  as métricas temporais não são diretamente comparáveis às da validação
  aleatória.
- Os resultados da validação cruzada são usados para comparar 150 configurações;
  selecionar o melhor resultado entre elas pode gerar otimismo. O teste de 2025
  complementa a análise, mas representa somente um ano.
- O limiar de `0,5` é uma definição operacional do projeto, não uma afirmação
  causal nem um limite universal de baixa execução.
